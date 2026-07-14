Instance disks live in **datastores** — ZFS-backed storage pools for virtualization. Instance **backups** are full copies of a VM/container that can be restored locally or on another server.

## Datastores

![Datastores](images/virt-datastores.png)

A datastore maps to a ZFS dataset (the **ZFS source** column) — so instance disks inherit compression, snapshots, and replication from ZFS.

- **+ Add Datastore** — create additional datastores on any pool (e.g. a fast NVMe pool for databases, a big RAIDZ pool for archives)
- The default datastore is created automatically when virtualization is enabled
- Each datastore page lists the instances and volumes it hosts, with usage
- Choose the target datastore per disk when creating or editing an instance

## Backups

![Backups](images/virt-backups.png)

The **Backups** page shows every instance backup across **all local and remote datastores**, in one place.

### Taking backups

- **Backup Now** — from the instance page or its **⋮** menu
- Multi-disk VMs are backed up consistently, including extra attached volumes
- Backups of running instances use a ZFS snapshot under the hood — no downtime

### Remote backup targets

Install **VM/LXC remote ZFS Backups (syncoid)** from **Requisites → Optional Features** to back up to another server over SSH — great for pull-style off-site protection. Backups pushed to an [InterLink](InterLink) peer appear in the peer's Backups page too.

### Restore

Pick any backup and **Restore** — to the same instance name or a new one. Multi-disk layouts, custom volumes, and the original datastore mapping are recreated automatically (with the option to re-map to a different pool).

### Job tracking

Backup and restore jobs run in the background with live progress (data copied, throughput, % complete) and can be **cancelled** mid-flight. Jobs survive page reloads and portal restarts — reopening the page re-attaches to running jobs.

### Retention

Backup schedules support keep-last-N retention per instance — old backups are pruned automatically after each successful run, on both local and remote targets.

## Related pages

- [VMs & Containers](VMs-and-Containers) — per-instance snapshots vs backups
- [Snapshots & Protection](Snapshots-and-Protection) — dataset-level protection
- [InterLink](InterLink) — cross-server backup visibility
