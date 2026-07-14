The **Performance** page (the portal home) and the always-visible top bar give you a live view of the whole system.

## Performance dashboard

![Performance dashboard](images/dashboard.png)

The dashboard shows time-series charts for all key system metrics. Use the tab row to switch scope, and the range buttons (4 Hours / Day / Week / Month / Year / Since Data) to zoom out — data is aggregated so long ranges stay readable.

| Tab | What it shows |
|---|---|
| **Global** | Whole-machine CPU, memory, network I/O, disk I/O, disk busy % |
| **Workload** | Per-service breakdown (ZFS, SMB, NFS, iSCSI, MinIO, VMs…) |
| **Per-pool tabs** | Read/write/busy charts for each ZFS pool individually |

## The top bar

![Top bar](images/topbar.png)

The top bar is visible on every page:

- **Pool capacity strip** — usable/used/free for the selected pool, with a segment per large consumer; the pool selector dropdown switches pools
- **CPU / MEM vertical gauges** (far left) — live utilisation updated every 3 seconds, segmented by service (ZFS, SMB, NFS, iSCSI, MinIO, VMs, other); hover for a per-process tooltip
- **Read / Write / Busy sparklines** — live aggregate disk I/O
- **Health badge** — ONLINE / DEGRADED / … for the selected pool
- **Theme picker, notifications, user menu** on the right

## Activity & Events

![Activity & Events](images/activity.png)

The **Activity & Events** panel (bottom of every page, expandable — drag its top edge to resize) is a live, filterable event stream with one tab per source:

| Tab | Content |
|---|---|
| **All** | Merged view of everything below |
| **Events** | Portal events: health transitions, schedule runs, user actions |
| **ZNAS Service** | The portal's own service log (`journalctl -u zfsnas`) |
| **Samba** | `smbd` / `nmbd` service logs |
| **Kernel** | Kernel ring buffer (dmesg) |
| **Incus** | Virtualization daemon log (when virtualization is enabled) |

**Live Alerts** in the panel header shows alert events as they fire.

## Pool health monitoring

The portal continuously monitors all pools in the background:

- Detects health transitions (ONLINE → DEGRADED, disk faults, …)
- Writes an audit log entry for each transition
- Fires alerts to all configured [notification targets](Settings-and-Alerts)
- Deduplicates alerts — one alert per pool per degradation event

When a pool has a problem, the **Pool Fixer Wizard** button appears on the [ZFS Pools](ZFS-Pools#pool-fixer-wizard) page to guide you through recovery.

## Related pages

- [Capacity Trends](Capacity-Trends) — long-term (up to 5 years) capacity charts and the live Topology map
- [Physical Disks](Physical-Disks) — per-disk SMART health
- [Settings & Alerts](Settings-and-Alerts) — configure Email, ntfy, Gotify, Pushover, Syslog, and in-portal notifications
