# USG-Pro-4 replacement inventory

## Recommendation

**Do not replace the USG-Pro-4 now.** It is meeting the site's current needs, and hardware
replacement is deferred until it fails or evidence shows a material capacity or security need.
Keep its configuration, controller backup, recovery procedure, and administrative access tested so
that run-to-failure is a deliberate lifecycle policy rather than an emergency purchase.

If replacement becomes necessary, the preselected successor is a **UniFi Dream Machine Pro Max
(`UDM-Pro-Max`)**. Native 19-inch 1U rack mounting is a site requirement, but the controller does not
need to remain a separate appliance. The UDM-Pro-Max provides 10G SFP+ WAN and LAN, 2.5 GbE RJ45
WAN, multi-WAN support, and 5 Gbps IDS/IPS routing. Revalidate its price, support status, and current
alternatives at purchase time rather than treating this inventory as a standing purchase order.

Consolidation removes a separately powered and maintained controller, but expands the appliance's
failure domain: a UDM-Pro-Max hardware failure removes both routing and management. That is an
acceptable trade for this single-router site because losing either gateway appliance already causes
the household-critical outage; retain the USG-Pro-4 and a current controller backup as the tested
rollback path until the new gateway has completed a full usage cycle.

Do not buy a speculative DOCSIS 4.0 modem yet. Keep the Motorola MB8600 until either an
address-specific Xfinity compatibility check shows a material upload-speed benefit from an approved
retail DOCSIS 3.1 modem, or Xfinity supports customer-owned modems on X-Class/DOCSIS 4.0. Buy the
gateway first because its 2.5 GbE RJ45 and 10G SFP+ WAN interfaces can accommodate either path.
Prefer the native 2.5 GbE RJ45 WAN for a compatible cable modem; this avoids the cost and heat of
an SFP+ to RJ45 adapter.

## Measured live state — 2026-08-14

The controller API and read-only SSH to the USG established:

- Gateway: USG-Pro-4 / `UGW4`, firmware `4.4.57.5578372`, online
- WAN1: `eth2`, DHCP, IPv4 and IPv6, 1 Gbps full-duplex link
- WAN2: `eth3`, administratively disabled; no load-balancing configuration
- LAN1: `eth0`, 1 Gbps, carrying the untagged LAN and VLANs 10, 20, and 30
- LAN2: `eth1`, controller network `192.168.2.0/24`, negotiating only 100 Mbps full duplex
- Routing: one Xfinity default route and five connected IPv4 networks; no static or BGP routes
- BGP: no live neighbors and no persistent `protocols bgp` configuration
- VPN: no IPsec process, site-to-site tunnel, or controller-managed VPN server
- Acceleration: IPv4, IPv6, VLAN, PPPoE, GRE, and IPsec offload modules enabled
- Traffic analysis: DPI enabled; export disabled; no running Suricata/IDS process observed
- Capacity snapshot: approximately 117 MiB effective RAM used of 1,992 MiB; load average below
  0.15; 239 of 262,144 conntrack entries
- Core switch: `USW-24-PoE`; all 24 RJ45 and both SFP interfaces have a 1 Gbps maximum
- No `config.gateway.json` was found at known locations on the current controller

The workstation's current crypto policy refuses the USG's RSA/SHA-1 user-authentication signature.
Read-only SSH succeeded by allowing SHA-1 only in the individual SSH process; the workstation's
system-wide crypto policy was not weakened. The USG accepted the existing `ericbismenet` key for
the configured `admin` device account.

## Routed networks to preserve

| Network | Gateway/subnet | VLAN | Purpose | Important settings |
|---|---|---:|---|---|
| Default | `192.168.1.1/24` | untagged | Primary LAN | DHCP `.11`–`.126`; mDNS; IPv6 |
| THEPIT | `192.168.10.1/24` | 10 | Corporate | DHCP `.11`–`.126`; DNS `192.168.1.3`; mDNS; IPv6; historical PXE/TFTP |
| THEPIT-IOT | `192.168.20.1/24` | 20 | IoT/guest policy | DHCP `.2`–`.254`; DNS `192.168.1.3`; mDNS; IPv6 |
| THEPIT-GUEST | `192.168.30.1/24` | 30 | Guest | DHCP `.2`–`.254`; DNS `192.168.1.3`; mDNS; IPv6 |
| LAN2 0-p | `192.168.2.1/24` | separate LAN2 port | Controller management | DHCP `.6`–`.254`; mDNS; IPv6 |

The old THEPIT PXE/TFTP values reference `192.168.10.125`; the Default network contains a historical
boot-server reference to `192.168.1.129`. Verify current consumers before copying either setting.
The 100 Mbps LAN2 negotiation is a separate cabling/peer-port defect to investigate before the
gateway migration.

## Security policy and external exposure

The current Network 10.5 API reports no zone-based firewall configuration. Legacy policy inventory
contains three custom IPv6 ICMP allow rules and two groups: a one-member `bgp` port group and a
13-member `frantech-ca` address group.

Two port-forward objects exist:

- Disabled: public TCP/443 to `192.168.10.128:443`, named `k8s-services`
- Enabled: public TCP/2222 to `192.168.10.125:22`, named `ssh-bastion`

Prefer replacing the active SSH port forward with WireGuard or another VPN/overlay before or during
the migration. If it must be retained temporarily, validate its source restrictions, patch state,
authentication, logging, and recovery path explicitly.

## WAN and modem constraints

The subscribed Xfinity service is 1,200 Mbps download. The live modem-to-USG Ethernet link is
1 Gbps, so usable Internet throughput through the current gateway is limited to approximately
940 Mbps before protocol and policy overhead. No disruptive speed test was performed.

The Motorola MB8600 is DOCSIS 3.1 with four 1 GbE ports. Its documentation supports LAG on ports 1
and 2 for roughly 2 Gbps, but the USG is not configured for modem-side LAG. A future modem with a
single 2.5 or 10 GbE handoff is operationally simpler than depending on WAN LAG.

Xfinity's enhanced DOCSIS 3.1 areas can offer substantially faster upload speeds with only selected
certified retail modems. Its X-Class/DOCSIS 4.0 service provides symmetrical multigig tiers in
limited areas, but Xfinity currently says customer-owned modems are not compatible with X-Class.
Check the signed-in, address-specific Xfinity device list immediately before buying a modem; the
approved retail list and provisioning support change over time.

## Gateway options

| Option | Current published capability | Assessment |
|---|---|---|
| `UDM-Pro-Max` | Native 1U; 10G; 2.5 GbE WAN; 5 Gbps IDS/IPS; $599 | **Recommended.** Best-fit 1U option once retaining the CloudKey+ is not a requirement; higher performance, native modem handoff, and one fewer appliance to maintain. |
| `UXG-Pro` | Native 1U; 10G SFP+ WAN/LAN; 3.5 Gbps IDS/IPS; $499 | Lower-change option that preserves CloudKey+, but saves only $100 while providing less throughput and requiring an RJ45 transceiver for a multigig cable modem. |
| `UXG-Enterprise` | Native 1U; 25G/10G/2.5G; 12.5 Gbps IDS/IPS; redundant PSUs; $1,999 | Technically strongest independent option but unjustified for this estate, ISP tier, and maintenance budget. |
| `UXG-Fiber` | Desktop; 10 GbE WAN/LAN; 5 Gbps IDS/IPS; $279 | Better value but fails the native 1U requirement; use only if a shelf or third-party mount becomes acceptable. |

The existing USW-24-PoE remains a 1 Gbps aggregation bottleneck. The UDM-Pro-Max can initially connect
to it at 1 Gbps, but using more than 1 Gbps across the broader LAN will eventually require a switch
with a 10G uplink. Do not replace the core switch solely to improve a single-client speed test;
require an actual multigig client or aggregate-throughput need first.

## Migration acceptance criteria

Before changing the gateway:

1. Export and restore-test a current Network backup.
2. Capture the USG configuration, routes, DHCP leases, port forwards, firewall rules, and IPv6 state.
3. Resolve or explicitly accept the LAN2 100 Mbps link.
4. Confirm whether either historical PXE/TFTP setting has a live consumer.
5. Decide whether to retire the public SSH bastion forward in favor of VPN access.
6. Record modem signal levels, Xfinity provisioning, and the current public IPv4/IPv6 behavior.
7. Keep the USG powered and recoverable until the replacement survives a real household usage cycle.

Success means all five networks route as intended, DHCP/DNS and IPv6 work, controller adoption is
stable, expected inbound access works, Xfinity reaches the purchased tier within endpoint limits,
and rollback to the powered USG has been tested or remains immediately available.

## Vendor references

- [Ubiquiti Dream Machine Pro Max](https://store.ui.com/us/en/products/udm-pro-max)
- [Ubiquiti Dream Machine Pro Max technical specifications](https://techspecs.ui.com/unifi/unifi-cloud-gateways/udm-pro-max?s=us)
- [Ubiquiti Gateway Pro](https://store.ui.com/us/en/products/uxg-pro)
- [Ubiquiti independent gateway comparison](https://store.ui.com/us/en/category/all-advanced-hosting)
- [Xfinity devices certified for enhanced speeds](https://www.xfinity.com/support/articles/upgraded-areas-leased-equipment-required-for-upload-speeds)
- [Xfinity customer-owned equipment guidance](https://www.xfinity.com/support/articles/list-of-approved-cable-modems)
- [Comcast DOCSIS 4.0 network direction](https://corporate.comcast.com/our-network)
- [Motorola MB8600 port-bonding guidance](https://en-us.support.motorola.com/app/answers/detail/a_id/177990/~/mb8600-%7C-frequently-asked-questions)
