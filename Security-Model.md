# Security Model

## What cftunnel protects

cftunnel focuses on safe, unprivileged local orchestration around Cloudflare Tunnel:

- zero privilege escalation (runs strictly as your regular user; never invokes `sudo`, `su`, `doas`, `pkexec`, or `run0`, and rejects `root` execution)
- canonical zone-to-path mapping
- isolated zone management credentials
- private configuration files and installation ownership record (`ownership.json`)
- credential/metadata integrity binding
- atomic, recoverable installation and dependency updates
- fail-closed command ordering
- hardened per-user systemd services (`systemd --user` with `PrivateUsers=true`)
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

For `add`, command-specific input and hostname containment are validated before zone persistence, prompts, files, tunnel creation, or DNS work. Remote tunnel discovery is read-only and happens after confirmation; per-user systemd readiness is checked before any remote creation or file writes; a failed, malformed, or ambiguous discovery response stops the command before any tunnel is created.

For zone-scoped cloudflared calls, interrupted transactions are recovered and credential binding is verified before the binary runs.

For removal, binding is verified and the user systemd unit is stopped cleanly before removing remote tunnels or local files; local files survive a remote deletion failure.

## Root credential preservation

Zone login must not use the user's real home as its candidate workspace. cftunnel provides cloudflared a private temporary `HOME` and verifies the real root credential did not appear, disappear, or change on any handled login outcome.

## systemd sandbox

The installed per-user template (`~/.config/systemd/user/cloudflared@.service`) uses:

- `PrivateUsers=true` (with root-ancestor `root_paths` attestation verified by the packaged `libexec/run-tunnel.sh` launcher)
- `NoNewPrivileges=true`
- `PrivateTmp=true`
- `RestrictAddressFamilies=AF_INET AF_INET6`
- `RestrictRealtime=true`
- `MemoryMax=256M`
- `LimitNOFILE=65536`
- bounded restart behavior (`Restart=on-failure`, `RestartSec=10`, `StartLimitIntervalSec=30`, `StartLimitBurst=5`)

These controls reduce the impact of a compromised or malfunctioning tunnel process. Effective enforcement is verified by `cftunnel service check`, and an unsupported or unknown hardening result fails closed rather than weakening the template.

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
