# Benchmark report

Run on an Apple M4 Pro (12 CPU cores, 64 GiB), macOS 27.0 arm64, using
Blood 0.0.19 in release mode. Four local BloodFusion worker processes plus
the coordinator used TCP loopback. The comparison CLIs used four threads
or target partitions. All read the same files on one host.

**Lowest recorded medians** · BloodFusion led on filtered count and stock
DataFusion on exact distinct users. DuckDB led on the ad-engine grouping and
top users. ClickHouse led on distinct users per region. The Q9 margin was
just 2 ms, and DuckDB and ClickHouse each won two Q16 blocks.

## ClickBench subset

The first eight original Snappy-compressed
[ClickBench Parquet shards](https://datasets.clickhouse.com/hits_compatible/athena_partitioned/hits_0.parquet)
contain 8,000,000 rows, 23 row groups, and 1,278,255 distinct user IDs.
The source files are unchanged. These are five of the
[43 queries](https://github.com/ClickHouse/ClickBench/blob/main/duckdb/queries.sql),
numbered from one. The SQL uses aliases and adds ascending key tie breakers.
This subset is a development comparison and does not constitute an official
ClickBench run.

Median milliseconds, lower is better. [Raw samples](results/clickbench.tsv)

| Query | BloodFusion | ClickHouse | DuckDB | DataFusion |
| --- | ---: | ---: | ---: | ---: |
| Q2 · Filtered count | **2.04** | 13.50 | 7.50 | 9.50 |
| Q5 · Distinct users | 115.36 | 89.50 | 75.00 | **64.00** |
| Q8 · Counts by ad engine | 12.63 | 12.00 | **9.50** | 18.50 |
| Q9 · Distinct users by region, top 10 | 89.89 | **49.00** | 51.00 | 73.00 |
| Q16 · Users by hit count, top 10 | 92.30 | 47.00 | **43.00** | 68.00 |

## Reproduce

Build the [BloodFusion executable](../README.md#run-a-query). Place native
binaries at the following locations relative to the repository root. The
output parsers target these versions.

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
The arguments to `clickbench` are the worker count and repetitions per query.
The program uses every regular `.parquet` file in the directory.

```sh
mkdir -p bench/hits
for i in 0 1 2 3 4 5 6 7; do
  curl -fL --retry 3 "https://datasets.clickhouse.com/hits_compatible/athena_partitioned/hits_${i}.parquet" -o "bench/hits/hits_${i}.parquet" || break
done
shasum -a 256 -c bench/hits.sha256 && target/bloodfusion clickbench 4 12 > target/clickbench.tsv
```

## Synthetic checks

For regression testing, the generator uses DuckDB COPY to write disjoint
ranges of signed integer events to 16 uncompressed V1 Parquet shards. These
have 10 million rows, 32 categories, 8,191 customers and row groups of up
to 65,536 rows.
The generator refuses to overwrite a non-empty `bench/data`.

```sh
target/bloodfusion generate 10000000 16
target/bloodfusion bench 4 12 > target/synthetic.tsv
```

Median milliseconds. [Raw samples](results/synthetic.tsv)

| Query | BloodFusion | ClickHouse | DuckDB | DataFusion |
| --- | ---: | ---: | ---: | ---: |
| Sum | **3.12** | 7.00 | 9.00 | 11.00 |
| Filtered count and sum | **4.95** | 31.00 | 10.00 | 14.50 |
| Count and sum by category | **12.68** | 26.00 | 18.50 | 20.00 |
| Top 20 customers by filtered sum | 27.93 | 60.00 | **19.50** | 23.00 |
| Min, max, count in an ID range | 10.11 | 8.00 | **5.00** | 5.50 |

## Timing and correctness

* [The harness](../src/benchmark/bench.blood) runs one engine at a time.
  Each engine gets four blocks per query with a different run position in
  each block. Each block starts with an excluded warmup followed by three
  measured runs. BloodFusion workers stay up for the suite. Each external
  engine uses a fresh CLI session per block.
* BloodFusion measures wall time from SQL parsing through TSV construction,
  including file listing, schema resolution, worker RPC and merging. Worker
  startup and printing are outside the timer. The external engines report
  their own query times after table registration. Those clocks cover
  slightly different output work and round to 1 ms. The raw files express
  all samples in nanoseconds for convenience.
* Each query compares the complete ordered TSV result across all runs,
  including warmups. Any mismatched value, failed process or missing sample
  aborts the report. All 640 executions across both suites matched within
  their respective query.
* This machine also ran other work. Caches were warm and the host was
  shared. Some timings varied materially between blocks. Treat small gaps
  cautiously. Thread settings do not impose equal CPU quotas. These numbers
  do not isolate language speed or measure multi-machine scaling.

## Optimization experiment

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
counts and bounded top-K. Q16 improved by 6.4× between the two BloodFusion
builds. Q8 had no consistent improvement.
