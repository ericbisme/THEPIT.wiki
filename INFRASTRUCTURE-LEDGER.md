# Infrastructure and dependency ledger

This page routes operators to canonical evidence and records unresolved network identities. It does
not duplicate detailed runbooks.

## Documented active infrastructure

| Component | Role | Criticality | Canonical record |
|---|---|---|---|
| Motorola MB8600 | Xfinity handoff | Household-critical | [Cable modem](CABLE-MODEM.md) |
| USG-Pro-4 and UniFi switching/APs | Routing, DHCP, VLANs, LAN/Wi-Fi | Household-critical | [UniFi inventory](UNIFI-INVENTORY.md) |
| UCKP `192.168.2.2` | UniFi management/controller | Recovery-critical, not forwarding-critical | [UniFi inventory](UNIFI-INVENTORY.md) |
| Pi-hole `192.168.1.3` | Sole advertised DNS | Household-critical | [Pi-hole](PIHOLE.md) |
| APC SMT3000RM2U/AP9631 `.93` | Rack power and telemetry | Household-critical failure domain | [APC UPS](APC-UPS.md) |
| Porter `.54` | Syslog, Ansible, incident evidence | Support/response | [Porter](PORTER.md) |
| Brother printer `.104` | Print/scan | Convenience | [Printer](PRINTER.md) |
| Household IoT | HVAC, access, irrigation, cameras, media | Mixed | [Automation inventory](HOME-AUTOMATION.md) |

The UCKP controller backup/restore, storage health, certificate, and physical power mapping remain
spread between the UniFi inventory and Ansible evidence. Consolidate those only when a restore drill
provides measured recovery steps; creating another prose page without a tested restore adds little.

## Power-map gap

The APC is the confirmed common failure domain for the August 13 network restart, but device-to-UPS,
outlet-group, power-strip, and branch-circuit mapping is still unknown. Porter is intended to use a
separate CyberPower UPS, but NUT cannot currently see it. `k8s-node1` has another declared
CyberPower UPS with no live evidence. Do not infer power redundancy from the number of UPS units.

The next physical maintenance window should label both ends of each power cable and record:
device → PSU → strip/PDU → UPS outlet group → receptacle/circuit. Test only non-disruptive
identification first; outlet switching requires a separate household-impact plan.

## Unresolved current clients

| Address | Evidence | Classification |
|---|---|---|
| `192.168.1.40` | Wired, MAC `70:9e:29:25:12:4d`, Sony Interactive Entertainment OUI; common ports closed | Likely PlayStation; convenience client, confirm in console/UI |
| `192.168.10.101` | Wireless, MAC `7c:d9:5c:75:45:a1`, Google OUI | Likely Google media/home device; identify by powering one candidate off at a time |
| `192.168.1.16` | Wired, MAC `fc:91:5d:e0:37:a8`; bounded service probe timed out | Unknown; identify physical switch port and device before assigning trust |
| `192.168.10.88` | Wireless, MAC `dc:84:03:b8:7e:92`; bounded service probe timed out | Unknown; likely client firewall/sleep, not evidence of infrastructure |

Unknown devices are an inventory gap, not evidence of compromise. Use UniFi uplink/port data,
device labels, and controlled power-off observation; do not block them until household ownership and
impact are understood.
