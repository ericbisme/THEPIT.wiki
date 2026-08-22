# Porter operations host

Porter (`porter.ericbisme.net`, `192.168.10.125`) is the operator workstation and the site's current
independent evidence collector. It receives network and UPS syslog and runs Ansible locally. Its
observability role is household-supporting, but the desktop itself is not a highly available
server; failure must not take routing or DNS with it.

## Verified state — 2026-08-14

| Item | Measured value |
|---|---|
| OS | Fedora 43; Linux `6.17.13-200.fc42.x86_64` |
| CPU / memory | Intel i7-6770HQ, 4 cores/8 threads; 30 GiB RAM |
| Uptime | Approximately 2 weeks |
| Primary interface | `eno1`, `192.168.10.125/24`; default route via `192.168.10.1` |
| Root storage | Samsung 950 PRO 512 GB; ext4 root 65 GB, 45% used |
| `/var` storage | Samsung 970 EVO 1 TB; ext4 916 GB, 25% used |
| Syslog | `rsyslog` enabled/active; UDP 514 on IPv4 and IPv6 |
| SSH | TCP 22 on IPv4 and IPv6 |

The OS release and kernel package suffix disagree (`Fedora 43` userland with an `fc42` kernel).
Record this as measured mixed package state, not an assumed failed upgrade. SMART health and USB
inventory could not be read in the restricted diagnostic environment and remain unverified.

Porter has an enabled, socket-activated TFTP listener on UDP 69. Its TFTP tree contains historical
per-MAC PXE configurations for `k8s-node1` and `k8s-node2`, but those configurations still install
CentOS and reference historical HTTP/Kickstart content at `192.168.10.125`. Historical Porter
`/etc/hosts` snapshots identify `.125` as Porter, and UniFi's documented historical PXE/TFTP
setting also points there. This is strong evidence of a retired Porter PXE path, not proof that it
works today. `dnsmasq` is inactive; UniFi remains the DHCP authority. The planned Flatcar/K3s boot
design and required verification are in [Kubernetes rebuild design](KUBERNETES-DESIGN.md).

On 2026-08-14, Ansible configured and locally verified a new Flatcar Stable mirror on Porter. It
serves the verified `4593.2.5` BIOS PXE kernel and initramfs under
`/var/lib/tftpboot/flatcar/current`, enables HTTP for future node-specific Ignition at
`/var/www/html/flatcar/ignition`, and schedules a daily signed-artifact refresh. Firewall access
is restricted to the planned node addresses `.126` and `.127` on VLAN 10. This does not modify
UniFi DHCP, any PXE MAC entry, or a node boot order; it is a prepared service, not an enabled
Flatcar deployment.

## VLAN 10 move follow-up — 2026-08-14

The office-switch port serving Porter was moved to THEPIT/VLAN 10. DHCP and UniFi report
`192.168.10.125`; routing, rsyslog, TFTP, HTTP, and the Flatcar timer remained active after the
move. `ansible/porter-vlan10.yml` reconciles Porter's local aliases so they resolve only to that
address. The VLAN 10 gateway is authoritative for `porter.ericbisme.net`; Pi-hole had retained
the previous `192.168.1.54` answer in cache. Restarting the Pi-hole DNS resolver flushed that
cache, and a query to Pi-hole now returns only `192.168.10.125`.

The UniFi console-wide SIEM and Network Activity Logging destinations were updated manually to
`192.168.10.125:514/udp`. A fresh UniFi console `Test Syslog` CEF event was received from
`192.168.2.2`, proving that export path; fresh receiver files were also observed for three switches
and four APs. The AP9631 syslog configuration was read back after its Ansible apply and also names
`192.168.10.125:514/udp`. Retain fresh APC and remaining device-category evidence before declaring
coverage complete.

NFS server is installed but inactive on Porter. Porter also listens on raw-print/TCP 9100, RPC/111,
TCP 27500, mDNS/5353, LLMNR/5355, and libvirt DNS/DHCP interfaces. Identify consumers before
disabling anything; broad listener presence is not proof that the host firewall permits LAN access.

## UPS monitoring defect

Ansible declares a USB CyberPower CP1500PFCLCD named `cyberpower` on Porter. Live state disagrees:

- `nut-server` is disabled and failed since 2026-07-31 after five rapid restart attempts.
- `nut-monitor` is disabled and inactive.
- `upsc cyberpower@localhost` returns `Connection refused`.

Therefore the UPS, USB attachment, battery state, shutdown behavior, and runtime are not currently
monitored. The IaC describes intended state but is not running state. Diagnose attachment and the
first NUT failure before applying automation; then validate with a controlled on-battery signal and
an alert that does not depend on the failed host or WAN.

Home Assistant's official [NUT integration](https://www.home-assistant.io/integrations/nut/) can
poll a restored NUT server for battery, load, runtime, and power events. Give the integration a
read-only NUT user: command/outlet permissions are unnecessary and expand blast radius.

## Recovery gaps

- Physical chassis/location, power outlet/UPS/circuit, local console, and replacement hardware.
- Backup scope for operator data and IaC; last successful restore is not documented.
- SMART/NVMe health and alerting for both single-device filesystems.
- Log retention/capacity objective and off-host preservation for incidents that take Porter down.
- Purpose and firewall reachability of non-syslog listeners.
