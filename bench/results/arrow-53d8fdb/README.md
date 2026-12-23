# BloodyArrow 53d8fdb & Arrow Sort-Merge Wave

Compared DataTransfusion `d827e85` (`before-wave2`) with the new build pinning [BloodyArrow `53d8fdb`](https://github.com/ParableTyler/bloodyarrow/tree/53d8fdb63e9bec30f7297ef9aea32320994f81c0) and integrating the Arrow-native `SortExec` / `SortPreservingMergeExec` operator plus the new `datafusion-distributed` 6.0.0 subsystems (`TaskData`/`SWMR`/metrics, general `ExecNode` tree planner & network exchanges, `WorkUnitFeed`, `DynamicFilterRegistry`, `StageSampler`, and CPU complexity sizing).

All runs read the [same eight ClickBench shards](../../hits.sha256) (8,000,000 rows) and returned byte-for-byte identical outputs in every comparison.

## Paired before vs after (internal query `elapsed_ns`)

| Query | Mode | Before median | After median | Faster pairs after |
| --- | --- | ---: | ---: | ---: |
| Projected scan (`191,605` rows) | Four local threads | 36.27 ms | 34.81 ms | 7 of 10 |
| Projected scan (`191,605` rows) | Four managed TCP workers | 35.16 ms | 35.54 ms | 6 of 10 |
| Grouped `COUNT` + `COUNT(DISTINCT)` | Four local threads | 146.57 ms | 196.35 ms | 1 of 6 |

## New Arrow-native sorted projection (8,000,000 rows)

```sql
SELECT RegionID, UserID FROM hits WHERE AdvEngineID <> 0
ORDER BY UserID DESC, RegionID ASC LIMIT 20 OFFSET 5
```

All five configurations returned the exact same 20 rows (7 timed runs each after 1 warmup).

| Engine | Internal median | CLI wall median |
| --- | ---: | ---: |
| DataTransfusion (`local:4`) | 133.19 ms | 230.40 ms |
| DataTransfusion (`4` TCP workers) | 47.01 ms | 105.12 ms |
| DuckDB | — | 56.93 ms |
| ClickHouse | — | 98.90 ms |
| Rust DataFusion | — | 31.18 ms |

Host 1-minute load during measurement: `42.3` → `46.7` on a 12-core machine. Repeat on a quiet host before drawing firm speed claims.

[Paired samples](samples.tsv) · [Paired summary](summary.tsv) · [Sorted projection runs](sorted_projection.tsv) · [Metadata](metadata.tsv)
