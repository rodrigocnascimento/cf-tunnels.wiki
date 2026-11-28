# Configuration and systemd

## Local layout

All files live inside the current user's account — nothing is written under `/etc` or `/usr/local`:

```text
~/.local/
├── bin/
│   └── cftunnel                         # entry symlink
├── share/cftunnel/
│   ├── current -> releases/<version>/   # active release or checkout link
│   └── bin/cloudflared                  # managed cloudflared binary (unless borrowed)
└── state/cftunnel/
    └── ownership.json                   # mode-600 installation & unit record

~/.config/systemd/user/
└── cloudflared@.service                 # hardened per-user systemd template

~/.cloudflared/
├── .default_zone
└── zones/
    └── example.com/
        ├── cert.pem
        ├── zone.json
        ├── <tunnel-uuid>.json
        └── <tunnel-name>.yml
```

- `.default_zone` selects the persistent zone.
- `cert.pem` is the zone management credential.
- `zone.json` binds that credential's fingerprint to the canonical zone.
- `<uuid>.json` is the individual tunnel runtime credential.
- `<name>.yml` describes tunnel runtime and ingress.
- `ownership.json` records managed vs. borrowed dependencies, attested root-ancestor metadata (`root_paths`), and the exact set of owned user units.

Generated YAML, ownership, and zone binding files are mode `600`.

## YAML shape

```yaml
tunnel: 12345678-1234-1234-1234-123456789012
credentials-file: /home/user/.cloudflared/zones/example.com/12345678-1234-1234-1234-123456789012.json

protocol: "http2"
edge-ip-version: "4"

originRequest:
  tcpKeepAlive: "30s"
  keepAliveTimeout: "2m"
  connectTimeout: "10s"

ingress:
  - hostname: "app.example.com"
    service: "http://localhost:3000"
  - hostname: "*.example.com"
    service: "http://localhost:8080"
  - service: http_status:404
```

Hostname and service values remain quoted because YAML treats characters such as `*`, `&`, `!`, `{`, and `[` specially.

Each config ends with a hostname-less fallback rule. `cftunnel list` ignores that fallback and prints every hostname/service pair above it.

## Validate a config

```bash
cloudflared tunnel \
  --config ~/.cloudflared/zones/example.com/<name>.yml \
  ingress validate
```

`cftunnel add` runs this validation before DNS or service startup.

## Unit naming

One tunnel maps to one systemd instance.

Without a zone:

```text
cloudflared@<tunnel-name>.service
```

With a zone:

```text
cloudflared@<zone>_<tunnel-name>.service
```

The underscore separates the zone from the tunnel name without conflicting with hyphens inside names.

Example:

```text
cloudflared@example.com_example-com-http.service
```

## Template

The installer writes `$XDG_CONFIG_HOME/systemd/user/cloudflared@.service` (default `~/.config/systemd/user/cloudflared@.service`) and enables instances under `default.target`. Its `ExecStart` invokes the packaged `libexec/run-tunnel.sh` launcher, which validates the exact recorded unit, private UUID credential, and recorded `cloudflared` binary before replacing itself (`exec`) with `cloudflared`.

Security and reliability directives include:

| Directive | Purpose |
|---|---|
| `PrivateUsers=true` | Run the connector inside a single-UID user namespace |
| `NoNewPrivileges=true` | Prevent privilege escalation |
| `PrivateTmp=true` | Give each service a private temporary directory |
| `RestrictAddressFamilies=AF_INET AF_INET6` | Limit socket families |
| `RestrictRealtime=true` | Block real-time scheduling |
| `MemoryMax=256M` | Bound memory use |
| `LimitNOFILE=65536` | Support concurrent connections without an unbounded limit |
| `Restart=on-failure`, `RestartSec=10` | Restart crashed tunnels with bounded frequency |
| `StartLimitIntervalSec=30`, `StartLimitBurst=5` | Limit restart storms |

Do not remove these protections when modifying the installer.

## Boot persistence and lingering

User systemd services start at boot without a login session and survive after the last logout only when **lingering** is enabled for the account (`loginctl show-user "$USER" -p Linger`).

`install.sh` attempts `loginctl enable-linger "$USER"` directly without `sudo`. If your host polkit policy denies self-enablement, an administrator can enable it once with:

```bash
loginctl enable-linger <your-username>
```

Check lingering and all other prerequisites at any time with:

```bash
cftunnel service check
```

## Direct systemd operations

Prefer cftunnel for normal work:

```bash
cftunnel start --name example-com-http
cftunnel stop --name example-com-http
cftunnel status --name example-com-http
cftunnel logs --name example-com-http
```

For direct diagnosis (no `sudo` required):

```bash
systemctl --user status cloudflared@example.com_example-com-http.service
journalctl --user -fu cloudflared@example.com_example-com-http.service
systemctl --user list-units 'cloudflared@*'
```
