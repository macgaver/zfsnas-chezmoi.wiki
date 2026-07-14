## The one-line installer (recommended)

The fastest and best way to install ZNAS. One command installs ZFS (if needed), creates a dedicated `zfsnas` service account, downloads the latest binary, and registers a systemd service:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/macgaver/zfsnas-chezmoi/main/zfsnas-quickinstall-for-debian.sh)
```

> Run as root or with `sudo`. Supports Debian 13+ and Ubuntu 26.04+.

The installer will:

1. Update `apt` package lists
2. Install `zfsutils-linux` if not present
3. Create the `zfsnas` system user
4. Download the latest binary to `/opt/zfsnas/zfsnas`
5. Write `/etc/systemd/system/zfsnas.service` and enable it
6. Print the URL to open in your browser

When it finishes, open the setup wizard:

```
https://<your-server-ip>:8443/setup
```

Installing into a **Proxmox VM** with disk passthrough? See [Installation — Proxmox VM](Installation-Proxmox-VM) first, then come back to the wizard below.

---

## System requirements

| Requirement | Minimum |
|---|---|
| OS | Debian 13 or later — **recommended**; Ubuntu 26.04 LTS also supported |
| Architecture | x86-64 (amd64) |
| Sudo access | Passwordless `sudo` for ZFS, Samba, NFS, and SMART commands (see [Security](Security) for the hardened whitelist) |
| Go (source builds only) | 1.22 or later |

Required system packages are detected and installed automatically by the **Requisites** page — you don't need to prepare anything:

| Package | Purpose |
|---|---|
| `zfsutils-linux` | `zpool` and `zfs` commands |
| `samba` | SMB file sharing |
| `nfs-kernel-server` | NFS exports |
| `smartmontools` | SMART health data |
| `nvme-cli` | NVMe wearout and temperature |
| `util-linux` | Disk listing |

Optional features (iSCSI, S3, UPS, disk power management, remote VM backups, MergerFS, virtualization) are installed on demand from **Requisites → Optional Features**:

![Requisites — Optional Features](images/requisites.png)

---

## First-run setup wizard

When no admin account exists, the portal redirects all requests to `/setup`. The wizard walks you through four steps:

1. **Prerequisites** — checks for required packages; missing ones can be installed directly from the browser
2. **Systemd service** — registers `zfsnas.service` so the portal starts at boot
3. **ZFS pool** — detect & import an existing pool with one click, or create a new one (choose VDEV type, member disks, compression, ashift)
4. **Admin account** — create the first administrator; choose a strong password

After setup, the portal is available at `https://<your-server-ip>:8443`:

![Login screen](images/login.png)

---

## Alternative install options

### Download a release binary

```bash
curl -Lo zfsnas https://github.com/macgaver/zfsnas-chezmoi/releases/latest/download/zfsnas-chezmoi
chmod +x zfsnas
./zfsnas
```

### Build from source

```bash
# Install Go 1.22+ first (https://go.dev/doc/install)
git clone https://github.com/macgaver/zfsnas-chezmoi.git
cd zfsnas-chezmoi
go build -o zfsnas .
./zfsnas
```

### CLI flags

| Flag | Default | Description |
|---|---|---|
| `--config <path>` | `./config` | Directory for all config JSON files and certificates |
| `--debug` | off | Verbose request/response logging |

---

## Configuration files

All configuration lives in `./config/` (or the path set by `--config`). Every file is plain JSON (except `audit.log`) — inspect and back them up with any text editor or `cp`.

```
config/
├── config.json              # Port, global settings
├── users.json               # Portal user accounts
├── shares.json              # SMB share definitions
├── nfs-shares.json          # NFS export definitions
├── alerts.json              # Alert target configurations
├── snapshot-schedules.json  # Automated snapshot policies
├── audit.log                # Append-only, one JSON line per event
├── certs/                   # TLS certificate + key
└── keys/                    # ZFS encryption key files
```

---

## Systemd service

The auto-generated unit (`/etc/systemd/system/zfsnas.service`):

```ini
[Unit]
Description=ZNAS
After=network.target zfs.target

[Service]
User=zfsnas
WorkingDirectory=/opt/zfsnas
ExecStart=/opt/zfsnas/zfsnas
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Common commands:

```bash
sudo systemctl restart zfsnas
sudo systemctl status zfsnas
sudo journalctl -u zfsnas -f
```

---

## Upgrading

### In-portal (recommended)

Go to **Platform → ZNAS Instant Update** and click **Check for Releases**. If a newer release is available you can apply it in place — the portal downloads the new binary, replaces itself, and restarts the service. See [Platform & Updates](Platform-and-Updates).

### Manual

```bash
sudo systemctl stop zfsnas
sudo curl -Lo /opt/zfsnas/zfsnas https://github.com/macgaver/zfsnas-chezmoi/releases/latest/download/zfsnas-chezmoi
sudo chmod +x /opt/zfsnas/zfsnas
sudo systemctl start zfsnas
```

Downgrading to an older version is blocked by the in-portal updater to prevent accidental configuration regressions.
