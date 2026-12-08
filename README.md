# Chris's Homelab

**Live Portfolio:** [`https://chris-253.github.io/homelab`](https://chris-253.github.io/homelab)

Welcome to the docs for my tiny-but-mighty homelab. Everything runs on a **Lenovo ThinkCentre M920x** (i7-8700T / 16GB RAM) tucked away running **Proxmox VE**. It's my sandbox for breaking things, fixing them, writing down how I fixed them so Future Me doesn't have to re-learn it at 2 AM, and keeping everything locked down tight.

## The Golden Rule: Desktop or Tailscale (No Exceptions)

I don't like port forwarding on a residential router. There are **zero** open WAN ports here—not for SSH, not for Proxmox, not for web panels, and not even for game servers.

- **If you're on my desktop or on my Tailscale tailnet:** Everything works seamlessly.
- **If you're not:** There is literally no communication with Proxmox or any of its services.

That goes for my **Pelican** game server too—even if you just want to hop on and play, you're going through Tailscale.

## What's Running

- **[Proxmox VE](services/proxmox/)** — Bare-metal hypervisor keeping VMs and containers separated.
- **[Tailscale & Nginx Proxy Manager](services/tailscale-nginx/)** — WireGuard mesh + internal HTTPS reverse proxy so nothing is plain HTTP or raw `IP:port`.
- **[AdGuard Home](services/adguard-dns/)** — Network-wide DNS sinkhole and split-horizon DNS for internal hostnames.
- **[Portainer, Vaultwarden & Docker Stack](services/portainer-vaultwarden/)** — Container management, self-hosted password vault, and **Open WebUI** sitting on standby for when I get my dedicated LLM PC set back up.
- **[Pelican Game Server](services/pelican-gaming/)** — Self-hosted game server locked behind Tailscale.

## Repo Layout

```text
homelab/
├── index.html                        # GitHub Pages site
├── assets/style.css                  # Dark-mode styling
├── images/                           # Redacted screenshots
└── services/                         # Per-service notes & troubleshooting
    ├── proxmox/
    ├── tailscale-nginx/
    ├── adguard-dns/
    ├── portainer-vaultwarden/
    └── pelican-gaming/
```
