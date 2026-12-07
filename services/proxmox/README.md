# Proxmox VE Hypervisor & Workload Isolation

Bare-metal Type-1 hypervisor running on a **Lenovo ThinkCentre M920x** (Intel Core i7-8700T, 16GB RAM).

## How It's Secured
- **Desktop or Tailscale Only:** The only way to reach Proxmox (`:8006` / SSH) or any service hosted on it is directly from my desktop or through **Tailscale**. Without one of those two, there is no communication with Proxmox or its services.
- **No WAN Exposure:** Zero router port forwarding, SSH key-only authentication, and 60-day credential rotation.
- **Workload Separation:** DNS, reverse proxy, Docker apps, and the Pelican game server run in separate VMs/containers.

## Verification Commands
```bash
qm list && pct list
lvs -a -o +seg_monitor
ip -br addr show vmbr0
```

## SOP: Guest Disk & LVM Thin-Pool Expansion
1. Audit disk usage (`df -h`) and rotate/cap oversized logs.
2. Resize virtual disk on host (`qm resize <vmid> scsi0 +10G`).
3. Extend guest LVM volume and ext4 filesystem online (`lvextend -r -l +100%FREE <lv_path>`).
