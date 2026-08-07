# Security Model

## What cftunnel protects

cftunnel focuses on safe local orchestration around Cloudflare Tunnel:

- canonical zone-to-path mapping
- isolated zone management credentials
- private configuration files
- credential/metadata integrity binding
- fail-closed command ordering
- hardened systemd services
- recoverable credential refresh

It does not replace Cloudflare account security, application authentication, authorization policies, backups, or host hardening.

## Trust boundaries

| Check | Establishes | Does not establish |
|---|---|---|
| Cloudflare zone is **Active** | Cloudflare recognizes domain control | Local credential integrity |
| `zone login` succeeds | Cloudflare accepts the candidate credential | A cryptographic hostname inside the token |
| `zone.json` fingerprint matches | Local credential and metadata remain paired | Legal domain ownership |
| Hostname containment passes | Hostname is inside the selected zone | Cloudflare will authorize the DNS write |
| DNS route succeeds | Cloudflare accepted the route operation | Application-level access control |

## Secrets

Never print or log:

- PEM/token contents
- management credential payloads
- authenticated account output
- tunnel UUID credential contents

Zone `cert.pem` and `zone.json` must both remain exact mode `600`. Generated tunnel YAML is also mode `600`.

## Fail-closed ordering

For `add`, command-specific input and hostname containment are validated before zone persistence, prompts, sudo, files, tunnel creation, or DNS work. Remote tunnel discovery is read-only and happens after confirmation but before sudo; a failed, malformed, or ambiguous discovery response stops the command before any tunnel is created.

For zone-scoped cloudflared calls, interrupted transactions are recovered and credential binding is verified before the binary runs.

For removal, binding is verified before stopping the service, and local files survive a remote deletion failure.

## Root credential preservation

Zone login must not use the user's real home as its candidate workspace. cftunnel provides cloudflared a private temporary `HOME` and verifies the real root credential did not appear, disappear, or change on any handled login outcome.

## systemd sandbox

The installed template uses:

- `NoNewPrivileges=true`
- `PrivateTmp=true`
- `RestrictAddressFamilies=AF_INET AF_INET6`
- `RestrictRealtime=true`
- `MemoryMax=256M`
- `LimitNOFILE=65536`
- bounded restart behavior

These controls reduce the impact of a compromised or malfunctioning tunnel process.

## Recommended operator practices

- Protect the Cloudflare account with strong MFA.
- Use least-privilege Cloudflare Access policies for sensitive hostnames.
- Keep cftunnel and cloudflared updated.
- Do not expose databases or SSH without identity/policy controls.
- Keep local origins authenticated and patched.
- Monitor journal and Cloudflare audit logs.
- Back up `~/.cloudflared/zones/` securely.
- Treat permission or fingerprint failures as possible tampering until understood.
- Never delete `.credential-transaction` to bypass recovery.
