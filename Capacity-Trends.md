# Capacity Trends

## Overview

The Capacity Trend page provides long-term storage capacity charts for each pool and dataset. Unlike the 24-hour system dashboard, the capacity RRD stores data for up to 5 years, allowing you to spot growth trends and plan storage upgrades.

Data is stored in `config/capacity.rrd.json`.

---

## Data collection

A background goroutine polls ZFS capacity every 5 minutes using `zfs list` and stores the results in a 3-tier ring buffer.

### Ring buffer tiers

| Tier | Resolution | Retention | Total slots |
|---|---|---|---|
| Fine | 5 minutes | 1 week | 2,016 |
| Medium | 30 minutes | 1 month | 1,440 |
| Coarse | 1 day | 5 years | 1,825 |

Each slot stores **min/avg/max** for every series, so you can see how capacity fluctuated within a time period.

### Series naming

| Name pattern | Description |
|---|---|
| `pool:<name>:used` | Pool used space in bytes |
| `pool:<name>:avail` | Pool available space in bytes |
| `pool:<name>:usable` | Pool usable space (avail + used) |
| `pool:<name>:compratio` | Pool-wide compression ratio |
| `ds:<pool>/<path>:used` | Dataset used space |
| `ds:<pool>/<path>:avail` | Dataset available space |
| `ds:<pool>/<path>:quota` | Dataset quota |
| `ds:<pool>/<path>:compratio` | Dataset compression ratio |

---

## Capacity Trend page

Access via the **Overview → Capacity Trend** sidebar item.

### Controls

| Control | Description |
|---|---|
| **Pool/dataset selector** | Blue dropdown to select which pools and datasets to show |
| **Quick-select buttons** | "Pool + all datasets" buttons for fast multi-select |
| **Time range** | Since Data / Day / Week / Month / Year |

### Chart elements

- **Stacked area chart** — pools and datasets shown as colored stacked areas (Chart.js)
- **Dashed red ceiling line** — usable capacity summed across selected pools (helps visualize how close to full you are)
- **>6 dataset rule** — when more than 6 datasets are selected, the smallest ones are aggregated into an "Other" curve to keep the chart readable

### Time range selection

| Range | Uses which RRD tier |
|---|---|
| Day | Fine (5-min) |
| Week | Fine (5-min) |
| Month | Medium (30-min) |
| Year | Coarse (daily) |
| Since Data | Auto-selects based on data age |

### "Since Data" range

The `GET /api/capacity/oldest` endpoint returns the timestamp of the oldest data point available. The frontend uses this to set the chart's left boundary when "Since Data" is selected.

---

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/capacity/series` | List all available series (pools and datasets) |
| `GET` | `/api/capacity/data` | Query data for selected series and time range |
| `GET` | `/api/capacity/oldest` | Timestamp of the oldest data point |

### Query parameters for `/api/capacity/data`

| Parameter | Description |
|---|---|
| `series` | Comma-separated list of series names |
| `from` | Unix timestamp (start of range) |
| `to` | Unix timestamp (end of range) |
| `resolution` | `fine`, `medium`, or `coarse` |

---

## Storage usage

`config/capacity.rrd.json` grows as data accumulates:

| Period | Approximate file size |
|---|---|
| 1 week | ~500 KB (10 pools/datasets) |
| 1 month | ~2 MB |
| 5 years | ~10 MB |

The file is self-capping: old slots are overwritten as the ring buffer fills.

---

## Interpreting the chart

| Pattern | What it might mean |
|---|---|
| Steady upward slope | Normal data growth |
| Sudden step increase | Large file import, dataset creation, or snapshot accumulation |
| Flat line | Dataset is at its quota limit |
| Downward step | Snapshot deletion, dataset compression, or data deletion |
| Ceiling line close to stacked area | Pool is near capacity — time to expand or add a pool |
