# Keeping the engine independent of benchmarks

Optimization decisions may use general properties of the query, data types,
statistics, layout and execution resources. A table or column name, file
path, benchmark ID, known answer or familiar data size is never a reason to
select a different algorithm. This applies even if both algorithms return
the same rows.

## Run the checks

From the repository root with Blood 0.0.19 and access to BloodyArrow, run

```sh
blood pkg fetch
blood check && blood lint
export BLOOD_NO_VERDICT_CACHE=1
blood test
blood test --release
blood test --release --seeds 128
```

Disabling the verdict cache matters because the source check reads files
at runtime. An edit outside its compiled dependencies can otherwise reuse
an earlier verdict. The separate seeded command exercises only tests with
seed parameters. It complements the whole-suite invocations above. Use a
fresh range such as `--seeds 5000:128` to vary the generated inputs.

### Exercise real worker processes and external engines

With the [three comparison CLIs](../bench/README.md#reproduce) installed,
run the whole suite with the two integration switches set.

```sh
mkdir -p target
blood build --release -o target/datatransfusion
BLOOD_NO_VERDICT_CACHE=1 DATATRANSFUSION_TEST_BIN="$PWD/target/datatransfusion" \
  DATATRANSFUSION_TEST_ENGINES=1 blood test --release
```

`DATATRANSFUSION_TEST_BIN` starts managed workers for the transport, routing
and plan reuse tests. `DATATRANSFUSION_TEST_ENGINES=1` runs the [differential
test](../src/verification/engine_parity_tests.blood). It writes fresh
Parquet files with skewed signed values and unequal groups. Five aggregate
queries and six more with [independently nullable columns](../src/verification/multi_distinct_tests.blood)
compare full ordered rows against a source-row oracle. The latter exercise
separate and repeated distinct counts, alias ordering and partial-state merges.
Two more cases compare projected rows and overlapping UNION ALL inputs.
For unordered output the test sorts complete rows and retains duplicates.
With both switches set, the paths are DuckDB, ClickHouse, DataFusion and DataTransfusion
at widths one and four locally and over TCP. Without the switches the
regular tests run in-process and use loopback sockets.

## What these checks detect

* [Source checks](../src/verification/independence_tests.blood) inspect the
  production Blood files under `src/`, including the native timing loop,
  and the BloodyArrow source selected by `package.lock`. The check fails if
  that exact package is absent. It ignores stale copies in the local cache.
  They derive column names and query IDs from the suites, look for fixture
  paths and known numeric literals in decimal, binary, octal and hexadecimal,
  and reject use of functions and
  constants declared by the benchmark driver and external CLI adapters.
  Only the main entry point may use the benchmark command and help text.
  The two harness files and test files are excluded. This is a lexical
  check. It cannot recognize all computed strings or hidden dependencies.
* [Generated data](../src/verification/metamorphic_tests.blood) uses a
  small, independent Parquet writer. Tests change values, signed keys,
  skew, order, identifiers, paths, column positions, shard count and
  parallelism. A separate implementation computes expectations with linear
  searches and a full sort. This checks counts, exact distinct values,
  grouping, filters, sums and limits without using an engine as the oracle.
* [Plan comparisons](../src/verification/plan_invariance_tests.blood) keep
  inputs equivalent while renaming identifiers. They check operator
  choices as well as results, so an algorithm chosen only for a particular
  benchmark column can fail even when its answer is correct.
* [Row-group tests](../src/verification/row_group_tests.blood) trace each
  group through the partial replies to detect repeated or missing input.
  An exhaustive small-input oracle checks the maximum rows per partition
  for every possible contiguous split. [Stream tests](../src/datasource_parquet/stream_tests.blood)
  use damaged pages to expose unnecessary reads and suppressed errors.
* [Typed plan tests](../src/verification/prepared_tests.blood) vary scan
  and reducer widths independently, execute the same plan repeatedly and
  verify recovery after restoring a truncated input.
* [Distributed union tests](../src/verification/distributed_unions_tests.blood)
  compare two, three and five children on three workers to independent
  grouped results. ClickHouse wraps the union in a subquery to apply the
  same global ordering and limit. The [planner tests](../src/distributed/distributed_planner/)
  cover constrained task counts, shared slots and coordinator-only OFFSET.
* [Projection tests](../src/verification/projection_query_tests.blood) damage
  a page on the coordinator while keeping worker files intact. A local
  fallback cannot pass. [Partition tests](../src/verification/leaf_partition_tests.blood)
  consume generated rows exactly once across task and partition counts.
  [Channel tests](../src/distributed/protocol/) check nullable Arrow IPC,
  zero-column counts, fragmentation and a real late failure after a valid
  batch. The same process must handle the next request successfully.
* [Planning and transport tests](../src/distributed/) exercise typed stage
  round trips, malformed or incompatible frames, missing files, nullable
  keys, duplicate distinct values and the placement of sorting and limits.
  Operator tests independently check [ordering](../src/physical_plan/),
  [integer predicates](../src/optimizer/) and [row selection](../src/datasource_parquet/).

As negative controls, disposable builds introduced a wrong result for one
column and a different, equivalent physical operator for one column at
LIMIT 10. Result checks caught the first change. Plan checks caught the
second. Neither change is part of the engine.

## Release comparisons

Use the [separate runner](../bench/lane/README.md) on saved executables so
source edits can continue. Its raw evidence includes excluded warmups,
sample order, binary digests, load and per-query medians. Compare full
ordered outputs before interpreting timing. A ranking under heavy host
load, a single favorable query or a loopback test cannot establish broad
speed or distributed scaling. The [port inventory](UPSTREAM.md) describes
functionality still outside the comparison.
