# Capacity Trends

## Overview

The Capacity Trend page provides long-term storage capacity charts for each pool and dataset. Unlike the 24-hour system dashboard, capacity data is stored for up to 5 years, allowing you to spot growth trends and plan storage upgrades.

Access via the **Overview → Capacity Trend** sidebar item.

---

## Controls

| Control | Description |
|---|---|
| **Pool/dataset selector** | Dropdown to select which pools and datasets to show |
| **Quick-select buttons** | "Pool + all datasets" buttons for fast multi-select |
| **Time range** | Day / Week / Month / Year / Since Data |

---

## Reading the chart

- **Stacked area chart** — pools and datasets shown as colored stacked areas
- **Dashed red ceiling line** — total usable capacity across selected pools (shows how close to full you are)
- When more than 6 datasets are selected, the smallest ones are grouped into an **"Other"** curve to keep the chart readable

### Chart patterns to watch for

| Pattern | What it might mean |
|---|---|
| Steady upward slope | Normal data growth |
| Sudden step increase | Large file import, dataset creation, or snapshot accumulation |
| Flat line | Dataset is at its quota limit |
| Downward step | Snapshot deletion or data removed |
| Ceiling line close to stacked area | Pool is near capacity — time to expand or add a pool |

---

## Data retention

Capacity data is stored at three levels of detail:

| Range | Resolution |
|---|---|
| Up to 1 week | 5-minute samples |
| Up to 1 month | 30-minute samples |
| Up to 5 years | Daily samples |

The data file (`config/capacity.rrd.json`) is self-capping — it never grows beyond approximately 10 MB even after 5 years of data for 10+ pools/datasets.
