# Kali Linux: Firewall & Exposure Testing

I keep firewall rules on my Proxmox VMs so only things inside the rules can see what's running. **Kali Linux** is the exception: it sits outside those allow rules so it acts like an outside threat.

## What I Use It For
- Scanning the lab from an untrusted VM to see which ports and services are actually exposed.
- Verifying that firewall rules block what they're supposed to block.
- Future plan: tighten VM-to-VM rules even more so services that don't need to talk to each other stay completely separated.

## Quick Check
```bash
nmap -sT -Pn <target-vm-ip>
```
