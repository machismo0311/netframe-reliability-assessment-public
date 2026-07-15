# NetFRAME Home Lab, SRE Reliability Assessment (redacted public edition)

A Site Reliability Engineering assessment of my own home lab (**NetFRAME**), evaluating it for
availability, failure modes, recoverability, and maintainability, the way an SRE would review a
small production estate. This public edition has internal hostnames, addresses, and identifiers
**generalized** (nodes appear as `GPU-A`, `STORAGE`, `NODE-N`, `ADMIN-WS`); it is shared as a
demonstration of reliability-engineering method and reporting, not as an operational document.

## What this demonstrates

- **Availability posture** measured from live telemetry (cluster quorum, ZFS pool health and scrub
  currency, dual-WAN and UPS state), not asserted.
- **Failure Mode and Effects Analysis (FMEA)** across twelve failure types (server, storage,
  drive, node, GPU, switch, UPS, power, config error, human error, secrets), each with detection,
  recovery, and a recommended improvement.
- **MTTR / MTBF reasoning** that identifies where recovery *time*, not failure *rate*, is the
  lever, and quantifies the improvement from removing the human from the fast path.
- **A reliability risk register** and a **3-2-1 backup gap analysis** (copies, media, offsite,
  immutability, restore-testing), with an honest verdict.
- **A Disaster Recovery plan** with recovery priorities, RTO/RPO targets, and the three
  highest-leverage actions (out-of-band secrets bootstrap, an offsite copy, a rehearsed restore).
- **Observability, automation, configuration-management, and change-management reviews**, plus an
  enterprise comparison and a four-horizon prioritized roadmap (0-30 days through 1-3 years).

## The core finding

The environment is *healthy but concentrated*: strong documentation, change management, and
monitoring, held back by a small number of keystone single-points-of-failure with manual recovery
and a backup strategy that terminates on one node. The report frames the work as converting
"healthy but fragile" into "predictably recoverable," and optimizes for the reliable simple system
over the advanced fragile one.

## The report

**[NetFRAME-SRE-Reliability-Assessment.pdf](NetFRAME-SRE-Reliability-Assessment.pdf)** (redacted)

## Companion work (also public)

- [Home-Lab](https://github.com/machismo0311/Home-Lab), the infrastructure itself: topology,
  runbooks, RCAs, and a self-testing virtual network in CI.
- [netframe-security-assessment-public](https://github.com/machismo0311/netframe-security-assessment-public),
  a redacted security assessment of the same environment.
- [netframe-monitor](https://github.com/machismo0311/netframe-monitor), a read-only cluster health
  monitor.

The full unredacted edition is kept in a private repository.

## Note

This is my own infrastructure, assessed under my own authorization, and published in redacted form
deliberately.
