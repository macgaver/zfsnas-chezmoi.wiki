The **Datasets & FS** page manages datasets (filesystems), ZVols (block devices), and MergerFS unions. Each ZFS pool gets its own tab, so multi-pool systems stay organized; MergerFS unions appear as additional tabs.

![Datasets & FS page](images/datasets.png)

## Datasets

Datasets are the primary unit of storage in ZFS. They appear as directories in the filesystem and are the thing you share over [SMB](File-Sharing-SMB) and [NFS](File-Sharing-NFS).

### Creating a dataset

![Create Dataset](images/dataset-create.png)

Click **+ Dataset**, choose the parent in the hierarchy, and optionally set:

| Property | Description |
|---|---|
| **Quota / Refquota** | Hard limit on dataset size (refquota excludes children) |
| **Reservation** | Guaranteed space carved out of the pool |
| **Record size** | I/O block size (128K default; smaller for databases) |
| **Compression** | `lz4` (recommended), `zstd`, `gzip`, or `off` |
| **Sync** | `standard`, `always`, `disabled` |
| **Case sensitivity** | `sensitive`, `insensitive`, `mixed` |
| **Encryption** | Native ZFS encryption — see [Encryption](Encryption) |
| **Comment** | Free-text description |

### Operations

- **Edit properties** — from the dataset row; changes apply in the background with progress in the activity bar
- **Delete** — requires the dataset to be empty, or use recursive delete
- **Snapshots** — collapsible tree under each dataset; see [Snapshots & Protection](Snapshots-and-Protection)
- **Lock / Unlock** — for encrypted datasets
- **Browse Files / Folder TreeMap** — from the **⋮** menu (below)

## ZVols (block devices)

ZVols are ZFS volumes that present as raw block devices — the backing store for [iSCSI](iSCSI) targets and VM disks.

Click **+ ZVol**, select a parent dataset, and set size, compression, sync, block size, and optionally encryption. ZVols appear inline in the dataset table with a disk icon.

## File Browser

Browse, inspect, and manage files inside any dataset without leaving the portal — also available on SMB shares, NFS exports, and MergerFS unions.

![File Browser](images/file-browser.png)

Open it from the **⋮** menu → **Browse Files**. The browser supports:

- Navigation tree + breadcrumb, file sizes, permissions, owner, modified date
- **Upload / Download**, **New folder**, **Rename**, **Cut/Copy/Paste**, **Delete**, **Move…**, **Copy to…**
- Inline text **Edit**
- **chown / chmod** (admin or `browse_files` permission), optionally recursive — all actions are audit-logged

## Folder TreeMap

From a dataset's **⋮** menu, **Folder TreeMap** scans the dataset and renders a visual treemap of folder sizes — the fastest way to find what is eating your space. Scans can be scheduled to keep results fresh (see the TreeMap tab on [Capacity Trends](Capacity-Trends)).

## MergerFS unions

When [MergerFS](MergerFS) is installed, unions appear as extra tabs on this page (e.g. the `media` tab in the screenshot above), with live capacity, per-branch usage, and their own File Browser and coordinated snapshots.

## Related pages

- [ZFS Pools](ZFS-Pools) — the pools datasets live on
- [Snapshots & Protection](Snapshots-and-Protection) — point-in-time copies and schedules
- [MergerFS](MergerFS) — pooling datasets into one mount
