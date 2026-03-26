# Replication

## Overview

ZFS NAS Portal supports three replication modes:

| Mode | How it works | Use case |
|---|---|---|
| **Local replication** | `zfs send \| zfs recv` on the same host | Dataset-to-dataset copy within the same server |
| **Remote replication** | `zfs send` piped over SSH to a remote host | Off-site backup to another ZFS server |
| **InterLink push** | Push snapshots to an InterLink server | Replicate to another ZNAS portal instance |

---

## Local Replication

Local replication copies a dataset (and all its snapshots) to another dataset on the same server.

### Creating a local replication task

1. Go to **Replication** tab → **New Task**
2. Set **Mode** to **Local**
3. Select:
   - **Source dataset**
   - **Destination dataset** (must already exist as an empty dataset)
4. Choose whether to replicate **recursively** (includes child datasets)
5. Click **Run** or **Schedule**

Under the hood, the portal runs `zfs send -R <source>@<snapshot> | zfs recv -F <destination>` on the local host.

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/replication/tasks` | List replication tasks |
| `POST` | `/api/replication/tasks` | Create a task |
| `PUT` | `/api/replication/tasks/{id}` | Update a task |
| `DELETE` | `/api/replication/tasks/{id}` | Delete a task |
| `POST` | `/api/replication/tasks/{id}/run` | Run a task immediately |

---

## Remote Replication (SSH)

Remote replication sends ZFS snapshots to another server over SSH using `zfs send` / `zfs recv`.

### Setup

**On the remote server:**

1. Create a dedicated SSH user for replication (e.g. `zfsrepl`)
2. Add the portal server's SSH public key to `~zfsrepl/.ssh/authorized_keys`
3. Grant the `zfsrepl` user `zfs recv` permission on the destination dataset:
   ```bash
   sudo zfs allow zfsrepl receive,create,mount tank/backup
   ```

**On the portal:**

1. Go to **Replication** tab → **New Task**
2. Set **Mode** to **Remote (SSH)**
3. Configure:
   - **Source dataset**
   - **Remote host** (IP or hostname)
   - **Remote port** (default: 22)
   - **Remote user**
   - **SSH private key** (paste or upload)
   - **Destination dataset** (on the remote host)
4. Set a **schedule** or run manually

### How it works

```
portal server                   remote server
─────────────                   ─────────────
zfs send -R src@snap  ──SSH──►  zfs recv dest
```

The portal runs `zfs send` locally and pipes the output through an SSH connection to `zfs recv` on the remote host. No intermediate file is written — the stream is direct.

### Resumable replication

If a replication is interrupted, the portal uses ZFS resume tokens (`zfs send -t <token>`) to resume where it left off rather than re-sending the full snapshot stream.

---

## InterLink

InterLink is a push-based replication protocol that allows one ZNAS portal instance to push snapshots to another ZNAS portal instance without manual SSH key management.

### Concepts

| Term | Description |
|---|---|
| **InterLink server** | The receiving portal that accepts pushed snapshots |
| **InterLink client** | The portal that pushes snapshots |
| **Peer** | A registered InterLink server entry on the client |

### Setting up an InterLink server

1. Go to **Replication → InterLink → Server Settings**
2. Enable **Accept incoming InterLink pushes**
3. Copy the generated **enrollment token**

### Registering a peer (on the client)

1. Go to **Replication → InterLink → Add Peer**
2. Enter:
   - Peer name (label)
   - Peer URL (`https://<server-ip>:8443`)
   - Enrollment token
3. Click **Connect** — the portal exchanges credentials with the peer

### Pushing snapshots via InterLink

1. Go to **Replication → New Task**
2. Set **Mode** to **InterLink Push**
3. Select:
   - Source dataset
   - Target peer
   - Destination dataset name on the peer
4. Schedule or run immediately

### ZFS delegation for InterLink

InterLink push uses `zfs allow` to delegate ZFS permissions to the service account, enabling `zfs send` without root:

```bash
sudo zfs allow zfsnas snapshot,send,receive,create,mount <pool>
```

This is applied automatically when InterLink push is configured. The sudoers entry for `zfs allow *` in [Security](Security) covers this requirement.

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/interlink/peers` | List registered InterLink peers |
| `POST` | `/api/interlink/peers` | Register a new peer |
| `DELETE` | `/api/interlink/peers/{id}` | Remove a peer |
| `POST` | `/api/interlink/peers/{id}/test` | Test connectivity to a peer |
| `GET` | `/api/interlink/server` | Get InterLink server settings |
| `PUT` | `/api/interlink/server` | Update InterLink server settings |
| `POST` | `/api/push-interlink/push` | Trigger an InterLink push |

---

## Replication comparison

| Feature | Local | Remote SSH | InterLink |
|---|---|---|---|
| Network required | No | Yes | Yes |
| SSH key management | No | Yes (manual) | No (automatic) |
| Transport | In-process pipe | SSH tunnel | HTTPS WebSocket |
| Compression | ZFS native | ZFS native | ZFS native |
| Resumable | Yes | Yes | Yes |
| Schedule support | Yes | Yes | Yes |
| Target must be ZNAS | No | No | Yes |
| Encryption in transit | N/A | SSH | TLS |

---

## Scheduling replication

Any replication task can be scheduled with the same frequency options as snapshot schedules:

- Hourly
- Daily (at a specific hour)
- Weekly (day of week + hour)
- Monthly (day of month + hour)

Scheduled tasks appear in the task list with their next run time.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| SSH connection refused | Verify the remote host, port, and that the SSH user has the correct authorized_keys entry |
| `zfs recv` permission denied | Run `zfs allow <user> receive,create,mount <dataset>` on the remote |
| Replication stalls | Check for snapshot name conflicts on the destination; delete the destination and retry |
| InterLink enrollment fails | Verify the enrollment token hasn't expired; check that the peer URL is reachable from the client |
| `zfs allow` not working | Ensure `zfs allow *` is in the sudoers whitelist for the `zfsnas` user |
