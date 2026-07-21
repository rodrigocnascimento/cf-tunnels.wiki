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

Normal online commands perform a cloudflared version probe and may offer an interactive update. `list`, zone management, application version reporting, and `cli-update` itself are exempt.

## Uninstall

```bash
./uninstall.sh
```

To request removal of cloudflared and local configuration as well:

```bash
./uninstall.sh --remove-cloudflared --remove-configs
```

Review destructive options carefully. The uninstaller stops `cloudflared@*` services before removing the template.
