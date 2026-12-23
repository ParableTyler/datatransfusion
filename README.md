<img src="assets/icon.svg" width="64" height="64" alt="">

# BloodFusion

A native [Blood](https://blood-lang.org/) implementation of a subset of
[DataFusion](https://github.com/apache/datafusion) and
[DataFusion Distributed](https://github.com/datafusion-contrib/datafusion-distributed).
It projects rows and runs aggregates over Parquet locally or across TCP workers.
The query path, tests and benchmark harness are written in Blood. No Rust
engine, FFI wrapper or external database is involved in executing a BloodFusion
query.

**Status** · Experimental partial rewrite. Some algorithms are direct Rust
ports. The SQL parser, restricted plan representation and TCP wire protocol
are specific to BloodFusion. It supports column and aggregate SELECTs and flat
`UNION ALL` over one directory. Joins, arbitrary expressions, spill, recovery after task
delivery, object stores and Arrow Flight compatibility remain open. [Port map](PORT.md) ·
[Distributed function index](docs/DISTRIBUTED.md) · [Dependencies](docs/UPSTREAM.md) · [Verification](docs/VERIFICATION.md) ·
[Benchmarks and raw results](bench/README.md) ·
[BloodArrow](https://github.com/ParableTyler/bloodarrow)

## Run a query

Install [Blood 0.0.19](https://github.com/anomalyco/blood/releases/tag/v0.0.19)
with its matching standard library and Clang 16+. Git needs read access to
the private BloodArrow repository. Run from this checkout.

```sh
blood pkg fetch
blood check && BLOOD_NO_VERDICT_CACHE=1 blood test --release && blood lint
mkdir -p target
blood build --release -o target/bloodfusion
```

Point the command at a directory of Parquet files, or [generate the example
data](bench/README.md#synthetic-checks). The following uses four local worker
processes. Substitute `local:4` in the query command to run the same plan in
the coordinator's thread pool, or `local` for a single scan task.

```sh
sql='SELECT category, COUNT(*) AS n, SUM(amount) AS total FROM events GROUP BY category ORDER BY total DESC, category LIMIT 10'
target/bloodfusion explain bench/data 4 "$sql"
target/bloodfusion query bench/data 4 "$sql"
```

Results are headerless TSV on stdout. The coordinator reports task counts
and wall times in nanoseconds on stderr. Scan and merge times include their
worker calls. Partition time covers the coordinator's hash shuffle. Total
time also includes planning and TSV formatting. The optional last argument
sets target bytes per scan task. The default is 16 MiB. Pass `1` to request
the maximum parallelism available on small inputs. When workers outnumber
files, a single file can supply several tasks. Each owns a contiguous range
of whole Parquet row groups. Aggregate plans show these ranges in `explain` output.

### Inspect a running plan

`explain` prints the plan without starting workers. `analyze` runs it once
and prints the actual stage and task measurements. Use the query above.

```sh
target/bloodfusion analyze bench/data local:4 "$sql" 1
target/bloodfusion analyze bench/data 4 "$sql" 1
```

[PhysicalPlan.execute_analyze](src/distributed/explain_analyze.blood) returns
both the original result and structured per-task measurements. Scan inputs
count assigned rows before pruning. Reducer inputs count partial aggregate
states. Worker times exclude the wire codec. Request and reply bytes
exclude TCP framing and are reported only for remote calls. The pushed
sum kernel exposes no pruning counter, so analysis repeats its metadata
check on the parsed footer. For projected rows, `analyze` counts Arrow rows
and batches on either side of the limit for each visited partition. Use
ordinary queries for timing comparisons.

### Compare engines and worker counts

With the [benchmark binaries and eight ClickBench shards](bench/README.md#reproduce)
in place, run the following command. It tests 1, 2, 4 and 8 workers on the
same input. It prints per-query bars on stderr and writes raw samples on
stdout only after every engine returns matching results.

```sh
target/bloodfusion scale 8 15 > target/scaling.tsv
```

The [separate Blood benchmark package](bench/lane/README.md) runs saved
release binaries independently of ongoing source changes. It compares full
results before reporting timings and warns when the host is busy.

### SQL surface

* Use any unquoted table identifier after `FROM`. It names the single input
  directory for this query. Use unquoted ASCII column names. Resolution is
  case insensitive. Each referenced column must
  occur in at least one file. Missing fields in individual files yield NULL.
* Select one or more integer columns, as in
  `SELECT category, amount FROM events WHERE amount > 0 LIMIT 20`.
  Repeated columns and filters on other columns are supported. Combine these
  scans with `UNION ALL` using the same column names in the same order.
  A final `LIMIT` and `OFFSET` apply across all inputs. These projections
  have no `ORDER BY` yet, so changing the task layout can change the page.
* For an aggregate query, select an optional integer grouping key followed by one or more of
  `COUNT(*)`, `COUNT(col)`, `COUNT(DISTINCT col)`, `SUM`, `MIN` and `MAX`.
  Several distinct counts can use different columns in the same query.
  Repeating an aggregate under different aliases shares one accumulator.
  SUM uses a signed 128-bit accumulator. Aggregate aliases use `AS`.
* Filter with `AND` and comparisons to signed integer literals. Group by the
  selected key. Order by grouped key, aggregate or alias with optional
  `ASC`/`DESC`, then optionally `LIMIT` and `OFFSET`. Include a unique tie
  breaker for deterministic output. NULL sorts last ascending and first
  descending.
* Combine aggregate SELECTs with `UNION ALL`. Every input reads the same
  directory, has the same number of aggregates, and either all inputs have
  a grouping key or none do. Give the final `ORDER BY` names from the first
  SELECT. Sorting, LIMIT and OFFSET apply to the whole result. Repeated
  rows are retained. Nested unions and `UNION DISTINCT` remain unsupported.
* Supply flat signed INT32 or INT64 columns. The vector path supports
  uncompressed and Snappy Parquet V1/V2 with PLAIN or dictionary encoding.
  Unfiltered COUNT, MIN and MAX can use exact footer statistics. Simple SUM
  and COUNT(*) queries use Blood's native Parquet filter and sum kernels.
  Those also support additional encodings and codecs.

For example, this query combines two sets of group counts and returns the
second page. The first SELECT supplies the output names for both inputs.

```sql
SELECT category, COUNT(*) AS n FROM events WHERE amount > 0 GROUP BY category
UNION ALL
SELECT category, COUNT(*) FROM events WHERE amount <= 0 GROUP BY category
ORDER BY n DESC, category LIMIT 10 OFFSET 10
```

### Prepare a plan from Blood

The SQL entry point and the typed API share the same optimizer and workers.
Construct a `bloodfusion.Plan` directly or call `bloodfusion.parse_sql`.
In a Blood package with a dependency on `bloodfusion`, the following code
prepares a grouped count once and executes it in the local pool.

```blood
let request = bloodfusion.Plan {
    group_by: "k",
    aggregates: [bloodfusion.Aggregate { kind: .Count, column: "" }],
    filters: [], order: [bloodfusion.SortKey { index: 0, descending: false }], limit: 10
}
let config = bloodfusion.PlannerConfig { workers: 4, bytes_per_task: 1, shuffle_partitions: .Some(2) }
let physical = bloodfusion.prepare(dir, request, config)?
let result = physical.execute([])?
```

Supply `dir` and handle `bloodfusion.QueryError` under `std.sys.Host` and
`std.tasks.PoolTasks`. Use lowercase identifiers and zero-based output sort
positions. Pass TCP addresses instead of `[]` to run on workers. The result
has typed rows with a nullable key, aggregate cells and stage metrics.
A cell's `valid` flag distinguishes NULL from zero. The signed high word and
unsigned low word store a 128-bit integer.

The plan captures file names and sizes. Reuse it only while the input is
immutable. Prepare a new plan after a data change. By default a grouped
shuffle has as many reducers as scans. An explicit width can range from
one through `workers`. A single scan needs no reducer.

Use `parse_query` to accept all supported SQL. For `LogicalPlan.Projection`,
call `prepare_projection(dir, plan, config)` and then `execute` for TSV.
For `LogicalPlan.Aggregate`, use `prepare` as above. For `LogicalPlan.Union`,
call `prepare_union(dir, union, config)` for an aggregate union. Supply an optional
`task_counts` vector of one `TaskCountHint` per input to override sizing.
A hint has an optional fractional `soft` estimate, lower and upper bounds
`min` and `max`, and an optional exact count `hard`. Omitting the vector
uses file sizes. Omitting `soft` in an explicit hint requests all available
capacity. Bounds have to fit the worker budget and available scan ranges.
A task can host multiple inputs. The reported scan count includes every
input's scans and can exceed the worker count.

### Read Arrow batches from Blood

Use the [typed scan API](src/distributed/execution_plans/parquet.blood) for
a local partition. This example requests two tasks with three partitions
each and reads the first partition of task zero. Each task needs its own
index and the same task count. A single-task context reads the original
unsplit plan.

```blood
let listing = bloodfusion.ParquetListing.open(dir)?
let scans = listing.prepare_scans([bloodfusion.ProjectionInput { columns: ["k", "v"] }], [2], 3)?
let context = bloodfusion.DistributedTaskContext { task_index: 0, task_count: 2 }
let stream = scans[0].execute(dir, 0, context)?
defer bloodfusion.RecordBatchStream.close(move stream)
while stream.next()? is .Some(batch) {
    // Consume batch.num_rows() nullable Int64 rows here.
}
```

An empty column list preserves the count of rows that pass the filters.
Call `stream.cancel()` to stop early and release the current mapping.

### Persistent workers

Automatic local workers listen on ephemeral loopback ports and exit with
the coordinator. For a persistent cluster start each worker separately and
pass its IP and port to the coordinator. The directory may have a different
path on each machine. All machines need identical immutable files by name
and size. Contents are not checksummed at runtime.

```sh
# One worker per terminal
target/bloodfusion worker bench/data 127.0.0.1:7801
target/bloodfusion worker bench/data 127.0.0.1:7802

# Coordinator
target/bloodfusion query bench/data 127.0.0.1:7801,127.0.0.1:7802 'SELECT SUM(amount) FROM events'
```

Use the same binary everywhere. The private version 4 protocol carries
typed aggregate stages and individual projected partitions. Projected results
use standard Arrow IPC streams inside TCP frames. Upstream Arrow Flight and
DataFusion protobuf workers are incompatible.
Use only trusted files and a trusted network. The binary TCP protocol is
unauthenticated and unencrypted. Workers handle one request at a time.
Each frame has a 128 MiB limit. The worker splits large projected batches
into smaller frames. The coordinator retains the final TSV in memory.
During connection setup
the coordinator allows three retries within five seconds. Transient
handshake failures use exponential backoff starting at 100 ms and capped
at one second. Unavailable workers trigger a different address when one
is available. After connection, an error fails the query. A lost
reply can mean the task has already executed, so it is never replayed.
