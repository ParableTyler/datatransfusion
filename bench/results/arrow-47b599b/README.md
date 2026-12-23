# Projected scans with BloodyArrow 47b599b

Compared DataTransfusion `649ea17` with the Blood build that introduced this report. Both read the [same eight ClickBench shards](../../hits.sha256) and returned all 191,605 rows byte for byte in every pair.

```sql
SELECT RegionID, UserID FROM hits WHERE AdvEngineID <> 0
```

| Mode | Before | After | Faster pairs after |
| --- | ---: | ---: | ---: |
| Four local threads | 34.91 ms | 32.95 ms | 8 of 16 |
| Four managed TCP workers | 45.58 ms | 40.32 ms | 8 of 16 |

These are pooled medians of four alternating pairs followed by twelve more in each mode. Warmups are excluded. The one-minute load exceeded 100 on a 12-core host. Neither mode showed a consistent win. The scan now filters decoded columns through BloodyArrow, and TCP workers use its Flight splitting algorithm. This query does not exercise every new library API.

[Samples](samples.tsv) · [Per-run medians](summary.tsv) · [Commands, binary hashes and host load](metadata.tsv) · [Benchmark runner](../../lane/README.md)
