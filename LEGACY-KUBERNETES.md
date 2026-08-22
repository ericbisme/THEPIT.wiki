# Dormant Kubernetes estate

The Ansible inventory still defines `k8s-node1` as control-plane/etcd/worker and `k8s-node2` as a
worker. Historical diagrams show Alertmanager, Calibre, Grafana, Linkerd, Mosquitto, Pi-hole, Plex,
Prometheus, and Traefik, with MetalLB/BGP configured through the legacy USG mechanism.

## Current evidence — 2026-08-14

- Neither node appears by name in the current 26-client UniFi response.
- Historical service addresses `192.168.10.125` and `.128` did not answer bounded probes; because
  the probes used `-Pn`, Nmap's “host is up” wording is not evidence of a live host. All tested
  ports timed out.
- The live controller inventory previously reported public TCP/443 to `.128` disabled and public
  TCP/2222 to `.125:22` enabled.
- A direct USG revalidation attempt failed before login: the SSH agent refused the RSA signing
  operation and the gateway returned `Permission denied (publickey,password)`. No configuration was
  read or changed, so the enabled-forward statement remains the last verified controller evidence.
- `k8s-node1` still has desired NUT configuration for a CyberPower CP1500PFCLCD, but host and UPS
  state are unverified.
- WAN2 is documented as administratively disabled; the historical Loco M5 and Netgear LB1121 were
  not present in the current client inventory. Their physical presence is unverified.

## Node2 boot/storage incident — 2026-08-14

The operator reports that `k8s-node2` is in a firmware boot loop reporting a hard-drive problem and
then attempting PXE boot. This explains the current lack of a UniFi client record and the
`No route to host` response at its historical address `192.168.10.127`: the host does not reach an
installed operating system. This is a node-local storage/boot incident, not evidence of a
Kubernetes control-plane failure.

Do not reformat, reinstall, or repeatedly change its PXE path until the disk is identified and any
needed data is recovered. The retained Porter PXE records are obsolete CentOS installers and are
not a safe recovery mechanism. First capture the exact firmware error, identify the failed disk and
whether it has data worth preserving, then use a known-good replacement or a non-destructive live
boot to collect hardware health. Node2 remains unavailable for the planned rebuild.

## Quarantine decision

Treat this estate as dormant, not deleted. Do not restore BGP peers, PXE settings, port forwards, or
workloads. First identify the physical nodes and storage, capture any human data, determine whether
`.125` still has a consumer, and verify the live public-forward state through the controller or an
authenticated USG session. If the SSH forward is still enabled with no live bastion, disabling it
is the recommended later change—but that edge mutation needs its own backup, blast-radius statement,
external verification, and rollback.

Quarantine before deletion: detach exposure and automation, retain recoverable configuration for a
real usage cycle, then remove only after data ownership and backup are resolved.
