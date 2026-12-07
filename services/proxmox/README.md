# Proxmox VE Hypervisor & Workload Isolation

Bare-metal Type-1 hypervisor running on a **Lenovo ThinkCentre M920x** (Intel Core i7-8700T, 16GB RAM).

## Responsibilities
- Isolate DNS, reverse proxy/VPN, Docker app stacks, and Kali/Kismet auditing into separate VMs and LXC containers.
- Enforce SSH key-only access and 60-day administrative credential rotation.
- Restrict management interface (`:8006`) to local LAN and authenticated Tailscale nodes.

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
