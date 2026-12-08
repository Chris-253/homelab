# Portainer, Vaultwarden & Docker Stack

Docker management via **Portainer CE**, running the core containerized services.

## Containers
- **portainer** (`portainer/portainer-ce:latest`): Container & stack management UI (`running`).
- **vaultwarden** (`vaultwarden/server:latest`): Self-hosted password vault (`healthy`), served over HTTPS behind Nginx Proxy Manager. Only stores homelab-specific logins (Tailscale, AdGuard, Proxmox, etc.), kept completely separate from my public-facing password manager.
- **nginx-proxy-manager** (`jc21/nginx-proxy-manager:latest`): Internal HTTPS reverse proxy (`running`).
- **adguardhome** (`adguard/adguardhome:latest`): Network-wide DNS filtering (`running`).
- **open-webui** (`ghcr.io/open-webui/open-webui:main`): Local LLM web interface (`exited - code 0`, on standby until I set my dedicated LLM PC back up).

## Quick Commands
```bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker network ls
```
