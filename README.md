# Homelab

A self-hosted lab for practicing cloud computing, identity management, and
systems administration. It runs on a Proxmox hypervisor, so everything lives
in virtual machines on a private network that works from any location.

## Goals

Based on guidance from a professor, the focus areas are:

- LDAP
- Samba and network file sharing
- Microsoft Active Directory
- WSL (Windows Subsystem for Linux)
- Microsoft Azure
- Amazon Web Services (AWS)
  
## Hardware

| Machine | Specs | Role |
|---|---|---|
| Tower | Xeon W3565, 24 GB DDR3, RX 580 8GB | Main Proxmox server, AI models |
| HP laptop | i7, 16 GB DDR4 | Secondary server (screen broken) |
| Gaming laptop | Core Ultra 9, 16 GB DDR5, RTX 4070 | Admin workstation |
| 2x Dell workstations | i5, 16 GB DDR4 | Linux clients and test machines |

## Status

**Running**
- [x] Proxmox VE on the tower
- [x] Two self-hosted LLMs with Open WebUI
 
**In progress**
- [ ] Active Directory domain controller (Windows Server)
- [ ] LDAP (OpenLDAP, compared against AD)
- [ ] Samba file server with AD-controlled shares
- [ ] WSL
- [ ] Azure (Entra ID hybrid identity)
- [ ] AWS (IAM, EC2, S3)
- [x] Immich (Working on backups and confirming tailscale reverse proxy works)

**Planned**
- [ ] Jellyfin (media server)
- [ ] Navidrome (music streaming)
- [ ] Docker (Game server hosting)
- [ ] Fireshare (game clip hosting)
- [ ] Clustering

## Architecture

A private NAT network (`vmbr1`) inside Proxmox holds all lab VMs, so they work
the same regardless of which physical network the host is plugged into.

## Documentation

- [Roadmap](docs/00-roadmap.md)
- [Proxmox setup](docs/01-proxmox-setup.md)
- [Immich Setup](docs/03-immich.md)
  
## Lessons learned
Immich takes longer than expected to initialize after uploading mass files.
Moving ISOs to a large drive but run on the ssd
Reverse Proxy (Tailscale)

## Diagrams
vmbr0 → Proxmox host → vmbr1 → VMs

## Security
Tailscale only, no open ports, (Unable to open ports due to dorm wifi but security aswell)
