# Roadmap

> State as of Dec 6 2026. Committed Nov 28 2026 (user-adopted — **not a
> menu**). Source: OpenWebUI memories `homelab/software-roadmap`,
> `homelab/hardware`, `homelab/gaps`.

## Sequencing lock

ARC eval (next keyboard session) → RAM kit decision → Tier 1 + 1.5 on the
~late-Dec Lisbon build → Healthchecks when restic goes live → Tier 2
post-32GB RAM. Spend: only the domain (~€5/yr).

## Tier 1 — rides the ~late-Dec Lisbon build (config on existing boxes)

1. **ntfy** (self-hosted push) — the alert CHANNEL. First job: wire
   Uptime Kuma (LXC 104, unwatched dashboard so far) to it; then the pipe
   for backup failures, healthcheck silence, PBS errors. ~20 min, ~30MB.
2. **Traefik upgrade** (LXC 106) — two separable halves:
   - *Unconditional*: real domain + Cloudflare DNS-01 + automatic certs —
     the bulk of the value, proceeds regardless of topology.
   - *Conditional*: Docker-label auto-discovery. Labels live on each LXC's
     own Docker daemon; Traefik in CT 106 only sees CT 106's daemon
     natively (docker-in-LXC-per-service makes cross-CT labels invisible).
     Options: (A) bind-mount each LXC's docker.sock into CT 106 + multiple
     docker providers + `useBindPortIP:true` — works ONLY IF containers
     publish on LXC-IP or host networking; (B) TCP 2375/2376 daemon
     exposure — root-equivalent attack surface, avoid; (C) Consul catalog —
     overkill; (D) **fallback: keep the file provider, GENERATE the YAML
     from the CTID+100 convention** (script or first Ansible playbook) —
     80% of the convenience, zero new data-path parts.
     Deciding fact (unknown — check at the build): how containers are
     networked inside each LXC. Hand-written YAML presumably targets
     routable LXC IPs → hints (A)-compatible. Scope discipline: onboarding
     happens a few times a year; discovery is a convenience optimization,
     not a blocker; DNS-01 must not wait on it.

## Tier 1.5 — storage/DR side, same trip (ZFS on the EliteDesk)

3. **Sanoid** — snapshot POLICY for rpool = the oops/ransomware/upgrade-
   breaks recovery layer.
4. **syncoid** — ZFS replication over plain SSH, no cluster → replicate
   subvol-112 (Immich) + subvol-114 (Vaultwarden) to an M700 dataset at
   15–60 min RPO. Decouples the DR benefit from the 2-node quorum trap.
   **Open flag**: under build plan v4 the 500GB is raw-passthrough to the
   PBS VM so it cannot host the syncoid dataset; the 128GB boot is too
   tight — see the 256GB size question below.
5. **Healthchecks** (self-hosted) — dead-man's switch for backup jobs
   (restic off-site, PBS); silence = alert via ntfy. Goes live when the
   restic tier does.

## Tier 2 — DevOps practice (post-2×16-RAM-kit)

6. **Forgejo** (private git) + 7. **Woodpecker CI** — justified by the
   DevOps career goal AND a real first job: the music pipeline scripts
   (music-import/watch/fill/tags/covers/status, grab-*.py) live unversioned
   in /root on CT 102; a predecessor script was already lost once.
   First repo: migrate + version + CI-lint them.

## Purchases (epistemic status preserved — nothing is ordered)

| Item | Cost | Status |
|---|---|---|
| M.2 screw/standoff kit (EliteDesk PM981a install) | ~€4 | NOT ordered — blocks the whole EliteDesk storage upgrade |
| 2×16 DDR4-3200 SO-DIMM stock kit | ~€50 | NOT ordered — gated on the ARC eval |
| Real domain (Traefik DNS-01) | ~€5/yr | NOT purchased — the only planned spend |
| M700 M.2 **SATA** boot SSD | €15–42 | NOT purchased — reopened Dec 2026 |

M700 M.2 candidates (researched Dec 4 2026, used OK, ≥64GB, boot-only;
NVMe **incompatible** on the B150 board — standard B+M-keyed M.2 SATA fits):

- OLX Valongo €15 — Samsung/HP OEM MZNLN128HAHQ 128GB (HP P/N
  855639-001), near Porto — top pick at 128GB.
- OLX Seixal €30 — Samsung PM871a 256GB; OLX S. Mamede €35 — 256GB
  Phison S11; Amazon.es Intenso Top 256GB €41,62.
- Avoid: Worten Kingston 240GB at €113,99 (scalped).
- **SIZE FLAG (decision open at purchase)**: a 256GB boot disk would host
  PVE + the Tier 1.5 syncoid dataset comfortably; the €15 128GB pick would
  not — weigh it before buying.

## Declined / deferred (do not re-pitch — see decisions.md)

Nextcloud, CrowdSec/WAF, more dashboards: declined for good. K3s: far
future, post-32GB. Considered but not committed: Ansible (candidate
vehicle for the update policy + Traefik YAML generation), Prometheus/
Grafana/Netdata, Paperless-ngx (re-decide when house T3 paperwork starts),
Recyclarr, n8n. OPNsense appliance: parked until after the house purchase
(~spring 2027).
