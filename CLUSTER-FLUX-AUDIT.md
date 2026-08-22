# `cluster-flux` migration-reference audit

Audited 2026-08-14 at `/home/bolinger/projects/github.com/ericbisme/cluster-flux`.

## Verdict

`cluster-flux` is a substantially better **historical reference** than
`k8s-thepit`: it has commit history, encrypted SOPS secret manifests, workload
definitions, and previous operational fixes. It is **not** a safe deployment or
in-place upgrade base for THEPIT's Flatcar/K3s rebuild. Preserve it read-only
until every required workload has been migrated into a new Flux v2 layout.

Its worktree is currently dirty (modified workload/secrets files and one
untracked cert-manager secret manifest). Those changes predate this audit and
were not inspected, staged, reset, or modified.

## Flux boundary

The repository bootstraps Flux Legacy v1 from `github.com/fluxcd/flux//deploy`
without a pinned revision and deploys Helm Operator `1.0.1`. Its workloads use
the `helm.fluxcd.io/v1` `HelmRelease` API and Flux-v1 automation annotations.
Flux v1 and Helm Operator are archived/end-of-life; their API is not the Flux
v2 API. Current Flux is v2.9.3.

The old objects cannot simply be applied to Flux v2. Flux v2 requires a
`flux-system` bootstrap with its own `GitRepository` and `Kustomization`, then
modern `HelmRepository`/`HelmRelease` resources. Flux v2's server-side apply
validates a Kustomization atomically, so an invalid legacy object would block
the whole reconciliation unit.

## Kubernetes compatibility blockers

| Source material | Why it cannot be reused directly |
| --- | --- |
| `helm.fluxcd.io/v1` HelmReleases | Flux v1/Helm Operator API; unsupported by Flux v2. |
| `config/crd/flux-helm-release-crd.yaml` | Uses `apiextensions.k8s.io/v1beta1`, removed in Kubernetes 1.22. |
| `workloads/helm-operator.yaml` | Uses `rbac.authorization.k8s.io/v1beta1`, removed in Kubernetes 1.22, and deploys archived Helm Operator. |
| Flux-v1 image-update annotations | Ignored by Flux v2; modern image automation needs explicit `ImageRepository`, `ImagePolicy`, and `ImageUpdateAutomation` resources. |
| historical charts | Pinned to old chart versions (for example Traefik 1.87.2, cert-manager 1.4.0, MetalLB 2.0.4, metrics-server 2.11.1) and use old schemas. Do not bulk upgrade them. |

## Workload migration assessment

| Category | Historical value | New-cluster disposition |
| --- | --- | --- |
| Plex and Calibre | Useful workload, volume, ingress, and operational-history reference. | Rebuild one at a time with current pinned chart/image versions and NFS-backed storage. |
| Prometheus, Loki, Grafana dashboards, exporters | Valuable observability reference, including UniFi/APC dashboards. | Reintroduce after the base cluster works; first define retention, storage, and alert routing that survives a Porter outage. |
| cert-manager / Route 53 | Shows prior DNS-01 intent and encrypted secret pattern. | Migrate only when public ingress is consciously needed. Keep Route 53 credentials encrypted and least-privileged. |
| Traefik, Contour, MetalLB | Overlapping ingress/load-balancer experiments. | Choose one ingress controller and add MetalLB only if a concrete LoadBalancer need remains. Do not run Traefik and Contour by default. |
| Pi-hole, UniFi controller, MongoDB, OpenVPN | Prior attempt to cluster household-critical infrastructure. | Do not migrate initially: Pi-hole and the live UniFi controller must remain independent of the cluster; remote access stays outside it. |
| NFS subdir provisioner and `hostPath` PVs | Captures prior node1 paths. | Rebuild only after Flatcar node1 activates its existing volumes and NFS has passed a recovery test. Prefer explicit NFS PVs for irreplaceable/config data over node-local `hostPath`. |
| Harbor, Oracle DB, NUT exporter | Disabled or experimental historical workloads. | Keep quarantined; no migration without an explicit service target and backup/restore design. |

## Initial-cluster exclusion and retention list

This is a first-increment decision, not a delete list. Leave the historical
manifests and data in place through a real usage cycle; some consumers may be
infrequent or undocumented.

| Decision | Legacy workloads / volumes | Rationale |
| --- | --- | --- |
| **Do not migrate** | Flux v1 bootstrap, Helm Operator, Flux-v1 CRD, `metrics-server`, empty `dns.yaml`, `unifi-controller`, `unifi-mongodb`, `unifi-certificate`, `pihole-cloudflared`, `unifi-backup`, `unifi-mongodb` volumes | Flux v1 is obsolete; K3s packages CoreDNS and metrics-server; UniFi and Pi-hole now run independently and must not depend on Kubernetes. |
| **Do not migrate initially** | Contour, legacy Traefik chart and Traefik ACME volume, MetalLB, cert-manager / Route 53 issuers, OpenVPN intent | These are public-exposure or networking decisions. K3s already packages Traefik unless deliberately disabled; choose one ingress path only, and add certificates, LoadBalancer IPs, or remote access only for a concrete need. |
| **Defer / prove consumers** | kube-prometheus-stack, Loki, Grafana dashboards, external node exporter, Pushgateway, APC SNMP exporter, UniFi poller, Mosquitto, NFS subdir provisioner | Useful capabilities, but they add storage, credentials, alert routing, or household integrations. Reintroduce only after Flux and NFS work, with a stated signal/consumer and retention target. |
| **Preserve as application intent** | Plex, Calibre and their config/media paths | These are likely first applications to restore, but use newly pinned charts/images and explicit NFS PVs. Do not reuse the old `hostPath` PV definitions. |
| **Quarantine** | Disabled Harbor, Oracle DB, disabled NUT exporter | No current service target. Harbor adds a registry/database/backup burden; Oracle has licensing and data-recovery implications; NUT monitoring belongs on the host until a cluster monitoring need is proven. |

K3s packages CoreDNS, Traefik, local storage, and metrics-server by default.
For THEPIT, begin with the packaged metrics-server and decide explicitly whether
to retain or disable packaged Traefik before bootstrapping Flux. Do not deploy
the legacy standalone metrics-server or Traefik chart alongside their
K3s-managed counterparts.

The old volume configurations require the same treatment. `plex-config`,
`media`, `calibre-config`, and `books` identify valuable paths but use
node-local `hostPath` objects while declaring shared access. Preserve the data,
then recreate their claims as NFS-backed PVs after node1's NFS exports have
passed a recovery test. `unifi-*` and `traefik-acme` volumes are excluded with
the workloads they supported.

## Recommended use

Use this repository as a read-only source while creating a clean, committed
Flux v2 structure in THEPIT (or a new dedicated repository):

```text
clusters/thepit/flux-system/   # Flux bootstrap output
infrastructure/                # storage, observability, optional ingress
apps/                          # isolated, version-pinned workloads
```

Bootstrap Flux v2 only after the three K3s server nodes are healthy. Migrate a
single low-risk workload first; do not make the household DNS, UniFi controller,
or remote-access path dependent on the cluster.

References: [Flux Legacy migration](https://fluxcd.io/flux/migration/),
[Flux v1-to-v2 migration procedure](https://fluxcd.io/flux/migration/flux-v1-migration/),
[Flux releases](https://github.com/fluxcd/flux2/releases), and
[Kubernetes deprecated API migration guide](https://kubernetes.io/docs/reference/using-api/deprecation-guide/).
