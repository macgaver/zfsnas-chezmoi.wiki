# Administration

## Settings

Go to **Settings** to configure global portal options:

| Setting | Description |
|---|---|
| **Port** | HTTPS port (default: 8443); requires portal restart to take effect |
| **Storage unit** | `GB` (SI: 1 GB = 1,000,000,000 bytes) or `GiB` (binary: 1 GiB = 1,073,741,824 bytes) |
| **Timezone** | System timezone; applied via `timedatectl set-timezone` |
| **Read-only API key** | Bearer token for `/api/v2.0/` integration endpoints |

---

## Timezone Management

Change the system timezone from **Settings → Timezone**:

1. The portal calls `GET /api/settings/timezone` to get the current timezone and list of available zones
2. Select a new timezone from the dropdown
3. Click **Save** — the portal calls `sudo timedatectl set-timezone <tz>`

On minimal installs without `timedatectl`, the portal falls back to walking `/usr/share/zoneinfo/` to build the timezone list.

---

## Audit Log

The audit log records every significant action. Access it at **Audit** in the sidebar.

### What is logged

| Category | Events |
|---|---|
| **Authentication** | Login (success/failure with client IP), logout, session revoked |
| **Storage** | Pool create/destroy/import, dataset create/edit/delete, snapshot create/restore/clone/delete |
| **Sharing** | SMB/NFS share create/update/delete, service start/stop |
| **Health** | Pool degraded/recovered, disk problem/recovered |
| **Users** | User create/update/delete, password change, TOTP enable/disable |
| **System** | OS updates applied, binary update, timezone change, reboot, shutdown |
| **Encryption** | Key generate/import/export/delete, pool lock/unlock |

### Log format

`config/audit.log` is JSON Lines format — one JSON object per line:

```json
{"time":"2026-03-15T14:32:01Z","user":"alice","action":"create_snapshot","detail":"tank/data@2026-03-15","ip":"192.168.1.5"}
```

The log is append-only and never truncated by the portal. Back it up separately if you need long-term retention.

### Filtering

The Audit page supports filtering by:
- **User** — show actions by a specific user
- **Action** — filter by action type
- **Date range** — from/to date picker

### API

| Method | Path | Returns |
|---|---|---|
| `GET` | `/api/audit` | Full audit log as JSON array |

---

## OS Updates

Check for and apply `apt` package updates from **Settings → OS Updates**:

1. Click **Check for Updates** — calls `apt-get --simulate upgrade` and parses `Inst` lines to list available updates (kept-back packages are excluded)
2. Review the package list
3. Click **Apply Updates** — streams `apt-get upgrade -y` output live over WebSocket

### WebSocket endpoint

```
GET /ws/updates-apply
```

The browser receives lines of `apt-get upgrade` output until the process completes.

---

## Binary Self-Update

Update the portal binary in-place from **Settings → Binary Update**:

1. Click **Check for Updates** — `GET /api/binary-update/check` queries the GitHub Releases API
2. If a newer version is available, a **Update to vX.Y.Z** button appears
3. Click the button — the portal downloads the new binary over WebSocket and replaces itself on disk
4. The portal restarts the `zfsnas` systemd service

### Semver guard

Downgrading to an older version is blocked (semver comparison). This prevents accidental config format regressions when going back to a version that didn't support a new config field.

### WebSocket endpoint

```
GET /ws/binary-update-apply
```

Streams download progress and status messages.

---

## Web Terminal

The web terminal provides a full PTY shell in the browser (admin only).

- Powered by **xterm.js** on the frontend
- Connected over WebSocket to `/ws/terminal`
- Runs a shell as the `zfsnas` service user
- Sudo commands are limited to the sudoers whitelist

Access via the **Terminal** icon in the sidebar (visible to admin users only).

---

## Prerequisites

The **Prerequisites** tab checks for and installs required system packages.

### Status checks

| Package | Checked how |
|---|---|
| `zfsutils-linux` | `which zpool` |
| `samba` | `which smbd` |
| `nfs-kernel-server` | `which exportfs` |
| `smartmontools` | `which smartctl` |
| `nvme-cli` | `which nvme` |
| `util-linux` | `which lsblk` |
| Systemd service | Check if `zfsnas.service` exists and is enabled |
| Sudo mode | Check process UID and sudoers config |

### Installing packages

Click **Install Missing Packages** to install all missing required packages. Output streams live over WebSocket to `/ws/prereqs-install`.

### Registering the systemd service

Click **Register Service** to write and enable `zfsnas.service`. This ensures the portal starts automatically on boot.

---

## Power Menu

The power menu (accessible from the user avatar in the top right) provides:

| Action | Command |
|---|---|
| **Restart Portal** | `sudo systemctl restart zfsnas` |
| **Reboot System** | `sudo shutdown -r now` |
| **Shutdown System** | `sudo shutdown -h now` |

All power actions are admin-only and written to the audit log.

---

## Certificate Management

Go to **Settings → Certificates** to manage TLS certificates:

| Operation | Description |
|---|---|
| **List** | Show all certificates in `config/certs/` |
| **Upload** | Import a new cert/key pair (PEM format) |
| **Activate** | Switch the active certificate (requires portal restart) |
| **Export** | Download the current certificate |
| **Delete** | Remove a certificate (cannot delete the active cert) |

The self-signed certificate generated on first run is listed as the **built-in** cert and cannot be deleted.

A **restart banner** is shown after activating a new certificate, reminding you to restart the portal to apply it.

### Activating a Let's Encrypt certificate

```bash
# After running certbot or acme.sh, copy the files:
cp /etc/letsencrypt/live/yourdomain.com/fullchain.pem /opt/zfsnas/config/certs/letsencrypt.crt
cp /etc/letsencrypt/live/yourdomain.com/privkey.pem   /opt/zfsnas/config/certs/letsencrypt.key
```

Then use **Settings → Certificates → Activate** to switch to the new cert and restart.

---

## Homepage.dev integration

ZFS NAS Portal implements the **TrueNAS** widget API from [homepage.dev](https://gethomepage.dev/widgets/services/truenas/). Add this to your `services.yaml`:

```yaml
- My NAS:
    href: https://192.168.1.10:8443
    widget:
      type: truenas
      url: https://192.168.1.10:8443
      key: <your-api-key>
      version: 1
      enablePools: true
```

> `version: 1` is required. The WebSocket transport (v2 default) is not implemented.

The widget shows pool health, dataset count, and free space.
