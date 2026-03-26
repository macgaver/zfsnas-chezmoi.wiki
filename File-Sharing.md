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

The portal writes `/etc/samba/smb.conf` and reloads `smbd`.

### Per-user access control

Each user can be granted access to a share with either **Read/Write** or **Read-Only** access:

- Users with Read/Write are listed in the Samba `write list`
- Users with Read-Only are listed in the Samba `read list`

This maps to these `smb.conf` directives:

```ini
[sharename]
   path = /data/media
   valid users = alice bob carol
   write list = alice
   read list = bob carol
```

### SMB global configuration

Click **Configure** in the SMB Shares tab to open global Samba settings:

| Setting | Description |
|---|---|
| Workgroup | Windows workgroup name (default: `WORKGROUP`) |
| Server string | Description shown in network browsing |
| Home dataset | Dataset to use for per-user home folders (`[homes]` section) |

### User home folders

When **SMB Home Folder** is enabled on a user account, the portal calls `EnsureSMBHomeDir()` to create a personal directory under the configured home dataset. A `[homes]` section is written to `smb.conf`.

### SMB user passwords

SMB uses its own password database (`smbpasswd`), separate from the portal login. Set or change an SMB password:

- **Admin:** any user's SMB password can be set via **Sharing → SMB Shares → Set Password**
- **Self-service:** users can change their own SMB password from their profile

New users created in the portal with a password get their SMB password set automatically.

### Active SMB sessions

The SMB Shares tab shows currently connected clients (via `smbstatus -S`). Sessions are listed per share with the client IP and username.

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/shares` | List SMB shares |
| `POST` | `/api/shares` | Create a share |
| `PUT` | `/api/shares/{name}` | Update a share |
| `DELETE` | `/api/shares/{name}` | Delete a share |
| `GET` | `/api/shares/status` | Samba service status |
| `POST` | `/api/shares/service` | Start/stop Samba (`{"action":"start"\|"stop"}`) |
| `POST` | `/api/shares/set-password` | Set an SMB user password |
| `GET` | `/api/smb/global-config` | Get global Samba settings |
| `PUT` | `/api/smb/global-config` | Update global Samba settings |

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

The portal writes `/etc/exports` and calls `exportfs -ra`.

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

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/nfs/shares` | List NFS exports |
| `POST` | `/api/nfs/shares` | Create an export |
| `PUT` | `/api/nfs/shares/{id}` | Update an export |
| `DELETE` | `/api/nfs/shares/{id}` | Delete an export |
| `GET` | `/api/nfs/status` | NFS service status |
| `POST` | `/api/nfs/service` | Start/stop NFS |

---

## iSCSI

iSCSI allows block-level access to ZVols over the network. This is used by hypervisors (VMware, Proxmox, Hyper-V), databases, and other workloads that need raw block storage.

### Prerequisites

iSCSI requires `targetcli-fb`. Install it from **Prerequisites** tab or:

```bash
sudo apt-get install targetcli-fb
```

The iSCSI nav item in the Sharing section is greyed out until `targetcli-fb` is installed. Click **Enable iSCSI Feature** to install it.

### Architecture

The portal uses `targetcli-fb` as the iSCSI backend (Linux LIO). Configuration is stored in `config/iscsi.json` and applied via a full teardown+rebuild pipeline: the portal generates a complete `targetcli` command sequence and pipes it to `targetcli` under sudo.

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

| Button | Action |
|---|---|
| Start | `systemctl start rtslib-fb-targetctl` (or `targetclid` / `tgt`) |
| Stop | `systemctl stop …` |
| Restart | `systemctl restart …` |

The portal auto-detects which service name is installed.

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

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/iscsi/config` | Get iSCSI configuration |
| `PUT` | `/api/iscsi/config` | Update global iSCSI settings |
| `GET` | `/api/iscsi/shares` | List iSCSI targets |
| `POST` | `/api/iscsi/shares` | Create an iSCSI target |
| `PUT` | `/api/iscsi/shares/{id}` | Update a target |
| `DELETE` | `/api/iscsi/shares/{id}` | Delete a target |
| `GET` | `/api/iscsi/status` | iSCSI service status |
| `POST` | `/api/iscsi/service` | Start/stop/restart iSCSI |
| `GET` | `/api/iscsi/hosts` | List registered initiator hosts |
| `POST` | `/api/iscsi/hosts` | Add a host |
| `PUT` | `/api/iscsi/hosts/{id}` | Update a host |
| `DELETE` | `/api/iscsi/hosts/{id}` | Delete a host |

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
| Requires sudo | Yes (smb.conf, smbpasswd) | Yes (/etc/exports) | Yes (targetcli) |
