# DataTransfusion release comparisons

Run from the repository root. The standalone Blood 0.0.19 package uses only
the standard library and saved release executables. It has its own compiler
store and no dependency on the engine source tree. The empty FFI symbol
list lets the standard library read CPU count and load through `std.os.Libc`.

## Build once

Use the [eight original ClickBench shards](../README.md#reproduce). Check
their contents after downloading or replacing them. The runner checks the
eight filenames on each invocation and assumes the contents stay fixed.

```sh
shasum -a 256 -c bench/hits.sha256
lane="$PWD/.tools/benchmark-lane"
blood="$PWD/.tools/blood/blood"
mkdir -p "$lane/tmp"
(
  set -e
  cd bench/lane
  export TMPDIR="$lane/tmp"
  "$blood" --db "$lane/store" check
  "$blood" --db "$lane/store" test --release
  "$blood" --db "$lane/store" lint
  "$blood" --db "$lane/store" build --release -o "$lane/lane"
)
```

## Quick before-and-after check

After a release build, compare it with a saved baseline. This command
snapshots the new binary under the run name and runs four alternating
pairs after an excluded warmup. It uses the same complete-result checks
and timing scope as `compare`. Pick a fresh run name for each new build.
The default is the five aggregate queries with four in-process slots.

```sh
lane="$PWD/.tools/benchmark-lane/lane"
"$lane" snapshot before target/datatransfusion-before
"$lane" quick after before target/datatransfusion
"$lane" compare after-tcp before after 4 4 Q8 Q9
```

To reduce the work, select just the queries affected by an edit, for example
`quick next after target/datatransfusion local:4 Q8 Q9`. The optional `project`
query reads two integer fields with a predicate on a third. Use it only
when both binaries support projections and the same partition order.
SQL leaves that order unspecified. The runner compares the entire TSV
byte for byte, so a layout change can cause a mismatch even if both row
multisets are correct. The projection is excluded from the default suite.

```sql
SELECT RegionID, UserID FROM hits WHERE AdvEngineID <> 0
```

A timing run uses existing builds and requires the eight shards. It stays
separate from unit tests and does not launch other database engines.
Use the timed pair wins and host load alongside the median times.

## Save a release and compare

`snapshot REV BINARY` copies a finished release into
`.tools/benchmark-lane/snapshots/REV/datatransfusion` and verifies its SHA-256.
Use a fresh label for each build. The runner can still read snapshots saved
under the old `bloodfusion` filename. On a new checkout, save a release
built at `07a1ed7` with `"$lane/lane" snapshot 07a1ed7 /path/to/known-good/datatransfusion`
before using that label in the examples below.

```sh
lane="$PWD/.tools/benchmark-lane"
rev=integrated-01
"$lane/lane" snapshot "$rev" target/datatransfusion
"$lane/lane" compare "$rev-tcp" 07a1ed7 "$rev" 4 10
"$lane/lane" compare "$rev-local" 07a1ed7 "$rev" local:4 10 Q5 Q9 Q16
```

The arguments are `compare RUN BASE CANDIDATE MODE PAIRS [QUERY ...]`.
A numeric mode requests TCP workers. Use `local:N` for in-process tasks.
Choose 1–8 workers and 1–100 timed pairs. Omitting the query list runs
Q2, Q5, Q8, Q9 and Q16. For a quick check use two pairs. Even pair counts
give each revision the same number of first positions.

- Each invocation runs one query at a time in a fresh process with a
  one-byte task budget. The engine's `elapsed_ns` excludes worker startup
  and output printing. The warmup primes shared caches. Process-local
  state is fresh for every sample.
- For each query, pair 0 warms up the baseline and then the candidate once.
  Pair 1 runs candidate then baseline. Pair 2 reverses that order, and so on.
  Every result must match the baseline warmup's entire nonempty ordered TSV.
  A failed process, invalid timer, wrong scan count, result mismatch or
  changed binary aborts the run before it publishes timings.
- Each successful run creates a fresh `.tools/benchmark-lane/runs/RUN/`.
  `samples.tsv` records execution order, phase, revision, nanoseconds and
  all stderr metrics. Select `phase=timed` for analysis. `summary.tsv`
  gives each build's median and pair wins plus ties. Lower elapsed time
  wins. An even median rounds down to whole nanoseconds.
- `metadata.tsv` records the command, release hashes, UTC timestamps, CPU
  count and one-minute load at both ends. A load at or above the logical
  CPU count triggers a warning. A value of -1 means load was unavailable.
  Run comparisons serially, away from builds and other benchmarks. Repeat
  on a quiet host before drawing conclusions from a noisy run.

## Run the real competitor suite separately

Install the [comparison binaries](../README.md#reproduce) under
`.tools/engines`. For each revision, run its built-in `clickbench` suite
at a fixed width with the requested number of measured repetitions.

```sh
lane="$PWD/.tools/benchmark-lane"
"$lane/lane" clickbench 07a1ed7-suite 07a1ed7 4 15
"$lane/lane" clickbench integrated-01-suite integrated-01 4 15
```

The suite checks full results across DataTransfusion TCP and local, ClickHouse,
DuckDB and stock DataFusion. It uses its own warmup blocks and persistent
DataTransfusion workers. The lane checks coverage, sample counts and medians,
then saves the native `samples.tsv`, `charts.txt` and run metadata.
Archived binaries may still report `bloodfusion` and `bloodfusion-local`.
The runner requires consistent keys across all five queries and preserves
the original names. Keep these measurements separate from paired runs.
Use fresh run names to repeat.
