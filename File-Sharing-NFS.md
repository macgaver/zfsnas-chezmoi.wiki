NFS exports let Linux and macOS clients mount datasets directly over the network.

![NFS Shares page](images/nfs.png)

## Creating an export

![New NFS Export](images/nfs-create.png)

Click **+ New Share** and set:

| Field | Description |
|---|---|
| **Path** | The dataset mountpoint to export (or a [MergerFS](MergerFS) union) |
| **Client** | Allowed client CIDR (e.g. `192.168.1.0/24`) or `*` for all |
| **ro / rw** | Read-only or read-write |
| **sync / async** | `sync` acknowledges writes only after commit to disk — safer; `async` is faster |
| **no_subtree_check** | Recommended for most setups |
| **root_squash / no_root_squash** | Whether the client's root maps to `nobody` |
| **Comment** | Optional description |

The portal writes `/etc/exports` and re-exports automatically. Individual exports can be **disabled** without deleting their configuration.

## Active sessions

The page shows currently connected NFS clients.

## Mounting from a client

**Linux:**
```bash
sudo mount -t nfs <server-ip>:/mnt/tank/backups /mnt/nas
```

**macOS:**
```bash
sudo mount -t nfs <server-ip>:/mnt/tank/backups /Volumes/nas
```

**fstab entry:**
```
192.168.1.10:/mnt/tank/backups  /mnt/nas  nfs  defaults  0  0
```

## File Browser

Every export row's **⋮** menu includes **Browse Files**. See [File Browser](Datasets-and-ZVols#file-browser).

## SMB vs NFS vs iSCSI

| Feature | SMB | NFS | iSCSI |
|---|---|---|---|
| Protocol layer | File-level | File-level | Block-level |
| Primary clients | Windows, macOS, Linux | Linux, macOS | Hypervisors, databases |
| Authentication | Username/password | IP-based allow list | IQN-based |
| Use case | General file sharing | Unix workloads, backups | VMs, databases, raw block |
| ZFS object | Dataset | Dataset | ZVol |
