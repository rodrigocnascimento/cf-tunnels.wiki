# Getting Started

This page takes you from a fresh checkout to one managed HTTP tunnel. If your domain is not active in Cloudflare yet, follow [New Domain Setup](https://github.com/rodrigocnascimento/cf-tunnels/wiki/New-Domain-Setup) first.

## Requirements

- Linux with systemd
- a Cloudflare account and an active DNS zone
- `sudo`
- `jq`
- `cloudflared` (the installer can install or update it)
- optional DNS tools: `dig` or `host` for DNS verification; `getent` is the final fallback. The installer warns when both are missing.

## Install

```bash
git clone https://github.com/rodrigocnascimento/cf-tunnels.git
cd cf-tunnels
./install.sh
```

The installer creates the hardened `cloudflared@.service` template and installs a `cftunnel` command that points to the repository entry point.

Verify the application independently of Cloudflare or network state:

```bash
cftunnel --version
```

## Register a zone

```bash
cftunnel zone use example.com
```

Registration is local. It canonicalizes the DNS name, creates `~/.cloudflared/zones/example.com/`, and stores the default zone in a mode-`600` `.default_zone` file. It does not prove domain ownership or contact Cloudflare.

## Authenticate the zone

```bash
cftunnel zone login
```

In the browser, select exactly the zone printed by the command. A successful login installs a bound pair:

```text
~/.cloudflared/zones/example.com/cert.pem
~/.cloudflared/zones/example.com/zone.json
```

Both files must remain mode `600`. See [Zones and Credentials](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Zones-and-Credentials) for the security and crash-recovery model.

## Create a tunnel

```bash
cftunnel add \
  --hostname app.example.com \
  --type http \
  --service http://localhost:3000
```

After confirmation, cftunnel creates or reuses the Cloudflare tunnel, writes a private YAML file, validates ingress, creates the DNS route, waits briefly for propagation, and enables the corresponding systemd service. Before any of that, it refuses to continue if the hostname already belongs to a different tunnel, and it never reuses a tunnel whose credential lives on another host — see [Operations and Troubleshooting](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Operations-and-Troubleshooting).

To manage DNS elsewhere:

```bash
cftunnel add \
  --hostname app.example.com \
  --type http \
  --service http://localhost:3000 \
  --no-dns
```

## Inspect and operate

```bash
cftunnel list
cftunnel status --name example-com-http
cftunnel logs --name example-com-http
cftunnel stop --name example-com-http
cftunnel start --name example-com-http
```

`list` is local and route-centric. With a default zone it reads that zone; without one it reads every local zone. It never queries the Cloudflare account.

## Next steps

- [CLI Reference](https://github.com/rodrigocnascimento/cf-tunnels/wiki/CLI-Reference)
- [Tunnel Types](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Tunnel-Types)
- [Operations and Troubleshooting](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Operations-and-Troubleshooting)
- [Security Model](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Security-Model)
