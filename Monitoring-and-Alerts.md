# Monitoring and Alerts

## System Dashboard

The Dashboard shows 24-hour time-series charts for all key system metrics, sampled every 5 minutes.

### Charts

| Chart | What it shows |
|---|---|
| CPU | Usage percentage over time |
| Memory | App memory and page cache — stacked |
| Network | Receive and transmit bytes/s per interface |
| Disk I/O | Read bytes/s, Write bytes/s, and Busy percentage |

### Stat cards

The top of the Dashboard shows four quick-glance cards:
- **Pool health** (ONLINE / DEGRADED / …)
- **Dataset count**
- **Active shares** (SMB + NFS)
- **Portal users**

### Live sparklines (top bar)

The top bar shows live Read/Write/Busy sparklines updated every 3 seconds. These reflect the aggregate I/O across all pool member disks.

### Real-time CPU and Memory gauges

The top bar also includes two vertical segmented bar gauges updated every 3 seconds:

**CPU gauge** — shows total CPU utilisation broken down by process:

| Segment colour | What it represents |
|---|---|
| Violet | ZFS kernel threads |
| Blue | NFS server |
| Orange | Samba (SMB) |
| Cyan | iSCSI target |
| Yellow | MinIO (S3) |
| Grey | Everything else |

Hover over the gauge to see a tooltip with per-process percentages.

**MEM gauge** — shows total RAM usage with the same per-service breakdown.

---

## Physical Disk Monitoring

The **Disks** tab lists all non-system disks with health data:

| Column | Description |
|---|---|
| Vendor / Model / Serial | Drive identification |
| Type | SSD / HDD / NVMe |
| Speed | Interface speed (e.g. `6 Gb/s` for SATA, `10 Gb/s` for NVMe) |
| Temperature | Current drive temperature |
| SMART wearout % | Remaining life percentage |
| In pool | Which pool(s) the disk belongs to |
| Health color | Green (healthy) / Yellow (warning) / Red (failing) |

Disk data refreshes automatically every 5 minutes. Click **Refresh** for an immediate re-read.

### Health color thresholds

| Color | Condition |
|---|---|
| Green | Wearout > 20% and no SMART errors |
| Yellow | Wearout 10–20% or reallocated sector count > 0 |
| Red | Wearout < 10% or SMART self-test failed |

---

## Pool Health Monitoring

The portal continuously monitors all pools and:

- Detects health transitions: ONLINE → DEGRADED, DEGRADED → ONLINE, disk faults, etc.
- Writes an audit log entry for each transition
- Fires alerts to all configured targets when a problem is detected
- Deduplicates alerts: only one alert is sent per pool per degradation event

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

| Event | Description |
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

### In-portal toast alerts

When the WebSocket target is enabled, alert events appear as toast notifications directly in the browser without requiring any external service.

---

## Audit Log

The audit log records every significant action in the portal. See [Administration → Audit Log](Administration#audit-log) for details.

---

## Capacity Trends

Long-term capacity monitoring is covered in the [Capacity Trends](Capacity-Trends) wiki page.
