# Brother DCP-L2540DW printer

The basement printer is a Brother DCP-L2540DW monochrome multifunction printer/scanner. Printing is
a convenience service rather than household-critical infrastructure; an outage should not justify
risky network changes or interrupt other services.

## Verified inventory — 2026-08-14

| Item | Measured value |
|---|---|
| DNS name | `printer.ericbisme.net` |
| Current IPv4 address | `192.168.1.104` |
| Location | `THEPIT - Basement` |
| Model | Brother DCP-L2540DW series |
| Serial number | `U63885L6N358765` |
| Main/sub firmware | `T` / `1.06` |
| Memory | 32 MB |
| Device status | Sleep; no current error shown |
| Page count | 2,679 |
| Printed workload | 2,655 print, 22 copy, 2 reports |
| Scanned workload | 168 ADF, 56 flatbed |
| Average coverage | 5.16% |
| Drum | 2,679 pages; 9,321 pages or 78% reported remaining |
| Consumable replacements | Toner 2; drum 0 |
| Paper jams | 5 total: 2 inside, 1 rear, 2 duplex, 0 tray/ADF |

The status-page toner graphic rendered at its full 50-pixel height, but the UI did not expose a
numeric percentage. Record it as apparently high, not as a measured 100% level. The most recent
retained error was `Replace Toner` at page 2,460, followed by `Toner Low` at page 2,383; the current
status does not show either condition.

Contact metadata on the device is `thepit@ericbisme.net`. Confirm that this remains the desired
non-secret household contact before reproducing it elsewhere.

## Access and exposed services

The unauthenticated embedded web server exposes read-only status and maintenance information. Its
login form accepts a password, but no administrative credential was tested or captured during this
inventory.

| Port | Service | Observed state and use |
|---:|---|---|
| 21/TCP | FTP | Open; legacy plaintext service, need not be enabled unless a verified workflow uses it |
| 23/TCP | Telnet | Open; legacy plaintext administration, a hardening candidate |
| 80/TCP | HTTP | Open; redirects `/` to `/general/status.html`, but does not redirect management to HTTPS |
| 443/TCP | HTTPS | Open; serves the same Brother embedded web interface |
| 515/TCP | LPR | Open printing protocol |
| 631/TCP | IPP | Open printing protocol; prefer for clients when verified compatible |
| 9100/TCP | JetDirect/raw | Open printing protocol |

SSH, SMTP, DNS, NetBIOS, and SMB were closed in the bounded TCP inventory. This is a point-in-time
observation, not a firewall policy audit.

The HTTPS interface presents a self-signed certificate with subject and issuer `CN=Preset
Certificate`. It expired on 2014-03-08 and has SHA-256 fingerprint
`2E:0F:B3:BE:A0:B2:E9:A5:D9:35:CA:2B:41:0A:C5:63:73:E7:DB:DB:37:A7:25:CC:58:FC:78:F4:40:B0:9D:A3`.
HTTPS encrypts traffic, but this certificate does not establish trusted device identity. Verify the
fingerprint before bypassing validation, and stop if it changes unexpectedly until the device is
identified independently.

## Operational URLs

- Status: `https://printer.ericbisme.net/general/status.html`
- Maintenance counters: `https://printer.ericbisme.net/general/information.html?kind=item`
- Lists/reports: `https://printer.ericbisme.net/general/lists.html`

The reports page contains controls that physically print user-settings or network-configuration
pages. Reading the page is passive; submitting either form consumes paper and is a stateful action.
Similarly, do not invoke Find Device, panel, sleep, power-off, toner-reset, firmware, or network
controls during monitoring.

## Recommended next increment

Do not change the printer solely to improve a checklist. First verify which protocols configured
clients actually use. Then, in Git and one reversible step at a time:

1. Record or reserve the DNS-to-address assignment so the hostname remains stable.
2. Confirm IPP printing and scanning from the household clients that matter.
3. Disable FTP and Telnet if logs/client configuration show no consumer; wait a real printing and
   scanning usage cycle before considering the removal complete.
4. Replace the preset TLS certificate if this firmware supports a locally trusted certificate;
   retain a physical-panel recovery path before changing management access.
5. Poll read-only device status, page count, drum life, toner state, and error state at low cadence.
   Alert only on actionable conditions such as an error that prevents printing or a consumable that
   requires ordering, and monitor collector freshness.

Do not expose this printer or its management interface to the internet. Remote printing should
traverse the site's VPN or overlay rather than a port forward.
