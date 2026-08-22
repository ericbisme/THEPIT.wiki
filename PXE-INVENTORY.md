# PXE and provisioning inventory

Verified from Porter on 2026-08-14. This is an inventory, not an instruction to
boot or reprovision a node. PXE and Ignition can alter disks before remote access
exists; retain the legacy material until a reviewed Flatcar canary succeeds.

## Serving paths

| Path | State | Purpose |
| --- | --- | --- |
| `/var/lib/tftpboot` | **Active** | The systemd TFTP service serves this directory on UDP 69. |
| `/var/www/html` | **Active** | HTTP serves on TCP 80. It holds legacy Kickstarts, CoreOS config, and the CentOS 8.1 mirror. |
| `/tftpboot` | Inactive/legacy | A separate 69 MiB Syslinux/UEFI utility tree. It is not the configured TFTP root. |
| `/var/lib/tftpboot/flatcar` | Staged for node1 canary | Signature-verified Flatcar Stable PXE artifacts. `current` points to `4593.2.5`; only node1's MAC menu references them, and it defaults to local disk. |
| `/var/www/html/flatcar/ignition` | Staged | Contains the generated `k8s-node1-canary.ign`, reachable only from the planned node firewall sources. |

The legacy CentOS 8 mirror occupies 7.2 GiB and the DVD ISO occupies 7.1 GiB.
They are retained as quarantine, not as a supported operating-system source.

## Legacy BIOS PXELINUX entries

The active TFTP tree uses BIOS PXELINUX configurations. MAC-specific names use
the PXELINUX `01-<mac>` convention unless noted. Hardware ownership is only
known where the referenced Kickstart names establish it; unknown MACs must not
be repurposed until matched to physical hardware.

| PXE config | Target / behavior | Referenced assets | Assessment |
| --- | --- | --- | --- |
| `pxelinux.cfg/default` | Fedora CoreOS 30 installer to `/dev/sda`, fetching `/config.ign` | FCOS 30 kernel, initramfs, and metal image are **missing** | Broken fallback, but presently fails before an installation. Replace only in a reviewed cutover. |
| `01-3c-97-0e-67-57-59` | Fedora CoreOS 34 live installation to `/dev/sda`, fetching `config.ign` over port 8000 | FCOS 34 kernel, initramfs, and rootfs are present; no port-8000 listener was found | Unknown device; unsafe/dead path. It would overwrite `/dev/sda` if its configuration endpoint were restored. |
| `OLD-01-00-30-48-94-c6-32` | Fedora CoreOS 30 installer to `sda` | FCOS 30 assets are missing | Explicitly old and broken. |
| `01-00-30-48-94-c6-32` | CentOS 8, `supermicro-centos8.cfg`, plus an ELRepo storage-driver disk | CentOS 8 assets are present | Wipes `/dev/sda`, `/dev/sdb`, and `/dev/sdc` before creating RAID0. Preserve only as historical hardware evidence. |
| `34-e6-d7-47-6c-c0` | Same Supermicro CentOS 8 path | CentOS 8 assets are present | Name lacks the normal `01-` PXELINUX MAC prefix; likely ineffective unless another boot mechanism references it. |
| `01-b8-ae-ed-e9-8c-a4` | Flatcar node1 persistent-root K3s menu | Pinned Flatcar `4593.2.5`, `k8s-node1-k3s.ign`, and RAM recovery Ignition | Identifies live `k8s-node1` (`b8:ae:ed:e9:8c:a4`). The staged default has a 10-second timeout and boots `root=LABEL=FLATCAR_ROOT`, then starts a checksum-pinned K3s server. RAM recovery + SSH remains selectable. The current menu was backed up automatically before replacement; no DHCP setting was changed. |
| `01-d4-be-d9-0b-39-52` | CentOS 8 `node2-centos8.cfg` | CentOS 8 assets are present | Identifies historical `k8s-node2`; destroys its SSD root, then mounts node1 NFS exports. |

The current node1 hardware confirms why the old Kickstart must not be reused:
its data is in existing XFS logical volumes, not disposable installer space.

- `/dev/sda1` → `bulk_storage/bulk_storage` → `/mnt/bulk_storage`
- `/dev/sdb3` → `k8s_storage/k8s_storage` → `/mnt/k8s_storage`
- `/dev/sdb2` → historical CentOS root volume

Node1 exports both data mounts to `192.168.0.0/16`; the old node2 Kickstart
mounts those exports. This is the intended availability compromise, not
enterprise shared storage.

## Historical CoreOS configuration

Two related files exist under the legacy HTTP root:

- `config.fcc`: Fedora CoreOS Config Transpiler YAML, `variant: fcos`, version
  `1.0.0`.
- `config.ign`: its 786-byte Ignition 3.0.0 output.

They create only the `core` user with the existing public SSH key and two
systemd NFS mount units for node1's `/mnt/bulk_storage` and
`/mnt/k8s_storage`. They contain no network configuration, storage layout,
Kubernetes services, passwords, or other secrets.

## Flatcar translation decision

**Translate the intent, not the files.** Flatcar is the active successor to
Container Linux and supports LVM, systemd mount units, Butane, and Ignition v3.
Maintain reviewed human-authored Butane YAML in Git with `variant: flatcar`,
then generate and validate Ignition JSON as a build artifact. Do not hand-edit
JSON or reuse the historical `variant: fcos` file. Flatcar recommends Ignition
v3/Butane for new configurations.

The historical CoreOS source maps directly:

| Legacy intent | Flatcar implementation |
| --- | --- |
| `core` SSH public key | `passwd.users` in a shared Butane base. |
| node2 NFS mounts from node1 | Two named systemd `.mount` units, ordered after network-online and before K3s. |
| First-boot config from HTTP | `ignition.config.url=http://192.168.10.125/flatcar/ignition/<node>.ign` with `flatcar.first_boot=1`. |

The Kickstarts do **not** map one-for-one. Remove their Anaconda-only fields
(package groups, SELinux, Kickstart network directives, `clearpart`, and
`reboot`) and deliberately decide each remaining concern:

| Historical concern | Flatcar decision |
| --- | --- |
| OS root installation | None for the initial design: PXE boots the verified Flatcar image in memory. It must not format node1's existing disks. |
| node1 existing LVM/XFS data | Flatcar auto-activates the existing volume groups. A node1-specific Butane config mounts their stable logical-volume paths read-only. It must not run `vgchange`, `pvcreate`, `vgcreate`, `mkfs`, or partitioning. |
| node1 NFS server | Explicit systemd NFS service and exports, introduced only after a read-only Flatcar canary confirms LVM activation and mount paths. |
| node2 consumption of node1 storage | The two historical NFS mounts can be translated, but only after node1's exports are proven from Flatcar. |
| K3s | A separate, version-pinned systemd unit/configuration increment; do not bootstrap it in the first PXE/storage test. |

Flatcar's official PXE form is a kernel and initramfs plus
`flatcar.first_boot=1` and an `ignition.config.url`. The local mirror already
has those signed artifacts. The non-destructive node1 canary source is now
`ansible/flatcar/node1-canary.bu`; it compiles strictly with the digest-pinned
Butane image in `ansible/flatcar/Makefile` to an ignored Ignition 3.3.0 build
artifact. It adds only the `core` SSH key, hostname, and read-only mount
checks. Flatcar's normal LVM discovery already activates the existing volume
groups, so the canary deliberately does not invoke `vgchange`. It is staged on
Porter and selected only by node1's MAC-specific PXELINUX menu; its 30-second
timeout boots local disk. Node1 successfully retrieved the Ignition document
over HTTP and the menu/kernel over TFTP; the retrieved kernel SHA-256 matched
Porter's source artifact.

**Verified 2026-08-15:** node1 booted the `readonly-mounts` profile and both
existing XFS logical volumes mounted at their intended paths with `ro,nosuid,
nodev,noexec`. `thepit-storage-canary.service` completed successfully; NFS,
K3s, and K3s-agent were inactive and no `/etc/exports` file existed. This
confirms safe discovery and read-only access to the legacy data, not write
safety or NFS/Kubernetes readiness. The earlier reboot occurred with a
redundant, early-boot `vgchange` unit present. That unit is the leading
hypothesis, but not a proven single cause because the profiles also differed;
it remains removed because it adds no needed behavior.

## Prepared NFS-only increment

`ansible/flatcar/node1-nfs-readonly.bu` was staged and booted successfully on
2026-08-15. It preserves the read-only XFS mounts and enables only the packaged
`nfs-server.service`, ordered after both mounts. Both paths are exported
read-only with `root_squash` to Porter (`192.168.10.125`), node1
(`192.168.10.126`), node2 (`192.168.10.127`), and the trusted laptop network
(`192.168.1.0/24`). It intentionally does not preserve the legacy `/16` scope
or `no_root_squash`, and it does not enable K3s. A client mount/access test is
required before considering a write-capable NFS profile. Porter successfully
mounted both paths using NFSv4.2 with `ro`; each temporary test mount was
unmounted immediately after listing its top-level contents.

Before a person selects the Flatcar entry at node1's console, verify the local
console recovery path and record the DHCP reservation/hostname outcome. The
first boot is a real availability event for node1's NFS exports even though it
does not write its disks. No disk formatting, NFS service, or K3s bootstrap
belongs in this increment.

### Node1 firmware boot-order limitation

Node1 is presently running in legacy BIOS mode from its local CentOS disk
(`hd0`, root `root_vg01/root`) with serial-console kernel output enabled. It
does not expose UEFI boot variables or an in-band IPMI management tool, and
legacy BIOS boot order is not inspectable or configurable safely from Linux.
The successful local-disk boot is evidence that PXE did not take over on that
boot, but it does not prove the permanent firmware order: PXE could be disabled,
ordered after disk, or have fallen through. Do not issue a remote reboot to
test this. Use the physical/serial console, observe the menu, and select the
Flatcar canary explicitly.

References: [Flatcar PXE booting](https://www.flatcar.org/docs/latest/installing/bare-metal/booting-with-pxe/),
[Butane configuration](https://www.flatcar.org/docs/latest/provisioning/config-transpiler/configuration/),
[Ignition v3](https://www.flatcar.org/docs/latest/provisioning/ignition/specification/), and
[LVM on Flatcar](https://www.flatcar.org/docs/latest/setup/storage/lvm/).
