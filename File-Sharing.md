# File Sharing

## SMB (Samba)

SMB shares allow Windows, macOS, and Linux clients to access datasets over the network using the Server Message Block protocol.

### Creating an SMB share

1. Go to **Sharing → SMB Shares** → **New SMB Share**
2. Fill in:
   - **Name** — the share name clients will see
   - **Path** — the ZFS dataset mountpoint (e.g. `/data/media`)
   - **Comment** — optional description
3. Configure options:
   - **Guest OK** — allow unauthenticated access
   - **Time Machine** — enable macOS Time Machine compatibility
   - **Browsable** — whether the share appears in network browsing
   - **Recycle Bin** — move deleted files to `.recycle/` instead of permanently deleting
4. Set per-user access (see below)
5. Click **Create**

The portal writes the Samba configuration and reloads the service.

### Per-user access control

Each user can be granted access to a share with either **Read/Write** or **Read-Only** access:

- Users with Read/Write can create, modify, and delete files
- Users with Read-Only can only read files

### SMB global configuration

Click **Configure** in the SMB Shares tab to open global Samba settings:

| Setting | Description |
|---|---|
| Workgroup | Windows workgroup name (default: `WORKGROUP`) |
| Server string | Description shown in network browsing |
| Home dataset | Dataset to use for per-user home folders |

### TCP throughput optimization

In the **Configure** dialog, enable **TCP throughput socket options** to add the following to the Samba global section:

```
socket options = TCP_NODELAY IPTOS_THROUGHPUT SO_RCVBUF=131072 SO_SNDBUF=131072
```

| Option | Effect |
|---|---|
| `TCP_NODELAY` | Disables Nagle's algorithm — lower latency on small writes |
| `IPTOS_THROUGHPUT` | Hints the OS to prioritise throughput over latency |
| `SO_RCVBUF` / `SO_SNDBUF` | Raises kernel socket buffers to 128 KB — reduces CPU overhead on large transfers |

Best suited for Gigabit+ networks with mostly large sequential file transfers. On slow links or with many small random writes, `TCP_NODELAY` can increase CPU load. A Samba restart is required for the new settings to apply to existing connections.

---

### User home folders

When **SMB Home Folder** is enabled on a user account, the portal creates a personal directory under the configured home dataset. Each user can only access their own home folder.

### SMB user passwords

SMB uses its own password database, separate from the portal login.

- **Admin:** any user's SMB password can be set via **Sharing → SMB Shares → Set Password**
- **Self-service:** users can change their own SMB password from their profile

New users created in the portal get their SMB password set automatically.

### Active SMB sessions

The SMB Shares tab shows currently connected clients. Sessions are listed per share with the client IP and username.

### File Browser

Click the **⋮** (three dots) menu on any SMB share and select **Browse Files** to open the File Browser. See [File Browser](#file-browser) below.

---

## NFS

NFS (Network File System) exports let Linux and macOS clients mount datasets directly.

### Creating an NFS export

1. Go to **Sharing → NFS Shares** → **New NFS Export**
2. Set:
   - **Path** — the dataset mountpoint to export
   - **Clients** — list of allowed client CIDRs (e.g. `192.168.1.0/24` or `*` for all)
3. Configure per-client options:
   - **ro / rw** — read-only or read-write access
   - **sync / async** — sync requires the server to acknowledge writes after committing to disk; async is faster but less safe
   - **no_subtree_check** — disable subtree checking (recommended for most setups)
   - **root_squash / no_root_squash** — whether to map the client's root user to `nobody`
4. Click **Create**

### Mounting from a client

**Linux:**
```bash
mount -t nfs <server-ip>:/data/media /mnt/nas
```

**macOS:**
```bash
mount -t nfs <server-ip>:/data/media /Volumes/nas
```

**fstab entry:**
```
192.168.1.10:/data/media  /mnt/nas  nfs  defaults  0  0
```

### File Browser

Click the **⋮** (three dots) menu on any NFS share and select **Browse Files** to open the File Browser. See [File Browser](#file-browser) below.

---

## iSCSI

iSCSI allows block-level access to ZVols over the network. This is used by hypervisors (VMware, Proxmox, Hyper-V), databases, and other workloads that need raw block storage.

### Prerequisites

iSCSI requires `targetcli-fb`. Click **Enable iSCSI Feature** in the **Prerequisites** tab to install it.

The iSCSI nav item in the Sharing section is greyed out until `targetcli-fb` is installed.

### Setting up iSCSI

1. **Create a ZVol** — iSCSI targets require a ZVol as their backing store (see [Storage Management](Storage-Management#zvols-block-devices))
2. Go to **Sharing → iSCSI**
3. Click **Configure** to set:
   - **Base name** — iSCSI IQN prefix (e.g. `iqn.2024-01.com.example`)
   - **Port** — TCP port (default: 3260)
4. Click **+ New iSCSI Share** and configure:
   - **ZVol** — select from the list of available ZVols
   - **Hosts** — allowed initiator IQNs or `ALL` for any client
   - **Comment** — optional description

### Host registry

Hosts (initiator IQNs) are stored in the portal's config and reused across share definitions. You can add, edit, and remove hosts inline in the New/Edit Share modal.

### Service control

Use the **Start**, **Stop**, and **Restart** buttons in the iSCSI tab to control the service. The portal auto-detects which service name is installed.

### Connecting from a client

**Linux (open-iscsi):**
```bash
# Discover targets
iscsiadm -m discovery -t sendtargets -p <server-ip>:3260

# Connect
iscsiadm -m node --login

# List connected sessions
iscsiadm -m session
```

**Windows:** iSCSI Initiator → Discovery tab → enter server IP and port 3260.

---

## File Browser

The File Browser lets you navigate, inspect, and manage files within any dataset, SMB share, or NFS share directly from the portal — without needing a separate file manager or shell access.

### Opening the File Browser

Click the **⋮** (three dots) menu on any:
- **Dataset** — from the Datasets tab
- **SMB share** — from the Sharing → SMB Shares tab
- **NFS share** — from the Sharing → NFS Shares tab

Then select **Browse Files**.

### Navigation

The File Browser opens a modal showing the contents of the selected path. A **breadcrumb bar** at the top shows your current location and lets you click any parent folder to navigate back.

For each item the browser shows:
- Name
- Size
- Permissions (e.g. `rwxr-xr-x`)
- Owner and group
- Last modified date

### Ownership and permissions (admin only)

Admin users can change ownership and permissions on any file or folder:

**Change ownership (chown):**
1. Click the **⋮** menu on any file or folder
2. Select **Change Owner**
3. Choose the new owner and group from the dropdown (populated from system users and groups)
4. Optionally check **Recursive** to apply to all contents

**Change permissions (chmod):**
1. Click the **⋮** menu on any file or folder
2. Select **Change Permissions**
3. Enter the permission mode (e.g. `755`, `644`)
4. Optionally check **Recursive** to apply to all contents

> **Note:** These operations require the `browse_files` permission for standard-role users. All chown/chmod actions are written to the audit log.

---

## Comparison: SMB vs NFS vs iSCSI

| Feature | SMB | NFS | iSCSI |
|---|---|---|---|
| Protocol layer | File-level | File-level | Block-level |
| Primary clients | Windows, macOS, Linux | Linux, macOS | Hypervisors, databases |
| Authentication | Username/password | IP-based (host allow list) | IQN-based (initiator name) |
| Performance | Good | Good | Excellent (near-native) |
| Use case | General file sharing | Unix workloads, backups | VMs, databases, raw block |
| ZFS object type | Dataset | Dataset | ZVol |
