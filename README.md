> **Upstream Provenance & License Notice**: Original author: **xiaoyangyyy (GitHub)**; original source: https://github.com/xiaoyangyyy/fao-desert-locust; original license: **No License Specified (All Rights Reserved / LICENSE=NONE)**. Processing by Open Data Benchmarks: converted source files into columnar ZSTD Parquet / UTF-8 CSV and added schema documentation. No ownership is claimed; the original upstream license governs all use and redistribution.

# FAO Global Desert Locust Field Observations Dataset (2004–2025, 1.08M+ Records)

> Over 1.08 million FAO desert locust field observations (swarms, bands, adults, hoppers, 2004–2025) converted from SQLite to ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-1,088,524-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`1,088,524` total rows, `31.1 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/fao-desert-locust-observations/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `fao_desert_locust_shards.parquet` | 135 | 0.00 MB | [Download Parquet](https://github.com/open-data-benchmarks/fao-desert-locust-observations/ |
| `fao_desert_locust_observations.parquet` | 1,088,389 | 31.05 MB | [Download Parquet](https://github.com/open-data-benchmarks/fao-desert-locust-observations/ |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `fao_desert_locust_shards.parquet` | 135 | 0.00 MB | shard_id, year, locust_type, part, expected |
| `fao_desert_locust_observations.parquet` | 1,088,389 | 31.05 MB | shard_id, Report_ID, Day, Obs_Date, Year |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/fao-desert-locust-observations/releases/download/v2026.12/fao_desert_locust_shards.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("fao_desert_locust_shards.parquet")
```

## Schema Preview (`fao_desert_locust_shards.parquet`)

| Column | Parquet Type |
| --- | --- |
| `shard_id` | `VARCHAR` |
| `year` | `VARCHAR` |
| `locust_type` | `VARCHAR` |
| `part` | `VARCHAR` |
| `expected` | `BIGINT` |
| `rows` | `BIGINT` |
| `done` | `BIGINT` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-locust-d&utm_source=github&utm_medium=dataset&utm_campaign=fao-desert-locust-observations) for structured `googlemaps` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/fao-desert-locust and original public open records) and enriched with reproducible refresh tooling._
