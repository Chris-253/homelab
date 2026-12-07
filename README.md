# Homelab Portfolio

**Live Site:** `https://chris-253.github.io/homelab`

This repo documents my homelab running on a **Lenovo ThinkCentre M920x** (Intel i7-8700T / 16GB RAM) with **Proxmox VE**, alongside my **Bazzite / Fedora Atomic** workstation.

## How Everything Is Locked Down

- **Desktop or Tailscale Only:** The only way to reach Proxmox or any service running on it is from my desktop or over **Tailscale**. Nothing is port-forwarded on the router, so if you aren't on my desktop or my tailnet, there is no communication with Proxmox or its services at all.
- **Tailscale-Only Game Server:** I also run a game server on **Pelican**. Just like the rest of the lab, there are no open WAN ports—even playing on the server remotely requires Tailscale.
- **Clean Service Separation & SOPs:** Each service lives in its own VM or container with notes, health checks, and fixes for issues I've actually run into.

## Folder Layout

```text
homelab/
├── index.html                        # Main portfolio page
├── assets/
│   └── style.css                     # Shared stylesheet
├── images/                           # Redacted screenshots
└── services/                         # Per-service docs & notes
    ├── proxmox/                      # Proxmox VE host, access rules & storage
    ├── tailscale-nginx/              # Tailscale mesh & Nginx Proxy Manager
    ├── adguard-dns/                  # AdGuard Home DNS & split-horizon DNS
    ├── portainer-vaultwarden/        # Portainer & Vaultwarden containers
    ├── endpoint-hardening/           # Bazzite Secure Boot, TPM 2.0 & IOMMU
    └── pelican-gaming/               # Pelican game server (Tailscale-only)
```
