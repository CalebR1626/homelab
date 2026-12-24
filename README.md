# Homelab

This is my home lab. I use it to learn IT skills hands-on and to host a few services for myself and my friends. I'm currently studying Computer Technology at Greenville Technical College, and most of what's here I learned by setting it up, breaking it, and fixing it.

## Hardware

| Device | Specs | Role |
|---|---|---|
| GMKtec M6 Ultra | Ryzen 5 7640HS, 32GB RAM, 1TB SSD | Ubuntu Server + Docker (Minecraft server) |
| HP EliteDesk/ProDesk 600 G3 Mini | Intel i5-7500T, 16GB RAM | Proxmox host (VM and LXC containers) |
| TP-Link 8-port Easy Smart switch | Managed switch | Connects the lab |
| Vultr VPS (Atlanta) | Cloud server | Public IP for the Minecraft server |

## Network Diagram

![Network diagram](network-diagram.png)

## Services

### Proxmox VE
Runs my services in a mix of LXC containers and a full virtual machine, so I can keep services separate and spin up test machines without touching the rest of the lab. Lightweight services like AdGuard and Homarr run as LXC containers, which share the host's kernel and use very few resources. The media stack runs in a full VM.

### AdGuard Home
Runs as two LXC containers on the Proxmox host. Network-wide DNS filtering that blocks ads and trackers for devices on my network. My router hands out both AdGuard servers as primary and backup DNS, so nothing falls back to an unfiltered public server. In one 24-hour period, before I added the second one, it handled about 62,000 DNS queries and blocked 43% of them.

### Jellyfin Media Stack (Docker Compose)
Runs in a VM on the Proxmox host. A multi-container media stack managed with Docker Compose, built around Jellyfin as the media server. The containers share common settings (restart policy, logging, user IDs, time zone) through a YAML anchor so I don't repeat the same config in every service. Remote access to Jellyfin goes through a Cloudflare Tunnel on my own domain, so I didn't have to open any ports on my router.

### Homarr
Runs in an LXC container on the Proxmox host. A dashboard that links to all my services in one place, so I don't have to remember every IP and port.

### Cockpit
Web interface for the Ubuntu Server install on the M6. I use it to check system stats, logs, and services from a browser instead of using SSH for everything.

### Tailscale
Mesh VPN I use for secure remote access to the lab when I'm away from home.

### Minecraft Server (Crafty Controller in Docker)
A modded server (Craftoria modpack) that I host for friends. It runs in Docker on Ubuntu Server and is managed through Crafty Controller.

My home internet doesn't give me a usable public IP, so I rented a small VPS on Vultr and connected it to the M6 over a WireGuard tunnel. Players connect to the VPS, and traffic is forwarded through the tunnel to the server at my house.

## Screenshots

**Proxmox**
![Proxmox](screenshots/proxmox.png)

**Crafty Controller**
![Crafty Controller](screenshots/crafty.png)

**AdGuard Home**
![AdGuard Home](screenshots/adguard.png)

## Problems I Ran Into

### Docker container name conflict
When I added a new service to my Docker Compose stack, it failed because an older container with the same name was still there from when I ran it manually. I removed the old container with `docker rm -f` and brought the stack back up with `docker compose up -d`.

### YAML indentation error
My first attempt at adding a service put it under the `networks:` section instead of `services:`, which broke the whole compose file. Lesson learned about how strict YAML indentation is.

### Jellyfin audio drifting out of sync
Videos played fine from the start but drifted out of sync after resuming or seeking. I used `ffprobe` to check whether the files had a variable frame rate and checked the Jellyfin dashboard to see whether it was direct playing or transcoding.

### DNS queries getting around AdGuard
AdGuard was running, but ads were still getting through. I had a public DNS server set as the backup on my router, and devices don't only use the backup when the primary is down. I cloned the AdGuard container and used the second one as the backup. An ad block test on my PC still only scored 11%, and I found I had 8.8.8.8 and 1.1.1.1 set manually in Windows, which overrides the DNS from the router. After I removed those, the score went up to 86%.

### Network service failing at boot
After I installed Cockpit on the M6, it showed that `systemd-networkd-wait-online` had failed to start. That service waits at boot for the network interfaces to come up. The M6 has a second Ethernet port I don't use, and Ubuntu was still waiting on it. I marked that port as `optional: true` in the netplan config and applied it with `netplan try`, which rolls the change back if it knocks you off the network. The error cleared after that.

## What I Want to Add Next

- Active Directory lab with Windows Server and a domain-joined Windows 11 VM
- Proxmox Backup Server, with a tested restore
- Monitoring (Uptime Kuma)
- Scripts to automate common tasks

## Files

- [`media/docker-compose.yml`](media/docker-compose.yml): Jellyfin media stack
- [`minecraft/docker-compose.yml`](minecraft/docker-compose.yml): Crafty Controller for the Minecraft server
- [`screenshots/`](screenshots/): Proxmox, Crafty, and AdGuard dashboards
