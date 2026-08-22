# Legacy Kubernetes repository audit

Audited 2026-08-14 against `/home/bolinger/projects/github.com/ericbisme/k8s-thepit`.
This is an evidence-based audit of source material, not proof of a running cluster.

## Verdict

**Do not bootstrap or apply this repository.** It is an uncommitted, partial
collection of manifests from the prior cluster—not a Flux repository and not a
safe starting point for the Flatcar/K3s rebuild. Preserve it as historical
application and storage intent, then create a new, committed GitOps layout and
migrate each workload deliberately.

## Measured state

- Git `master` has **no commits**; all content is untracked. Flux cannot use it
  as a durable desired-state source.
- There are no Flux resources or bootstrap material: no `GitRepository`,
  `Kustomization`, `HelmRepository`, `HelmRelease`, `flux-system`,
  `kustomization.yaml`, or Flux CLI bootstrap output.
- `common-config.yaml`, all three `course-*.yaml` files, `dns.yaml`,
  `openvpn.yaml`, and Calibre's `values.yaml` are empty.
- The installed local validation clients are from 2021 (`kubectl` v1.20.7 and
  Helm v3.2.0), and no cluster API context was available. They cannot validate
  compatibility with the intended modern K3s cluster.
- A Plex claim token is committed in plaintext in `applications/thepit/plex/values.yaml`.
  Its value is intentionally not repeated here. Treat it as exposed: revoke or
  rotate it before any use, then remove it from Git history or retire this
  repository. Do not move it to the new GitOps repository.

## Component audit

| Area | Evidence | Assessment / required action |
| --- | --- | --- |
| Flux | No Flux objects or version pin exists. Current Flux release is v2.9.3. | Build a new Flux v2 bootstrap in a committed repo; pin and document the bootstrap version. |
| Traefik | Only an unversioned historical values file exists. Its keys (`ssl`, `cpuRequest`, `dashboard.domain`, legacy ACME settings) are not a modern Traefik chart contract. | Do not reuse the values file with current Traefik. Decide whether ingress is needed at all; if so, use a pinned current chart and a fresh values schema. The dashboard must be authenticated or remain private. |
| MetalLB | Only an old `configInline.address-pools` Layer 2 values fragment exists; no chart version or CRDs. | Do not revive it as-is. Modern MetalLB uses explicit `IPAddressPool` and `L2Advertisement` resources. Re-evaluate the `.128-.254` range against DHCP reservations and only add MetalLB if LoadBalancer IPs are actually needed. Do not restore historical BGP without a current router design. |
| Plex | Values name `plexinc/pms-docker:plexpass` (moving tag); disabled `kube-plex` references `latest`; the chart/repository/version is absent. It pins scheduling to node2 and has the exposed claim token. | Rebuild as a normal, pinned Plex deployment. Use a secret manager or a one-time out-of-band claim token; do not use `kube-plex` unless its distributed-transcoding model is consciously revalidated. |
| Calibre | Storage/RBAC prerequisites exist but application values are empty; no chart/release reference exists. | Treat as incomplete. Define the application, image/chart, health checks, backup scope, and storage model before migration. |
| PVC/PV storage | The PVs use `hostPath` while declaring RWX/ROX access. Plex and Calibre paths are historically exported from node1 but workloads are not reliably bound to that host. | `hostPath` is node-local; access modes do not make it shared. For this design use explicit NFS-backed PVs (or carefully scheduled local PVs) with the NFS server and backup/recovery policy established first. |
| PSP RBAC | RoleBindings reference `psp:privileged` and `psp:quasirestricted`. | Obsolete: PodSecurityPolicy was removed in Kubernetes 1.25. Remove these bindings from the new design and use namespace Pod Security Admission labels plus workload-specific `securityContext` where needed. |
| DNS/OpenVPN | Files are empty. | No workload/configuration exists to migrate. Keep remote access outside the cluster initially; DNS stays on Pi-hole/UniFi infrastructure. |

## Version facts

- Flux v2.9.3 was the current release when audited. It is **not** present in the
  repository.
- Traefik's current chart line is 40.x / Traefik Proxy 3.x. The historical
  values file lacks a chart version and cannot be validated or safely applied
  to it.
- MetalLB's current chart release is 0.16.1. Its documented modern configuration
  model is materially different from this historical `configInline` fragment.
- No version can be established for Plex or Calibre because there is no chart
  source or release metadata. `plexpass` and `latest` are intentionally moving,
  not versions.

## Recommended recovery sequence

1. Revoke the exposed Plex claim token. Keep secrets outside Git from the first
   commit onward.
2. Create a new committed Git repository layout: `clusters/thepit`,
   `infrastructure`, and `apps`; bootstrap pinned Flux into `flux-system` only
   after the three K3s servers exist.
3. Start with no ingress controller, MetalLB, BGP, VPN, or application. Verify
   Flux reconciliation and a deliberately trivial workload first.
4. Implement NFS storage explicitly and perform a mount/recovery test before
   any media workload. Node1 remains a deliberate single-storage-node failure
   domain.
5. Reintroduce Plex, then Calibre, one at a time with pinned image/chart
   versions, probes, resource limits, backups, and a documented rollback.

References: [Flux releases](https://github.com/fluxcd/flux2/releases),
[Traefik chart](https://artifacthub.io/packages/helm/traefik/traefik),
[MetalLB releases](https://github.com/metallb/metallb), and
[Kubernetes PodSecurityPolicy removal](https://kubernetes.io/docs/concepts/security/pod-security-policy/).
