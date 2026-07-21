# Configuration and systemd

## Local layout

The supported zone-based layout is:

```text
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

Generated YAML and zone binding files are mode `600`.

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

The installer creates `/etc/systemd/system/cloudflared@.service`. Its `ExecStart` runs cloudflared with the instance's YAML configuration.

Security and reliability directives include:

| Directive | Purpose |
|---|---|
| `NoNewPrivileges=true` | Prevent privilege escalation |
| `PrivateTmp=true` | Give each service a private temporary directory |
| `RestrictAddressFamilies=AF_INET AF_INET6` | Limit socket families |
| `RestrictRealtime=true` | Block real-time scheduling |
| `MemoryMax=256M` | Bound memory use |
| `LimitNOFILE=65536` | Support concurrent connections without an unbounded limit |
| `Restart=on-failure` | Restart crashed tunnels, not cleanly stopped ones |
| `StartLimitIntervalSec=30`, `StartLimitBurst=5` | Limit restart storms |

Do not remove these protections when modifying the installer.

## Direct systemd operations

Prefer cftunnel for normal work:

```bash
cftunnel start --name example-com-http
cftunnel stop --name example-com-http
cftunnel status --name example-com-http
cftunnel logs --name example-com-http
```

For diagnosis:

```bash
systemctl status cloudflared@example.com_example-com-http.service
sudo journalctl -fu cloudflared@example.com_example-com-http.service
systemctl list-units 'cloudflared@*'
```
