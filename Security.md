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
| `ZFSNAS_ZFS` | `zpool`/`zfs` create, import, status, scrub, offline/online, clear, replace, send, recv, load-key, unload-key, allow | v1.0.0+ |
| `ZFSNAS_SMB` | `systemctl` smbd/nmbd, `useradd`, `smbpasswd`, `chmod 777`, `tee /etc/samba/smb.conf`, `smbstatus -S` | v1.0.0+ |
| `ZFSNAS_NFS` | `exportfs -ra`, `systemctl` nfs-server, `tee /etc/exports` | v2.0.0+ |
| `ZFSNAS_SMART` | `smartctl -j -a`, `smartctl -j -i`, `nvme smart-log -o json` | v1.0.0+ |
| `ZFSNAS_DISK` | `wipefs -a`, `sgdisk`, `dd if=/dev/zero`, `partprobe`, `udevadm settle`, `blkid` | v1.0.0+ |
| `ZFSNAS_ISCSI` | `targetcli`, `systemctl` rtslib-fb-targetctl/targetclid/tgt | v6.1.0+ |
| `ZFSNAS_MINIO` | `wget` (minio/mc binaries), `useradd` minio-user, `mkdir`, `chown`, `chmod`, service control | v6.3.20+ |
| `ZFSNAS_UPS` | `apt-get purge` nut, `systemctl` nut-server/nut-client, `nut-scanner`, NUT config file writes | v6.3.22+ |
| `ZFSNAS_SCAN` | `du -b -d 6 *` (Folder TreeMap) | v6.0.0+ |
| `ZFSNAS_SYSTEM` | `timedatectl`, `shutdown`, `reboot`, `modprobe zfs`, `systemctl restart zfsnas`, ARC sysfs tee | v1.0.0+ |
| `ZFSNAS_APT` | `apt-get update/install/upgrade`, service unit file tee, `systemctl daemon-reload/enable` | v1.0.0+ |

### Step 3 — Update the systemd service

```ini
[Service]
User=zfsnas
WorkingDirectory=/opt/zfsnas
ExecStart=/opt/zfsnas/zfsnas
```

---

## TLS / HTTPS

- The portal is **HTTPS-only** — there is no HTTP fallback or redirect
- A self-signed certificate is generated on first run at `config/certs/server.crt` + `config/certs/server.key`
- To use a CA-signed certificate, replace those two files and restart the portal
- Certificate management (import, list, activate, restart) is available via **Settings → Certificates** (`handlers/certs.go`)

### Replacing the certificate

```bash
# Copy your certificate and key
cp your-cert.pem /opt/zfsnas/config/certs/server.crt
cp your-key.pem  /opt/zfsnas/config/certs/server.key
sudo systemctl restart zfsnas
```

Or use the in-portal **Settings → Certificate Management** UI to upload and activate a new certificate without manual file copying.

---

## Authentication

### Session cookies

- `HttpOnly` — not accessible to JavaScript
- `Secure` — only sent over HTTPS
- Session tokens are cryptographically random (from `internal/secret/`)
- Sessions expire after inactivity; cleanup goroutine runs every 15 minutes

### Three user roles

| Role | What they can do |
|---|---|
| `admin` | Everything — create/delete pools, datasets, users, shares; use the web terminal |
| `read-only` | View all data; no mutations; no terminal |
| `smb-only` | Samba authentication only; cannot access the portal web UI |

### Rate limiting

Login attempts are rate-limited per IP address to slow down brute-force attacks.

### Audit logging

Every login attempt (success and failure) is written to `config/audit.log` with:
- Timestamp
- Username
- Client IP (from `X-Forwarded-For`, `X-Real-IP`, or `RemoteAddr`)
- Action (`login_success` or `login_failed`)

---

## Web terminal security

The web terminal (`/ws/terminal`) runs a shell as the `zfsnas` service user. With the hardened sudoers entry, any `sudo` command typed in the terminal is still limited to the whitelist — the terminal does not grant additional privileges beyond what the service account already has.

To disable the terminal entirely, you can remove the `/ws/terminal` route from `handlers/router.go` and rebuild.

---

## Security headers

The `SecurityHeaders` middleware applies these headers to every response:

| Header | Value |
|---|---|
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` |
| `X-XSS-Protection` | `1; mode=block` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | Restricts geolocation, camera, microphone |

### Cross-origin protection

The `EnforceOrigin` middleware rejects cross-origin requests on mutating methods (POST, PUT, DELETE, PATCH). The `Origin` header must match the request host.

---

## Notes on specific sudo entries

| Entry | Why it's needed |
|---|---|
| `chmod 777 *` | Applied to newly created SMB share paths. Tighten to `/usr/bin/chmod 777 /data/*` if all shares live under `/data` |
| `dd if=/dev/zero *` | Wipes disk before pool creation; destructive by design |
| `tee /etc/samba/smb.conf` | Write-only; only the specific path is allowed (no wildcard) |
| `zfs allow *` | Required for InterLink push and scheduled replication delegation |
| `zfs load-key *` | Required for ZFS native encryption auto-mount at startup |
| `targetcli` | Full command allowed because targetcli takes a script via stdin |
| `wget -q -O /usr/local/bin/minio *` | Downloads MinIO binary; destination path is fixed |
| `env DEBIAN_FRONTEND=... apt-get purge ...` | NUT uninstall; `env` wrapper is required to suppress interactive prompts |

---

## Reporting vulnerabilities

Open a [GitHub issue](https://github.com/macgaver/zfsnas-chezmoi/issues) or contact the maintainer directly via GitHub.
