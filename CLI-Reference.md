# CLI Reference

## Syntax

```text
cftunnel [global options] <command> [command options]
```

`--zone NAME` can appear anywhere in the command line.

## Global options

| Option | Meaning |
|---|---|
| `--zone NAME` | Operate in one canonical Cloudflare DNS zone |
| `--persist` | With `--zone`, register it and make it the default |
| `--version` | Print the cftunnel application version and exit offline |

## Tunnel commands

### `add`

```bash
cftunnel add \
  --hostname FQDN \
  --type ssh|http|tcp \
  --service URL \
  [--name NAME] \
  [--no-dns]
```

| Flag | Required | Meaning |
|---|---:|---|
| `--hostname` | yes | Public apex, subdomain, or valid leftmost wildcard |
| `--type` | yes | `http`, `ssh`, or `tcp` |
| `--service` | yes | Local service URL matching the selected type |
| `--name` | no | Explicit tunnel name; sanitized for systemd. Also needed when a host-scoped name is already taken |
| `--no-dns` | no | Skip DNS route creation and propagation checks |

Accepted service prefixes:

| Type | Example |
|---|---|
| HTTP | `http://localhost:3000` |
| HTTP with TLS origin | `https://localhost:443` |
| SSH | `ssh://localhost:22` |
| TCP | `tcp://localhost:6379` |

`add` validates input, checks hostname ownership and cross-host name conflicts, checks sudo access, creates or reuses a tunnel, writes private YAML, validates ingress, creates DNS unless skipped, and enables the systemd unit. If it created the tunnel and the ingress/DNS step fails, it removes the tunnel and the local files it created; a tunnel that already existed is left untouched. See [Operations and Troubleshooting](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Operations-and-Troubleshooting) for the conflict and rollback details.

### `remove`

```bash
cftunnel remove --name NAME
```

For an active zone, removal verifies the credential binding before stopping anything. If remote deletion fails, local YAML and UUID credentials are preserved.

### Service operations

```bash
cftunnel start --name NAME
cftunnel stop --name NAME
cftunnel status --name NAME
cftunnel logs --name NAME
```

These map a tunnel name and optional zone to its systemd instance.

### `list`

```bash
cftunnel list
cftunnel --zone example.com list
```

`list` reads hostname/service ingress routes from local zone YAML files only:

- active zone: scans that zone
- no active zone: scans `~/.cloudflared/zones/*/*.yml`
- ignores root-level legacy YAML
- ignores hostname-less fallback ingress rules
- never invokes cloudflared or requires `jq`

### Version

```bash
cftunnel version
cftunnel --version
```

Both forms read the repository `VERSION` file before zone loading and dependency checks. They are offline and side-effect free.

### `upgrade`

```bash
cftunnel upgrade
```

Updates cftunnel itself. It downloads the latest release, verifies its checksum and archive contents, installs it and replaces the current installation, then reports the version now in use. It reuses the same release installer as the documented install command, so both paths verify the release identically. `upgrade` is handled before zone loading, so it works even when local zone state is broken.

### `cloudflared-update`

```bash
cftunnel cloudflared-update
```

Downloads and installs the latest cloudflared binary for the supported machine architecture. This is the only supported way to update cloudflared — normal commands do not check or prompt for updates automatically. This command was called `cli-update` before 0.19.0; that name no longer exists.

## Zone commands

### Register and select

```bash
cftunnel zone use example.com
```

Validates, canonicalizes, creates the zone directory, and atomically persists the default.

### Show selection

```bash
cftunnel zone current
```

### Clear selection

```bash
cftunnel zone unset
```

Clears the default selection without deleting any zone data.

### Remove a zone

```bash
cftunnel zone remove example.com --plan
cftunnel zone remove example.com
cftunnel zone remove example.com --yes
```

Removes the zone completely: its tunnels and matching DNS records in
Cloudflare, its systemd units, its local credential/YAML files, the zone
directory, and the default pointer when it names that zone. The domain is
mandatory and canonical; the target is never inferred from `--zone` or the
default pointer. `--plan` previews the inventory locally with no sudo, network,
or mutation. Without `--yes`, the command requires typing the exact zone name.
The first remote failure stops the run and preserves that tunnel's local files
for a safe re-run. DNS deletion needs `CF_API_TOKEN` and only touches CNAME
records whose name and `<uuid>.cfargotunnel.com` content match the removed
zone's tunnels; otherwise the records are listed for manual removal.

See [Remove a Zone](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Remove-a-Zone)
for the full safety model and recovery steps.

### Authenticate

```bash
cftunnel zone login
cftunnel --zone example.com zone login
```

Authenticates and transactionally installs the bound zone credential pair.

## Dependency updates

Normal commands do not perform an automatic cloudflared version check or prompt. `cloudflared-update` is the only supported way to update the cloudflared dependency, and `upgrade` is the only supported way to update cftunnel itself; run them explicitly when you want to check for or install an update.
