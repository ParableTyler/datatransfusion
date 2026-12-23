# What has been ported

DataTransfusion implements projected scans and the scan–aggregate–exchange path. The table
distinguishes code adapted from upstream from code specific to this project.
The [function index](docs/DISTRIBUTED.md) identifies specific Rust to Blood
translations. The [upstream inventory](docs/UPSTREAM.md) tracks remaining
dependencies and integration tests.

| Component | Upstream reference | Blood implementation and differences |
| --- | --- | --- |
| SQL and logical planning | DataFusion SQL, logical expressions | [Handwritten parser](src/sql/sql.blood) for one directory, integer predicates, projected and aggregate SELECTs and flat UNION ALL. The [optimizer](src/optimizer/) intersects signed integer ranges, removes redundant predicates and detects contradictions. No general logical optimizer. |
| Physical planning | [DataFusion Distributed 6.0.0](https://github.com/datafusion-contrib/datafusion-distributed/tree/f20232f5a3ce0ccd724366339ef2466f87e94245/datafusion/distributed/src) · `events/defaults/file_scan_config.rs`, `routing.rs`, `distributed_planner` | [Planner](src/distributed/planner.blood) adapts the scan size estimator, round-robin file assignment and stage boundaries. SQL scans use one partition per child task. The typed scan API supports several. [File partitioning](src/distributed/file_groups.blood) adapts DataFusion 56.0.0 `datasource/src/file_groups.rs` to row-group boundaries. A shared stage offset rotates assignments. |
| Schema and scan | [DataFusion 55.3.0](https://docs.rs/crate/datafusion-datasource-parquet/55.3.0/source/src/) · `access_plan.rs`, `row_group_filter.rs`, `opener/mod.rs`, [schema rewriter](https://docs.rs/crate/datafusion-physical-expr-adapter/55.3.0/source/src/schema_rewriter.rs) | [File binding, pruning and selection](src/datasource_parquet/). Missing nullable fields, signed min/max bounds, skip/scan/selection and full-match proofs. No type-coercion engine or page index. |
| Columnar reader & Arrow kernels | [Arrow Rust 60.2.0 / Parquet 59.3.2](https://docs.rs/crate/parquet/59.3.2/source/src/) · `arrow-select`, `arrow-ord`, `arrow-cmp`, `arrow-arith`, `arrow-flight`, `parquet` | [BloodyArrow](https://github.com/ParableTyler/bloodyarrow/tree/53d8fdb63e9bec30f7297ef9aea32320994f81c0) provides full-type `take`, `filter`, `concat`, `interleave`, `BatchCoalescer`, `sort`/`lexsort`, `cmp`, `partition`, Kleene boolean/arithmetic/reduction kernels, Flight batch splitting, `RowSelection`, and multi-type/multi-codec Parquet decoding (154 mapped Rust declarations). DataTransfusion uses BloodyArrow for row-group selection, projection filtering, Flight sizing, and Arrow-native `SortExec` / `SortPreservingMergeExec`. |
| Aggregation | DataFusion [primitive](https://docs.rs/crate/datafusion-functions-aggregate-common/55.3.0/source/src/aggregate/count_distinct/native.rs) and [grouped](https://docs.rs/crate/datafusion-functions-aggregate-common/55.3.0/source/src/aggregate/count_distinct/groups.rs) distinct accumulators and [top-K heap](https://docs.rs/crate/datafusion-physical-plan/55.3.0/source/src/aggregates/topk/heap.rs) | [Physical operators](src/physical_plan/) adapt both distinct states and the bounded heap. The compact integer counters and dense sum table are DataTransfusion-specific. |
| Exchange and execution | DataFusion Distributed · `execution_plans/network_shuffle.rs`, `network_coalesce.rs`, `distributed_planner/push_fetch_into_network_coalesce.rs` | [Coordinator](src/distributed/coordinator.blood) and [workers](src/distributed/worker.blood) implement partial and final stages. The coordinator relays states over a [custom binary protocol](src/distributed/wire.blood). The [stage codec](src/distributed/plan_codec.blood) implements the aggregate subset in a private binary format. Peer-to-peer streaming and upstream protobuf compatibility are outstanding. |
| Physical optimization | DataFusion 55.3.0 · `physical-optimizer/src/aggregate_statistics.rs`, `physical-plan/src/sorts/merge.rs` | [Metadata aggregation](src/physical_plan/statistics.blood) requires exact information for the entire projection. [Ordered merge](src/physical_plan/sort_preserving_merge.blood) uses a stable loser tree over materialized aggregate rows, and [Arrow sort-merge](src/physical_plan/arrow_sort_merge.blood) runs the same loser tree directly over sorted Arrow `RecordBatch` runs via BloodyArrow `lexsort_to_indices`, `compare_array_values` and `interleave_record_batch`. |
| Distributed tree planning & runtime primitives | DataFusion Distributed 6.0.0 · `distributed_planner/`, `execution_plans/{network_*,broadcast,sampler}.rs`, `worker/{task_data,single_write_multi_read}.rs`, `work_unit_feed/`, `coordinator/dynamic_filter_registry.rs`, `metrics/` | [General tree planner](src/distributed/distributed_planner/tree_planner.blood), [network exchange nodes & stage graph](src/distributed/execution_plans/network_exchange.blood), [tree recursion](src/distributed/common/recursion.blood), [SWMR slot](src/distributed/worker/swmr.blood), [task registry & outcome tracker](src/distributed/worker/task_data.blood), [custom distributed metrics & rewriter](src/distributed/metrics/custom.blood), [work unit feed](src/distributed/work_unit_feed/feed.blood), [dynamic filter registry](src/distributed/coordinator/dynamic_filters.blood), [stage sampler](src/distributed/execution_plans/sampler.blood), and [CPU complexity estimator](src/distributed/distributed_planner/complexity.blood). |

## Distributed unions

[Task-count annotations](src/distributed/events/desired_task_count.blood)
retain fractional estimates until a stage resolves its task count. The
[union planner](src/distributed/distributed_planner/inject_network_boundaries.blood)
sums each child's capped load and honors its largest required minimum.
The [allocator](src/distributed/execution_plans/children_isolator_union.blood)
rounds shares by largest remainder, reconciles restrictions, and places
zero-share children on occupied tasks so their output survives.
Each [child scan](src/distributed/execution_plans/union.blood) sees its own
task index and count. A worker slot can process several children. Each
uses a separate request in the current transport. The coordinator keeps
their aggregate states separate, finishes each input, then combines the
ordered runs or concatenates unordered rows. This implements flat unions
of compatible aggregate plans.

## Projected Arrow streams

[DistributedLeafExec](src/distributed/execution_plans/distributed_leaf.blood)
ports the constructor, property checks, task specialization and execution
selection from Distributed 6.0.0. Its input type is a Parquet scan. Both
aggregate planning and raw projections use the same leaf and file grouping.
[ParquetListing](src/distributed/execution_plans/parquet.blood) binds all
projection branches against one listing and one pass over the required
footers. Unordered scans rebalance by round robin. Ordered groups split
contiguously, retaining empty partitions so each task has the same shape.

[FileStream](src/datasource_parquet/file_stream.blood) and
[LimitStream](src/physical_plan/limit_stream.blood) adapt DataFusion 56
to synchronous pulls. The stream maps one file at a time, reads surviving
row groups lazily and returns nullable Int64 Arrow batches. Missing fields
yield NULL. Hidden predicates can produce a zero-column batch with a
nonzero row count. A decoding error or cancellation ends the stream.

The [streaming union](src/distributed/execution_plans/streaming_union.blood)
selects each child using its own task index. It subtracts the preceding
children's partition counts and returns a typed empty stream for padding.
The [projection executor](src/distributed/execution_plans/projection.blood)
runs worker slots in parallel, with one active partition per slot. When
`ORDER BY` is present, each partition sorts its Arrow batches (with pushed-down
local `offset + limit` top-K via BloodyArrow `lexsort_to_indices` + `take_record_batch`),
and the coordinator merges the sorted Arrow runs with the [Arrow loser-tree merge](src/physical_plan/arrow_sort_merge.blood)
(`compare_array_values` + `interleave_record_batch`). For unordered queries, a global
offset or fetch pulls partitions in slot order so the executor can stop
before opening a later file. Without ORDER BY this ordering can vary with
task layout. The coordinator materializes TSV for the SQL caller.

The private [scan request](src/distributed/codec/scan.blood) carries the
selected files, projection, filters and remaining window in a version 4
`BFS` frame. [Worker responses](src/distributed/protocol/scan_channel.blood)
carry one standard Arrow IPC stream per frame, each with a schema, one
batch and an explicit end marker. [Fragment sizing](src/distributed/protocol/arrow_stream.blood)
uses BloodyArrow’s adaptation of Arrow Flight 60.1.0 `encode.rs` with a 2 MiB buffer target. Blood copies
each fragment on demand and enforces the 128 MiB limit after encoding.
The `BFE` trailer gives input rows, input batches, output rows, output
batches and IPC frame count as little-endian u64 values. Frame splitting
preserves logical batch counts. A `BFX` error or missing trailer invalidates
all earlier data from that partition. This protocol lacks Flight RPCs and
upstream protobuf plans.

## Aggregate execution contract

1. Parse SQL once or take a caller-constructed plan. Bind references against the union of the files'
   schemas. Simplify predicates after binding. Contradictions and LIMIT 0
   dispatch no tasks. Empty global aggregates retain SQL count and null
   semantics. Choose an aggregate implementation from the expressions.
   Estimate scan tasks as the ceiling of total bytes divided by the task
   budget, capped by worker count. Assign sorted files round-robin. If
   more tasks are available, give extra partitions to the largest average
   file slices. Within a split file, minimize the maximum row count across
   its assigned ranges while preserving row group order. Each row group
   belongs to exactly one task. Empty files keep a single whole-file scan.
2. The coordinator builds a typed plan per stage. Partial scans receive
   predicates without final sorting or limits. Reducers receive aggregate
   and ordering expressions without scan predicates. Single scans see the
   full plan. A missing predicate field excludes the file. A missing aggregate input
   contributes nulls. Unfiltered scalar counts and extremes can use the
   footer when every requested value is exact. If any proof fails, no
   partial result is committed and the file follows its normal scan path.
   Simple sums and counts can use Blood's Parquet kernels. Other plans
   pull one [projected batch](src/datasource_parquet/stream.blood) per
   surviving row group. Each batch has its own row count, even with no
   columns. When the filter is uncertain and payload columns remain,
   evaluate the predicate columns first. If no row matches, the payload
   pages stay unread. Cancellation and decode errors end the scan stream.
3. A single scan owns the entire input, so it can return final counts and
   drop the distinct values. For a multi-scan scalar query the coordinator
   merges partial states. [Aggregate projection](src/optimizer/aggregate_projection.blood)
   reuses identical expressions, remaps sort positions and restores aliases
   after the final limit. Different distinct expressions have separate sets.
   Partial rows encode their value lists in expression order. Count cells give
   the lengths, which [both ends validate](src/distributed/state_validation.blood).
   A global distinct count uses a set of values.
   Grouped distinct counts use a set of (group slot, value) pairs. For a grouped
   query with multiple tasks, hash the grouping key to a reducer. Every copy
   of a key, including NULL, goes to the same reducer. The typed planner
   accepts a shuffle width independent of scan count. Exact distinct counts
   transmit the distinct values so overlapping sets are counted once.
4. Apply top-K only to *complete* groups. Each ordered reducer returns a
   sorted run, even if its local limit exceeds its group count. The
   coordinator merges the runs up to the global limit. A key ranked second in each input can still win globally.
   [Regression tests](src/distributed/planner_tests.blood) exercise this case.
   The grouped COUNT operator ranks entries directly in the completed hash
   table. Only the retained keys need output rows.
5. For LIMIT with OFFSET, [push the sum](src/distributed/distributed_planner/push_fetch_into_network_coalesce.blood)
   to complete inputs and reducers. An overflowing sum or absent limit
   disables the local bound. The coordinator skips rows once after the
   global merge. LIMIT 0 still binds all referenced columns.

Use `datatransfusion explain` to inspect file assignment, aggregate selection,
exchange and limit placement. It reads metadata without executing a worker.
The coordinator uses the same physical plan and task handler for both
`local:N` and `N`. In-process tasks share memory and return typed results.
Protocol version 4 sends the physical operator, mode, typed expressions
and either file assignments or partial states. Each assignment carries its
file name, full file size, first group and exclusive end group. The three
integers are little-endian u64 values. Only `(0, u64::MAX)` means the whole
file. A worker validates its range and the footer row count before any
pushdown and keeps the original absolute page offsets. Workers bind column positions
per file without parsing SQL. Both ends must use the same protocol version.
[Routing](src/distributed/events/defaults/routing.blood) derives the starting
worker from the query and stage and rotates consecutive tasks. The dialer
shuffles alternate workers and bounds same-address backoff. All attempts
share a deadline. `rpc_with_options` accepts a custom retry budget and delays. A failure
after connection ends the request without replaying it.

## Boundaries for future work

Keep Parquet decoding and Arrow interchange in the Blood packages and BloodyArrow. Keep the logical
plan, physical operators and worker scheduler here. The current partial-state
protocol and coordinator relay constrain large distinct sets and groups.
Streaming exchanges and memory limits are the next major execution gap.
More SQL coverage will need typed expressions, joins and a general plan
representation. The present tests and benchmark results cover only the
documented subset.


## Per-task measurements

The [analysis executor](src/distributed/explain_analyze.blood) retains exact
counters from the same execution as the result. It assigns scan and reducer
stages separate numbers and keeps task labels local to the union child.
The [formatter](src/distributed/metrics/by_task.blood) translates the scalar
aggregation, task grouping, ordering and display logic from Distributed
6.0.0 `stage.rs`. A task combines several operators, so its worker clock
includes file access and scheduling delays.

The optional version 4 `BFA` request has the ordinary task layout. A
successful `BFM` reply carries five little-endian u64 values after the
header and before the standard reply body. In order they are worker
nanoseconds, assigned rows, assigned groups, pruned groups and rows
answered from statistics. An ordinary error reply aborts analysis.
Unmeasured `BFT` and `BFR` frames have unchanged layouts.
