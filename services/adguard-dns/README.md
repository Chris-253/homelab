# AdGuard Home DNS & Split-Horizon Filtering

Network-wide DNS sinkhole, encrypted upstream DNS forwarder, and internal split-horizon resolver.

## Capabilities
- Blocks malware, phishing, and tracker domains at the DNS layer.
- Encrypts upstream DNS lookups (DoH / DoT).
- Resolves internal `*.home.arpa` hostnames for both LAN and remote Tailscale clients.

## Verification Commands
```bash
dig @127.0.0.1 google.com +short
dig @127.0.0.1 proxmox.home.arpa +short
```

## SOP: Split-Horizon DNS Resolution
1. Ensure AdGuard Home binds to the Tailscale interface IP.
2. Set Tailscale MagicDNS Global Nameservers to the AdGuard Home tailnet IP.
3. Add DNS rewrites in AdGuard Home mapping `*.home.arpa` to the Nginx Proxy Manager IP.
