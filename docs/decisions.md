# Decisions — closed, with rationale

> State as of Dec 6 2026. Do not re-litigate anything here without Diogo
> explicitly reopening it. Source: OpenWebUI memories `homelab/agent-stack`,
> `homelab/hardware`, `homelab/storage-backups`, `homelab/network`,
> `hardware/proxmox-host`, `hardware/personal-desktop`.

## Keep OpenCode Go ($10/mo) — CLOSED Nov 28 2026

The Nov 8 OpenRouter-primary plan is SHELVED, not merely unimplemented.
Usage shifted to heavy OpenCode agentic work; metered pricing wins on
light chat, flat wins on grind-heavy agentic use, and he crossed into the
second category. The old decision rule ("cancel Go if metered <$10/month
via LiteLLM tracking") is VOID — LiteLLM is bypassed by OpenCode entirely
and could never have measured it.
**Revisit trigger (only this)**: Go's rate limits actually bite (5-hour cap
= 20% of monthly allowance, window starts on first use; weekly cap = 50%,
resets Monday 00:00 UTC — one long weekend grind can hit a wall
mid-session). If it bites: Go Plus ($40/mo) or Extra Usage — NOT
OpenRouter. Surviving facts: OpenRouter top-ups $20+ carry ~5.5% fee;
avoid :free/cheap routes for private/work-adjacent content.

## Compute VETOED — owner statement Nov 28 2026

"I don't need more compute — I need storage, backups and RAM." The
i5-8500 is enough. Every hardware/build decision inherits this.

## Flat 192.168.1.0/24 is PERMANENT

Stated design intent. No VLANs, no SDN (moot). The separate OPNsense
question is below.

## OPNsense-return — REFINED Dec 2026, PARKED

If OPNsense ever returns it will be on a **dedicated fanless appliance**
(N305/N355 4× i226-V, ~€200–260, or N100 ~€150–200) — NOT the M700
(the add-on NIC death ended desktop-PC-as-edge for good). Purchase parked
until after the house purchase (~spring 2027). Migration plan if bought:
configure fully offline in Porto including a second WireGuard listener;
physical cutover on a Lisbon trip only; keep the CT 105 ISP-router forward
as fallback until the new tunnel is confirmed.

## M700 role — plan v4, STRONG LEAN (supersedes v3's bare-metal lean)

PVE on 128GB + PBS VM with the Corsair 500GB raw-passthrough as datastore,
12GB RAM. Chosen for interface familiarity + second-node optionality
(despite the ~1GB RAM 'PVE tax'). Bare-metal PBS on the 500GB alone
remains a build-day option; the two-disk bare-metal shape was ruled out by
preference. Stays **standalone — see the cluster decision below**.

## 2-node cluster — STANDALONE FIRST (decided-lean Nov 28)

The quorum trap: one survivor = exactly 50% = no quorum → `/etc/pve`
read-only mid-run; and **boot without quorum does not autostart guests**
→ the WireGuard-lockout nightmare (see remote-access.md). No qdevice
candidate exists. PBS backs up standalone nodes fine; joining a cluster
later is easy, leaving one is miserable. Cluster question stays moot
while the M700 is a PBS appliance (PBS boxes don't join PVE clusters).
ZFS replication (syncoid), if ever wanted, comes after PBS exists.

## Thaiphoon-modded laptop RAM — NEVER going into the host

CLOSED Nov 21 2026: marginal-RAM on a ZFS host holding Vaultwarden + Immich
with zero backups = silent-corruption risk on irreplaceable data. The RAM
kit, if bought, is a STOCK 2×16 DDR4-3200 kit (~€50); the host's old 2×8
sticks become spares.

## ARC cap 6 GiB — FINAL Nov 21 2026

Explicit bytes in `/etc/modprobe.d/zfs.conf`; do not use 0 (resolves to
¾ of RAM on Linux OpenZFS = 14.4GB here). Reopen only if hit rates stay
low AND the 32GB upgrade happens → then set explicit ~16 GiB.

## 2.5" caddy — MOOT (never ordered)

The EliteDesk goes 2× 2280 NVMe; the caddy physically blocks the second
2280 slot anyway. €0 wasted. The M.2 screw/standoff kit remains required.

## Immich deployment — Docker-in-LXC, no helper scripts

After a pve-helper-script install broke catastrophically on update, Immich
was rebuilt as Docker-in-LXC. Treat community helper-script-managed
installs carefully on services that matter.

## DECLINED — do not re-pitch

- **Nextcloud** — overlaps Immich + Actual + Memos; RAM-hungry.
- **CrowdSec / WAF** — attack surface is one UDP port.
- **More dashboards** — Homepage is already unused.
- **K3s** — far-future IaC target only; revisit post-32GB RAM; never as a
  current suggestion.

## Recorded lessons (behavioral, apply to all future doc updates)

- Never upgrade a recorded fact into a stronger claim ("selected" became
  "ordered" across retellings; the user corrected it). Preserve epistemic
  status verbatim.
- The owner physically owns the hardware and checks what he states — his
  statements beat photo-based or model-string inference (a wrong slot guess
  and a wrong "SN850X" decode both lost to his recollection).
- `replace` on a memory swaps the ENTIRE content — read before structural
  edits.
