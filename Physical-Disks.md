The **Physical Disks** page lists every non-system disk with live health data.

![Physical Disks](images/disks.png)

## Columns

| Column | Description |
|---|---|
| Vendor / Model / Serial | Drive identification |
| Type | SSD / HDD / NVMe |
| Speed | Interface speed (e.g. `6 Gb/s` SATA, `10 Gb/s` NVMe) |
| Temperature | Current drive temperature |
| SMART wearout % | Remaining life percentage (SSD/NVMe) |
| In pool | Which pool(s) the disk belongs to |
| Health | Green (healthy) / Yellow (warning) / Red (failing) |

Disk data refreshes automatically every 5 minutes. Click **Refresh** for an immediate re-read.

## Health color thresholds

| Color | Condition |
|---|---|
| 🟢 Green | Wearout > 20% and no SMART errors |
| 🟡 Yellow | Wearout 10–20% or reallocated sector count > 0 |
| 🔴 Red | Wearout < 10% or SMART self-test failed |

Disk problems (and recoveries) fire `disk_problem` / `disk_recovered` events to all configured [alert targets](Settings-and-Alerts).

## Disk power management (optional)

Install the **Disk Power Management** feature from **Requisites → Optional Features** (`hdparm`) to configure spindown timers and power states for idle HDDs from the disk row menu.

## Wearout history

For SSDs and NVMe drives the portal records one wearout sample per day, so long-term wear can be assessed. The data is kept in `config/wearout.rrd.json`.

## Related pages

- [ZFS Pools](ZFS-Pools) — creating pools from disks, hot spares, replacing failed disks
- [Dashboard & Monitoring](Dashboard-and-Monitoring) — live disk I/O charts
