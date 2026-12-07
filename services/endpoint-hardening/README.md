# Immutable Linux Endpoint Hardening

Workstation endpoint running **Bazzite / Fedora Atomic** (AMD Ryzen 7 5800X3D) with hardware-backed integrity and DMA isolation.

## Implemented Controls
- **UEFI Secure Boot:** Enabled with custom enrolled MOK keys (`mokutil`).
- **TPM 2.0:** Active hardware attestation.
- **DMA Protection:** AMD-Vi enabled with `iommu.passthrough=0`.
- **Kernel Lockdown:** `lockdown=integrity` and `sysctl.kernel.kexec_load_disabled=1` applied via `rpm-ostree kargs`.

## Verification Commands
```bash
mokutil --sb-state
rpm-ostree kargs
cat /sys/kernel/security/lockdown
```
