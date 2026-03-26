# Storage Management

## ZFS Pools

### Pool types

| VDEV type | Disks required | Fault tolerance |
|---|---|---|
| Stripe | 1+ | None — any single disk loss destroys the pool |
| Mirror | 2+ | Up to N-1 disks per mirror group |
| RAIDZ1 | 3+ | 1 disk per RAIDZ group |
| RAIDZ2 | 4+ | 2 disks per RAIDZ group |

### Creating a pool

1. Go to **Pool** tab → **Create Pool**
2. Select a VDEV type
3. Pick the member disks (only disks not already in a pool are listed)
4. Optionally configure:
   - **Ashift** — sector size hint (12 = 4 K, 13 = 8 K; leave at auto for most drives)
   - **Compression** — `lz4` (recommended), `zstd`, `gzip`, or `off`
   - **Dedup** — `on` | `off` (high RAM cost; benchmark before enabling)
5. Click **Create** — pool creation is asynchronous; progress is polled via `GET /api/pool/create-status`

### Pool operations

| Operation | How to access | Notes |
|---|---|---|
| Import existing pool | Pool tab → **Detect & Import** | Scans for importable pools; imports by name |
| Expand pool | Pool tab → **Add Device** | Adds a disk or VDEVs to an existing pool |
| Upgrade feature flags | Pool tab → **Upgrade** | One-way; enables new ZFS features |
| Export pool | Pool tab → **Export** | Cleanly detaches pool (safe for moving to another host) |
| Destroy pool | Pool tab → **Destroy** | Requires typing the pool name; irreversible |

### Cache devices (L2ARC / ZIL)

Click the **⚡ Cache Config** button on the Pool tab:

- **L2ARC** — level 2 read cache on a fast SSD; improves read performance for datasets that don't fit in RAM
- **ZIL (SLOG)** — separate write intent log device; reduces write latency for synchronous workloads (databases, VMs)

Add or remove cache/log devices without taking the pool offline.

### ARC Level 1 (memory cache)

Click **Cache Config → ARC Level 1 (Memory)** to view and tune the in-memory ARC:

- Reads `/proc/spl/kstat/zfs/arcstats` for live metrics (size, hit rate, miss rate)
- Reads `/sys/module/zfs/parameters/` for current limits
- Writing new limits: `PUT /api/pool/arc` — persists via `/etc/modprobe.d/zfs.conf` and applies immediately via sysfs
- Shown with an **advanced-user warning** in the UI

---

## Multi-Pool Support

The portal manages any number of ZFS pools simultaneously:

- A **green pool selector dropdown** appears in the top bar and Pool tab when more than one pool is present
- The pool selector remembers your last choice per user (stored in `UserPreferences.SelectedPool` and `SelectedTopBarPool`)
- All mutation handlers accept a `"pool"` field in the request body to target a specific pool
- The health poller monitors all pools; SMTP dedup is tracked per-pool
- `GET /api/pools` returns data for all pools; `GET /api/pool` returns the currently selected pool

---

## Pool Fixer Wizard

The Pool Fixer Wizard guides you through recovering degraded, faulted, or suspended pools without leaving the portal.

### Scenes

| Pool state | What the wizard does |
|---|---|
| **SUSPENDED** | Clears the error state (`zpool clear`) and brings all offline disks online |
| **FAULTED** | Clears faults and attempts to bring disks back online |
| **DEGRADED — disk offline** | Offers to bring the offline disk back online (`zpool online`) |
| **DEGRADED — disk replacement** | Guides through replacing a failed disk with a new one (`zpool replace -f`) |
| **DEGRADED — unknown** | Shows raw `zpool status` output for manual diagnosis |

### Related API endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/pool/clear` | Clear pool error state |
| `POST` | `/api/pool/fixer/online` | Bring offline disks back online |
| `POST` | `/api/pool/fixer/replace` | Replace a failed disk |
| `POST` | `/api/pool/disk/offline` | Take a disk offline |
| `POST` | `/api/pool/disk/online` | Bring a disk online |

---

## Datasets

Datasets are the primary unit of storage in ZFS. They appear as directories in the filesystem.

### Properties configurable from the portal

| Property | Description |
|---|---|
| **Quota** | Hard limit on dataset size |
| **Refquota** | Quota that excludes child datasets |
| **Reservation** | Guaranteed space carved out of the pool |
| **Record size** | I/O block size (128 K default; 4 K for databases) |
| **Compression** | `lz4`, `zstd`, `zstd-fast`, `gzip`, `off` |
| **Sync** | `standard`, `always`, `disabled` |
| **Dedup** | `on` | `off` |
| **Case sensitivity** | `sensitive`, `insensitive`, `mixed` |
| **Comment** | Free-text, stored as ZFS user property `zfsnas:comment` |

### Operations

- Create nested datasets in the hierarchy tree
- Edit properties — the modal closes immediately and progress is shown in the activity bar
- Delete — requires the dataset to be empty (or recursive delete)
- Snapshots — listed in a collapsible tree under each dataset

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/datasets` | List all datasets across all pools |
| `POST` | `/api/datasets` | Create a dataset |
| `PUT` | `/api/datasets/{path}` | Update dataset properties |
| `DELETE` | `/api/datasets/{path}` | Destroy a dataset |

---

## ZVols (Block Devices)

ZVols are ZFS volumes that present as raw block devices. They are the backing store for iSCSI targets.

### Creating a ZVol

1. Go to **Datasets** tab → **Create ZVol**
2. Select a parent dataset in the hierarchy tree
3. Set size, compression, sync, dedup, block size
4. Optionally enable encryption (Advanced Security section)

ZVols appear inline in the dataset table with a disk icon to distinguish them from regular datasets.

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/zvols` | List all ZVols |
| `POST` | `/api/zvol/create` | Create a ZVol |
| `POST` | `/api/zvol/edit` | Edit ZVol properties |
| `POST` | `/api/zvol/delete` | Delete a ZVol |

---

## Snapshots

Snapshots are read-only point-in-time copies of a dataset.

### Operations

| Operation | Description |
|---|---|
| **Create** | Snapshot the current state of a dataset |
| **Restore** | Roll back the dataset to this snapshot (destroys any newer snapshots) |
| **Clone** | Create a new writable dataset from this snapshot |
| **Delete** | Remove the snapshot (frees space only if no other snapshot or clone depends on it) |

Snapshots are listed in a collapsible tree per dataset. The snapshot list spans all pools.

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/snapshots` | List all snapshots |
| `POST` | `/api/snapshots` | Create a snapshot |
| `POST` | `/api/snapshots/restore` | Roll back to a snapshot |
| `POST` | `/api/snapshots/clone` | Clone to a new dataset |
| `POST` | `/api/snapshots/delete` | Delete a snapshot |

---

## Snapshot Schedules

Automated snapshot policies run in the background. Each policy is a combination of:

- **Dataset** — which dataset to snapshot
- **Frequency** — hourly, daily, weekly, or monthly
- **Retention** — how many snapshots to keep (older ones are deleted automatically)
- **Enabled** toggle

Snapshot names follow the pattern `auto-YYYY-MM-DDTHH:MM:SS`.

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/snapshot-schedules` | List all policies |
| `POST` | `/api/snapshot-schedules` | Create a policy |
| `PUT` | `/api/snapshot-schedules/{id}` | Update a policy |
| `DELETE` | `/api/snapshot-schedules/{id}` | Delete a policy |
| `POST` | `/api/snapshot-schedules/{id}/run-now` | Trigger immediately |

---

## Scrub Management

ZFS scrub reads every block in the pool and verifies checksums, catching silent data corruption.

| Operation | API |
|---|---|
| Start scrub | `POST /api/pool/scrub/start` |
| Stop scrub | `POST /api/pool/scrub/stop` |
| View progress | `GET /api/pool/scrub/status` |

### Auto-scrub schedule

Configure a recurring scrub in **Pool tab → Scrub → Schedule**:

| Option | Description |
|---|---|
| Disabled | No automatic scrubs |
| Weekly | Runs every week at the configured hour |
| Bi-weekly | Runs every two weeks |
| Monthly | Runs on the 1st of each month |
| Every 2 months | Runs on the 1st every two months |
| Every 4 months | Runs on the 1st every four months |

---

## Physical Disks

The **Disks** tab lists all non-system disks with:

| Column | Source |
|---|---|
| Vendor / Model / Serial | `lsblk` + `smartctl -j -i` |
| Type (SSD/HDD/NVMe) | `lsblk` rotational flag |
| Temperature | `smartctl` (SATA/SAS) or `nvme smart-log` (NVMe) |
| SMART wearout % | Percentage health remaining |
| Pool membership | Parsed from `zpool status -P` |
| Health color | Green / Yellow / Red based on wearout threshold |

A background goroutine refreshes disk data every 5 minutes. The **Refresh** button triggers an immediate re-read.

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/disks` | List all physical disks with SMART data |
| `POST` | `/api/disks/scan` | Run `smartctl` scan on all disks |
| `POST` | `/api/disks/refresh` | Re-read SMART data immediately |

---

## Folder TreeMap

The Folder TreeMap (available from dataset context menus) scans the dataset's mountpoint using `du -b -d 6` and renders a visual treemap of folder sizes. This helps identify which subdirectories are consuming space.

The scan runs with `sudo` (required for some directories) and is cached per dataset path.
