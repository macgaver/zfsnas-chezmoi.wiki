**InterLink** links multiple ZNAS servers together. Once linked, you can manage a remote server from your local portal, push ZFS replication between servers without SSH key juggling, and see remote backups and topology in one view.

## What InterLink gives you

| Capability | Description |
|---|---|
| **Remote view (relay)** | Pick any linked server from the **hostname dropdown** (top-left, under the logo) — the entire UI switches to that server, live, through your local portal |
| **Push replication** | Replicate datasets to a peer as a [snapshot policy](Snapshots-and-Protection) target — credentials handled automatically over HTTPS |
| **Remote VM backups** | Back up instances to a peer's datastore; browse them on the [Backups](Datastores-and-VM-Backups#backups) page of either side |
| **Topology across servers** | Linked peers appear as remote nodes on the [Topology map](Capacity-Trends#topology), connected to the shares/datasets they receive |
| **Alert propagation** | Live alerts from linked servers surface in your session |

## Linking two servers

1. On the **receiving** server: **Settings → InterLink** → enable **Accept incoming InterLink connections** → copy the **enrollment token**
2. On the **sending** server: **Settings → InterLink → Add Peer** → enter a name, the peer URL (`https://<ip>:8443`), and the token → **Connect**

The servers exchange credentials once; everything afterwards runs over mutually authenticated HTTPS. No SSH keys to create, distribute, or rotate.

## Remote view (relay mode)

Select a peer in the hostname dropdown to relay into it:

- All pages — storage, virtualization, terminal, even VM consoles — operate on the remote server
- Your current page is kept when switching servers if it exists there (e.g. viewing a datastore, then switching, lands on the same datastore page of the peer)
- Background jobs keep running on their home server; switching views never interrupts them

## Push replication via InterLink

Create a snapshot policy on the [Protect](Snapshots-and-Protection) page with an **InterLink** replication target: choose the peer and destination dataset, and each scheduled snapshot is pushed after it is taken. Transfers are incremental and resumable; retention on the destination follows the policy.

## Replication mode comparison

| Feature | Local | Remote SSH | InterLink |
|---|---|---|---|
| SSH key management | — | Manual | None (automatic) |
| Transport | Local | SSH | HTTPS (TLS) |
| Resumable | Yes | Yes | Yes |
| Target must be ZNAS | No | No | Yes |
| Remote view / relay | — | — | Yes |

## Troubleshooting

| Problem | Solution |
|---|---|
| Enrollment fails | Check the token hasn't expired and the peer URL is reachable from the sending server |
| Peer shows offline | Verify the receiving portal is running and port 8443 is open between the servers |
| Push stalls | Check destination pool free space; review the job in Activity & Events on both sides |
