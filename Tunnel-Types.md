# Tunnel Types

`cftunnel add` supports HTTP, SSH, and generic TCP origins. The public access pattern differs by type.

## HTTP and HTTPS origins

Use `--type http` for web applications, APIs, dashboards, and other HTTP-speaking origins.

```bash
cftunnel add \
  --hostname app.example.com \
  --type http \
  --service http://localhost:3000
```

For a TLS-enabled local origin:

```bash
cftunnel add \
  --hostname secure.example.com \
  --type http \
  --service https://localhost:8443
```

Users open the public HTTPS hostname normally. Cloudflare terminates the public edge connection and forwards through the tunnel to the configured origin.

## SSH

Create the server-side route:

```bash
cftunnel add \
  --hostname ssh.example.com \
  --type ssh \
  --service ssh://localhost:22
```

On the client:

```bash
cloudflared access ssh --hostname ssh.example.com
```

Or configure OpenSSH:

```sshconfig
Host server.example.com
  ProxyCommand cloudflared access ssh --hostname ssh.example.com
```

Protect SSH hostnames with Cloudflare Access policies.

## TCP

Generic TCP routes require cloudflared on the client to create a local listener.

Server:

```bash
cftunnel add \
  --hostname redis.example.com \
  --type tcp \
  --service tcp://localhost:6379
```

Client:

```bash
cloudflared access tcp \
  --hostname redis.example.com \
  --url localhost:6379
```

The local application connects to the client listener:

```bash
redis-cli -h localhost -p 6379
```

```mermaid
flowchart LR
    App[Client application] --> ClientCF[cloudflared access tcp]
    ClientCF --> Edge[Cloudflare edge]
    Edge --> ServerCF[Server cloudflared]
    ServerCF --> Origin[Local TCP service]
```

Common origins:

| Service | Default port | Service URL |
|---|---:|---|
| Redis | 6379 | `tcp://localhost:6379` |
| PostgreSQL | 5432 | `tcp://localhost:5432` |
| MySQL | 3306 | `tcp://localhost:3306` |
| MongoDB | 27017 | `tcp://localhost:27017` |
| SMTP submission | 587 | `tcp://localhost:587` |
| RDP | 3389 | `tcp://localhost:3389` |

Use Cloudflare Access or another strong authentication layer. A tunnel provides connectivity; it does not replace application authentication.

## Wildcard hostnames

With an active zone, `*.example.com` is accepted because the wildcard occupies the complete leftmost label. Partial or nested wildcards such as `foo*.example.com` and `*.*.example.com` are rejected.

Quote wildcard hostnames in the shell when necessary:

```bash
cftunnel add \
  --hostname '*.example.com' \
  --type http \
  --service http://localhost:8080
```
