# AMOS / Atomic macOS Stealer IOC Tracker

**Last updated:** 2026-12-03 UTC  
**Verified domains:** 148 | **Verified IPs:** 9 | **Verified SHA-256 hashes:** 5  
**Unverified domains:** 40 | **Unverified IPs:** 27 | **Unverified hashes:** 5 (3 SHA-256 + 2 MD5)

This repository tracks indicators of compromise (IOCs) for AMOS (Atomic macOS Stealer) and its known direct variants for defensive blocking purposes. Updated daily by automated threat intelligence collection.

## Blocklist Files

| File | Contents | Safe for firewall? |
|------|----------|-------------------|
| [`blocklists/domains.txt`](blocklists/domains.txt) | Verified C2/delivery domains, one per line | **YES** |
| [`blocklists/ips.txt`](blocklists/ips.txt) | Verified C2 IPs, one per line | **YES** |
| [`blocklists/unverified-domains.txt`](blocklists/unverified-domains.txt) | Unverified domains (search snippets only) | Review before use |
| [`blocklists/unverified-ips.txt`](blocklists/unverified-ips.txt) | Unverified IPs (search snippets only) | Review before use |

**`blocklists/domains.txt` and `blocklists/ips.txt` are the only files safe to feed directly into a firewall or DNS sinkhole without manual review.** All other files contain unverified entries sourced from search snippets where the originating report could not be fetched.

## Raw Blocklist URLs (GitHub raw)

```
https://raw.githubusercontent.com/cisspco/AMOS/main/blocklists/domains.txt
https://raw.githubusercontent.com/cisspco/AMOS/main/blocklists/ips.txt
https://raw.githubusercontent.com/cisspco/AMOS/main/blocklists/unverified-domains.txt
https://raw.githubusercontent.com/cisspco/AMOS/main/blocklists/unverified-ips.txt
```

## Latest Snapshot

See [`latest.md`](latest.md) for the full current snapshot with context, evidence levels, and campaign summaries.

Historical snapshots are in [`snapshots/`](snapshots/).

## Evidence Levels

- **verified** — IOC appeared in the body of a successfully fetched vendor report
- **unverified** ⚠️ — IOC sourced from a search-result snippet or a report whose fetch was blocked; never placed in `domains.txt` or `ips.txt`
