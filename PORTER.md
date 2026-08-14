# Porter operations host

Porter (`porter.ericbisme.net`, `192.168.1.54`) is the operator workstation and the site's current
independent evidence collector. It receives network and UPS syslog and runs Ansible locally. Its
observability role is household-supporting, but the desktop itself is not a highly available
server; failure must not take routing or DNS with it.

## Verified state — 2026-08-14

| Item | Measured value |
|---|---|
| OS | Fedora 43; Linux `6.17.13-200.fc42.x86_64` |
| CPU / memory | Intel i7-6770HQ, 4 cores/8 threads; 30 GiB RAM |
| Uptime | Approximately 2 weeks |
| Primary interface | `eno1`, `192.168.1.54/24`; default route via `192.168.1.1` |
| Root storage | Samsung 950 PRO 512 GB; ext4 root 65 GB, 45% used |
| `/var` storage | Samsung 970 EVO 1 TB; ext4 916 GB, 25% used |
| Syslog | `rsyslog` enabled/active; UDP 514 on IPv4 and IPv6 |
| SSH | TCP 22 on IPv4 and IPv6 |

The OS release and kernel package suffix disagree (`Fedora 43` userland with an `fc42` kernel).
Record this as measured mixed package state, not an assumed failed upgrade. SMART health and USB
inventory could not be read in the restricted diagnostic environment and remain unverified.

Porter also listens on TFTP/UDP 69, raw-print/TCP 9100, RPC/111, TCP 27500, mDNS/5353, LLMNR/5355,
and libvirt DNS/DHCP interfaces. Identify consumers before disabling anything; the old UniFi DHCP
configuration contains historical PXE/TFTP settings. Broad listener presence is not proof that the
host firewall permits LAN access.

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
