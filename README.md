# Top Twitch Streamers Watch-Time & Audience Growth Dataset

> Performance metrics for top 1,000 Twitch streamers (watch time, peak viewers, followers gained, language) — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-1,000-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`1,000` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/top-twitch-streamers-metrics-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `twitchdata-update.parquet` | 1,000 | 0.04 MB | [Download Parquet](https://github.com/everyinfra/top-twitch-streamers-metrics-dataset/rele |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `twitchdata-update.parquet` | 1,000 | 0.04 MB | Channel, Watch time(Minutes), Stream time(minutes), Peak viewers, Average viewers |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/top-twitch-streamers-metrics-dataset/releases/download/v2026.12/twitchdata-update.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("twitchdata-update.parquet")
```

## Schema Preview (`twitchdata-update.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Channel` | `VARCHAR` |
| `Watch time(Minutes)` | `VARCHAR` |
| `Stream time(minutes)` | `VARCHAR` |
| `Peak viewers` | `VARCHAR` |
| `Average viewers` | `VARCHAR` |
| `Followers` | `VARCHAR` |
| `Followers gained` | `VARCHAR` |
| `Views gained` | `VARCHAR` |
| `Partnered` | `VARCHAR` |
| `Mature` | `VARCHAR` |
| `Language` | `VARCHAR` |

## Weekly Rolling Snapshots & Live API Extension

We refresh this repository on a recurring schedule via GitHub Actions. If your pipeline needs real-time or custom-filtered records beyond the static release, run `scripts/fetch_latest.py` with an [EveryInfra API key](https://everyinfra.com/?ref=g3-gh-twitch-c&utm_source=github&utm_medium=dataset&utm_campaign=top-twitch-streamers-metrics-dataset) (Track live Twitch, YouTube, and TikTok streamer analytics across 156 platforms (1,595 APIs) via EveryInfra.).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset aayushmishra1512/twitchdata and original public platform records) and enriched with reproducible refresh tooling._
