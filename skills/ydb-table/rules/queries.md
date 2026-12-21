# YQL query shape and data access — anti-patterns

Audit rules for YQL text and for the data-access code around it. They apply in any host language: the signals are in the query, in the table schema, and in the number of requests the code sends. Each rule is self-contained: the surface skill must produce correct audit output on its own. Rules for a specific SDK are in `rules/embed/`; where a rule below names a language rule, cite that one as well for code in that language.

Most of these rules depend on the primary key and the secondary indexes of the tables involved. Establish them from the supplied schema or from `ydb scheme describe <table>` before assigning a finding. When the schema or the plan is missing, report the risk and name what has to be checked; do not present it as a confirmed defect. Plan signals refer to `ydb sql --explain` output, which does not execute the query; [references/query-plans.md](../references/query-plans.md) describes the operators and attributes named below.

Statements about the optimizer that cite source code were read at one `ydb-platform/ydb` commit. Plans can differ between server versions and settings, so confirm a plan-dependent finding on the target database before rewriting a hot query.

Use this structure for each rule-based item in the final review:

**<actual RULE-YQL-NN> — <finding>**
- **Evidence:** the query fragment, the schema facts and, when available, the plan operators that establish it; what still needs verification.
- **Impact:** what grows with the data (rows read, requests per operation) or what can go wrong.
- **Recommendation:** corrected YQL or the code-level change, and the plan attribute or result that confirms it.

Replace the placeholder with the exact ID of the rule you apply. Do not list rules whose preconditions are not established.

### RULE-YQL-01: Non-key filter between `LIMIT` and a primary-key read

**Severity**: High

**What to look for**: `SELECT ... WHERE <conditions on the leading primary-key columns> AND <condition on a column outside the key range> ORDER BY <key columns> LIMIT n`, typically `LIMIT 1` for "the latest row that satisfies X". In the plan: a `Limit` above a `Filter` above `TableRangeScan` or `TableFullScan`, and the read operator has no `ReadLimit` attribute. Judge by `ReadLimit` on the read operator itself: for a read through a secondary index a separate optimizer rule can place the limit below the main-table lookup while keeping it above any remaining filter on the index rows. Not a finding when the filtered column is part of the key range, or when the key range is known to stay small.

**Problem**: the optimizer copies `LIMIT` into a table read only when the limit sits directly on the read; an `OFFSET` and column-renaming wrappers may stand in between. A condition that cannot become part of the key range stays as a filter between the limit and a primary-key read, so the read is sent without a row limit and continues batch by batch until enough rows pass the filter or the range ends. The cost then depends on how many rows precede the first match, and in the worst case on the size of the whole range, not on `n`.

**Fix**: make the limit reach the read and prove it with `ReadLimit` in the plan.

- Make the condition part of the key range: read through a primary key or a secondary index in which the column compared by equality stands before the range column, for example `(device_id, quality, reported_at)` for the query below. A column placed after the range column would still be applied as a filter (RULE-YQL-04).
- When rows that fail the condition are rare at the read position, read without the condition and check it in application code; run the original filtered query only when the check fails:

```yql
-- primary key: (device_id, reported_at); `quality` is not a key column
SELECT * FROM readings
WHERE device_id = $device_id AND reported_at <= $at
ORDER BY device_id DESC, reported_at DESC
LIMIT 1;
-- application: if the returned row fails the `quality` check, run the original filtered query
```

The fallback must return exactly what the original query returned; it changes cost, not semantics. Keep both queries in one transaction when the result feeds a write.

**Source**: `KqpApplyLimitToReadTable` in <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/opt/physical/kqp_opt_phy_limit.cpp#L184-L279>; the read actor sends a row limit to the shard only when the read carries one — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/runtime/kqp_read_actor.cpp#L908-L916> and <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/runtime/kqp_read_actor.cpp#L975-L979>; `ReadLimit` attribute — <https://ydb.tech/docs/en/yql/query_plans>; the limit over a read through an index, `KqpRewriteTakeOverIndexRead` — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/opt/logical/kqp_opt_log_indexes.cpp#L5229-L5317>.

### RULE-YQL-02: `ORDER BY ... LIMIT` that the key order cannot serve

**Severity**: High

**What to look for**: `ORDER BY` with `LIMIT` where the directions are mixed — including the implicit ascending default, as in `ORDER BY a, b, created_at DESC` — or where the sort columns do not continue the key of the table or index being read after the columns fixed by equality in `WHERE`. In the plan: `TopSort` or `Sort` fed directly by a read of the whole matching range, with neither `Reverse` nor `ReadLimit` on the read operator. The rule concerns row-oriented tables. A final `TopSort` over rows that an index read has already limited is not this defect (RULE-YQL-07).

**Problem**: rows of a table and of an index are stored in key order, so a read can return them already sorted, forward or in reverse, and stop after `n` rows. That works only for one-way sorting along the key. With mixed directions or a non-key order the sort stays in the plan, and every row matching `WHERE` is read to return `n` of them. The documentation gives the pair explicitly: for `WHERE a = $var1 AND b > $var2`, `ORDER BY a, b DESC LIMIT 1` reads all matching index rows, while `ORDER BY a DESC, b DESC LIMIT 1` reads one.

**Fix**: sort along the key in one direction.

```yql
-- key: (a, b)
SELECT * FROM t
WHERE a = $a AND b > $b
ORDER BY a DESC, b DESC
LIMIT 1;
```

Changing the direction of a column fixed by equality does not change the result, so this rewrite is safe. The documented form lists such columns with the same direction as the rest; at the cited commit the optimizer also accepts an `ORDER BY` that leaves them out. When the mixed directions apply to columns that vary, the order is part of the required result: keep it and treat the sort as its cost. If the required order follows no existing key, the options are an index whose key is the equality columns followed by the sort column (RULE-YQL-07, RULE-YQL-08), or accepting the sort when the matched set is known to be small. Confirm with `ReadLimit`, and `Reverse: true` for a descending order, on the read operator.

**Source**: one-way sorting examples in <https://ydb.tech/docs/en/dev/secondary-indexes#create>; sort removal over a table read, `KqpRemoveRedundantSortOverReadTable` — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/opt/physical/kqp_opt_phy_sort.cpp#L142-L219>; which sort keys count as key order, `IsSortKeyPrimary` — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/opt/kqp_opt.cpp#L283-L328>; unit test `ReverseMixedOrderNotOptimized` — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/ut/opt/kqp_sort_ut.cpp#L186-L208>.

### RULE-YQL-03: Latest row selected with a `MAX` subquery

**Severity**: Medium

**What to look for**: `WHERE col IN (SELECT MAX(col) FROM t WHERE <same conditions>)`, `col = (SELECT MAX(...))`, or a join of a table with its own `GROUP BY ... MAX(...)` result, where `col` continues the key after the columns fixed by equality. In the plan: an `Aggregate` fed by a read of the whole matching range.

**Problem**: a table read gets a row limit only from a `LIMIT` placed directly on it (RULE-YQL-01); an aggregate provides none, so it consumes every row its input returns in order to produce one value. An ordered read along the key returns the same row directly, and the documentation states that with one-way sorting and `LIMIT 1` only one row is read. Check the plan instead of assuming: the defect is the aggregate over the full range, not the subquery syntax.

**Fix**:

```yql
-- key: (a, b)
SELECT * FROM t
WHERE a = $a AND b <= $b
ORDER BY a DESC, b DESC
LIMIT 1;
```

The two forms are equivalent only when the maximum identifies a single row: with duplicates the `MAX` form returns all of them and `LIMIT 1` returns one. If the query also filters by a non-key column, RULE-YQL-01 applies to the rewritten query. For "latest row per group" over many groups, compare the plans before rewriting; the rewrite pays off for one group addressed by its key.

**Source**: <https://ydb.tech/docs/en/dev/secondary-indexes#create>; unit test `ReverseLimitOptimized`, which expects a row limit and a reverse read for `ORDER BY <key> DESC LIMIT 1` — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/ut/opt/kqp_sort_ut.cpp#L260-L279>.

### RULE-YQL-04: Key column skipped in the predicate

**Severity**: High

**What to look for**: a composite primary key or index key `(a, b, c)` and a `WHERE` that constrains `a` and `c` but not `b`, or only non-leading columns; a range condition on one key column followed by separate conditions on later ones (`a > $x AND b > $y`). In the plan: `TableFullScan`, or `TableRangeScan` whose `ReadRange` shows `(-∞, +∞)` for the skipped column while the later condition appears in a `Filter`; for ranges computed at run time, `ReadRangesKeys` that ends before the constrained column.

**Problem**: a read is a range over the key. A condition narrows that range only while every preceding key column is fixed by a point condition (`=`, `IN`, `IS NULL`); after the first unbound or range-bounded column, later conditions are applied as a filter to everything the range returns. The documentation states that for an index on `(a, b)`, `WHERE a > $var1 AND b > $var2` is equivalent to `WHERE a > $var1` in terms of applying the index, and that `WHERE b = $var1` cannot use it.

**Fix**: bind the skipped column so that the later condition becomes part of the range.

- Add the equality that the query actually implies.
- When the column takes a known set of values, pass them as a list — `AND b IN $b_values` with `$b_values` declared as `List<...>` — so each value gives its own point prefix. Make the parameter types match the key column types. Keep the list bounded: above the server's limit on the number of ranges (`ExtractPredicateRangesLimit`, 10000 by default at the cited commit) the range for those columns is replaced by a full range.
- For a cursor over several non-null key columns use one tuple comparison in key order, `(a, b) > ($a, $b)`. If a cursor column can be `NULL`, follow RULE-YQL-09.
- Otherwise read through an index whose key starts with the constrained columns (RULE-YQL-06).

**Source**: index usage rules in <https://ydb.tech/docs/en/dev/secondary-indexes#create> and point conditions in <https://ydb.tech/docs/en/dev/secondary-indexes#automatic-use>; full-scan example in <https://ydb.tech/docs/en/dev/optimization/plans>; selecting by a list of keys — <https://ydb.tech/docs/en/faq/yql#explicit-keys>; range-count limit — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/protos/table_service_config.proto#L335> and <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/yql/essentials/core/extract_predicate/extract_predicate_impl.cpp#L1130-L1145>.

### RULE-YQL-05: Optional filter written as `col = $p OR $p IS NULL` on a non-leading key column

**Severity**: Medium

**What to look for**: one query text that serves several filter combinations through `(col = $p OR $p IS NULL)`, `($flag OR col <= $d)` or a similar disjunction, where `col` is a key column of the read but not its first one. In the plan: the read range ends at the columns before `col` and the disjunction appears in a `Filter`. Not a finding when `col` is the first key column of the table or index being read: there the range is computed at run time from the parameter value.

**Problem**: a branch that references no column is a run-time constant for the predicate extractor. It keeps an `OR` of such a constant and a range only when the range starts at the first key column; when the branches start at different key positions it rebuilds the whole disjunction as a residual filter. The read then covers the whole preceding prefix even when the parameter is set.

**Fix**: decide in application code which filters are set and send a query text that contains only those conditions. Keep every value a bound parameter: each distinct text is compiled separately, and a later call with the same text can reuse that compilation while it is still cached on the node that serves it. Verify with `--explain` for the case where the parameter is set.

**Source**: predicate extractor — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/yql/essentials/core/extract_predicate/extract_predicate_impl.cpp#L1306-L1313> (branches at different key positions) and <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/yql/essentials/core/extract_predicate/extract_predicate_impl.cpp#L1875-L1888> (run-time range for the first key column); unit test `OrWithConst` — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/yql/essentials/core/extract_predicate/ut/extract_predicate_ut.cpp#L451-L466>; compile cache keyed by the query text — <https://ydb.tech/docs/en/dev/optimization/parameterized-queries>.

### RULE-YQL-06: Predicate on a non-key column read as a full scan

**Severity**: High

**What to look for**: `SELECT ... FROM t WHERE <column that is not a prefix of the primary key> = $value` without `VIEW`, on a table that grows; `UPDATE` or `DELETE ... WHERE <non-key column> = $value`. In the plan: `TableFullScan` on the main table. Establish from the schema whether a secondary index starts with that column.

**Problem**: without a usable key prefix the read covers the whole table, and its cost grows with the table. A secondary index is read when the query names it with `VIEW`, or when automatic index selection picks it. The documentation describes that selection as experimental and rule-based, and the same page states that a query without `VIEW` results in a full scan, so the plan on the target server version decides, not the mere existence of the index. `UPDATE`, `UPSERT` and `REPLACE` do not accept an index: `UPDATE ... WHERE indexed_field = $value` is documented to scan the table.

**Fix**: name the index, then confirm that the plan no longer shows `TableFullScan` and that the read's `Table` is the index table (`<table>/<index>/indexImplTable`).

```yql
SELECT * FROM orders VIEW idx_customer
WHERE customer_id = $customer_id;
```

For modifications, select the primary keys through the index and apply `UPDATE ... ON` or `DELETE ... ON`:

```yql
$to_update = (
    SELECT order_id, $status AS status
    FROM orders VIEW idx_customer
    WHERE customer_id = $customer_id
);

UPDATE orders ON SELECT * FROM $to_update;
```

If no index starts with the column, adding one is a schema decision with a write cost; see RULE-YQL-08. An asynchronous index can be read only in Stale Read-Only transactions and cannot drive `UPDATE` or `DELETE`.

**Source**: <https://ydb.tech/docs/en/dev/secondary-indexes#use>, <https://ydb.tech/docs/en/dev/secondary-indexes#automatic-use>, <https://ydb.tech/docs/en/dev/secondary-indexes#update>; plan example with and without an index — <https://ydb.tech/docs/en/dev/optimization/plans>; asynchronous index limits — <https://ydb.tech/docs/en/concepts/query_execution/secondary_indexes#async>.

### RULE-YQL-07: Index used for `ORDER BY ... LIMIT` does not contain the filter columns

**Severity**: High

**What to look for**: `FROM t VIEW idx WHERE <equality conditions> AND <cursor condition> ORDER BY <cursor column> LIMIT n` — keyset pagination through an index — where the equality columns are neither in the index key in front of the cursor column nor stored in the index at all. In the plan: an index read bounded only by the cursor column, a lookup into the main table, then `Filter` and `TopSort` or `Limit`; no `ReadLimit` on the index read.

**Problem**: the top-`n` can be moved below the main-table lookup, onto the index read, only when every column of the remaining filter and of the sort key is present in the index table (index key, primary key or `COVER` columns); and the index read gets a row limit only when no filter is left between the limit and that read. Otherwise each page reads index rows and main-table rows for every candidate that the equality conditions later discard, and the cost of a page grows with the data. A final top-`n` over the looked-up rows can remain in a good plan as well; what matters is how many rows the index read returns.

**Fix**: read through an index whose key is the equality columns followed by the sort column, so that the predicate is a range and the requested order is the index order.

```yql
ALTER TABLE tasks ADD INDEX idx_owner_state_task GLOBAL ON (owner_id, state, task_id);
```

The index can be used only after its build completes. Then, as a separate query:

```yql
SELECT * FROM tasks VIEW idx_owner_state_task
WHERE owner_id = $owner_id AND state = $state AND task_id > $last_task_id
ORDER BY owner_id, state, task_id
LIMIT $page_size;
```

The index has a write cost: apply RULE-YQL-08 before proposing it. Confirm with `ReadLimit` on the index read.

**Source**: <https://ydb.tech/docs/en/dev/secondary-indexes#create>; the rule that moves a top-`n` onto an index read: its guards — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/opt/logical/kqp_opt_log_indexes.cpp#L5110-L5118>, and the top-`n` it keeps above the lookup — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/opt/logical/kqp_opt_log_indexes.cpp#L5142-L5155>.

### RULE-YQL-08: Synchronous index added to a write-heavy table for a rare read

**Severity**: Medium

**What to look for**: a migration with `ALTER TABLE ... ADD INDEX ... GLOBAL` (synchronous unless `ASYNC` is given) that is proposed to speed up one read, on a table whose inserts and updates are on a hot path; a second index that differs from an existing one only by column order or by an extra column.

**Problem**: every index is a hidden table that the database maintains. A synchronous index is updated in the same transaction as the table: the transaction is committed only after both are written, and it needs a distributed transaction even when it adds or updates rows in a single partition. Every insert and delete, and every update that changes an indexed column, pays for the index whether or not the read that needs it ever runs, and switching the read off does not remove that cost.

**Fix**: state in the review which write paths will pay for the index and whether the read justifies it. Prefer, in this order: an existing index or a predicate rewritten to use the primary key; replacing an existing index with a re-ordered or covering one instead of adding another; `GLOBAL ASYNC` when the reader tolerates stale data — an asynchronous index does not use distributed transactions, but it gives only eventual consistency and can be read only in Stale Read-Only transactions. An index table has its own partitioning settings, and they cannot be given in `ADD INDEX`; set them afterwards when the table is loaded:

```yql
ALTER TABLE orders ALTER INDEX idx_customer SET (AUTO_PARTITIONING_BY_LOAD = ENABLED);
```

**Source**: <https://ydb.tech/docs/en/dev/secondary-indexes#write_performance>; <https://ydb.tech/docs/en/concepts/query_execution/secondary_indexes#sync> and <https://ydb.tech/docs/en/concepts/query_execution/secondary_indexes#async>; index grammar and `ALTER INDEX` settings — <https://ydb.tech/docs/en/yql/reference/syntax/alter_table/indexes>.

### RULE-YQL-09: Keyset cursor or `LIMIT` over a non-unique sort key

**Severity**: Critical

**What to look for**: pagination of the form `WHERE created_at > $cursor ORDER BY created_at LIMIT n` where `created_at` alone does not identify a row; an inclusive cursor (`>=`) that re-reads the boundary row; `ORDER BY <non-unique column> LIMIT 1` whose result is treated as "the" row.

**Problem**: `LIMIT` cuts the result at a row count, not at the end of a group of equal values. A cursor that stores only the non-unique value and continues with `>` skips the remaining rows that share it; with `>=` it returns them again and stops advancing once a page is filled with equal values. `ORDER BY` applies only the criteria it lists, so nothing in the query fixes which of several equal rows comes first, and a different plan or index may return a different one.

**Fix**: extend the sort key with columns that make it unique — normally the rest of the primary key. Use the tuple comparison below only when every cursor column is guaranteed non-null. A column, a key column included, can hold `NULL` unless it is declared `NOT NULL`, and the documentation warns that simple comparison operators then do not work correctly. If a cursor column can be `NULL`, write the condition with explicit `IS NULL` / `IS NOT NULL` expressions that follow the requested order.

For non-null cursor columns, compare the cursor as a tuple in key order:

```yql
SELECT * FROM events
WHERE (created_at, event_id) > ($cursor_created_at, $cursor_event_id)
ORDER BY created_at, event_id
LIMIT $page_size;
```

The order of the fields in the tuple must match the key of the table or index being read. For `LIMIT 1`, add the tie-breaking columns to `ORDER BY`.

**Source**: <https://ydb.tech/docs/en/dev/paging>, including its warning about `NULL` values in key columns; <https://ydb.tech/docs/en/yql/reference/syntax/select/order_by>; the `NOT NULL` column option — <https://ydb.tech/docs/en/yql/reference/syntax/create_table/#column-options>.

### RULE-YQL-10: One request per key in a loop

**Severity**: Medium

**What to look for**: a loop, stream or per-item callback that executes the same single-row `SELECT ... WHERE key = $key` once per element; many executions of one query text per incoming request in traces or query statistics. A loop of independent single-row writes that belong to one transaction is the same defect on the write side: batch them with one statement over `AS_TABLE($rows)`.

**Problem**: each execution is a separate request. The documentation attributes the extra latency of running several queries instead of one primarily to the additional network latency of each query. The number of requests is multiplied by the number of keys, although one query could fetch the same rows.

**Fix**: send the keys as one parameter.

```yql
DECLARE $ids AS List<Uint64>;

SELECT * FROM orders
WHERE order_id IN $ids;
```

For a composite key use a list of tuples, `WHERE (key1, key2) IN $keys` with `$keys` declared as `List<Tuple<...>>`, or join with `AS_TABLE($rows)`. Make the parameter types match the key column types. Do not rely on the order of the result: match rows to inputs by key. Treat a missing key as an absent row only when the result is complete: through Table Service, `ExecuteDataQuery` cuts a result at its result-row limit (1000 by default) and still returns `SUCCESS` with the `truncated` flag set, so a key missing from a truncated result may exist (RULE-YQL-15). Keep each batch small enough that its rows fit that limit — one row per key for a full primary key — and fail on a truncated result. Skip the request when the list is empty, and split unbounded inputs into bounded chunks: the total size of parameter values is limited, and a very long list also runs into the range limit named in RULE-YQL-04.

**Source**: <https://ydb.tech/docs/en/faq/yql#explicit-keys>, <https://ydb.tech/docs/en/faq/yql#key-pairs-in>, <https://ydb.tech/docs/en/faq/yql#transaction-queries>; <https://ydb.tech/docs/en/yql/reference/syntax/select/from_as_table>; parameter size limit and the legacy result-row limit — <https://ydb.tech/docs/en/concepts/limits-ydb#query>.

### RULE-YQL-11: Non-interactive transaction sent as several requests

**Severity**: Medium

**What to look for**: begin transaction, statement, statement, commit — where no statement's input depends on application code inspecting an earlier statement's result; an explicit begin or commit call wrapped around a single statement. For Go and C++ code the language rules RULE-GO-09, RULE-GO-10 and RULE-CPP-08 describe related defects at the level of SDK calls; cite them as well when their own conditions hold.

**Problem**: one query may contain several statements, and they run in one transaction; a single request can both begin a transaction and commit it. Separate begin and commit calls and one request per statement each add a round trip. The documentation recommends formulating the whole transaction as a single YQL query when it does not need to be interactive, and notes that a transaction whose body is fully formed before accessing the database can be processed more efficiently.

**Fix**: put the statements into one parameterized query and commit with the same request, using the SDK's transaction control that begins and commits in one call.

```yql
DECLARE $orders AS List<Struct<order_id: Uint64, status: Utf8>>;
DECLARE $events AS List<Struct<event_id: Uint64, order_id: Uint64, kind: Utf8>>;

UPSERT INTO orders SELECT * FROM AS_TABLE($orders);
UPSERT INTO order_events SELECT * FROM AS_TABLE($events);
```

Both writes are committed or rolled back together. DDL statements cannot be mixed with DML in one transaction. Keep an interactive transaction when application code has to decide between statements; then let the first query begin it and the last query commit it.

**Source**: <https://ydb.tech/docs/en/concepts/transactions#language-yql>; <https://ydb.tech/docs/en/faq/yql#transaction-queries>; `TransactionControl` with `begin_tx` and `commit_tx` — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/public/api/protos/ydb_query.proto#L108-L115>; transaction control through `ExecuteQuery` flags is the recommended form — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/public/api/grpc/ydb_query_v1.proto#L19-L23>.

### RULE-YQL-12: Existence check sent before a write

**Severity**: Medium

**What to look for**: a `SELECT` by key followed by a separate `INSERT`, `UPDATE` or `UPSERT` request for the same key, where the read only decides whether to write ("does it exist?", "get or create"); the two requests running in different transactions.

**Problem**: the probe adds a request. When it runs outside the transaction of the write, its answer may be stale by the time the write arrives: two callers can both see "absent" and both write. The write statements can enforce or report the condition themselves.

**Fix**: let the write carry the condition, in one request.

- The row must not exist: use `INSERT`. An existing primary key makes it fail with `PRECONDITION_FAILED`. Other violated constraints return the same status — a unique secondary index, the row size limit — so the status alone does not prove that the row exists: read the row by its key in a new transaction, report "already exists" only when it is there, and propagate the error otherwise. Do not match on the message text.
- The row must exist: use `UPDATE ... WHERE <key> = $key RETURNING <key>`; an empty result means that there was no such row.
- "Get or create": read the row and insert it if absent in one transaction. In Serializable mode a conflicting concurrent change invalidates the transaction's locks and it fails with a retryable `ABORTED` status, so retry the whole transaction.

**Source**: <https://ydb.tech/docs/en/yql/reference/syntax/insert_into>; `UPDATE ... RETURNING` — <https://ydb.tech/docs/en/yql/reference/syntax/update>; <https://ydb.tech/docs/en/concepts/transactions#serializable>; other causes of `PRECONDITION_FAILED` — <https://ydb.tech/docs/en/concepts/query_execution/secondary_indexes#unique> and <https://ydb.tech/docs/en/concepts/limits-ydb#query>.

### RULE-YQL-13: Conditional write reported as success without checking its effect

**Severity**: Critical

**What to look for**: a compare-and-set `UPDATE ... WHERE <key> = $key AND version = $expected`, or another write guarded by a condition, after which the code continues as if the row was written: no `RETURNING`, no check of the result, and the surrounding transaction commits other writes that assume it happened.

**Problem**: a write whose condition matches no row is not an error. The statement completes successfully and changes zero rows. Code that treats "no error" as "written" silently loses the update and may commit dependent writes on top of it.

**Fix**: make the statement report what it changed and branch on the result.

```yql
UPDATE orders
SET status = $new_status, version = version + 1
WHERE order_id = $order_id AND version = $expected_version
RETURNING order_id;
```

An empty result set means that the guard did not match: do not commit dependent writes; re-read and then reconcile or reject according to the business rule. `RETURNING` is documented for `INSERT`, `UPSERT`, `UPDATE` and `DELETE`.

**Source**: <https://ydb.tech/docs/en/yql/reference/syntax/update>, <https://ydb.tech/docs/en/yql/reference/syntax/insert_into>, <https://ydb.tech/docs/en/yql/reference/syntax/upsert_into>, <https://ydb.tech/docs/en/yql/reference/syntax/delete>; unit test for an `UPDATE` without matching rows (success, zero affected rows) — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/ut/cost/kqp_affected_rows_pg_ut.cpp#L1203-L1208>.

### RULE-YQL-14: Whole-row `UPSERT` over state written by another operation

**Severity**: Critical

**What to look for**: `UPSERT INTO t SELECT * FROM AS_TABLE($rows)`, or an `UPSERT` that lists every column, fed from an object that was built from scratch (initial status, empty processing fields) or read in an earlier, already finished transaction — while the key may already exist because of redelivery, retries or concurrent workers.

**Problem**: for an existing key `UPSERT` updates every column it lists without looking at the current state of the row. Listing all columns from a stale or freshly built object can overwrite what another operation has already written to the row — status, totals, processing results — with no error: the last writer wins.

**Fix**: write only what this operation owns and make the intent explicit.

- The row must be new: use `INSERT`. An existing key fails with `PRECONDITION_FAILED`. Other constraint violations return the same status, so confirm by reading the row by its key before treating the failure as "already created", and propagate it otherwise. The failure rejects the whole statement, including the rows of a batch that were new, so acknowledge a batch only when every row of it is confirmed as stored, and write the missing rows again otherwise.
- The operation changes some fields: list only the columns it owns. Use a partial `UPSERT` only if each omitted non-key column is nullable or has a default. An `UPSERT` that omits a `NOT NULL` column without a default is rejected whether or not the row already exists, because the check compares the statement's columns with the table schema. For an existing row `UPSERT` preserves the columns it does not list; for a new row such a column gets its schema default, if it has one. A narrowed `UPSERT` therefore no longer supplies an explicit initial value: when the first write used to set one, such as an initial status, make sure that the column's `DEFAULT` provides it or that the row is created through a path that sets it. When a separate path creates the row, change only the owned columns with `UPDATE` and check its outcome (RULE-YQL-13). Do not switch to `REPLACE`, which resets unlisted columns to their default values.
- The write depends on state read earlier: read and write in the same Serializable transaction, or keep an expected-version condition and check its outcome (RULE-YQL-13).

**Source**: <https://ydb.tech/docs/en/yql/reference/syntax/upsert_into>, <https://ydb.tech/docs/en/yql/reference/syntax/replace_into>, <https://ydb.tech/docs/en/yql/reference/syntax/insert_into>; other causes of `PRECONDITION_FAILED` — <https://ydb.tech/docs/en/concepts/query_execution/secondary_indexes#unique>; unit test for `UPSERT` that omits a column with a default, on a new and on an existing row — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/ut/scheme/kqp_default_expr_ut.cpp#L475-L487>; the check that rejects a write without a `NOT NULL` column that has no default — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/provider/yql_kikimr_type_ann.cpp#L1375-L1389>, and its unit test for `UPSERT` — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/ut/opt/kqp_not_null_ut.cpp#L591-L623>; unit test for an `UPDATE` that leaves a `NOT NULL` column unchanged — <https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/ut/opt/kqp_not_null_ut.cpp#L33-L76>.

### RULE-YQL-15: Completeness logic built on the Table Service 1000-row truncation

**Severity**: Critical

**What to look for**: a paging loop that decides whether to continue by the result set's truncation flag; a page size assumed to be 1000 without a `LIMIT` in the query; totals computed in application code from an unbounded `SELECT`; tests that expect a truncated result or a truncation error. It usually surfaces when code moves from Table Service to Query Service. For Go and C++ code cite RULE-GO-01 or RULE-CPP-01 as well when their own conditions hold.

**Problem**: the 1000-row cap is a legacy Table Service limit. `ExecuteDataQuery` returns at most 1000 rows per result set and sets the `truncated` flag, with status `SUCCESS`. Query Service replaced that API: its result sets can be arbitrarily large and are streamed in parts, and with default settings no such cap applies. Logic tied to the flag therefore fails silently on either side: under Table Service an unchecked flag drops everything past row 1000; under Query Service the flag no longer signals "more rows", so a loop that pages with `LIMIT` but continues only while the result is truncated stops after its first page.

**Fix**: make completeness explicit in the query. Paginate by key with `LIMIT $page_size` and continue while a page, read to its end, returns `$page_size` rows. The truncation flag is not the "more pages" signal, but it is not noise either: a truncated page was cut below the requested limit, so treat it as an incomplete read and fail. While the code can still run through Table Service, keep `$page_size` within its result-row limit (1000 by default); otherwise a page of 1000 rows out of a requested 5000 looks like the last one and the loop stops early. Compute totals in YQL with `SUM` or `COUNT` instead of adding up fetched rows.

**Source**: legacy limits in <https://ydb.tech/docs/en/concepts/limits-ydb#query>; <https://ydb.tech/docs/en/faq/yql#result-rows-limit>; streamed result sets — <https://ydb.tech/docs/en/concepts/query_execution/>; <https://ydb.tech/docs/en/dev/paging>.

### RULE-YQL-16: Named expression used after the statement that modifies its table

**Severity**: Critical

**What to look for**: `$x = (SELECT ... FROM t ...);`, then a statement that writes to `t`, then another statement — a guard, a second write, a result `SELECT` — that refers to `$x`; compare-and-set scripts in which the "expected" check can be evaluated again after the first write.

**Problem**: a named expression is not a stored value: the original subquery is substituted at each point of use. Identical subgraphs may be combined and executed once, but that is decided by the execution graph, not by the text. Reads in a transaction see the changes made earlier in the same transaction. A reference placed after the write can therefore be evaluated against the already modified table, so a guard such as "the version still equals the expected one" may give a different answer to later statements than it gave to the first. A script that happens to work on one execution path can change behavior on another.

**Fix**: order the query so that every read of a table precedes its modification; the documentation recommends this order for efficiency as well. Return what the caller needs from a `SELECT` placed before the write, or from `RETURNING`. When several statements must share one decision, compute it from tables that the query does not modify, or take it from `RETURNING` and let the client act on it inside the same transaction, so that a dependent write still happens only when the guard matched.

**Source**: <https://ydb.tech/docs/en/yql/reference/syntax/expressions#named-nodes>; <https://ydb.tech/docs/en/concepts/transactions#language-yql>.

### RULE-YQL-17: `DISCARD SELECT` combined with positional result sets

**Severity**: Critical

**What to look for**: a query of several statements that contains `DISCARD SELECT`, often around `Ensure(...)`, together with client code that reads later results by a fixed index.

**Problem**: through Query Service, starting from YDB 26.2 and with default server settings, a `DISCARD SELECT` statement is executed in full, including its `Ensure` checks, but its result set is not returned; the other statements keep theirs. Through the legacy interfaces (Table Service, scan queries) `DISCARD` is ignored and the result set is returned, for backward compatibility. The positions of the following result sets therefore differ by one between the two paths, and code with fixed indexes reads the wrong set or fails after the switch.

**Fix**: do not let result positions depend on `DISCARD`. Either remove `DISCARD` so that the check's result set stays in place on both paths, or change the query and the client indexes together when moving to Query Service and re-count them. Where possible keep one result-producing `SELECT` per query.

**Source**: <https://ydb.tech/docs/en/yql/reference/syntax/discard>.

### RULE-YQL-18: Values spliced into the query text

**Severity**: Critical

**What to look for**: string concatenation, interpolation or templating that places per-call values — identifiers, dates, limits, `IN (...)` lists — into YQL text; many query texts in statistics that differ only in literals. For Go and C++ code cite RULE-GO-07 or RULE-CPP-07, which name the SDK calls.

**Problem**: the compilation result is cached on a node and reused only when the query text matches exactly. Each new set of values spliced into the text produces a different text, which the server compiles again even though the structure is the same; only an exact repeat of a text can reuse the cached result. The consequences are higher latency at the compilation stage, more CPU load, and worse reuse of the limited per-node cache. Values concatenated into the text also become part of the query syntax.

**Fix**: keep the text fixed and pass every value through the SDK's typed parameter API, referring to it as `$name`. Pass lists as `List<...>` parameters (`IN $ids`, `AS_TABLE($rows)`) instead of generating a literal list.

```yql
DECLARE $user_id AS Uint64;
DECLARE $status AS Utf8;

SELECT id, name FROM users
WHERE id = $user_id AND status = $status;
```

**Source**: <https://ydb.tech/docs/en/dev/optimization/parameterized-queries>; <https://ydb.tech/docs/en/yql/reference/syntax/declare>.
