# Chris's Homelab

**Live Site:** [`https://chris-253.github.io/homelab`](https://chris-253.github.io/homelab)

Welcome to the docs for my homelab. Everything runs on a **Lenovo ThinkCentre M920x** (i7-8700T, 16GB RAM) with **Proxmox VE**. It's where I host my own services, keep my network clean, and experiment without exposing anything to the public internet.

## The Golden Rule: Desktop or Tailscale (No Exceptions)

I don't do port forwarding on my router. There are **zero** open WAN ports here: not for SSH, not for Proxmox, not for web panels, and not even for game servers.

- **If you're on my desktop or on my Tailscale tailnet:** Everything works.
- **If you're not:** There is no communication with Proxmox or any of its services.

That goes for my **Pelican** game server too. Even if you just want to hop on and play, you're going through Tailscale.

## What's Running

- **[Proxmox VE](services/proxmox/)** : Bare-metal hypervisor keeping VMs and containers separated.
- **[Tailscale & Nginx Proxy Manager](services/tailscale-nginx/)** : WireGuard mesh + internal HTTPS reverse proxy so I don't have to memorize raw IPv4s and ports.
- **[AdGuard Home](services/adguard-dns/)** : Network-wide DNS ad/tracker blocking and internal hostname resolution.
- **[Portainer, Vaultwarden & Docker Stack](services/portainer-vaultwarden/)** : Container management, self-hosted password vault, and **Open WebUI** sitting on standby for when I get my dedicated LLM PC set back up.
- **[Pelican Game Server](services/pelican-gaming/)** : Self-hosted game server locked behind Tailscale.

## Repo Layout

```text
homelab/
├── index.html                        # GitHub Pages site
├── assets/style.css                  # Dark-mode styling
├── images/                           # Redacted screenshots
└── services/                         # Per-service notes
    ├── proxmox/
    ├── tailscale-nginx/
    ├── adguard-dns/
    ├── portainer-vaultwarden/
    └── pelican-gaming/
```
