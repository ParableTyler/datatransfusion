# DataFusion Distributed function index

[Browse the index](distributed-functions.tsv) for [datafusion-distributed 6.0.0][crate] at
`f20232f5a3ce0ccd724366339ef2466f87e94245`. It covers all 150 Rust files in
`src/` and 41 in `tests/` under `datafusion/distributed/`. The 2,325 entries
identify Rust source locations. Port status and behavior require separate evidence.

Use `path` and `line` together to locate a declaration at this revision. Paths are
relative to the crate, and lines start at 1. The `function` column includes inline
modules, enclosing functions and the implementing type or trait. For example,
[`TaskCountRestriction::merge`][merge] starts on line 35. To list all functions
in its file, run this from the repository root.

```sh
awk -F '\t' '$1 == "src/events/desired_task_count.rs"' docs/distributed-functions.tsv
```

## How categories are assigned

The first matching row applies. Test counts include helpers and nested functions.

| Category | Entries | Source rule |
| --- | ---: | --- |
| `integration` | 649 | All functions under `tests/` |
| `generated` | 56 | Checked-in `generated/` sources, including six trait signatures |
| `test` | 497 | Test attributes or a test-only `cfg` on the item or enclosing scope |
| `test-support` | 132 | `test_utils/` and methods gated by `integration` or `any(test, integration)` |
| `bench` | 55 | Remaining functions under `src/execution_plans/benchmarks/` |
| `trait` | 107 | Required trait methods without bodies |
| `trait-default` | 2 | Methods with default bodies in traits |
| `production` | 827 | Remaining functions and methods, including trait implementations |

## Scope and checks

Tree-sitter 0.27.0 with the Rust grammar 0.24.2 parsed all files without errors
or missing nodes. A tree walk and a separate syntax query agreed on 2,212
`function_item` nodes and 113 `function_signature_item` nodes. Each row matches
a unique source line. The 27 files without either kind contribute no rows.

Classification follows source scope across feature configurations. It does not
evaluate Cargo features or expand macros. In particular, 221 `fn` tokens in
`delegate!` calls and 15 in the `percentile_latency_metric!` template are
outside the item counts. Closures, function-pointer types, derived methods,
doctests and workspace examples outside this crate are also excluded.

[crate]: https://github.com/datafusion-contrib/datafusion-distributed/tree/f20232f5a3ce0ccd724366339ef2466f87e94245/datafusion/distributed
[merge]: https://github.com/datafusion-contrib/datafusion-distributed/blob/f20232f5a3ce0ccd724366339ef2466f87e94245/datafusion/distributed/src/events/desired_task_count.rs#L35

## Reading the Blood mappings

Each mapped production entry names the Blood file and function to inspect.
The status describes the individual function. It does not establish parity
for its enclosing Rust type or module. The review mapped 49 of the
827 production entries. Other algorithms described in [PORT.md](../PORT.md)
have yet to be traced to individual functions.

| Status | Production entries | Meaning |
| --- | ---: | --- |
| `ported` | 33 | The Blood implementation carries over the function's algorithm. Type, ownership and error handling follow Blood conventions. |
| `adapted` | 7 | The Blood version changes the contract or supporting interface. |
| `partial` | 9 | Only the path used by the current aggregate plans is implemented. |
| `unmapped` | 778 | No reviewed function mapping yet. |

To find the next unmapped production functions, run

```sh
awk -F '\t' '$4 == "production" && $5 == "unmapped" {print $1, $2, $3}' docs/distributed-functions.tsv
```

The [allocator](../src/distributed/execution_plans/children_isolator_union.blood)
scales extreme finite estimates together when adding or multiplying them
would overflow. The [planner](../src/distributed/distributed_planner/inject_network_boundaries.blood)
accepts typed hints and limits scan widths to actual Parquet ranges. It
has no general Rust-style asynchronous event handler registry. The union
executor uses materialized aggregate rows and individual leaf requests.
The [dialer](../src/distributed/events/defaults/routing.blood) uses numeric
query IDs, a deterministic hash and typed socket errors. Upstream uses UUIDs,
a seeded RNG and tagged DataFusion errors. See [remaining dependencies](UPSTREAM.md)
for physical plan, stream and transport requirements.

[Per-task formatting](../src/distributed/metrics/by_task.blood) uses a typed
task index and supports scalar metrics. [Analysis](../src/distributed/explain_analyze.blood)
collects one set per fused task in its reply. The upstream worker reports
one set per operator asynchronously. The reported scan counts cover
assigned rows before pruning, including footer-only aggregates.

### Get the pinned Rust reference

The Rust source is for porting and verification. Blood builds have no
dependency on this download.

```sh
rev=f20232f5a3ce0ccd724366339ef2466f87e94245
mkdir -p .tools/upstream
curl -fLsS "https://codeload.github.com/datafusion-contrib/datafusion-distributed/tar.gz/$rev" -o ".tools/upstream/$rev.tar.gz"
tar -xzf ".tools/upstream/$rev.tar.gz" -C .tools/upstream
export BLOODFUSION_DISTRIBUTED_SRC="$PWD/.tools/upstream/datafusion-distributed-$rev/datafusion/distributed"
BLOOD_NO_VERDICT_CACHE=1 blood test src/verification/port_index_tests.blood
```
