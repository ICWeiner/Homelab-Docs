# Agent stack (LXC 111, 192.168.1.211) + OpenCode

> State as of Dec 6 2026. Source: OpenWebUI memories `homelab/agent-stack`,
> `homelab/openwebui`, `homelab/ops`, `platform/memory-ops`.

## LXC 111 — /opt/openwebui (docker-compose)

- `open-webui` on :3000 (version 0.13.3 late Nov 2026; actively upgraded —
  recheck API quirks after each upgrade). One admin account.
- `litellm` on 127.0.0.1:4000 with master key + usage DB in postgres
  (`litellm-db`). **Only upstream: OpenCode Go — and it stays that way**
  (see [decisions.md](decisions.md)).
- `searxng` on :8080. Inside LXC 111, Open WebUI reaches it at
  `http://searxng:8080`; from the outside it is
  `http://openwebui.home.lan:8080` (the OpenCode MCP uses this).
- Open WebUI prefs: Enter inserts a newline, Shift+Enter sends; web search
  enabled by default for models, backed by the local SearXNG.

### sync_model_list.py — NEVER hand-edit litellm_config.yaml

`/opt/openwebui/sync_model_list.py` (python3 stdlib) mirrors
`GET https://opencode.ai/inference/go/openai/v1/models` daily via systemd
timer `opencode-model-sync.timer` (04:30 + up to 15 min jitter,
Persistent=true; service `opencode-model-sync`). The `model_list` in
`litellm_config.yaml` is **generated**.

- Keeps `type=chat` models only; regenerates preserving the `x-go` anchor;
  injects `model_info` max_input/max_output_tokens from upstream limit
  fields (all models now advertise context limits to Open WebUI).
- Guards: upstream unreachable or <5 models → keep current config; YAML
  validated in a throwaway litellm container before swapping (gotcha: the
  litellm image ENTRYPOINT swallows bare commands — needs
  `--entrypoint python`).
- Atomic file swap + `docker restart litellm` ONLY when the catalog
  actually changed (idempotent otherwise); post-restart health poll
  `/health/liveliness` 150s with auto-rollback to `litellm_config.yaml.bak`.
- Tuning knobs at top of script: `EXCLUDE` set, `MIN_MODELS`,
  `HEALTH_TIMEOUT_S`; `--check` prints the pending diff without touching
  anything. Original hand-written config preserved at
  `litellm_config.yaml.orig`.
- **Model REMOVAL is part of mirroring** — Open WebUI presets pinned to a
  dropped model break on the next sync.
- Open WebUI side needs no config: it lists whatever LiteLLM
  `/v1/models` returns; stale picker → page refresh or re-verify the
  LiteLLM connection in Admin Settings.
- First run Dec 5 2026: 19 → 31 models.

## OpenCode (workstation side)

- OpenCode CLI v2.2.6 on Node 24; config
  `~/.config/opencode/opencode.jsonc` (backup:
  `opencode.jsonc.bak.20261108-155911`). Hosted web search disabled
  (`websearch: false`).
- MCP servers: `searxng` (`npx -y mcp-searxng`, first npx run downloads —
  allow startup time) and `openwebui-kb` (`npx -y
  open-webui-knowledge-mcp-server`, token via
  `{file:~/.secrets/openwebui-api-key}`).
- **OpenCode calls the Go endpoint directly, bypassing LiteLLM entirely**
  — LiteLLM has no visibility into agentic usage, and its spend tracking /
  virtual keys were never configured. LiteLLM can never answer "what would
  metered have cost".

## Usage measurement (the only real source)

- `curl -s https://opencode.ai/inference/go/v1/usage -H "Authorization:
  Bearer $OPENCODE_API_KEY"` — three meters (rolling 5-hour, weekly,
  monthly) with status/percent/resetsAt. **Do not poll with the main Go
  key** (it spends the subscription); if automation is ever wanted, mint a
  fresh key and revoke it after.
- `opencode stats --days 30 --json` (also `--models` / `--cost`) — usage
  from local session logs.
- Status: not yet run as of Nov 28 (no computer access that day).

## Open WebUI API notes (verified on 0.11.4 — recheck after upgrades)

- Memories: `GET /api/v1/memories/` lists all; **`?query=` is ignored** —
  filter client-side. Bearer key at `~/.secrets/openwebui-api-key`
  (chmod 600).
- Retrieval: `POST /api/v1/retrieval/query/doc` with `collection_name` +
  query. Knowledge: `/api/v1/knowledge` (currently **0 knowledge bases**;
  the workspace.knowledge permission is false, so the UI hides it).
- Memory search fails on long multi-word queries — **use 1–2 keywords** or
  list everything and filter locally.
- Memory writes: `replace` swaps the ENTIRE content — read current content
  first and compose old+new together (a replace with only the new addition
  once silently dropped a whole committed roadmap).
