# Storage Management

## ZFS Pools

### Pool types

| VDEV type | Disks required | Fault tolerance |
|---|---|---|
| Stripe | 1+ | None — any single disk loss destroys the pool |
| Mirror | 2+ | Up to N-1 disks per mirror group |
| RAIDZ1 | 3+ | 1 disk per RAIDZ group |
| RAIDZ2 | 4+ | 2 disks per RAIDZ group |
| RAIDZ3 | 5+ | 3 disks per RAIDZ group — maximum protection, 9+ disks recommended |

### Creating a pool

1. Go to **Pool** tab → **Create Pool**
2. Select a VDEV type
3. Pick the member disks (only disks not already in a pool are listed)
4. Optionally configure:
   - **Ashift** — sector size hint (12 = 4 K, 13 = 8 K; leave at auto for most drives)
   - **Compression** — `lz4` (recommended), `zstd`, `gzip`, or `off`
   - **Dedup** — `on` | `off` (high RAM cost; benchmark before enabling)
5. Click **Create** — pool creation runs in the background with live progress

### Pool operations

| Operation | How to access | Notes |
|---|---|---|
| Import existing pool | Pool tab → **Detect & Import** | Scans for importable pools; imports by name |
| Expand pool | Pool tab → **Add Device** | Adds a disk or VDEVs to an existing pool |
| Upgrade feature flags | Pool tab → **Upgrade** | One-way; enables new ZFS features |
| Export pool | Pool tab → **Export** | Cleanly detaches pool (safe for moving to another host) |
| Destroy pool | Pool tab → **Destroy** | Requires typing the pool name; irreversible |

### Cache devices (L2ARC / ZIL)

Click the **⚡ Cache Config → Disk Cache** button on the Pool tab:

- **L2ARC** — level 2 read cache on a fast SSD; improves read performance for datasets that don't fit in RAM
- **ZIL (SLOG)** — separate write intent log device; reduces write latency for synchronous workloads (databases, VMs)

Add or remove cache/log devices without taking the pool offline.

### Hot spare disks

A hot spare sits idle in the pool. If a member disk fails, ZFS automatically begins resilvering onto the spare — keeping the pool protected without any manual intervention.

**Adding a spare:**

1. Go to **Pool** tab → **⚡ Cache Config → Disk Cache**
2. Click **Add Spare**
3. Select an available disk

**Removing a spare:**

Click the **⋮** menu next to the spare disk and select **Remove Spare**. This fails if the spare is currently resilvering a failed disk.

> Only disks not already assigned to any pool are listed as candidates.

---

### ARC Level 1 (memory cache)

Click **Cache Config → ARC Level 1 (Memory)** to view and tune the in-memory ZFS cache:

- Shows current ARC size, hit rate, and miss rate
- Lets you set minimum and maximum ARC size limits
- Changes apply immediately and persist across reboots
- Shown with an **advanced-user warning** — incorrect values can impact performance

---

## Multi-Pool Support

The portal manages any number of ZFS pools simultaneously:

- A **green pool selector dropdown** appears in the top bar and Pool tab when more than one pool is present
- The pool selector remembers your last choice per user
- The health poller monitors all pools independently

---

## Pool Fixer Wizard

The Pool Fixer Wizard guides you through recovering degraded, faulted, or suspended pools without leaving the portal.

### Scenes

| Pool state | What the wizard does |
|---|---|
| **SUSPENDED** | Clears the error state and brings all offline disks back online |
| **FAULTED** | Clears faults and attempts to bring disks back online |
| **DEGRADED — disk offline** | Offers to bring the offline disk back online |
| **DEGRADED — disk replacement** | Guides through replacing a failed disk with a new one |
| **DEGRADED — unknown** | Shows raw `zpool status` output for manual diagnosis |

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
| **Comment** | Free-text description |

### Operations

- Create nested datasets in the hierarchy tree
- Edit properties — the modal closes immediately and progress is shown in the activity bar
- Delete — requires the dataset to be empty (or recursive delete)
- Snapshots — listed in a collapsible tree under each dataset

---

## ZVols (Block Devices)

ZVols are ZFS volumes that present as raw block devices. They are the backing store for iSCSI targets.

### Creating a ZVol

1. Go to **Datasets** tab → **Create ZVol**
2. Select a parent dataset in the hierarchy tree
3. Set size, compression, sync, dedup, block size
4. Optionally enable encryption (Advanced Security section)

ZVols appear inline in the dataset table with a disk icon to distinguish them from regular datasets.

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

---

## Snapshot Schedules

Automated snapshot policies run in the background. Each policy is a combination of:

- **Dataset** — which dataset to snapshot
- **Frequency** — hourly, daily, weekly, or monthly
- **Retention** — how many snapshots to keep (older ones are deleted automatically)
- **Enabled** toggle

Snapshot names follow the pattern `auto-YYYY-MM-DDTHH:MM:SS`.

---

## Scrub Management

ZFS scrub reads every block in the pool and verifies checksums, catching silent data corruption.

| Operation | How to access |
|---|---|
| Start scrub | Pool tab → **Scrub → Start** |
| Stop scrub | Pool tab → **Scrub → Stop** |
| View progress | Pool tab → **Scrub** (shows progress and last scrub date) |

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

| Column | Description |
|---|---|
| Vendor / Model / Serial | Drive identification |
| Type | SSD / HDD / NVMe |
| Temperature | Current drive temperature |
| SMART wearout % | Percentage health remaining |
| Pool membership | Which pool(s) the disk belongs to |
| Health color | Green (healthy) / Yellow (warning) / Red (failing) |

Disk data refreshes automatically every 5 minutes. Click **Refresh** for an immediate re-read.

### Health color thresholds

| Color | Condition |
|---|---|
| Green | Wearout > 20% and no SMART errors |
| Yellow | Wearout 10–20% or reallocated sector count > 0 |
| Red | Wearout < 10% or SMART self-test failed |

---

## File Browser

Browse, inspect, and manage files within a dataset directly from the portal.

Click the **⋮** (three dots) menu on any dataset and select **Browse Files**.

The File Browser shows file names, sizes, permissions, owner, group, and last modified date. Admin users can change ownership (chown) and permissions (chmod), optionally applying recursively.

See [File Sharing → File Browser](File-Sharing#file-browser) for full details.

---

## Folder TreeMap

The Folder TreeMap (available from the dataset **⋮** menu) scans the dataset and renders a visual treemap of folder sizes. This helps identify which subdirectories are consuming space.
