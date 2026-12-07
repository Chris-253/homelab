# Tailscale Zero-Trust & Nginx Proxy Manager

Zero-WAN-port remote access using a **Tailscale** WireGuard overlay mesh paired with **Nginx Proxy Manager** for internal TLS termination.

## Key Controls
- Zero open inbound WAN ports (`80`, `443`, `22`, `8006` remain closed at the router).
- Remote admin access restricted to authenticated tailnet nodes.
- Internal web UIs served over HTTPS via Nginx Proxy Manager.

## Verification Commands
```bash
tailscale status
ss -tulpn | grep -E ':(80|443|81)\b'
```

## SOP: Reverse Proxy 502 Bad Gateway Resolution
1. Run `ss -tulpn` to check listening sockets and port contention.
2. Ensure backend services are not bound only to `127.0.0.1` when proxied from a separate container namespace.
3. Point Nginx Proxy Manager upstream targets to the isolated Docker bridge or VM LAN IP.
