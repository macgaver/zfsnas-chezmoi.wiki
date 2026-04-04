# Security

## Sudo access model

ZFS NAS Portal requires `sudo` privileges because most ZFS, Samba, NFS, SMART, and system operations must run as root. Three configurations are supported:

| Mode | How it works | Recommended? |
|---|---|---|
| **Running as root** | Process UID is 0; no sudo needed | No — high blast radius |
| **NOPASSWD: ALL** | Blanket root delegation | Acceptable for home/lab use |
| **Hardened sudoers** | Whitelist of specific commands only | Yes — for any production deployment |

The **Prerequisites** tab shows which mode is currently active.

---

## Hardened sudoers configuration

### Step 1 — Create a dedicated service account

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin zfsnas
sudo mkdir -p /opt/zfsnas
sudo chown zfsnas:zfsnas /opt/zfsnas
sudo cp zfsnas /opt/zfsnas/
```

### Step 2 — Add the sudoers entry

Run `sudo visudo -f /etc/sudoers.d/zfsnas` and add the whitelist. The full whitelist is maintained in [SECURITY.md](https://github.com/macgaver/zfsnas-chezmoi/blob/main/SECURITY.md) in the repository.

The whitelist is divided into named aliases:

| Alias | Commands | Introduced |
|---|---|---|
| `ZFSNAS_ZFS` | `zpool`/`zfs` — pool and dataset operations, snapshots, encryption keys, replication, delegation | v1.0.0+ |
| `ZFSNAS_SMB` | Samba service control, user provisioning, `tee /etc/samba/smb.conf`, `smbstatus -S` | v1.0.0+ |
| `ZFSNAS_NFS` | `exportfs -ra`, NFS service control, `tee /etc/exports` | v2.0.0+ |
| `ZFSNAS_SMART` | `smartctl`, `nvme smart-log` — disk health data | v1.0.0+ |
| `ZFSNAS_DISK` | `wipefs`, `sgdisk`, `dd`, `partprobe`, `udevadm settle`, `blkid` — disk wipe before pool creation | v1.0.0+ |
| `ZFSNAS_ISCSI` | `targetcli`, iSCSI service control | v6.1.0+ |
| `ZFSNAS_MINIO` | MinIO/mc binary download, system account setup, service control | v6.3.20+ |
| `ZFSNAS_UPS` | NUT service control, config file writes, `nut-scanner`, NUT uninstall | v6.3.22+ |
| `ZFSNAS_SCAN` | `du -b -d 6 *` — Folder TreeMap usage scan | v6.0.0+ |
| `ZFSNAS_FILES` | `find`, `chown`, `chmod`, `mkdir -p`, `rmdir` — all scoped to ZFS mount paths (e.g. `/mnt/*`) | v6.4.3+ |
| `ZFSNAS_SYSTEM` | `timedatectl`, `shutdown`, `modprobe zfs`, portal restart, ARC sysfs writes | v1.0.0+ |
| `ZFSNAS_APT` | `apt-get update/install/upgrade/remove`, systemd service unit setup | v1.0.0+ |
| `ZFSNAS_SECURITY` | `tee /etc/sudoers.d/zfsnas`, `cat /etc/sudoers.d/zfsnas` — Sudoers Hardening self-management | v6.3.31+ |

### Step 3 — Update the systemd service

```ini
[Service]
User=zfsnas
WorkingDirectory=/opt/zfsnas
ExecStart=/opt/zfsnas/zfsnas
```

---

## Sudoers Hardening (in-portal management)

Once the hardened sudoers entry is in place, the portal can manage its own sudoers file from the **Prerequisites** tab:

- **Review** — shows a diff between the installed sudoers file and what the current version of the portal requires. New commands added in a portal update are highlighted.
- **Apply** — writes the updated sudoers file. You can approve or suppress individual changes.
- **Convert to sudo-all** — replaces the hardened entry with a simple `NOPASSWD: ALL` for troubleshooting.

---

## TLS / HTTPS

- The portal is **HTTPS-only** — there is no HTTP fallback or redirect
- A self-signed certificate is generated on first run
- To use a CA-signed certificate, go to **Settings → Certificate Management** to import and activate it without manual file copying

### Replacing the certificate manually

```bash
cp your-cert.pem /opt/zfsnas/config/certs/server.crt
cp your-key.pem  /opt/zfsnas/config/certs/server.key
sudo systemctl restart zfsnas
```

---

## Authentication

### Session cookies

- Cookies are `HttpOnly` (not accessible to JavaScript) and `Secure` (HTTPS only)
- Sessions expire after inactivity
- Failed login attempts are rate-limited per IP address
- All login attempts are written to the audit log with the client IP

### User roles

| Role | What they can do |
|---|---|
| `admin` | Everything — create/delete pools, datasets, users, shares; use the web terminal |
| `standard` | Configurable subset of admin actions controlled by 11 individual permission flags |
| `read-only` | View all data; no mutations; no terminal |
| `smb-only` | Samba authentication only; cannot access the portal web UI |

---

## Web terminal security

The web terminal runs a shell as the `zfsnas` service user. With the hardened sudoers entry, any `sudo` command typed in the terminal is limited to the whitelist — the terminal does not grant additional privileges beyond what the service account already has.

Access to the terminal can be restricted per-user using the **Terminal** permission flag on standard-role users.

---

## Security headers

Every response includes these headers:

| Header | Value |
|---|---|
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` |
| `X-XSS-Protection` | `1; mode=block` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | Restricts geolocation, camera, microphone |

Cross-origin requests on mutating methods (POST, PUT, DELETE, PATCH) are rejected — the `Origin` header must match the request host.

---

## Reporting vulnerabilities

Open a [GitHub issue](https://github.com/macgaver/zfsnas-chezmoi/issues) or contact the maintainer directly via GitHub.
