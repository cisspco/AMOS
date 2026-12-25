# AMOS (Atomic macOS Stealer) IOC Tracker

**Last updated:** 2026-12-25 UTC  
**Run by:** Daily automated tracker

## Counts (cumulative, all runs)

| List | Count |
|------|-------|
| Verified domains | 148 |
| Verified IPs | 9 |
| Verified SHA-256 hashes | 5 |
| Unverified domains | 45 |
| Unverified IPs | 29 |
| Unverified SHA-256 hashes | 4 |
| Unverified MD5 hashes | 2 |

## Blocklist files (firewall/DNS-safe)

> **Only `blocklists/domains.txt` and `blocklists/ips.txt` are safe to feed directly into a firewall or DNS sinkhole** — they contain only VERIFIED, un-defanged entries, one per line, sorted and deduplicated.

| File | Contents |
|------|----------|
| [`blocklists/domains.txt`](blocklists/domains.txt) | Verified AMOS C2/delivery domains (un-defanged) |
| [`blocklists/ips.txt`](blocklists/ips.txt) | Verified AMOS C2 IPs (un-defanged) |
| [`blocklists/unverified-domains.txt`](blocklists/unverified-domains.txt) | Unverified domains (search snippets / blocked fetches) — review before blocking |
| [`blocklists/unverified-ips.txt`](blocklists/unverified-ips.txt) | Unverified IPs — review before blocking |

## Raw blocklist URLs (for firewall automation)

```
https://raw.githubusercontent.com/cisspco/AMOS/main/blocklists/domains.txt
https://raw.githubusercontent.com/cisspco/AMOS/main/blocklists/ips.txt
```

## Snapshots

Daily full reports are in [`snapshots/`](snapshots/). The most recent snapshot is always mirrored at [`latest.md`](latest.md).

## Attribution & methodology

IOCs are sourced from vendor threat reports (Microsoft, Moonlock, Malwarebytes, Unit42, Darktrace, etc.) and classified:
- **Verified** — appeared in a successfully fetched vendor report body
- **Unverified** — appeared only in a search result snippet or a report whose fetch was blocked

Unverified IOCs appear in `unverified-*.txt` files and are marked ⚠️ in snapshots. They are NEVER placed in the firewall-safe blocklists without successful fetch confirmation.

This repository tracks AMOS / Atomic macOS Stealer and explicitly confirmed variants only. IOCs from related-but-distinct campaigns (MacSync, Infiniti Stealer, etc.) are excluded unless a source explicitly attributes them to AMOS.
