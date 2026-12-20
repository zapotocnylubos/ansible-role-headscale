# Changelog

## 1.2.1 (2026-12-20)

- A policy reload is remembered in `/srv/headscale/.reload-pending` until it is done: a run that stopped between
  putting the new policy in force and the reload leaves the next run to reload. On upgrade nothing changes on a running
  host: the server is neither restarted nor recreated.
- README: the backup recipe pauses Headscale while it copies the data, as the role's own dump does, so the copied
  database is consistent. Update a backup job made from the old recipe.
- Tests: a reload left undone, done by the next run; the server still healthy at the end, never restarted nor killed
  for memory.

## 1.2.0 (2026-12-20)

- The server runs as the image's non-root user, 65532, without `NET_BIND_SERVICE`; it still listens on 443 inside.
  On upgrade the role dumps the data, stops the server, hands the data volume's files to that user and starts it
  again: the control plane is away for seconds, connected hosts keep reaching each other, and every node and the
  server's keys stay. The server is stopped before the image is pulled and started, so a failed pull or health wait
  leaves the control plane down until the next run that succeeds. Going back to 1.1.0, which runs the server as root
  without capabilities, takes handing the files back to root first, as the README's "Upgrading and rolling back"
  shows.
- Every refusal of the role's own, the network's and the new volume's included, comes before it changes anything on the
  server.
- A change of Headscale's settings recreates the server through a hash in the compose file, also on the run after one
  that failed, rather than through a forced recreate of the stack.
- `/srv/headscale/config` belongs to the group 65532, for the server to read it.
- A Docker volume named `headscale_data` that Compose did not make for the stack is refused.
- Tests: check mode on a new host too, the test containers named `headscale-test-*`, and the way back to 1.1.0 and the
  upgrade from it.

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
