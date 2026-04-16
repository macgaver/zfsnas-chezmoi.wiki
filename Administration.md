# Administration

## Themes

The portal ships with multiple visual themes. Select one via the **theme icon** (sun/moon) in the top-right corner of the portal.

| Theme | Description |
|---|---|
| **Dark** | Default dark interface |
| **Light** | Clean light interface |
| **Auto** | Follows the browser's light/dark preference |
| **Tron** | Cyan glow on dark — inspired by the 1982 film |
| **Tron Legacy** | Brighter cyan, deeper blacks — inspired by the 2010 film |
| **Matrix** | Green-on-black terminal aesthetic |
| **Matrix Reload** | Brighter matrix green variant |
| **Purple** | Purple accent on dark |
| **Ghost in the Shell** | Magenta/violet on deep dark |
| **Dusk** | Warm amber on dark |
| **Dawn** | Warm golden light theme |

Your theme choice is saved in the browser and restored on next load.

---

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

Update the portal binary in-place from **Platform → ZFSNAS Instant Update**:

1. Click **↻ Check for Releases** — queries the server-side version cache (hits GitHub only when the cache has expired)
2. If a newer version is available, an **Update to vX.Y.Z** button appears
3. Click the button — the portal downloads the new binary, verifies its signature, replaces itself on disk, and restarts automatically

Downgrading to an older version is blocked to prevent accidental configuration regressions.

### Version check interval

Click the **⚙** gear icon on the "ZFSNAS Instant Update" card title to configure:

| Setting | Description |
|---|---|
| **Check interval** | How often the portal checks for new releases (Daily, Weekly, Monthly, Manual Only) |
| **Update Train** | Currently always "Stable Releases" |
| **Auto-Update** | When enabled, the portal automatically installs new versions at the specified time of day — subject to the check interval (e.g. with "Weekly" selected, the nightly auto-update runs only once per week) |

### Release Notes Viewer

Click **≡ Releases Details** on the Platform page to open the Release Notes viewer — a scrollable list of all GitHub release notes fetched from the API.

---

---

## Web Terminal

The web terminal provides a full shell in the browser (admin only, or standard users with the **Terminal** permission).

Access via the **Terminal** icon in the sidebar.

The terminal runs as the `zfsnas` service user. With hardened sudoers, any `sudo` commands are still limited to the whitelist — the terminal does not grant additional privileges.

### Resizable panels

Both the Terminal and Activity Log panels can be resized by dragging the **handle bar** at the top edge of each panel. Your preferred height is saved in the browser and restored on next load.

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
