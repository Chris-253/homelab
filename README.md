# Chris's Homelab

**Live Site:** [`https://chris-253.github.io/homelab`](https://chris-253.github.io/homelab)

Welcome to the docs for my homelab. Everything runs on a **Lenovo ThinkCentre M920x** (i7-8700T, 32GB RAM) with **Proxmox VE**. It's where I host my own services, keep my network clean, and experiment without exposing anything to the public internet.

## The Golden Rule: Desktop or Tailscale (No Exceptions)

I don't do port forwarding on my router. There are **zero** open ports on my router: not for SSH, not for Proxmox, not for web panels, and not even for game servers.

- **If you're on my desktop or on my Tailscale:** Everything works.
- **If you're not:** There is no communication with Proxmox or any of its services.

That goes for my **Pelican** game server too. Even if you just want to hop on and play, you're going through Tailscale.

## What's Running

- **[Proxmox VE](services/proxmox/)** : Main server keeping VMs and containers separated.
- **[Tailscale & Nginx Proxy Manager](services/tailscale-nginx/)** : Tailscale VPN + internal HTTPS reverse proxy so I don't have to memorize raw IPv4s and ports.
- **[AdGuard Home](services/adguard-dns/)** : Network-wide DNS ad/tracker blocking and internal DNS names.
- **[Portainer, Vaultwarden & Docker Stack](services/portainer-vaultwarden/)** : Container management, self-hosted password manager, and active **Open WebUI** container.
- **[Local LLM Stack (Ollama & Open WebUI)](services/llm-stack/)** : Dedicated GPU PC (Ryzen 5 5600X, 32GB DDR4, RX 6700 XT 12GB VRAM) running Qwen 3.5 4B and 9B with UFW host firewall rules.
- **[Pelican Game Server](services/pelican-gaming/)** : Self-hosted game server locked behind Tailscale.
- **[Kali Linux Firewall Testing](services/kali-testing/)** : Kept outside the VM firewall rules to simulate an outside threat and check what ports/services are exposed.

## Repo Layout

```text
homelab/
├── index.html                        # GitHub Pages site
├── assets/style.css                  # Dark-mode styling
├── images/                           # Screenshots
└── services/                         # Per-service notes
    ├── proxmox/
    ├── tailscale-nginx/
    ├── adguard-dns/
    ├── portainer-vaultwarden/
    ├── pelican-gaming/
    ├── kali-testing/
    └── llm-stack/
```
