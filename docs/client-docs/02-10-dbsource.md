# §2.10 — `dbsource` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §2 The 18 Core Commands / Data sources](./BasisCore-Complete-Reference-v2.39.6.md#2-the-18-core-commands-ioc-registered)

This chapter explains **what `dbsource` actually does in BasisCore Client v2.39.6, which parts are clearly implemented in the inspected client source, which parts are effectively connection-side or server-side behavior, how member results become published BasisCore sources, and how to use `dbsource` safely in real projects**.

At a glance, `dbsource` sits in the **data-source layer** of BasisCore.
It is the command you use when you want a BasisCore source to be produced from a configured connection and then published into the client-side source graph.

However, there is an important correction worth stating early:

> In the inspected v2.39.6 client source, `dbsource` is **not** a large client-side SQL engine by itself.
> It is a **thin source-loading command** that sends its own markup to a configured connection, receives one dataset per `<member>`, and then publishes each result as a standard BasisCore source.

So while the command is historically associated with database-style or SQL-style data access, the validated client implementation shows that:

- the command itself is intentionally small,
- most request semantics are delegated to the connection endpoint,
- and client-side SQL appears mainly in **post-processing** through AlaSQL (`sort`, `postsql`, or utility helpers such as `$bc.util.source.runSqlAsync(...)`).

That distinction matters a lot.
If you understand it correctly, `dbsource` becomes much easier to reason about.

Related chapters:

- [`02-09-inlinesource.md`](./02-09-inlinesource.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-12-cookie.md`](./02-12-cookie.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)

---

## What `dbsource` is for

Use `dbsource` when you want BasisCore to:

- send a source command to a named connection,
- receive one or more datasets back,
- map those datasets to one or more `<member>` declarations,
- and publish those datasets as reusable client-side sources.

Typical use cases include:

- loading records from a server-side data endpoint,
- retrieving multiple datasets in one request,
- binding filter parameters into the command before it is sent,
- connecting to streaming endpoints such as websocket or chunk-based connections,
- and keeping data access inside the BasisCore command graph instead of writing all fetch logic manually in JavaScript.

A practical mental model is this:

> `dbsource` is a **BasisCore-native data loading bridge**.
> It takes declarative markup, sends it to a configured connection, and turns the returned datasets into named BasisCore sources.

---

## What the validated v2.39.6 client source actually shows

The inspected client source is quite revealing.
The command class itself is tiny:

- `DbSourceComponent` extends `MemberBaseSourceComponent<DbSourceMember>`
- `DbSourceMember` extends the generic `Member` class
- most of the real behavior lives in the shared member-based source pipeline

That means `dbsource` inherits the same fundamental execution model as other member-oriented source commands.

Conceptually, the command does this:

1. reads its own `name`,
2. collects child `<member>` elements,
3. resolves the `source` attribute to find the configured connection,
4. serializes the entire `<basis core="dbsource" ...>` element as a command string,
5. sends that command string plus `dmnid` to the chosen connection,
6. receives a list of datasets,
7. maps them to `<member>` elements by **position**,
8. and publishes each result as:

```text
<command-name>.<member-name>
```

So this markup:

```html
<basis core="dbsource" source="bookapi" name="book" run="atclient">
  <member name="list" />
  <member name="type" />
</basis>
```

publishes:

- `book.list`
- `book.type`

not a single source called only `book`.

This naming rule is one of the most important things to understand.
Most rendering commands will consume those member-level published sources, not the command name by itself.

---

## The command is intentionally thin

This is the single most important design fact for `dbsource`.

The inspected client code does **not** show a rich SQL execution engine inside `DbSourceComponent`.
Instead, the command largely delegates behavior to:

- the configured connection,
- the remote endpoint or streaming source,
- and the generic member publication pipeline.

That has several consequences.

### Consequence 1: many member attributes are endpoint semantics, not client semantics

In examples, you will often see members like this:

```html
<member name="list" type="list" request="print" preview="true"></member>
```

The client certainly reads `preview`, `sort`, and `postsql` because those are implemented in the shared `Member` base class.
But attributes such as `type`, `request`, and many custom attributes are **not interpreted by `DbSourceComponent` itself** in the inspected client source.

Instead, they are part of the serialized command markup sent to the remote connection.
That means their real meaning is usually determined by the backend or connection endpoint that receives the command.

### Consequence 2: `dbsource` is more like a transport-aware source loader than a local database wrapper

The command uses:

- `context.loadDataAsync(...)`
- the configured connection manager
- and the serialized command markup

So in real projects, `dbsource` is usually the command you choose when:

- the server already understands BasisCore-style command requests,
- or the connection endpoint is designed to return BasisCore-compatible datasets.

### Consequence 3: client-side SQL exists, but mostly as post-processing

The client source does use AlaSQL.
But in the validated command pipeline, AlaSQL is mainly used for:

- `sort`
- `postsql`
- `$bc.util.source.sortAsync(...)`
- `$bc.util.source.filterAsync(...)`
- `$bc.util.source.runSqlAsync(...)`

That is different from saying:

> “`dbsource` itself is a full client-only SQL runtime.”

That statement would be too broad for the inspected v2.39.6 implementation.

---

## Source publication model

When data comes back from the connection, each returned dataset is mapped to a member and published as a source.

The publication logic comes from the generic `Member` base class.
The id is generated like this:

```ts
const id = `${sourceId}.${this.name}`.toLowerCase();
```

So these two facts are guaranteed by the inspected client source:

### 1) Output source ids are lowercased

If you write:

```html
<basis core="dbsource" name="Book" source="bookapi" run="atclient">
  <member name="List"></member>
</basis>
```

its published source id becomes:

```text
book.list
```

not `Book.List`.

### 2) `rownumber` is automatically added

Before publication, the shared member pipeline calls `DataUtil.addRowNumber(data)`.
So each published member result receives a `rownumber` field.

This is useful in:

- rendering,
- debugging,
- ordered output,
- and follow-up SQL operations.

---

## Basic syntax

A minimal client-side `dbsource` example looks like this:

```html
<basis core="dbsource" source="bookapi" name="book" run="atclient">
  <member name="list"></member>
</basis>
```

And the corresponding host configuration could look like this:

```html
<script>
  const host = {
    settings: {
      'connection.web.bookapi': '/data/book.json',
      'default.dmnid': 2668,
      'default.source.verb': 'GET'
    }
  };
</script>
```

If the connection returns one dataset, it will be published as:

```text
book.list
```

You can then render it:

```html
<basis core="print" datamembername="book.list" run="atclient">
  <layout>
    <ul>@child</ul>
  </layout>
  <face>
    <li>@name@</li>
  </face>
</basis>
```

---

## Multi-member loading

`dbsource` supports multiple `<member>` nodes.
That allows one request to produce multiple published sources.

Example:

```html
<basis core="dbsource" source="bookapi" name="book" run="atclient">
  <member name="list" type="list" request="print" preview="true"></member>
  <member name="type" type="list" request="print" preview="true"></member>
</basis>
```

Published sources:

- `book.list`
- `book.type`

This pattern is useful when the backend can return several related datasets together, for example:

- a main list,
- a category list,
- summary rows,
- metadata,
- or lookup tables.

### Important: member mapping is positional

The inspected shared member-based pipeline does **not** match returned datasets to members by member name.
It matches them by **position**.

If the number of returned datasets does not equal the number of members, the client throws an error:

```text
Command '<name>' has X member(s) but Y result(s) returned from source!
```

This is one of the most important debugging clues for `dbsource` work.

If you define two members, your connection response must produce two result tables in the same expected order.

---

## What is actually sent to the connection

This is another key implementation detail.

The shared member-based source pipeline does not send a distilled JSON request object describing just the members.
It sends the **serialized command markup itself**.

Conceptually, the request payload includes:

```js
{
  command: '<basis core="dbsource" ...>...</basis>',
  dmnid: <default dmnid>
}
```

The `command` value is produced from the element’s `outerHTML` and then token-expanded through the current context.

That means all tokenized attributes are resolved before sending.
For example:

```html
<basis core="dbsource"
       source="schoolapi"
       name="book"
       run="atclient"
       filter-name="[##data.filter.name##]"
       filter-min-id="[##data.filter.min-id##]"
       filter-max-id="[##data.filter.max-id##]"
       triggers="data.filter">
  <member name="list"></member>
</basis>
```

will send a command string whose attributes already contain the **resolved values**, not the raw tokens.

This is what makes live-filtering and parameterized requests possible without writing imperative fetch code.

---

## `source` attribute and connection selection

The outer command attribute `source="..."` is extremely important.
It does **not** refer to a previously published BasisCore source.
In `dbsource`, it identifies the **connection name** used by the connection manager.

Example:

```html
<basis core="dbsource" source="bookapi" name="book" run="atclient">
  <member name="list"></member>
</basis>
```

paired with:

```js
settings: {
  'connection.web.bookapi': '/data/book.json'
}
```

Here:

- `bookapi` is the connection name,
- `connection.web.bookapi` defines the actual connection endpoint,
- and `dbsource` loads through that named connection.

This means the same command can work with different transports depending on configuration:

- `connection.web.*`
- `connection.chunkBased.*`
- `connection.websocket.*`
- potentially other supported providers configured in the runtime

The command stays the same.
The transport changes through host settings.

---

## Connection flexibility: web, chunk-based, websocket

One of the strengths of `dbsource` is that the declarative markup stays almost unchanged even when the transport changes.

### Standard web example

```html
<basis core="dbsource" source="bookapi" name="book" run="atclient">
  <member name="list"></member>
</basis>
```

```js
const host = {
  settings: {
    'connection.web.bookapi': '/data/book.json',
    'default.dmnid': 2668,
    'default.source.verb': 'GET'
  }
};
```

### WebSocket example

```html
<basis core="dbsource" source="simple" name="stream" run="atclient">
  <member name="time"></member>
</basis>
```

```js
const host = {
  settings: {
    'connection.websocket.simple': 'ws://localhost:8080/time',
    'default.dmnid': 2668
  }
};
```

Published source:

```text
stream.time
```

which can be consumed directly in bindings:

```html
<div>
  Time is:
  [##stream.time.hh|(00)##]:[##stream.time.mm|(00)##]:[##stream.time.ss|(00)##]
</div>
```

### Chunk-based example

```html
<basis core="dbsource" source="simple" name="user" run="atclient">
  <member name="list"></member>
</basis>
```

```js
const host = {
  dbLibPath: '/alasql.min.js',
  settings: {
    'connection.chunkBased.simple': '/chunk/chunk-stream',
    'default.dmnid': 2668
  }
};
```

This transport flexibility is one reason `dbsource` remains useful even in advanced client projects.

---

## Streaming behavior and an important restriction

The shared source-loading pipeline keeps a connection reference when the connection is stream-like.
That leads to an important rule in the inspected client source:

> once a streaming connection is open, the `source` attribute is not allowed to change.

If it changes while the stream is open, the client throws an error similar to:

```text
Source attribute can't change when socket is open. Valid connection is '...'
```

This matters in dynamic UIs.
If a `dbsource` instance may switch transports or connection names during runtime, do not reuse the same active streaming command instance casually.
Instead:

- keep the connection name stable,
- or dispose/rebuild the instance,
- or design separate command instances for separate streaming channels.

---

## How `triggers` work with `dbsource`

Like other BasisCore commands, `dbsource` can participate in reactive flows.
A very common pattern is:

- a form or HTML element publishes a source,
- `dbsource` watches it through `triggers`,
- and the command reruns with updated token values.

Example:

```html
<form name="data.filter" bc-triggers="submit">
  <input type="text" name="name" />
  <input type="submit" />
</form>

<basis core="dbsource"
       source="schoolapi"
       name="book"
       run="atclient"
       filter-name="[##data.filter.name##]"
       triggers="data.filter">
  <member name="list"></member>
</basis>
```

In practice:

1. the form publishes `data.filter`,
2. the `dbsource` command is retriggered,
3. token values are re-evaluated,
4. and a fresh command string is sent with the new filter values.

This is often cleaner than manually writing `fetch(...)` plus DOM update logic.

---

## Member-level features that are clearly implemented in the client

Although `DbSourceMember` itself is minimal, its base class adds three useful behaviors that are definitely implemented in the inspected client source:

- `preview`
- `sort`
- `postsql`

These apply **after the member data arrives** and before the source is published.

### `preview`

`preview` affects how the source is published into the context.
In many project patterns it is used when you want the source available quickly or in a preview-like mode.

Example:

```html
<member name="list" preview="true"></member>
```

### `sort`

`sort` uses AlaSQL on the client after the member data is received.

Example:

```html
<basis core="dbsource" source="bookapi" name="book" run="atclient">
  <member name="list" sort="price desc, name asc"></member>
</basis>
```

Conceptually, the client runs:

```sql
SELECT * FROM ? ORDER BY price desc, name asc
```

against the returned rows.

### `postsql`

`postsql` is more powerful than `sort`.
It lets you run a follow-up SQL statement over the returned dataset before publishing it.

Example:

```html
<basis core="dbsource" source="bookapi" name="book" run="atclient">
  <member name="expensive"
          postsql="SELECT [id], [name], [price] FROM [book.expensive] WHERE CAST([price] AS INT) > 100">
  </member>
</basis>
```

The implementation replaces references to the final source id with a parameterized table placeholder.
So conceptually:

- source id is computed as `book.expensive`
- `[book.expensive]` is replaced internally
- and AlaSQL runs on the returned rows

This is a powerful way to do local refinement without changing the server endpoint.

---

## `dbLibPath` and AlaSQL

AlaSQL matters in BasisCore Client, but it is important to explain precisely **where** it matters.

The runtime includes a `getOrLoadDbLibAsync()` helper.
If AlaSQL is not already available globally, the runtime tries to load it from:

```js
host.dbLibPath
```

The default in host options is:

```js
/alasql.min.js
```

### When `dbLibPath` is definitely needed

You should configure `dbLibPath` when you use:

- member `sort`
- member `postsql`
- `$bc.util.source.sortAsync(...)`
- `$bc.util.source.filterAsync(...)`
- `$bc.util.source.runSqlAsync(...)`
- local database helpers that depend on AlaSQL

Example:

```js
const host = {
  dbLibPath: '/alasql.min.js',
  settings: {
    'connection.web.bookapi': '/data/book.json',
    'default.dmnid': 2668
  }
};
```

### Important nuance

For a plain `dbsource` that simply loads remote data and publishes it, the inspected command pipeline itself does not necessarily need AlaSQL immediately.
The need becomes concrete when you ask the client to do SQL-like post-processing.

So the accurate statement is:

> `dbsource` is associated with AlaSQL in the runtime ecosystem, but plain remote dataset loading and client-side SQL post-processing are not exactly the same concern.

---

## Example 1 — basic remote list loading

```html
<basis core="dbsource" source="bookapi" name="book" run="atclient">
  <member name="list"></member>
</basis>

<basis core="print" datamembername="book.list" run="atclient">
  <layout>
    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>Name</th>
          <th>Price</th>
        </tr>
      </thead>
      <tbody>@child</tbody>
    </table>
  </layout>
  <face>
    <tr>
      <td>@id@</td>
      <td>@name@</td>
      <td>@price@</td>
    </tr>
  </face>
</basis>

<script>
  const host = {
    settings: {
      'connection.web.bookapi': '/data/book.json',
      'default.dmnid': 2668,
      'default.source.verb': 'GET'
    }
  };
</script>
```

Why this pattern is good:

- `dbsource` handles acquisition
- `print` handles rendering
- the published source name is explicit and reusable

---

## Example 2 — one request, multiple published sources

```html
<basis core="dbsource" source="bookapi" name="book" run="atclient">
  <member name="list"></member>
  <member name="types"></member>
</basis>

<basis core="print" datamembername="book.list" run="atclient">
  <layout><ul>@child</ul></layout>
  <face><li>@name@</li></face>
</basis>

<basis core="print" datamembername="book.types" run="atclient">
  <layout><ol>@child</ol></layout>
  <face><li>@title@</li></face>
</basis>
```

Use this when the endpoint naturally returns more than one dataset.
It reduces repeated requests and keeps the page more declarative.

---

## Example 3 — parameterized live filtering

```html
<form name="data.filter" bc-triggers="submit">
  <label>Name: <input type="text" name="name" /></label>
  <label>Min age: <input type="number" name="min-age" /></label>
  <input type="submit" />
</form>

<basis core="dbsource"
       source="schoolapi"
       name="student"
       run="atclient"
       filter-name="[##data.filter.name##]"
       filter-min-age="[##data.filter.min-age##]"
       triggers="data.filter">
  <member name="list"></member>
</basis>

<basis core="print" datamembername="student.list" run="atclient">
  <layout><ul>@child</ul></layout>
  <face><li>@name@ (@age@)</li></face>
</basis>
```

What happens:

- form submission updates `data.filter`
- `dbsource` reruns because of `triggers="data.filter"`
- tokenized attributes are resolved again
- the updated command is sent to the endpoint

This is one of the most useful `dbsource` patterns in production UIs.

---

## Example 4 — post-process server data locally with `postsql`

```html
<basis core="dbsource" source="bookapi" name="book" run="atclient">
  <member name="filtered"
          postsql="SELECT [id], [name], [price] FROM [book.filtered] WHERE CAST([price] AS INT) >= 100 ORDER BY CAST([price] AS INT) DESC">
  </member>
</basis>

<basis core="print" datamembername="book.filtered" run="atclient">
  <layout><ul>@child</ul></layout>
  <face><li>@name@ — @price@</li></face>
</basis>

<script>
  const host = {
    dbLibPath: '/alasql.min.js',
    settings: {
      'connection.web.bookapi': '/data/book.json',
      'default.dmnid': 2668,
      'default.source.verb': 'GET'
    }
  };
</script>
```

This is useful when:

- the endpoint returns a broad dataset,
- but the page needs a refined subset,
- and you do not want to create another endpoint variation just for that page.

---

## Example 5 — streaming time data over websocket

```html
<basis core="dbsource" source="simple" name="stream" run="atclient">
  <member name="time"></member>
</basis>

<div>
  Time is:
  [##stream.time.hh|(00)##]:[##stream.time.mm|(00)##]:[##stream.time.ss|(00)##]
</div>

<script>
  const host = {
    settings: {
      'connection.websocket.simple': 'ws://localhost:8080/time',
      'default.dmnid': 2668
    }
  };
</script>
```

This example demonstrates an important architectural benefit:

- the published source is still a normal BasisCore source,
- even though transport is streaming rather than one-shot HTTP.

So downstream rendering code remains almost identical.

---

## Example 6 — use `callback` to inspect what came back

```html
<basis core="dbsource" source="bookapi" name="book" run="atclient">
  <member name="list"></member>
  <member name="type"></member>
</basis>

<basis core="callback"
       run="atclient"
       triggers="book.list book.type"
       method="onSourceLoaded">
</basis>

<script>
  function onSourceLoaded(args) {
    console.table(args.source.rows);
  }
</script>
```

This is often the fastest way to understand the real data shape when integrating a new endpoint.

---

## Relationship between `dbsource` and `api`

`dbsource` and `api` are both source-producing commands, but they are not identical in mindset.

### Prefer `dbsource` when:

- your backend already expects BasisCore command markup,
- you want a connection-oriented source command,
- you want multi-member dataset responses,
- or you are working inside an existing BasisCore backend ecosystem.

### Prefer `api` when:

- you are talking to a conventional REST endpoint,
- you want more explicitly HTTP-shaped configuration,
- you need JSON-first API interaction,
- or your backend is not designed around BasisCore command contracts.

A useful working rule is:

- `dbsource` = **BasisCore-native data loading pattern**
- `api` = **more explicit REST/HTTP integration pattern**

Neither is “always better.”
They fit different backend contracts.

---

## Relationship between `dbsource` and `inlinesource`

This distinction is also important.

### `dbsource`

- loads from a configured connection,
- sends command markup externally,
- receives datasets from outside the current source graph,
- then publishes them as sources.

### `inlinesource`

- works inside the client,
- derives new sources from already-available sources,
- and is ideal for local joins or SQL reshaping after data already exists in memory.

A common production pattern is:

1. `dbsource` loads raw data
2. `inlinesource` derives cleaner or joined data
3. `print` / `list` / `view` render the result

That keeps responsibility clean.

---

## Realistic implementation pattern for medium-to-large projects

A robust pattern often looks like this:

### Step 1 — acquire raw source data

```html
<basis core="dbsource" source="ordersapi" name="orders" run="atclient">
  <member name="list"></member>
  <member name="status"></member>
</basis>
```

### Step 2 — refine locally if needed

```html
<basis core="inlinesource" name="orderview" run="atclient">
  <member name="open" format="sql">
    SELECT *
    FROM [orders.list]
    WHERE [status] = 'Open'
  </member>
</basis>
```

### Step 3 — render

```html
<basis core="print" datamembername="orderview.open" run="atclient">
  ...
</basis>
```

This keeps:

- acquisition,
- transformation,
- and rendering

clearly separated.

---

## Debugging checklist

When `dbsource` is not behaving correctly, check these in order.

### 1) Is the connection name valid?

If the command says:

```html
source="bookapi"
```

make sure host settings include the correct connection definition, for example:

```js
settings: {
  'connection.web.bookapi': '/data/book.json'
}
```

A typo in the connection name is enough to break the whole command.

### 2) Is the command actually running at the client?

Most client-driven examples depend on:

```html
run="atclient"
```

If you omit it in a client-only scenario, you may not get the behavior you expect.

### 3) Do the number of returned datasets match the number of `<member>` nodes?

If the command has two members but the endpoint returns one result table, the client throws a mismatch error.

### 4) Are tokenized parameters resolving correctly?

If you use bindings in attributes such as:

```html
filter-name="[##data.filter.name##]"
```

verify that the driving source actually exists and contains the expected fields.

A quick way to check is to attach a `callback` or inspect the source via JavaScript.

### 5) If you use `sort` or `postsql`, is `dbLibPath` configured correctly?

If AlaSQL cannot be loaded, the runtime can throw an error like:

```text
Error in load 'alasql'. 'DbLibPath' not configure properly in host object.
```

### 6) Are you changing `source` while a socket connection is still open?

That is not allowed for an already-open streaming connection in the inspected client source.

---

## Common mistakes

### Mistake 1 — thinking `book` is the final data source

Given:

```html
<basis core="dbsource" source="bookapi" name="book" run="atclient">
  <member name="list"></member>
</basis>
```

the published source is:

```text
book.list
```

not `book`.

### Mistake 2 — assuming member names are matched by response table names

The inspected client pipeline validates **count equality**, then maps datasets to members by position.
Do not assume that changing the backend table label alone is enough.
The number and order still matter.

### Mistake 3 — assuming every member attribute is interpreted by the client runtime

Some attributes are clearly client-implemented (`preview`, `sort`, `postsql`).
Many others are effectively part of the request contract with the endpoint.
That means you should document your backend-side expectations explicitly in team projects.

### Mistake 4 — overusing `dbsource` for local-only transformation

If your data is already in memory and you just want to derive a new local view, `inlinesource` is often the better tool.

### Mistake 5 — ignoring transport semantics

A `websocket`-based `dbsource` does not behave exactly like a one-shot `web` connection even though the markup looks similar.
You should design for:

- repeated updates,
- open-connection lifecycle,
- and connection stability.

---

## Best practices

### Keep command names and member names lowercase

The runtime lowercases the published id anyway.
Writing lowercase from the start avoids confusion.

### Keep one member per clearly meaningful published source

This helps readability.
For example:

- `orders.list`
- `orders.summary`
- `orders.status`

is clearer than vague names.

### Treat `dbsource` as the acquisition layer

Even though you can do client-side sorting and SQL post-processing, avoid turning the command into a giant transformation layer.
Keep responsibilities clean.

### Use `callback` during integration, remove it later if unnecessary

During development, a small callback is often the fastest way to inspect the actual rows.

### Use `postsql` for modest local refinement, not for entire application logic

If the transformation becomes large or business-critical, it usually deserves either:

- backend ownership,
- or a dedicated `inlinesource`/JavaScript data-preparation step.

### Be explicit about the backend contract

Because `dbsource` sends serialized markup, team members should know:

- which attributes are expected by the endpoint,
- which members the endpoint returns,
- and in what order.

This is especially important in larger projects.

---

## Practical summary

If you need a short day-to-day definition, use this one:

> `dbsource` is the BasisCore command for loading one or more datasets from a configured connection and publishing them as reusable client-side sources.

And if you need the more accurate engineering version:

> In the inspected BasisCore Client v2.39.6 source, `dbsource` is a thin member-based source loader. It serializes its markup, sends it to a named connection, receives one dataset per member, optionally applies client-side `sort` / `postsql`, and publishes each result as `<command-name>.<member-name>` in lowercase.

That second definition is the one you should keep in mind when writing production code.

---

## What is clearly validated vs. what should be treated as contract-dependent

### Clearly validated in the inspected client source

- `dbsource` is IoC-registered as a command
- it is member-based
- it serializes the command markup and sends it through a named connection
- the command `name` becomes the source-id prefix
- each member becomes a published source `<name>.<member>`
- ids are lowercased
- `rownumber` is added automatically
- `preview`, `sort`, and `postsql` are implemented client-side
- dataset/member count mismatch throws an error
- open streaming connections cannot switch `source` dynamically
- AlaSQL is loaded through `dbLibPath` when client-side SQL features are used

### Should be treated as backend or endpoint contract behavior

- exact meaning of member attributes like `type`, `request`, and other custom attributes
- exact request semantics expected by a specific `dbsource` backend
- exact response table naming conventions on the server
- whether a given endpoint is truly database-backed, mock-backed, streamed, or synthetic

This distinction keeps the documentation honest and technically useful.

---

## Cross-reference map

Continue with these chapters next if you want to deepen your `dbsource` usage:

- [`02-11-api.md`](./02-11-api.md) — compare `dbsource` with REST-style loading
- [`02-09-inlinesource.md`](./02-09-inlinesource.md) — derive local sources after loading
- [`02-16-callback.md`](./02-16-callback.md) — inspect and react to loaded member sources
- [`03-binding-syntax.md`](./03-binding-syntax.md) — understand tokenized parameters like `[##data.filter.name##]`
- [`06-host-configuration.md`](./06-host-configuration.md) — configure connections and `dbLibPath`
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md) — use helper APIs around source SQL and utilities
- [`09-context-source-api.md`](./09-context-source-api.md) — understand how sources are published and retrieved internally
- [`10-merge-strategies.md`](./10-merge-strategies.md) — understand source update semantics in the wider runtime

---

## Final recommendation

For most real projects, the best way to think about `dbsource` is this:

- **remote acquisition** belongs in `dbsource`
- **local derivation** belongs in `inlinesource` or a focused JavaScript layer
- **rendering** belongs in `print`, `list`, `view`, `tree`, or `chart`

If you keep that separation, your BasisCore code remains easier to debug, easier to extend, and much easier for other developers to understand.
