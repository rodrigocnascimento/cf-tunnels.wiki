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
| `--all-zones` | Read local inventory across every registered zone (`list`/`health` only) |
| `--persist` | With `--zone`, register it and make it the default |
| `--output FORMAT` | Output format: `text` (default) or `json` |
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

`add` validates input, checks hostname ownership and cross-host name conflicts, verifies per-user systemd readiness, creates or reuses a tunnel, writes private YAML, validates ingress, creates DNS unless skipped, records the owned unit, and enables the user systemd service (`systemctl --user`, no `sudo`). If it created the tunnel and the ingress/DNS step fails, it removes the tunnel and the local files it created; a tunnel that already existed is left untouched. See [Operations and Troubleshooting](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Operations-and-Troubleshooting) for the conflict and rollback details.

### `hostname remove`

```bash
cftunnel hostname remove --hostname FQDN [--plan|--yes]
```

Removes a single hostname ingress route from its local tunnel YAML, validates the updated ingress, and restarts the user systemd unit. On validation or restart failure, it restores the mode-`600` YAML and reports the rollback outcome explicitly.

### `remove`

```bash
cftunnel remove --name NAME
```

For an active zone, removal verifies credential binding and stops/disables the user systemd unit cleanly (works even when lingering is disabled). If remote deletion fails, local YAML and UUID credentials are preserved.

### Service operations

```bash
cftunnel start --name NAME
cftunnel stop --name NAME
cftunnel status --name NAME
cftunnel logs --name NAME
cftunnel health
cftunnel service check [--refresh] [--output text|json]
```

These map a tunnel name and optional zone to its per-user systemd instance (`systemctl --user` / `journalctl --user`, zero `sudo`).

- `service check` inspects user systemd manager availability, lingering, template/launcher ownership, `cloudflared`, cached effective hardening, own journal access, and legacy global installation conflicts.
- `service check --refresh` explicitly re-runs the temporary hardening and own-user journal probe (also run automatically by `install.sh`) and updates the local probe cache.
- *(Deprecated / removed in 0.22.0)* `cftunnel privilege check` was removed; use `cftunnel service check [--output text|json]`.

### Uninstall

```bash
cftunnel uninstall [OPTIONS]
```

Removes `cftunnel` from the current user's account without `sudo` (works directly from standalone release installs without a git checkout).

| Flag | Meaning |
|---|---|
| *(none, interactive)* | Lets you choose between **Only cftunnel** (preserves `cloudflared` and `~/.cloudflared/`), **Everything (`--all`)**, **Custom**, or **Cancel** |
| `--all` | Full local cleanup: removes `cftunnel`, downloaded release bundles, local state, managed `~/.local/bin/cloudflared`, and local `~/.cloudflared/` configs/credentials |
| `--remove-cloudflared` | Also remove the cftunnel-managed `~/.local/bin/cloudflared` (borrowed external binaries are never deleted) |
| `--remove-configs` | Also remove local `~/.cloudflared/` configs and credentials |
| `--remove-auth` | Also remove Cloudflare zone auth pairs (`cert.pem` + `zone.json`) while keeping tunnel YAMLs |
| `--remove-releases` | Also remove `~/.local/share/cftunnel/releases` and local state under `~/.local/state/cftunnel` |
| `--yes`, `-y`, `--force` | Skip interactive prompts (removes only `cftunnel` unless `--all` or `--remove-*` flags are also passed) |

At the end of every run, `cftunnel uninstall` prints tailored next steps based on what was kept or removed. See [Operations and Troubleshooting](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Operations-and-Troubleshooting#uninstall) for details.

### Dashboard & machine contracts

```bash
cftunnel tui
cftunnel tui-dev
cftunnel capabilities --output json
cftunnel log [--limit N] [--output text|json]
```

- `tui` launches the bundled production terminal dashboard (see [Operational TUI](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Operational-TUI)).
- `capabilities --output json` reports supported JSON contracts, `service_manager: "user"`, and `privilege_escalation: false`.
- `log` queries local structured activity events.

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

Updates cftunnel itself inside the current user's account without `sudo`. It downloads the latest release, verifies its checksum and archive contents, installs it transactionally into `~/.local/share/cftunnel/`, and reports the version now in use. `upgrade` is handled before zone loading, so it works even when local zone state is broken.

### `cloudflared-update`

```bash
cftunnel cloudflared-update
```

Atomically updates the **managed** per-user `cloudflared` binary for the host architecture without `sudo` or reloading the user manager. It refuses root execution and borrowed external binaries, leaves running tunnel units untouched, and prints exact `systemctl --user restart <unit>` commands for any active units that need a restart. Normal commands do not check or prompt for updates automatically. This command was called `cli-update` before 0.19.0; that name no longer exists.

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
default pointer. `--plan` previews the inventory locally with no network,
systemd, or file mutations. Without `--yes`, the command requires typing the exact zone name.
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
