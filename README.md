# Infrastructure & Security Homelab Portfolio

**Live Documentation:** `https://earthphoenix.github.io/homelab`

This repository documents a self-hosted virtualization, zero-trust networking, DNS security, and endpoint hardening lab built on a **Lenovo ThinkCentre M920x** (Intel i7-8700T / 16GB RAM) running **Proxmox VE**, alongside an immutable Linux workstation endpoint (**Bazzite / Fedora Atomic**).

## Repository Structure

```text
homelab/
├── index.html                        # Main GitHub Pages portfolio & SOP summary
├── assets/
│   └── style.css                     # Shared dark-mode stylesheet
├── images/                           # Redacted environment screenshots
└── services/                         # Per-service documentation & SOP runbooks
    ├── proxmox/                      # Proxmox VE hypervisor, storage & VM isolation
    ├── tailscale-nginx/              # Tailscale zero-trust mesh & Nginx Proxy Manager
    ├── adguard-dns/                  # AdGuard Home DNS sinkhole & split-horizon DNS
    ├── portainer-vaultwarden/        # Docker Engine, Portainer & Vaultwarden vault
    ├── endpoint-hardening/           # Secure Boot, TPM 2.0, IOMMU & kernel lockdown
    └── kismet-wireless/              # Passive 802.11 Wi-Fi & BLE auditing with Kismet
```

## Core Security Principles

- **Zero-WAN-Port Exposure:** No inbound port forwarding (`80/443/22/8006`) on the residential WAN edge; all remote administration traverses an authenticated Tailscale WireGuard mesh.
- **Standardized SOPs:** Every service includes documented architecture notes, health verification commands, and incident-response runbooks.
- **Credential & Host Hygiene:** 60-day administrative credential rotation, SSH key-only authentication, and hardware-backed endpoint integrity verification.
