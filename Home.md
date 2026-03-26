# ZFS NAS Portal — Wiki

Welcome to the **ZFS NAS Portal** (ZNAS Chezmoi) wiki. This is the official documentation for setting up, configuring, and operating your ZFS NAS server through the portal.

## What is ZFS NAS Portal?

ZFS NAS Portal is a self-hosted NAS management web application. It runs as a **single statically-linked Go binary** with no database, no Docker, and no Node.js runtime. Everything — the backend, the web frontend, and all static assets — is compiled into one executable that you place next to a `config/` folder and run.

**Key characteristics:**

- **Zero runtime dependencies** — one binary, cold start under one second
- **No database** — config lives in plain JSON files; back up with `cp`
- **HTTPS on first launch** — self-signed TLS certificate generated automatically
- **Embedded frontend** — no CDN calls in production; HTML/CSS/JS compiled into the binary
- **Guided setup wizard** — installs prerequisites, creates the systemd service, detects pools, and sets up the admin account in under five minutes

## Documentation Sections

| Section | Description |
|---|---|
| [Installation](Installation) | Quick installer, build from source, first-run wizard |
| [Architecture](Architecture) | Go binary, embedded frontend, goroutines, data model |
| [Storage Management](Storage-Management) | Pools, datasets, snapshots, ZVols, scrub, encryption |
| [File Sharing](File-Sharing) | SMB shares, NFS exports, iSCSI targets |
| [Encryption](Encryption) | ZFS native AES-256-GCM, key management, 2FA/TOTP |
| [Monitoring and Alerts](Monitoring-and-Alerts) | Dashboard, RRD metrics, disk health, alert targets |
| [Capacity Trends](Capacity-Trends) | Long-term capacity RRD charts per pool and dataset |
| [S3 Object Storage](S3-Object-Storage) | Optional MinIO S3 server integration |
| [UPS Management](UPS-Management) | NUT UPS daemon, battery widget, shutdown policy |
| [Replication](Replication) | Local replication, remote SSH push, InterLink |
| [User Management](User-Management) | Roles, sessions, API keys, TOTP |
| [Security](Security) | Sudo hardening, TLS, authentication model |
| [Administration](Administration) | Audit log, binary self-update, OS updates, web terminal |
| [API Reference](API-Reference) | Full REST and WebSocket API reference |
| [Troubleshooting](Troubleshooting) | Common issues and their solutions |

## Version History at a Glance

| Version | Major additions |
|---|---|
| 1.0.0 | Core: pools, datasets, snapshots, SMB, users, SMART, web terminal, audit |
| 2.0.0 | Alerts (SMTP), NFS shares, snapshot schedules, scrub management, disk I/O charts |
| 3.0.0 | Version badge, binary self-update, 24 h RRD dashboard charts, disk temperatures |
| 4.0.0 | Multi-pool support, Pool Fixer Wizard, async pool creation, hardware info |
| 5.0.0 | ZFS native encryption, 2FA/TOTP, lock icons, key management |
| 6.0.0 | Capacity RRD, Capacity Trend page, folder TreeMap |
| 6.1.0 | ZVol management, iSCSI sharing, local dataset replication |
| 6.3.0 | Multi-target notifications (Email, ntfy, Gotify, Pushover, Syslog, WebSocket) |
| 6.3.20 | S3 object server (MinIO), bucket and IAM user management |
| 6.3.21 | Pool Fixer DEGRADED scene (disk replacement), SMB global config, user home folders |
| 6.3.22 | UPS management (NUT), ARC Level 1 tuning, SMB per-user read/write, cert management |
| 6.3.26 | InterLink push replication, ZFS delegation (`zfs allow`) for service accounts |

## Quick links

- **GitHub repository:** https://github.com/macgaver/zfsnas-chezmoi
- **Quick installer:** `bash <(curl -fsSL https://raw.githubusercontent.com/macgaver/zfsnas-chezmoi/main/zfsnas-quickinstall-for-debian.sh)`
- **Default portal URL:** `https://<server-ip>:8443`
- **License:** GPLv3
