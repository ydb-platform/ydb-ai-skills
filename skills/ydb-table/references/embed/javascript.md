# Application queries with @ydbjs/query

Use this pattern for applications using the modular YDB JavaScript SDK (`@ydbjs/query` 6.4 or 7.0 alpha). Create the tag once with `import { query } from '@ydbjs/query'` and `let sql = query(driver)`. Pass it to request handlers and await `sql.close()` when its owner shuts down.

```js
let sortColumns = new Map([
  ['name', 'name'],
  ['created', 'created_at'],
])

export async function listUsers(sql, team, sort, signal) {
  let column = sortColumns.get(sort)
  if (column === undefined) throw new RangeError('Unknown sort key')

  let [rows] = await sql`
    SELECT name FROM users
    WHERE team = ${team}
    ORDER BY ${sql.identifier(column)}
  `.signal(signal)
  return rows
}
```

The tag sends ordinary interpolated values as typed parameters. `identifier()` quotes a single name. The application chooses which tables and columns its caller may access. Use `sql.fragment` to compose parameterized expressions. A string separator in `sql.join()` and text passed to `sql.unsafe()` are literal YQL, so keep them under application control. [Tag implementation](https://github.com/ydb-platform/ydb-js-sdk/blob/7cd0f409f7753e352139fb3be356107058ff05ab/packages/query/src/yql.ts)

For an explicit named parameter in SQL text, use a descriptive name such as `$team` and bind it with `.parameter('team', team)`. The tag uses `$p0`, `$p1`, and so on for interpolations, including those in fragments. For a directly interpolated absent value, supply a typed empty Optional matching the column type. [Parameter examples](https://github.com/ydb-platform/ydb-js-sdk/blob/7cd0f409f7753e352139fb3be356107058ff05ab/packages/query/README.md#parameterized-queries)

Use the `tx` tag supplied to `sql.transaction()` for statements that must commit or roll back together. The SDK can retry the whole callback, so keep external effects outside it or make them safe to repeat. For large reads, consume `session.stream()` inside the raw client's retry callback. Check the installed version before importing the raw `QueryClient` class. V6.4 exports it from `@ydbjs/query/client`, and v7 exports it from `@ydbjs/query`. [v6 API and lifecycle](https://github.com/ydb-platform/ydb-js-sdk/blob/7cd0f409f7753e352139fb3be356107058ff05ab/packages/query/README.md#plain-sql-and-streaming) · [v7 API and lifecycle](https://github.com/ydb-platform/ydb-js-sdk/blob/42c7e2a6775086f40ff2cc00429639018c371fed/packages/query/README.md#plain-sql-and-streaming)
