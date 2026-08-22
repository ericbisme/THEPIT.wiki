# k8s-node1 storage inventory

Observed while node1 ran the Flatcar PXE NFS canary on 2026-08-15. This is a
read-only inventory; no partition, filesystem, or LVM metadata was changed.

## Storage contract

`bulk_storage` is **irreplaceable data**. It is a single physical 1.8 TiB disk
(`sda`) allocated entirely to one LVM physical volume, volume group, and XFS
logical volume. It has no free extents and no observed local redundancy. The
host alone therefore cannot meet a zero-loss objective: a separately stored,
monitored backup with a tested restore is required before any change that could
affect this disk. Flatcar must never be installed to, format, partition, or use
this disk for its writable root.

`k8s_storage` is a separate 401.5 GiB XFS logical volume on `sdb3`. It is the
future NFS-backed Kubernetes PV/PVC filesystem, not the place for node-local
K3s state. The operator declared its historical contents disposable on
2026-08-15. Do not delete them merely to bootstrap the cluster; a new PV root
can be introduced in the existing free space and deletion remains a separate,
explicit destructive change.

## Physical and logical layout

| Physical device | Partition / LVM | Size | Current purpose | Change policy |
| --- | --- | ---: | --- | --- |
| `sda` (Seagate `ST2000LX001-1RG1`) | `sda1` → `bulk_storage/bulk_storage` (XFS) | 1.82 TiB | `/mnt/bulk_storage`, 435 GiB used / 1.4 TiB free | Never alter without a verified restore path. |
| `sdb` (Samsung SSD 850) | `sdb1` (XFS) | 300 MiB | Legacy CentOS boot filesystem; unmounted | Preserve until legacy OS recovery has survived a real usage cycle. |
| `sdb` (Samsung SSD 850) | `sdb2` → direct XFS `FLATCAR_ROOT` | 64 GiB | Flatcar writable root | Local root for K3s state, image cache, logs, and node-local data. |
| `sdb` (Samsung SSD 850) | `sdb3` → `k8s_storage/k8s_storage` (XFS) | 401.5 GiB | `/mnt/k8s_storage`, 230 GiB used / 172 GiB free | NFS-backed PV/PVC filesystem; historical contents are operator-declared disposable. |

All three volume groups have zero free extents. There is no safe LVM allocation
available for Flatcar or K3s until a reviewed data migration/reclamation plan
exists.

SMART is not presently observable from the PXE image because it does not ship
`smartctl`. Add out-of-band SMART collection (for example, from Porter or the
legacy OS via a read-only collector) before relying on this disk for continued
irreplaceable-data service.

## Data classification

### `/mnt/bulk_storage`

This is the protected data volume. Its largest top-level consumers are
`mediaserver` (241 GiB), `pum-cs` (158 GiB), `peoplesoft-nfs` (13 GiB),
`archive` (11 GiB), `linux` (6.8 GiB), and OS image trees. It also contains
UniFi backups (34 MiB). Names alone do not establish backup coverage; do not
quarantine or delete any part of this volume until the backup inventory and a
restore drill are documented.

### `/mnt/k8s_storage`

This contains historical but potentially valuable Kubernetes/application state:

- `oradata` (~19 GiB): Oracle data; treat as a database recovery artifact, not
  as an ordinary file copy.
- `unifi-data` (~495 MiB): historical UniFi controller MongoDB data.
- `calibre-config` and `traefik-acme`: low-volume application configuration and
  certificate state.
- `dynamic_pvclaims`: old NFS dynamic-provisioner data. It contains live-named
  and archived PVC directories, especially Loki and Prometheus data with very
  large file counts, plus archived Harbor, Plex, Pi-hole, Oracle, and UniFi
  PVCs. Its size scan exceeded the 45-second inventory limit, so its contents
  need a dedicated retention classification before deletion.

The retired 64 GiB CentOS root was mounted once read-only for inventory and
then unmounted. It contains a conventional legacy OS tree (`/etc`, `/var`,
`/usr`, `/root`, and `/mnt`) and remains a recovery artifact.

## Flatcar filesystem model

Node1 is **not installed to disk**. Its current kernel command line loads the
Flatcar PXE kernel and image from Porter. The writable root is a 16 GiB tmpfs
(roughly half of this host's 32 GiB RAM); `/etc`, `/var`, `/run`, container
images, logs, and K3s's default data directory would all be ephemeral and
memory-backed unless explicitly redirected. Ignition re-creates its configured
files and units at each PXE boot.

The familiar Flatcar A/B `USR-A` and `USR-B` scheme applies to an **installed
Flatcar OS disk**, not this RAM-only PXE boot. An installed system has a
read-only, dm-verity-protected `/usr` in one USR slot and writes an update to
the inactive slot; the bootloader switches slots on reboot and retains the old
one for rollback. In PXE mode, the update mechanism is Porter's verified
`flatcar/current` artifact plus an intentional reboot. The node's
`update-engine` is disabled/inactive, correctly avoiding a misleading local
disk update path.

References: [Flatcar disk layout](https://www.flatcar.org/docs/latest/devguide/sdk-disk-partitions/),
[PXE booting](https://www.flatcar.org/docs/latest/installing/bare-metal/booting-with-pxe/), and
[PXE update strategy](https://www.flatcar.org/docs/latest/updates-releases/releases/update-strategies/).

## Next safe increment

Prepare a RAM-root recovery PXE profile, then explicitly remove the retired
single-PV `root_vg01` LVM layer and reformat only `sdb2` as direct XFS labeled
`FLATCAR_ROOT`. The test must prove that a sentinel under the new root survives
a PXE reboot. Keep `bulk_storage` untouched and keep `k8s_storage` dedicated
to NFS PV/PVCs.

The PXE Ignition profile is applied on every boot. Files placed on the
persistent Flatcar root must explicitly set `overwrite: true` where required;
otherwise Ignition correctly stops rather than replacing an existing file.

**Verified 2026-08-15:** The retired `root_vg01` LV/VG/PV on `sdb2` was removed
after an explicit operator approval, and only `sdb2` was recreated as direct
XFS labeled `FLATCAR_ROOT`. `sda1`/`bulk_storage` and
`sdb3`/`k8s_storage` remained intact. Flatcar PXE initially could not use the
LVM logical volume as root because its early initramfs did not include LVM
userspace; using the direct filesystem label avoids unstable device-letter
ordering. A first local-root boot wrote the canary marker; a second local-root
boot completed successfully with the original marker timestamp intact.
