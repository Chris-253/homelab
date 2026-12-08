# Local LLM Stack (Ollama & Open WebUI)

Open WebUI runs in Docker on the Proxmox side behind Nginx Proxy Manager, connected to a separate physical PC dedicated to running Ollama.

## Dedicated LLM PC Specs
- **CPU:** AMD Ryzen 5 5600X
- **RAM:** 32GB DDR4
- **GPU:** AMD RX 6700 XT (12GB VRAM)
- **Services:** Ollama + Glances (system vitals for Homepage)

## Models Running
- **Qwen 3.5 4B:** Fast everyday model for lighter prompts.
- **Qwen 3.5 9B:** Main model for coding and networking tasks.
- **Qwen 3.5 9b LAB:** Custom Open WebUI preset tuned with a **32k context window** (`32768`) so longer logs and configs fit cleanly inside the 6700 XT's 12GB VRAM without spilling onto the CPU.

## Security Note
- Because the LLM PC is its own physical machine, it sits outside Proxmox's VM firewall rules and uses its own local **UFW** firewall rules (focused on SSH and needed ports), with no public WAN exposure.

## Quick Commands
```bash
ollama ps
sudo systemctl status ollama
ss -tulpn | grep -E ':(11434|61208)\b'
```
