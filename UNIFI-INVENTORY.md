# UniFi equipment inventory

## Verified controller inventory — 2026-08-14

The measured gateway requirements, Xfinity/modem constraints, replacement comparison, and migration
acceptance criteria are maintained in [USG-REPLACEMENT-INVENTORY.md](USG-REPLACEMENT-INVENTORY.md).

The local UniFi integration API was queried read-only on 2026-08-14. The controller at
`192.168.2.2` reported UniFi Network `10.5.67`, one site named `THEPIT` (internal reference
`default`), and nine supported devices. All nine reported `ONLINE` and none reported an available
firmware update. `firmwareUpdatable=false` means only that this controller offered no update at
probe time; it does not prove continued vendor security support.

| Controller name | Model | Management/API address | Firmware | State |
|---|---|---:|---:|---|
| `USG-Pro-4` | USG-Pro-4 | API returned its WAN address; expected LAN management address is `192.168.1.1` | 4.4.57 | ONLINE |
| `sw-c-0-rack` | USW-24-PoE | `192.168.1.53` | 7.4.1 | ONLINE |
| `sw-e-1-living` | USW Flex Mini | `192.168.10.41` | 2.1.6 | ONLINE |
| `sw-e-0-living` | USW Flex Mini | `192.168.1.94` | 2.1.6 | ONLINE |
| `sw-e-1-office` | USW Flex Mini | `192.168.1.88` | 2.1.6 | ONLINE |
| `Laundry Room, Center` | UAP-AC-LR | `192.168.1.128` | 6.8.2 | ONLINE |
| `Back Yard` | UAP-AC-Mesh | `192.168.1.129` | 6.8.2 | ONLINE |
| `Front Yard` | UAP-AC-Mesh | `192.168.1.130` | 6.8.2 | ONLINE |
| `Basement` | UAP-AC-Lite | `192.168.1.89` | 6.8.2 | ONLINE |

The controller/Cloud Key is not included in the Network application's managed-device response.
The historical main-switch model and several device names in the diagram are therefore stale and
must not be used as deployment inputs without reconciliation.

### Controller SSH and Ansible access

Console SSH was enabled and verified on 2026-08-14. Read-only commands identified hostname `UCKP`,
Debian 11, Linux `3.18.44-ui-qcom`, and Python 3.9.2 at `/usr/bin/python3`. The controller is modeled
as `unifi-controller` in the Ansible `unifi_controllers` group, separate from the quarantined
retired `cloudkey` host and role. Authentication uses the controller's `root` account and
keyboard-interactive password from `~/codex.env`; no credential is stored in Git.

The pinned Ed25519 host-key fingerprint is
`SHA256:BK3grzuERZcszchMs13k+XPWb4aL3ZqZEw33Nv6oZUI`. A host-key change is a stop condition until it
has been verified through an independent trusted path.

The `unifi_controller_audit` Ansible role provides the first modern controller automation entry
point. It is intentionally read-only: gather facts, verify hostname and required service state, and
inspect known historical `config.gateway.json` locations. The audit found both `unifi.service` and
`unifi-core.service` active and found no deployed `config.gateway.json` on the current controller.

### Legacy USG configuration injection

`config.gateway.json` was the historical provisioning override for settings unavailable in the
UniFi UI on legacy USG gateways. Current Ubiquiti documentation still distinguishes USG as a legacy
gateway, but no current official help article was found that documents `config.gateway.json` as a
supported modern interface. It does not configure the CloudKey itself and does not apply to modern
UniFi gateways.

For the installed USG-Pro-4, treat `config.gateway.json` as a legacy compatibility mechanism, not a
general controller API. Before reintroducing it, capture the live USG configuration and routing
state, identify the controller's actual Network application data volume, validate the rendered JSON
offline, back up the Network application, and make provisioning an explicit opt-in operation with
post-change reachability and route checks. The inactive Kubernetes cluster's old BGP peers must not
be restored until their addresses, ASNs, and advertised MetalLB prefixes are reconciled.

### API and credential handling

The local API key in `~/codex.env` can access both the supported integration API and sensitive
legacy settings responses, so it is effectively privileged. A 2026-08-14 diagnostic query exposed
operational credential values in session output; the temporary response file was immediately
deleted. The operator explicitly deferred credential rotation on 2026-08-14. Do not repeat or
store the exposed values, and do not query broad legacy settings endpoints again.

The controller redirects plaintext HTTP to HTTPS and does not currently present a locally trusted
certificate. Use `https://192.168.2.2` and explicitly manage certificate verification; never send
the API key first over HTTP. Installing local DNS and a trusted certificate remains follow-up work.

### Syslog receiver evidence

Porter at `192.168.10.125` was deployed and verified on 2026-08-14 with `rsyslog` enabled and active,
listening only on UDP 514. Firewalld permits the nine exact management addresses from the verified
inventory. A local ingestion test succeeded. No UniFi device logs have yet been observed.

A fresh Network 10.5.67 backup was created before the attempted controller change and downloaded
outside Git to `~/.local/share/thepit/backups/unifi/2026-08-14-pre-syslog-10.5.67.unf`; its path,
mode, and checksum are recorded in `ansible/UNIFI-SYSLOG.md`.

The controller's legacy `rsyslogd` setting still contains port 514 and all-content selection but
no destination or enabled state. Network 10.5 rejected two legacy setting updates without changing
state or provisioning devices. The controller-wide destination was then saved manually in the UI.
A CEF test event from controller `192.168.2.2` reached Porter successfully.

Device-derived Network events began arriving in `UCKP.log` after the Network application's Activity
Logging destination and categories were enabled. The first observation window contained events
for `sw-e-1-living`, `Back Yard`, `Front Yard`, and `Basement`. All nine devices remained online;
the other five had not yet produced a matching event and remain unverified for log coverage rather
than failed. The full evidence table and validation method are in `ansible/UNIFI-SYSLOG.md`.

The Back Yard AP canary showed encrypted device collection to the controller on UDP 5514 after
automatic provisioning. Network 10.5 exports normal device-derived events as CEF through the
controller; arbitrary messages injected locally with `logger` were not forwarded. Debug logging is
temporarily enabled and should be disabled after a real usage-cycle coverage check because received
events contain sensitive client identity, address, roaming, and usage data.

Controller-originated CEF would come from `192.168.2.2` and is not yet allowed through Porter's
host firewall. Add that exact source only if application CEF export is deliberately enabled.
Investigate Porter's approximately 300 MiB `rsyslogd` RSS before enabling high-volume categories.

## Historical probe — 2026-07-31

Last probe: 2026-07-31 (historical password at 14:15 MDT; `ericbismenet` SSH key subsequently tested)

This is an evidence ledger, not a confirmed current topology. The SSH probe was read-only and used
the historical device credential found in local shell history. No configuration, adoption,
provisioning, restart, or firmware operation was performed. Credentials are intentionally omitted.

## Address evidence

| Address | Evidence | Current SSH result | Identity status |
|---|---|---|---|
| `192.168.1.1` | Local SSH config names this as UniFi; historical network diagram has a USG-PRO-4 gateway | TCP/22 reachable; both the historical password and `~/.ssh/ericbismenet` key were rejected for `ubnt` | Likely historical USG-PRO-4 gateway, **not verified** |
| `192.168.1.2` | Old `unifi/ansible/inventory/hosts` assigns this to the Cloud Key; old Flux UniFi Poller points here | No route to host | Historical Cloud Key address, **not currently verified** |
| `192.168.1.7` | Historical direct SSH as `ubnt` | No route to host | Unknown UniFi device |
| `192.168.1.28` | Historical direct SSH as `ubnt` | No route to host | Unknown UniFi device |
| `192.168.1.112` | Workspace `ansible/inventory/hosts` assigns this to `cloudkey`; historical direct SSH as `ubnt` | No route to host | Later historical Cloud Key address, **not currently verified** |
| `192.168.1.113` | Historical direct SSH as `ubnt` | No route to host | Unknown UniFi device |
| `192.168.6.1` | Historical direct SSH as `ubnt` | TCP/22 connection timed out | Unknown UniFi device or an address isolated by routing/firewall |

`No route to host` proves only that the probing workstation could not establish a route at probe
time. It does not prove the device is powered off, retired, or unused. A timeout at `192.168.6.1`
similarly cannot distinguish filtering, routing, VLAN isolation, or an unavailable device.

## Historically documented equipment

`THEPIT/diagrams/network.dot` documents this UniFi estate, but does not map most models to IPs:

- USG-PRO-4 security gateway
- USW-16-150W main switch
- Three USW Flex Mini switches: Office, Living Room, and Basement
- UAP-AC-LR access point on the main floor
- UniFi Cloud Key

The same diagram also includes a Ubiquiti Loco M5 on the USG's second WAN path. It is Ubiquiti
equipment but not necessarily controller-managed UniFi equipment.

## What remains needed for a verified inventory

Neither the historical password nor the `ericbismenet` public key authenticates to the only
reachable candidate as `ubnt`. Obtain the current UniFi device SSH credential from the controller,
confirm whether its SSH username is still `ubnt`, then query the controller's device list or retry
read-only SSH. For each device, record controller name, model, management IP, MAC/serial, firmware,
uplink, physical location, and last-seen time. Do not store the credential in this file, shell
history, Ansible extra-vars, or Git.
