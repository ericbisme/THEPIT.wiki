# APC rack UPS

## Verified inventory

- UPS: APC Smart-UPS 3000, `SMT3000RM2U`, 3000 VA / 2700 W
- UPS firmware: `UPS 06.3 (ID18)`
- Network card: AP9631 NMC2, hardware revision 08
- Address: `192.168.1.93`, MAC `00:c0:b7:f8:ee:73`
- System and DNS name: `apcF8EE73`
- Battery: RBC43 rebuilt with Duracell Ultra `DURA12-5F` cells, recorded replacement October 2020
- Manual: [Smart-UPS 750–3000 VA Rack-Mount 2U user guide](manuals/APC-Smart-UPS-SMT3000RM2U-User-Guide-990-6412A-EN.pdf)

## Current state

Verified 2026-08-14 after the NMC firmware upgrade:

- Input/output approximately 119 VAC at 60 Hz
- Load approximately 4.5% of rated watts
- Reported charge 100%, estimated runtime 1 hour 34 minutes
- Critical alarm: `The battery is not installed properly.`
- No UPS or outlet-group shutdown schedules configured
- Syslog destination `192.168.1.54:514/udp`, validated end to end
- FTP disabled after firmware transfer; TCP/21 verified closed
- HTTP and Telnet enabled; HTTPS and SSH disabled
- Factory-default administrative credentials remain in use by operator decision

Treat the reported charge and runtime as unreliable while the battery-connectivity alarm is active.
Do not perform a runtime calibration, utility-power pull, or output control until the RBC43 pack is
replaced and a household-safe maintenance window exists.

On 2026-08-14 the battery tray was hot-removed while the UPS remained on stable utility power. The
operator inspected the tray, connectors, and jumpers, found no visible defect, and reinstalled it.
The alarm persisted. Porter received no disconnect/reconnect event during this work. A subsequent
read-only SNMP query reported normal basic battery status, 100% charge, 54 V, 36 C, and 1 hour 34
minutes estimated runtime; these values conflict with the active alarm and do not establish battery
health.

Eight CSB `HR1227W-F2` high-rate AGM cells were ordered from High-Tech Battery Solutions on
2026-08-14. Reuse the existing RBC43 tray and harness only after verifying that all cells are the
same model and recent production batch, have closely matched open-circuit voltage, and are free of
shipping damage. Retain the old pack until the replacement has charged, passed a self-test, and
completed a controlled low-load transfer test.

## Network-card firmware

The AP9631 was upgraded on 2026-08-14 from boot monitor 1.0.8, AOS 6.2.1, and SUMX 6.2.1 to:

- Boot monitor `1.0.9`
- AOS `7.2.2`
- SUMX application `7.2.2`

Only the management interface restarted; the post-change event log contains no UPS output-off or
outlet-cycle events. Configuration and syslog forwarding survived. The official package, release
notes, extracted modules, checksums, and private pre-change configuration/event/data backups are
stored outside Git below `~/.local/share/thepit/{firmware,backups}/apc/`.

NMC2 is end-of-life. Schneider ended general firmware support in 2023 and extended-contract critical
update support in 2025. Plan replacement with the corresponding AP9641 NMC3, but battery remediation
is the immediate reliability priority.

## UPS firmware

Schneider's firmware matrix maps ID18 to `SMT18UPS_15-1.enc` / UPS 15.1, but this ID18 generation
cannot be updated with UPS output on. Do not update while the battery alarm is active. Before a later
maintenance window, obtain Schneider confirmation that the exact `SMT3000RM2U` and serial are covered
because the image-specific release notes do not clearly name the 3 kVA model. Use a battery-powered
Windows laptop connected directly by USB; do not depend on the NMC or rack network during the update.

## Configuration as code

Stable NMC settings can be represented by a partial APC `config.ini`. Render the current non-secret
desired state without contacting the UPS:

```bash
cd ansible
ansible-playbook apc-nmc-config.yml
```

The output is `build/apc/config.ini`, which is ignored by Git and mode `0600`. Review it before using
the NMC web interface at **Configuration > General > User Config File**. The current playbook does not
upload or apply the file because the card has only plaintext HTTP/Telnet enabled and SSH/SCP disabled.
Establish and test secure access before automating transport.

Keep these operations as explicit maintenance procedures rather than unattended playbook tasks:

- UPS firmware updates, which require output off for ID18
- UPS or outlet-group output control
- Battery replacement, self-test, and runtime calibration
- NMC firmware updates, which can restart the management interface
