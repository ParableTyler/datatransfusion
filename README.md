<img src="assets/icon.svg" width="64" height="64" alt="">

# BloodFusion

A native [Blood](https://blood-lang.org/) implementation of a subset of
[DataFusion](https://github.com/apache/datafusion) and
[DataFusion Distributed](https://github.com/datafusion-contrib/datafusion-distributed).
It runs aggregate SQL over Parquet in one process or across TCP workers.
The query path, tests and benchmark harness are written in Blood. No Rust
engine, FFI wrapper or external database is involved in executing a BloodFusion
query.

**Status** · Experimental. The planner handles a single aggregate query over
one directory. It has no joins, arbitrary expressions, spill, retries, object
stores or Arrow Flight compatibility. [Port map](PORT.md) ·
[Upstream inventory](docs/UPSTREAM.md) · [Verification](docs/VERIFICATION.md) ·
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
of whole Parquet row groups. The ranges appear in `explain` output.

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
* Select an optional integer grouping key followed by one or more of
  `COUNT(*)`, `COUNT(col)`, `COUNT(DISTINCT col)`, `SUM`, `MIN` and `MAX`.
  Only one distinct aggregate is supported per query. SUM has a signed
  128-bit accumulator. Aggregate aliases use `AS`.
* Filter with `AND` and comparisons to signed integer literals. Group by the
  selected key. Order by grouped key, aggregate or alias with optional
  `ASC`/`DESC`, then optionally `LIMIT`. Include a unique tie breaker for
  deterministic output. NULL sorts last ascending and first descending.
* Supply flat signed INT32 or INT64 columns. The vector path supports
  uncompressed and Snappy Parquet V1/V2 with PLAIN or dictionary encoding.
  Unfiltered COUNT, MIN and MAX can use exact footer statistics. Simple SUM
  and COUNT(*) queries use Blood's native Parquet filter and sum kernels.
  Those also support additional encodings and codecs.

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

Use the same binary everywhere. The coordinator sends typed aggregate stages
using protocol version 4. Older workers cannot decode these plans.
Use only trusted files and a trusted network. The binary TCP protocol is
unauthenticated and unencrypted. Workers handle one request at a time.
Intermediate results are in memory with a 128 MiB limit per message. A failed
worker fails the query. Restart the query after fixing the cause.
