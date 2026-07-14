The **Networking** area manages the bridges your instances attach to, plus physical interfaces — with a live topology map of how everything is wired.

![Network Bridges](images/virt-networks.png)

The page lists **managed bridges** (name, type, IPv4/IPv6, attached-VM count) and, below, the host's **physical interfaces**. In the **Networking** sidebar mode, every bridge gets its own detail page with tabs for settings, attached instances, VLANs, and a per-bridge topology view.

## Creating a bridge

Click **+ Create Bridge**:

- **Managed bridge** — Incus manages the bridge; assigning an IPv4 address optionally enables DHCP/NAT for instances behind it (be deliberate here: an address on a managed bridge starts a DHCP server on that segment; leave blank / `none` for a passthrough L2 bridge)
- **Enslave a physical NIC** to bridge instances straight onto your LAN (like `vmbr0` in the screenshot) — the portal refuses to steal a NIC that is currently carrying the host's own connectivity
- **VLANs** — create VLAN interfaces on top of physical NICs and bridge onto them

The bridge editor shows **all** current settings when editing, so nothing is silently reset.

## Instance attachment

Attach instances to any bridge from the instance's **Edit** dialog ([VMs & Containers](VMs-and-Containers)). The bridge page and the bridges table show the live count of attached VMs/containers.

## Topology — Networking Layer

The [Topology map](Capacity-Trends#topology) has a dedicated **Networking Layer**:

![Topology](images/topology.png)

Switch layers with the buttons at the top of the map. The networking layer draws hosts, bridges, physical NICs, VLANs, and instance attachments; the storage & compute layer (shown above) draws shares → instances → datasets → pools → disks with live I/O. Both support zoom, fullscreen, dragging (positions are remembered), and hover cards with live metrics. Each bridge and each instance also has its own filtered topology tab.

## Related pages

- [VMs & Containers](VMs-and-Containers) — attaching instances
- [Virtualization Overview](Virtualization-Overview) — sidebar modes
