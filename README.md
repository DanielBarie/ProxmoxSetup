# ProxmoxSetup – Virtual Networking Lab

A Proxmox-based virtual laboratory for teaching computer networking and network administration. Students access centrally hosted virtual desktops over RDP without installing additional software on laboratory PCs.

The original deployment was designed for approximately 25 concurrent students and was reported to support up to 50 after a RAM upgrade to 1 TB.

## Technology

- Proxmox VE, ZFS and cloud-init
- GNS3, Debian and Xubuntu student desktops
- Terraform for VM provisioning; Ansible and Packer for image automation
- XRDP for remote desktop access
- MikroTik CHR, Docker and supporting network services

## Documentation

The [project wiki](https://github.com/DanielBarie/ProxmoxSetup/wiki) contains setup instructions, infrastructure configuration, troubleshooting and historical experiments.

- [Architecture and requirements](https://github.com/DanielBarie/ProxmoxSetup/wiki/Architecture-and-Requirements)
- [Debian 12 GNS3 desktop](https://github.com/DanielBarie/ProxmoxSetup/wiki/Debian-12-GNS3)
- [Terraform provisioning](https://github.com/DanielBarie/ProxmoxSetup/wiki/Terraform)
- [Xubuntu student labs](https://github.com/DanielBarie/ProxmoxSetup/wiki/Xubuntu-Student-Labs)

## Repository and usage

Review [main.tf](main.tf) and [vars.tf](vars.tf) before provisioning. Adapt examples to your environment, review plans before applying them, and keep real credentials outside version control.

This repository documents an evolving real-world deployment. Historical commands and version-specific workarounds are retained in the wiki; they are not guaranteed to apply to current releases.

## Heads Up
AI was used to restructure the previous write-up into a wiki.
