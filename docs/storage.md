# Storage

> State as of Dec 6 2026 (audit Nov 21 2026, verified). Source: OpenWebUI
> memories `homelab/storage-backups`, `hardware/proxmox-host`.

## rpool (EliteDesk, single 512GB NVMe, ZFS)

- Size 472G, ALLOC 339G, FREE 133G, **CAP 71%, FRAG 44%** — high
  fragmentation; ZFS slows past ~70–80% full, so the capacity add (PM981a
  into M.2 #2) is genuinely justified.
- Scrub cadence ~monthly (Nov 8 2026 run repaired 0B) — keep it.
- by-id named single-disk stripe (`nvme-eui...-part3`), ONLINE, 0 errors.

### Dataset breakdown (Nov 21 audit)

| Dataset | Size | Notes |
|---|---|---|
| subvol-100 (jellyfin+docker) | 147G | biggest consumer; quota ≈200G |
| subvol-112 (immich) | 61.5G | quota ≈73G, was ~84% full — see below |
| rpool/var-lib-vz | 50.2G | vzdump dumps + ISOs sit here |
| vm-107 (minecraft) | 22.5G | |
| subvol-102 (navidrome) | 22.2G | quota ≈50G |
| vm-109 (unturned) | 7.85G | |
| subvol-111 (openwebui) | 7.81G | quota ≈24G |
| ROOT/pve-1 | 3.97G | root dataset only — NOT the pool total |

Other quotas: 104≈15G, 103/114≈10G, 105/108/110≈4G, 106≈2G, 113≈5G.
**VERIFY with `zfs get quota,refquota`** — values are from the audit, not
re-checked since.

### Immich quota — temporary stopgap

The Nov 21 2026 quota raise for subvol-112 drew on rpool's limited free
space. It **accelerates the pool crunch rather than solving it**. The
durable fix (new NVMe pool from the PM981a + likely migration of the Immich
library, or quota rebalancing) is still OPEN.

## ARC configuration

- **Final choice (Nov 21 2026): 6 GiB cap** — `zfs_arc_max=6442450944` in
  `/etc/modprobe.d/zfs.conf` + `update-initramfs -u -k all`.
- Gotchas learned en route:
  - `zfs_arc_max=0` is NOT "50% of RAM" (Solaris folklore). Linux OpenZFS
    computes `max(all-RAM − 1GiB, ¾ of RAM)` at module init → 14.40 GB
    (96% of RAM) on this 15.4 GiB-visible host — far too greedy for a
    hypervisor.
  - `echo 0` into the sysfs at **runtime is a no-op** — only an explicit
    byte value takes effect live.
  - Persistence is written but has **never been verified by an actual
    reboot** — check `cat /sys/module/zfs/parameters/zfs_arc_max` after
    the next one.
- Baseline at the old 2 GiB cap: demand-hit **73–92%** (arc_summary ddh%).

### ARC evaluation checklist (next keyboard session — gates the RAM kit)

- `arc_summary`: ddh% vs 73–92% baseline; ARC size vs the 6.00 GB cap;
  whether growth is MFU (real re-read benefit) vs MRU (media streaming
  through).
- `arcstat 1` for live behaviour.
- `free -h`: 'available' stays **≥2 GiB** under load.
- Confirm zfs_arc_max = 6 GiB survived any reboot.
- Decision it feeds: stock 2×16 DDR4-3200 kit (~€50). If bought, raise the
  cap to an explicit ~16 GiB.

## Capacity context

The host **is** capacity-constrained (~100GB free before the Immich quota
raise, less after). Growth drivers: Immich (only ever grows), Navidrome
music, Jellyfin media. The OpenWebUI LXC was already bumped 2→3GB RAM and
its data volume resized via `pct resize rootfs` after hitting 7.5/8GB —
evidence the 16GB host is thin.
