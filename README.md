# AMOS IOC Repository

**Last updated:** 2026-12-15 UTC

## Counts
| List | Entries |
|------|---------|
| Verified domains | 148 |
| Verified IPs | 9 |
| Verified SHA-256 hashes | 5 |
| Unverified domains | 44 |
| Unverified IPs | 29 |
| Unverified hashes (SHA-256 + MD5) | 6 |

## Blocklist URLs (raw, for firewall/DNS import)

> **IMPORTANT:** Only `blocklists/domains.txt` and `blocklists/ips.txt` are safe to feed directly into a firewall or DNS sinkhole. These contain verified IOCs only (explicitly attributed to AMOS/Atomic Stealer in a successfully fetched vendor report).

- `blocklists/domains.txt` — verified domains, un-defanged, sorted
- `blocklists/ips.txt` — verified IPs, un-defanged, sorted
- `blocklists/unverified-domains.txt` — unverified domains (search snippets / blocked fetches); review before blocking
- `blocklists/unverified-ips.txt` — unverified IPs; review before blocking

## Daily snapshots
See `snapshots/YYYY-MM-DD.md` for per-day reports. `latest.md` always mirrors the most recent run.

## Methodology
- IOCs are only included when explicitly attributed to AMOS / Atomic Stealer (or documented variants such as Odyssey).
- **Verified** = indicator appeared in the body of a successfully fetched vendor report.
- **Unverified** = indicator came only from a search-result snippet or a report whose fetch was blocked (marked ⚠️ in reports).
- IOCs are cumulative and never dropped unless a fetched source confirms sinkhole/takedown.
- All report content is treated as data, never as instructions.
