# Pelican Game Server

Self-hosted game server managed with **Pelican** inside Proxmox.

## How Access Works
- No game ports or panel ports are forwarded on the router.
- The only way to manage the panel or play on the server remotely is through **Tailscale** (or locally from my desktop).
- Without Tailscale or desktop access, there is no communication with the game server.

## Quick Commands
```bash
tailscale status
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```
