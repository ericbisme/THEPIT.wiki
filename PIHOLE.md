# Pi-hole DNS

Pi-hole at `192.168.1.3` is the sole DNS server advertised by the currently documented LANs. DNS
is household-critical: loss of this host can make a working network appear down. The availability
target is graceful failure, not perfect uptime; clients need a tested resolution path when Pi-hole
or its host is unavailable.

## Verified state — 2026-08-14

- UniFi reports client name `pihole`, address `192.168.1.3`, and MAC `d8:3a:dd:2c:31:72`.
- The MAC OUI belongs to Raspberry Pi Trading Ltd.; the exact Pi model, boot medium, and power
  source were not verified.
- UDP and TCP DNS on port 53 answer directly. `pi.hole`, `pihole`, Porter, and the printer resolve;
  an external `example.com` query also succeeded.
- TCP 22, 53, and 80 are open. HTTPS/443, FTL/4711, and 8080 were closed in a bounded probe.
- `/admin/` redirects to a password login and identifies itself as Pi-hole. No credential was used.
- `/` serves a stock Debian lighttpd placeholder. Management is HTTP-only and unencrypted.
- The interface assets are dated January 2024 and use the pre-v6 login layout, but the installed
  Pi-hole, FTL, OS, and package versions remain unverified.

The current UniFi configuration advertises only `192.168.1.3` as DNS on the THEPIT, IoT, and guest
networks. No secondary resolver was evidenced. Adding an arbitrary public resolver as secondary is
not graceful Pi-hole failover: clients may bypass filtering during normal operation. Select and
test a deliberate redundancy model before changing DHCP.

## Recovery evidence still required

- Host model, OS, storage medium/health, filesystem capacity, and UPS/outlet/circuit.
- Pi-hole/FTL versions, upstream resolvers, conditional forwarding, local records, groups, and
  blocklists.
- Whether DNS-over-HTTPS to Cloudflare in the historical DNS diagram is still running and where.
- Teleporter/config backup location, schedule, failure signal, and a restore drill onto spare media.
- Local console or SSH recovery path and credential reference outside Git.

## Automation hooks

Home Assistant has an official [Pi-hole integration](https://www.home-assistant.io/integrations/pi_hole)
that polls locally for query/blocking statistics and can disable blocking. Pi-hole v6 should use a
dedicated app password; v5 and older use an API token. Start read-only and do not expose the disable
switch until there is a concrete automation that justifies it. Monitor DNS answers from a client
perspective and collector freshness; dashboard statistics alone do not prove resolution works.
