# Network

> State as of Dec 6 2026. Source: OpenWebUI memories `homelab/network`,
> `homelab/dns`, `homelab/traefik`, `homelab/location`.

## Topology

- **Single flat 192.168.1.0/24 — permanent design.** No VLANs. (Stated
  owner intent; the separate question of whether OPNsense ever returns is
  a closed-ish question — see [decisions.md](decisions.md).)
- ISP router: DHCP pool `.2–.198`, NAT, No-IP DDNS updates, port-forwards.
- Proxmox host `pve` = `.199`; every LXC static = `.200+` with last octet =
  **CTID + 100** (dormant VMs: 107 → `.207`, 109 → `.209`, set in-guest).
- Wi-Fi near the lab is provided by a small ASUS router (ISP router is
  physically far); lab side is a dumb switch + pve node.

## DNS

AdGuard Home (LXC 108, `.208`) provides DNS + ad blocking. Domain is
`.lan`, served via AdGuard DNS rewrites:

- `<service>.lan` → Traefik (LXC 106, `.206`) — e.g. `pve.lan`,
  `adguard.lan`, `openwebui.lan`. HTTP 80 redirects to HTTPS 443.
- `<service>.home.lan` → direct IP of the hosting LXC, bypassing Traefik —
  e.g. `openwebui.home.lan:3000`.

**UNVERIFIED**: whether the rewrites were updated to the final `.200+` IPs —
spot-check names before relying on them
(see [open-questions.md](open-questions.md)).

## TLS

Traefik currently uses a **homemade/private CA** whose root is imported
manually on devices. Service onboarding is manual: a cert plus a
hand-written Traefik YAML per service. Planned replacement: real domain +
Cloudflare DNS-01 auto-certs (see [roadmap.md](roadmap.md)).

## Port-forwards (ISP router, verified as of Nov 22 2026)

- WireGuard UDP port (value redacted — see
  [remote-access.md](remote-access.md)) → `192.168.1.205` (WireGuard
  CT 105) — externally confirmed.
- slskd listen port (value redacted, same place) → `192.168.1.202`
  (navidrome CT — NOT `.211`, that is openwebui). Verified externally via
  check-host.net probes from 3 nodes.

**UNVERIFIED**: the old OPNsense-era Transmission/Soulseek forwards —
whether they were recreated on the ISP router is not confirmed.

Note: the ISP router lacks NAT hairpinning — self-browse from inside the
LAN fails and internal tests are meaningless for external reachability;
only external probes count.

## Remote client config

Laptop WireGuard tunnel: client config used `AllowedIPs = 0.0.0.0/0` (full
tunnel) as of Nov 2026; the wanted end state is **split tunneling** — only
the tunnel subnet + lab LAN via WG, everything else direct, plus split DNS
for `~home.lan` via systemd-resolved. Peers: Diogo's phone, laptop,
desktop plus two more personal devices.

## History (so stale references are recognizable)

- Pre-Nov 21 2026: ISP router in **bridge mode** in front of OPNsense,
  which routed/NAT'ed a `192.168.20.0/24` segment. The lab briefly lived
  on that subnet (the OpenCode config comment mentioning `192.168.20.196`
  is from this era).
- Nov 21 2026: OPNsense's **add-on NIC died** (onboard NIC still works);
  the router came out of bridge mode and took over DHCP/NAT/DDNS directly.
- First interim IPs (pve `.10`, adguard `.151`, traefik `.251`,
  wireguard `.229`) were superseded within hours by the CTID+100 scheme —
  treat any reference to them as stale.
