# Proxmox VE Hypervisor

Bare-metal Type-1 hypervisor running on a **Lenovo ThinkCentre M920x** (Intel Core i7-8700T, 16GB RAM).

## How It's Secured
- **Desktop or Tailscale Only:** The only way to reach Proxmox (`:8006` / SSH) or any service hosted on it is directly from my desktop or through **Tailscale**. Without one of those two, there is no communication with Proxmox or its services.
- **No WAN Exposure:** Zero router port forwarding.
- **Workload Separation:** DNS, reverse proxy, Docker apps, and the Pelican game server run in separate VMs/containers.

## Quick Commands
```bash
qm list && pct list
lvs -a
ip -br addr show vmbr0
```
