# Remote access — the lifeline

> State as of Dec 6 2026. Source: OpenWebUI memories `homelab/location`,
> `homelab/network`.

The lab physically lives in **Lisbon**; Diogo lives in **Porto** (~3 hour
drive). Everything is managed remotely. There is no out-of-band access, no
UPS, and no one on site.

## The chain (single-threaded)

1. No-IP DDNS: the **ISP router itself** updates a No-IP DDNS hostname
   (value redacted for this public repo — recorded in Vaultwarden and on
   the router).
2. ISP router port-forward: the **WireGuard UDP port (value redacted,
   same place) → 192.168.1.205**.
3. **WireGuard on CT 105** (wg-quick + WGDashboard), original client keys —
   phones reconnected with zero client changes when it came back into
   service Nov 21 2026.

WireGuard peers: Diogo's phone, laptop, desktop + two more personal devices.

## Rules

- **Never change firewall / WAN / VPN / ISP-router config casually.**
  Prefer changes that cannot lock out remote access; test with a second
  session held open before dropping the first.
- If this chain breaks, the only fix is a **physical trip to Lisbon**.
- CT 105's WireGuard, the ISP router's port-forward + DDNS updater, and WAN
  reachability are the highest-availability parts of the lab — they outrank
  every other work item.

## Related trap (future clustering)

If the EliteDesk and M700 are ever clustered: a boot **without quorum does
not autostart guests**. Nightmare scenario on record: M700 dead + power
blink → EliteDesk reboots alone → CT 105 WireGuard never starts → remote
lockout, 3h drive. This is a recorded reason the M700 build stays
standalone (see [decisions.md](decisions.md)); any future cluster needs a
qdevice or a documented `pvecm expected 1` break-glass procedure.

## Fallback knowledge

- Original WireGuard client keys still work everywhere; restoring access
  is a matter of the port-forward + DDNS being intact.
- The planned second WireGuard endpoint (e.g. on a future OPNsense
  appliance or the PBS box, which is Debian underneath) would de-risk the
  single-thread — it is part of the OPNsense-appliance migration plan, not
  yet committed hardware.
