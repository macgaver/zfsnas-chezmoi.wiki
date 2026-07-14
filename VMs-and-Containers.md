The **VMs & Containers** page lists every instance with live metrics; each instance also gets its own detail page in the **Compute** sidebar mode.

![VMs & Containers](images/virt-instances.png)

The table shows type (VM/LXC), IPv4, image, and live vCPU / RAM / filesystem / network / disk-IO usage bars. The **Columns** button lets you choose which metric columns are visible. Start/stop, console, and the full action menu are available per row.

## Creating an instance

![Create VM](images/virt-create-vm.png)

Click **+ Create ▾** and choose **Virtual Machine** or **Container**:

- **Image** — pick from the image catalog (Debian, Ubuntu, Alpine, …) or use an ISO for manual OS installation (VMs)
- **CPU / Memory limits**, **root disk size and datastore**
- **Network** — attach to any [bridge](Virtual-Networking)
- **Advanced** — autostart, UEFI/BIOS (VMs), cloud-init user data, GPU/PCI passthrough

VMs installed from ISO get the CDROM attached with boot priority; eject it from the instance page after installation.

## The instance page

Switch the sidebar to **Compute** mode (or click an instance name) for the per-instance view:

![Instance detail](images/virt-instance.png)

**Header buttons:** Start/Stop/Restart, **Edit** (CPU/RAM/devices), **Snapshots**, **Backups**, console, and the **⋮** menu (compose deploy, tags, move disk, delete…). Tag instances with the **+ Tag** button — tags can group the sidebar instance tree.

| Tab | Content |
|---|---|
| **Summary** | Virtual hardware (CPU/RAM/disks/NICs/image) and live information (uptime, CPU, memory balloon, storage consumed, processes) |
| **Topology** | This instance's slice of the live [topology map](Virtual-Networking) — its disks, datastore, pool, bridge |
| **Monitor** | Per-instance CPU / memory / disk / network charts |
| **Logs** | Instance console log |

![Instance topology tab](images/virt-instance-topology.png)

## Consoles

- **Terminal console** — a shell in the browser (container shell or VM serial/agent console); sessions survive page reloads and can be resumed, popped out to a separate window, or taken over from another device
- **VGA console** (VMs) — full graphical console for OS installers and desktops

## Snapshots & schedules

**Snapshots** on the instance page lists point-in-time snapshots with create/restore/delete, plus a **Snapshot Schedule** (every N hours/days at a set time, keep-last-N retention) per instance.

For full instance **backups** (including to remote servers), see [Datastores & VM Backups](Datastores-and-VM-Backups).

## Docker Compose stacks

Deploy a compose stack directly onto an instance (or create a new VM around one):

- **⋮ menu → Deploy Compose** on an instance, or **+ Create ▾ → Compose Stack**
- Paste your `docker-compose.yml`; the portal installs Docker if needed, writes the stack under `/opt/<name>/`, and brings it up
- Live compose logs stream into the instance page
- An optional **auto-update schedule** re-pulls images and re-deploys on your cadence

## Importing from Proxmox

The **⋮** page menu offers a Proxmox import assistant: point it at a Proxmox VM disk; the portal detects UEFI vs BIOS automatically and recreates the VM with its disk on your datastore.

## Related pages

- [Virtualization Overview](Virtualization-Overview) — enabling the feature
- [Virtual Networking](Virtual-Networking) — bridges and VLANs
- [Datastores & VM Backups](Datastores-and-VM-Backups) — instance storage and backup
