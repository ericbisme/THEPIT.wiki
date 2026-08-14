# 2026-08-13 synchronized network restart

Status: investigation in progress
Evidence reviewed: 2026-08-14

## Verdict

The APC UPS deliberately cycled both of its outlet groups at 14:51:48 in response to a sequenced
shutdown command. That output interruption caused the synchronized restart of the USG, switches,
and APs. An adjacent battery-connectivity transition and the UPS's continuing critical "battery
not installed properly" alarm make the battery path the leading trigger, but the log does not
identify what issued the shutdown command. The UniFi console also reset without an orderly
shutdown about 24 minutes earlier; its relationship to the UPS action remains unresolved.

## Timeline

Times are America/Denver (MDT). Device boot times are inferred from controller-reported uptime on
2026-08-14 and may differ by a few seconds.

| Time | Event | Evidence |
|---|---|---|
| 14:27:55 | Last console journal entry; no orderly shutdown follows | Console support bundle |
| 14:28:07 | UniFi console kernel boots | Console journal and boot log |
| 14:28:24 | Console Ethernet carrier returns | Console journal |
| 14:29:36 | Console receives `192.168.2.2` by DHCP | Console journal |
| approximately 14:45 | Motorola MB8600 estimated boot | Modem uptime captured on 2026-08-14; estimate is approximate |
| 14:49:38 | Porter `eno1` physical carrier dropped | Kernel journal |
| 14:49:45 | USG-Pro-4 estimated boot | Controller uptime |
| 14:50:19 | `sw-e-1-living` estimated boot | Controller uptime |
| 14:50:46 | Porter physical carrier returned | Kernel and NetworkManager journal |
| 14:50:47 | `sw-c-0-rack` estimated boot | Controller uptime; aligns with carrier return |
| 14:51:11–14:51:22 | All four APs estimated boot | Controller uptime |
| 14:51:35 | Porter DHCP attempt failed while network recovered | NetworkManager journal |
| 14:51:38 | Porter obtained a lease and restored site connectivity | NetworkManager journal |
| 14:51:47 | UPS reports its battery is now installed | APC event log |
| 14:51:48 | UPS completes a graceful-shutdown period and turns both outlet groups off after sequenced shutdown commands | APC event log |
| 14:51:50–14:51:51 | UPS output and both outlet groups turn back on | APC event log |
| 14:51:25–14:53:09 | UniFi Network application starts and becomes ready | Network `server.log` |
| 14:52:44 | UPS raises "battery is not installed properly" | APC event log |
| 14:53:11 | Console classifies the preceding reset as an improper shutdown | `reboot-time.log` |
| 14:53:56–14:54:04 | Office and remaining Living Room Flex Minis estimated boot | Controller uptime |

Porter itself last booted on 2026-07-31 and did not restart during this incident.

## Impact

The synchronized network-device restart implies loss of routing, switching, Wi-Fi, DHCP, and DNS
reachability during recovery. The measured Porter link outage was approximately two minutes; full
edge-device recovery took at least four minutes. Console management was also unavailable while it
rebooted and while Network took roughly 22 minutes to become ready. Household reports, exact
user-visible duration, WAN behavior, and data loss are not yet recorded. No evidence of data loss
has been found.

## Contributing factors

- The APC UPS is the confirmed common failure domain for the synchronized network-device restart.
- The UPS battery is currently in a critical "not installed properly" state. It reports an RBC43
  pack last replaced in October 2020, 100% state of charge, and 1 hour 34 minutes estimated runtime;
  those optimistic values are not trustworthy while the battery-connectivity alarm is active.
- The last recorded self-test on 2026-07-15 has result `NA`; there is no successful test result in
  the inspected status data.
- The console also reset abruptly, but about 21 minutes before the network-device cluster. Without
  an outlet/UPS map, the relationship between these two transitions remains an inference.
- NUT monitoring on Porter was disabled; `nut-server` had been failed since 2026-07-31 and
  `nut-monitor` was inactive. Therefore no UPS input/output event evidence exists for this window.
- External UniFi logging was enabled only on 2026-08-14, after the incident.
- The MB8600 had restarted at approximately 14:45 MDT and subsequently accumulated severe
  downstream errors and repeated OFDM profile failure/recovery events. This establishes a WAN-side
  symptom near the incident but does not show whether the modem lost power, restarted independently,
  or contributed to user-visible impact. See [the cable-modem evidence](../CABLE-MODEM.md).
- The legacy controller event API returned zero retained events. Device ring buffers and the
  support bundle's per-device logs contain no usable pre-restart records for the window.
- The console's `reboot-time.log` records repeated improper shutdowns since September 2025,
  including several approximately two weeks apart. This is evidence of recurrence, but not proof
  of a timer or UPS cause; the intervals are not uniformly periodic.
- Failed email delivery every ten minutes flooded the UPS event log and could displace useful
  incident history. The current notification path is therefore neither actionable nor durable.
- SUMX 7.2.2 release notes document problematic behavior around long-interval shutdown schedules,
  including two-week intervals. Both UPS and outlet-group schedule pages showed no configured
  schedules on 2026-08-14, so this resembles the observed cadence but does not identify the command
  source for this incident.

## What went well

- Porter stayed online and retained kernel/NetworkManager carrier evidence.
- Controller-reported uptime made it possible to reconstruct a coherent boot sequence.
- Device SSH logs and API state agreed on the current boot interval.
- The support bundle preserved the console boot boundary and its explicit improper-shutdown
  classification.
- The APC management card retained the commanded outlet-cycle and battery events that established
  the network restart mechanism.
- Central CEF/syslog export is now active for future incidents.

## Where we got lucky

- The synchronized uptimes were inspected before another reboot erased that evidence.
- Porter's independent uptime preserved an observation point outside the failed network path.

## Action items

- **Improves diagnosis:** Preserve the downloaded console support bundle privately with its
  checksum and collection time; do not commit it because it contains credentials and identifiers.
- **Prevents recurrence:** Map every network device to UPS/outlet/power-strip/circuit and identify
  the shared failure domain.
- **Prevents recurrence:** Treat the UPS battery as failed until physically inspected and tested;
  plan RBC43 replacement based on condition and its October 2020 recorded service date.
- **Improves diagnosis:** Determine whether a configured shutdown schedule, PowerChute client, or
  management-card action issued the 14:51:48 sequenced shutdown command.
- **Prevents recurrence:** AP9631 NMC firmware was upgraded from 6.2.1 to 7.2.2 on 2026-08-14.
  Configuration and output state were preserved, but this does not resolve the battery alarm or
  prove the shutdown-command source.
- **Improves detection:** Diagnose and restore NUT server/monitor operation; validate with a safe
  on-battery test and alert delivery.
- **Improves detection:** Repair or disable the broken UPS SMTP notification destination so failed
  mail does not consume event-log retention; route alerts through a tested path.
- **Improves detection:** APC syslog forwarding to Porter was enabled and validated on 2026-08-14;
  add actionable alerting on battery, on-battery, output-off, and outlet-command events without
  depending on the UPS's broken email path.
- **Improves detection:** Alert when multiple UniFi device uptimes reset within the same window or
  when Porter loses Ethernet carrier.
- **Improves detection:** Build the read-only MB8600 collector described in
  [CABLE-MODEM.md](../CABLE-MODEM.md); correlate uptime resets, channel-lock loss, uncorrectable
  deltas, and OFDM profile events with UniFi WAN and Porter evidence.
- **Improves response:** Record household impact and whether anyone intentionally power-cycled the
  rack around 14:49 MDT.
- **Improves diagnosis:** Disable temporary debug logging after a normal coverage window, retain
  normal structured events, and measure log volume/retention.

## Later changes that are not incident evidence

Several provisions and client disconnect/reconnect events after 10:00 MDT on 2026-08-14 were
caused by the controlled syslog setup and validation. They must not be attributed to the August 13
incident or used as evidence of the original recurring fault.
