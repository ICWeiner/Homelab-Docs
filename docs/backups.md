# Backups

> State as of Dec 6 2026. Source: OpenWebUI memories `homelab/storage-backups`,
> `homelab/apps`, `hardware/personal-desktop`.

## Current state: ZERO backups

No Proxmox Backup Server, no vzdump target, no off-site copy, and **no
restore has ever been tested**. This is the lab's biggest risk.

- **Vaultwarden (LXC 114)** holds all passwords; **Immich (LXC 112)** holds
  all photos/videos. Both are irreplaceable — everything else is rebuildable.
- The `39G vzdump-lxc-112-2026_03_31` archive in `/var/lib/vz/dump` is a
  **migration safety snapshot from the pre-Docker rebuild, not a backup**
  of the current Immich install. There is effectively no real Immich backup.
- Cautionary precedent: the original pve-helper-script Immich install broke
  catastrophically on an update, forcing a full rebuild into Docker-in-LXC.

## Two-tier plan (adopted direction, not yet built)

- **Tier 1 — local**: vzdump snapshots onto the new NVMe pool (once the
  PM981a is installed) for fast full-VM restore. Tier-1 dumps must move OFF
  `rpool/var-lib-vz` (they currently consume pool free space).
- **Tier 2 — off-site (Porto)**: file-level **restic** (or borg) over
  SSH + WireGuard to Diogo's desktop — dedup deltas suit the WAN crossing;
  the desktop is not 24/7 and residential upload is limited, so the first
  full seed is the pain point.
- Sizing: the irreplaceable subset is ~60–70G (Immich library ≈55–60G +
  Vaultwarden) → the 1TB WD Blue HDD target is more than enough for weekly
  restic with 8-week retention.
- **Healthchecks** (self-hosted dead-man's switch) goes live when the restic
  tier does; silence = alert via ntfy.
- Cheap first step (needs no new hardware): back up text/config only —
  `/etc/pve`, docker-compose files, Traefik YAML/certs, `.env` files,
  Vaultwarden DB, AdGuard config — to the Porto machine. This repo's
  existence is a step in that direction for the lab's knowledge.

## M700 build plan v4 (strong lean, not locked; supersedes v3)

**PVE on the 128GB (boot) + PBS as a VM with the desktop's 500GB 2.5" SATA
SSD (Corsair Force LE) as datastore via raw passthrough.** 12GB RAM (8+4,
the spare 4GB stick confirmed DDR4, Flex Mode).

- Stated needs (owner, Nov 28 2026, authoritative): **storage, backups, RAM
  — explicitly NOT compute.** The PVE layer is justified by interface
  familiarity + second-node optionality, not compute; the 'PVE tax' (~1GB
  RAM + a second OS to update) is accepted.
- The alternative shape (a) — bare-metal PBS on the 500GB alone — stays
  open; build day can still flip to it. The two-disk bare-metal shape
  (PBS boot on 128 + datastore 500) was ruled out by preference.
- RAM is enough for either shape (bare-metal PBS ~2–4GB; PVE host ~1GB +
  PBS VM 2–4GB leaves ~7–8GB headroom).
- **Cluster implication**: 'second PVE node' convenience in full = joining a
  cluster → re-opens the 2-node quorum trap (see
  [remote-access.md](remote-access.md)). Two standalone PVE nodes = familiar
  UI without the trap. PBS backs up standalone nodes fine; joining a cluster
  later is easy, leaving one is miserable.

### Corsair 500GB risk — accepted Dec 6 2026

A 2016 planar-NAND (Phison S11) drive with ~62 TiB lifetime writes is the
least trustworthy disk available, but failure costs backup history and
restore convenience, NOT data (primaries live on the EliteDesk; the
irreplaceable subset is independently covered by the Porto off-site tier).
**Mitigations adopted**: monthly PBS verify job, ntfy alerts on backup
failures (Tier 1 wiring), ongoing SMART watch on the M700.
(SMART short-test PASSED Dec 5 2026; raw dump at `~/smart-all.txt`.)

## Drive allocation table (Dec 6 2026)

| Drive | Role | Status |
|---|---|---|
| PM981a 512GB (wiped) | EliteDesk M.2 #2 — capacity + Tier-1 vzdump pool | screws ~€4 NOT ordered |
| Corsair Force LE 480GB | M700 PBS datastore (raw passthrough under v4) | risk accepted w/ mitigations |
| WD Blue 1TB HDD | Porto off-site restic target | SMART clean, oldest drive |
| M700 current 128GB | PVE boot under v4 (retired only under shape a) | may be replaced by a new M.2 SATA boot SSD — see [roadmap.md](roadmap.md) |

## Open sizing unknowns (at build time)

Desktop free space on the 1TB HDD; ISP upload speed both ends; exact Immich
library size; syncoid target placement under v4 — raw passthrough means the
500GB cannot host the syncoid ZFS dataset, and 128GB boot is too tight for
Immich ~61.5G (growing) + Vaultwarden → favors the 256GB boot option.
