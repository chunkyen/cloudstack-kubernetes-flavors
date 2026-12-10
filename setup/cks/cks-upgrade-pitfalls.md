# CKS Upgrade Pitfalls & Recovery Playbook

Hard-won lessons from taking a CKS cluster (Rancher management cluster, 3 nodes) from
Kubernetes 1.35.0 to 1.36.2 in-place. Every failure mode below was hit in practice, diagnosed
from logs, and fixed live. Read the checklist before any CKS upgrade; read the rest only when
you are already in trouble.

Companion docs: [cks-upgrade.md](./cks-upgrade.md) (§6.1 manual recovery, §6.2 Cilium 1.19),
[cks-custom-iso.md](./cks-custom-iso.md).

---

## TL;DR — Pre-flight checklist (before every `upgradeKubernetesCluster`)

```bash
export KUBECONFIG=~/.kube/<cluster>-config

# 1. Backup (rancher-backup, full set) + copy the tarball OFF the cluster
#    resourceSetName must be rancher-resource-set-full (there is no default-restore-set)

# 2. Clear bare pods on ALL cluster nodes — THE drain blocker (see §1)
kubectl get pods -A -o json | jq -r '.items[] | select((.metadata.ownerReferences // []) | length == 0)
  | "\(.metadata.namespace) \(.metadata.name)"'
#    Rancher's transient helm-operation-* pods are the usual culprits. Delete them.

# 3. Webhook health (its failurePolicy=Fail blocks writes cluster-wide when broken — see §6)
kubectl auth can-i get validatingwebhookconfigurations \
  --as=system:serviceaccount:cattle-system:rancher-webhook          # must print "yes"
kubectl create ns zz-precheck --dry-run=server                       # probes admission TLS end-to-end

# 4. Webhook ClusterRole still carries the admissionregistration grant (chart bumps drop it)
kubectl get clusterrole rancher-webhook -o json | jq -r '.rules[]? | .apiGroups[]?' | grep -c admissionregistration

# 5. Cilium sane + webhook TLS identities agree (see §5, §6)
kubectl get pods -n kube-system --no-headers | grep -c 'cilium-.*1/1'
# serving cert issuer == published bundle subject — commands in §6

# 6. Clear phantom ISO attach state on every cluster VM (see §3)
for vmid in <vm-uuid>...; do cmk detachIso virtualmachineid=$vmid; done   # "no ISO attached" replies are FINE

# 7. Fresh backup taken AFTER the last config change, not before it.
```

After triggering, watch the management-server log for `Upgrading node on VM ...` lines. If an
SSH error appears with a tiny `Result output:`, you are in §2 (orphan/ETXTBSY) — stop re-triggering
and read §2 before burning all the job's retries.

---

## 1. Drain failures — bare pods are the real blocker

CloudStack drains with the right flags already:

```
sudo /opt/bin/kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
```

retried up to 3 times with 30-second waits (see cks-upgrade.md §6.1.2.2). So emptyDir pods and
DaemonSet pods are **not** problems for the CKS upgrade flow. The one thing this drain cannot
handle:

> **Bare pods (no controller / no ownerReferences).** `kubectl drain` refuses them without
> `--force`, which CloudStack does not pass. The upgrade aborts with
> `unable to drain Kubernetes node on VM: <vm>`.

Where bare pods come from: **Rancher's chart manager spawns transient `helm-operation-*` pods**
for every chart operation (including ones it retries on its own). They linger for hours after
the operation is dead. Control-plane nodes are usually clean; check the workers.

Detection (works even mid-failure):

```bash
kubectl drain <node> --dry-run 2>&1 | tail -5     # lists every blocker class by name
```

Fix before re-triggering: delete the stale `helm-operation-*` pods (they are unmanaged
leftovers; safe). Any *other* bare pod needs the same treatment — move it onto a controller
(Deployment/Job) if it is supposed to live there.

Note: a bare `kubectl drain` without the two flags will list DaemonSet + emptyDir pods as
blockers too — that is an artifact of *your* invocation, not of CloudStack's. Don't "fix" those.

---

## 2. The upgrade script "failures" that aren't: SSH ceiling, orphaned kubeadm, ETXTBSY

**The signature:** the job reports `unable to upgrade Kubernetes node on VM: <vm>, retries left: N`
every ~2 minutes, and the logged `Result output:` is just one line:

```
SSH execution of command sudo ./upgrade-kubernetes.shNNN.sh 1.36.2 true false false true
has an error status code in return. Result output: Installing binaries from /mnt/k8sdisk/
```

**What is actually happening (all confirmed):**

1. CloudStack's SSH executor has a timeout of roughly 3–3.5 minutes per command. The node script
   (`upgrade-kubernetes.sh`) — 25 image imports + `kubeadm upgrade apply` + containerd/kubelet
   restarts — can legitimately run longer. The SSH channel dies mid-run and CloudStack logs a
   failure **while the script keeps running, orphaned, on the node**. It usually finishes the
   node's upgrade perfectly well.
2. The orphaned `kubeadm ... upgrade apply` process keeps `/opt/bin/kubeadm` open as a running
   executable. The **next** retry's first real action is `cp <iso>/k8s/kubeadm /opt/bin` — which
   dies instantly with `cp: cannot create regular file '/opt/bin/kubeadm': Text file busy`.
3. Those fast failures burn the retry counter (3 → 2 → 1 → 0) in minutes and fail the job — even
   though the node's work was already done by the orphan.

**The `Result output:` in the log is lossy** (it shows only whatever was buffered when the channel
died). It truncated mid-image-import and looked like a corrupt-tar problem; `ctr image import` of
the suspect tars succeeded by hand. Do not trust its cut-off point — it is not the failure site.

**Detection:**

```bash
sudo ps aux | grep -E '[k]ubeadm|[u]pgrade-kubernetes'      # orphans live on
```

**Recovery:**

```bash
# Kill orphans by EXACT PID (see the pkill footgun below), then run the script manually —
# your SSH session has no 3-minute ceiling:
sudo bash /home/cloud/upgrade-kubernetes.sh<NNN>.sh <version> true false false true
# args: UPGRADE_VERSION IS_CONTROL_NODE IS_OLD_VERSION IS_EJECT_ISO EXTERNAL_CNI
# (workers: IS_CONTROL_NODE=false → runs `kubeadm upgrade node`, much faster)
```

Leftover script copies accumulate in `/home/cloud/` — they are identical and reusable.

> **⚠ `pkill -f upgrade-kubernetes` kills YOUR OWN session.** Your SSH command line contains the
> pattern (`bash -c '... upgrade-kubernetes.sh ...'`), so `pkill -f` matches and kills the shell
> mid-run — taking innocent processes with it. Always kill by PID.

Corollaries worth knowing:

- A **same-version** `kubeadm upgrade apply` on an already-upgraded control plane runs fine
  (idempotent). It is not the failure point despite appearances.
- CloudStack's per-node loop **re-runs every node on every attempt/re-trigger** — it does not
  skip nodes already at the target version. Budget for the control plane being re-processed
  (fast when images are cached) before workers get their turn.
- A stuck-at-"Upgrading node" job with **zero** node-side processes = wedged inside the mgmt
  job framework (e.g. ISO orchestration wait), not in the script. See §4.

---

## 3. Phantom ISO attach state after crashes/interrupts

After an upgrade is interrupted (crash, forced restart, host reboot), the attach/detach state
diverges between the CloudStack DB and libvirt:

```
attachIso → "The specified ISO is already attached to this Instance."
detachIso → "The specified instance has no ISO attached to it."
```

Both messages are from CloudStack's DB view; `virsh domblklist <vm>` on the KVM host shows the
truth (cdrom slots empty). A re-trigger then dies in seconds with
`Failed to attach binaries ISO for VM: <vm>`.

**Fix:** run `detachIso` once per cluster VM — the first call clears the phantom and subsequent
calls correctly report nothing attached. Then re-trigger. Verify the ISO itself is healthy first
(`cmk list isos id=<iso-id>` → `isready=true`, `Successfully Installed`) — the ISO object is
usually fine and the state is purely the VM-side attachment flag.

---

## 4. Wedged async jobs and a stuck `Upgrading` cluster state

An interrupted upgrade can leave:

- the async job `IN_PROGRESS` forever (no thread actually running it), and
- the cluster's `state` column stuck at `Upgrading`.

Every new `upgradeKubernetesCluster` is then rejected with
`Kubernetes cluster : <name> is not in running state`, even though the API returns a jobid first
(always `queryAsyncJobResult` for the real result).

What does **not** clear it: restarting `cloudstack-management` alone — CloudStack reuses its
management-server id (msid) across restarts and its HA inquiry leaves the row untouched.

What **did** clear it, cleanly and without DB surgery: **stop the cluster and start it again**
(`cmk stop/start kubernetescluster`). The stop/start cycle resets the state machine, finalizes
the stale job, and returns the cluster to `Running` with the version tracking intact. Only fall
back to the DB procedure in cks-upgrade.md ("Last Resort — Manual Database Update") if stop/start
refuses.

Also: a `cmk` client with `asyncblock=true` will sit polling a wedged job indefinitely; when the
mgmt server restarts under it you get `connection refused` from that *client* — that is not an
API outage.

---

## 5. Cilium 1.18 → 1.19: cluster-wide symptom chain (cks-upgrade.md §6.2)

The doc's fix stands (Helm-manage Cilium with `k8sServiceHost` pointing at a node-reachable API
address). What the incident adds:

**The symptom cascade is much wider than "Cilium pods crash-loop":**

- agents loop in init (`Init:Error` / `Init:CrashLoopBackOff`, restarts climbing) and never
  create `/var/run/cilium/cilium.sock`
- **every pod sandbox creation on the node fails**: `plugin type="cilium-cni" failed ... unable to
  connect to Cilium agent: ... cilium.sock: no such file or directory` (CSI controllers stuck in
  `ContainerCreating` for half an hour is this)
- readiness probes fail node-wide → `rancher`/`webhook`/everything sits at `0/1` — looks like an
  apps problem, is a CNI problem

**Chicken-and-egg with the admission webhook:** the Cilium chart touches a `cilium-secrets`
Namespace; while rancher-webhook is unhealthy its `failurePolicy: Fail` rejects that write
(`x509`/`no route to host`/`operation not permitted` flavors) and the helm release ends in
`failed` state even though the DaemonSet rolled out fine. Fix the webhook (§6) first, then simply
re-run the same `helm upgrade --install ... --take-ownership` to complete the release.

**Root cause (verified on charts 1.18.4 → 1.20.5):** CloudStack's cluster *creation* flow stamps the
per-cluster API endpoint (`KUBERNETES_SERVICE_HOST`/`_PORT`) onto the Cilium DaemonSet right after
applying `network.yaml` — the rendered chart manifest itself carries **no** endpoint when
`k8sServiceHost` is empty. The *upgrade* path has no such stamp: its `kubectl apply -f network.yaml`
(external-CNI path, control node) **wipes the env**, and with `kubeProxyReplacement=true` the
apiserver Service ClusterIP is unroutable while the agents are down (Cilium owns service VIPs —
there is no kube-proxy fallback), so the restarted agents cannot bootstrap. That is the regression.

**Fix the ISO generically — do NOT bake a per-cluster IP.** Render `network.yaml` with a *runtime
ConfigMap reference* instead of a fixed host (edit the `helm template` line in
`create-cilium-offline-kubernetes-binaries-iso.sh`):

```
--set k8sServiceHostRef.name=cilium-k8s-endpoint --set k8sServiceHostRef.key=host \
--set k8sServicePort=6443
```

This renders `KUBERNETES_SERVICE_HOST` as `valueFrom.configMapKeyRef`, resolved by **kubelet** at
pod start (no chicken-and-egg), and every future `kubectl apply` re-asserts the *generic*
reference instead of wiping a per-cluster value. One ISO per Kubernetes version then serves every
cluster. Per cluster, create the ConfigMap **once** — upgrades never touch it:

```
kubectl -n kube-system create configmap cilium-k8s-endpoint --from-literal=host=<control-plane-IP>
```

Notes: the reference renders **non-optional** — create the ConfigMap before applying the manifest
or pods sit in `CreateContainerConfigError`. `k8sServicePort=6443` is cluster-neutral (kubeadm) and
safe to bake. `k8sServiceHost: auto` is **not** usable here: it is a helm-*time* lookup against
`kube-public/cluster-info` (the chart template hard-fails without a live cluster) and cannot
resolve in an ISO built before the target cluster exists. A baked
`--set k8sServiceHost=<control-plane-IP>` still works but makes the ISO cluster-specific — use
only as a one-off escape hatch.

---

## 6. rancher-webhook: chart RBAC regression + TLS split-brain

Two independent breakages, both write-blocking cluster-wide (its configurations use
`failurePolicy: Fail` for namespaces, secrets of sensitive types, and most Rancher CRs).

### 6a. The chart dropped a required RBAC grant

The 110.x webhook chart line gets bounced by Rancher's own feature-chart manager
(observed: 0.11.0 → 0.11.4 → 0.12.1 in minutes). At least one of those charts ships a
`ClusterRole` **without** the `admissionregistration.k8s.io` grant the binary needs at startup.
The pod then crash-loops:

```
failed to get validating configuration: validatingwebhookconfigurations.admissionregistration.k8s.io
"rancher.cattle.io" is forbidden: User "system:serviceaccount:cattle-system:rancher-webhook" cannot get ...
```

Fix (and re-apply after every chart bounce that restores the crash-loop):

```bash
kubectl patch clusterrole rancher-webhook --type=json -p \
'[{"op":"add","path":"/rules/-","value":{"apiGroups":["admissionregistration.k8s.io"],
"resources":["validatingwebhookconfigurations","mutatingwebhookconfigurations"],
"verbs":["get","list","watch","create","update","patch"]}}]'
kubectl delete pods -n cattle-system -l app=rancher-webhook
```

Verify: `kubectl auth can-i get validatingwebhookconfigurations
--as=system:serviceaccount:cattle-system:rancher-webhook` → `yes`.

### 6b. TLS split-brain (serving cert vs published caBundle)

During the churn the pod regenerated its serving secret (`cattle-webhook-tls`) with a fresh
self-signed pair while the webhook configurations' `caBundle` still carried Rancher's original
**dynamiclistener CA** → every call fails with `tls: failed to verify certificate: x509: certificate
signed by unknown authority` → all intercepted writes fail.

Detection (compare the three artifacts):

```bash
S=$(kubectl get secret cattle-webhook-tls -n cattle-system -o json | jq -r '.data["tls.crt"]' | base64 -d)
echo "$S" | awk '/BEGIN CERT/{n++} n==1' | openssl x509 -noout -issuer      # serving cert's issuer
kubectl get validatingwebhookconfiguration rancher.cattle.io -o json \
  | jq -r '.webhooks[0].clientConfig.caBundle' | base64 -d | openssl x509 -noout -subject
```

**Root cause of the whole webhook saga (learned across four rounds; mechanism corrected 2026-12-10
against wrangler `needacert` + `dynamiclistener` source):** there is **one authoritative bundle
writer** — `needacert`, which runs **inside the rancher pod** (not the webhook pod), watches the
`rancher-webhook` Service annotation `need-a-cert.cattle.io/secret-name`, and injects every webhook
configuration's `caBundle` as a **byte-identical copy of `cattle-webhook-tls`'s `tls.crt`**
(`CABundleModeFullChain`, the default; verified with `cmp`). The wedge is therefore *not* two
CA publishers — it is **the pod serving a different cert than the secret contains**: at boot the
webhook pod's dynamiclistener mints/rewrites a pair while its save-back fails (`no route to host`,
Cilium not yet converged), or a restart triggers dynamiclistener's known rotation-on-restart
(rancher/rancher#35978), and the pod keeps serving the old file-loaded leaf while `caBundle`
follows the rewritten secret. Serving cert ∉ bundle → `x509: certificate signed by unknown
authority` → every intercepted write fails. Rancher makes itself the first victim: its startup
creates a namespace, the `rancher.cattle.io.namespaces` webhook rejects the write
(`failurePolicy: Fail`), `[FATAL]`, loop — and each crashloop restart re-runs needacert, so the
state is re-asserted, not healed, until the **webhook pod** is recycled.

`cattle-webhook-ca` (subject `…-tls-ca, O=rancher`) is only the CA the webhook's dynamiclistener
uses for on-the-fly `CN=dynamic` SAN issuance — **nothing publishes it into the caBundle**; every
observed bundle matched `tls.crt`, never `cattle-webhook-ca`.

**The catch-22:** the fix writes the serving secret `cattle-webhook-tls` — itself guarded by the
`rancher.cattle.io.secrets` webhook (`failurePolicy: Fail` on sensitive secret types) — so the
broken webhook blocks the write that would fix it. Escape (proven): flip both `rancher.cattle.io`
configurations to `failurePolicy: Ignore` (config writes are NOT intercepted), recycle the webhook
pod (recovery below), verify with the probe, restore `Fail`, probe again.

**What does NOT work (proven 2026-12-10, two attempts):** writing an externally-signed serving
pair (even one signed by `cattle-webhook-ca` with the epoch CN pattern and 2-block `tls.crt`) is
**regenerated within seconds** — once at webhook pod start, and again by needacert's
secret-change handler while the pod runs. needacert's acceptance check
(`wrangler/pkg/needacert updateSecret`) is exact, order-sensitive equality:

- `cert.DNSNames[1:]` must equal **exactly** the sorted set `rancher-webhook.cattle-system`,
  `rancher-webhook.cattle-system.svc`, `rancher-webhook.cattle-system.svc.cluster.local` —
  **any extra SAN (`localhost`, bare `rancher-webhook`, …) or any omission fails the comparison
  and forces regeneration** (supersets do not pass an equality check)
- cert must be >60 days from expiry (`Now+24*60h` renewal horizon)
- `DNSNames[0]` (the CN-form entry) is skipped by the check; CN pattern
  `cattle-system-cattle-webhook-tls@<unix-epoch>` matches what the minter writes

Even a pair passing all of the above was still rotation-killed at the next webhook pod restart
(dynamiclistener rotation-on-restart). **Do not chase a hand-signed durable pair.**

**The reliable recovery (the secret is the source of truth — caBundle follows it automatically):**
once CNI routes have converged, **recycle the webhook pod**: dynamiclistener re-mints + saves a
fresh self-consistent pair, needacert re-injects it into every `caBundle`, and serving/bundle
agree by construction. Sequence: flip both `rancher.cattle.io` configs to `failurePolicy: Ignore`
only if the secret is currently unwritable (catch-22), `kubectl delete pod -n cattle-system
-l app=rancher-webhook`, wait for ready + ~30 s (leader election + needacert sync), then probe.
Rancher pods need no restart unless their backoff is high — delete them last to reset crashloop
backoff and confirm 0 restarts / no `unknown authority` in the last log lines.

End-to-end probe (safe, no side effects — runs the full admission TLS path):

```bash
kubectl create ns zz-probe --dry-run=server
```

Secrets inventory that matters: `cattle-webhook-tls` (serving pair, mounted by the pod — **and**
the byte-level source of every `caBundle` via needacert), `cattle-webhook-ca` (the CA the webhook's
dynamiclistener uses for on-the-fly `CN=dynamic` SAN issuance; never observed in a bundle), plus
the `tls-rancher-*` family used by Rancher itself.

---

## 7. Custom images with `imagePullPolicy: Never` across node reshuffles

The custom CAPC controller (`capc-controller:main-fix`, ctr-imported locally) hit
`ErrImageNeverPull` the moment its pod rescheduled onto a node that never had the image — a real
risk on any cluster where drains shuffle pods between two workers.

Fix (node-to-node through the mgmt hop; there was no tarball on disk to fall back on):

```bash
# export on a node that has it (node port NNNN via the mgmt hop pattern)
sudo ctr -n k8s.io images export /tmp/img.tar docker.io/library/capc-controller:main-fix
# route via the mgmt host, import on the target node, clean up
sudo scp -i /root/.ssh/id_rsa.cloud -P <src-port> cloud@<vr-ip>:/tmp/img.tar /tmp/     # NOTE sudo: the key is root-owned
sudo scp -i /root/.ssh/id_rsa.cloud -P <dst-port> /tmp/img.tar cloud@<vr-ip>:/tmp/
sudo ctr -n k8s.io images import /tmp/img.tar && sudo rm -f /tmp/img.tar               # /tmp sticky bit needs sudo rm
```

Keep such images on **every schedulable node**, and re-check after upgrades and recoveries.

---

## 8. Smaller gotchas that cost time

| Gotcha | Symptom | Fix |
|---|---|---|
| `kubectl drain --grace-period=30s` | `invalid argument "30s"` | bare integer: `--grace-period=30` |
| awk column math on `kubectl get pods -o wide` | rows with `N (Xs ago)` in RESTARTS shift columns; you delete/inspect the wrong pod | use `-o json \| jq` for node/pod mapping |
| kubectl jsonpath string slicing `[0:40]` | dumps the whole object (100KB+ into your terminal) | use `jq` with `-o json` |
| `helm upgrade --reuse-values` | silently reuses the OLD resolved `image.tag` — chart bump "succeeds" but runs the old image | pass `--set image.tag=<new>` explicitly |
| `helm upgrade` without `-n` | `has no deployed releases` on a release you can see in `helm list -A` | always pass the namespace |
| `pkill -f <pattern>` over SSH | kills your own `bash -c` (it contains the pattern) | kill by PID |
| Rancher `helm-operation-*` pods | bare pods → block every CKS drain (§1) | delete before upgrades |
| Stale helm repo caches | version lookups show old maxima (looked like Cilium 1.20.1 was latest) | `helm repo update` before trusting `helm search` |
| Two KubernetesSupportedVersions with the same semanticversion (e.g. calico + cilium builds) | a sloppy `$(...)` with two UUIDs passes a stray arg and targets the wrong row | select by name, print `name \| id`, use the exact UUID |
| Lossy SSH `Result output:` in mgmt logs | misdiagnosis (looked like a corrupt image tar) | reproduce the step manually on the node to see the real stderr |
| `asyncblock=true` cmk clients | poll wedged jobs forever; `connection refused` after a mgmt restart is the client dying | check `queryAsyncJobResult` server-side |
| CloudStack template name with a trailing space (e.g. `"Ubuntu 26 server nov 26 "`) | CAPC machine create fails `could not get Template ID … Count:0` while `cmk list templates templatefilter=executable listall=true` clearly lists it — CAPC matches names **exactly** | inspect real bytes with `jq -r '.name | @json'`; fix CloudStack-side via `updatetemplate id=<uuid> name="…"` (do not encode invisible bytes in git) |
| `CloudStackMachineTemplate` is immutable (admission webhook `spec.template: Forbidden`) | Fleet bundle goes `ErrApplied` when a GitOps commit edits an existing template's contents | never mutate template objects: add NEW templates + repoint `machineTemplate`/`infrastructureRef` for rolls; if a committed template body must change, change CloudStack instead and revert the commit |
| `resizeVolume` on a ROOT volume | `Failed to resize Root volume. The service offering … has been configured with a root disk size…` — also when passing `serviceofferingid`, also after `scaleVirtualMachine` to a bigger-root offering | pass **both** `diskofferingid=<offering at the target size>` **and** `size=<GB>` in the one `resizeVolume` call (VM stopped); guest partition grows at next boot via `growpart` |
| CSI controller pods `Pending`, "untolerated taint(s)" | not a scheduling bug: kubelet added `node.kubernetes.io/disk-pressure` (e.g. two full image sets on a small root disk after an upgrade) and the controller only tolerates `control-plane` | free space (`ctr -n k8s.io images rm` old versions + `ctr -n k8s.io content prune references`), then clear the stale taint `kubectl taint node <n> node.kubernetes.io/disk-pressure-` |
| New template's first deploy hangs in `Starting` forever (KVM + NFS pools) | the pool-seed `cp -f` shows in `ps` but the dest file stays 0 bytes; `/proc/<pid>/stack` parks in `handle_async_copy → nfs42_proc_copy` — GNU `cp` uses `copy_file_range`, and the NFSv4.2 server-side-copy callback deadlocks across loopback-NFS mounts. Agent restarts do NOT help (they just kill a wedged, never-finishing copy) | seed by hand: `dd if=<secondary>/template/tmpl/<a>/<id>/<file> of=<pool>/<template-uuid> bs=8M conv=fsync` (plain `dd` reads at ~2 GB/s), verify `sha512sum` against the template's recorded checksum, then INSERT a `template_store_ref` row (`store_id=<storage_pool.id>`, `store_role='Primary'`, `download_state='DOWNLOADED'`, `state='Ready'`, `install_path=<template-uuid>`) — that row is the skip-gate; do it for **every** primary pool |
| `updateTemplate details[0].key=… details[0].value=…` | stores a garbage map `{"key":…,"value":…}` (real entries render as `{"name":"value"}`); `details[rootDiskController]=…` fails with HTTP 430; `spec.details` on a CloudStackMachineTemplate is immutable (`Forbidden: details`) | set `details` at template registration (UI/API) — or for machine templates: create a fresh CloudStackMachineTemplate clone with `details` at creation and repoint the KCP/MD `infrastructureRef` |
| CAPC deletion stuck: controller logs `Deleting instance` in a loop | the CloudStackMachine keeps finalizer `cloudstackmachine.infrastructure.cluster.x-k8s.io` forever because its VM was destroyed out-of-band (destroy returns "not found" and CAPC retries forever); KCP/MD roll stalls behind the zombie | confirm the VM is really gone (`cmk list virtualmachines listall=true`), then release the finalizer: `kubectl patch cloudstackmachine <n> --type=merge -p '{"metadata":{"finalizers":null}}'` |
| CAPRKE2 worker Machine never joins (`InspectionFailed`, no node) | the worker's bootstrap secret `server:` field = the **current CP's internal IP at machine-creation time** (not `controlPlaneEndpoint`); if the CP is replaced/retired before the worker joins, the join target is a dead supervisor (check the old CP VM's IP against the secret) | delete the orphaned Machine; the MachineDeployment recreates it with a fresh bootstrap secret pointing at the live CP. Expect this race on any CP roll that overlaps worker churn |

---

## 9. Recovery cookbook (quick copy-paste)

```bash
# Is anything of the upgrade still alive on a node?
sudo ps aux | grep -E '[k]ubeadm|[u]pgrade-kubernetes'

# See exactly what a drain is blocked by
kubectl drain <node> --dry-run 2>&1 | tail -5

# What is CloudStack really doing?
ssh <mgmt> 'sudo grep -E "KubernetesClusterUpgradeWorker" /var/log/cloudstack/management/management-server.log | tail -5'
cmk queryAsyncJobResult jobid=<uuid> -o json | jq '{status: .jobresult.jobstatus, errortext: .jobresult.errortext}'

# Phantom ISO state
for vmid in <uuid>...; do cmk detachIso virtualmachineid=$vmid; done

# Wedged job / stuck Upgrading state
cmk stop kubernetescluster id=<cluster-id> && cmk start kubernetescluster id=<cluster-id>

# Webhook health in one line
kubectl create ns zz-probe --dry-run=server && kubectl auth can-i get validatingwebhookconfigurations \
  --as=system:serviceaccount:cattle-system:rancher-webhook

# Finish a half-applied Cilium helm release (after webhook heals)
helm upgrade --install cilium cilium/cilium --version <ver> -n kube-system \
  --set kubeProxyReplacement=true --set k8sServiceHost=<cp-ip> --set k8sServicePort=6443 --take-ownership
```

---

## 10. Ordering rules that held up

1. **Backups first, after the last config change** — rancher-backup with
   `resourceSetName: rancher-resource-set-full`. Chart gotchas: there is no `default-restore-set`;
   the operator refuses to run without a storage target (`persistence.enabled=true` AND
   `persistence.storageClass=<default SC>` — the chart's default `storageClassName: ""` never
   binds); the operator image is distroless (no `ls`/`tar` → `kubectl cp` fails — use a busybox
   helper pod pinned to the same node for RWO PVCs) and copy the tarball off-cluster.
2. Fix admission/webhook health BEFORE chart upgrades — `failurePolicy: Fail` turns a sick
   webhook into cluster-wide write denial, and it blocks the very tools you need for the fix.
3. Fix CNI before apps — `0/1` readiness everywhere is a sandbox/CNI symptom first.
4. Clear bare pods before every upgrade attempt; they are cheap to remove and the only hard
   drain blocker.
5. Don't stack re-triggers while orphans may be alive — each retry wedges the next (§2).
6. Let each stage settle and verify (probe + identity checks) before the next; almost every
   hour lost in this incident was a *second-order* effect of a fix applied on top of an
   unverified state.

---

## 11. Two upgrades later: fixed vs. recurring tax

Honest ledger after back-to-back painful upgrades (1.35→1.36.2 and 1.36.2→1.37.3). `kubeadm`
itself broke nothing in either; ~90% of the pain was the ecosystem around the cluster.

**Fixed structurally (won't recur):**

- Per-cluster ISOs — eliminated: `k8sServiceHostRef` makes one ISO per Kubernetes version serve
  every cluster (§5). The per-cluster cost is one ConfigMap, once, ever.
- Webhook TLS incoherence — the three artifacts now share one CA anchor (§6b), which survives pod
  restarts and both publishers' re-publishes.
- Root-disk sizing — a control plane carrying two image sets does not fit in 20GB. Give new
  clusters 30GB+ roots from birth; the gotcha table covers the resize if caught late.
- Every failure mode above is greppable by its exact error string in this document.

**Recurring tax (will hit every upgrade until fixed upstream):**

- **CloudStack's SSH executor ceiling (~203s) vs. `upgrade-kubernetes.sh` (3–4 min cold).** With
  cold image caches the node script cannot fit; the orphan/`Text file busy` cascade of §2 is then
  guaranteed on the control plane. The warm-cache endgame usually squeaks through, but the manual
  `nohup` run per node remains part of the workflow. **Upstream issue candidate for
  `apache/cloudstack`:** lengthen (or parametrize) the SSH command timeout used by
  `KubernetesClusterUpgradeWorker` for per-node upgrade commands.
- **Latent node damage resurfaces at upgrade time** — drains finally schedule pods onto nodes
  nobody has used in months, exposing long-corrupt layers (exactly reproducible SIGBUS/exit 135
  on one node, fine on another, with byte-identical image content and clean hardware logs). The
  diagnostic recipe that isolates it: run the container's real entrypoint at node level with the
  pod's exact args and **capture the exit code without pipes** (`ctr run … > file 2>&1; echo $?` —
  `ctr run` pipes mask everything), pin the workload to another node as the split test, and use a
  re-`import`'s `total: 0.0 B` as proof the content is byte-identical (dedup hit). Reboot the node
  before blaming the image.
