# Development and Testing

## Project shape

cftunnel is a pure Bash project with no package manager or build step.

```text
run.sh              entry-point parser and dispatcher
lib/common.sh       shared errors and name handling
lib/dns.sh          DNS resolution fallback
lib/cloudflared.sh  cloudflared wrapper and updater
lib/zone.sh         zone state, authentication, and binding
lib/tunnel.sh       tunnel operations
install.sh          installer and systemd template
uninstall.sh        uninstaller
tests/              shell test suite and fixtures
spec/               technical design records
```

The installed `cftunnel` command is a symlink to `run.sh`.

## Verification

Syntax:

```bash
bash -n run.sh install.sh uninstall.sh lib/*.sh tests/*.sh
```

Full suite:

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
