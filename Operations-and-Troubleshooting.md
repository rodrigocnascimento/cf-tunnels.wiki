# Operations and Troubleshooting

## Daily operations

```bash
cftunnel list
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
| `credentials file not found` | Tunnel UUID credential is absent | Authenticate the zone and recreate or repair the tunnel |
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

## Update cloudflared

```bash
cftunnel cli-update
```

Normal commands do not perform an automatic cloudflared version check or prompt. Run `cli-update` explicitly whenever you want to check for or install an update.

## Uninstall

```bash
./uninstall.sh
```

To request removal of cloudflared and local configuration as well:

```bash
./uninstall.sh --remove-cloudflared --remove-configs
```

Review destructive options carefully. The uninstaller stops `cloudflared@*` services before removing the template.
