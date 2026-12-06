# Open questions

> State as of Dec 6 2026. Items presumed-but-unconfirmed, with how to
> verify each. Source: OpenWebUI memories `homelab/gaps`, `homelab/dns`,
> `homelab/network`, `homelab/ops`.

## Network / DNS

- **AdGuard `.lan` / `.home.lan` rewrites vs final `.200+` IPs** — the
  rewrites may still predate the CTID+100 migration. Verify: resolve a
  handful of names (pve.lan, openwebui.home.lan, adguard.lan) and compare
  against the inventory table; fix in AdGuard DNS rewrites.
- **CT 101/103/104 IPs** (.201/.203/.204 presumed by the rule, never
  confirmed). Verify: `pct list` / check each CT's network config.
- **Transmission/Soulseek port-forward recreation** — the old forwards
  lived on the dead OPNsense box; only the WG port (redacted value, on the
  router) and the slskd port (redacted) are verified on the ISP router. Verify: check the router's forward list;
  external probes (no NAT hairpinning internally).
- **Traefik container networking inside each LXC** — deciding fact for
  roadmap Tier 1 label-discovery: do containers publish on LXC-IPs/host
  networking (option A works) or per-LXC bridges (discovery succeeds but
  routing fails)? Verify: `docker ps` port mappings per LXC at the build.

## Storage / host

- **ARC evaluation** — deferred to next keyboard session; gates the 2×16
  RAM kit. Checklist in [storage.md](storage.md). Also verify the cap
  survived a reboot (never tested).
- **Per-LXC CPU/RAM/disk allocations** — undocumented. Verify: audit with
  `pct config` per CT if ever needed for the update policy or k3s sizing.
- **LXC subvol quotas** (≈ values in storage.md) — re-verify with
  `zfs get quota,refquota`.

## Backups (at build time)

- Desktop free space on the 1TB WD Blue (restic target).
- ISP upload speed both ends (Lisbon→Porto seeding time).
- Exact Immich library size (sizing).
- **Syncoid target placement under plan v4** — the 500GB is raw-passthrough
  to the PBS VM, the 128GB boot is too tight for Immich+Vaultwarden
  replication. Feeds the 256GB-vs-128GB M700 boot SSD decision
  ([roadmap.md](roadmap.md)).

## Operations

- **Update policy** — none settled; habit admittedly sloppy; open to a
  simple policy. Ansible considered-not-committed as the vehicle.
- **Uptime Kuma notification channel** — none configured; Tier 1 ntfy
  wiring is the fix.
- **SSH access method + per-LXC secrets layout** — undocumented and
  inconsistent (plain `.env` per LXC). Settle a convention when IaC/doc
  work touches each box.
- **Go usage meters** — the two measurement commands in
  [agent-stack.md](agent-stack.md) have never been run; run at next
  keyboard session (with a fresh key if automated, never the main one).
