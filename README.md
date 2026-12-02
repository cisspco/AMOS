# AMOS / Atomic macOS Stealer — IOC Tracker

**Last updated:** 2026-12-02 UTC (automated daily snapshot)

## Counts
| Category | Verified | Unverified |
|---|---|---|
| Domains | 148 | 40 |
| IPs | 9 | 26 |
| SHA-256 hashes | 5 | 3 |
| MD5 hashes | 0 | 2 |
| **Total** | **162** | **71** |

## Blocklist Files

> **Only `blocklists/domains.txt` and `blocklists/ips.txt` are safe to feed directly into a firewall or DNS sinkhole.** These contain only verified indicators confirmed by successfully fetched vendor reports.

| File | Description |
|---|---|
| [`blocklists/domains.txt`](blocklists/domains.txt) | Verified domains — firewall/DNS-safe |
| [`blocklists/ips.txt`](blocklists/ips.txt) | Verified IPs — firewall-safe |
| [`blocklists/unverified-domains.txt`](blocklists/unverified-domains.txt) | Unverified domains (search snippets only, treat with caution) |
| [`blocklists/unverified-ips.txt`](blocklists/unverified-ips.txt) | Unverified IPs (search snippets only, treat with caution) |

## Raw Blocklist URLs (for firewall/SIEM import)

```
https://raw.githubusercontent.com/cisspco/AMOS/main/blocklists/domains.txt
https://raw.githubusercontent.com/cisspco/AMOS/main/blocklists/ips.txt
https://raw.githubusercontent.com/cisspco/AMOS/main/blocklists/unverified-domains.txt
https://raw.githubusercontent.com/cisspco/AMOS/main/blocklists/unverified-ips.txt
```

## Latest Snapshot

See [`latest.md`](latest.md) for the full current snapshot with defanged IOCs, evidence levels, campaign summaries, and source attribution.

Historical snapshots are in [`snapshots/`](snapshots/).

## About

This repository tracks infrastructure associated with **AMOS (Atomic macOS Stealer)** and its variants for defensive blocking purposes. All indicators are sourced from public vendor threat intelligence reports.

- **Verified** indicators appeared in the body of a successfully fetched vendor report.
- **Unverified** indicators (⚠️) came only from search result snippets or reports whose fetch was blocked by the egress proxy. Do not feed these directly into production blocklists without additional validation.

IOCs marked 🔥 were observed in reports dated within 7 days of the snapshot date.

Automated daily runs search for new AMOS activity and update the lists cumulatively. Entries are never removed unless a successfully fetched source explicitly reports the infrastructure as sinkholed or taken down.
