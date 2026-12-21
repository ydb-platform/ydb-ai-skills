# Reading query plans

## What this is

A query plan shows how YDB reaches the rows a query needs: which table or index is read, over which key range, with or without a row limit, and what happens to the rows afterwards. `ydb sql --explain` prints the plan without executing the query; [CLI guidance](cli.md) covers the command, its modes and the safety gates. This page is about reading the result when writing or reviewing a query.

Both representations of a plan — the CLI output and the UI graph — have the result returned to the client at the root, table reads and writes at the leaves, and data transformations at the intermediate nodes. Start from the leaves: the operator that reads a table decides most of the cost.

Sources: <https://ydb.tech/docs/en/dev/optimization/plans>, <https://ydb.tech/docs/en/yql/query_plans>.

## Read operators

| Operator | Meaning |
| --- | --- |
| `TableFullScan` | Full table scan: the key range of the read spans the whole table, and reading all of it costs in proportion to the table size. With `ReadLimit` the read can stop early, so check that attribute and the rows actually read before attributing table-size cost to it. |
| `TableRangeScan` | Reading a table by a primary-key range. A read by a key prefix is a range scan as well. |
| `TablePointLookup` | Reading by specific primary-key values, with all components of the key specified. |

Attributes of a read operator:

| Attribute | What it tells |
| --- | --- |
| `Table` | The table being read. A read through a secondary index names the index table, as in `episodes/title_index/indexImplTable`. |
| `ReadRange` | The key range, one entry per key column. `(-∞, +∞)` for a column means that the query does not bound it. |
| `ReadLimit` | The row limit of the read itself. When it is absent, a `LIMIT` in the query is applied after the read. |
| `Reverse` | `true` when the rows are read in descending key order. |
| `ReadColumns` | The columns that are read. |

A range bounded by query parameters can show the parameter names directly in `ReadRange`, as in `Key [$min_key, $max_key]`. When the ranges are computed at run time, the plan instead names the key columns that take part in them (`ReadRangesKeys`) and, when it is known, the expected maximum number of ranges (`ReadRangesExpectedSize`).

In plans of Table Service data queries, `Limit (Limit: 1001)` and `ReadLimit: 1001` come from the 1000-row result limit of that API — the limit plus one row to detect truncation — and not from a `LIMIT` in the query text.

Sources: <https://ydb.tech/docs/en/yql/query_plans>; attribute names in the plan serializer, [computed ranges](https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/opt/kqp_query_plan.cpp#L857-L870) and [read settings](https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/opt/kqp_query_plan.cpp#L2462-L2483); unit tests for [a full scan that carries a row limit](https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/ut/opt/kqp_ne_ut.cpp#L2143-L2203) and for [parameter names in a range](https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/ut/query/kqp_explain_ut.cpp#L1703-L1735); the result limit in the [default settings](https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/kqp_default_settings.txt#L56-L59), its [limit-plus-one rewrite](https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/provider/yql_kikimr_datasource.cpp#L1153-L1161) and <https://ydb.tech/docs/en/concepts/limits-ydb#query>.

## Operators above the read

| Operator | Meaning |
| --- | --- |
| `Filter` | Keeps the rows for which `Predicate` is true. Compare it with `ReadRange`: a condition that appears here and does not bound the range is applied after the rows are read. |
| `Limit` | Limit on the number of rows. |
| `Sort`, `TopSort` | Sorting, and partial sorting with a limit. Fed directly by a read of the whole matching range, it means that the requested order is not produced by the read. A final `TopSort` over rows that are already limited — after an index read with `ReadLimit` and the lookup of the main-table rows — is expected. |
| `Aggregate` | Grouping and aggregate functions. |
| `Join` | Combining two sources by keys; the join strategy is part of the operation description. |
| `Upsert`, `Delete` | Modifications of a table. |

Stages exchange rows through connections: `UnionAll`, `Merge`, `Broadcast`, `Map`, `HashShuffle`. A `Precompute` is a materialized intermediate result; stages that depend on it run after it completes.

Source: <https://ydb.tech/docs/en/yql/query_plans>.

## Canonical pattern: questions to ask of a plan

1. **Which operator reads each table?** A `TableFullScan` on a table that grows needs a reason.
2. **Does the range use the conditions of the query?** Look for `(-∞, +∞)` in `ReadRange` next to a `Filter` on the same column. An index or key can only be used in the order of its fields: for an index on `(a, b)`, a condition on `b` alone cannot use it.
3. **Is it the intended read?** `Table` tells whether the main table or an index table is read. Naming the index with `VIEW` guarantees the choice.
4. **Does `LIMIT` reach the read?** `ReadLimit` on the read operator answers this; a `Limit` operator elsewhere in the plan does not.
5. **What feeds a `Sort` or `TopSort`?** For `ORDER BY ... LIMIT` over a row-oriented table, one-way sorting along the key lets the read return rows in order — with `Reverse: true` for a descending order — so nothing has to sort the whole matching range. Judge by the read: its range, its direction and `ReadLimit`. A top-`n` above the lookup that follows an index read can remain in a good plan.
6. **Is an `Aggregate` fed by a whole range** where one ordered row would do?

```yql
-- key: (a, b)
SELECT * FROM t
WHERE a = $a AND b > $b
ORDER BY a DESC, b DESC
LIMIT 1;
```

For this query the documentation states that only one row is read, while `ORDER BY a, b DESC LIMIT 1` reads all the rows that match the filter.

### Why this is the pattern

Tables and indexes are sets of rows ordered by their key columns. A read is cheap when the query can be answered from one consecutive key range, in key order, stopping early: its execution time then depends on the number of rows retrieved and not on the total number of rows in the table. Each question above checks one way of losing that property.

Sources: <https://ydb.tech/docs/en/dev/secondary-indexes>, <https://ydb.tech/docs/en/dev/paging>; the top-`n` kept above an index lookup in the [index read rewrite](https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/core/kqp/opt/logical/kqp_opt_log_indexes.cpp#L5118-L5155).

## From plan shape to actual volume

`--explain` shows the shape of the execution, not the volume of data. The documentation recommends checking every query of a transactional application for the amount of I/O it performed and the CPU it used, and making sure that these indicators do not keep growing as the database grows.

- **Query statistics.** `ydb sql --stats full` runs the query and adds execution statistics and the plan to the output; `--explain-analyze` runs it as well. Both really execute the query, so its changes are applied; see [CLI guidance](cli.md) before using them on a statement that writes.
- **System views** under `.sys`, read with `SELECT`:

| View | What to read in it |
| --- | --- |
| `.sys/query_metrics_one_minute` | Per query text and minute: `Count`, `SumReadRows`, `MaxReadRows`, `SumReadBytes`, `SumCPUTime`. Up to 256 queries for the last 6 hours. |
| `.sys/top_queries_by_read_bytes_one_minute` and its `by_duration`, `by_cpu_time` and `_one_hour` variants | The top 5 queries of each interval with `QueryText`, `ReadRows`, `ReadBytes`, `Partitions`. |
| `.sys/partition_stats` | Per partition: `RowCount`, `DataSize`, and cumulative `RowReads`, `RangeReads`, `RangeReadRows`, `RowUpdates` since the last start of the partition's tablet. |

Recent queries that read the most bytes per minute, as given in the documentation:

```yql
SELECT
    IntervalEnd,
    SumReadBytes,
    MinReadBytes,
    SumReadBytes / Count as AvgReadBytes,
    MaxReadBytes,
    QueryText
FROM `.sys/query_metrics_one_minute`
WHERE SumReadBytes > 0
ORDER BY IntervalEnd DESC, SumReadBytes DESC
LIMIT 100
```

A query that runs often and reads far more rows per call than it returns is the one whose plan to open first.

Sources: <https://ydb.tech/docs/en/dev/secondary-indexes#cost>, <https://ydb.tech/docs/en/reference/ydb-cli/sql>, <https://ydb.tech/docs/en/dev/system-views>.

## The schema the plan is read against

A plan is meaningful only next to the primary key and the indexes of the table. `ydb scheme describe <table>` prints the columns with a `Key` column that marks the primary-key columns in key order (`K0`, `K1`, …), and lists the table's secondary indexes with their index columns and cover columns.

Sources: <https://ydb.tech/docs/en/reference/ydb-cli/commands/scheme-describe>; index listing in the [CLI describe output](https://github.com/ydb-platform/ydb/blob/8a226a6096db8d4eda8e6cfc3565e2cadc859d17/ydb/public/lib/ydb_cli/common/describe.cpp#L279-L290).

## Related

- [rules/queries.md](../rules/queries.md) — audit rules for query shape and data access.
- [CLI guidance](cli.md) — running `ydb sql --explain` and the execution gates.
- [Working with data](working-with-data.md) — key design, transaction modes and keyset pagination.
