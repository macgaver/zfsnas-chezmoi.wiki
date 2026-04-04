# Installation as Proxmox VM

Running ZNAS inside a Proxmox VM is a common and well-supported deployment. This guide walks you through creating the VM, installing a minimal Debian 13 guest, applying recommended kernel settings, and then installing ZNAS.

---

## Step 1 — Create the VM in Proxmox

In the Proxmox web UI, click **Create VM** and configure:

| Setting | Recommended value |
|---|---|
| **OS** | Debian 13 (Bookworm) minimal ISO |
| **CPU** | At least 2 cores; use `host` CPU type for best ZFS performance |
| **RAM** | 4 GB minimum; 8 GB+ recommended (ZFS uses available RAM for read cache) |
| **System** | SeaBIOS or OVMF (UEFI) — both work |
| **Boot disk** | 20 GB VirtIO disk (OS only — ZFS data lives on separate disks) |
| **Network** | VirtIO |

---

## Step 2 — Attach ZFS data disks

ZFS data disks should **not** share the VM's OS boot disk. Choose a passthrough method for your data disks:

| Method | How to configure | ZFS performance | SMART & temperature | Notes |
|---|---|---|---|---|
| **Virtual disk (VirtIO)** | Proxmox web UI — Add → Hard Disk | Good | No | Fine for testing; not recommended for production |
| **SATA disk passthrough** | Proxmox CLI (see below) | Good | No | Individual disk passed to VM; SMART data not available through the virtualisation layer |
| **NVMe PCIe passthrough** | Proxmox web UI — Add → PCI Device → select NVMe controller | Excellent | Yes | Full hardware access; recommended for NVMe drives |
| **SATA/HBA controller passthrough** | Proxmox web UI — Add → PCI Device → select SATA or HBA controller | Excellent | Yes | Recommended for SATA/SAS drives; **all disks on that controller are passed to the VM** — ensure no other VM or Proxmox itself uses any disk on that controller |

### SATA disk passthrough via CLI

Individual SATA disk passthrough is not possible from the Proxmox web UI — it requires the Proxmox CLI on the host.

**1. Find the stable disk identifier** on the Proxmox host (always use `by-id`, never `/dev/sdX` which can change after a reboot):

```bash
ls -l /dev/disk/by-id/ | grep -v part
```

Look for entries like `ata-WDC_WD40EFRX-...` or `wwn-0x...`. Avoid `-part1`, `-part2` suffixes — you want the whole disk.

**2. Assign the disk to your VM** (replace `<VMID>` with your VM's ID, choose an unused `sata` slot number):

```bash
qm set <VMID> --sata1 /dev/disk/by-id/ata-WDC_WD40EFRX-68WT0N0_WD-XXXXXXXX,serial=XXXXXXXX
```

Repeat with `--sata2`, `--sata3`, etc. for each additional disk.

**3. Verify** the disks appear in the VM hardware list:

```bash
qm config <VMID>
```

> **Tip:** If you have many disks to pass through, SATA/HBA controller passthrough (PCI passthrough) is much simpler — one entry in the web UI instead of one CLI command per disk.

---

## Step 3 — Install Debian 13 (minimal)

Boot the VM from the Debian 13 netinstall ISO. During the installer:

- Select **"Guided — use entire disk"** for the boot disk
- At the **Software selection** screen, uncheck everything except **SSH server** and **standard system utilities** — no desktop environment needed
- Set a root password and create a regular user if prompted

Once installation completes and the VM reboots, log in via SSH or the Proxmox console.

---

## Step 4 — Apply recommended kernel parameters

Debian with ZFS and high SMB traffic can trigger a kernel instability caused by the `hardened_usercopy` security feature interacting with the ZFS kernel module. Apply these kernel parameters before installing ZNAS to prevent it.

Edit the GRUB configuration:

```bash
sudo nano /etc/default/grub
```

Find the line `GRUB_CMDLINE_LINUX_DEFAULT` and update it to:

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet systemd.show_status=1 hardened_usercopy=off loglevel=3 scsi_mod.scsi_logging_level=0"
```

Save the file, then apply and reboot:

```bash
sudo update-grub
sudo reboot
```

**What these parameters do:**

| Parameter | Purpose |
|---|---|
| `hardened_usercopy=off` | Disables the hardened usercopy check that can panic the kernel under heavy ZFS + SMB I/O on Debian |
| `loglevel=3` | Suppresses verbose kernel messages; errors are still logged |
| `scsi_mod.scsi_logging_level=0` | Disables SCSI debug logging, reducing noise in system logs |
| `systemd.show_status=1` | Shows service start/stop status during boot |

---

## Step 5 — Install ZNAS

After the reboot, run the quick installer:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/macgaver/zfsnas-chezmoi/main/zfsnas-quickinstall-for-debian.sh)
```

The installer will:

1. Update `apt` package lists
2. Install `zfsutils-linux` if not present
3. Create the `zfsnas` system user
4. Download the latest binary to `/opt/zfsnas/zfsnas`
5. Write and enable the systemd service
6. Print the URL to open in your browser

Once it completes, open the setup wizard in your browser:

```
https://<vm-ip>:8443/setup
```

---

## First-run setup wizard

The wizard walks you through four steps:

### Step 1 — Prerequisites

Checks for required packages. Missing packages can be installed directly from the browser.

### Step 2 — Systemd service

Registers `zfsnas.service` so the portal starts automatically at boot.

### Step 3 — ZFS pool

- **Detect existing pools** — scans for importable pools and lets you import one with a single click
- **Create a new pool** — choose a VDEV type (Stripe / Mirror / RAIDZ1 / RAIDZ2), select the data disks you attached in Step 2, and optionally configure compression and dedup

### Step 4 — Admin account

Create the first administrator account. Choose a strong password — this account has full control over the system.

After setup the portal is available at:

```
https://<vm-ip>:8443
```

---

## Upgrading

### In-portal binary update

Go to **Settings → Binary Update**, click **Check for Updates**. If a newer release is available you can apply it in-place — the portal downloads the new binary and restarts the service.

### Manual upgrade

```bash
sudo systemctl stop zfsnas
sudo curl -Lo /opt/zfsnas/zfsnas https://github.com/macgaver/zfsnas-chezmoi/releases/latest/download/zfsnas-chezmoi
sudo chmod +x /opt/zfsnas/zfsnas
sudo systemctl start zfsnas
```
