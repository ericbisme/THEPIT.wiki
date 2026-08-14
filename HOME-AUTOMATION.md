# Household IoT and automation hooks

This is a live client inventory plus an integration decision record, not proof that Home Assistant
is currently installed. Device presence was measured through UniFi on 2026-08-14. Prefer local,
documented interfaces; cloud integrations are dependencies that can fail outside the house.

## Household-control devices

| Device | Address / network | Criticality | Best current automation hook |
|---|---|---|---|
| Nest Thermostat | `192.168.20.124`, IoT | Household-critical; HVAC must remain locally operable | Official Home Assistant [Google Nest](https://www.home-assistant.io/integrations/nest) integration via Google's SDM API/Pub/Sub. Cloud-dependent; one-time US$5 Device Access fee; use a consumer Google account. |
| Nest wired doorbell | `192.168.20.4`, IoT | Security/convenience | Same Nest integration; doorbell events, snapshots/clips, and supported streams. Cloud-dependent. |
| Nest cameras, Front Yard and Living Room | `.146` and `.16`, IoT | Security/convenience | Same Nest integration; camera streams and motion/person/sound events depend on device capabilities and permissions. |
| Rain Bird controller | `192.168.20.193`, IoT | Convenience; irrigation has manual fallback | Official [Rain Bird](https://www.home-assistant.io/integrations/rainbird) local-polling integration for zones, schedules, rain delay/sensor. It requires the device IP/password. Do **not** migrate to Rain Bird 2.0/IQ4 firmware without review: current Home Assistant documentation says that cloud migration is incompatible. |
| LiftMaster Internet Gateway | `192.168.1.120`, Default LAN | Household access/security | myQ is cloud/partner controlled. Vendor-supported options include [IFTTT and commercial partners](https://www.myq.com/works-with-myq); no stable vendor-documented local Home Assistant API was found. Keep physical remotes/keypad as the fail-safe. Do not automate unattended opening. |

For locks, doors, and HVAC, automation must fail gracefully. A cloud outage must not prevent local
operation, and presence/location alone must never open the garage. Alerts should describe an
actionable state such as “door remained open,” not every transient connectivity event.

## Convenience and media devices

| Device group | Measured clients | Hook |
|---|---|---|
| Litter-Robot 4 | `192.168.20.156` | Official Home Assistant [Whisker](https://www.home-assistant.io/integrations/litterrobot/) cloud-push integration. Provides status, drawer/litter level, pet weight, controls, and firmware entity; it requires the Whisker account and internet. Avoid automatic reset/cycle actions while an animal may be present. |
| Google Cast/Home | Chromecast at `.30`; Chromecast Audio at `.48`, `.55`, `.102`; Google Home Mini at `.92` | Official [Google Cast](https://www.home-assistant.io/integrations/cast) local integration for discovery, media, TTS, and dashboards. Cast devices may ignore DHCP DNS and use Google DNS, so private-only media hostnames can fail; use reachable IPs or appropriate DNS/HTTPS. |
| Onkyo receiver | MAC `00:09:b0:ce:8f:b6`; no IP returned | Official [Onkyo](https://www.home-assistant.io/integrations/onkyo/) local-push integration for 2011+ receivers, zones, sources, volume, and HDMI output. Enable Network Standby only if its continuous watts and remote-power value are acceptable. Determine model/IP first. |
| LG TV | MAC `64:95:6c:08:ee:2c`; no IP returned | Candidate for Home Assistant LG webOS integration; model, address, and current use remain unverified. |
| Brother printer | `192.168.1.104` | Official [IPP](https://www.home-assistant.io/integrations/ipp/) integration can expose printer state/consumables. Keep automation read-only. |

## Platform hooks

- UniFi can supply presence/device tracking, but do not use Wi-Fi association alone for safety or
  access-control decisions.
- Pi-hole exposes local statistics through the official integration described in `PIHOLE.md`.
- UPS status should enter Home Assistant through a read-only NUT or SNMP path only after the
  monitoring server is repaired. Never expose outlet power-cycle controls to general automations.
- APC SNMP is a possible read path, but SNMPv3 is preferred; do not enable default `public`
  communities merely for a dashboard.

Home Assistant itself is not present in the active client list and the historical Kubernetes
cluster is dormant. Before deploying it, select a host, durability target, backup/restore procedure,
notification path, and manual fallback. Home automation is “everything else” until it touches
heat, access, or security; those automations inherit household-critical standards.
