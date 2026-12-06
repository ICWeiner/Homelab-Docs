# Music pipeline (CT 102, navidrome, 192.168.1.202)

> State as of Dec 6 2026 (pipeline v2, Nov 22–25 2026). Source: OpenWebUI
> memories `homelab/music-pipeline`, `homelab/media`.

## Flow

slskd (SoulSeek web UI at `https://soulseek.navidrome.lan`) downloads
albums into **`/opt/slskd/downloads`** (NOT `/opt/downloads` — v1 path is
stale). `music-watch.service` imports each folder as its transfers complete,
**blocking on errored/aborted/rejected transfers** so no partial albums
enter the library. The opus library is shared back to SoulSeek as
'Library' (read-only mount, ~6600 files); the library root has a README.md
explaining the Opus 128k convention to browsing peers. slskd retry
attempts raised to 6.

## Tools (in /usr/local/bin; driver templates /root/grab-*.py)

- `music-import` — converts all audio to **Opus 128k VBR 48kHz** (the old
  script's quality), preserves folder structure/names/tags and sidecar
  artwork, verifies each track, deletes source only if zero failures
  (`--keep` to retain). **Merges into existing library entries** (fills
  truncated imports, never skip-deletes).
- `music-watch` (v4) — leaf-name matching, blocks Aborted/Errored/Rejected.
- `music-fill` — re-grabs fuller copies of truncated entries.
- `music-tags` — translates Cyrillic tags.
- `music-covers` — fetches 600×600 art via iTunes term-search then
  artistId-lookup.
- `music-status`.

## Library naming (v2, as of 2026-11-22)

Entries are named `Artist - Album` (per-album) or `Artist`
(multi-album/discography folders), derived from tags at import time.
The **`_converted` suffix is retired**; old entries were mass-renamed
(restore mapping at `/opt/navidrome/.rename-log.txt`). Tagless entries
(doujin rips, some peer rips) fall back to folder name minus suffix and
may still need artist stamping.

## Hard-earned lessons

- Peer transfers die in three disguises recorded as "Completed, …":
  **Aborted, Rejected** (per-user queue caps), and **Errored** — all three
  are failures; purge via
  `DELETE /api/v0/transfers/downloads/{user}/{id}?remove=true`
  (id = transfer **GUID**, not filename).
- Always enqueue **per-album, <20 files, 8s spacing** — never whole
  discographies. Avoid peers with queue ≥99 or 300 kB/s for large grabs.
- Slow peers can be cancelled via the same DELETE endpoint.
- Searches are probabilistic — retry with query variants. Doujin music is
  found via catalog codes (e.g. PAEG) and one-word artist names
  (crowsclaw), not English spellings.
- Doujin rips arrive **TAGLESS** — stamp artist/album from folder names
  BEFORE navidrome scans, or each album becomes its own artist; navidrome
  groups by exact tag strings (`CROW'SCLAW` ≠ `CROW'S CLAW`).
- Dedupe multi-peer enqueues by normalized folder names (strip
  years/brackets).
- The slskd listen port is port-forwarded on the ISP router to
  `.202` (value redacted for the public repo — on the router/Vaultwarden) —
  that forward is what makes the share reachable. Internal
  self-browse tests are meaningless (no NAT hairpinning); use external
  probes.

## History / risk

Music was originally downloaded manually and batch-converted with a custom
script; that script was **lost** in a container move (bare-metal → Docker)
and had to be rewritten as the current pipeline. The current scripts are
unversioned in `/root` and `/usr/local/bin` — migrating them into version
control is the committed first Forgejo repo (Tier 2, see
[roadmap.md](roadmap.md)).
