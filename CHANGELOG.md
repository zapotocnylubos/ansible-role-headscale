# Changelog

## 1.4.4 (2026-12-27)

- An upgrade that keeps the server's container, as one to 1.4.3 does, no longer fails with "headscale did not become
  healthy". The server ran all along: Docker calls it unhealthy for seconds after the pause of the dump, for which the
  role now waits. If 1.4.3 failed on your host, apply this version: it finishes what was left to do.
- On upgrade, the server dumps its data, paused for a moment, and keeps running. Clients do not change.

## 1.4.3 (2026-12-27)

- The server starts again after a crash that follows a policy reload. 1.4.2 did so only after a reboot, although it
  claimed both: Docker still took the reload's signal for a stop by hand. The reload no longer goes through Docker.
- On upgrade, the server dumps its data, paused for a moment, and keeps running: only a comment in its compose file
  changes. Clients do not change.

## 1.4.2 (2026-12-27)

- The server starts again after a reboot or a crash that follows a policy reload. Docker took the reload's signal for
  a stop by hand, so after any change of the policy the next reboot left the network without its server until
  `docker start headscale-headscale-1`.
- On upgrade, the server dumps its data, paused meanwhile, and is recreated: the control plane is away for seconds,
  while connected hosts keep reaching each other. Clients do not change.

## 1.4.1 (2026-12-26)

- Headscale 0.29.9, built with a Go release and dependencies that fix vulnerabilities in HTTP, JSON and MIME handling.
- On upgrade, the server dumps its data, paused meanwhile, and is recreated: the control plane is away for seconds,
  while connected hosts keep reaching each other; nobody joins again. Clients do not change.
- Going back to an earlier release of the role, set `headscale_version: 0.29.9` with it, or restore the dump as the
  README says: the role refuses to take the server back to the older Headscale that release pins.

## 1.4.0 (2026-12-23)

- The backup store's port is granted only to the tags of the hosts marked `backup_client` or `backup_verifier`, the
  store itself left out, not to every server. Grants go by tag: a host that shares a tag with a backup client still
  reaches the store, so give a host that backs nothing up, such as a development machine, a tag of its own.
- On upgrade, the policy loses that grant for every other tag. A host that reached the store's port for another
  reason, such as SSH to the store host when `backup_store_port` is its sshd, needs a grant of its own in
  `headscale_grants`.

## 1.3.1 (2026-12-21)

- A static AAAA record is refused unless its value is an IPv6 address: `1:2:3` and `1::2::3` were let through, and
  Headscale would only have logged them.
- Docs: the server's `headscale_clients_group` and `headscale_config_overrides` count for every host. Tests: the
  upgrade from 1.2.2 keeps every node, so nobody joins again, and a static AAAA record resolves.
- Nothing changes on a running host.

## 1.3.0 (2026-12-21)

- `headscale_dns_names`: names a host declares, such as `grafana.internal.example.com`, resolve on people's devices to
  its addresses in the network, and follow it when it joins again with a new address, in the run that joins it. A
  wildcard, a name declared twice or under the network's own domain, and a static record that is not A or AAAA with
  its address are refused before anything changes; a name on a host outside the network, on that host.
- The clients group and the static records are the server's settings for every host: a client read its own.
- Headscale reads its extra DNS records from `/srv/headscale/config/extra-records.json`, which it watches: a change of
  them reaches every device without restarting the server. The static records of
  `headscale_config_overrides.dns.extra_records` move there.
- The upgrade recreates the server once, for its new settings: the control plane is away for seconds, while
  connected hosts keep reaching each other; nobody joins again. The static records keep resolving.

## 1.2.2 (2026-12-21)

- The server starts again after a restart, a reboot or an upgrade of Docker: the directory of its socket, a tmpfs, is
  its user's on every start. Docker made it open to all on a container's first start only and root's on every start
  after, so the server, which runs as 65532 since 1.2.0, could not bind its socket and stayed down. On upgrade the
  server is recreated: the control plane is away for seconds, while connected hosts keep reaching each other.
  Upgrade a 1.2.0 or 1.2.1 server before its next reboot or Docker restart. One that has restarted since it was
  deployed is down, and applying 1.2.2 brings it back; recreating its container by hand helps only until the next
  restart, and restarting it does not help at all.
- README: the command that approves a person's device names the settings file, as every command of the role does, and
  the Quick start says what the `/register` page shows. What you get names every way of use: people's devices, names
  under `vpn.internal`, the relay, the metrics and the health page. Good to know says what a server uses instead of
  those names, and Behind a proxy how a proxy in a container reaches Headscale: `headscale-headscale-1:8080` on the
  `headscale` network.
- Tests: Docker restarted, and the server healthy again; a person's device joining through the `/register` page and
  the README's command, resolving names, reaching a server through the relay and SSH; the grants for the monitoring
  center and the backup store; the metrics and the health page; the clients taking a new grant after the server is
  recreated; restoring a dump as the README says.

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
