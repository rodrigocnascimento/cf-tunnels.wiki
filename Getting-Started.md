# Getting Started

This page takes you from a fresh checkout to one managed HTTP tunnel. If your domain is not active in Cloudflare yet, follow [New Domain Setup](https://github.com/rodrigocnascimento/cf-tunnels/wiki/New-Domain-Setup) first.

## Requirements

- Linux with a running user `systemd` manager (`systemd --user`, D-Bus user session, and user lingering enabled for unattended boot/logout persistence)
- a Cloudflare account and an active DNS zone
- `jq`
- `cloudflared` (the installer downloads a managed per-user copy by default, or borrows an existing binary on `PATH` with `--skip-cloudflared`)
- optional DNS tools: `dig` or `host` for DNS verification; `getent` is the final fallback. The installer warns when both are missing.

No `sudo`, `root`, Node.js, or Bun is required to install or operate `cftunnel`.

## Install

Run as your regular user (never as `root` or through `sudo`).

### Release bundle (recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/rodrigocnascimento/cf-tunnels/main/install-cftunnel.sh | bash
```

### From a local checkout

```bash
git clone https://github.com/rodrigocnascimento/cf-tunnels.git
cd cf-tunnels
./install.sh
```

The installer writes only inside your account:

- `~/.local/share/cftunnel/` — installed release and managed `cloudflared` copy
- `~/.local/bin/cftunnel` — entry symlink (ensure `~/.local/bin` is on your `PATH`)
- `~/.config/systemd/user/cloudflared@.service` — hardened per-user systemd template
- `~/.local/state/cftunnel/ownership.json` — private installation and unit ownership record

It also attempts `loginctl enable-linger` for your own UID (without elevation) so tunnels start at boot and survive logout, and automatically runs the effective hardening and own-user journal probe so the host is immediately ready. If your host policy denies self-lingering, the installer prints the one-time administrator command needed.

Verify the application and per-user service readiness independently of Cloudflare:

```bash
cftunnel --version
cftunnel service check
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
cftunnel health
cftunnel status --name example-com-http
cftunnel logs --name example-com-http
cftunnel stop --name example-com-http
cftunnel start --name example-com-http
cftunnel tui
```

`list` is local and route-centric. With a default zone it reads that zone; without one it reads every local zone. It never queries the Cloudflare account.

## Next steps

- [CLI Reference](https://github.com/rodrigocnascimento/cf-tunnels/wiki/CLI-Reference)
- [Operational TUI](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Operational-TUI)
- [Tunnel Types](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Tunnel-Types)
- [Operations and Troubleshooting](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Operations-and-Troubleshooting)
- [Security Model](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Security-Model)
