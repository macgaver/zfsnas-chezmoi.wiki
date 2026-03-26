# Installation

## System Requirements

| Requirement | Minimum |
|---|---|
| OS | Debian 13 (Bookworm) or later — **recommended**; Ubuntu 26.04 LTS also supported |
| Architecture | x86-64 (amd64) |
| Go (source builds only) | 1.22 or later |
| Sudo access | Passwordless `sudo` required for ZFS, Samba, NFS, and SMART commands |

### Required system packages

The portal detects and installs these automatically via the **Prerequisites** tab:

| Package | Purpose |
|---|---|
| `zfsutils-linux` | `zpool` and `zfs` commands |
| `samba` | SMB file sharing |
| `nfs-kernel-server` | NFS exports |
| `smartmontools` | SMART health data (SAS/SATA via `smartctl`) |
| `nvme-cli` | NVMe wearout and temperature (via `nvme smart-log`) |
| `util-linux` | Disk listing via `lsblk` |
| `sudo` | Privileged ZFS, Samba, NFS, and SMART commands |

Optional packages (installed on demand from the Prerequisites tab):

| Package | Purpose |
|---|---|
| `targetcli-fb` | iSCSI target management |
| `nut` / `nut-client` / `nut-server` | UPS management via Network UPS Tools |
| `minio` + `mc` | S3 object server (downloaded from dl.min.io) |

---

## Option A — Quick installer (recommended)

One command installs ZFS (if needed), creates a dedicated `zfsnas` service account, downloads the latest binary, and registers a systemd service:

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

After the installer completes:

```
https://<your-server-ip>:8443/setup
```

---

## Option B — Build from source

```bash
# 1. Install Go 1.22+
# (see https://go.dev/doc/install)

# 2. Clone the repository
git clone https://github.com/macgaver/zfsnas-chezmoi.git
cd zfsnas-chezmoi

# 3. Build (all static assets are embedded at compile time)
go build -o zfsnas .

# 4. Run
./zfsnas
```

The binary is self-contained: it embeds `static/index.html`, `static/login.html`, `static/setup.html`, `static/style.css`, and all vendor JS (xterm.js, Chart.js, qrcode-generator).

In **development mode**, static files are served from disk so you can edit the frontend without rebuilding:

```bash
./zfsnas --dev
```

---

## Option C — Download a release binary

```bash
curl -Lo zfsnas https://github.com/macgaver/zfsnas-chezmoi/releases/latest/download/zfsnas-chezmoi
chmod +x zfsnas
./zfsnas
```

---

## CLI flags

| Flag | Default | Description |
|---|---|---|
| `--config <path>` | `./config` | Directory where all config JSON files and certs are stored |
| `--dev` | off | Serve static files from disk instead of the embedded filesystem |
| `--debug` | off | Enable verbose request/response logging |

---

## First-run setup wizard

When no admin account exists the portal redirects all requests to `/setup`. The wizard walks you through four steps:

### Step 1 — Prerequisites

The wizard checks for required packages. Missing packages can be installed directly from the browser. Installation progress streams live over WebSocket.

### Step 2 — Systemd service

Optionally register `zfsnas.service` so the portal starts at boot. The portal writes the unit file and calls `systemctl enable zfsnas`.

### Step 3 — ZFS pool

- **Detect existing pools** — the wizard scans for importable pools and lets you import one with a single click.
- **Create a new pool** — choose a VDEV type (Stripe / Mirror / RAIDZ1 / RAIDZ2), select disks, and optionally configure compression, dedup, and ashift.

### Step 4 — Admin account

Create the first administrator account. Choose a strong password — this account has full control over the system.

After setup the portal is available at:

```
https://<your-server-ip>:8443
```

---

## Configuration files

All config lives in `./config/` (or the path set by `--config`):

```
config/
├── config.json              # Port, first-run flag, global settings
├── users.json               # Portal user accounts
├── shares.json              # SMB share definitions
├── nfs-shares.json          # NFS export definitions
├── alerts.json              # Alert target configurations
├── snapshot-schedules.json  # Automated snapshot policies
├── s3-buckets.json          # S3 bucket definitions (MinIO)
├── iscsi.json               # iSCSI target configuration
├── audit.log                # Append-only, one JSON line per event
├── metrics.rrd.json         # 24 h system metrics ring buffer
├── capacity.rrd.json        # Long-term capacity ring buffer
├── certs/
│   ├── server.crt           # TLS certificate (auto-generated or imported)
│   └── server.key           # TLS private key
└── keys/
    └── *.key                # ZFS encryption key files
```

All files are plain JSON (except `audit.log` which is JSON Lines). You can inspect and back them up with any text editor or `cp`.

---

## Systemd service

The auto-generated unit file (`/etc/systemd/system/zfsnas.service`) looks like:

```ini
[Unit]
Description=ZFS NAS Portal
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

Common service commands:

```bash
sudo systemctl start zfsnas
sudo systemctl stop zfsnas
sudo systemctl restart zfsnas
sudo systemctl status zfsnas
sudo journalctl -u zfsnas -f
```

The **Restart Portal** option in the portal's power menu calls `sudo systemctl restart zfsnas` directly.

---

## Upgrading

### In-portal binary update

Go to **Settings → Binary Update**, click **Check for Updates**. If a newer release is available you can apply it in-place — the portal downloads the new binary over WebSocket, replaces itself on disk, and restarts the service.

### Manual upgrade

```bash
sudo systemctl stop zfsnas
sudo curl -Lo /opt/zfsnas/zfsnas https://github.com/macgaver/zfsnas-chezmoi/releases/latest/download/zfsnas-chezmoi
sudo chmod +x /opt/zfsnas/zfsnas
sudo systemctl start zfsnas
```

Downgrading to an older version is blocked by the in-portal updater (semver comparison) to prevent accidental config format regressions.
