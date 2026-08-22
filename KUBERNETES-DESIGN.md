# Kubernetes rebuild design

## Decision

Rebuild THEPIT Kubernetes as a three-server K3s cluster. The first increment is
`k8s-node1` alone; it intentionally starts embedded etcd with `cluster-init` so
the later Porter and node2 servers can join the same durable control-plane
rather than creating independent SQLite clusters.

| Host | Planned role | Operating-system model | Constraint |
|---|---|---|---|
| `porter` | K3s server, embedded-etcd member, carefully selected workloads | Existing Fedora host; unchanged as an operator, syslog, and recovery host | Its host-native recovery/observability services are never moved into Kubernetes. |
| `k8s-node1` | K3s server, embedded-etcd member, storage server, workloads | Flatcar Container Linux, dedicated bare metal | Local storage is a single failure domain, not shared or highly available storage. |
| `k8s-node2` | K3s server, embedded-etcd member, workloads | Flatcar Container Linux, dedicated bare metal | No declared shared storage role. |

Three K3s servers provide an odd embedded-etcd quorum: one server may be unavailable while the
Kubernetes control plane remains operable. This does **not** make applications that use node1's
storage highly available.

Use Flatcar on the dedicated nodes because it is a small, immutable, container-focused OS with
Ignition provisioning and supported bare-metal PXE/iPXE operation. It is not mixed with the old
CentOS installation. Porter remains a normal Fedora host, not a hypervisor and not a Flatcar node.

The cluster is an experiment/convenience tier initially. DNS, routing, UniFi management, syslog,
backups, and household automation must remain independently recoverable outside the cluster.

## Storage contract

`k8s-node1` is the intentional storage server. This is acceptable for media and convenience
services when the service-level objective is recovery, not uninterrupted availability.

The desired storage separation is:

| Filesystem | Intended access | Intended use |
|---|---|---|
| `FLATCAR_ROOT` (direct XFS on 64 GiB `sdb2`) | node-local only | Flatcar writable root, K3s server/agent state, container image cache, logs, and kubeconfig. |
| `/mnt/k8s_storage` (401.5 GiB on `sdb3`) | NFS PV/PVC storage | Kubernetes application volumes only. |
| `/mnt/bulk_storage` (1.82 TiB on `sda1`) | separately controlled NFS access | protected bulk media/data; never Flatcar or K3s local state. |

The legacy manifests declare `hostPath` PersistentVolumes rooted at the old paths. That works only
when a workload is pinned to node1 and is not a portable ReadWriteMany design. The rebuild should
export `/mnt/k8s_storage` through a deliberately configured NFS service; it must not preserve
misleading `ReadWriteMany`/`ReadOnlyMany` claims backed by `hostPath`.

The operator has declared the historical contents of `/mnt/k8s_storage` disposable. They need not
be deleted to bootstrap K3s because a new PV root can be created alongside them; delete or
reformat only in an explicit, separate destructive change. The legacy CentOS LVM root on `sdb2`
was deliberately retired and converted to direct XFS `FLATCAR_ROOT` on 2026-08-15.

## PXE and immutable-node model

Porter currently has active socket-activated TFTP on UDP 69 and its TFTP tree contains per-MAC
boot records for node1 and node2. This proves Porter can serve TFTP files, but does **not** prove
that UniFi DHCP currently directs either node to Porter.

The existing node records load CentOS installers and fetch their Kickstart files from the historical
address `192.168.10.125`; historical Porter `/etc/hosts` snapshots identify that address as
`porter`. Historical UniFi documentation also records THEPIT PXE/TFTP values at that address.
Porter is now on `192.168.10.125`, while node1 is `.126` and node2 is recorded as `.127` on THEPIT.
This is strong historical evidence that Porter was the PXE HTTP/TFTP host at `.125`, but it is not
evidence that UniFi DHCP still directs clients there today.

Reusing `.125` as a DHCP reservation for Porter is the preferred compatibility candidate if Porter
is intentionally given a VLAN 10 interface. Verify the switch-port VLAN/trunk design, current DHCP
options, firewall scope, and a local-console rollback first: adding or changing Porter's network
interface can strand the operator and PXE service together. Do not enable a second DHCP service on
Porter.

The desired boot flow is:

```text
UniFi DHCP (only DHCP authority) -> Porter TFTP/iPXE -> version-pinned Flatcar image
                                                    -> version-pinned Ignition configuration
```

PXE does not mean that all Kubernetes state disappears on every reboot. The immutable OS may be
re-fetched at boot, while Flatcar uses `root=LABEL=FLATCAR_ROOT` as its local writable root. K3s
then uses its default `/var/lib/rancher/k3s` path on that filesystem for the node-local container
runtime and embedded-etcd state. This is a PXE image plus local root design, not an installed
Flatcar disk: it does not create Flatcar's A/B USR update slots. Keep a RAM-root PXE profile as
the recovery path until persistence across reboot is proven.

Porter mirrors Flatcar Stable locally. A daily synchronization downloads the kernel and initramfs,
verifies the official Flatcar signatures against the pinned signing-key fingerprint, publishes a
new `current` link only after verification, and retains old verified releases for rollback. A node
therefore applies the newest successfully mirrored Stable release at reboot without needing WAN
access during its boot. The mirror does not alter any DHCP option or existing MAC-specific PXE
configuration; a reviewed node-specific boot configuration and Ignition file are prerequisites.

Porter is an upstream dependency of network boot. Keep a documented local-disk or removable-media
recovery path so a Porter outage cannot make a node unrecoverable.

## GitOps decision

Use **Flux**, without an in-cluster UI. Codex and the operator change reviewed configuration in
Git; Flux reconciles that declared state. Flux is preferred over Argo CD here because no human UI
workflow is required, and a second interactive control surface would make Git less authoritative.

The historic `k8s-thepit` repository is an uncommitted working tree, not yet a durable source of
truth. Its top-level course files are currently empty; the remaining material includes Plex,
Calibre, MetalLB, Traefik, OpenVPN, and DNS configuration. Import workloads incrementally after
source review, secret handling, image version pinning, storage migration, and explicit network
exposure review. Do not resurrect legacy MetalLB/BGP or public forwarding by copying manifests.

## Delivery sequence

1. Resolve node2's reported boot-disk failure, preserve any required data, then collect a read-only
   hardware/storage inventory.
2. Completed: retire the legacy CentOS LVM root and create direct XFS `FLATCAR_ROOT` on `sdb2`
   after verifying PXE/RAM-root recovery; leave `sda1` and `sdb3` untouched.
3. Commit the legacy workload repository or migrate selected manifests into THEPIT so Git has an
   actual history before Flux is bootstrapped.
4. Build version-pinned Flatcar/Butane or Ignition and iPXE artifacts in Git; test one node using
   a non-destructive boot path first.
5. Verify the current UniFi DHCP boot options, update only the intended THEPIT network, and test
   node1/node2 PXE boot plus local recovery.
6. Bootstrap K3s servers one at a time with their default local state on the Flatcar root,
   validate embedded-etcd snapshots and a restore procedure, then install Flux from a pinned release.
7. Restore workloads in dependency order: ingress/DNS and observability first, then one
   noncritical workload, then stateful services after their backup/restore tests pass.

### Current bootstrap profile

On 2026-08-15, the reviewed first-server PXE profile was staged for node1; it
does not reboot the node. It pins `v1.36.3+k3s1` by the upstream AMD64
SHA-256 `2f98a9f8fe5782479ee2d54e70a1b10a7f6fd4cae8d38ed3098452dc6eed76b5`.
Porter mirrors that exact binary at
`/var/www/html/k3s/v1.36.3+k3s1/k3s`. The node verifies that hash before
installing `/opt/bin/k3s`; after a successful initial download, it can reboot
and start the same verified local binary if Porter is temporarily unavailable.

The default node1 PXE menu entry now loads the persistent `FLATCAR_ROOT`
profile and starts K3s as an embedded-etcd server. It deliberately disables
K3s's bundled Traefik and ServiceLB, leaving ingress and load-balancing as
later explicit GitOps choices. The 10-second PXE menu still offers the known
good RAM-recovery profile. The K3s server token is generated on first start at
`/var/lib/rancher/k3s/server/token`; it is an administrator/recovery secret,
must not enter Git or command output, and will be placed in the configured
secret store before any additional server joins.

This profile is ready for one attended reboot and control-plane verification.
Only after `k3s-node1` reports `Ready` and its persistent-root reboot is
confirmed should firmware be changed to prefer network/PXE boot. The rollback
is selecting RAM recovery from the PXE menu or restoring Porter's Ansible-made
backup of the MAC-specific menu. No operating-system installation, DHCP
change, storage migration, or legacy workload restoration occurs here.

**Bootstrap correction:** Flatcar's Ignition implementation applies a unit's
`enabled: true` through systemd presets. Since the custom `k3s.service` has no
Flatcar preset, that operation writes the unit but does not create its
`multi-user.target.wants` link. The profile therefore manages that symlink
explicitly. This was found during the first autonomous PXE boot; storage,
Ignition fetch, and the persistent root all succeeded.

The first K3s start also exposed an escaping issue in the checksum command:
first its newline was literal, then systemd expanded printf's percent
specifiers before the shell received them. The profile now uses shell echo to
generate the simple checksum record, avoiding both parsing layers. No K3s
binary, etcd state, or workload data was written during either failed start.

**Verified bootstrap:** The corrected profile booted autonomously through the
BIOS PXE-first order on 2026-08-15. `k3s-node1` is `Ready` as the
control-plane and embedded-etcd member; the API `/readyz` endpoint is `ok`, and
CoreDNS, metrics-server, and the bundled local-path provisioner are running.
The K3s binary at `/opt/bin/k3s` matches the pinned checksum, and the root is
the persistent `FLATCAR_ROOT` XFS filesystem with roughly 63 GiB free.

K3s created its default `local-path` StorageClass, which is node-local and has
`Delete` reclaim behavior. Do not let a workload use it by accident: before
restoring any workload, introduce the deliberate NFS provisioning policy for
`/mnt/k8s_storage`, then remove or demote this default class in a separate,
reviewed change. No etcd snapshot exists yet; snapshot creation and a restore
drill are the next control-plane durability increment.

## Operator access

The operator workstation uses `kubectl v1.36.3` from `~/.bin/kubectl`, which
precedes the retired system `v1.20.7` binary in `PATH`. Its owner-only
`~/.kube/config` contains the `thepit-k3s` context and connects directly to
`https://192.168.10.126:6443`; the API certificate includes that address as a
SAN. The K3s-generated kubeconfig is administrative credential material and is
not committed to Git. Use `kubectl config use-context thepit-k3s` to select it
explicitly if another cluster configuration is later merged.
