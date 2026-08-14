# Motorola MB8600 cable modem

The Motorola MB8600 at `192.168.100.1` is the customer-owned Xfinity cable modem for THEPIT. The
internet connection is household-critical: an outage removes WAN access, but must not prevent local
networking, DNS recovery, or access to router and modem administration.

## Administrative access

Access was verified on 2026-08-14:

- Plain HTTP redirects to HTTPS.
- The HTTPS service uses a locally untrusted certificate.
- The authenticated UI identifies the device as an MB8600.
- Credentials are referenced from `MOTOROLA_UI_USERNAME` and `MOTOROLA_UI_PASSWORD` in
  `~/codex.env`; they must not be stored in Git, command output, or diagnostic captures.
- Login is a Motorola HNAP challenge-response exchange implemented by the UI's JavaScript, not
  HTTP Basic authentication.
- Rejected challenge requests count toward a five-minute login lockout. After any lockout message,
  make no modem requests for at least five minutes and then make only one controlled attempt.

The modem status pages are:

- Connection: `https://192.168.100.1/MotoStatusConnection.html`
- Event log: `https://192.168.100.1/MotoStatusLog.html`

This firmware serves incompatible JavaScript on those pages: they call `.Set()` on an HNAP object
whose shipped implementation does not provide that method. Consequently, the browser can remain at
`Loading...` even after a successful login. The underlying authenticated JSON HNAP getters work.
Read-only collection must use `GetMultipleHNAPs` with only these getters:

- `GetMotoStatusStartupSequence`
- `GetMotoStatusConnectionInfo`
- `GetMotoStatusDownstreamChannelInfo`
- `GetMotoStatusUpstreamChannelInfo`
- `GetMotoLagStatus`
- `GetMotoStatusLog`

Do not call `SetStatusLogSettings`, `SetMotoStatusDSTargetFreq`, `SetMotoLagStatus`, reboot, rescan,
or clear-log actions during monitoring. A reusable collector has not yet been committed; the
2026-08-14 diagnostic used a temporary authenticated browser profile and deleted it after capture.

## Measured connectivity snapshot — 2026-08-14

| Signal | Measured value |
|---|---:|
| System uptime | `1 days 00h:53m:55s` |
| Network access | Allowed |
| Startup/configuration/security | Operational; BPI+ enabled |
| Downstream channels | 25 of 25 locked |
| Downstream power | `+2.0` to `+5.2 dBmV` |
| Downstream SNR | `43.3` to `44.6 dB` |
| Upstream channels | 4 of 4 locked |
| Upstream power | `39.3` to `40.3 dBmV` |
| Corrected downstream codewords | 346,378,213 |
| Uncorrected downstream codewords | 112,393,121 |

The instantaneous RF levels were strong and well grouped; there was no evidence of steady low
downstream signal or excessive upstream transmit power. The error counters were nevertheless
severe for roughly one day of uptime. The worst QAM channels each reported approximately 7–8.7
million uncorrectables, and the OFDM channel reported approximately 6.5 million.

The event-log response returned 100 entries from 2026-08-13 23:42:45 through 2026-08-14 14:21:08:

- 58 CM-STATUS event type 16 entries: downstream OFDM profile failure.
- 42 CM-STATUS event type 24 entries: downstream OFDM profile recovery.

The event definitions come from the CableLabs DOCSIS CM-STATUS specification. The repeated
failure/recovery cycle, sometimes minutes apart, is direct evidence of intermittent OFDM
degradation. With good instantaneous power and SNR, likely fault classes include intermittent
ingress/noise, a marginal connector or splitter, damaged coax, or an Xfinity plant/node issue. The
snapshot does not distinguish among them and does not prove the modem hardware is defective.

The observed uptime places the modem's preceding restart at approximately 2026-08-13 14:45 MDT,
close to the broader network incident. The returned log begins about nine hours later and contains
only OFDM events, so it cannot identify the restart trigger or show whether T3/T4 events occurred
before older records were displaced. This restart is correlated in time but is not proof that the
modem caused the synchronized LAN equipment restart; UPS evidence independently establishes the LAN
power cycle.

## Diagnostic and monitoring increment

The next engineering increment is a read-only collector that records timestamped uptime, channel
lock, power, SNR, corrected/uncorrected counters, and event-log additions outside the modem. Proposed
initial behavior:

- Poll every five minutes from Porter without depending on WAN connectivity or external DNS.
- Alert on an uptime decrease, loss of channel lock, or a burst of OFDM profile failures.
- Record counter deltas, not only absolute values; error counters reset at modem restart.
- Avoid alerting on isolated corrected codewords. Tune thresholds from a normal usage cycle so each
  notification is actionable.
- Retain enough history to correlate modem events with UniFi WAN events and Porter link/syslog
  evidence after the modem's small ring buffer rolls over.
- Monitor collector freshness so a silent collector failure is visible.

Until that collector exists, preserve evidence before rebooting the modem. Capture uptime, both
channel tables, and the event log, then record the household-visible impact and exact time. For an
Xfinity escalation, the 2026-08-14 evidence can be summarized as: repeated DOCSIS 3.1 OFDM profile
failure/recovery and 112 million uncorrectable codewords in about one day despite currently healthy
power and SNR.

## Reference

- [CableLabs DOCSIS specification containing CM-STATUS event definitions](https://account.cablelabs.com/server/alfresco/784b6a0e-32c4-4287-a59d-ef59dc053326%3B1.0)
