# Changelog

## 1.1.0 (2026-12-18)

- The stack's network is named `headscale`, after the stack, for a front that joins it; the old `headscale_default`
  is removed once nothing uses it. The upgrade recreates the server once.
- An empty `headscale_https_port` publishes no TLS port, for a front on that network that reaches Headscale there.
- README: sharing 443 behind a router that passes TLS through.

## 1.0.0 (2026-12-18)

- A Headscale server as a Compose stack, deployed by the compose_app role, with its own relay, TLS by Let's Encrypt,
  your certificate or a proxy, and a dump of its database and keys before every change.
- Clients that join with a single-use tagged key and never expire; tags and names kept in step with the inventory; the
  nodes no current client holds (hosts gone, old nodes of reinstalled ones) removed by node key, never in a run with
  --limit nor more than half at once; people dropped from the users removed with their devices.
- A policy closed by default, with the exceptions the other roles need (monitoring, backups, people's SSH), checked by
  the running server before it is used.
- Upgrades one minor version at a time, never back; Headscale and Tailscale pinned, updated by Renovate.
- Molecule tests of a server and two clients over HTTPS with a throwaway CA.
