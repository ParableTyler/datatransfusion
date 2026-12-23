# Benchmark report

**BloodyArrow 53d8fdb & Arrow sort-merge** · [Paired before/after and 8M-row sorted projection report](results/arrow-53d8fdb/README.md) matched every result across DataTransfusion (local and TCP), DuckDB, ClickHouse and Rust DataFusion. Under heavy load (`loadavg ~42`), projected scan medians stayed flat (`34.81 ms` vs `36.27 ms` locally, `7/10` faster; `35.54 ms` vs `35.16 ms` TCP, `6/10` faster), and the new 8M-row `ORDER BY ... LIMIT 20 OFFSET 5` ran in `47.01 ms` internal median across 4 TCP workers.

**BloodyArrow integration** · [Projection before and after the Arrow port](results/arrow-47b599b/README.md) matched every result. Each build won half the timed pairs in both modes.

**Distributed leaf and projection** · [Blood build 6556263](results/6556263/README.md) sped up projection against an early development build. Aggregate timings were mixed under high load.

**Aggregate correctness run** · [Native Blood build 1c2bea0](results/1c2bea0/README.md)
passed 144 full-result checks on aggregate unions and multiple distinct
counts. Four engines ran nine queries on eight million rows. The host was
under heavy load.

**Earlier correctness run** · [Native Blood build d11f854](results/d11f854/README.md)
passed 410 result checks on the original eight shards and a separate
single-file input. Timings were recorded under contention.

**Historical measurements below** · The [scaling run](results/scaling.tsv)
and [second synthetic run](results/synthetic-v2.tsv) used
`07a1ed7`.
The original four-engine tables used
`551f4ca`.
Both predate the later plan codec. The [standalone runner](lane/README.md) compares saved release builds.
See [physical plans and comparison scope](PLANS.md) for what the engines do.

The tables use the current DataTransfusion name. Archived TSVs retain the
original `bloodfusion` and `bloodfusion-local` engine keys.

All runs shared one Apple M4 Pro (12 CPU cores, 64 GiB) running macOS 27.0
arm64 and Blood 0.0.19 in release mode. **The Mac's load average exceeded
100 at times.** Scheduling delays and warm caches affect
these samples. The narrow workload and shared host make engine rankings and
speedup estimates unreliable.

## ClickBench subset

The first eight original Snappy-compressed
[ClickBench Parquet shards](https://datasets.clickhouse.com/hits_compatible/athena_partitioned/hits_0.parquet)
contain 8,000,000 rows, 23 row groups, and 1,278,255 distinct user IDs.
The source files are unchanged. These are five of the
[43 queries](https://github.com/ClickHouse/ClickBench/blob/main/duckdb/queries.sql),
numbered from one. The SQL uses aliases and adds ascending key tie breakers.
All five are integer aggregates. These development runs cover neither the
full ClickBench suite nor workloads such as joins and text search.

### Worker counts on one host · `07a1ed7`

The [scaling samples](results/scaling.tsv) cover 1, 2, 4 and 8 workers or
threads. The input stayed fixed at eight files. DataTransfusion used either
worker processes over loopback TCP (`datatransfusion`) or parallel tasks in
the coordinator (`datatransfusion-local`). The other engines used the indicated
thread or target partition settings. These settings do not enforce equal CPU
budgets. The run cannot establish how adding machines would affect latency.

The table shows **median milliseconds at four workers or threads** from
that run. The raw file includes every width. For example, Q16 over TCP
recorded 148.91, 372.52, 97.04 and 84.40 ms at successive widths. This
variation makes a single scaling factor misleading.

| Query | DataTransfusion TCP | DataTransfusion in process | ClickHouse | DuckDB | DataFusion |
| --- | ---: | ---: | ---: | ---: | ---: |
| Q2 · Filtered count | 2.23 | 1.50 | 11.00 | 9.00 | 8.00 |
| Q5 · Distinct users | 101.68 | 66.05 | 44.00 | 43.00 | 114.00 |
| Q8 · Counts by ad engine | 13.01 | 12.00 | 18.00 | 11.00 | 10.00 |
| Q9 · Distinct users by region, top 10 | 93.20 | 125.99 | 78.00 | 57.00 | 78.00 |
| Q16 · Users by hit count, top 10 | 97.04 | 87.27 | 66.00 | 58.00 | 71.00 |

### Original four-engine run · `551f4ca`

Median milliseconds with four DataTransfusion TCP workers. Each comparison
engine used four threads or target partitions. [Original samples](results/clickbench.tsv)

| Query | DataTransfusion | ClickHouse | DuckDB | DataFusion |
| --- | ---: | ---: | ---: | ---: |
| Q2 · Filtered count | **2.04** | 13.50 | 7.50 | 9.50 |
| Q5 · Distinct users | 115.36 | 89.50 | 75.00 | **64.00** |
| Q8 · Counts by ad engine | 12.63 | 12.00 | **9.50** | 18.50 |
| Q9 · Distinct users by region, top 10 | 89.89 | **49.00** | 51.00 | 73.00 |
| Q16 · Users by hit count, top 10 | 92.30 | 47.00 | **43.00** | 68.00 |

## Reproduce

Build the [DataTransfusion executable](../README.md#run-a-query) at the revision
of interest. Running these commands at HEAD produces a new measurement.
Place native binaries at the following locations relative to the
repository root. The output parsers target these versions.

| Path | Version |
| --- | --- |
| `.tools/engines/clickhouse` | [26.8.73.10 LTS](https://github.com/ClickHouse/ClickHouse/releases/tag/v26.8.73.10-lts) · local mode |
| `.tools/engines/duckdb` | [2.0.1](https://github.com/duckdb/duckdb/releases/tag/v2.0.1) |
| `.tools/engines/datafusion-cli` | [56.0.0](https://crates.io/crates/datafusion-cli/56.0.0) · stock Apache DataFusion |

The measured DataFusion executable came from the Homebrew arm64 bottle
(binary SHA-256 `67e84923ee087e33fcfb625d787a2f3a6b0a342730b3e1c8b1ab09da84e0d0ac`).
The following Apple Silicon example builds the same CLI version with Cargo.
Its compiler flags can differ. Rust is only needed if building this comparison
engine from source.

```sh
mkdir -p .tools/engines
(
  cd .tools/engines
  curl -fL https://github.com/duckdb/duckdb/releases/download/v2.0.1/duckdb-cli-osx-arm64.tar.gz -o duckdb.tar.gz
  echo '7809dc1ea9215db53f76bdd539e38186c2310b6a3b5800581bf65876048556aa  duckdb.tar.gz' | shasum -a 256 -c - && tar -xzf duckdb.tar.gz duckdb
  curl -fL https://github.com/ClickHouse/ClickHouse/releases/download/v26.8.73.10-lts/clickhouse-macos-aarch64 -o clickhouse
  echo '3b797739732d494b34f0f883aac33880afdb2c63016926a376f7dd6819776681  clickhouse' | shasum -a 256 -c - && chmod +x clickhouse && ./clickhouse local --version
)
cargo install --locked --version 56.0.0 datafusion-cli --root .tools/df
cp .tools/df/bin/datafusion-cli .tools/engines/
```

Start with an empty `bench/hits` directory. The download is about 1.2 GB.
The program uses every regular `.parquet` file in the directory. At
`07a1ed7`, `scale 8 15` rotates through 1, 2, 4 and 8 workers and collects
15 timed samples per setting. To test just one width, use `clickbench 4 15`.

```sh
mkdir -p bench/hits
for i in 0 1 2 3 4 5 6 7; do
  curl -fL --retry 3 "https://datasets.clickhouse.com/hits_compatible/athena_partitioned/hits_${i}.parquet" -o "bench/hits/hits_${i}.parquet" || break
done
shasum -a 256 -c bench/hits.sha256 && target/datatransfusion scale 8 15 > target/scaling.tsv
```

## Synthetic checks

For regression testing, the generator uses DuckDB COPY to write disjoint
ranges of signed integer events to 16 uncompressed V1 Parquet shards. These
have 10 million rows, 32 categories, 8,191 customers and row groups of up
to 65,536 rows.
The generator refuses to overwrite a non-empty `bench/data`.

```sh
target/datatransfusion generate 10000000 16
target/datatransfusion bench 4 15 > target/synthetic-v2.tsv
```

### Second synthetic run · `07a1ed7`

Median milliseconds at four workers or threads. [All samples](results/synthetic-v2.tsv)

| Query | DataTransfusion TCP | DataTransfusion in process | ClickHouse | DuckDB | DataFusion |
| --- | ---: | ---: | ---: | ---: | ---: |
| Sum | 4.73 | 4.57 | 27.00 | 12.00 | 19.00 |
| Filtered count and sum | 7.60 | 8.08 | 47.00 | 16.00 | 46.00 |
| Count and sum by category | 17.94 | 15.71 | 40.00 | 27.00 | 58.00 |
| Top 20 customers by filtered sum | 39.18 | 52.88 | 94.00 | 28.00 | 83.00 |
| Min, max, count in an ID range | 7.51 | 6.04 | 10.00 | 9.00 | 6.00 |

### Original synthetic run · `551f4ca`

Median milliseconds with four DataTransfusion TCP workers. Each comparison
engine used four threads or target partitions. [Original samples](results/synthetic.tsv)

| Query | DataTransfusion | ClickHouse | DuckDB | DataFusion |
| --- | ---: | ---: | ---: | ---: |
| Sum | **3.12** | 7.00 | 9.00 | 11.00 |
| Filtered count and sum | **4.95** | 31.00 | 10.00 | 14.50 |
| Count and sum by category | **12.68** | 26.00 | 18.50 | 20.00 |
| Top 20 customers by filtered sum | 27.93 | 60.00 | **19.50** | 23.00 |
| Min, max, count in an ID range | 10.11 | 8.00 | **5.00** | 5.50 |

## Timing and correctness

* [The harness at `07a1ed7`](https://github.com/ParableTyler/datatransfusion/blob/07a1ed72438fd64ef7db9f8c2a95479a806454c5/src/benchmark/bench.blood#L105-L157)
  ran one engine at a time and rotated the order of engines and widths.
  Each query, mode and width got five blocks, each with one excluded warmup
  and three measured runs. The scaling file contains 1,500 timed samples
  and the synthetic file contains 375. Including warmups, the harness
  checked 2,500 results. DataTransfusion workers stayed up for the suite. Each
  external engine used a fresh CLI session per block.
* At `551f4ca`, the runner used `clickbench 4 12` and `bench 4 12`. Each used
  four blocks of one warmup and three timed runs across four engines. Both suites together recorded
  480 timed samples and checked 640 results including warmups.
* DataTransfusion measures wall time from SQL parsing through TSV construction,
  including file listing, schema resolution, worker RPC and merging. Worker
  startup and printing are outside the timer. The external engines report
  their own query times after table registration. Those clocks cover
  slightly different output work and round to 1 ms. The raw files express
  all samples in nanoseconds for convenience.
* The harness compares the complete ordered TSV result across all runs,
  including warmups. Any mismatched value, failed process or missing sample
  aborts the report. The full-suite files retain timings only. An offline
  check verified the sample counts and recomputed every reported median.

## Optimization experiments

### Distinct users on Q5

The [paired Q5 samples](results/primitive-distinct.tsv) compare `551f4ca`
with a development build that added the primitive distinct accumulator
before the in-process execution changes. The builds alternated first
position over 20 pairs. Every execution used fresh workers with startup
excluded. All 40 outputs were 1,278,255. Median time was 140.40 ms on
the baseline and 72.87 ms on the development build. The latter recorded
the lower time in all 20 pairs. This observation applies to Q5 on this
sample.

### Earlier grouping and top-K changes

[Alternating samples](results/optimization.tsv) preserve an earlier comparison
of development builds on this host. For each query the release executables
ran in alternating order for ten pairs after warmup. Each measurement used
four fresh workers and excluded startup. All 40 pairs returned identical TSV.
The before and after executables predate the final schema adaptation change.
These are historical observations and the intermediate binaries are not
versioned.

| Query | Before, ms | After, ms | Faster pairs |
| --- | ---: | ---: | ---: |
| Synthetic category totals | 52.10 | 14.69 | 10/10 |
| Synthetic top 20 | 48.23 | 27.65 | 10/10 |
| ClickBench Q8 | 12.04 | 12.28 | 5/10 |
| ClickBench Q16 | 407.59 | 63.96 | 10/10 |

The synthetic comparison spans dense grouping, binary exchange and top-K
changes. The ClickBench comparison isolates the revision with compact grouped
counts and bounded top-K. Q16 improved by 6.4× between the two DataTransfusion
builds. Q8 had no consistent improvement.
