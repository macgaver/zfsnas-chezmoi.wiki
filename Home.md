Welcome to the **ZNAS** documentation — the official guide for installing, configuring, and operating your ZFS NAS server through the ZNAS portal.

![ZNAS Performance dashboard](images/dashboard.png)

## What is ZNAS?

ZNAS is a self-hosted NAS management web application. It runs as a **single binary** with no database, no Docker requirement, and no Node.js runtime. Everything — the backend, the web frontend, and all static assets — is compiled into one executable that you place next to a `config/` folder and run.

- **Zero runtime dependencies** — one binary, cold start under one second
- **No database** — config lives in plain JSON files; back up with `cp`
- **HTTPS on first launch** — self-signed TLS certificate generated automatically
- **Guided setup wizard** — installs prerequisites, creates the systemd service, detects pools, and sets up the admin account in under five minutes
- **Optional virtualization** — run VMs and containers (Incus) next to your storage, managed from the same portal

## Install in one command

The recommended way to install ZNAS on Debian 13+ / Ubuntu 26.04+:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/macgaver/zfsnas-chezmoi/main/zfsnas-quickinstall-for-debian.sh)
```

Then open `https://<your-server-ip>:8443/setup` and follow the wizard. Full details in [Installation](Installation).

## Documentation

### Getting started

| Page | Description |
|---|---|
| [Installation](Installation) | One-line installer, manual options, first-run wizard, upgrading |
| [Installation — Proxmox VM](Installation-Proxmox-VM) | Running ZNAS inside a Proxmox VM with disk passthrough |

### Storage — the NAS core

| Page | Description |
|---|---|
| [Dashboard & Monitoring](Dashboard-and-Monitoring) | Performance charts, live gauges, activity & events, alerts |
| [Physical Disks](Physical-Disks) | Disk inventory, SMART health, temperatures, wearout |
| [ZFS Pools](ZFS-Pools) | Create/import pools, cache & spares, scrub, ARC, Pool Fixer Wizard |
| [Datasets & ZVols](Datasets-and-ZVols) | Datasets, block devices, properties, File Browser, TreeMap |
| [MergerFS](MergerFS) | Union filesystem pooling multiple datasets/paths into one mount |
| [Snapshots & Protection](Snapshots-and-Protection) | Snapshots, schedules, ZFS replication, filesystem rsync |
| [File Sharing — SMB](File-Sharing-SMB) | Samba shares for Windows/macOS/Linux clients |
| [File Sharing — NFS](File-Sharing-NFS) | NFS exports for Unix clients |
| [iSCSI](iSCSI) | Block-level targets backed by ZVols |
| [S3 Object Storage](S3-Object-Storage) | Optional MinIO S3-compatible object server |
| [Capacity Trends](Capacity-Trends) | Long-term capacity charts, Folders TreeMap, live Topology map |
| [Encryption](Encryption) | ZFS native AES-256-GCM encryption and key management |
| [UPS Management](UPS-Management) | NUT integration, battery widget, shutdown policy |

### Virtualization

| Page | Description |
|---|---|
| [Virtualization Overview](Virtualization-Overview) | What it is, enabling it, hardware requirements, sidebar modes |
| [VMs & Containers](VMs-and-Containers) | Create and manage virtual machines and LXC containers |
| [Virtual Networking](Virtual-Networking) | Bridges, VLANs, and the live network topology map |
| [Datastores & VM Backups](Datastores-and-VM-Backups) | Instance storage, backup/restore, remote backup targets |
| [InterLink](InterLink) | Link multiple ZNAS servers — remote view, push replication, remote backups |

### Administration

| Page | Description |
|---|---|
| [User Management](User-Management) | Roles, granular permissions, sessions, API keys |
| [Settings & Alerts](Settings-and-Alerts) | Portal settings, notification targets, certificates |
| [Security](Security) | Sudo hardening, TLS, authentication model, 2FA |
| [Platform & Updates](Platform-and-Updates) | Binary self-update, OS updates, web terminal |
| [Troubleshooting](Troubleshooting) | Common issues and their solutions |

### Reference

| Page | Description |
|---|---|
| [ZFS Basic](ZFS-Basic) | ZFS concepts, key properties, commands, learning resources |

## Quick links

- **GitHub repository:** https://github.com/macgaver/zfsnas-chezmoi
- **Default portal URL:** `https://<server-ip>:8443`
- **License:** GPLv3
