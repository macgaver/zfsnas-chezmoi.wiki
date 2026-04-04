# Administration

## Settings

Go to **Settings** to configure global portal options:

| Setting | Description |
|---|---|
| **Port** | HTTPS port (default: 8443); requires portal restart to take effect |
| **Storage unit** | `GB` (SI: 1 GB = 1,000,000,000 bytes) or `GiB` (binary: 1 GiB = 1,073,741,824 bytes) |
| **Timezone** | System timezone |

---

## Timezone Management

Change the system timezone from **Settings → Timezone**:

1. Select a new timezone from the dropdown
2. Click **Save**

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
| **File Browser** | chown and chmod operations on files and directories |

### Filtering

The Audit page supports filtering by:
- **User** — show actions by a specific user
- **Action** — filter by action type
- **Date range** — from/to date picker

The log is stored in `config/audit.log` and is never truncated by the portal. Back it up separately if you need long-term retention.

---

## OS Updates

Check for and apply package updates from **Settings → OS Updates**:

1. Click **Check for Updates** — lists available package updates
2. Review the package list
3. Click **Apply Updates** — streams output live while updates install

---

## Binary Self-Update

Update the portal binary in-place from **Settings → Binary Update**:

1. Click **Check for Updates** — queries the GitHub Releases API
2. If a newer version is available, a **Update to vX.Y.Z** button appears
3. Click the button — the portal downloads the new binary and replaces itself on disk
4. The portal restarts automatically

Downgrading to an older version is blocked to prevent accidental configuration regressions.

---

## Web Terminal

The web terminal provides a full shell in the browser (admin only, or standard users with the **Terminal** permission).

Access via the **Terminal** icon in the sidebar.

The terminal runs as the `zfsnas` service user. With hardened sudoers, any `sudo` commands are still limited to the whitelist — the terminal does not grant additional privileges.

---

## Prerequisites

The **Prerequisites** tab checks for and installs required system packages.

### Status checks

| Package | Purpose |
|---|---|
| `zfsutils-linux` | ZFS pool and dataset management |
| `samba` | SMB file sharing |
| `nfs-kernel-server` | NFS exports |
| `smartmontools` | SMART disk health |
| `nvme-cli` | NVMe health and temperature |
| `util-linux` | Disk listing |
| Systemd service | Ensures the portal starts at boot |
| Sudo mode | Shows current sudo configuration |

### Installing packages

Click **Install Missing Packages** to install all missing required packages. Installation progress streams live in the browser.

### Optional features

Optional packages (iSCSI, NUT/UPS, MinIO/S3) are shown as separate items. Click **Enable** next to each feature to install it.

### Registering the systemd service

Click **Register Service** to write and enable the systemd unit. This ensures the portal starts automatically on boot.

---

## Power Menu

The power menu (accessible from the user avatar in the top right) provides:

| Action | Description |
|---|---|
| **Restart Portal** | Restarts the `zfsnas` service |
| **Reboot System** | Reboots the server |
| **Shutdown System** | Shuts down the server |

All power actions are admin-only and written to the audit log.

---

## Certificate Management

Go to **Settings → Certificates** to manage TLS certificates:

| Operation | Description |
|---|---|
| **List** | Show all certificates stored in the portal |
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

> `version: 1` is required. Create the API key in **Settings → API Keys**. See [User Management → API Keys](User-Management#api-keys).

The widget shows pool health, dataset count, and free space.
