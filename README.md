# AMOS IOC Repository

**Last updated:** 2026-12-11 UTC

## Counts
| Category | Verified | Unverified |
|---|---|---|
| Domains | 148 | 43 |
| IPs | 9 | 29 |
| SHA-256 hashes | 5 | 4 |
| MD5 hashes | 0 | 2 |
| **Total** | **162** | **78** |

## Blocklist URLs (raw, GitHub)

| File | Description |
|---|---|
| [`blocklists/domains.txt`](blocklists/domains.txt) | Verified AMOS C2/delivery domains — safe to feed directly into a firewall/DNS sinkhole |
| [`blocklists/ips.txt`](blocklists/ips.txt) | Verified AMOS C2 IPs — safe to feed directly into a firewall |
| [`blocklists/unverified-domains.txt`](blocklists/unverified-domains.txt) | Unverified domains (search snippets / blocked fetches) — review before blocking |
| [`blocklists/unverified-ips.txt`](blocklists/unverified-ips.txt) | Unverified IPs — review before blocking |

> **`blocklists/domains.txt` and `blocklists/ips.txt` are the only files safe to feed directly into a firewall or DNS sinkhole without additional review.**

## Latest snapshot
See [`latest.md`](latest.md) for today's full report, or browse [`snapshots/`](snapshots/) for history.

## Sources
IOCs are sourced from public vendor reports (Microsoft, Moonlock, Trend Micro, Jamf, Unit 42, RANSOM-ISAC, etc.). An IOC is **verified** only when it appeared in the body of a successfully fetched report. All other entries are **unverified** and marked ⚠️.
