# Inventory

> State as of Dec 6 2026. Source: OpenWebUI memories `homelab/inventory`,
> `homelab/hardware`, `hardware/proxmox-host`, `hardware/personal-desktop`.

## Hosts

### HP EliteDesk 800 G4 Mini — Proxmox node `pve` (192.168.1.199)

- CPU: Intel i5-8500 (6C/6T, Coffee Lake) — confirmed by owner; "more than
  enough processing", compute is not a need.
- RAM: 2×8GB DDR4-3200, running 2667 MT/s. Upgrade path: stock 2×16 kit
  (~€50, NOT ordered; gated on the ARC eval).
- Storage: single 512GB NVMe (Samsung PM981, `MZVLB512HAJQ-00007`,
  SN S3W9NF0K800531, FW EXA7202Q) — SMART healthy (3% used, 17.7 TBW,
  0 media errors). SMART "Sensor 2 = 91 °C" is a fictional/unpopulated OEM
  sensor; composite 55 °C, zero thermal-throttle events.
- ZFS `rpool` single-disk stripe, by-id named — see [storage.md](storage.md).
- Three M.2 slots total: two 2280 storage + one 2230 WLAN. Second 2280 slot
  FREE — the wiped laptop PM981a is destined for it, blocked only on an
  M.2 screw/standoff kit (~€4, NOT ordered; screws are non-standard and the
  two slots may not take the same screw type).
- The 2.5" SATA caddy physically blocks the second 2280 slot when installed
  → the machine is EITHER 2× 2280 NVMe OR 1× NVMe + 2.5" caddy. The caddy
  route is dead (never ordered, moot); HP caddy kit P/N is 3TK91AA if ever
  revisited.

### Lenovo ThinkCentre M700 Tiny — future PBS box

- i5-6500T, B150 chipset. M.2 socket is **SATA-only** — NVMe drives are
  incompatible (PSREF + field reports). Needs standard B+M-keyed M.2 SATA.
- Currently: 128GB SATA M.2 + single 8GB SO-DIMM (second socket free;
  a spare 4GB stick is confirmed DDR4 → 8+4 = 12GB).
- Add-on NIC dead; onboard NIC fine. Add-on replacement ~late Dec, only
  needed for multi-port roles.
- Build plan: see [backups.md](backups.md) (plan v4, strong lean).

### Lab-site misc

- No UPS, no managed switch, no separate AP (deliberate — power-cut
  survival not a concern). Dumb switch + pve node + a small ASUS router for
  Wi-Fi (the ISP router is physically far from the lab).

## Guests

IP rule: static IP last octet = **CTID + 100** (`.200+`). See
[network.md](network.md).

| CTID | IP | Role | Notes |
|---|---|---|---|
| 100 | .200 | jellyfin + Transmission/Sonarr/Radarr/Bazarr | Prowlarr present, unused |
| 101 | .201 | postgres | dormant, dev-only; IP presumed by rule, unconfirmed |
| 102 | .202 | navidrome + slskd + music pipeline | see [music-pipeline.md](music-pipeline.md) |
| 103 | .203 | homepage | dormant; IP presumed, unconfirmed |
| 104 | .204 | uptime-kuma | dormant; IP presumed, unconfirmed; no notification channel configured |
| 105 | .205 | wireguard (wg-quick + WGDashboard) | **critical lifeline** — see [remote-access.md](remote-access.md) |
| 106 | .206 | traefik | reverse proxy for all services |
| 108 | .208 | adguard | DNS + ad blocking for the lab |
| 110 | .210 | actualbudget | active |
| 111 | .211 | openwebui + litellm + searxng | see [agent-stack.md](agent-stack.md) |
| 112 | .212 | immich | **IRREPLACEABLE** — all photos/videos |
| 113 | .213 | memos | light use |
| 114 | .214 | vaultwarden | **IRREPLACEABLE** — all passwords |

VMs (IP set inside the guest on next boot; not covered by the LXC rule):
VM 107 minecraft → .207, VM 109 unturned → .209 — powered on only while in
use (resource cost). VM 107 disk 22.5G, VM 109 disk 7.85G.

Most hosts started as bare-metal LXCs and are now **Docker-in-LXC**.
LXC IDs are stable and referenced by Traefik configs and service DNS —
do not renumber casually.

## Drive spares & allocation (updated Dec 6 2026)

| Drive | Destination | Status |
|---|---|---|
| Laptop Samsung PM981a 512GB (wiped Nov 21 2026) | EliteDesk M.2 #2 (capacity) | waiting on M.2 screw kit (~€4, NOT ordered) |
| Desktop Corsair Force LE 480GB SATA SSD | M700 PBS datastore (raw passthrough) | risk accepted Dec 6 with mitigations — see [backups.md](backups.md) |
| Desktop WD Blue 1TB SATA HDD (WD10EZEX) | Porto off-site restic target | oldest drive (2017 or earlier), SMART clean |
| Desktop SN850 1TB NVMe / MX500 2TB SATA | stay in the Porto desktop | not lab drives |

M700 boot SSD: purchase reopened Dec 2026 (M.2 **SATA** required) — see
[roadmap.md](roadmap.md) for candidates and the 256GB-vs-128GB question.
