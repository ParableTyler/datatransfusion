# Native Blood scan and shuffle checks

The [release binary](suite-metadata.tsv) for `d11f854` passed 410 full
result checks. One-minute load ranged from 24.35 to 33.96 on a 12-core
Apple M4 Pro. These timings are useful for identifying queries to profile.
Repeat them on an idle machine before claiming an engine ranking or a
speedup. See the [verified medians and counts](verified.tsv).

## Eight original ClickBench shards

The [four-engine run](suite-samples.tsv) used width four. Five queries
ran in each of five configurations, with five warmups and five timed
observations each. The configurations were DataTransfusion in-process,
DataTransfusion TCP, DuckDB, ClickHouse local and stock Rust DataFusion CLI.
All 250 results agreed. See [installation and timing scopes](../../README.md)
and the [runner](../../lane/README.md). Run from the repository root with
the eight original shards and the saved release.

```sh
.tools/benchmark-lane/lane clickbench repeat-suite d11f854 4 5
```

## One file with 122 row groups

DuckDB 2.0.1 projected the same eight million rows into a new Snappy
file and added an ordinal column. Create the directory
`.tools/benchmark-lane/rowgroups/data` and run this SQL from the project
root before comparing the [file digest](rowgroups-local1-metadata.tsv).

```sql
-- Run from the repo root with DuckDB 2.0.1. Preserve the eight shard order.
SET threads = 1;
SET preserve_insertion_order = true;
COPY (
    SELECT (row_number() OVER () - 1)::BIGINT AS probe_id,
           AdvEngineID::INTEGER AS AdvEngineID,
           RegionID::INTEGER AS RegionID,
           UserID::BIGINT AS UserID
    FROM read_parquet(['bench/hits/hits_0.parquet', 'bench/hits/hits_1.parquet',
                       'bench/hits/hits_2.parquet', 'bench/hits/hits_3.parquet',
                       'bench/hits/hits_4.parquet', 'bench/hits/hits_5.parquet',
                       'bench/hits/hits_6.parquet', 'bench/hits/hits_7.parquet'])
) TO '.tools/benchmark-lane/rowgroups/data/hits.parquet'
  (FORMAT PARQUET, ROW_GROUP_SIZE 65536, COMPRESSION SNAPPY,
   PARQUET_VERSION V1, DICTIONARY_SIZE_LIMIT 0);
```

The [one-scan](rowgroups-local1-samples.tsv) and [four-scan](rowgroups-local4-samples.tsv)
runs compared local DataTransfusion against DataFusion CLI 56.0.0 at the same
width. Both engines ran eight queries at each width. Each had one warmup
and four measured runs, alternating which engine went first. Empty DataFusion
metrics fields are marked `n/a`. All 160 results
agreed. The two widths were measured separately. See the
[width-four environment](rowgroups-local4-metadata.tsv). File layout, timing
scope and process reuse differ from the eight-shard run.

DataTransfusion used a fresh `query DIR local:N SQL 1` process per observation.
The last argument requested maximum scan parallelism. The timer excludes
process startup. DataFusion used a fresh CLI, set Tokio worker threads and
target partitions to the requested width, registered the same Parquet
directory as `hits` and reported the query time to millisecond resolution.
The five ordered ClickBench statements are in the
[comparison package](../../lane/compare.blood). The other three queries
check complete coverage, a boundary and the final row group.

```sql
SELECT COUNT(*) AS n, SUM(probe_id) AS s, MIN(probe_id) AS lo, MAX(probe_id) AS hi FROM hits;
SELECT COUNT(*) AS n, SUM(probe_id) AS s FROM hits WHERE probe_id >= 65533 AND probe_id < 65539;
SELECT COUNT(*) AS n, SUM(probe_id) AS s FROM hits WHERE probe_id >= 7941966;
```
