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

The summary below is drawn from that report so the substance is readable without opening the PDF.

---

## Method and measured baseline

Read-only and analysis-only: no configuration change, service restart, or firmware update was
performed for this assessment. Scope was the full estate (Proxmox cluster, physical servers,
VMs and containers, storage, networking, firewall, switching, UPS and power, monitoring, backups,
documentation, automation, configuration and change management).

Availability posture was measured at assessment time rather than asserted: cluster quorate 7/7
(quorum 4, tolerates loss of up to three nodes); all ZFS pools ONLINE with 0 errors and scrubs
within the last few days; both WAN gateways up, although automatic failover had not been proven
by a pull-primary test; UPS A at 63% load (about 8 minutes runtime), UPS B at 33% (about
29 minutes).

> **Headline verdict.** The reliability weakness is not tooling or documentation. It is
> structural concentration of risk with manual recovery.

### Top reliability risks

| Top reliability risk | Class | Why it matters |
|---|---|---|
| Firewall single VM (`NODE-2`) | CRITICAL | Loss halts internet, inter-VLAN routing, DHCP, DNS. No CARP/standby. Recovery is manual cold-restore. |
| `STORAGE` single storage node | CRITICAL | Holds all backups, all Kubernetes NFS, and the registry PV. Its loss is simultaneously an outage and a backup loss. |
| Backups fail 3-2-1 | CRITICAL | One copy, one node, one site. No offsite or immutable copy. Restore never rehearsed. |
| Secret-store circular dependency | HIGH | Rebuild secrets live inside the cluster they would rebuild; out-of-band bootstrap bundle specified but not yet created (DR-01). |
| HA in standby, manual recovery | HIGH | No HA-managed guests; every node loss is a hands-on rebuild, inflating MTTR. |
| No SLO / RTO-RPO / MTTR baseline | HIGH | Reliability is asserted, not measured; recovery targets are unvalidated. |

## Failure Mode and Effects Analysis

Probability and impact are qualitative (single-operator homelab scale). "Detection" names the
existing signal, "Recovery" the current path, "Improvement" the recommended change. Intent:
address CRITICAL/HIGH rows with weak detection or manual recovery first.

| Component | Failure | Prob | Impact | Detection | Recovery / Improvement |
|---|---|---|---|---|---|
| Firewall VM | VM/host crash, config corruption | Low | CRITICAL | WAN alert; guest liveness | Cold-restore from encrypted config repo (manual, under 1h). Add warm standby / CARP eval. |
| Storage node (`STORAGE`) | Board/PSU/OS loss | Low | CRITICAL | InstanceDown; NFS stalls | Rebuild plus restore (manual, 4-24h). Offsite copy plus spare chassis plan. |
| Drive (raidz1 pools) | Disk failure during resilver | Med | HIGH | ZfsPoolDegraded; SMART | Replace and resilver. Move to raidz2/mirror on newer media. |
| Drive (raidz2 pools) | Disk failure | Med | MEDIUM | ZfsPoolDegraded; SMART | Replace and resilver (tolerates 2). Adequate. |
| Proxmox node | Node down | Med | HIGH | InstanceDown; quorum alert | Manual guest restore (HA standby). Arm HA for keystone guests; add QDevice. |
| GPU | GPU fault or overheat | Low | MEDIUM | GpuTempHigh / MemoryHigh | Reseat or RMA; workloads degrade. Acceptable. |
| Network switch | Switch failure | Low | HIGH | InstanceDown (indirect) | Restore config (backed up) to spare. No spare switch on hand. |
| UPS A (overloaded) | Battery/inverter fail on outage | Med | HIGH | UPS battery/runtime alerts | 8-minute ride-through only. Rebalance to over 15 minutes. |
| Power / utility | Grid outage | Med | HIGH | UPS status | Graceful shutdown (verify shutdown ordering). Test auto-shutdown. |
| PDU | Already degraded (management card dead) | Occurred | LOW | n/a | No remote shelf power. Replace PDU. |
| Config error | Bad firewall/switch/host change | Med | HIGH | Config-change alert (new) | Commit-confirmed and config-repo rollback. Good, keep. |
| Human error | Fat-finger, wrong node | Med | HIGH | Change-log discipline | One-change-verify-proceed. Backup-first gate. |
| Secrets | Store lost in site event | Low | CRITICAL | n/a | Circular dependency. Create out-of-band bootstrap bundle (DR-01). |

## MTTR / MTBF analysis

No MTBF/MTTR figures existed in the estate; the following are engineering estimates to establish a
baseline and show where recovery time, not failure rate, is the lever.

| Component | Est. MTBF | Est. MTTR (today) | MTTR after improvement |
|---|---|---|---|
| Aged raidz1 disk (10-13 yr) | Elevated (past service life) | 6-24h resilver, HIGH second-failure risk | raidz2 survives a second failure during resilver |
| Modern SAS disk (raidz2) | 5-8 yr/disk | Hours (parity covers) | Unchanged (already good) |
| Proxmox node | 3-5 yr (non-ECC, aged) | 2-8h manual restore | 5-30 min if HA-armed for key guests |
| Firewall outage | Years (software) | Under 1h manual cold-restore | Minutes with warm standby |
| `STORAGE` (storage keystone) | 3-5 yr (2014 platform) | 4-24h rebuild plus restore | Hours with offsite copy and documented spare |
| UPS-covered power blip | Several per year | Seconds (ride-through) | Unchanged; extend UPS A runtime |
| Full-site disaster | Rare | Unknown, unrehearsed | Bounded once a restore drill validates RTO |

The dominant MTTR lever is not preventing failures. It is removing the human from the fast path
(arm HA for the two or three guests that matter) and rehearsing the slow path (bare-metal restore)
so its duration is known rather than discovered during an incident.

## Reliability risk register

| ID | Risk | Sev | Likelihood | Prio |
|---|---|---|---|---|
| R-01 | Firewall single VM, no standby | CRITICAL | Low | P1 |
| R-02 | `STORAGE` single storage node, outage plus backup loss | CRITICAL | Low | P1 |
| R-03 | Backups fail 3-2-1 (no offsite or immutable) | CRITICAL | Med | P1 |
| R-04 | Restore never rehearsed (unknown RTO) | HIGH | Med | P1 |
| R-05 | Secret-store circular dependency; bootstrap bundle not created | HIGH | Low | P1 |
| R-06 | HA in standby; manual node recovery | HIGH | Med | P2 |
| R-07 | Aged raidz1 on 10-13 yr disks | HIGH | Med | P2 |
| R-08 | No SLO / RTO-RPO / MTTR baseline | HIGH | High | P2 |
| R-09 | UPS A overloaded (8-minute runtime) | MEDIUM | Med | P2 |
| R-10 | Non-ECC RAM on quorum and secrets nodes | MEDIUM | Low | P3 |
| R-11 | Single NIC, no bond; single switch, no spare | MEDIUM | Low | P3 |
| R-12 | Firmware drift; no automated firmware baseline | MEDIUM | Low | P3 |
| R-13 | No warranty/EOL/BOM; hardware past vendor EOL | MEDIUM | High | P3 |
| R-14 | No Kubernetes/SNMP/interface observability | MEDIUM | Med | P3 |
| R-15 | Documentation drift | LOW | High | P3 |

## Backup and disaster recovery

### What is and is not protected

| Data | Backup | Gap |
|---|---|---|
| Cluster guests (VMs/CTs) | Nightly (7 daily / 4 weekly) on `STORAGE` | One copy, one node; restore unrehearsed |
| `ADMIN-WS` workstation | restic daily to `STORAGE` | One copy, same node; drilled monthly (OK) |
| ZFS datasets | Replicates only one dataset | Everything else single-copy |
| Firewall and switch config | age-encrypted, on-change, to remote git | The only truly offsite copies (OK) |
| Kubernetes PV / app state | None (NFS on `STORAGE` only) | HIGH: no independent PV backup |
| Secrets | Inside the backup set (circular) | No out-of-band bootstrap copy |

### 3-2-1 assessment: currently fails

Enterprise practice is 3 copies, on 2 media types, with 1 offsite (ideally one immutable or
offline). NetFRAME today has effectively 1 backup copy of most data, on 1 storage system, with 0
offsite for bulk data, 0 immutable, and 0 offline. The small config repos are the only offsite
element. `STORAGE` is therefore both a production dependency and the sole backup target: its loss
is an unrecoverable event for anything not in a config repo.

### RTO / RPO targets (documented; must be drill-validated)

| Tier | RTO | RPO | Reality check |
|---|---|---|---|
| Edge (firewall) | Under 1h | Last config | Cold-restore path exists, not timed |
| DNS (two resolvers) | Under 1h | 15 min | Secondary plus mirror, credible |
| Storage and backup | 4-24h | 24h | Single node; unrehearsed |
| Cluster guests | 2-8h | 24h | Manual (HA standby) |
| Kubernetes | 4-24h | Varies | PV data rides on `STORAGE` |
| Secrets | Bootstrap-gated | n/a | Needs out-of-band bundle first |

Restore order: (1) firewall edge, (2) DNS, (3) Proxmox quorum, (4) secret store, (5) storage and
backups, (6) core containers, (7) Kubernetes, (8) GPU workloads.

### Three DR actions, in order of leverage

1. **Create the out-of-band bootstrap bundle (DR-01):** age private key, secret-store admin token
   and export, restic password, console credentials, datastore key. Encrypted, on removable media,
   plus one offsite copy. Until this exists, total-site recovery has no clean entry point.
2. **Get one backup copy off `STORAGE` and offsite.** This is what turns `STORAGE` from an
   unrecoverable single point of failure into a recoverable one.
3. **Rehearse a restore** (one container and one VM to a scratch target) to validate or correct the
   RTO numbers above and build operator muscle memory. Record it as an after-action report.

## Proposed service-level objectives

The estate had no SLIs/SLOs. Proposed baseline:

| Service tier | SLI | Proposed SLO | Instrument with |
|---|---|---|---|
| Internet edge | WAN reachability | 99.5% monthly | Existing WAN collector |
| Internal DNS | Resolver success | 99.9% | Blackbox resolver probes |
| Core services | HTTP success | 99.5% | Blackbox HTTP (to add) |
| Storage / NFS | Mount availability | 99.5% | NFS probe (to add) |
| Kubernetes ingress | Request success | 99% | Kube metrics (to add) |

These are deliberately modest single-operator targets. The value is not the exact number: it is
having a measured signal and an error budget that tells you when to stop making changes.

## Companion work (also public)

- [Home-Lab](https://github.com/machismo0311/Home-Lab), the infrastructure itself: topology,
  runbooks, RCAs, and a self-testing virtual network in CI.
- [netframe-security-assessment-public](https://github.com/machismo0311/netframe-security-assessment-public),
  a redacted security assessment of the same environment.
- [netframe-ops-docs-public](https://github.com/machismo0311/netframe-ops-docs-public), the
  bare-metal build guide and disaster recovery plan referenced above.
- [netframe-monitor](https://github.com/machismo0311/netframe-monitor), a read-only cluster health
  monitor.

The full unredacted edition is kept in a private repository.

## Note

This is my own infrastructure, assessed under my own authorization, and published in redacted form
deliberately.
