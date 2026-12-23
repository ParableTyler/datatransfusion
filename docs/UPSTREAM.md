# Upstream port inventory

The target is the [DataFusion Distributed 6.0.0 library][distributed] at
`f20232f5a3ce0ccd724366339ef2466f87e94245`. Its [planner][planner] accepts an
existing physical plan. The [function index](DISTRIBUTED.md) covers the
pinned library and its tests. DataTransfusion accepts typed aggregate
[plans](../src/distributed/planner.blood), [projected scans](../src/distributed/execution_plans/parquet.blood)
and flat unions without SQL. Arbitrary operator trees are still outstanding. See
[PORT.md](../PORT.md) for the current execution contract.

The [workspace][workspace] targets DataFusion 56 and the [library][manifest]
uses Arrow 60. The [DataFusion 55.3.0][df] and [Arrow Rust 59.3.2][arrow] paths identify
sources for individual algorithms. For interoperability, compare against the
6.0.0 worker and its actual protocol dependencies.

## Dependencies and ownership

| Upstream source | Blood implementation | Work needed by the distributed library |
| --- | --- | --- |
| Arrow Rust `arrow-select/src/{filter,take}.rs`, `parquet/src/arrow/arrow_reader/selection/`, `parquet/src/column/reader.rs` | [BloodyArrow][bloodyarrow] supplies the column decoder, row selection and filtering of decoded columns. The package also implements indexed gathering for primitive and Null arrays. | Extend selection to variable-width and nested data. The projected scan passes ordered positions directly and avoids materializing unfiltered arrays. |
| Arrow Rust `arrow-array/src/record_batch.rs`, `arrow-ipc/src/`, `arrow-flight/src/encode.rs` | Blood's `arrow` package supplies array and IPC types. [BloodyArrow][bloodyarrow] calculates response ranges. Workers encode those ranges as IPC frames. | Exercise dictionary IPC between workers and implement Flight RPCs. The current size estimator uses visible buffer bytes in place of allocator capacities. |
| DataFusion `datasource-parquet/src/{access_plan,row_group_filter,page_filter}.rs`, `physical-expr-adapter/src/schema_rewriter.rs` | [Scan and pruning](../src/datasource_parquet/) bind signed integer columns per file. | Keep scan policy here. Add schema coercion, page pruning and object-store reads. |
| DataFusion `sql/src/planner.rs`, `expr/src/logical_plan/plan.rs` | [Parser](../src/sql/sql.blood) builds [projection, aggregate and UNION ALL plans](../src/logical_expr/plan.blood) over one directory. | Extend expressions, optimizer rules, joins, nested unions and windows independently of the network layer. |
| DataFusion `physical-plan/src/execution_plan.rs`, `execution/src/memory_pool/` | [Operators](../src/physical_plan/) consume cancellable [Arrow batches](../src/datasource_parquet/file_stream.blood) or [projected row groups](../src/datasource_parquet/stream.blood). Typed leaves expose schemas, ordering and partition counts. | Give operators a common interface for schema, children, ordering, partitioning, statistics and cancellable batch streams. Add memory reservations and spill. |

Keep the distributed planner and runtime in DataTransfusion. Upstream
`distributed-iceberg`, `distributed-cli`, `distributed-console` and
`distributed-remote-worker` are [sibling packages][siblings]. Keep integrations
and deployment tools outside the library's execution dependencies.

## Distributed implementation

Source paths start at [`datafusion/distributed/src/`][source]. Each row
identifies where to extend the Blood implementation or what to introduce.

| Area and upstream source | Current boundary in Blood | Missing behavior |
| --- | --- | --- |
| Stage planning · `stage.rs`, `distributed_planner/{inject_network_boundaries,prepare_network_boundaries}.rs` | [Planner](../src/distributed/planner.blood) selects a single scan, coalesce or hash shuffle for an aggregate. [Aggregate unions](../src/distributed/execution_plans/union.blood) and [streaming unions](../src/distributed/execution_plans/streaming_union.blood) isolate child tasks. | Walk arbitrary physical trees, preserve partitioning and order, eliminate redundant boundaries and support broadcast joins and optional partial reduction. |
| Placement · `events/defaults/`, `events/route_tasks.rs`, `worker_resolver.rs` | The typed API separates [scan ranges](../src/distributed/file_groups.blood) and reducer counts. Union inputs accept fractional, exact and bounded task counts. Execution supplies the worker list. | Extend the typed Parquet API’s independent task and partition counts to all operators. Add worker discovery and expose sizing, leaf splitting and routing hooks. |
| Plan serialization · `codec/{physical_plan,distributed_codec,user_codec}.rs` | [Aggregate](../src/distributed/plan_codec.blood) and [scan](../src/distributed/codec/scan.blood) codecs send specialized tasks. [Wire messages](../src/distributed/wire.blood) carry custom state blocks. | Encode physical children, expressions, partitioning and extensions. Upstream uses DataFusion protobuf with shared conversion state. The Blood format is private. |
| Task lifetime · `coordinator/query_coordinator.rs`, `worker/{session_builder,task_data}.rs` | [Worker](../src/distributed/worker.blood) executes a request to completion. | Register a plan by query, stage and task. Share its session across partition requests, propagate configuration and errors, invoke rewrite and completion hooks, and release state on cancellation. |
| Exchange · `execution_plans/network_{shuffle,coalesce,broadcast}.rs`, `worker/worker_connection_pool.rs` | [Coordinator](../src/distributed/coordinator.blood) collects replies before relaying grouped states. [Sorted merge](../src/physical_plan/sort_preserving_merge.blood) takes in-memory runs. | Stream partitions directly between workers with bounded buffering. Implement direct and two-phase shuffle, broadcast reuse and ordered merging of streams. |
| Channels · `protocol/worker_channel.rs`, [`protocol/grpc/worker.proto`][rpc] | [TCP](../src/distributed/transport.blood) sends one request per connection after [setup retries](../src/distributed/events/defaults/routing.blood). Aggregates return one reply. Projections return [Arrow IPC frames](../src/distributed/protocol/scan_channel.blood) followed by counters or a terminal error. | Share a channel interface across local and remote execution. Implement bidirectional coordinator messages, streaming `ExecuteTask` with Flight data, `GetWorkerInfo`, version selection and co-location handlers. |
| Runtime planning · `coordinator/prepare_dynamic_plan.rs`, `execution_plans/sampler.rs`, `dynamic_filtering/`, `work_unit_feed/` | Task sizes, input files and predicates are fixed before dispatch. | Sample stages, choose task counts from runtime statistics, propagate filters across boundaries and feed work to open partitions. |
| Diagnostics · `metrics/`, `explain_analyze.rs` | [Executed plans](../src/distributed/explain_analyze.blood) include per-task times, rows, row-group pruning and TCP sizes. | Collect independent per-operator metrics, reconnect them to arbitrary plan trees and support plan dumps. |

## Implementation order and checks

Use the [6.0.0 integration tests][tests] as behavioral references. For each
step, compare local and remote results, ordering guarantees and failure paths.

1. Extend the batch and physical operator interfaces beyond projected Parquet. Preserve row counts in
   `empty_columns_between_workers.rs` and aggregate states in `distributed_aggregation.rs`.
2. Generalize static planning and serialization. Exercise unequal task and
   partition counts in `task_estimator_test.rs` and round-trip a custom node
   as in `custom_extension_codec.rs`.
3. Register reusable tasks and extend streaming channels to exchanges
   across processes. Verify cancellation and late errors with `stateful_data_cleanup.rs`
   and `error_propagation.rs`. Check protocol compatibility with a Rust peer.
4. Add exchanges and multi-input plans. Exercise `shuffle.rs`,
   `distributed_unions.rs` and `empty_build_partitions.rs` to catch duplicate
   work, lost ordering and stalled consumers.
5. Use task metrics to test adaptive sizing, remote predicates and asynchronous
   inputs against `metrics_collection.rs`, `dynamic_filtering/` and `work_unit_feed.rs`.

[distributed]: https://github.com/datafusion-contrib/datafusion-distributed/tree/f20232f5a3ce0ccd724366339ef2466f87e94245/datafusion/distributed
[workspace]: https://github.com/datafusion-contrib/datafusion-distributed/blob/f20232f5a3ce0ccd724366339ef2466f87e94245/Cargo.toml
[manifest]: https://github.com/datafusion-contrib/datafusion-distributed/blob/f20232f5a3ce0ccd724366339ef2466f87e94245/datafusion/distributed/Cargo.toml
[siblings]: https://github.com/datafusion-contrib/datafusion-distributed/tree/f20232f5a3ce0ccd724366339ef2466f87e94245/datafusion
[source]: https://github.com/datafusion-contrib/datafusion-distributed/tree/f20232f5a3ce0ccd724366339ef2466f87e94245/datafusion/distributed/src
[planner]: https://github.com/datafusion-contrib/datafusion-distributed/blob/f20232f5a3ce0ccd724366339ef2466f87e94245/datafusion/distributed/src/distributed_planner/distributed_query_planner.rs
[rpc]: https://github.com/datafusion-contrib/datafusion-distributed/blob/f20232f5a3ce0ccd724366339ef2466f87e94245/datafusion/distributed/src/protocol/grpc/worker.proto
[tests]: https://github.com/datafusion-contrib/datafusion-distributed/tree/f20232f5a3ce0ccd724366339ef2466f87e94245/datafusion/distributed/tests
[df]: https://github.com/apache/datafusion/tree/55.3.0/datafusion
[arrow]: https://github.com/apache/arrow-rs/tree/59.3.2
[bloodyarrow]: https://github.com/ParableTyler/bloodyarrow/tree/47b599b15de47552f24bba354f56c111124f28ea/src
