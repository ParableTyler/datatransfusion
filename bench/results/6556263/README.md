# Distributed leaf and projection timings

Eight million ClickBench rows on one 12-core host. Each pair alternated binary order across runs and required matching complete output. [Samples](samples.tsv) include warmups. [Medians](summary.tsv) exclude them. [Metadata](metadata.tsv) records binary hashes, commands and load. These binaries predate the DataTransfusion rename.

**Aggregates** compared `216ca89` with `6556263` (binary hash prefix `e63c6e1`). Local Q2 and Q8 slowed in both blocks. The first local Q9 median fell from 216 to 145 ms, but that advantage disappeared on repeat. Host load was high throughout. Repeat on a quiet machine before drawing conclusions.

**Projection** used `SELECT RegionID, UserID FROM hits WHERE AdvEngineID <> 0`. The baseline was an early development build of projection, since `216ca89` could not run this query. Across four pairs per mode the median fell from 4,915 to 86 ms locally and 4,160 to 119 ms over loopback TCP. The 191,605 rows matched DuckDB, ClickHouse and Rust DataFusion as a multiset. The SHA-256 of byte-sorted newline-terminated TSV was `920fc960aaf54e8c3214ab2c8a85e142351c85391c0e97ab95c324ead4571540`.

The `cell-access` control compared two local pairs with the same source except for how the formatter accesses each column. Replacing `let values = projected_values(batch, col)?` in `src/distributed/execution_plans/projection.blood` with `let .Primitive(values) = batch.column(col) else { fail QueryError { message: "expected an integer column" } }` raised the median from 136 to 4,598 ms. Borrowing the values appears to account for much of the improvement. These are comparisons between Blood implementations of one query. They establish no speed advantage over other engines.
