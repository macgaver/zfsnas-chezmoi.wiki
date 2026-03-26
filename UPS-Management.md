# UPS Management

## Overview

ZFS NAS Portal integrates with **Network UPS Tools (NUT)** to monitor an attached UPS (Uninterruptible Power Supply) and automatically shut down the server when battery thresholds are reached.

The UPS feature is optional. It is installed from the **Prerequisites** tab and does not affect the portal if not enabled.

---

## Prerequisites

Install NUT from the **Prerequisites** tab, or manually:

```bash
sudo apt-get install nut nut-client nut-server
```

Once installed, the UPS widget appears in the portal's top bar (left of the theme selector).

---

## Setup

### Step 1 — Auto-detect your UPS

1. Go to **Settings → UPS**
2. Click **Scan for UPS devices**

The portal runs `sudo nut-scanner -C -N` (USB/HID fast scan) or `sudo nut-scanner -a -t 2` (full scan with 2-second timeout) and lists detected devices.

### Step 2 — Configure

In the UPS Settings panel:

| Field | Description |
|---|---|
| **UPS name** | Logical name for the UPS in NUT (e.g. `myups`) |
| **Driver** | NUT driver (e.g. `usbhid-ups`, `apcsmart`) — auto-detected from scan |
| **Port** | Device path (e.g. `auto`, `/dev/ttyS0`) — auto-detected |
| **Description** | Human-readable label |

Click **Apply** to write the NUT config files (`/etc/nut/nut.conf`, `ups.conf`, `upsd.conf`, `upsd.users`, `upsmon.conf`) and start the NUT services.

### Step 3 — Set shutdown policy

Configure when the portal should shut down the server:

| Threshold | Description |
|---|---|
| **Battery %** | Shut down when battery drops below this percentage |
| **Runtime remaining (s)** | Shut down when estimated runtime drops below this value |
| **Grace period (s)** | Wait this many seconds after threshold is breached before issuing shutdown |

The most conservative threshold triggers first (whichever is reached first — battery % or runtime).

---

## Top bar battery widget

When NUT is running and a UPS is configured, a compact battery widget appears in the top bar showing:

- Battery percentage (color-coded: green / yellow / red)
- Charging / on battery / online indicator
- Load percentage

Click the widget to open the full UPS settings panel.

---

## UPS metrics panel

The full settings panel shows:

| Metric | NUT variable |
|---|---|
| Battery charge % | `battery.charge` |
| Battery runtime | `battery.runtime` |
| Input voltage | `input.voltage` |
| Output voltage | `output.voltage` |
| Load % | `ups.load` |
| UPS status | `ups.status` |
| Temperature | `ups.temperature` (if supported) |

Plus a visual battery gauge showing the current charge level.

---

## Shutdown watcher goroutine

`StartUPSShutdownWatcher` runs in the background and polls the UPS every 10 seconds. When thresholds are breached:

1. The grace period countdown begins
2. An alert is dispatched to all configured alert targets
3. After the grace period, the portal calls `/sbin/shutdown -h +0`

> **Note:** The shutdown command requires polkit permission for the `zfsnas` service account (standard on Ubuntu 22.04+), or you can add `/sbin/shutdown -h +0` to the sudoers whitelist. See [Security](Security) for details.

---

## NUT configuration files written by the portal

| File | Purpose |
|---|---|
| `/etc/nut/nut.conf` | NUT mode (`netserver`) |
| `/etc/nut/ups.conf` | UPS driver, port, and description |
| `/etc/nut/upsd.conf` | NUT daemon listen address |
| `/etc/nut/upsd.users` | `upsmon` user credentials |
| `/etc/nut/upsmon.conf` | Monitoring config with shutdown command |

All files are owned `root:nut` with `640` permissions.

---

## Service control

| Operation | API |
|---|---|
| Start NUT | `POST /api/ups/service {"action":"start"}` |
| Stop NUT | `POST /api/ups/service {"action":"stop"}` |
| Restart NUT | `POST /api/ups/service {"action":"restart"}` |
| Get UPS status | `GET /api/ups/status` |
| Get UPS config | `GET /api/ups/config` |
| Update UPS config | `PUT /api/ups/config` |

---

## Uninstalling NUT

Go to **Settings → UPS → Uninstall**. The portal:

1. Stops and disables `nut-server` and `nut-client`
2. Runs `apt-get purge nut nut-client nut-server`
3. Removes `/etc/nut/` and the systemd drop-in directories

---

## UPS RRD

UPS battery metrics are sampled every 5 minutes by `ups_rrd_collector.go` and stored in a separate ring buffer. These are displayed in the UPS settings panel as a mini time-series chart.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| UPS not detected | Try **Full Scan** instead of USB-only; check USB cable and `dmesg` for HID events |
| NUT services fail to start | Check `/var/log/syslog` for NUT errors; verify the driver name and port |
| Battery widget not showing | Ensure NUT is running and `upsc <upsname>` returns data |
| Shutdown not triggered | Verify polkit permission for `zfsnas` user; check shutdown watcher logs |
| Wrong battery percentage | Some UPS models require calibration; check the driver's documentation |

### Useful manual commands

```bash
# List detected UPS devices
sudo nut-scanner -C -N

# Query UPS status (replace 'myups' with your UPS name)
upsc myups

# List all NUT variables for your UPS
upsc myups | grep battery

# Check NUT service status
systemctl status nut-server nut-client
```
