# Homelab

Versioned, durable record of Diogo's homelab. Direction (Dec 2026):
documentation-first; IaC is deferred to an eventual k3s implementation, far
off. Until then this repo is the lab's single source of truth for state,
decisions, and plans.

These docs were seeded on Dec 6 2026 from the OpenWebUI memory store
(61 lab-relevant memories). The memory store remains the append-only
upstream for chat-side context, but this repo is the long-term home —
when the lab changes, update the relevant doc here.

## Index

| Doc | Contents |
|---|---|
| [docs/inventory.md](docs/inventory.md) | Physical hosts, drives, CTID/IP guest table |
| [docs/network.md](docs/network.md) | Flat network design, addressing rule, DNS, port-forwards, history |
| [docs/remote-access.md](docs/remote-access.md) | The WireGuard lifeline and its rules |
| [docs/storage.md](docs/storage.md) | ZFS rpool layout, quotas, ARC configuration |
| [docs/backups.md](docs/backups.md) | Backup state, two-tier plan, M700 PBS build |
| [docs/music-pipeline.md](docs/music-pipeline.md) | CT 102 SoulSeek→Opus pipeline |
| [docs/agent-stack.md](docs/agent-stack.md) | LXC 111 (Open WebUI/LiteLLM/SearXNG), OpenCode Go |
| [docs/roadmap.md](docs/roadmap.md) | Committed tiers, sequencing, purchases |
| [docs/decisions.md](docs/decisions.md) | Closed decisions with rationale — do not re-litigate |
| [docs/open-questions.md](docs/open-questions.md) | Presumed-unconfirmed items and how to verify each |

## Conventions

- Every doc opens with a *state as of* line — staleness should be visible.
- Epistemic status is preserved verbatim: **presumed ≠ confirmed**,
  **selected ≠ ordered**, **planned ≠ done**.
- Decisions live in `decisions.md` with rationale; anything listed there as
  declined stays declined unless Diogo reopens it himself.
- Out of scope: personal/finance/career context — this repo documents the
  lab only.
