# AdGuard Home DNS

Network-wide DNS ad/tracker blocking and internal hostname resolution.

## What It Does
- Blocks ad, tracker, and malware domains across the network.
- Uses encrypted upstream DNS (DoH / DoT).
- Handles internal DNS rewrites (paired with Tailscale MagicDNS) so I can use names instead of memorizing IPv4 addresses.

## Quick Check
```bash
dig @127.0.0.1 google.com +short
```
