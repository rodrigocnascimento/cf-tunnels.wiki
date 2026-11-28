# Development and Testing

## Project shape

The hardened management core is Bash; the optional operational dashboard lives in `packages/tui/` (Ink + React/TypeScript on Bun, compiled into a standalone runtime for release bundles).

```text
run.sh                       entry-point parser and dispatcher
lib/common.sh                shared errors, UUID validation, and name handling
lib/dns.sh                   DNS resolution fallback
lib/cloudflared.sh           cloudflared wrapper and per-zone invocation
lib/zone.sh                  zone state, authentication, and binding
lib/zone-remove.sh           explicit zone teardown
lib/tunnel.sh                tunnel operations
lib/contracts.sh             machine-readable JSON contracts
lib/health.sh                local config, user systemd, and DNS health checks
lib/service*.sh              per-user systemd paths, ownership record, transactions, probes, readiness, staging, update, and ops
libexec/run-tunnel.sh        packaged connector launcher invoked by cloudflared@.service
install.sh                   per-user transactional installer
install-cftunnel.sh          verified release bootstrap installer
uninstall.sh                 ownership-aware per-user uninstaller
cf-ssh-diagnose.zsh          zero-sudo SSH/tunnel diagnostic script
packages/tui/                Ink/Bun operational terminal dashboard
tests/                       shell test suite, container probes, and release smoke harness
spec/                        technical design records
```

The installed `~/.local/bin/cftunnel` entry link points to the active release or checkout's `run.sh`.

## Verification

Syntax:

```bash
bash -n run.sh install.sh install-cftunnel.sh uninstall.sh lib/*.sh libexec/*.sh tests/test_*.sh tests/user-systemd/*.sh
zsh -n cf-ssh-diagnose.zsh
```

Full shell suite (each test runs with isolated `HOME`, `XDG_*`, `XDG_RUNTIME_DIR`, empty `DBUS_SESSION_BUS_ADDRESS`, and elevation-denial regressions):

```bash
cd tests
./run.sh
```

Verbose suite:

```bash
cd tests
./run.sh --verbose
```

Terminal dashboard (Ink/React on Bun):

```bash
cd packages/tui
bun run typecheck
bun test
```

After an application version change, rebuild the ignored runtime artifacts so
their manifest matches `VERSION`, the package version, target, and hash:

```bash
cd packages/tui
bun run build
```

Optional rootless Podman container verification (real `systemd --user` manager and zero-`sudo` candidate release bundle, never touching host home or Cloudflare):

```bash
bash tests/user-systemd/run.sh debian12 --cloudflared "$(command -v cloudflared)"
bash tests/release-smoke.sh --candidate
```

Makefile phases are also available in `tests/`:

```bash
make smoke
make unit
make integration
make cli
make all
```

## Important implementation rules

- Keep `set -euo pipefail`.
- Use `TUNNEL_HOSTNAME`, never Bash's built-in `HOSTNAME`.
- Invoke the captured `CLOUDFLARED_BIN` through the wrapper.
- Quote YAML hostname and service values.
- Apply mode `600` to generated YAML and zone binding files.
- Validate canonical zone input before forming paths.
- Pass explicit zone arguments to helpers instead of temporarily changing global state.
- Preserve isolated login, root credential checks, durable credential recovery, fail-closed removal, and fail-closed discovery (hostname preflight plus rollback).
- `zone remove` keeps its target explicit, stops at the first remote failure, and deletes DNS only for records matching both the hostname and `<uuid>.cfargotunnel.com`; `CF_API_TOKEN` comes from the environment only.
- In `add`, the DNS ownership preflight and rollback must only ever touch artifacts created by that run.
- Respect the `dig` → `host` → `getent` DNS fallback; `dig`/`host` stay optional.
- Use `(( i++ )) || true` under `set -e`.
- Propagate validator failures out of command substitutions explicitly.

## Documentation workflow

Long-form user, operator, and contributor documentation belongs in this GitHub Wiki. Keep the repository README short and introductory. Update `_Sidebar.md` whenever a wiki page is added or renamed.

Engineering design records remain under `spec/`, release history remains in `CHANGELOG.md`, and agent-specific maintenance rules remain in `AGENTS.md`.
