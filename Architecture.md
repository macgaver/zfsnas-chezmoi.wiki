# Architecture

## Overview

ZFS NAS Portal is a single-process Go application. The entire product — backend HTTP server, REST API, WebSocket endpoints, and the web SPA — runs inside one OS process. There is no separate web server, no database daemon, and no message queue.

```
┌─────────────────────────────────────────────────────────┐
│                    zfsnas (binary)                       │
│                                                          │
│  ┌─────────────┐   ┌──────────────────────────────────┐ │
│  │  main.go    │   │       gorilla/mux router          │ │
│  │             │   │  /api/*   WebSocket   /static/*   │ │
│  │  Goroutines │   └──────────────────────────────────┘ │
│  │  • SMART    │                                         │
│  │  • Health   │   ┌──────────────────────────────────┐ │
│  │  • Metrics  │   │   handlers/  (one file/feature)  │ │
│  │  • Capacity │   │  pools  datasets  smb  nfs  auth  │ │
│  │  • Scheduler│   │  disks  alerts  users  minio  ...  │ │
│  │  • Sessions │   └──────────────────────────────────┘ │
│  │  • UPS watcher  │                                     │
│  └─────────────┘   ┌──────────────────────────────────┐ │
│                    │   system/  (OS interaction)       │ │
│                    │  zfs.go  smb.go  nfs.go  disks.go │ │
│                    │  minio.go  ups.go  iscsi.go  ...  │ │
│                    └──────────────────────────────────┘ │
│                                                          │
│  ┌───────────────────────────────────────────────────┐  │
│  │            internal/  (pure Go packages)          │  │
│  │  config  session  audit  alerts  scheduler        │  │
│  │  rrd  capacityrrd  totp  keystore  certgen  ...   │  │
│  └───────────────────────────────────────────────────┘  │
│                                                          │
│  ┌───────────────────────────────────────────────────┐  │
│  │   static/ (embedded via //go:embed)               │  │
│  │   index.html  login.html  setup.html  style.css   │  │
│  │   vendor/ (xterm.js, Chart.js, qrcode-generator)  │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## Go module and dependencies

**Module:** `zfsnas`

| Dependency | Version | Purpose |
|---|---|---|
| `github.com/gorilla/mux` | 1.8.1 | HTTP routing with path variables and method matching |
| `github.com/gorilla/websocket` | 1.5.1 | WebSocket upgrade for terminal, metrics, and install streaming |
| `golang.org/x/crypto` | 0.23.0 | bcrypt password hashing, TLS primitives |
| `github.com/creack/pty` | 1.1.24 | PTY allocation for the web terminal |

No ORM, no SQL driver, no Redis client, no gRPC, no external messaging library. All business logic is standard library + the four packages above.

---

## Source layout

```
zfsnas-chezmoi/
├── main.go                       # Entry point: TLS server, goroutines, signal handling
├── go.mod / go.sum
├── handlers/
│   ├── router.go                 # All routes registered here
│   ├── middleware.go             # Auth, CORS, security headers, rate limiting
│   ├── helpers.go                # jsonOK, jsonErr, clientIP, etc.
│   ├── auth.go                   # Login, logout, session, TOTP login
│   ├── users.go                  # User CRUD, TOTP enable/disable
│   ├── pools.go                  # Pool CRUD, import, grow, destroy, upgrade
│   ├── datasets.go               # Dataset CRUD
│   ├── snapshots.go              # Snapshot create/restore/clone/delete
│   ├── schedules.go              # Snapshot schedule CRUD
│   ├── disks.go                  # Physical disk listing, SMART data
│   ├── smb.go                    # SMB share CRUD, service control, global config
│   ├── nfs.go                    # NFS export CRUD, service control
│   ├── zvol.go                   # ZVol create/edit/delete
│   ├── iscsi.go                  # iSCSI target management
│   ├── minio.go                  # S3/MinIO install, config, users, buckets
│   ├── ups.go                    # UPS status, config, shutdown policy
│   ├── encryption.go             # Key load/unload, key management
│   ├── alerts.go                 # Alert config CRUD, test endpoints
│   ├── capacity.go               # Capacity RRD series and data
│   ├── dashboard.go              # 24 h metrics RRD
│   ├── replication.go            # Remote and local replication tasks
│   ├── interlink.go              # InterLink peer management
│   ├── push_interlink.go         # InterLink push replication
│   ├── settings.go               # App settings, timezone, API keys
│   ├── certs.go                  # TLS certificate management
│   ├── binary_update.go          # Self-update check and apply
│   ├── updates.go                # OS apt updates
│   ├── prereqs.go                # Prerequisite checks and install
│   ├── terminal.go               # PTY WebSocket handler
│   ├── sysinfo.go                # Live disk I/O, hardware info
│   ├── version.go                # Version and server IP
│   ├── global_perf.go            # Cross-pool aggregate performance
│   ├── pool_perf.go              # Per-pool performance
│   ├── scrub.go                  # Scrub start/stop/status/schedule
│   ├── power.go                  # Reboot and shutdown
│   ├── folder_usage.go           # Folder TreeMap (du scanner)
│   └── homepage.go               # homepage.dev TrueNAS widget compat
├── internal/
│   ├── config/config.go          # AppConfig struct, JSON load/save, user CRUD
│   ├── session/                  # In-memory session store
│   ├── audit/                    # Append-only JSON Lines audit log
│   ├── alerts/                   # Multi-target alert dispatcher (SMTP, ntfy, etc.)
│   │   └── ws_hub.go             # In-portal WebSocket alert hub
│   ├── scheduler/                # Cron-like snapshot scheduler goroutine
│   ├── rrd/                      # 24 h ring buffer for system metrics (9 series)
│   ├── capacityrrd/              # 3-tier ring buffer for capacity metrics
│   ├── totp/                     # RFC 6238 TOTP (no external library)
│   ├── keystore/                 # ZFS encryption key file CRUD
│   ├── certgen/                  # Self-signed TLS cert generation and import
│   ├── version/                  # Version constant and GitHub release check
│   ├── updater/                  # In-place binary self-update
│   ├── interlink/                # InterLink peer protocol
│   ├── pushinterlink/            # InterLink push transport
│   └── secret/                   # Secure random token generation
├── system/
│   ├── zfs.go                    # All zpool/zfs command wrappers
│   ├── smb.go                    # smb.conf writer, smbpasswd, service control
│   ├── nfs.go                    # /etc/exports writer, exportfs, service control
│   ├── disks.go                  # lsblk, smartctl, nvme smart-log wrappers
│   ├── sysinfo.go                # /proc/diskstats poller, network interfaces
│   ├── minio.go                  # MinIO/mc install, service, IAM, bucket ops
│   ├── iscsi.go                  # targetcli-fb wrappers, iSCSI config apply
│   ├── ups.go                    # nut-scanner, upsc, NUT config writer
│   ├── ups_rrd_collector.go      # UPS metrics RRD poller
│   ├── arc.go                    # /proc/spl/kstat/zfs/arcstats reader, ARC tuning
│   ├── prereqs.go                # apt-get package checks and installs
│   ├── capacity_collector.go     # Per-pool/dataset capacity poller
│   ├── metrics_collector.go      # CPU/RAM/net/disk metrics poller
│   ├── pool_perf_collector.go    # Per-pool I/O stats collector
│   ├── global_perf_collector.go  # Aggregate I/O stats collector
│   ├── replication.go            # zfs send/recv wrappers (SSH remote replication)
│   ├── local_replication.go      # Local zfs send | zfs recv pipeline
│   ├── interlink.go              # InterLink system-level ops
│   ├── push_interlink.go         # InterLink push transport
│   ├── timezone.go               # timedatectl / /usr/share/zoneinfo fallback
│   ├── folder_scan.go            # du-based folder size scanner
│   ├── power.go                  # shutdown/reboot wrappers
│   └── debug.go                  # Debug helpers
└── static/
    ├── index.html                # SPA root (~980 KB, 100% client-side routing)
    ├── login.html                # Pre-auth login page
    ├── setup.html                # First-run setup wizard
    ├── style.css                 # CSS custom properties, dark/light themes
    └── vendor/
        ├── xterm/                # xterm.js terminal emulator
        ├── chart/                # Chart.js 4 for metrics and capacity charts
        └── qrcode/               # qrcode-generator for 2FA setup QR codes
```

---

## HTTP server

`main.go` starts a single `net/http` HTTPS server:

- **Port:** 8443 (configurable via `config.json`)
- **TLS:** auto-generated self-signed cert in `config/certs/`; replace with a CA-signed cert by placing `server.crt` and `server.key` in the same directory
- **Write timeout:** 300 seconds (for streaming operations like binary update)
- **Middleware stack (applied to every route):**
  1. `SecurityHeaders` — sets `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`, `Referrer-Policy`, `Permissions-Policy`
  2. `EnforceOrigin` — rejects cross-origin requests on mutating methods
  3. `RequireAuth` — validates `zfsnas_session` cookie or `Authorization: Bearer` API key
  4. `RequireAdmin` — additionally checks that the session role is `admin`

---

## Background goroutines

`main.go` starts the following goroutines at startup:

| Goroutine | File | Interval | Purpose |
|---|---|---|---|
| SMART disk refresh | `system/disks.go` | 5 min | Re-reads disk SMART data and caches it |
| Health event poller | `system/zfs.go` | 30 s | Detects pool/disk state changes; writes audit entries; fires alerts |
| Metrics collector | `system/metrics_collector.go` | 5 min | Samples CPU, RAM, network, disk I/O into the 24 h RRD |
| Disk I/O poller | `system/sysinfo.go` | 3 s | Reads `/proc/diskstats` for live top-bar sparklines |
| Capacity collector | `system/capacity_collector.go` | 5 min | Samples per-pool and per-dataset capacity into the capacity RRD |
| Snapshot scheduler | `internal/scheduler/` | 1 min tick | Fires snapshot policies (hourly/daily/weekly/monthly) |
| Session cleanup | `internal/session/` | 15 min | Removes expired sessions from the in-memory store |
| UPS shutdown watcher | `system/ups.go` | 10 s | Monitors battery level and triggers system shutdown if thresholds are breached |
| Pool I/O collector | `system/pool_perf_collector.go` | configurable | Per-pool I/O performance stats |
| Global I/O collector | `system/global_perf_collector.go` | configurable | Aggregate cross-pool I/O stats |
| UPS RRD collector | `system/ups_rrd_collector.go` | 5 min | Samples UPS battery metrics into its own RRD |

---

## Frontend (SPA)

The frontend is a single-page application in `static/index.html`. It uses:

- **Alpine.js** (loaded from vendor) — lightweight reactive framework, no build step
- **Chart.js 4** (loaded from vendor) — all metrics and capacity charts
- **xterm.js** (loaded from vendor) — web terminal
- **qrcode-generator** (loaded from vendor) — 2FA QR code rendering
- **Custom CSS** in `static/style.css` — dark/light themes via CSS custom properties

All navigation, tab switching, and modal display happens client-side. The server only serves `index.html` once; subsequent actions are REST API calls or WebSocket connections.

In **dev mode** (`--dev`), `static/` files are read from disk on every request so you can edit CSS or JS without rebuilding the binary.

---

## Data model

### AppConfig (`internal/config/config.go`)

The top-level config struct serialized to `config/config.json`, `config/users.json`, `config/shares.json`, and other files in the `config/` directory:

```
AppConfig
├── Port          int
├── FirstRun      bool
├── StorageUnit   string     ("GB" | "GiB")
├── ReadOnlyKey   string     (bearer token for /api/v2.0/ endpoints)
├── Users         []User
│   ├── ID, Username, PasswordHash
│   ├── Role       ("admin" | "read-only" | "smb-only")
│   ├── Email
│   ├── TOTPSecret, TOTPEnabled
│   ├── SMBHomeFolder bool
│   └── Preferences  UserPreferences
│       ├── SelectedPool, SelectedTopBarPool
│       └── SidebarOpen bool
├── Shares        []SMBShare
│   ├── Name, Path, Comment
│   ├── GuestOK, TimeMachine, Browsable, RecycleBin
│   └── ValidUsers []SMBUserAccess {Username, ReadOnly}
├── NFSShares     []NFSShare
├── SnapshotSchedules []SnapshotSchedule
├── Alerts        AlertConfig
│   ├── EmailTarget, NtfyTarget, GotifyTarget
│   ├── PushoverTarget, SyslogTarget, WebSocketTarget
│   └── each target: Enabled, params, EventConfig
├── MinIO         MinIOConfig
│   ├── Enabled, Dataset, APIPort, ConsolePort
│   ├── RootUser, Region, SiteName, ServerURL
│   └── TLSEnabled bool
├── ISCSI         ISCSIConfig
├── UPS           UPSConfig
│   ├── Enabled, Driver, Port, UPSName
│   └── ShutdownPolicy UPSShutdownPolicy
│       ├── BatteryPct, RuntimeSec thresholds
│       └── GracePeriodSec int
└── ActiveCertName string
```

---

## Authentication and session model

1. `POST /api/auth/login` — validates username + password hash (bcrypt); if TOTP is enabled, returns a short-lived half-auth token and expects `POST /api/auth/totp`
2. A `zfsnas_session` HttpOnly Secure cookie is set; the session store maps the token to `{username, role, created}`
3. Every protected route passes through `RequireAuth`, which looks up the cookie value in the in-memory session map
4. `Authorization: Bearer <key>` is accepted on all `/api/v2.0/` routes as an alternative to the cookie

Sessions expire after inactivity; the background cleanup goroutine removes stale entries every 15 minutes.
