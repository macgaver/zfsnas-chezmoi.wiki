# Monitoring and Alerts

## System Dashboard

The Dashboard shows 24-hour time-series charts for all key system metrics. Data is sampled every 5 minutes and stored in a 288-slot ring buffer (`config/metrics.rrd.json`).

### Charts

| Chart | Series | Source |
|---|---|---|
| CPU | Usage % | `/proc/stat` |
| Memory | App % (used - cached) + Cache % (page cache) — stacked | `/proc/meminfo` |
| Network | RX bytes/s and TX bytes/s per interface | `/proc/net/dev` |
| Disk I/O | Read bytes/s, Write bytes/s, Busy % | `/proc/diskstats` |

### Stat cards

The top of the Dashboard shows four quick-glance cards:
- **Pool health** (ONLINE / DEGRADED / …)
- **Dataset count**
- **Active shares** (SMB + NFS)
- **Portal users**

### Live sparklines (top bar)

The top bar shows live Read/Write/Busy sparklines updated every 3 seconds from `GET /api/sysinfo/diskio`. These reflect the aggregate I/O across all pool member disks.

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/dashboard/metrics` | 24 h RRD time-series (CPU, RAM, net, disk I/O) |
| `GET` | `/api/sysinfo/diskio` | Live disk I/O snapshot |
| `GET` | `/api/sysinfo/hardware` | CPU core count and total RAM |

---

## Physical Disk Monitoring

The **Disks** tab lists all non-system disks with health data:

| Column | Source |
|---|---|
| Vendor / Model / Serial | `lsblk` + `smartctl -j -i` |
| Type | SSD / HDD / NVMe (from `lsblk` rotational flag) |
| Temperature | `smartctl` attribute 190/194 (SATA) or `nvme smart-log` (NVMe) |
| SMART wearout % | Remaining life percentage |
| In pool | Which pool(s) the disk belongs to |
| Health color | Green (healthy) / Yellow (warning) / Red (failing) |

A background goroutine refreshes all disk SMART data every 5 minutes. Click **Refresh** for an immediate re-read.

### Health color thresholds

| Color | Condition |
|---|---|
| Green | Wearout > 20% and no SMART errors |
| Yellow | Wearout 10–20% or reallocated sector count > 0 |
| Red | Wearout < 10% or SMART self-test failed |

---

## Pool Health Monitoring

A background health poller (`LogPoolHealthEvents`) runs every 30 seconds and monitors all pools:

- Detects transitions: `ONLINE → DEGRADED`, `DEGRADED → ONLINE`, disk `ONLINE → FAULTED`, etc.
- Writes audit log entries for each transition (`ActionPoolProblem`, `ActionPoolRecovered`, `ActionDiskProblem`, `ActionDiskRecovered`)
- Fires alerts to all configured targets when thresholds are breached
- SMTP deduplication is per-pool: only one alert is sent per pool per degradation event (not one per check interval)

---

## Alerts

The portal supports six independent alert targets. Each target can be enabled independently and has its own event subscription configuration.

### Alert targets

| Target | Protocol | Key settings |
|---|---|---|
| **Email** | SMTP | Host, port, username, password, from address, to address, TLS mode |
| **ntfy** | HTTP push | Server URL, topic, optional token |
| **Gotify** | HTTP push | Server URL, app token |
| **Pushover** | HTTP push | API token, user key |
| **Syslog** | RFC 5424 syslog | Network or local syslog daemon |
| **WebSocket** | In-portal toast | No config — shows toast notifications in the browser |

All targets can be enabled simultaneously. Each has its own event subscription list.

### Event types

| Event key | Description |
|---|---|
| `pool_problem` | Pool health degraded (DEGRADED, FAULTED, SUSPENDED) |
| `pool_recovered` | Pool returned to ONLINE |
| `disk_problem` | Disk SMART wearout threshold breached or disk faulted |
| `disk_recovered` | Disk health recovered |
| `login_failed` | Failed authentication attempt |
| `login_success` | Successful login (optional) |
| `snapshot_failed` | Scheduled snapshot policy failed |

### Configuring an alert target

1. Go to **Settings → Alerts**
2. Select a target tab (Email, ntfy, Gotify, etc.)
3. Toggle **Enabled**
4. Fill in the connection details
5. Check the events you want to receive for this target
6. Click **Save**
7. Click **Test** to send a test notification

### SMTP (Email) settings

| Field | Description |
|---|---|
| SMTP host | Mail server hostname |
| SMTP port | Usually 587 (STARTTLS) or 465 (TLS) |
| Username | SMTP login username |
| Password | SMTP login password |
| From address | Sender email address |
| To address | Recipient email address |
| TLS mode | `none`, `starttls`, `tls` |

### In-portal WebSocket alerts

When the WebSocket target is enabled, alert events appear as toast notifications in the browser without requiring any external service. The portal maintains a WebSocket hub (`internal/alerts/ws_hub.go`); connected browsers receive events in real time.

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/alerts` | Get alert configuration |
| `PUT` | `/api/alerts` | Update alert configuration |
| `POST` | `/api/alerts/test/email` | Send test email |
| `POST` | `/api/alerts/test/ntfy` | Send test ntfy notification |
| `POST` | `/api/alerts/test/gotify` | Send test Gotify notification |
| `POST` | `/api/alerts/test/pushover` | Send test Pushover notification |
| `POST` | `/api/alerts/test/syslog` | Send test syslog message |
| `POST` | `/api/alerts/test/websocket` | Send test in-portal toast |
| `GET` | `/ws/alerts` | WebSocket for real-time in-portal alert toasts |

---

## Audit Log

The audit log records every significant action in the portal:

- Storage operations (pool create/destroy, dataset create/delete, snapshot, restore)
- Share operations (SMB/NFS create/update/delete)
- Authentication (login, logout, failed attempts — with client IP)
- OS operations (OS updates, binary update, timezone change, reboot)
- Health events (pool degraded/recovered, disk problem/recovered)
- User management (user create/update/delete, password change)

The log is append-only and stored in `config/audit.log` as JSON Lines (one JSON object per line). It is never truncated by the portal.

The **Audit** page in the portal provides:
- Full log view, newest first
- Filter by user, action type, or date range
- Live sidebar widget showing the last few entries

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/audit` | Return the full audit log (JSON array) |

---

## Capacity Trends

Long-term capacity monitoring is covered in the [Capacity Trends](Capacity-Trends) wiki page.
