# Changelog

## 1.0.0 (unreleased)

- A Headscale server as a Compose stack, deployed by the compose_app role, with its own relay, TLS by Let's Encrypt,
  your certificate or a proxy, and a dump of its database and keys before every change.
- Clients that join with a single-use tagged key and never expire; tags kept in step with the inventory; hosts gone from
  the inventory, and people dropped from the users, removed, never in a run with --limit.
- A policy closed by default, with the exceptions the other roles need (monitoring, backups, people's SSH), checked by
  the running server before it is used.
- Upgrades one minor version at a time, never back; Headscale and Tailscale pinned, updated by Renovate.
- Molecule tests of a server and two clients over HTTPS with a throwaway CA.
