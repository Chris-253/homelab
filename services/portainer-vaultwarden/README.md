# Portainer & Vaultwarden Container Stack

Docker Engine lifecycle management via **Portainer** and self-hosted encrypted credential storage via **Vaultwarden**.

## Security Controls
- Isolated Docker bridge networks separating reverse proxy and application workloads.
- Vaultwarden served strictly over HTTPS via Nginx Proxy Manager (no plain HTTP exposure).
- Supports the 60-day administrative credential rotation policy.

## Verification Commands
```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker network ls
```
