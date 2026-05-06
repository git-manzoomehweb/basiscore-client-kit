# §28 — AlaSQL — Client-side SQL Engine

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §6 Default settings / §8 `$bc.util` Namespace](./BasisCore-Complete-Reference-v2.39.6.md#6-host-configuration)
>
> Related chapters in this documentation pack:
> [`02-09-inlinesource.md`](./02-09-inlinesource.md),
> [`02-10-dbsource.md`](./02-10-dbsource.md),
> [`06-host-configuration.md`](./06-host-configuration.md),
> [`08-bc-util-namespace.md`](./08-bc-util-namespace.md),
> [`23-gaps-unverified.md`](./23-gaps-unverified.md)

This chapter explains **how BasisCore Client v2.39.6 actually integrates with AlaSQL, where the runtime loads it from, which methods expose SQL functionality, what the verified `$bc.util.source.*` helpers do, how `sort` / `postsql` / `format="sql"` / `format="join"` member options use AlaSQL internally, what `LocalDataBase` is for, and what authoring patterns are safe to rely on**.

AlaSQL is one of the most useful integrations in the BasisCore client, and one of the most under-explained in the existing documentation. It appears as a passing mention in the `dbsource`, `inlinesource`, and host-configuration chapters, but it is substantial enough — and central enough to "shape data on the client without round-tripping the server" — that it deserves a single chapter that ties everything together.

---

## Why this chapter matters

If you have ever wondered:

- "Where does `dbLibPath: '/alasql.min.js'` actually load AlaSQL into?"
- "What does `sort="age desc"` actually run when the data arrives on the client?"
- "What does the `[sourceId]` syntax in a `postsql` query mean, and how is it different from inline SQL?"
- "Can I run my own SQL against a published BasisCore source from JavaScript?"
- "Is there really a localStorage-backed SQL engine inside BasisCore?"

— then this chapter is for you. The verified runtime answers all five of those, but the answers are scattered across `dbsource`, `inlinesource`, host configuration, and `$bc.util.source` documentation. This chapter consolidates them.

---

## Verified implementation evidence in v2.39.6

The bundle exposes a small but coherent SQL surface:

- a `getOrLoadDbLibAsync()` method on the runtime context,
- a `dbLibPath` host option,
- three SQL helpers under `$bc.util.source`: `sortAsync(...)`, `filterAsync(...)`, `runSqlAsync(...)`,
- two member-level options on `inlinesource` and `dbsource`: `sort` and `postsql`,
- two member-level formats on `inlinesource`: `format="sql"` and `format="join"`,
- and a `LocalDataBase` class for localStorage-backed AlaSQL persistence.

Each is documented below with the verified bundle behavior.

The default `host.settings` confirm the load path:

```javascript
{
  // ...
  dbLibPath: "/alasql.min.js",
  // ...
}
```

For the broader settings model, see [`06-host-configuration.md`](./06-host-configuration.md).

---

## The AlaSQL integration in one sentence

In BasisCore Client v2.39.6, AlaSQL is **a lazy-loaded, optional client library that BasisCore wraps with a small set of source-aware helpers, used either explicitly through `$bc.util.source.*` methods or implicitly through `sort` / `postsql` / `format="sql"` / `format="join"` member options to shape published source data without round-tripping the server**.

That single sentence accounts for everything else in this chapter.

---

## How AlaSQL is loaded

The verified `getOrLoadDbLibAsync()` body is approximately:

```javascript
async getOrLoadDbLibAsync() {
  let lib;
  if (typeof alasql === "undefined") {
    if (Util.IsNullOrEmpty(this.options.dbLibPath)) {
      throw new ClientException(
        "Error in load 'alasql'. 'DbLibPath' not configure properly in host object."
      );
    }
    lib = await $bc.util.getLibAsync("alasql", this.options.dbLibPath);
  } else {
    lib = alasql;
  }
  return lib;
}
```

Three rules follow.

### 1. AlaSQL is loaded on demand

The runtime never loads AlaSQL eagerly. It is only fetched when a feature actually needs it — the first call to `sortAsync`, `filterAsync`, `runSqlAsync`, `postsql`, `sort`, `format="sql"`, `format="join"`, or `LocalDataBase`.

That keeps page weight low when AlaSQL is not used. The library is around 100 KB minified, and many production pages never need it at all.

### 2. A pre-loaded `alasql` global wins

If `window.alasql` already exists (because you bundled it into your application or loaded it from a `<script>` tag yourself), the runtime uses that and skips fetching `dbLibPath`. This is the recommended pattern when you control the bundle.

### 3. `dbLibPath` is the safe fallback

If AlaSQL is not pre-loaded and the runtime needs it, it calls `$bc.util.getLibAsync("alasql", this.options.dbLibPath)`. The default value is `/alasql.min.js`, but you should configure an explicit path in production:

```javascript
const host = {
  dbLibPath: "/assets/vendor/alasql.min.js"
};
```

If `dbLibPath` is empty and AlaSQL is needed, the runtime throws a `ClientException` with the exact message above. That error message in the console is your strongest signal that you forgot to configure the SQL engine.

For the broader `getLibAsync` mechanism, see [`08-bc-util-namespace.md`](./08-bc-util-namespace.md).

---

## The three explicit SQL helpers

These are the verified methods on the `$bc.util.source` namespace.

### `$bc.util.source.sortAsync(source, expression, context)`

Verified body:

```javascript
async sortAsync(source, expression, context) {
  const lib = await context.getOrLoadDbLibAsync();
  return new Data(
    source.id,
    lib(`SELECT * FROM ? order by ${expression}`, [source.rows]),
    source.cloneOptions()
  );
}
```

It runs `SELECT * FROM ? order by <expression>` using AlaSQL with the source's `rows` array as the positional parameter, then wraps the result in a new `Data` object that preserves the original source's id and options.

The expression is whatever AlaSQL's ORDER BY clause accepts: `"age desc"`, `"lastName, firstName"`, `"price asc, name desc"`, etc.

This is what `sort=` member option uses internally.

### `$bc.util.source.filterAsync(source, where, context)`

Verified body:

```javascript
async filterAsync(source, where, context) {
  if (this.isNullOrEmpty(where)) {
    return source.rows;
  }
  const lib = await context.getOrLoadDbLibAsync();
  return lib(`SELECT * FROM ? [${source.id}] where ${where}`, [source.rows]);
}
```

Two important differences from `sortAsync`:

- it returns **rows** (a plain array), not a wrapped `Data` object,
- it accepts a `WHERE` expression and applies it directly.

This helper is used internally by face renderers when a `<face filter="...">` attribute needs to evaluate against the underlying source rows. See [`02-01-print.md`](./02-01-print.md) for face-level filtering.

### `$bc.util.source.runSqlAsync(source, sql, context)`

Verified body:

```javascript
async runSqlAsync(source, sql, context) {
  const lib = await context.getOrLoadDbLibAsync();
  return new Data(
    source.id,
    lib(Util.ReplaceEx(sql, `\\[${source.id}\\]`, "?"), [source.rows]),
    source.cloneOptions()
  );
}
```

This is the most general helper. It runs an arbitrary SQL string against a single source, with one critical detail: **the literal `[sourceId]` token in the SQL is replaced with `?`** (AlaSQL's positional parameter), and the source's rows are passed as the parameter array.

So if you call:

```javascript
const filtered = await $bc.util.source.runSqlAsync(
  productsSource,
  "SELECT name, price FROM [products.list] WHERE price > 100",
  context
);
```

the actual query that AlaSQL sees is:

```sql
SELECT name, price FROM ? WHERE price > 100
```

with `productsSource.rows` bound to the positional parameter.

This `[sourceId] → ?` substitution is the same convention used by `postsql=`, `format="sql"`, and `format="join"` internally.

### Why these helpers are wrapped instead of being raw `alasql(...)` calls

Three reasons.

- The helpers preserve the source's `id` and `options` (key field name, status field name, merge type) so that the resulting Data can replace the original source semantically.
- The helpers transparently support the `[sourceId]` substitution so that authoring SQL can name the source naturally.
- The helpers go through `getOrLoadDbLibAsync()` so that AlaSQL is loaded lazily.

Calling raw `alasql(...)` directly works but loses all three benefits.

---

## Member-level SQL options on `inlinesource` and `dbsource`

When you author a member inside `<basis core="inlinesource">` or `<basis core="dbsource">`, three attributes turn AlaSQL into a declarative shaping pipeline:

- `sort=` — order rows after fetch
- `postsql=` — run an arbitrary SQL transformation after fetch
- `format=` — choose a special multi-source member type (`sql` or `join`)

These attributes are read once at member parse time, into tokens (see [`26-token-and-prototype-extensions.md`](./26-token-and-prototype-extensions.md)), and applied during `addDataSourceAsync`.

The verified flow is:

```javascript
async addDataSourceAsync(rows, parentName, options) {
  const sourceId  = `${parentName}.${this.name}`.toLowerCase();
  const preview   = await this.previewToken?.getValueAsync();
  const sortExpr  = await this.sortToken?.getValueAsync();
  const postSql   = await this.postSqlToken?.getValueAsync();

  let lib;

  if (postSql) {
    if (!Util.HasValue(lib)) lib = await this.context.getOrLoadDbLibAsync();
    rows = lib(Util.ReplaceEx(postSql, `\\[${sourceId}\\]`, "?"), [rows]);
  }

  if (sortExpr) {
    if (!Util.HasValue(lib)) lib = await this.context.getOrLoadDbLibAsync();
    rows = lib(`SELECT * FROM ? order by ${sortExpr}`, [rows]);
  }

  Util.addRowNumber(rows);

  this.context.setSource(new Data(sourceId, rows, options), preview);
}
```

Three rules follow from this flow.

### 1. `postsql` runs before `sort`

If both attributes are present, `postsql` is applied first, then `sort` is applied to the result. That is intentional — `postsql` is for shaping (filtering, joining, computing columns), and `sort` is the final ordering step. You should not duplicate ORDER BY logic between them.

### 2. AlaSQL is loaded at most once per member

The helper `Util.HasValue(lib)` guards `getOrLoadDbLibAsync()`. So a member with both `postsql` and `sort` only triggers one library load.

### 3. `rownumber` is auto-added after AlaSQL processing

`Util.addRowNumber(rows)` injects a `rownumber` column into each row, starting at 1, **after** the SQL transformations have run. This means:

- the rownumber reflects the final row order after sort,
- you can reference it in subsequent commands as `@rownumber@` in face templates,
- but referencing it inside `postsql` or `sort` does not work, because it doesn't exist yet at that point.

### Authoring example

```html
<basis core="dbsource" name="products" run="atclient">
  <member name="cheap"
          sort="price asc"
          postsql="SELECT name, price FROM [products.cheap] WHERE price < 100">
    SELECT name, price FROM products WHERE category = 'budget'
  </member>
</basis>
```

What happens:

1. The original SQL (`SELECT name, price FROM products WHERE category = 'budget'`) runs server-side.
2. The result is returned as raw rows.
3. `postsql` further filters those rows on the client, keeping only `price < 100`.
4. `sort` orders them by ascending price.
5. `rownumber` is added.
6. The source is published as `products.cheap`.

For the broader command authoring model, see [`02-10-dbsource.md`](./02-10-dbsource.md).

---

## `format="sql"` — multi-source SQL on the client

When you set `format="sql"` on a `<member>` inside `<basis core="inlinesource">`, the member behavior changes substantially. Instead of using its body as raw rows, the runtime treats the body as a SQL query and runs it against multiple already-published sources at once.

The verified flow is:

```javascript
async ParseDataAsync() {
  const rawSql = await this.element.textContent.ToStringToken(this.context).getValueAsync();
  const memberAttr = this.element.GetStringToken("datamembername", this.context);

  const requestedSources = memberAttr
    ? (await memberAttr.getValueAsync()).split(",")
    : this.GetSqlSources(rawSql);

  const sources = await Promise.all(
    requestedSources.map(name => this.context.waitToGetSourceAsync(name))
  );

  const lib = await this.context.getOrLoadDbLibAsync();
  const tempDb = new lib.Database();

  sources.forEach(source => {
    tempDb.exec(`CREATE TABLE [${source.id}]`);
    tempDb.tables[source.id].data = source.rows;
  });

  return tempDb.exec(rawSql);
}

GetSqlSources(sql) {
  const regex = /\[([^\]]+)\]/g;
  return Array.from(sql.matchAll(regex), m => m[1])
    .filter((v, i, a) => a.indexOf(v) === i);
}
```

This is much more powerful than `postsql`, because the SQL can reference **multiple sources** as if they were tables.

### How table names are resolved

Two modes:

- if `datamembername="a.list,b.list"` is provided, those are the names that get awaited,
- otherwise, the runtime scans the SQL body for `[name]` matches and treats each unique match as a source name.

In both cases, the runtime calls `waitToGetSourceAsync(name)` for each name. So the `format="sql"` member **waits for all referenced sources to exist** before running.

### How tables are populated

A fresh `alasql.Database` is created (in-memory, not localStorage). For each source, the runtime creates an empty table named exactly `[sourceId]` and assigns `source.rows` directly to its `.data` property. AlaSQL accepts this assignment and treats the array as the table's row backing.

That is why the table name in the SQL must exactly match the source id, including the dotted form: `[products.list]`, `[cms.query]`, `[my.api.result]`.

### Authoring example — joining two sources on the client

```html
<basis core="inlinesource" name="report" run="atclient">
  <member name="enriched" format="sql">
    SELECT
      o.id,
      o.amount,
      c.name AS customerName,
      c.email
    FROM [orders.list] o
    INNER JOIN [customers.list] c ON o.customerId = c.id
    WHERE o.status = 'paid'
  </member>
</basis>
```

What happens:

1. The runtime scans the SQL and finds two source references: `orders.list` and `customers.list`.
2. It awaits both sources via `waitToGetSourceAsync(...)`.
3. It creates a temporary AlaSQL database with two tables.
4. It runs the join query and returns the joined rows.
5. It publishes the result as `report.enriched`.

This is the verified, idiomatic way to join data on the client.

### Authoring caution

Because the table is just `source.rows` directly, AlaSQL operations that mutate the table (`UPDATE`, `DELETE`, `INSERT`) would mutate the original source's array. The `format="sql"` member is **intended for SELECT-only authoring**. Mutating queries are not part of the documented contract and should be avoided.

For broader inlinesource authoring, see [`02-09-inlinesource.md`](./02-09-inlinesource.md).

---

## `format="join"` — declarative join shorthand

For the common case of joining two sources, the bundle provides a more declarative alternative: `format="join"`. It is implemented as a separate member class.

The verified flow is:

```javascript
async ParseDataAsync() {
  const joinTypeStr  = await this.element.GetStringToken("jointype",     this.context).getValueAsync() || "innerjoin";
  const leftRef      = await this.element.GetStringToken("lefttblcol",   this.context).getValueAsync();
  const rightRef     = await this.element.GetStringToken("righttblcol",  this.context).getValueAsync();

  const joinType = JoinKind[joinTypeStr.toLowerCase()];

  const leftPieces  = leftRef.split(".",  3);  // ["sourceA", "memberA", "colA"]
  const rightPieces = rightRef.split(".", 3);  // ["sourceB", "memberB", "colB"]

  if (leftPieces.length  !== 3) throw new InvalidDataFormat("LeftDataMember", leftRef);
  if (rightPieces.length !== 3) throw new InvalidDataFormat("RightTableColumn", rightRef);

  const leftId  = leftPieces.slice(0, 2).join(".");
  const rightId = rightPieces.slice(0, 2).join(".");

  const leftSource  = await this.context.waitToGetSourceAsync(leftId);
  const rightSource = await this.context.waitToGetSourceAsync(rightId);

  // Build SELECT clause that prefixes columns with their source/member names
  const leftCols  = Object.getOwnPropertyNames(leftSource.rows[0])
    .filter(c => c !== "rownumber")
    .map(c => `ltbl.[${c}] AS [${leftPieces[0]}_${leftPieces[1]}_${c}]`);

  const rightCols = Object.getOwnPropertyNames(rightSource.rows[0])
    .filter(c => c !== "rownumber")
    .map(c => `rtbl.[${c}] AS [${rightPieces[0]}_${rightPieces[1]}_${c}]`);

  let joinKeyword = "JOIN";
  switch (joinType) {
    case JoinKind.innerjoin: joinKeyword = "INNER JOIN"; break;
    case JoinKind.leftjoin:  joinKeyword = "LEFT JOIN";  break;
    case JoinKind.rightjoin: joinKeyword = "RIGHT JOIN"; break;
  }

  const lib = await this.context.getOrLoadDbLibAsync();
  return lib(
    `SELECT ${[...leftCols, ...rightCols].join(",")} FROM ? AS ltbl ${joinKeyword} ? AS rtbl ON ltbl.${leftPieces[2]} = rtbl.${rightPieces[2]}`,
    [leftSource.rows, rightSource.rows]
  );
}
```

### Supported join types

The verified enum maps to:

| `jointype` value | result |
|---|---|
| `innerjoin` (default) | `INNER JOIN` |
| `leftjoin` | `LEFT JOIN` |
| `rightjoin` | `RIGHT JOIN` |

`fulljoin` and `crossjoin` are **not** in the verified enum and are not supported through `format="join"`. If you need them, use `format="sql"`.

### Authoring example

```html
<basis core="inlinesource" name="report" run="atclient">
  <member name="enriched"
          format="join"
          jointype="leftjoin"
          lefttblcol="orders.list.customerId"
          righttblcol="customers.list.id">
  </member>
</basis>
```

What happens:

1. The runtime parses `lefttblcol="orders.list.customerId"` as `(sourceA="orders", memberA="list", colA="customerId")`.
2. It awaits `orders.list` and `customers.list`.
3. It generates a SELECT that aliases each column with its source/member prefix to avoid name collisions.
4. The result has columns named `orders_list_id`, `orders_list_customerId`, ..., `customers_list_id`, `customers_list_name`, etc.
5. It publishes the result as `report.enriched`.

### When to use `format="join"` versus `format="sql"`

Use `format="join"` when:

- you are joining exactly two sources,
- the join is on a single column equality,
- and you want the column-aliasing scheme automatically.

Use `format="sql"` when:

- you are joining three or more sources,
- the join condition is not a single column equality,
- you need WHERE filters or aggregates,
- or you want full control over the SELECT clause.

For most real applications, `format="sql"` is the more productive choice. `format="join"` is useful for quick schema-less integration prototypes.

---

## `LocalDataBase` — localStorage-backed AlaSQL

The bundle exports a `LocalDataBase` class on `$bc` itself. It is the verified API for building a persistent, localStorage-backed SQL engine on top of AlaSQL.

The verified class shape is:

```javascript
class LocalDataBase {
  constructor(databaseName, getSchemas) {
    this._dataBaseName = databaseName;
    this._getSchemas = getSchemas;  // callback returning Map<tableName, columnDefs>
  }

  async InitializeAsync() {
    if (!this._db) {
      const created = alasql.exec(
        `CREATE localStorage DATABASE IF NOT EXISTS ${this._dataBaseName}`
      );
      alasql.exec(`ATTACH localStorage DATABASE ${this._dataBaseName}`);
      this._db = alasql.databases[this._dataBaseName];

      if (created === 1) {
        // first time — apply schemas
        for (const [tableName, columnDefs] of this._getSchemas().entries()) {
          const colsSql = Object.getOwnPropertyNames(columnDefs)
            .map(c => `${c} ${columnDefs[c]}`)
            .join(",");
          await this.executeAsync(
            `CREATE TABLE IF NOT EXISTS ${tableName} (${colsSql})`
          );
        }
      }
    }
  }

  async executeAsync(sql, params) {
    if (!this._db) await this.InitializeAsync();
    return new Promise(resolve => {
      this._db.exec(sql, params, (result) => resolve(result));
    });
  }

  async executeAsTableAsync(sql, params) {
    const rows = await this.executeAsync(sql, params);
    const cols = rows.length > 0 ? Object.getOwnPropertyNames(rows[0]) : [];
    const result = [];
    rows.forEach(row => result.push(cols.map(c => row[c])));
    return [cols, ...result];
  }

  async dropAsync() {
    const result = await this.executeAsync(
      `DROP localStorage DATABASE ${this._dataBaseName}`
    );
    this._db = null;
    return result === 1;
  }
}
```

### What it actually does

`LocalDataBase` wraps AlaSQL's `localStorage` storage adapter, which persists the database into `window.localStorage`. The adapter:

- creates the database lazily on first use,
- runs schema-creation queries from your callback only the first time,
- exposes `executeAsync(sql, params)` for ordinary SQL,
- exposes `executeAsTableAsync(sql, params)` which returns `[columnNames, ...rowsAsArrays]` shape,
- exposes `dropAsync()` to remove the database entirely.

### Authoring example

```javascript
const db = new $bc.LocalDataBase("myAppCache", () => {
  const schemas = new Map();
  schemas.set("recentSearches", {
    id: "INT",
    query: "STRING",
    timestamp: "INT"
  });
  return schemas;
});

await db.executeAsync(
  "INSERT INTO recentSearches VALUES (?, ?, ?)",
  [1, "laptops", Date.now()]
);

const recent = await db.executeAsync(
  "SELECT * FROM recentSearches ORDER BY timestamp DESC LIMIT 5"
);
console.log(recent);
```

### Important constraints

Three things are worth knowing before adopting `LocalDataBase`.

1. **Storage limits apply.** localStorage typically caps around 5–10 MB per origin. Storing large datasets here is unsafe.
2. **Schemas only run on first creation.** If you change your schema, you have to bump the database name or call `dropAsync()` first. There is no migration mechanism.
3. **It is not synchronized with BasisCore sources.** A `LocalDataBase` is independent of the source repository. Reading from one and publishing to a source is your responsibility.

For most real applications, the source repository plus `format="sql"` plus periodic API refreshes is a better fit than `LocalDataBase`. `LocalDataBase` is useful for genuine offline scenarios where you need persistent local state.

---

## What SQL is supported in practice

The version-accurate answer is: **whatever AlaSQL itself supports**. BasisCore does not constrain the SQL it passes through. So the supported subset is exactly:

- SELECT with WHERE, GROUP BY, HAVING, ORDER BY, LIMIT
- JOIN variants (INNER, LEFT, RIGHT, FULL OUTER in AlaSQL itself)
- Aggregates (SUM, AVG, COUNT, MIN, MAX, GROUP_CONCAT)
- Subqueries
- CASE expressions
- Common functions (CONCAT, SUBSTR, ROUND, etc.)
- INSERT / UPDATE / DELETE on tables you have created
- DDL (CREATE TABLE, DROP TABLE)

What you should **avoid relying on**:

- AlaSQL features that depend on its filesystem or HTTP loaders (irrelevant in browser),
- streaming query results (BasisCore expects fully-materialized rows),
- AlaSQL-specific extensions that are version-sensitive,
- mutation queries on tables that are aliased to source rows (you would mutate the source array in place).

`23-gaps-unverified.md` §4.4 acknowledges that the full operating envelope is not documented at the BasisCore level. Treat AlaSQL feature reliance as something to validate per-deployment.

---

## Performance considerations

Three rules of thumb help.

### 1. Move heavy filtering to the server

Client-side AlaSQL is fast for small to medium datasets (a few thousand rows). For datasets in the hundreds of thousands of rows, you will see noticeable delay on the first query. Filter and paginate server-side first.

### 2. Use `postsql` for shaping, not for joining many sources

`postsql` operates on a single member. For multi-source joins, use `format="sql"` so that the runtime can prepare the temporary database once.

### 3. Watch repeated `getOrLoadDbLibAsync()` calls

The runtime caches AlaSQL after the first load, but each helper call still goes through `await getOrLoadDbLibAsync()`. The await is cheap but not free. For tight loops over many small queries, build your own `const lib = await context.getOrLoadDbLibAsync();` cache and call `lib(sql, params)` directly.

---

## Verified pitfalls and implementation nuances

### 1. Forgetting to enable `dbLibPath`

If AlaSQL is not pre-loaded and `dbLibPath` is empty, the first SQL operation throws `Error in load 'alasql'. 'DbLibPath' not configure properly in host object.` This is the most common failure mode for teams adopting `dbsource` for the first time.

### 2. Wrong `[sourceId]` casing

Source ids are lowercased by `setAsSource`. So `[Products.List]` will not match a source published as `products.list`. Always lowercase your table references to match.

### 3. Mismatch between `datamembername` and SQL body in `format="sql"`

If you provide `datamembername="a,b"` but the SQL body references `[a]`, `[b]`, `[c]`, the runtime will only await `a` and `b` and the query will fail at execution time because `c` was never created in the temporary database. Either rely on auto-detection (omit `datamembername`) or list all referenced sources.

### 4. `rownumber` is added after AlaSQL

Do not reference `rownumber` inside `postsql` or `sort` — it does not exist yet. Only face templates and downstream commands see it.

### 5. `format="join"` aliases columns aggressively

The output columns are renamed with `${source}_${member}_${col}` prefixes. If a downstream face template expects `name`, you will need `orders_list_name` or similar. This catches teams off-guard.

### 6. AlaSQL versions may behave differently

Different AlaSQL versions have different feature support and edge-case behavior. If you upgrade `alasql.min.js`, validate with your queries before deploying. The bundle does not pin a specific version.

### 7. `LocalDataBase` is not a sync-with-sources mechanism

Storing data into a `LocalDataBase` does not publish a BasisCore source. Reading the rows back and calling `setAsSource(...)` is your responsibility.

### 8. AlaSQL is global

`window.alasql` is the same singleton everywhere. Multiple BasisCore instances on the same page share it. That is normal and intended, but it means that mutating tables in one instance affects all instances.

---

## Worked example — three-source dashboard

```html
<basis core="api" run="atclient" url="/api/orders"    name="orders"></basis>
<basis core="api" run="atclient" url="/api/customers" name="customers"></basis>
<basis core="api" run="atclient" url="/api/products"  name="products"></basis>

<basis core="inlinesource" name="dashboard" run="atclient">
  <member name="enriched" format="sql">
    SELECT
      o.id            AS orderId,
      o.amount        AS amount,
      o.status        AS status,
      c.name          AS customerName,
      p.name          AS productName,
      p.category      AS productCategory
    FROM [orders.api]    o
    JOIN [customers.api] c ON o.customerId = c.id
    JOIN [products.api]  p ON o.productId  = p.id
    WHERE o.status IN ('paid', 'shipped')
  </member>

  <member name="byCategory"
          sort="totalRevenue desc"
          postsql="
            SELECT productCategory, SUM(amount) AS totalRevenue, COUNT(*) AS orderCount
            FROM [dashboard.byCategory]
            GROUP BY productCategory">
    SELECT productCategory, amount FROM [dashboard.enriched]
  </member>
</basis>

<basis core="print"
       run="atclient"
       datamembername="dashboard.enriched">
  <face>
    <div>@orderId@ — @customerName@ bought @productName@ for @amount@</div>
  </face>
</basis>

<basis core="print"
       run="atclient"
       datamembername="dashboard.byCategory">
  <face>
    <div>@productCategory@: @totalRevenue@ across @orderCount@ orders</div>
  </face>
</basis>
```

What happens:

1. Three `api` commands fetch independent JSON payloads and publish them as `orders.api`, `customers.api`, and `products.api`.
2. `dashboard.enriched` joins all three using `format="sql"` and publishes a denormalized order list.
3. `dashboard.byCategory` runs an aggregation `postsql` on top of `dashboard.enriched`, grouped by product category, then sorted by descending revenue.
4. Two `print` commands render the two derived sources.

This is roughly the BasisCore-idiomatic equivalent of a small server-side reporting query, done entirely on the client. For a dataset of a few thousand orders, it runs in well under a second.

---

## Debugging guide

### 1. Confirm AlaSQL is loaded

```javascript
console.log(typeof alasql);   // should be "object" or "function" once any SQL has run
```

If it is `"undefined"` and your queries are failing, check `dbLibPath`.

### 2. Confirm the source id

When `[productList]` does not match any data, log:

```javascript
console.log(context.tryToGetSource("productList"));
console.log(context.tryToGetSource("productlist"));
```

The lowercased id is the one that matters.

### 3. Confirm the SQL body executes outside BasisCore

Copy the rendered SQL into the AlaSQL playground and run it manually with sample data. If it fails standalone, the problem is in the query, not the integration.

### 4. Confirm `postsql` `[id]` substitution

`postsql` replaces `[<full-source-id>]` with `?`. If your `postsql` references `[products]` but the actual source id is `inline.products`, the substitution does not match and AlaSQL receives literal `[products]`, which fails.

### 5. Confirm `format="join"` aliasing

If a downstream face renders empty fields, log the joined source rows directly and check the actual column names. They include the source/member prefix, not just the original column name.

---

## When to use AlaSQL

Use AlaSQL through BasisCore when:

- you need to filter, sort, group, or join data on the client without round-tripping the server,
- the data set is small to medium (under ~50,000 rows),
- the SQL is a natural fit for your transformation,
- and you can ship AlaSQL with your application.

Avoid AlaSQL when:

- the data is large enough that the server should filter and paginate first,
- a plain JavaScript `map`/`filter`/`reduce` would be just as readable for a single transformation,
- the operation is mutation-heavy (better to update the canonical store on the server),
- or you cannot afford the ~100 KB library load on cold start.

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, AlaSQL is a lazy-loaded shaping engine that lives between your published sources and the rendered DOM. Source rows are tables. SQL is the reshaping language. Everything else — `sort`, `postsql`, `format="sql"`, `format="join"`, `runSqlAsync` — is a different way of feeding a query into the same engine.

Internalizing that single picture lets you choose the right authoring tool for any client-side data shape you need.

---

## Suggested progression

After this chapter, the most useful next readings are:

- [`02-09-inlinesource.md`](./02-09-inlinesource.md) for full member authoring
- [`02-10-dbsource.md`](./02-10-dbsource.md) for `dbsource`-specific patterns
- [`06-host-configuration.md`](./06-host-configuration.md) for `dbLibPath` and library deployment
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md) for `$bc.util.source` helpers
- [`23-gaps-unverified.md`](./23-gaps-unverified.md) §4.4 for the operating-envelope confidence boundary

---

## Summary

AlaSQL in BasisCore Client v2.39.6 is implemented as:

- a lazy-loaded library bridged through `getOrLoadDbLibAsync()` and `dbLibPath`,
- three explicit helpers under `$bc.util.source`: `sortAsync`, `filterAsync`, `runSqlAsync`,
- two member-level options on `inlinesource`/`dbsource`: `sort` and `postsql`,
- two member-level formats on `inlinesource`: `format="sql"` (multi-source SELECT) and `format="join"` (declarative two-source join with column aliasing),
- a localStorage-backed `LocalDataBase` class for persistent client SQL,
- and a uniform `[sourceId] → ?` substitution convention that turns BasisCore source ids into AlaSQL positional parameters.

Treating those six facts as the working model is the version-accurate way to design, debug, and extend any client-side SQL workflow on a BasisCore page.
