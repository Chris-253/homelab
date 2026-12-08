# Portainer, Vaultwarden & Docker Stack

Docker Engine management via **Portainer CE**, running the core containerized services on isolated Docker networks.

## Active & Standby Containers
- **portainer** (`portainer/portainer-ce:latest`) — Container & stack management UI (`running`).
- **vaultwarden** (`vaultwarden/server:latest`) — Self-hosted encrypted credential vault (`healthy`), served strictly over HTTPS behind Nginx Proxy Manager.
- **nginx-proxy-manager** (`jc21/nginx-proxy-manager:latest`) — Internal TLS reverse proxy (`running`).
- **adguardhome** (`adguard/adguardhome:latest`) — Network-wide DNS filtering (`running`).
- **open-webui** (`ghcr.io/open-webui/open-webui:main`) — Local LLM web interface (`exited - code 0`, on standby until the dedicated LLM PC is set back up).

## Verification Commands
```bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker network ls
```
