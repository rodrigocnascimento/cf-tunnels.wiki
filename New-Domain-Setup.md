# New Domain Setup

Use this workflow for a new apex domain and a clean zone-based setup.

## 1. Add the domain to Cloudflare

1. Open the [Cloudflare dashboard](https://dash.cloudflare.com/).
2. Add the apex domain, for example `example.com`.
3. Choose the appropriate plan.
4. Review any DNS records Cloudflare discovers.

## 2. Delegate nameservers

Cloudflare provides two authoritative nameservers. Replace the registrar's current nameservers with those values, then wait for the Cloudflare zone status to become **Active**.

```bash
dig NS example.com
```

The result should contain the nameservers assigned by Cloudflare. Domain activation is Cloudflare's ownership/control signal; local cftunnel registration is not.

## 3. Install cftunnel

```bash
git clone https://github.com/rodrigocnascimento/cf-tunnels.git
cd cf-tunnels
./install.sh
```

Verify the installed CLI:

```bash
cftunnel --version
```

## 4. Register the zone

```bash
cftunnel zone use example.com
```

This operation is local and offline. It:

- canonicalizes the zone name
- creates `~/.cloudflared/zones/example.com/`
- writes `example.com` to `~/.cloudflared/.default_zone`
- makes the file private with mode `600`

To use a zone temporarily without changing the default, pass it explicitly:

```bash
cftunnel --zone other.example add ...
```

To register and persist an explicit zone in one command:

```bash
cftunnel --zone example.com --persist
```

## 5. Authenticate the zone

```bash
cftunnel zone login
```

Select exactly `example.com` in the browser. cftunnel performs login in an isolated private home, validates the token envelope, runs a suppressed read-only authentication probe, and installs the bound `cert.pem`/`zone.json` pair transactionally.

Do not manually copy only `cert.pem`. The local binding metadata and fingerprint are required.

## 6. Create hostname routes

### HTTP

```bash
cftunnel add \
  --hostname app.example.com \
  --type http \
  --service http://localhost:3000
```

### SSH

```bash
cftunnel add \
  --hostname ssh.example.com \
  --type ssh \
  --service ssh://localhost:22
```

### TCP

```bash
cftunnel add \
  --hostname redis.example.com \
  --type tcp \
  --service tcp://localhost:6379
```

With an active zone, the hostname must be the apex, a valid subdomain, or a wildcard occupying the complete leftmost label (`*.example.com`). Cross-zone and malformed names fail before persistence, files, systemd, or Cloudflare calls.

## 7. Verify

```bash
cftunnel list
cftunnel status --name example-com-http
dig @1.1.1.1 +short app.example.com
curl -I https://app.example.com
```

The exact generated name is based on the hostname's base domain and tunnel type unless you pass `--name`.

## Multiple zones

```bash
cftunnel zone current
cftunnel zone use other.example
cftunnel --zone example.com list
cftunnel zone unset
```

`zone unset` clears only the persistent selection. It does not delete zone directories, credentials, YAML, or tunnels.

## Same domain across multiple servers

Several machines can share one domain. Each machine registers the same zone and adds its own hostname:

```bash
# on server-b
cftunnel zone use example.com
cftunnel zone login
cftunnel add --hostname media.example.com --type http --service http://localhost:8096
```

Different hostnames under one domain never conflict: each host gets its own tunnel and DNS route. Because the derived tunnel name (`example-com-http`) is identical on every host, a second server is offered a host-scoped name (`example-com-http-<hostname>`); with `--yes` (for example the TUI) that name is used automatically, and an interactive run asks first.

This is only for *different* hostnames. To serve the *same* hostname from more than one host for availability, run additional connectors for a single tunnel instead of creating two tunnels — DNS points a hostname at exactly one tunnel.

## Headless login

Run `cftunnel zone login` on the server and open the URL printed by cloudflared on another machine. Complete authorization there. The candidate credential must still be generated inside cftunnel's isolated login workflow.

For failures, see [Operations and Troubleshooting](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Operations-and-Troubleshooting).
