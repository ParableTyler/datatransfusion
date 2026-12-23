![DataTransfusion — One logical database for every database on planet Earth. Written in Blood. The vision spans PostgreSQL, ClickHouse, LanceDB, Apache Iceberg and DuckDB.](assets/datatransfusion.png)

# DataTransfusion

**No single database is good at everything. Why should your app have to know which one to ask?**

Imagine asking which customers used a feature before they renewed. Customer records live in PostgreSQL, usage events in ClickHouse and invoices in Iceberg. The app should be able to ask one SQL question, even when next year's invoices move somewhere else.

That's the goal of DataTransfusion. Deploy one logical database over the systems you already run. Give applications a stable SQL interface and let the engine decide where to read, filter and combine the data.

[Run a query](#run-a-query) · [User guide](docs/USAGE.md) · [Port map](PORT.md) · [Benchmarks](bench/README.md) · [BloodyArrow](https://github.com/ParableTyler/bloodyarrow)

## What runs today

DataTransfusion is an experimental Rust-to-[Blood](https://blood-lang.org/) port of [DataFusion Distributed](https://github.com/datafusion-contrib/datafusion-distributed) and the parts of [Apache DataFusion](https://github.com/apache/datafusion) it needs. The engine, tests and benchmark runner are written in Blood. Queries run without a Rust engine or external database.

- **Read** Parquet files with [BloodyArrow](https://github.com/ParableTyler/bloodyarrow), our standalone native Blood port of Apache Arrow Rust (full-type `take`/`filter`/`concat`/`interleave`/`BatchCoalescer`, `sort`/`lexsort`/`cmp`/`partition`, Kleene boolean & arithmetic kernels, `RowSelection`, Flight batch splitting, and multi-type/multi-codec Parquet decoding).
- **Query** with projections (including `ORDER BY ... LIMIT ... OFFSET ...` via Arrow-native `SortExec` and `SortPreservingMergeExec`), filters, grouped aggregates, distinct counts, flat `UNION ALL`, limits and offsets. See the [SQL subset](docs/USAGE.md#sql-surface).
- **Distribute** scans and reductions across local threads or TCP workers. Inspect per-task rows, bytes and elapsed time with `analyze`.

**Parquet is the only input today.** PostgreSQL, ClickHouse, LanceDB, Apache Iceberg, DuckDB and CSV are on the roadmap. Cross-source joins, general data types, spilling to disk and recovery after task delivery are still ahead. Use trusted files and a trusted network.

## Run a query

Install [Blood 0.0.19](https://github.com/anomalyco/blood/releases/tag/v0.0.19) with its matching standard library, Git and Clang 16 or newer. The repository includes two small Parquet files.

```sh
git clone https://github.com/ParableTyler/datatransfusion.git
cd datatransfusion
blood pkg fetch
mkdir -p target
blood build --release -o target/datatransfusion

sql='SELECT category, COUNT(*) AS n, SUM(amount) AS total FROM events GROUP BY category ORDER BY total DESC, category LIMIT 10'
target/datatransfusion query examples/events local:2 "$sql" 1
```

The rows are `category`, `n` and `total`, in that order. The two highest totals tie, so the second sort key puts category 1 first.

```text
1   3   50
2   2   50
3   3   40
4   2   15
```

Run the same query across two managed TCP workers and inspect the work each one did. The final `1` requests a one-byte scan target so these tiny files get separate tasks.

```sh
target/datatransfusion analyze examples/events 2 "$sql" 1
```

## How we measure progress

We use AI to help port Rust functions in parallel. The [function index](docs/DISTRIBUTED.md) links each mapped declaration to Blood code and distinguishes direct ports, adaptations and partial implementations. The [dependency map](docs/UPSTREAM.md) tracks what the engine still needs.

Our performance goal is to beat ClickHouse on representative analytical workloads. We compare full results with ClickHouse, DuckDB and the original Rust DataFusion before interpreting timings. [Raw measurements](bench/results/6556263/) show where the current implementation gained and where it regressed. We haven't established an overall lead.

[Verification](docs/VERIFICATION.md) includes randomized inputs, changes to partition layouts and a source check for benchmark-specific shortcuts in the engine and pinned reader. Run the local suite with the verdict cache disabled so it reads the current files.

```sh
blood check && blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test --release
```

The logos illustrate the project’s vision. They belong to their respective owners and imply no endorsement.

Independent project under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for upstream credits.
