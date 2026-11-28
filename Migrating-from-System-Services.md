# Migrating from System Services

Older versions of `cftunnel` installed `/usr/local/bin/cftunnel` and `/etc/systemd/system/cloudflared@.service` using `sudo`. Current versions run strictly inside the current user's account with `systemd --user` and never invoke `sudo` or other elevation tools.

## What stays unchanged

- Remote Cloudflare tunnels, their UUIDs, and their DNS CNAME records are preserved untouched.
- Your local zone directory (`~/.cloudflared/zones/<domain>/`), zone credentials (`cert.pem`, `zone.json`), tunnel UUID credentials (`<uuid>.json`), and tunnel YAML files (`<name>.yml`) stay in place.

## What changes

| Legacy installation | Current per-user installation |
|---|---|
| `/usr/local/bin/cftunnel` | `~/.local/bin/cftunnel` |
| `/etc/systemd/system/cloudflared@.service` | `~/.config/systemd/user/cloudflared@.service` |
| `sudo systemctl ...` | `systemctl --user ...` (no `sudo`) |
| `sudo journalctl ...` | `journalctl --user ...` (no `sudo`) |
| Unmanaged `/usr/local/bin/cloudflared` | Managed `~/.local/share/cftunnel/bin/cloudflared` (or explicit borrowed binary) |

## Prerequisites before cutting over

1. Confirm your user systemd manager is active:

   ```bash
   systemctl --user status
   ```

2. Ensure lingering is enabled so tunnels start at boot and survive logout:

   ```bash
   loginctl show-user "$USER" -p Linger
   loginctl enable-linger "$USER"
   ```

   If host polkit policy denies self-enablement, an administrator needs to run `loginctl enable-linger <your-user>` once.

3. Ensure `~/.local` is not group- or world-writable (`chmod go-w "$HOME/.local"` if needed), because `cftunnel` validates ownership and permissions on all service directories.

4. Ensure `~/.local/bin` precedes `/usr/local/bin` in your `PATH`:

   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

## Cutover overview (one-time external administration)

Because `cftunnel` itself never escalates privileges, retiring the legacy global files requires a one-time external host administration step. New installations refuse to overwrite or run alongside a legacy `/etc/systemd/system/cloudflared@.service` template.

Recommended sequence for an existing host with active tunnels:

1. **Expect a brief per-tunnel interruption (a few seconds):** migrate one tunnel at a time so each tunnel is stopped in the system manager before its user-manager instance starts (avoid running two `cloudflared` connectors with the same UUID simultaneously).
2. **Retire each legacy system unit** (external host administration):

   ```bash
   # As host administrator, for each active tunnel:
   systemctl disable --now cloudflared@<zone>_<name>.service
   ```

3. **Remove the legacy global template and link** once no system `cloudflared@*` units remain:

   ```bash
   # As host administrator:
   rm -f /etc/systemd/system/cloudflared@.service /usr/local/bin/cftunnel
   systemctl daemon-reload
   ```

4. **Install `cftunnel` as your regular user** (never as `root` or through `sudo`):

   ```bash
   curl -fsSL https://raw.githubusercontent.com/rodrigocnascimento/cf-tunnels/main/install-cftunnel.sh | bash
   # or from a local checkout:
   ./install.sh
   ```

5. **Verify readiness and start each tunnel under `systemd --user`:**

   ```bash
   cftunnel service check
   cftunnel --zone <domain> start --name <name>
   cftunnel --zone <domain> status --name <name>
   ```

6. **Verify persistence:** confirm tunnel connectivity, test logging out and back in, and verify automatic startup after a host reboot.

## Rollback before removing legacy files

If you migrate one tunnel at a time before deleting `/etc/systemd/system/cloudflared@.service`, rolling back a single tunnel requires only stopping the user unit and re-enabling the system unit:

```bash
systemctl --user disable --now cloudflared@<zone>_<name>.service
# Then, as host administrator:
systemctl enable --now cloudflared@<zone>_<name>.service
```

Because remote Cloudflare tunnels, DNS records, and `~/.cloudflared/zones/` files are never modified during cutover, rollback restores the previous connector without recreating tunnels or DNS routes.
