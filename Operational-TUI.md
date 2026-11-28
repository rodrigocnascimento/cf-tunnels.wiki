# Operational TUI

`cftunnel` includes an optional terminal dashboard (`cftunnel tui`) built on Ink and React, packaged as a standalone binary inside Linux release bundles. Target hosts do **not** need Node.js or Bun installed.

## Launch

Installed release (uses the bundled verified runtime):

```bash
cftunnel tui
```

Local development checkout (requires Bun):

```bash
cftunnel tui-dev
```

## Architecture and safety boundary

The TUI is a separate subprocess client of `cftunnel`'s JSON contracts:

- It never reads Cloudflare credentials directly and never invokes `systemctl`, `journalctl`, `cloudflared`, or `sudo`.
- Read-only views call `cftunnel capabilities --output json`, `cftunnel zone list --output json`, `cftunnel list --output json`, `cftunnel health --output json`, `cftunnel service check --output json`, and `cftunnel log --output json`.
- Every mutating action (`add`, `hostname remove`, `zone remove`, zone scope changes) first requests a read-only `--plan --output json` preview from the CLI and hands off execution only after explicit operator confirmation.
- All mutation plans declare `service_manager: "user"` and `privilege.sudo_required: false`.

## Readiness banner and diagnostics

On startup and refresh, the dashboard queries `cftunnel service check --output json`.

- When per-user systemd prerequisites are unmet (for example, lingering disabled or user manager unavailable), the TUI displays a non-blocking readiness banner with the specific blocker and remediation guidance instead of failing silently.
- Startup warnings for units not enabled for boot show the exact `systemctl --user enable <unit>` command.
- Key presses that cannot proceed (for example, no selected tunnel or a tunnel with no local hostnames) explain why in the view rather than leaving the screen unchanged.

## Troubleshooting

- **`cftunnel tui` reports a missing or mismatched runtime:** rebuild the runtime in a checkout with `cd packages/tui && bun run build`, or reinstall from a release bundle with `cftunnel upgrade`.
- **Plan or readiness errors:** run `cftunnel service check` directly in the shell to inspect full diagnostic output.
