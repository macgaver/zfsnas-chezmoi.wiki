# ZNAS — Wiki

Welcome to the **ZNAS** wiki. This is the official documentation for setting up, configuring, and operating your ZFS NAS server through the portal.

## What is ZNAS?

ZNAS is a self-hosted NAS management web application. It runs as a **single binary** with no database, no Docker, and no Node.js runtime. Everything — the backend, the web frontend, and all static assets — is compiled into one executable that you place next to a `config/` folder and run.

**Key characteristics:**

- **Zero runtime dependencies** — one binary, cold start under one second
- **No database** — config lives in plain JSON files; back up with `cp`
- **HTTPS on first launch** — self-signed TLS certificate generated automatically
- **Guided setup wizard** — installs prerequisites, creates the systemd service, detects pools, and sets up the admin account in under five minutes

## Documentation Sections

| Section | Description |
|---|---|
| [Installation](Installation) | Choose your deployment type |
| [Installation — Proxmox VM](Installation-Proxmox-VM) | VM creation, disk passthrough, kernel settings, ZNAS install |
| [Installation — Hardware Machine](Installation-Hardware) | Quick installer, first-run wizard, upgrading |
| [Storage Management](Storage-Management) | Pools, datasets, snapshots, ZVols, scrub, file browser |
| [Encryption](Encryption) | ZFS native AES-256-GCM, key management, 2FA/TOTP |
| [Capacity Trends](Capacity-Trends) | Long-term capacity charts per pool and dataset |
| [Replication](Replication) | Local replication, remote SSH push, InterLink |
| [File Sharing](File-Sharing) | SMB shares, NFS exports, iSCSI targets, file browser |
| [S3 Object Storage](S3-Object-Storage) | Optional MinIO S3 server integration |
| [Monitoring and Alerts](Monitoring-and-Alerts) | Dashboard, disk health, alert targets |
| [UPS Management](UPS-Management) | NUT UPS daemon, battery widget, shutdown policy |
| [User Management](User-Management) | Roles, permissions, sessions, API keys, TOTP |
| [Security](Security) | Sudo hardening, TLS, authentication model |
| [Administration](Administration) | Audit log, binary self-update, OS updates, web terminal |
| [ZFS Basic](ZFS-Basic) | ZFS concepts, key properties, commands, and learning resources |
| [Troubleshooting](Troubleshooting) | Common issues and their solutions |

## Version History at a Glance

| Version | Major additions |
|---|---|
| 1.0.0 | Core: pools, datasets, snapshots, SMB, users, SMART, web terminal, audit |
| 2.0.0 | Alerts (SMTP), NFS shares, snapshot schedules, scrub management, disk I/O charts |
| 3.0.0 | Version badge, binary self-update, 24 h dashboard charts, disk temperatures |
| 4.0.0 | Multi-pool support, Pool Fixer Wizard, async pool creation |
| 5.0.0 | ZFS native encryption, 2FA/TOTP, lock icons, key management |
| 6.0.0 | Capacity RRD, Capacity Trend page, folder TreeMap |
| 6.1.0 | ZVol management, iSCSI sharing, local dataset replication |
| 6.3.0 | Multi-target notifications (Email, ntfy, Gotify, Pushover, Syslog, WebSocket) |
| 6.3.20 | S3 object server (MinIO), bucket and IAM user management |
| 6.3.21 | Pool Fixer DEGRADED scene (disk replacement), SMB global config, user home folders |
| 6.3.22 | UPS management (NUT), ARC Level 1 tuning, SMB per-user read/write, cert management |
| 6.3.26 | InterLink push replication |
| 6.4.3 | File Browser — browse, chown, and chmod files from dataset, SMB, and NFS share menus |
| 6.4.4 | Standard user role with 11 granular permission flags |
| 6.4.x | Hot spare disk support; RAIDZ-3; Dataset lock/unlock from 3-dot menu |
| 6.4.x | Real-time CPU and Memory segmented gauges in the top bar |
| 6.4.x | SSD/HDD interface speed column in the Disks tab |
| 6.4.x | SMB TCP throughput socket options in global Samba config |
| 6.4.x | Resizable Terminal and Activity panels; Release Notes viewer |
| 6.4.x | 10 UI themes including Tron, Matrix, Dawn, Dusk, Ghost in the Shell |
| 6.4.16 | Auto-update scheduler with configurable interval; server-side version check cache |

## Quick links

- **GitHub repository:** https://github.com/macgaver/zfsnas-chezmoi
- **Quick installer:** `bash <(curl -fsSL https://raw.githubusercontent.com/macgaver/zfsnas-chezmoi/main/zfsnas-quickinstall-for-debian.sh)`
- **Default portal URL:** `https://<server-ip>:8443`
- **License:** GPLv3
