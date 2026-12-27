# Ansible role: headscale

[![CI](https://github.com/zapotocnylubos/ansible-role-headscale/actions/workflows/ci.yml/badge.svg)](https://github.com/zapotocnylubos/ansible-role-headscale/actions/workflows/ci.yml)

A private network for your servers and the people who run them, on [Headscale](https://headscale.net), from one
server to a fleet. One host runs the coordination server. Every other host joins with a tag. Nothing reaches anything
until a grant allows it. The other roles of the family use it: SSH reached only over the network, monitoring agents
pushing to the center, backup clients reaching the store.

- **Server** on one host: Headscale as a Compose stack, deployed by
  [`zapotocnylubos.compose_app`](https://github.com/zapotocnylubos/ansible-role-compose-app), with its own relay
  (DERP) for clients that cannot reach each other directly. It runs as the image's non-root user, 65532, with no
  capabilities and a read-only filesystem.
- **Clients** on every host, the server too: the Tailscale client, the one Headscale works with, joined with a tag.

## What you get

- **Closed by default.** The policy grants nothing but three exceptions the other roles need:
  - every server to the monitoring center's ingest port;
  - the hosts marked `backup_client` or `backup_verifier` to the backup store's port. Grants go by tag, so a host
    sharing a tag with one of them reaches the store too: give a host that backs nothing up a tag of its own;
  - every person in `headscale_users` to SSH on every server.

  Anything else is a grant you write, in Tailscale's grants syntax.
- **Servers join on their own and never expire.**
  - Each host joins with a key made for it alone: usable once, for ten minutes, with exactly its tags.
  - Tagged nodes never expire, so no server falls off the network unattended. People's devices log in again after
    180 days.
- **The inventory is the source of truth.**
  - A host's tags changed in the inventory are changed on the server, without the host joining again.
  - A host gone from the inventory loses its node, and a reinstalled host its old one. Nodes are matched by their key,
    never by name, so a renamed host keeps its node under the new name.
  - A person dropped from `headscale_users` loses their devices.
  - A run with `--limit` never removes anything, and no run removes more than half the tagged nodes.
- **A policy is checked before it is used.** Headscale refuses a bad policy when it reloads, but says so only in its
  log, so the role has the running server check it first. A rejected policy leaves the one in force untouched.
- **People's devices join by hand,** each under its person in `headscale_users`: `tailscale up` on the device, then
  the command its `/register` page shows, run on the server (Quick start). From there they reach SSH on every server.
- **Names under `vpn.internal`:** every node is `<name>.vpn.internal`, which people's devices resolve through the
  network's DNS, `100.100.100.100`. Servers do not (Good to know).
- **Names for the services your servers run:** a host's `headscale_dns_names`, such as
  `grafana.internal.example.com`, resolve on people's devices to its addresses in the network, and follow the host
  when it joins again with a new address, in the run that joins it. Headscale takes a change without restarting.
  Static records in the server's `headscale_config_overrides.dns.extra_records`, to any address, are kept beside
  them. A wildcard, a name declared twice or under `vpn.internal`, and a malformed static record are refused before
  anything changes; a name on a host that is not in the network is refused when that host is in the run.
- **A relay for hosts that cannot reach each other directly,** such as behind a firewall that drops UDP: the server
  relays their traffic over HTTPS on its own address, still end to end encrypted.
- **Metrics and health:** Headscale's metrics on `http://127.0.0.1:9090/metrics` on the server, and
  `<headscale_url>/health` for an uptime check (Recipes).
- **Safe upgrades.**
  - Headscale moves forward one minor version at a time and never back, and the role refuses anything else.
  - Before every change the server's data is dumped: the database and the keys that identify it to every client.
    Going back is restoring it (Upgrading and rolling back).
- Pinned versions, updated by Renovate. Safe to run again, and check mode reports no change on a host nobody
  touched.

## Requirements

- Debian 12 or 13, or Ubuntu 24.04.
- On the server: Docker with the Compose plugin, for example from
  [`zapotocnylubos.docker`](https://github.com/zapotocnylubos/ansible-role-docker). A DNS name for it, and these
  ports reachable from every client: 443/tcp (TLS) and 3478/udp (the relay's STUN).
- HTTPS. Tailscale clients need it to reconnect after the server restarts, and the relay needs it at all.

## Install

```yaml
# requirements.yml
roles:
  - name: zapotocnylubos.headscale
    src: git+https://github.com/zapotocnylubos/ansible-role-headscale.git
    version: v1.4.4
  - name: zapotocnylubos.compose_app
    src: git+https://github.com/zapotocnylubos/ansible-role-compose-app.git
    version: v1.0.3
collections:
  - name: community.docker
    version: 5.4.2
```

## Quick start

Set the variables **in inventory** (`group_vars`, `host_vars`), not as role parameters. The server builds its policy
from every client's tags through `hostvars`, so a run with `--limit` still knows the whole network.

`headscale_users` and `headscale_grants` belong in `group_vars/all`, where the server reads them: an empty user list
on a server with users is refused rather than taken as removing everyone.

```yaml
# group_vars/all.yml: every host joins
headscale_client: true
headscale_url: https://vpn.example.com
headscale_users:
  - alice
```

```yaml
# host_vars/vpn.yml: one host runs the server
headscale_server: true
headscale_acme_email: admin@example.com   # optional
```

```yaml
# host_vars/db.yml: tags say what a host is, and grants what may reach it
headscale_tags:
  - tag:db
```

```yaml
# group_vars/all.yml, continued
headscale_grants:
  - src:
      - tag:web
    dst:
      - tag:db
    ip:
      - tcp:5432
```

```yaml
# playbook.yml
- name: Network
  hosts: all
  become: true
  roles:
    - zapotocnylubos.headscale
```

**People's devices** join by hand, the one manual step: install the Tailscale client and run
`tailscale up --login-server https://vpn.example.com`. It prints a link to the server's `/register/<ID>` page, which
shows the `headscale auth register` command with the device's ID. Run it in Headscale's container on the server, with
the person as the user:

```sh
docker compose --project-name headscale exec headscale \
  headscale --config /etc/headscale/config.yml auth register --user alice --auth-id <ID>
```

The device then reaches SSH on every server, and resolves every node's name under `vpn.internal`.

## Options

| Variable                   | Default          | What it does                                                          |
| -------------------------- | ---------------- | --------------------------------------------------------------------- |
| `headscale_server`         | `false`          | This host runs Headscale.                                             |
| `headscale_client`         | `false`          | This host joins the network.                                          |
| `headscale_url`            | required         | The server's https address.                                          |
| `headscale_tls`            | `acme`           | `acme` (Let's Encrypt, by Headscale), `files` (your certificate), `proxy` (a proxy in front). |
| `headscale_tls_cert`, `headscale_tls_key` | `""` | The certificate and key, PEM, for `files`. The key in Vault.   |
| `headscale_https_port`     | `443`            | The host port for TLS, with `acme` or `files`; empty publishes none.  |
| `headscale_acme_email`     | `""`             | For Let's Encrypt, optional.                                          |
| `headscale_users`          | `[]`             | People, each with their own devices and SSH on every server.          |
| `headscale_grants`         | `[]`             | Who reaches what, in Tailscale's grants syntax.                       |
| `headscale_tags`           | `[tag:server]`   | This host's tags.                                                     |
| `headscale_host_label`     | inventory name   | The host's name in the network: lowercase, digits, dashes; unique.    |
| `headscale_dns_names`      | `[]`             | Names that resolve on the network's DNS to this host's addresses in it, in its inventory (host_vars). |
| `headscale_clients_group`  | `all`            | The hosts the server knows; tagged nodes of other hosts are removed. The server's value counts for every host. |
| `headscale_client_remove`  | `false`          | Leave the network and remove Tailscale (with `headscale_client: false`). |
| `headscale_config_overrides` | `{}`           | Headscale's settings, merged over the role's own. The server's value counts, its `dns.extra_records` too. |
| `headscale_version`, `headscale_tailscale_version` | pinned | Exact versions.                                          |

The host with `monitoring_center: true` gets `tag:monitoring-center`, and the one with `backup_store: true` gets
`tag:backup-store`; the exceptions above grant on those tags.

## Recipes

**Narrow SSH to the network**, with
[`zapotocnylubos.baseline`](https://github.com/zapotocnylubos/ansible-role-baseline), in this order:

1. Apply this role, so every host has joined and the people in `headscale_users` may reach SSH.
2. Switch `ansible_host` to each host's address in the network (`tailscale ip -4` on it, or its name under
   `vpn.internal` on a device that resolves it).
3. Set `baseline_ssh_from: [tailscale0]` and apply the baseline. Its firewall rolls back by itself if Ansible cannot
   connect again.

**The way in when the network is down.** SSH then reaches no host, the server included. Keep a way in that does not
depend on it:
- the provider's or hypervisor's console;
- or SSH on the server from your own addresses, on a port other than 22 (`baseline_ssh_from: [tailscale0, 203.0.113.7/32]`).

While the server is down, connected hosts mostly keep reaching each other directly. New joins and relayed connections
wait for it.

**Open the server's ports** with the baseline role:

```yaml
baseline_firewall_open:
  - port: 443
  - port: 3478
    proto: udp
```

Clients may also open `41641/udp`: faster direct connections, not required.

**Behind a proxy** (`headscale_tls: proxy`): Headscale listens on `127.0.0.1:8080` on the host, for a proxy that runs
there. A proxy in a container cannot reach that address: it joins the stack's network, `headscale`, and forwards to
`headscale-headscale-1:8080`. The proxy must pass the connection upgrade Tailscale clients make with a POST and
`Upgrade: tailscale-control-protocol`, and keep long-lived connections open. Cloudflare's proxy does not. The relay is
served on the same address; STUN (3478/udp) is reached directly.

**Sharing 443 with other services**, behind a router that passes TLS through by server name, such as
[`zapotocnylubos.sni_router`](https://github.com/zapotocnylubos/ansible-role-sni-router). Headscale keeps ending TLS
itself, with `acme` or `files`; Let's Encrypt's TLS-ALPN-01 works through such a router. Set `headscale_https_port: ""`,
and route the server's name to `headscale-headscale-1:443` on the stack's network, `headscale`, without the PROXY protocol, which
Headscale does not read: it then sees the router's address, not the clients'. STUN (3478/udp) is still reached
directly. The server is reachable only once the router runs, so on a host that is also a client, join it on the run
after the router's first: apply once with `headscale_client: false`, then as usual. Otherwise its first join waits
for a server it cannot reach yet.

**Back it up** with [`zapotocnylubos.backup`](https://github.com/zapotocnylubos/ansible-role-backup). Take the keys
along with the database: without them every client has to join again.

```yaml
backup_jobs:
  - name: headscale
    # Headscale is paused during the copy, as for the role's own dump, so the database is consistent.
    command: >-
      cd /srv/headscale; c="$(docker compose ps --all --quiet headscale)";
      if [ -n "$(docker compose ps --status running --quiet headscale)" ]; then
      docker pause "$c" >/dev/null; trap 'docker unpause "$c" >/dev/null' EXIT; fi;
      docker cp "$c":/var/lib/headscale/. - > "$BACKUP_DIR/headscale.tar"
```

**A name for an internal service,** such as Grafana behind
[`zapotocnylubos.internal_proxy`](https://github.com/zapotocnylubos/ansible-role-internal-proxy) on `monitoring`. The
name resolves on people's devices; a grant lets them reach the port, and the host's firewall admits it from the
network only:

```yaml
# host_vars/monitoring.yml
headscale_dns_names:
  - grafana.internal.example.com
baseline_firewall_open:
  - port: 443
    from:
      - tailscale0

# group_vars/all.yml
headscale_grants:
  - src: ["alice@"]                # each person of headscale_users, with an @
    dst: ["tag:monitoring-center"]
    ip: ["tcp:443"]
```

Set the names in the inventory, not as a play's variable, so a run with `--limit` that leaves the host out keeps
them.

**Watch it** with [`zapotocnylubos.monitoring`](https://github.com/zapotocnylubos/ansible-role-monitoring): Headscale's
metrics are on `http://127.0.0.1:9090/metrics` (add them to `monitoring_agent_scrape_targets` on the server), and
`https://vpn.example.com/health` is a good uptime check, which also alerts before the certificate expires.

## Upgrading and rolling back

Raise `headscale_version` by one minor version at a time, to the latest patch of each, as Headscale asks. Renovate
proposes each step as a pull request of its own. Before the change the role dumps the server's data to
`/var/backups/compose-app/headscale/`.

Going back is restoring that dump, since Headscale migrates its database on the way up:

```sh
cd /srv/headscale
docker compose stop headscale
zstd -dc /var/backups/compose-app/headscale/<dump>.zst \
  | docker run --rm -i -v headscale_data:/data alpine sh -c 'find /data -mindepth 1 -delete && tar -x -C /data'
echo <the previous version> > /srv/headscale/.version
```

Then pin the previous version in the inventory and apply: the role refuses to go back from the version in `.version`,
which is why it is rewritten. On a new host, apply the role once before restoring, so that `headscale_data` exists with
Compose's labels: the role refuses a volume of that name that it did not make. A dump taken before the role's 1.2
restores root's files, which the role hands to the server's user again.

Upgrading to this role's 1.3 recreates the server once: the static records of `headscale_config_overrides` move
from its settings to the records file. Going back to 1.2, which knows no `headscale_dns_names`, put those names into
`headscale_config_overrides.dns.extra_records` with the hosts' addresses first; `/srv/headscale/config/extra-records.json`
can be deleted after. Upgrading again, take them out of the overrides as you declare them on their hosts: a name
declared in both is refused.

A change of Headscale's settings recreates the server: the control plane is away for seconds, while connected hosts
keep reaching each other. Files in the data volume that are not the server's user's, such as those of a server that
ran as root before this role's 1.2, are handed to it after the dump, with the server stopped. It is stopped before the
deploy pulls the new image and starts it, so a failed pull or health wait leaves the control plane down until the next
run that succeeds.

Going back to the role's 1.1, which runs the server as root without capabilities, first hands the files back to root:

```sh
cd /srv/headscale
docker compose stop headscale
chown -R -h 0:0 "$(docker volume inspect --format '{{.Mountpoint}}' headscale_data)"
```

Then pin the role's 1.1 and apply.

## Good to know

- **Why a Compose stack:** the server runs the same way as every other stack of the family, with the same dump,
  health wait and drift check. Docker's own upgrades stop it for a few minutes, in a window you choose.
- **TLS in the stack:** with `acme` or `files`, Headscale ends TLS itself, not a proxy in front.
- **Client DNS is left alone** (`--accept-dns=false`), so a server keeps resolving names when the network is down.
  Names under `vpn.internal` work on people's devices that accept the network's DNS, Tailscale's default, and not
  on servers. On a server use the address instead: `tailscale ip -4 <name>` prints a peer's, `tailscale status` lists
  the peers it may reach.
- **The names hosts declare are not resolved on servers,** like those under `vpn.internal`: a server reaches the
  service at the host's address in the network instead. They are written to `/srv/headscale/config/extra-records.json`,
  which Headscale watches; a record is found for a host's node by its key in a run that includes the host, and by its
  name otherwise. A host not joined yet, as in check mode on a new one, has no record until it joins.
- **The policy** is written to `/srv/headscale/config/policy.hujson`. Tags are owned by nobody: only the role assigns
  them, with the keys it makes.

## Development

```sh
bin/setup                   # the pinned tools in .venv, the collections, and the roles it uses
.venv/bin/yamllint .
.venv/bin/ansible-lint
.venv/bin/molecule test     # a server with Docker inside, four clients and a device: needs Docker
```

Molecule runs a server with Docker inside, which joins its own network, four clients and a person's device, each a
container with systemd (Debian 13 and 12, Ubuntu 24.04). A throwaway CA signs the server's certificate. The tests
cover:
- the nodes and their tags, and that tagged nodes never expire;
- a policy reload left undone by a run that stopped, done by the next, and the server started again after a crash that
  follows a reload;
- an upgrade that dumps the data and keeps the same container running;
- the metrics on the server, and the health page at the server's address;
- a client denied by default, then a grant that opens exactly its port; a name under `vpn.internal` not resolved on
  a server, and `tailscale ip -4 <name>` giving the address;
- every server reaching the monitoring center's ingest port, a backup client the backup store's port, and neither a
  server that backs nothing up nor one sharing a tag with the store, and nothing else on them;
- a tag change without joining again, and a removed user;
- the dump before a change, with the keys in it;
- a refused downgrade;
- a reinstalled host replacing its old node, and a renamed host keeping its node;
- a person's device joining as Quick start says, through the `/register` page and the command given: under its
  person, untagged; reaching a server only through the relay when UDP between them is dropped, and another directly;
  resolving a node's name under `vpn.internal`; reaching SSH and nothing else;
- a name a host declares, resolved on the device as its programs do, IPv4 and IPv6, and SSH reached by it; static
  records beside it, A and AAAA; the name following the host that joined again with a new address, and gone once no longer
  declared, without Headscale restarting; a wildcard, a name declared twice, one under `vpn.internal`, one on a host
  outside the network and malformed static records (an IPv4 or IPv6 address that is not one) refused;
- the way back to the role's 1.1.0, with the files handed back to root, and the upgrade from it: the database and the
  keys kept, every node kept, the files handed to the server's user after the dump, and the static record moved to
  the records file still resolved;
- the upgrade from 1.2.2: the server recreated once, every node kept with its key, the static records moved to the
  records file and the names declared resolving;
- the clients reconnected after the server is recreated, taking a new grant from it;
- restoring the newest dump as Upgrading and rolling back says: the server's keys and every node back, the files at
  the volume's root and handed to the server's user, and a person's device reaching SSH again;
- a host gone from the inventory losing its node, but not in a run with `--limit`;
- a client leaving the network;
- the server started again when Docker restarts, and healthy at the end, never restarted nor killed for memory;
- idempotence, and check mode on a new host and on a converged one, finding nothing on the latter.

## License

MIT
