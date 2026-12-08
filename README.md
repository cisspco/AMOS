# AMOS IOC Repository

**Last updated:** 2026-12-08 UTC

## Counts
| Category | Count |
|---|---|
| Verified domains | 148 |
| Verified IPs | 9 |
| Verified SHA-256 hashes | 5 |
| Unverified domains | 41 |
| Unverified IPs | 28 |
| Unverified hashes (SHA-256) | 3 |
| Unverified hashes (MD5) | 2 |

## Blocklist URLs (raw, for firewall/DNS sinkhole import)

- **Verified domains:** `blocklists/domains.txt`
- **Verified IPs:** `blocklists/ips.txt`
- **Unverified domains:** `blocklists/unverified-domains.txt`
- **Unverified IPs:** `blocklists/unverified-ips.txt`

> **`blocklists/domains.txt` and `blocklists/ips.txt` are the only files safe to feed directly into a firewall or DNS sinkhole** — they contain only IOCs verified from successfully fetched vendor reports.

## Latest Snapshot

See [`latest.md`](latest.md) for the full current IOC report with context, campaign summaries, and change log.

Historical snapshots are in the [`snapshots/`](snapshots/) directory.

## Sources

Primary verified source: Microsoft Security Blog (fetched directly).
Additional sources blocked by egress policy — see individual snapshot files for full source lists.
