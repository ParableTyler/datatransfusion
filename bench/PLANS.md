# What the engine comparison measures

The local test uses the DuckDB 2.0.1 CLI, stock Apache DataFusion 56.0.0,
ClickHouse local 26.8.73.10 and two modes of DataTransfusion. Each reads the same
eight files. The reference engine is stock DataFusion. The test does not run
DataFusion Distributed, DuckDB Scales or Hardcharger.

## What each engine does

These observations come from the actual physical plans for the [benchmark
SQL](../src/benchmark/bench.blood). Use the commands below to inspect Q16.

```sh
sql='SELECT UserID, COUNT(*) AS n FROM hits GROUP BY UserID ORDER BY n DESC, UserID LIMIT 10'
.tools/engines/duckdb -no-agent -no-init -batch -c "
  SET threads=4;
  CREATE VIEW hits AS SELECT * FROM read_parquet('bench/hits/*.parquet');
  EXPLAIN $sql;"
DATAFUSION_SQL_PARSER_ENABLE_IDENT_NORMALIZATION=false TOKIO_WORKER_THREADS=4 \
  DATAFUSION_EXECUTION_TARGET_PARTITIONS=4 .tools/engines/datafusion-cli --format tsv -c "
  CREATE EXTERNAL TABLE hits STORED AS PARQUET LOCATION 'bench/hits/';
  EXPLAIN $sql;"
target/datatransfusion explain bench/hits 4 "$sql" 1
target/datatransfusion query bench/hits local:4 "$sql" 1
target/datatransfusion query bench/hits 4 "$sql" 1
```

* **Filtered count (Q2).** DataTransfusion calls Blood's
  [Parquet filter and sum kernel](https://github.com/anomalyco/blood/blob/2d107f137191b2c89b36998034017627a48fbf34/pkg/parquet/reader.blood#L185).
  It prunes row groups, applies predicates to a bitset and counts set bits.
  This avoids building full result columns. The grouping queries exercise
  BloodyArrow instead. The small SQL surface gives DataTransfusion opportunities
  to specialize. The Q2 result tells us little about joins or string queries.
* **Distinct users (Q5).** DuckDB groups the IDs, then counts them. Stock
  DataFusion also groups IDs, hash repartitions, finalizes groups in parallel
  and combines partial counts. DataTransfusion uses DataFusion's primitive
  accumulator algorithm. It merges worker sets at the coordinator. That
  final merge is serial and its cost grows with distinct values. This is a
  difference in the physical plan even though the results match.
* **Top users (Q16).** DuckDB's plan is a projected scan, hash grouping and
  Top N. Its [radix partitioned hash table](https://github.com/duckdb/duckdb/blob/8d78114e90a53823803660bf821f6073ac87da8c/src/execution/radix_partitioned_hashtable.cpp#L1079-L1129)
  lets threads finalize separate partitions. DataFusion uses partial
  aggregation, hash repartition, final aggregation, per-partition TopK
  and a sort-preserving merge. Both engines bound the sort, so the presence
  of a Top K operator alone cannot explain a timing difference.
* **DataTransfusion's exchange.** Both modes compute partial groups, repartition
  them by user ID and merge complete counts before selecting the ten best
  entries per partition. The in-process mode passes typed data in memory.
  The TCP mode sends 17 bytes for each partial count to the coordinator,
  which partitions and sends it again. With 1,321,458 partial counts at
  four workers, that is 44,929,572 bytes before framing and overhead, even
  though the result has only ten rows. Timing differences include process
  scheduling and memory allocation, as well as transport.

The plans describe work. They cannot assign a time saving to an individual
DuckDB or DataFusion optimization. A useful follow-up is to partition partial
states at the producer and time how much coordinator work remains. A second
is to compare the current exact distinct merge with a partitioned plan that
sends equal values to the same reducer and sums the resulting disjoint counts.

## What the published benchmarks actually compare

* [Apache DataFusion's November 2024 ClickBench report](https://datafusion.apache.org/blog/2024/11/18/datafusion-fastest-single-node-parquet-clickbench/)
  reported a warm-run win over DuckDB on one c6a.4xlarge with 100 partitioned
  files. DuckDB was slightly ahead cold. The leaderboard snapshot used
  [DataFusion results from 2024](https://github.com/ClickHouse/ClickBench/blob/cca2035edab3b8bfe7ede909f56dcba2109ac1a3/datafusion/results/partitioned.json)
  and [DuckDB results from 2023](https://github.com/ClickHouse/ClickBench/blob/cca2035edab3b8bfe7ede909f56dcba2109ac1a3/duckdb-parquet/results/c6a.4xlarge.json).
* [DataFusion Distributed](https://github.com/datafusion-contrib/datafusion-distributed#benchmarks)
  reports 42 seconds for the 19 common TPC-H SF100 queries, compared with
  261 seconds for Spark and 93 seconds for Trino. Each used twelve c5n.2xlarge
  machines. DuckDB is absent from that comparison.
* [DuckDB Scales](https://duckdb.org/2026/12/01/duckdb-scales.html) was
  announced in Amazon Athena preview, with open source planned for H1 2027.
  [DuckLabs](https://ducklabs.com/news/2026/12/01/duckdb-scales/) reports
  37.5, 21.1 and 11.1 seconds for TPC-H SF100,000 Q1 at 64, 128 and 256
  workers. That is 3.38× for a 4× increase in workers. The extension can
  start with local execution for small queries. Distributed stages exchange
  files in object storage and can retry failed work.
* [Hardcharger 2.15.2](https://github.com/gizmodata/hardcharger/blob/v2.15.2/docs/distributed.md#performance)
  is a separate open-source distributed DuckDB implementation. Its authors
  report 675.8 to 105.6 seconds, or 6.4×, going from one to eight
  m8gd.8xlarge machines on a TPC-H-derived SF1000 suite. The stock DuckDB
  comparison used different hardware.

These workloads, scales and machines differ. A cluster comparison would
need identical input and queries, matching compute and storage budgets, and
verification that each system actually ran the distributed plan.
