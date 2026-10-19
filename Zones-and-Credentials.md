# Zones and Credentials

## Why zones exist

A Cloudflare account can contain several DNS zones. cftunnel isolates configuration and management credentials by canonical zone so a command intended for one domain cannot silently use another domain's local state.

```text
~/.cloudflared/
├── .default_zone
└── zones/
    ├── example.com/
    │   ├── cert.pem
    │   ├── zone.json
    │   ├── <uuid>.json
    │   └── <tunnel>.yml
    └── other.example/
        └── ...
```

## Canonical zone names

Zone input is lowercased and one terminal DNS root dot is removed. Before any path is formed, cftunnel enforces DNS syntax:

- at least two labels
- labels from 1 to 63 characters
- total name at most 253 characters
- ASCII letters, digits, hyphens, and dots
- no leading/trailing hyphen or empty label
- no wildcard, scheme, port, slash, traversal, whitespace, underscore, or raw Unicode

Use punycode for internationalized domains.

The persisted `.default_zone` must contain exactly one non-empty canonical line. Invalid state fails with manual correction guidance; cftunnel does not silently alter it.

## Registration is not authentication

`cftunnel zone use example.com` is an offline local operation. It does not prove ownership, query DNS, or contact Cloudflare.

Cloudflare's **Active** status establishes domain control. `cftunnel zone login` separately establishes that Cloudflare accepts a management credential selected for the local zone.

## Credential binding

Current cloudflared login credentials use one `ARGO TUNNEL TOKEN` PEM block. cftunnel validates only the supported outer format and does not decode or print token internals.

The local `zone.json` association records:

```json
{
  "zone": "example.com",
  "credential_type": "argo_tunnel_token",
  "certificate_sha256": "<64 lowercase hexadecimal characters>",
  "authenticated_at": "<UTC timestamp>"
}
```

Before every zone-scoped cloudflared invocation, cftunnel requires:

- regular, non-symlink `cert.pem` and `zone.json`
- exact mode `600` on both files
- canonical metadata matching the active zone
- the supported credential type
- a valid SHA-256 fingerprint matching `cert.pem`

Failure is closed: cloudflared does not run and the root credential is not used as fallback.

## Isolated login

`zone login` creates a mode-`700` temporary home below `~/.cloudflared`, runs cloudflared with that process-scoped `HOME`, validates the newly generated candidate, and performs a suppressed read-only `tunnel list` authentication probe.

The real root `~/.cloudflared/cert.pem` is fingerprinted before login and checked afterward—even after a non-zero return or handled signal. If cloudflared creates, removes, or changes it, installation fails closed.

## Crash-safe replacement

The credential and its metadata are a matched pair. Replacing one without the other would make the binding unusable.

Before touching either live file, cftunnel publishes a private `.credential-transaction` directory containing the complete candidate pair and copies of the previous pair. It then replaces `cert.pem` and `zone.json` from secured same-directory temporary files.

The transaction marker is retired only after both live replacements succeed. If `SIGKILL` or a host crash occurs between them, the next binding check sees the marker and restores the complete previous pair before cloudflared can run.

Recovery copies rather than consumes its backups and keeps the marker until both files are restored, so another interruption remains retryable.

## Repair guidance

- Do not copy only `cert.pem`.
- Do not delete `.credential-transaction` during recovery.
- Restore mode `600` only after verifying the files' provenance.
- If metadata or fingerprints are invalid, rerun `cftunnel --zone example.com zone login`.
- If recovery cannot complete, preserve the entire zone directory before manual intervention.
- To retire a zone entirely, use [Remove a Zone](https://github.com/rodrigocnascimento/cf-tunnels/wiki/Remove-a-Zone) rather than deleting files by hand. `zone unset` only clears the default pointer.
