# Operations and Troubleshooting

## Daily operations

```bash
cftunnel service check
cftunnel list
cftunnel health
cftunnel status --name NAME
cftunnel logs --name NAME
cftunnel stop --name NAME
cftunnel start --name NAME
```

Pass `--zone example.com` when operating outside the persistent default.

## Understand `list`

`cftunnel list` reports local ingress routes, not every Cloudflare tunnel in the account.

- With an active zone, it scans only that zone's YAML files.
- With no active zone, it scans all local zone directories.
- One YAML with several hostnames produces several rows.
- Root-level YAML and remote-only tunnels are not shown.
- The command is offline and does not require cloudflared or `jq`.

Clear the default selection to scan all local zones:

```bash
cftunnel zone unset
cftunnel list
```

## DNS checks

cftunnel resolves hostnames with this fallback chain:

1. `dig @1.1.1.1 +short`
2. `host`
3. `getent ahosts`

The first two can expose the CNAME target. `getent` returns IP addresses only, so cftunnel warns that CNAME verification is unavailable.

`dig` and `host` are optional. When neither is installed, cftunnel skips DNS verification (and the pre-create ownership check described below) and warns instead of failing. The installer reports the missing tools and the package name for your distribution.

Manual checks:

```bash
dig @1.1.1.1 +short app.example.com
host app.example.com
getent ahosts app.example.com
```

The expected CNAME target is `<tunnel-uuid>.cfargotunnel.com`.

## Tunnel will not start

```bash
cftunnel status --name NAME
cftunnel logs --name NAME
cloudflared tunnel --config ~/.cloudflared/zones/example.com/NAME.yml ingress validate
ss -ltnp
```

Check that the local service is listening on the URL and port written in YAML.

## Common failures

| Message or symptom | Likely cause | Action |
|---|---|---|
| `credentials not found` | The tunnel credential is absent locally (often because the derived name belongs to a tunnel created on another host) | Accept the suggested host-scoped name, pass an explicit `--name`, or re-run `add` for a tunnel this host created |
| `... is already served by another tunnel` | The public hostname's CNAME points to a different tunnel | Use a different hostname, or reuse that tunnel's connector on this host |
| `DNS record already exists` | Conflicting Cloudflare DNS record | Review and remove or reuse the existing record |
| `connection refused` | Local origin is stopped or on another port | Start the service and verify its listener |
| `502 Bad Gateway` | Cloudflare reached the tunnel but not a healthy origin | Check local service and tunnel logs |
| `list` is empty | Selected zone has no hostname ingress routes | Select the correct zone or unset the default |
| hostname does not belong to zone | Cross-zone, malformed, or invalid wildcard hostname | Use the apex or a valid subdomain under the active zone |
| `cert.pem must have mode 600` | Credential permissions drifted | Verify provenance, restore exact mode `600`, or log in again |
| `zone.json must have mode 600` | Metadata permissions drifted | Verify provenance, restore exact mode `600`, or log in again |
| fingerprint mismatch | Credential and metadata are not the same pair | Run `cftunnel --zone ZONE zone login` |
| interrupted recovery fails | Durable transaction state cannot be restored | Preserve `.credential-transaction`, fix filesystem access, and retry |
| root credential integrity error | cloudflared wrote outside the isolated login home | Stop; verify cloudflared compatibility instead of moving/deleting root credentials |
| `user_manager_unavailable` | `systemd --user` or D-Bus user bus is not running (for example, inside `su`/`sudo` without a user session) | Run directly as your regular login user and verify `systemctl --user status` |
| `linger_disabled` | User lingering is not enabled; tunnels stop after logout and do not start at boot | Run `loginctl enable-linger "$USER"` (or ask a host admin once if polkit denies self-enablement) |
| `hardening_unsupported` | Kernel/systemd/AppArmor restricts `PrivateUsers=true` or another required directive | Inspect `cftunnel service check --output json` for the failing check; do not strip hardening |
| `hardening_unknown` / `journal_unknown` | Effective hardening or journal probe cache is missing or stale (e.g., after a kernel/systemd upgrade) | Run `cftunnel service check --refresh` (ensure `python3` is installed for socket/realtime checks) |
| `legacy_install_present` | Old global `/etc/systemd/system/cloudflared@.service` or `/usr/local/bin/cftunnel` still exists | Follow [Migrating from System Services](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Migrating-from-System-Services) |
| `cftunnel: command not found` or wrong version runs | `~/.local/bin` is missing from `PATH` or appears after `/usr/local/bin` | Add `export PATH="$HOME/.local/bin:$PATH"` to your shell profile |

## Fail-closed discovery and creation during `add`

Before creating anything, `cftunnel add` runs one read-only, exact-name Cloudflare lookup. Only a successful, empty response is read as "this tunnel does not exist yet." Every other outcome stops the command before a tunnel is created, YAML is written, DNS is touched, or systemd is changed.

**Transient failures.** A DNS, network, authentication, or Cloudflare API failure during that lookup is never treated as "tunnel not found":

```text
error: could not query Cloudflare tunnels for '<name>'; no tunnel was created
Check DNS/network connectivity and the active zone credential, then retry.
```

Fix connectivity or the active zone credential, then rerun the same `add` command.

**Malformed or ambiguous responses.** Unparseable JSON, an unexpected response shape, more than one tunnel exactly matching the name, or a matched tunnel whose ID is missing or not a valid UUID all produce:

```text
error: Cloudflare tunnel discovery returned an invalid or ambiguous response; no tunnel was created
```

The captured response is never printed, even in this error path.

**Uncertain creation outcomes.** If discovery finds nothing and cftunnel proceeds to create a tunnel, but the create result is a failure, unparseable, or doesn't match the requested name, cftunnel cannot confirm a usable UUID:

```text
error: tunnel creation did not return a usable UUID; remote state may have changed.
Retry the same cftunnel add command to discover and resume safely.
```

Nothing is deleted automatically here — the create request may have reached Cloudflare even if the response was lost, so an automatic cleanup could remove a tunnel that now legitimately exists.

**Retrying is always safe.** Rerunning the same `add` command after any of the above re-runs discovery. If the tunnel now exists remotely (for example, created by a prior attempt that lost its response), cftunnel reuses that tunnel instead of creating a duplicate.

## Cross-host tunnel names and rollback during `add`

`add` derives the tunnel name from `<base-domain>-<type>`, so the *same* name is proposed on every host that manages the zone. A tunnel credential is written only on the host that created the tunnel and cannot be downloaded again, so a name created elsewhere can never be reused here.

- **A tunnel with no local credential is never reused.** When discovery finds that name but this host has no credential for it, `add` suggests a host-scoped name (`<derived>-<server-hostname>`). With `--yes` (including the TUI) it uses that name automatically and announces it; interactively it asks first. If the suggested name is also taken, it stops before creating anything and prints a copy-pasteable `add` command with an explicit `--name`.
- **Hostname ownership preflight.** Before creating anything, `add` resolves the public hostname (only when `dig`/`host` are available) and stops if it already points to a *different* tunnel's `<uuid>.cfargotunnel.com`. Missing tools, `--no-dns`, and non-tunnel records (including proxied records) fall through.
- **No orphaned tunnels.** If ingress validation or DNS creation fails after this run created the tunnel, cftunnel deletes that tunnel and removes the YAML and credential it wrote. A tunnel that already existed is never deleted. A slow DNS propagation (or declining "continue anyway") after the route exists does not roll back.

## Safe removal behavior

```bash
cftunnel remove --name NAME
```

For zone-scoped removal, cftunnel verifies credential binding before service changes. It deletes local YAML and UUID credentials only after Cloudflare tunnel deletion succeeds. If remote deletion fails, local files remain for recovery.

## Reset a tunnel

```bash
cftunnel stop --name NAME
cftunnel remove --name NAME
cftunnel add --hostname app.example.com --type http --service http://localhost:3000
```

Do not manually delete credentials as a first troubleshooting step.

## Updates

```bash
cftunnel cloudflared-update   # the cloudflared dependency
cftunnel upgrade              # cftunnel itself
```

Normal commands do not perform an automatic version check or prompt. Run `cloudflared-update` to check for or install a cloudflared update, and `upgrade` to install the latest cftunnel release.

`cftunnel upgrade` replaces the current per-user installation without `sudo`, reusing the same verified download path as `install-cftunnel.sh`. `cftunnel cloudflared-update` atomically replaces the managed per-user `cloudflared` binary without restarting running units; it prints the exact `systemctl --user restart <unit>` command for each active tunnel. The cloudflared command was named `cli-update` before 0.19.0; that name no longer exists.

## Uninstall

Run as your regular user (never as `root` or through `sudo`):

```bash
cftunnel uninstall
```

*(In a local checkout you can also run `./uninstall.sh` directly.)*

When invoked without flags in an interactive terminal, `cftunnel uninstall` lets you choose:

1. **Only cftunnel (default):** stops/disables only exact recorded user units, removes the user systemd template, `~/.local/bin/cftunnel`, and `ownership.json`, while **preserving** `cloudflared` and `~/.cloudflared/`.
2. **Everything (`--all`):** full local cleanup — removes `cftunnel`, downloaded release bundles, local state, the cftunnel-managed `~/.local/bin/cloudflared`, and local `~/.cloudflared/` configs/credentials.
3. **Custom:** prompts item by item (`cloudflared`, `~/.cloudflared/` configs, zone auth pairs, release bundles/state).
4. **Cancel:** exits with no changes.

For non-interactive scripts:

```bash
# Remove only cftunnel (keeps cloudflared and ~/.cloudflared/)
cftunnel uninstall --yes

# Full local cleanup
cftunnel uninstall --all --yes

# Granular flags
cftunnel uninstall --yes --remove-cloudflared --remove-auth
```

### After uninstalling — how to proceed

`cftunnel uninstall` prints contextual instructions tailored to your selection:

- **If you removed only `cftunnel` (kept `~/.cloudflared/` and `cloudflared`):**
  - Your tunnel YAMLs, `<uuid>.json` credentials, and `cert.pem` are standard native `cloudflared` files. You can run any tunnel directly without `cftunnel`:
    ```bash
    cloudflared tunnel --config ~/.cloudflared/zones/<domain>/<tunnel>.yml run
    ```
  - `zone.json` and `.default_zone` are harmless metadata ignored by `cloudflared`.
  - If you kept the managed `~/.local/bin/cloudflared` and decide later you do not want it, remove it with `rm -f ~/.local/bin/cloudflared`.
- **If you removed only auth pairs (`--remove-auth`):**
  - Existing tunnel YAMLs and `<uuid>.json` files still run directly with `cloudflared`, while account/DNS management requires running `cloudflared tunnel login` again.
- **If you ran a full cleanup (`--all` or `--remove-configs`):**
  - **Remote Cloudflare tunnels and DNS CNAME records are NOT deleted by `uninstall`.** If you also want to delete remote tunnels/DNS, either run `cftunnel zone remove <domain>` *before* uninstalling or delete them in the Cloudflare dashboard.
- **Borrowed external `cloudflared`:** if `cftunnel` borrowed a system/external binary (`--skip-cloudflared`), uninstall never deletes it; remove it via your OS package manager if desired.
- **User lingering (`Linger=yes`):** lingering is shared across all your user systemd services and is never disabled automatically. If no other user services need boot/logout persistence, disable it with `loginctl disable-linger "$USER"`.
- **Reinstalling later:**
  ```bash
  curl -fsSL https://raw.githubusercontent.com/rodrigocnascimento/cf-tunnels/main/install-cftunnel.sh | bash
  ```
