# Aggregate unions and distinct counts on eight million rows

DataTransfusion `1c2bea0e6da59937d0f3ccd41f8b7437bed7fd2e` passed all nine
queries locally and over loopback TCP. Every ordered result matched DuckDB
2.0.1, ClickHouse local 26.8.73.10 with `uniqExact` and DataFusion CLI 56.0.0.
Each query and mode had one warmup and one timed observation per engine.
The [144 observations](raw.tsv) include the warmups. Empty metrics fields
are shown as `n/a`. The [timings](verified.tsv) omit warmups. The
[ordered result digests](ordered-results.tsv) identify the complete TSVs
that were compared byte for byte for the timed executions.

The 12-core host had a one-minute load average of 52.74 to 58.11 across
the run boundaries. The engines also have different timer scopes and
precision. Use this run to verify results. It cannot establish a speedup.

## Separate timing runs on the partial engine

These observations apply to `1c2bea0`, before the task metrics and
distributed leaf ports. They cover five integer aggregate queries on the
eight shards. They do not measure a complete DataFusion port.

- [Engine samples](engine-samples.tsv) contain 275 timed executions over
  five queries and five engine configurations. Each configuration ran
  11 times per query in five rotated blocks with one excluded warmup per
  block. All 400 results matched. The one-minute load was 20.55 at the
  start and 19.82 at the end.
- [Alternating release pairs](release-pairs.tsv) compare `07a1ed7` and
  `1c2bea0` in separate, fresh processes. Pair zero is the warmup for
  each query. All 90 results matched. The one-minute load was 19.82 at
  the start and 21.36 at the end.
- [Exact queries](queries.sql) and [quartiles](quartiles.tsv) use the
  same Q2, Q5, Q8, Q9 and Q16 identifiers as the [scaling report](../../README.md).
  The two runs use different process lifetimes. The external engines
  report milliseconds on their own query timers. DataTransfusion measures
  from SQL parsing through TSV construction, excluding worker startup
  and printing. No outliers were removed.

Run from the repository root using the [release runner](../../lane/README.md)
and both archived releases. The 12-core machine was shared throughout.

```sh
lane="$PWD/.tools/benchmark-lane"
nice -n 10 "$lane/lane" clickbench new-perf11 1c2bea0 4 11
nice -n 10 "$lane/lane" compare new-paired8 07a1ed7 1c2bea0 local:4 8
```

## Reproducing the inputs

Use the [eight ClickBench shards](../../README.md#reproduce) checked against
[the manifest](../../hits.sha256). The Blood 0.0.19 release build from a
clean Git archive had SHA-256
`b8d14f82a26ce19069f27711afc6a53119a176767dab4a1285b44a1393f43ebf`. Run each query
with four slots and a one-byte scan budget. The five-input plan assigns
two children to the first slot and produces five scans. All the other
plans produced four. For example, after setting `sql` to a query below, run

```sh
shasum -a 256 -c bench/hits.sha256
target/datatransfusion explain bench/hits 4 "$sql" 1
target/datatransfusion query bench/hits local:4 "$sql" 1
target/datatransfusion query bench/hits 4 "$sql" 1
```

For the comparison engines register the same shards as `hits` and use
four threads or target partitions. For ClickHouse enclose the UNION ALL
inputs in `SELECT * FROM (...)` before the final ORDER BY to give the
whole union the same sorting and pagination as the other engines.

## Frozen SQL

The previous release `f7396b4` rejected all four UNION ALL statements.
The earlier `d11f854` release rejected all five multi-distinct statements.
The comparison engines agreed on the reference answers before each
candidate was run.

### duplicates2

```sql
SELECT AdvEngineID, COUNT(*) AS n, COUNT(*) AS n_copy
FROM hits WHERE AdvEngineID <> 0 GROUP BY AdvEngineID
UNION ALL
SELECT AdvEngineID, COUNT(*) AS n, COUNT(*) AS n_copy
FROM hits WHERE AdvEngineID <> 0 GROUP BY AdvEngineID
ORDER BY n_copy DESC, AdvEngineID ASC
LIMIT 9 OFFSET 1;
```

### page5

```sql
SELECT AdvEngineID, MIN(RegionID) AS first_region, COUNT(*) AS n, COUNT(*) AS n_copy
FROM hits WHERE RegionID < 100 GROUP BY AdvEngineID
UNION ALL
SELECT AdvEngineID, MIN(RegionID) AS first_region, COUNT(*) AS n, COUNT(*) AS n_copy
FROM hits WHERE RegionID >= 100 AND RegionID < 200 GROUP BY AdvEngineID
UNION ALL
SELECT AdvEngineID, MIN(RegionID) AS first_region, COUNT(*) AS n, COUNT(*) AS n_copy
FROM hits WHERE RegionID >= 200 AND RegionID < 300 GROUP BY AdvEngineID
UNION ALL
SELECT AdvEngineID, MIN(RegionID) AS first_region, COUNT(*) AS n, COUNT(*) AS n_copy
FROM hits WHERE RegionID >= 300 AND RegionID < 1000 GROUP BY AdvEngineID
UNION ALL
SELECT AdvEngineID, MIN(RegionID) AS first_region, COUNT(*) AS n, COUNT(*) AS n_copy
FROM hits WHERE RegionID >= 1000 GROUP BY AdvEngineID
ORDER BY n_copy DESC, AdvEngineID ASC, first_region ASC
LIMIT 16 OFFSET 2;
```

### regions2

```sql
SELECT RegionID, COUNT(*) AS n, COUNT(DISTINCT UserID) AS users, MIN(AdvEngineID) AS first_engine
FROM hits WHERE AdvEngineID = 0 GROUP BY RegionID
UNION ALL
SELECT RegionID, COUNT(*) AS ad_hits, COUNT(DISTINCT UserID) AS ad_users, MIN(AdvEngineID) AS ad_engine
FROM hits WHERE AdvEngineID <> 0 GROUP BY RegionID
ORDER BY users DESC, n DESC, RegionID ASC, first_engine ASC
LIMIT 20 OFFSET 5;
```

### segments3

```sql
SELECT MIN(AdvEngineID) AS first_engine, COUNT(*) AS n, COUNT(DISTINCT RegionID) AS regions, COUNT(*) AS n_copy
FROM hits WHERE AdvEngineID = 0
UNION ALL
SELECT MIN(AdvEngineID) AS first_engine, COUNT(*) AS n, COUNT(DISTINCT RegionID) AS regions, COUNT(*) AS n_copy
FROM hits WHERE AdvEngineID = 2
UNION ALL
SELECT MIN(AdvEngineID) AS first_engine, COUNT(*) AS n, COUNT(DISTINCT RegionID) AS regions, COUNT(*) AS n_copy
FROM hits WHERE AdvEngineID > 2
ORDER BY regions DESC, n_copy DESC, first_engine ASC;
```

### grouped2

```sql
SELECT AdvEngineID,
       COUNT(DISTINCT UserID) AS users,
       COUNT(DISTINCT RegionID) AS regions
FROM hits
GROUP BY AdvEngineID
ORDER BY regions DESC, users DESC, AdvEngineID ASC;
```

### grouped3

```sql
SELECT RegionID,
       COUNT(DISTINCT CounterID) AS counters,
       COUNT(DISTINCT AdvEngineID) AS engines,
       COUNT(DISTINCT UserID) AS users
FROM hits
GROUP BY RegionID
ORDER BY users DESC, counters DESC, engines DESC, RegionID ASC
LIMIT 20;
```

### repeated

```sql
SELECT AdvEngineID,
       COUNT(DISTINCT UserID) AS users,
       COUNT(*) AS n,
       COUNT(DISTINCT RegionID) AS regions,
       SUM(RegionID) AS region_sum,
       COUNT(DISTINCT UserID) AS users_again
FROM hits
WHERE AdvEngineID <> 0
GROUP BY AdvEngineID
ORDER BY users_again DESC, regions DESC, AdvEngineID ASC;
```

### scalar2

```sql
SELECT COUNT(DISTINCT UserID) AS users,
       COUNT(DISTINCT RegionID) AS regions
FROM hits;
```

### scalar3

```sql
SELECT COUNT(DISTINCT AdvEngineID) AS engines,
       COUNT(DISTINCT UserID) AS users,
       COUNT(DISTINCT CounterID) AS counters
FROM hits;
```
