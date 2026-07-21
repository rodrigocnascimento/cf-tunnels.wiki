# Cloudflare Basics

## What Cloudflare Tunnel does

Cloudflare Tunnel lets a server expose a local service through Cloudflare without accepting a direct inbound connection from the internet.

```mermaid
flowchart LR
    Visitor --> Cloudflare[Cloudflare edge]
    Server[Your server] -->|outbound| Cloudflare
    Cloudflare --> Tunnel[cloudflared]
    Tunnel --> App[Local service]
```

Cloudflare provides the public edge, TLS termination, DNS integration, and network protection. `cloudflared` maintains the outbound tunnel from your server. `cftunnel` manages the local and Cloudflare resources needed to keep that setup consistent.

## Account, zone, hostname, and tunnel

- **Account:** the Cloudflare account you authenticate to.
- **Zone:** an apex DNS domain managed by Cloudflare, such as `example.com`.
- **Hostname:** a public route inside the zone, such as `app.example.com`.
- **Tunnel:** the Cloudflare object connecting one or more hostname routes to local services.
- **Cloudflare Access:** optional identity and policy enforcement in front of a hostname.

These concepts are related but not interchangeable. Registering `example.com` locally in cftunnel does not prove ownership. Cloudflare's **Active** zone status is the external domain-control check.

## Prepare a domain

1. Add the apex domain in the [Cloudflare dashboard](https://dash.cloudflare.com/).
2. Copy the Cloudflare nameservers.
3. Replace the registrar's nameservers with the Cloudflare values.
4. Wait until the zone becomes **Active**.
5. Register and authenticate the zone with cftunnel.

Nameserver propagation can take time. Check it with:

```bash
dig NS example.com
```

If `dig` is unavailable:

```bash
host example.com
getent ahosts example.com
```

## DNS routes

For a managed tunnel, Cloudflare normally creates a CNAME-like route from the public hostname to `<tunnel-uuid>.cfargotunnel.com`. `cftunnel add` creates this route unless `--no-dns` is set.

## Cloudflare Access

Tunnel connectivity does not automatically mean a service is private. For SSH, databases, dashboards, and administration tools, create a Cloudflare Access application and policy in Zero Trust.

Common policy choices include identity-provider login, email one-time PIN, device posture, service tokens, and network restrictions.

## Useful links

- [Cloudflare dashboard](https://dash.cloudflare.com/)
- [Cloudflare Tunnel documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [Cloudflare Access documentation](https://developers.cloudflare.com/cloudflare-one/policies/access/)
