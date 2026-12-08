# Tailscale & Nginx Proxy Manager

Remote access via **Tailscale** paired with **Nginx Proxy Manager** for internal HTTPS and clean hostnames.

## How It Works
- Zero open WAN ports (`80`, `443`, `22`, `8006` stay closed on the router).
- Only my desktop or authenticated Tailscale devices can reach internal services.
- Nginx Proxy Manager maps friendly names to internal IPv4s and ports so I don't have to memorize them.

## Quick Commands
```bash
tailscale status
ss -tulpn | grep -E ':(80|443|81)\b'
```
