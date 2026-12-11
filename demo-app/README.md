# Demo App — Bank of Anthos

Demo app for exercising CloudStack Kubernetes infrastructure (CSI-backed PVCs, CCM LoadBalancer).

---

# Bank of Anthos — Kubernetes manifests (v0.6.11)
(source: `GoogleCloudPlatform/bank-of-anthos` tag `v0.6.11`, Apache-2.0).

All container images are pinned by **tag + digest** from the public registry
`us-central1-docker.pkg.dev/bank-of-anthos-ci/bank-of-anthos/*:v0.6.11@sha256:…`.

## Contents

| File | Workload |
|---|---|
| `jwt-secret.yaml` | HS256 JWT signing secret (applied first) |
| `config.yaml` | Shared ConfigMap (`USE_DEMO_DATA`, poll intervals) |
| `accounts-db.yaml` | PostgreSQL for accounts (StatefulSet, PVC 10Gi) |
| `ledger-db.yaml` | PostgreSQL for ledger (StatefulSet, PVC 10Gi) |
| `userservice.yaml` | User auth/registration service |
| `contacts.yaml` | Contacts service |
| `balance-reader.yaml` | Read-only balance queries (Java) |
| `ledger-writer.yaml` | Transaction writer (Java) |
| `transaction-history.yaml` | Transaction history (Java) |
| `frontend.yaml` | Web UI + `LoadBalancer` Service |
| `loadgenerator.yaml` | Locust traffic generator |

## Deploy

```sh
kubectl create namespace bank
kubectl apply -n bank -f .
kubectl get pods -n bank
```

The frontend Service is type `LoadBalancer`; the assigned IP shows up in
`kubectl get svc -n bank frontend`.

## Notes for non-GKE clusters

- **Storage**: PVCs request the cluster's **default** StorageClass. On clusters
  without one, either mark your CSI StorageClass as default or set
  `storageClassName: <your-sc>` in `accounts-db.yaml` and `ledger-db.yaml`
  (e.g. `cloudstack-standard` on Apache CloudStack with the CloudStack CSI).
- **Disk offering**: dynamic volume sizes (10Gi) need a StorageClass backed by a
  *custom* disk offering — a fixed-size (e.g. "Small") offering cannot satisfy
  arbitrary PVC sizes.
- **Java services on modern kernels (important)**: the images (verified on
  v0.6.11) bundle Temurin **JDK 17.0.4.1**, which is affected by
  [JDK-8287073](https://bugs.openjdk.org/browse/JDK-8287073) (NPE in
  `CgroupV2Subsystem.getInstance()` -> Spring Boot crashes at the
  `ProcessorMetrics` bean). Upstream has no fix. Add this env var to the three
  Java deployments (`balance-reader`, `ledger-writer`, `transaction-history`)
  until the images ship JDK >= 17.0.5:

  ```yaml
  - name: SPRING_AUTOCONFIGURE_EXCLUDE
    value: org.springframework.boot.actuate.autoconfigure.metrics.SystemMetricsAutoConfiguration
  ```

  (Recommended workaround from [micrometer#2800](https://github.com/micrometer-metrics/micrometer/issues/2800);
  it only disables system metrics binding.)
- **LoadBalancer IPs**: on CloudStack the CCM provisions a public IP + LB rule
  for the frontend service automatically (requires an available public IP).

## Version

- Upstream tag: `v0.6.11` (Spring Boot 3.5.16 stack)
- Base manifests from upstream `kubernetes-manifests/` + `extras/jwt/jwt-secret.yaml`

### Adjustments vs upstream (non-GKE)

- `ENABLE_TRACING: "false"` in all six services — upstream ships `"true"`,
  which onboards Google Cloud Trace (GKE/GCP-only); off-GKE it only errors.
- `ENABLE_METRICS: "false"` in the three Java services (same rationale).
- `SPRING_AUTOCONFIGURE_EXCLUDE` added to the three Java services
  (JDK-8287073 workaround, see above).
- Everything else (GKE ServiceAccount annotations, `environment: development`
  labels, emptyDir databases) is upstream as-is — inert outside GKE.
  Upstream databases are **emptyDir** (ephemeral); swap in a
  `volumeClaimTemplate` for persistence.
