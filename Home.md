# cftunnel Wiki

`cftunnel` is a pure-shell CLI for exposing services through Cloudflare Tunnel while keeping each tunnel isolated, reproducible, and manageable as its own systemd service.

It coordinates the pieces that are otherwise easy to get out of sync:

- Cloudflare tunnel creation and deletion
- DNS hostname routing
- local YAML and UUID credentials
- per-zone authentication and credential binding
- one hardened systemd unit per tunnel

The server makes an outbound connection to Cloudflare. You do not need to open an inbound application port on your router or firewall.

```mermaid
flowchart LR
    User[Internet user] --> Edge[Cloudflare edge]
    Server[cloudflared on your server] -->|outbound connection| Edge
    Edge --> Server
    Server --> Service[Local HTTP, SSH, or TCP service]
```

## Start here

1. [Getting Started](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Getting-Started)
2. [Set Up a New Domain](https://github.com/rodrigocnascimento/cf-tunnels/wiki/New-Domain-Setup)
3. [CLI Reference](https://github.com/rodrigocnascimento/cf-tunnels/wiki/CLI-Reference)

## Learn the model

- [Cloudflare Basics](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Cloudflare-Basics)
- [Zones and Credentials](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Zones-and-Credentials)
- [Tunnel Types](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Tunnel-Types)
- [Configuration and systemd](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Configuration-and-systemd)

## Operate safely

- [Operations and Troubleshooting](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Operations-and-Troubleshooting)
- [Security Model](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Security-Model)
- [Development and Testing](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Development-and-Testing)

## Core principles

- One tunnel, one YAML file, one systemd service.
- Zone input is canonical DNS data, never an arbitrary filesystem slug.
- Zone credentials are isolated and must remain bound to their local metadata.
- Invalid hostnames and unsafe credentials fail before privileged or external work.
- Local listing reads local configuration; it does not pretend to be an account-wide Cloudflare inventory.

For releases, see the repository [CHANGELOG](https://github.com/rodrigocnascimento/cf-tunnels/blob/main/CHANGELOG.md).
