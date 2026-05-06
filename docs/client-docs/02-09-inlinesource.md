# §2.9 — `inlinesource` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §2 The 18 Core Commands / Data sources](./BasisCore-Complete-Reference-v2.39.6.md#2-the-18-core-commands-ioc-registered)

This chapter explains **what `inlinesource` really does in BasisCore Client v2.39.6, how it differs from simply calling `$bc.setSource(...)`, which member formats are actually validated by the inspected client source, how the generated source names are formed, and how to use it safely in production-oriented client-side work**.

At a high level, `inlinesource` belongs to the **data-source layer** of BasisCore.
Its purpose is to create a new source **inside the client runtime**, without fetching it from an external HTTP/API connection.

However, there is an important practical correction worth making immediately:

> In the inspected v2.39.6 client source, `inlinesource` is best understood as an **in-memory source builder based on `<member>` definitions**, not merely as a generic “inline row container.”

Older documentation and ecosystem examples may describe `inlinesource` as static XML data defined directly in markup.
That mental model is not entirely wrong in broader BasisCore discussions, but the validated client implementation included in this project shows something more specific:

- `inlinesource` reads its child `<member>` elements,
- each member must be converted into an in-memory computation object,
- and the two clearly validated member formats in the inspected source are:
  - `format="join"`
  - `format="sql"`

That makes `inlinesource` especially useful when you want to create a **derived source from other already-published sources**, entirely on the client side.

Related chapters:

- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`07-builtin-sources.md`](./07-builtin-sources.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)

---

## What `inlinesource` is for

Use `inlinesource` when you need to create a source whose rows are:

- computed from other client-side sources,
- joined from two existing sources,
- queried via SQL over one or more already-published sources,
- or published as a named reusable source for later use by `print`, `list`, `view`, `tree`, `chart`, `callback`, or any other BasisCore command.

Typical scenarios:

- joining two in-memory sources before rendering,
- reshaping source data with SQL,
- producing a cleaner “view model” source for UI rendering,
- isolating data-preparation logic from rendering logic,
- or creating a reusable computed source that several components can consume.

In modern client-side BasisCore work, `inlinesource` is especially helpful when you want to keep the UI declarative.
Instead of doing all transformation work in plain JavaScript and then manually pushing the final result, you can express the transformation as a BasisCore source command.

A useful mental model is this:

> `inlinesource` is a **client-side source factory** for producing new sources from other already-available sources.

---

## What the validated v2.39.6 client source actually does

The inspected `InlineSourceComponent.ts` is very small, but it reveals the command’s real behavior quite clearly.

Conceptually, the component does this:

1. reads the command `name`,
2. collects all child `<member>` elements,
3. converts each `<member>` into an in-memory member object,
4. executes each member,
5. and publishes the result as a source named:

```text
<command-name>.<member-name>
```

So this markup:

```html
<basis core="inlinesource" name="list" run="atclient">
  <member name="star" format="join" ... />
</basis>
```

publishes the derived source:

```text
list.star
```

That source can then be used elsewhere:

```html
<basis core="print" datamembername="list.star" run="atclient">
  ...
</basis>
```

This is one of the most important practical points in the whole chapter.
The command itself does **not** publish a source called only `list`.
It publishes one source per member, using the `name.member` pattern.

---

## The most important implementation facts

These are the details that matter most for real work and are directly validated by the inspected v2.39.6 client source.

### 1) The command is member-driven

`InlineSourceComponent` gathers child `<member>` nodes and processes them.
If there are no members, it does nothing.

That means an empty command like this:

```html
<basis core="inlinesource" name="list" run="atclient"></basis>
```

is effectively inert in the inspected client implementation.
It does not create rows by itself.
It does not auto-generate a default source.
It is just an empty command instance.

### 2) The validated member formats are `join` and `sql`

The inspected `SourceUtil.ConvertToMember(...)` converts a `<member>` only when:

- `format="join"`
- `format="sql"`

No other member format is validated by the inspected client source.

This matters because developers sometimes assume `inlinesource` accepts arbitrary row markup or generic members in the client bundle.
That assumption is not supported by the validated implementation included in this project.

### 3) The output source id is lowercased

The member base class publishes the result using:

```ts
const id = `${sourceId}.${this.name}`.toLowerCase();
```

So even if you write:

```html
<basis core="inlinesource" name="List" run="atclient">
  <member name="Star" format="sql">...</member>
</basis>
```

its published source id becomes:

```text
list.star
```

In practice, you should write your source names in lowercase anyway.
That keeps templates, callbacks, and source lookups predictable.

### 4) `rownumber` is auto-added to the result

Before the new source is published, the member base class calls `DataUtil.addRowNumber(data)`.

So every generated `inlinesource` result gets a `rownumber` field added automatically.
This matches the wider BasisCore data handling pattern and is useful when:

- rendering ordered lists,
- debugging row order,
- or writing follow-up SQL over the generated source.

### 5) `sort` and `postsql` are available on members

The member base class supports:

- `sort`
- `postsql`
- `preview`

This is important because it means an `inlinesource` member is not limited to just its raw join/SQL logic.
You can still apply a follow-up sort or post-processing SQL layer before the source is published.

### 6) `inlinesource` does not use the remote-loading pipeline

Other source commands in the system may use the generic source-loading pathway and connection settings.
But `InlineSourceComponent` overrides that behavior and directly executes its members in memory.

So for practical purposes:

- `inlinesource` is **local/in-memory**,
- it does **not** fetch from a remote connection,
- and it depends on already-available sources in the current context.

---

## The simplest practical mental model

If you need a very short mental model for daily work, use this one:

- `host.sources` or `$bc.setSource(...)` = **I already have the data**
- `inlinesource` = **I want BasisCore to derive new data from existing sources**

This distinction is very useful in real projects.

### Use `$bc.setSource(...)` when:

- the rows already exist in JavaScript,
- you fetched data manually,
- you received data from another library,
- or you want the most direct source publication path.

### Use `inlinesource` when:

- you want to join existing sources declaratively,
- you want SQL-based reshaping inside BasisCore,
- you want data preparation to stay near the markup,
- or you want the computed source lifecycle to remain inside the BasisCore graph.

---

## Syntax overview

A validated client-side pattern looks like this:

```html
<basis core="inlinesource" name="list" run="atclient">
  <member name="star" format="join"
          lefttblcol="db.data1.id"
          righttblcol="db.data2.studentid"
          jointype="leftjoin" />
</basis>
```

or:

```html
<basis core="inlinesource" name="report" run="atclient">
  <member name="summary" format="sql">
    SELECT [name], [price]
    FROM [products.items]
    WHERE CAST([price] AS INT) > 100
  </member>
</basis>
```

In both cases, the final source name is:

- `list.star`
- `report.summary`

not merely `list` or `report`.

---

## `join` members

The `join` member is the most clearly demonstrated usage in the uploaded client examples.

The actual source example included in the project is very close to this:

```html
<basis core="inlinesource" name="list" run="atclient">
  <member name="star"
          format="join"
          lefttblcol="db.data1.id"
          righttblcol="db.data2.studentid"
          jointype="leftjoin" />
</basis>

<basis core="callback" run="atclient" triggers="list.star"></basis>

<script>
  $bc.setSource("db.data1", [
    { id: 1, name: "ali" },
    { id: 2, name: "reza" },
    { id: 3, name: "mohamad" }
  ]);

  $bc.setSource("db.data2", [
    { studentid: 1, mark: "20" },
    { studentid: 1, mark: "19" },
    { studentid: 2, mark: "13" }
  ]);
</script>
```

### What this does

This member waits for:

- `db.data1`
- `db.data2`

Then it performs a join where:

- left source column: `id`
- right source column: `studentid`

The result is published as:

```text
list.star
```

### Validated attributes for `join`

The inspected `JoinMember.ts` validates these attributes:

- `format="join"`
- `lefttblcol`
- `righttblcol`
- `jointype` (optional, default is `innerjoin`)

### Required format of `lefttblcol` and `righttblcol`

Each side must be written in this three-part structure:

```text
source.member.column
```

Examples:

- `db.data1.id`
- `db.data2.studentid`

This is not optional.
The join member explicitly splits the value into exactly three parts and throws an error if the structure is invalid.

So these are valid:

```text
db.data1.id
catalog.products.productId
session.rows.userId
```

These are not valid:

```text
data1.id
id
db.data1
```

### Supported join types

The validated implementation supports:

- `innerjoin`
- `leftjoin`
- `rightjoin`

If `jointype` is missing, it defaults to:

```text
innerjoin
```

### Shape of the joined result

The join member does not keep the original field names unchanged.
Instead, it aliases fields using this pattern:

```text
<source>_<member>_<field>
```

So joining:

- `db.data1` with field `name`
- `db.data2` with field `mark`

produces fields similar to:

```text
db_data1_id
db_data1_name
db_data2_studentid
db_data2_mark
```

This is extremely important in templates and follow-up SQL.
If you expect a plain `name` column after the join, your render logic will fail.

### Why this aliasing is useful

The aliasing prevents collisions.
If both sides contain fields like:

- `id`
- `name`
- `type`

the resulting dataset still remains unambiguous.

---

## Example: render a joined source with `print`

```html
<basis core="inlinesource" name="list" run="atclient">
  <member name="star"
          format="join"
          lefttblcol="db.data1.id"
          righttblcol="db.data2.studentid"
          jointype="leftjoin" />
</basis>

<basis core="print" datamembername="list.star" run="atclient">
  <layout>
    <ul>@child</ul>
  </layout>
  <face>
    <li>
      Student: @db_data1_name@ — Mark: @db_data2_mark@
    </li>
  </face>
</basis>

<script>
  $bc.setSource("db.data1", [
    { id: 1, name: "Ali" },
    { id: 2, name: "Reza" },
    { id: 3, name: "Sara" }
  ]);

  $bc.setSource("db.data2", [
    { studentid: 1, mark: "20" },
    { studentid: 2, mark: "14" }
  ]);
</script>
```

This is a good example of why `inlinesource` is valuable.
The UI consumes a clean derived source instead of manually coordinating two separate sources in the render layer.

---

## `sql` members

The other clearly validated member format is `sql`.

A `sql` member executes an AlaSQL query against one or more already-published sources and publishes the query result as a new source.

Basic example:

```html
<basis core="inlinesource" name="report" run="atclient">
  <member name="summary" format="sql" datamembername="products.items">
    SELECT [name], [category], CAST([price] AS INT) AS [price]
    FROM [products.items]
    WHERE CAST([price] AS INT) >= 100
  </member>
</basis>
```

This publishes:

```text
report.summary
```

### How source resolution works

The validated `SqlMember.ts` supports two ways to determine which sources must be loaded before the SQL runs.

#### Option 1: explicit `datamembername`

```html
<member name="summary" format="sql" datamembername="products.items,orders.today">
  ...
</member>
```

In this mode, the SQL member waits for the listed sources explicitly.

#### Option 2: infer from bracket references inside the SQL

If `datamembername` is omitted, the SQL member scans the SQL text for bracketed references like:

```sql
FROM [products.items]
JOIN [orders.today]
```

and automatically infers the required source names.

This is convenient, but explicit `datamembername` can still be easier to maintain in large templates.

### How the SQL is executed internally

The validated implementation does the following:

1. waits for all required sources,
2. creates a temporary AlaSQL database,
3. creates a table for each source id,
4. assigns that source’s rows to the table,
5. executes the SQL,
6. publishes the returned rows as the member result source.

This means `sql` members are not just string decoration.
They are real client-side data transformations powered by AlaSQL.

---

## Example: reshape a source for rendering

```html
<basis core="inlinesource" name="catalog" run="atclient">
  <member name="expensive" format="sql">
    SELECT
      [productId],
      [title],
      CAST([price] AS INT) AS [price]
    FROM [products.items]
    WHERE CAST([price] AS INT) >= 500
    ORDER BY CAST([price] AS INT) DESC
  </member>
</basis>

<basis core="print" datamembername="catalog.expensive" run="atclient">
  <layout>
    <div class="cards">@child</div>
  </layout>
  <face>
    <article class="card">
      <h3>@title@</h3>
      <p>Price: @price@</p>
    </article>
  </face>
</basis>

<script>
  $bc.setSource("products.items", [
    { productId: 1, title: "Keyboard", price: "120" },
    { productId: 2, title: "Monitor", price: "650" },
    { productId: 3, title: "Laptop", price: "1500" }
  ]);
</script>
```

This is one of the cleanest real uses of `inlinesource`.
The computation stays in the source layer, and the render layer remains simple.

---

## `sort`, `postsql`, and `preview` on members

Because `join` and `sql` members inherit from the shared member base class, they can use additional attributes that are easy to overlook.

### `sort`

After the member result is produced, you can sort it before publication.

Example:

```html
<basis core="inlinesource" name="catalog" run="atclient">
  <member name="expensive" format="sql" sort="price desc">
    SELECT [title], CAST([price] AS INT) AS [price]
    FROM [products.items]
  </member>
</basis>
```

### `postsql`

`postsql` applies another AlaSQL query over the generated member result before publication.
The code replaces `\[source.member\]` with the generated data array placeholder.

Conceptually, it acts like a post-processing query layer.

Example:

```html
<basis core="inlinesource" name="catalog" run="atclient">
  <member name="expensive"
          format="sql"
          postsql="SELECT * FROM ? WHERE [price] >= 500">
    SELECT [title], CAST([price] AS INT) AS [price]
    FROM [products.items]
  </member>
</basis>
```

In many real projects, you may prefer to keep the whole query inside the SQL member body for readability.
But `postsql` exists and is part of the validated implementation.

### `preview`

The member base publishes the source using a `preview` flag.
For most day-to-day work, you do not need this attribute.
But it is useful to know that it exists because it affects how the source is pushed into context.

---

## The strongest practical comparison: `inlinesource` vs `$bc.setSource(...)`

The two approaches solve related but different problems.

### `$bc.setSource(...)`

```html
<script>
  $bc.setSource("catalog.items", [
    { id: 1, title: "Phone", price: 700 },
    { id: 2, title: "Tablet", price: 400 }
  ]);
</script>
```

Best when:

- you already have the final rows,
- you want maximum directness,
- your data comes from custom JavaScript,
- or you do not need declarative transformation inside markup.

### `inlinesource`

```html
<basis core="inlinesource" name="catalog" run="atclient">
  <member name="expensive" format="sql">
    SELECT *
    FROM [catalog.items]
    WHERE [price] >= 500
  </member>
</basis>
```

Best when:

- your data already exists as sources,
- you want derived sources to remain inside BasisCore,
- you want rendering to target a computed source,
- or you want markup-level data preparation that remains readable and maintainable.

### A good rule of thumb

If JavaScript already has the final array, use `$bc.setSource(...)`.
If BasisCore should derive one source from other sources, use `inlinesource`.

---

## About `host.sources` and older inline examples

The master reference for this project correctly notes that client-side BasisCore can also receive source data through `host.sources`.
That remains true and is an important part of the overall data model.

Example:

```html
<script>
  const host = {
    sources: {
      "users.list": [
        { id: 1, name: "Ali" },
        { id: 2, name: "Reza" }
      ]
    }
  };
</script>
```

This is valid and often convenient.
But it is conceptually different from `inlinesource`.

- `host.sources` publishes source data directly.
- `inlinesource` computes source data from members.

That distinction is more important than it may first appear.
Many confusing implementations happen because developers mix these two ideas together.

### Important caution about older raw-row examples

You may encounter broader BasisCore examples like this:

```html
<basis core="inlinesource" name="users">
  <member name="list">
    <row id="1" name="Ali" />
    <row id="2" name="Reza" />
  </member>
</basis>
```

Treat this carefully in the context of the **inspected client v2.39.6 source used for this documentation**.
The validated runtime code in this project explicitly converts members only through `format="join"` and `format="sql"`.
So you should not document raw `<row>`-style member usage as a validated client behavior unless you have separate runtime evidence for your specific environment.

For this reference, the safe and accurate position is:

> In the inspected client bundle, the clearly validated `inlinesource` member modes are `join` and `sql`.

---

## How `inlinesource` behaves with source timing

Both `join` and `sql` members use async source waiting through the context API.
That means the command naturally supports source timing where upstream data arrives later.

For example:

```html
<basis core="inlinesource" name="report" run="atclient">
  <member name="summary" format="sql">
    SELECT * FROM [products.items]
  </member>
</basis>

<basis core="print" datamembername="report.summary" run="atclient">
  ...
</basis>

<script>
  setTimeout(() => {
    $bc.setSource("products.items", [
      { id: 1, title: "Laptop" },
      { id: 2, title: "Phone" }
    ]);
  }, 500);
</script>
```

The member waits until `products.items` exists, then computes `report.summary`, and only then can the renderer consume it.

This is one reason `inlinesource` integrates nicely into BasisCore’s reactive source graph.

---

## Example: use `callback` to inspect the result

A very practical debugging pattern is to attach a callback to the generated member source.

```html
<basis core="inlinesource" name="list" run="atclient">
  <member name="star"
          format="join"
          lefttblcol="db.data1.id"
          righttblcol="db.data2.studentid"
          jointype="leftjoin" />
</basis>

<basis core="callback" run="atclient" triggers="list.star" method="inspectJoin"></basis>

<script>
  function inspectJoin({ source }) {
    console.log("Generated source:", source.id, source.rows);
  }

  $bc.setSource("db.data1", [
    { id: 1, name: "Ali" },
    { id: 2, name: "Reza" }
  ]);

  $bc.setSource("db.data2", [
    { studentid: 1, mark: "20" }
  ]);
</script>
```

This is often the fastest way to verify:

- the result source name,
- the actual output columns,
- and the number of produced rows.

---

## Common mistakes

### Mistake 1: expecting the source name to be only the command `name`

Wrong expectation:

```text
list
```

Actual published source:

```text
list.star
```

where `star` is the member name.

### Mistake 2: forgetting `format`

In the validated client source, member conversion depends on the `format` attribute.
If you omit it and assume the runtime will infer behavior, you are depending on behavior that is not validated by the inspected implementation.

### Mistake 3: using invalid `lefttblcol` / `righttblcol`

These values must have exactly three parts:

```text
source.member.column
```

Anything else is an invalid shape.

### Mistake 4: using joined field names as if they were unchanged

After a `join`, fields are aliased.
You must render or query the aliased names, such as:

```text
db_data1_name
db_data2_mark
```

not simply `name` or `mark`.

### Mistake 5: forgetting that SQL runs against source ids, not arbitrary variable names

Inside a SQL member, table references correspond to source ids, typically written in brackets:

```sql
SELECT * FROM [products.items]
```

not arbitrary JS variables.

### Mistake 6: assuming an empty `inlinesource` command creates data

It does not.
If there are no members, there is nothing to compute.

---

## Performance and design guidance

`inlinesource` is very useful, but it should not become an excuse to pile all application logic into markup.

A good design balance is:

- use `inlinesource` for source-level joining and reshaping,
- keep rendering commands focused on rendering,
- and move very complex business rules into JavaScript, backend APIs, or dedicated preprocessing.

### Good uses

- a straightforward join of two sources,
- a concise SQL transformation,
- a reusable presentation-oriented source,
- or a reporting-style derived source.

### Less ideal uses

- very large multi-stage transformations with many nested layers,
- business logic that would be clearer in JavaScript or the backend,
- or long SQL that makes the template unreadable.

If a member becomes too complex to understand quickly, consider whether the transformation belongs somewhere else.

---

## Debugging checklist

When `inlinesource` is not behaving as expected, check these items in order.

### 1) Was the upstream source actually published?

If your member depends on `db.data1`, `db.data2`, or `products.items`, confirm they exist.

Useful patterns:

```js
console.log(await $bc.waitToGetSourceAsync("products.items"));
```

or use a callback trigger.

### 2) Are you using the correct generated source id?

Remember:

```text
<command-name>.<member-name>
```

For example:

```text
report.summary
list.star
```

### 3) Is the member `format` valid?

Validated client formats in this project are:

- `join`
- `sql`

### 4) Are your join references three-part values?

For example:

```text
db.data1.id
```

not:

```text
data1.id
```

### 5) Are you rendering the correct joined column names?

The join output renames columns.
Check the real result rows before writing your template.

### 6) If SQL fails, are your source ids inside brackets correct?

Use:

```sql
FROM [products.items]
```

and make sure `products.items` really exists in the current context.

---

## Practical recommendations

For most teams working with BasisCore Client v2.39.6, the safest way to use `inlinesource` is:

1. publish raw sources with `host.sources` or `$bc.setSource(...)`,
2. use `inlinesource` only for clear derived-source logic,
3. keep member names stable and lowercase,
4. verify output once with `callback`,
5. and then bind renderers to the generated member source.

This produces a clean layering model:

- **raw data sources**,
- **derived sources**,
- **render commands**.

That structure scales much better than mixing all logic directly into a renderer.

---

## Recommended reading order

After this chapter, the most helpful next chapters are usually:

1. [`02-10-dbsource.md`](./02-10-dbsource.md) — for contrast with another data-source command,
2. [`02-11-api.md`](./02-11-api.md) — to understand remote source acquisition,
3. [`02-16-callback.md`](./02-16-callback.md) — to inspect and react to generated sources,
4. [`03-binding-syntax.md`](./03-binding-syntax.md) — to understand source references and token resolution,
5. [`09-context-source-api.md`](./09-context-source-api.md) — to understand source waiting and publication.

---

## Final takeaway

The safest and most accurate way to understand `inlinesource` in the inspected BasisCore Client v2.39.6 bundle is this:

> `inlinesource` is a **client-side derived-source command** that publishes one source per member, where the validated member modes are `join` and `sql`, and the final source id is formed as `commandName.memberName` in lowercase.

If you keep that one sentence in mind, most implementation mistakes disappear quickly.

And if you also remember the companion rule:

> use `$bc.setSource(...)` when you already have the rows, and use `inlinesource` when BasisCore should derive rows from other sources,

then you already have the most important practical design intuition for this command.
