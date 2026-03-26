# API Reference

## Overview

All API endpoints are served over HTTPS on port 8443 (configurable).

### Authentication

Two methods are supported:

| Method | How | Scope |
|---|---|---|
| **Session cookie** | Log in via `POST /api/auth/login`; server sets `zfsnas_session` cookie | All `/api/` and `/api/v2.0/` endpoints |
| **Bearer token** | `Authorization: Bearer <api-key>` header | `/api/v2.0/` read-only integration endpoints only |

### Response format

All responses are JSON.

**Success (200):**
```json
{ "key": "value" }
```

**Error (4xx/5xx):**
```json
{ "error": "description of the problem" }
```

---

## Internal API (`/api/…`)

Requires a valid session cookie. Admin-only endpoints are marked **[admin]**.

### Authentication

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/auth/setup` | First-run admin account creation |
| `POST` | `/api/auth/login` | Log in — body: `{"username":"…","password":"…"}` |
| `POST` | `/api/auth/totp` | Submit TOTP code (second login step) — body: `{"totp_token":"…","code":"123456"}` |
| `POST` | `/api/auth/logout` | Invalidate current session |
| `GET` | `/api/auth/me` | Current session info (username, role) |
| `GET` | `/api/auth/sessions` | **[admin]** List all active sessions |
| `DELETE` | `/api/auth/sessions/{token}` | **[admin]** Revoke a session |
| `PUT` | `/api/prefs` | Save UI preferences for current user |

### TOTP setup

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/auth/totp/setup` | Generate a TOTP secret; returns provisioning URI and QR data |
| `POST` | `/api/auth/totp/confirm` | Confirm enrollment with a valid TOTP code |

### Users

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/users` | List all users |
| `POST` | `/api/users` | **[admin]** Create a user |
| `PUT` | `/api/users/{id}` | **[admin]** Update user (email, role, password) |
| `DELETE` | `/api/users/{id}` | **[admin]** Delete a user |
| `DELETE` | `/api/users/{id}/totp` | Disable TOTP for a user (admin for others; own account allowed) |

### API Keys

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/settings/api-keys` | **[admin]** List API keys (values are masked) |
| `POST` | `/api/settings/api-keys` | **[admin]** Generate a new key — body: `{"name":"…"}`. Full key returned once. |
| `DELETE` | `/api/settings/api-keys/{id}` | **[admin]** Delete a key |

### Pools

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/pools` | List all pools |
| `GET` | `/api/pool` | Current pool info (name, size, health, members) |
| `POST` | `/api/pool` | **[admin]** Create a new pool |
| `GET` | `/api/pool/create-status` | Poll async pool creation progress |
| `GET` | `/api/pool/detect` | **[admin]** Detect importable pools |
| `POST` | `/api/pool/import` | **[admin]** Import a pool |
| `GET` | `/api/pool/status` | `zpool status` output |
| `GET` | `/api/pool/zfs-version` | ZFS kernel module version |
| `POST` | `/api/pool/grow` | **[admin]** Add a device to the pool |
| `POST` | `/api/pool/export` | **[admin]** Export the pool |
| `POST` | `/api/pool/destroy` | **[admin]** Destroy the pool |
| `POST` | `/api/pool/upgrade` | **[admin]** Upgrade pool feature flags |
| `POST` | `/api/pool/cache` | **[admin]** Add a cache/log device |
| `DELETE` | `/api/pool/cache` | **[admin]** Remove a cache/log device |
| `PUT` | `/api/pool/settings` | **[admin]** Set pool properties |
| `POST` | `/api/pool/clear` | **[admin]** Clear pool error state |
| `POST` | `/api/pool/fixer/online` | **[admin]** Pool Fixer: bring offline disks online |
| `POST` | `/api/pool/fixer/replace` | **[admin]** Pool Fixer: replace a failed disk |
| `POST` | `/api/pool/disk/offline` | **[admin]** Take a pool disk offline |
| `POST` | `/api/pool/disk/online` | **[admin]** Bring a pool disk online |
| `POST` | `/api/pool/load-key` | **[admin]** Load encryption key for a pool/dataset |
| `POST` | `/api/pool/unload-key` | **[admin]** Unload encryption key |
| `GET` | `/api/pool/arc` | Get ARC (Level 1 cache) stats and settings |
| `PUT` | `/api/pool/arc` | **[admin]** Update ARC min/max limits |

### Scrub

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/pool/scrub/status` | Scrub progress and history |
| `POST` | `/api/pool/scrub/start` | **[admin]** Start a scrub |
| `POST` | `/api/pool/scrub/stop` | **[admin]** Stop a running scrub |
| `GET` | `/api/pool/scrub/schedule` | Auto-scrub schedule config |
| `PUT` | `/api/pool/scrub/schedule` | **[admin]** Update auto-scrub schedule |

### Encryption keys

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/encryption/keys` | List all keys in the keystore |
| `POST` | `/api/encryption/keys` | **[admin]** Generate a new random key |
| `POST` | `/api/encryption/keys/import` | **[admin]** Import a key file |
| `GET` | `/api/encryption/keys/usage` | **[admin]** Map keys to their pools/datasets |
| `GET` | `/api/encryption/keys/{id}/export` | **[admin]** Export/download a key |
| `DELETE` | `/api/encryption/keys/{id}` | **[admin]** Delete a key |

### Datasets

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/datasets` | List all datasets (recursive, all pools) |
| `POST` | `/api/datasets` | **[admin]** Create a dataset |
| `PUT` | `/api/datasets/{path}` | **[admin]** Update dataset properties |
| `DELETE` | `/api/datasets/{path}` | **[admin]** Destroy a dataset |

### ZVols

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/zvols` | List all ZVols |
| `POST` | `/api/zvol/create` | **[admin]** Create a ZVol |
| `POST` | `/api/zvol/edit` | **[admin]** Edit a ZVol |
| `POST` | `/api/zvol/delete` | **[admin]** Delete a ZVol |

### Snapshots

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/snapshots` | List all snapshots |
| `POST` | `/api/snapshots` | **[admin]** Create a snapshot |
| `POST` | `/api/snapshots/restore` | **[admin]** Roll back to a snapshot |
| `POST` | `/api/snapshots/clone` | **[admin]** Clone a snapshot |
| `POST` | `/api/snapshots/delete` | **[admin]** Delete a snapshot |

### Snapshot schedules

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/snapshot-schedules` | List all snapshot policies |
| `POST` | `/api/snapshot-schedules` | **[admin]** Create a policy |
| `PUT` | `/api/snapshot-schedules/{id}` | **[admin]** Update a policy |
| `DELETE` | `/api/snapshot-schedules/{id}` | **[admin]** Delete a policy |
| `POST` | `/api/snapshot-schedules/{id}/run-now` | **[admin]** Trigger immediately |

### SMB Shares

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/shares` | List SMB shares |
| `POST` | `/api/shares` | **[admin]** Create a share |
| `PUT` | `/api/shares/{name}` | **[admin]** Update a share |
| `DELETE` | `/api/shares/{name}` | **[admin]** Delete a share |
| `GET` | `/api/shares/status` | Samba service status |
| `POST` | `/api/shares/service` | **[admin]** Start/stop Samba |
| `POST` | `/api/shares/set-password` | **[admin]** Set an SMB user password |
| `GET` | `/api/smb/global-config` | Get global Samba settings |
| `PUT` | `/api/smb/global-config` | **[admin]** Update global Samba settings |

### NFS Shares

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/nfs/shares` | List NFS exports |
| `POST` | `/api/nfs/shares` | **[admin]** Create an export |
| `PUT` | `/api/nfs/shares/{id}` | **[admin]** Update an export |
| `DELETE` | `/api/nfs/shares/{id}` | **[admin]** Delete an export |
| `GET` | `/api/nfs/status` | NFS service status |
| `POST` | `/api/nfs/service` | **[admin]** Start/stop NFS |

### iSCSI

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/iscsi/config` | Get iSCSI configuration |
| `PUT` | `/api/iscsi/config` | **[admin]** Update iSCSI settings |
| `GET` | `/api/iscsi/shares` | List iSCSI targets |
| `POST` | `/api/iscsi/shares` | **[admin]** Create a target |
| `PUT` | `/api/iscsi/shares/{id}` | **[admin]** Update a target |
| `DELETE` | `/api/iscsi/shares/{id}` | **[admin]** Delete a target |
| `GET` | `/api/iscsi/status` | iSCSI service status |
| `POST` | `/api/iscsi/service` | **[admin]** Start/stop/restart iSCSI |
| `GET` | `/api/iscsi/hosts` | List initiator hosts |
| `POST` | `/api/iscsi/hosts` | **[admin]** Add a host |
| `PUT` | `/api/iscsi/hosts/{id}` | **[admin]** Update a host |
| `DELETE` | `/api/iscsi/hosts/{id}` | **[admin]** Delete a host |

### Alerts

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/alerts` | Get alert configuration |
| `PUT` | `/api/alerts` | **[admin]** Update alert configuration |
| `POST` | `/api/alerts/test/email` | **[admin]** Send test email |
| `POST` | `/api/alerts/test/ntfy` | **[admin]** Send test ntfy notification |
| `POST` | `/api/alerts/test/gotify` | **[admin]** Send test Gotify push |
| `POST` | `/api/alerts/test/pushover` | **[admin]** Send test Pushover push |
| `POST` | `/api/alerts/test/syslog` | **[admin]** Send test syslog message |
| `POST` | `/api/alerts/test/websocket` | **[admin]** Send test in-portal toast |

### Disks

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/disks` | List all physical disks with SMART data |
| `POST` | `/api/disks/scan` | **[admin]** Run `smartctl` scan on all disks |
| `POST` | `/api/disks/refresh` | **[admin]** Re-read disk SMART data |

### Settings

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/settings` | Get app settings |
| `PUT` | `/api/settings` | **[admin]** Update app settings |
| `GET` | `/api/settings/timezone` | Get current timezone and available list |
| `PUT` | `/api/settings/timezone` | **[admin]** Set system timezone |

### Capacity

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/capacity/series` | List available capacity series |
| `GET` | `/api/capacity/data` | Query time-series capacity data |
| `GET` | `/api/capacity/oldest` | Timestamp of oldest data point |

### System

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/version` | App version, server IP, releases URL |
| `GET` | `/api/net/ifaces` | Network interfaces with IPv4 addresses |
| `GET` | `/api/sysinfo/diskio` | Live disk I/O snapshot |
| `GET` | `/api/sysinfo/hardware` | CPU core count and total RAM |
| `GET` | `/api/dashboard/metrics` | 24 h RRD time-series |
| `GET` | `/api/audit` | Full audit log |
| `POST` | `/api/system/reboot` | **[admin]** Reboot the host |
| `POST` | `/api/system/shutdown` | **[admin]** Shut down the host |

### S3 / MinIO

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/s3/status` | MinIO service status |
| `POST` | `/api/s3/service` | **[admin]** Start/stop/restart MinIO |
| `GET` | `/api/s3/config` | Get MinIO configuration |
| `PUT` | `/api/s3/config` | **[admin]** Update MinIO configuration |
| `POST` | `/api/s3/install` | **[admin]** Install MinIO binaries |
| `POST` | `/api/s3/uninstall` | **[admin]** Uninstall MinIO |
| `GET` | `/api/s3/users` | List MinIO IAM users |
| `POST` | `/api/s3/users` | **[admin]** Create an IAM user |
| `DELETE` | `/api/s3/users/{name}` | **[admin]** Delete an IAM user |
| `POST` | `/api/s3/users/{name}/enable` | **[admin]** Enable a user |
| `POST` | `/api/s3/users/{name}/disable` | **[admin]** Disable a user |
| `PUT` | `/api/s3/users/{name}/password` | **[admin]** Change a user's secret key |
| `GET` | `/api/s3/buckets` | List S3 buckets |
| `POST` | `/api/s3/buckets` | **[admin]** Create a bucket |
| `PUT` | `/api/s3/buckets/{name}` | **[admin]** Update bucket settings |
| `DELETE` | `/api/s3/buckets/{name}` | **[admin]** Delete a bucket |

### UPS

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/ups/status` | UPS status and metrics |
| `GET` | `/api/ups/config` | Get UPS configuration |
| `PUT` | `/api/ups/config` | **[admin]** Update UPS configuration |
| `POST` | `/api/ups/service` | **[admin]** Start/stop/restart NUT |
| `POST` | `/api/ups/scan` | **[admin]** Scan for UPS devices |

### Prerequisites & updates

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/prereqs` | Check required package install status |
| `POST` | `/api/prereqs/install-service` | **[admin]** Register and enable the systemd service |
| `GET` | `/api/updates/check` | **[admin]** Check for available apt updates |
| `GET` | `/api/binary-update/check` | **[admin]** Check for a new binary release |

### Replication

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/replication/tasks` | List replication tasks |
| `POST` | `/api/replication/tasks` | **[admin]** Create a task |
| `PUT` | `/api/replication/tasks/{id}` | **[admin]** Update a task |
| `DELETE` | `/api/replication/tasks/{id}` | **[admin]** Delete a task |
| `POST` | `/api/replication/tasks/{id}/run` | **[admin]** Run a task immediately |

### InterLink

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/interlink/peers` | List registered peers |
| `POST` | `/api/interlink/peers` | **[admin]** Register a peer |
| `DELETE` | `/api/interlink/peers/{id}` | **[admin]** Remove a peer |
| `POST` | `/api/interlink/peers/{id}/test` | **[admin]** Test peer connectivity |
| `GET` | `/api/interlink/server` | Get InterLink server settings |
| `PUT` | `/api/interlink/server` | **[admin]** Update InterLink server settings |

---

## WebSocket endpoints

All WebSocket endpoints require an authenticated session.

| Path | Description |
|---|---|
| `GET /ws/prereqs-install` | **[admin]** Stream `apt-get install` output |
| `GET /ws/updates-apply` | **[admin]** Stream `apt-get upgrade` output |
| `GET /ws/binary-update-apply` | **[admin]** Stream in-place binary self-update |
| `GET /ws/terminal` | **[admin]** Interactive PTY terminal |
| `GET /ws/alerts` | Real-time in-portal alert toasts |

---

## Integration API (`/api/v2.0/…`)

Read-only endpoints compatible with the **homepage.dev TrueNAS widget**. Authentication: session cookie or `Authorization: Bearer <api-key>`.

### System

| Method | Path | Returns |
|---|---|---|
| `GET` | `/api/v2.0/system/info` | `{"loadavg":[1m,5m,15m],"uptime_seconds":N}` |
| `GET` | `/api/v2.0/system/version` | Version string, e.g. `"ZFS-NAS-6.3.26"` |

### Pool & Datasets

| Method | Path | Returns |
|---|---|---|
| `GET` | `/api/v2.0/pool` | All pools: `name`, `healthy`, `status`, `size`, `allocated`, `free` |
| `GET` | `/api/v2.0/pool/dataset` | All datasets: `pool`, `name`, `used.parsed`, `available.parsed`, `quota.parsed`, `compression`, `mountpoint` |
| `GET` | `/api/v2.0/pool/snapshottask` | Snapshot policies with schedule and retention |

### Snapshots

| Method | Path | Returns |
|---|---|---|
| `GET` | `/api/v2.0/snapshot` | All snapshots: `id`, `dataset`, `snapshot_name`, `properties.used`, `properties.creation` |

### Disks

| Method | Path | Returns |
|---|---|---|
| `GET` | `/api/v2.0/disk` | All disks: `name`, `serial`, `model`, `size`, `type`, `rotational`, `temperature`, `in_use` |

### Shares

| Method | Path | Returns |
|---|---|---|
| `GET` | `/api/v2.0/sharing/smb` | SMB shares: `id`, `name`, `path`, `ro`, `browsable`, `guestok`, `timemachine` |
| `GET` | `/api/v2.0/sharing/nfs` | NFS exports: `id`, `paths`, `hosts`, `ro`, `maproot_squash` |

### Services

| Method | Path | Returns |
|---|---|---|
| `GET` | `/api/v2.0/service` | `[{"service":"cifs","state":"RUNNING"},{"service":"nfs","state":"STOPPED"}]` |

### Alerts

| Method | Path | Returns |
|---|---|---|
| `GET` | `/api/v2.0/alert/list` | Empty array (no persistent alert log) |
