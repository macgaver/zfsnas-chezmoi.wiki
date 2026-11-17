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

### Choosing the top header

The user menu (top right) → **Top header** offers four layouts, remembered per browser:

| Layout | What it shows |
|---|---|
| **Storage focus, full** | The pool capacity strip and the Read / Write / Busy disk I/O charts (the layout above) |
| **Storage focus, compact** | One row: the pool summary and the CPU / MEM percentages |
| **Network focus, full** | The **gateway** (the interface of the default route — the Internet link, a PPPoE link on a Firewall router): its traffic over the last 15 minutes, and two dials, Download and Upload, with the live rate. The dials use an uneven scale (0, 5, 10, 50, 100, 250, 500, 750, 1000 Mbit/s for a 1 Gbit/s link; 1 Gbit/s when the link speed is not reported) and a **red mark** at the highest rate since you logged in |
| **Network focus, compact** | One row: two lines of green, yellow and red squares for download and upload, using all the width left in the header, with the rate and its highest value since you logged in next to each; the bright square marks the highest rate since you logged in |

![Network focus header](images/header-network-focus.png)

In the full network layout the traffic is drawn as **stacked blocks, one colour per talker**: with the [Firewall](Firewall) on, the 10 inside devices using the Internet most (by name, else address); otherwise the 10 busiest VMs and containers. The newest blocks cover 2 seconds, then 5 seconds, back to 15 minutes. **Other** is the rest of the gateway's traffic, so the stack always adds up to the link's total. The legend gives each talker's average and peak upload and download; hover the chart for the details. Without instances or a Firewall, a plain line chart of the gateway is shown instead.

On a Firewall router, the header also shows the **latency** of the active Internet link: the latest value and the average since the page was opened, taken from the gateway monitor's own checks (see [Firewall → Routing](Firewall#routing)).

The title line gives the link speed; when the interface reports none (PPPoE, tunnels), it gives the highest download and upload rates seen on it instead, from the performance history and the live readings.

The network layouts show the live traffic of the interface, refreshed every 3 seconds like the disk I/O. Nothing is sent to measure it.

Hover a dial or an equalizer line (or tap it on a tablet) to see the **top downloaders and uploaders**: the inside devices using the Internet right now, with their internal address, name and FQDN, their download and upload rates, peak, share of the total, open connections and a live graph. A tap keeps it open; tap elsewhere or press Esc to close. The list needs the Firewall (it comes from the connections this server routes) and covers every Internet link, whereas the dials follow the default route.

**User Settings → Default Landing Page** chooses the page shown after login. The pages are grouped by sidebar tab — Storage, Compute, Infrastructure, Firewall — and a tab's pages are offered only when that tab is there for you.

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
