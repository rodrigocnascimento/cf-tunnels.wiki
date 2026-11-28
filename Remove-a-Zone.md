# Remove a Zone

`cftunnel zone remove` deletes a zone completely: the Cloudflare tunnels and DNS
records it owns, the local systemd units, the zone's private files, and the
persisted default-zone pointer when it names that zone.

It is the only destructive zone command. `zone unset` still clears only the
default pointer and never deletes data.

## Before you start

Removal is immediate and has no undo. Review the plan first, and make sure you
really want the hostnames in that zone to stop resolving.

You need:

- the exact canonical domain, for example `example.com`;
- a valid zone credential (`cert.pem` + `zone.json`) when the zone has tunnels;
- an active user systemd session (`systemctl --user`) to stop and disable the units;
- optionally `CF_API_TOKEN` in the environment to delete the matching DNS
  records.

```bash
cftunnel zone remove example.com --plan
```

`--plan` is local-only. It does not call Cloudflare, does not touch systemd, and
changes nothing. It lists:

- every tunnel found in the zone YAMLs, with its UUID and systemd unit;
- every hostname route in those YAMLs;
- the files that would be deleted and any other files in the zone directory;
- whether the persisted default zone will be cleared;
- whether DNS deletion can be automatic or must be manual;
- warnings, such as a missing tunnel credential file.

## Confirmation

```bash
cftunnel zone remove example.com
```

The command prints the plan and then asks you to type the canonical zone name.
Any other input, including an empty line or end of input, aborts with exit
status 0 and no changes.

For scripts and the terminal dashboard:

```bash
cftunnel zone remove example.com --yes
```

`--yes` skips only the typed confirmation. It never skips validation or the
fail-closed checks below.

The target is always the argument. The command never infers it from `--zone` or
from the persisted default zone.

## What is deleted

Remote, for each tunnel whose YAML is stored in the zone directory:

- the Cloudflare tunnel, deleted with the zone's own credential;
- matching DNS records, but only when `CF_API_TOKEN` is usable.

Local, after every tunnel is gone:

- `cloudflared@<domain>_<name>.service` units, stopped and disabled;
- the tunnel YAML and `<uuid>.json` credential for each tunnel;
- `cert.pem`, `zone.json`, and credential-transaction artifacts;
- the zone directory under `~/.cloudflared/zones/<domain>/`;
- `~/.cloudflared/.default_zone` when it points at the removed zone.

Never touched:

- the Cloudflare zone (domain) itself;
- other zones and their files, units, tunnels, and DNS records;
- the root `~/.cloudflared/cert.pem`;
- root-level legacy YAML files;
- tunnels created on another host;
- the shared `cloudflared@.service` template.

## DNS deletion

DNS is removed only when a token is available and only for records that belong
to the tunnel being deleted. A record must match all of the following:

- type `CNAME`;
- `name` equal to the hostname in the zone YAML (case-insensitive, one trailing
  dot ignored);
- `content` equal to `<tunnel-uuid>.cfargotunnel.com` (case-insensitive).

Anything else is reported and left untouched, including wildcard records,
records pointing at another tunnel, and non-CNAME records.

The token source is the environment only:

```bash
CF_API_TOKEN=... cftunnel zone remove example.com
```

cftunnel does not write the token to disk, print it, or store it in the
activity log. `CF_ZONE_ID` is optional; without it, cftunnel looks the zone id
up by name once before deleting records.

Without a usable token, `curl`, or `jq`, DNS deletion is skipped. The command
still removes the tunnels and local state and prints the records you must
remove manually in the Cloudflare dashboard.

## Failure and recovery

The command fails closed:

- a failed or malformed remote tunnel listing stops the run before anything is
  deleted;
- the first failed tunnel or DNS deletion stops the run;
- the failed tunnel's YAML and `<uuid>.json` are preserved, together with the
  zone credential and the default pointer;
- the zone directory and default pointer are removed only after every tunnel
  is gone.

Everything deleted before the failure is reported. Fix the cause and run the
same command again: a tunnel that is already absent from Cloudflare is treated
as success, so the re-run continues where the previous run stopped.

Unit stop/disable failures are reported but do not abort, matching
`cftunnel remove`.

## Terminal dashboard

In the dashboard, select the zone as the active Scope and press `D`. The
dashboard requests the plan, shows the tunnels, units, files, DNS records, and
warnings, and asks you to type the exact zone name. On confirmation it leaves
Ink, runs `cftunnel zone remove <scope> --yes` in the real terminal, and
restarts with a refreshed inventory.

## JSON output

```bash
cftunnel zone remove example.com --plan --output json
cftunnel zone remove example.com --yes --output json
```

`--plan` returns the `zone.remove.plan` contract and prints nothing else on
stdout. Apply returns `zone.remove` with the removed tunnels, file count,
default-pointer effect, DNS mode, deleted or manual records, and warnings.
Progress messages go to stderr in JSON mode.

## Related pages

- [Zones and Credentials](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Zones-and-Credentials)
- [CLI Reference](https://github.com/rodrigocnascimento/cf-tunnels/wiki/CLI-Reference)
- [Security Model](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Security-Model)
