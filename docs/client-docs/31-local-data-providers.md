# §31 — Local Data Providers

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §6 Connection settings](./BasisCore-Complete-Reference-v2.39.6.md#6-host-configuration)
>
> Related chapters in this documentation pack:
> [`02-09-inlinesource.md`](./02-09-inlinesource.md),
> [`02-10-dbsource.md`](./02-10-dbsource.md),
> [`06-host-configuration.md`](./06-host-configuration.md),
> [`08-bc-util-namespace.md`](./08-bc-util-namespace.md),
> [`28-alasql-client-side-sql.md`](./28-alasql-client-side-sql.md)

This chapter explains **what the `connection.local.*` provider really is in BasisCore Client v2.39.6, what return-shape it expects from a provider function, how it differs from `host.sources` and from the `dbsource`/`inlinesource` commands, what authoring patterns are safe in production, and how it fits alongside `LocalDataBase` for genuinely persistent client storage**.

[`06-host-configuration.md`](./06-host-configuration.md) introduces `connection.local.*` as one of six connection providers and warns that it is "not simply a synonym for `host.sources`." This chapter goes deeper: the verified class body, the provider function signature, the column-array wire format the function must return, the lifetime semantics, and the practical decision matrix for choosing between `connection.local.*`, `host.sources`, and `LocalDataBase`.

---

## Why this chapter matters

The Local connection provider is the most misunderstood transport in BasisCore. The name suggests "local data" in the casual sense — perhaps `localStorage`, perhaps an in-memory map, perhaps a stand-in for `host.sources`. None of those readings are correct.

Teams that adopt it without understanding the contract typically run into one of three issues:

1. They configure the connection but the provider function is never called, because the source attribute on the consuming command does not match the connection name.
2. They write a provider function that returns rows directly (an array of objects), and BasisCore silently rejects the data because the expected shape is column-array form, not row-object form.
3. They use `connection.local.*` when `host.sources` would have been simpler, or vice versa.

This chapter explains all three.

---

## Verified implementation evidence in v2.39.6

The Local provider is one branch of the connection-provider switch:

```javascript
case "local":
  conn = new LocalConnectionOptions(name, value, context);
  break;
```

Note that this is the only connection family whose constructor receives the runtime `context` as a third argument. That is because the loaded provider function may need to coordinate with the broader runtime, although the verified body does not currently use the captured context for anything beyond construction-time storage.

The verified `LocalConnectionOptions` class body is:

```javascript
class LocalConnectionOptions extends ConnectionOptions {
  constructor(name, value, context) {
    super(name);
    this.context = context;

    if (typeof value === "string") {
      const parts = value.split("|");
      if (parts.length !== 2) {
        throw new ClientException(
          `For Local Storage Connection '${name}', Setting In Not Valid`
        );
      }
      this.Url = parts[0];
      this.FunctionName = parts[1];
    } else {
      this.Url = value.Url;
      this.FunctionName = value.Function;
    }
    this.Function = null;
  }

  async LoadLibAsync() {
    if (!this.Function) {
      this.Function = await $bc.util.getLibAsync(this.FunctionName, this.Url);
    }
  }

  async TestConnectionAsync(context) {
    await this.LoadLibAsync();
    return this.FunctionName !== null;
  }

  async loadDataAsync(context, sourceId, parameters, onDataReceived) {
    await this.LoadLibAsync();
    const rawResult = await this.Function(parameters);
    const converted = this.ConvertObject(rawResult);
    onDataReceived(converted.Tables.map(t => new Data(t.Key, t.Value)));
  }

  loadPageAsync() {
    throw new ClientException(
      "LoadPageAsync Method not Supported In LocalStorage Provider."
    );
  }
}
```

Three things to note from the verified body:

1. The `Function` field is **lazily resolved once and cached**. After the first call, it is reused for every subsequent `loadDataAsync`.
2. The provider function is awaited — both sync and async functions are supported.
3. `loadPageAsync` throws — Local is data-only, just like WebSocket and ChunkBased.

The `ConvertObject` method is shared with the `web` provider's response parser. We describe its exact semantics in **The return-shape contract** below.

---

## The Local provider in one sentence

In BasisCore Client v2.39.6, the Local provider is **a named connection that lazy-loads a single JavaScript function from a script URL, calls that function with the consuming command's parameters, expects a column-array JSON object in return, and converts each top-level key into a published BasisCore source**.

That single sentence accounts for everything else in the chapter.

---

## Configuration shapes

Two configuration shapes are accepted.

### String form

```javascript
const host = {
  settings: {
    "connection.local.cache": "/scripts/local-provider.js|getCachedTables"
  }
};
```

The format is `URL|FunctionName`. The split on `|` is strict: exactly two parts are required. Anything else throws a `ClientException` at construction time:

```
For Local Storage Connection 'cache', Setting In Not Valid
```

### Object form

```javascript
const host = {
  settings: {
    "connection.local.cache": {
      Url: "/scripts/local-provider.js",
      Function: "getCachedTables"
    }
  }
};
```

The object form maps directly to the same two fields. Only `Url` and `Function` are read. No other fields on the object are consumed by the verified constructor.

For broader configuration model details, see [`06-host-configuration.md`](./06-host-configuration.md).

---

## How the provider function is loaded

The verified `LoadLibAsync()` body is:

```javascript
if (!this.Function) {
  this.Function = await $bc.util.getLibAsync(this.FunctionName, this.Url);
}
```

The `$bc.util.getLibAsync(globalName, scriptUrl)` helper:

1. evaluates `typeof <globalName>` first; if not undefined, it returns the existing global,
2. otherwise inserts a `<script src="<scriptUrl>">` tag into the page head if one does not already exist,
3. waits for the script's `load` or `error` event,
4. and returns `eval(globalName)` after a successful load.

Three rules follow.

### 1. The function must be a global

After the script loads, the runtime evaluates `<FunctionName>` as a JavaScript identifier in the global scope. So `getCachedTables` must be reachable as `window.getCachedTables`. A function defined inside an ES module, a closure, or an IIFE is not visible.

This is the same rule that applies to lifecycle hook attributes (see [`27-component-lifecycle-hooks.md`](./27-component-lifecycle-hooks.md)). Both mechanisms use `getLibAsync` and require globals.

### 2. The script is loaded at most once per page

`$bc.util.getLibAsync` checks for an existing `<script src="<url>">` tag and reuses it. So the provider script is fetched only once even if multiple Local connections point to it.

### 3. The provider function is called once per `loadDataAsync`

Each time the consuming command (typically `<basis core="dbsource">`) requests data, the provider function is called fresh with the current `parameters` object. The function itself can choose to cache, batch, or fetch on demand — that is purely the provider's concern.

---

## The provider function signature

The verified call site is:

```javascript
const rawResult = await this.Function(parameters);
```

So the contract is:

```javascript
async function myProvider(parameters) {
  // parameters is whatever the dbsource sent as its handshake/body
  // typically: { command, dmnid }
  return /* column-array JSON */;
}
```

The function:

- receives exactly one argument (`parameters`),
- can be sync or async,
- must return a column-array JSON object (described in the next section),
- runs in the page's global scope, so it has access to `window`, `document`, `localStorage`, `IndexedDB`, etc.

There are no callback-style alternatives. The Local provider is a simple "give me data when I ask" contract.

---

## The return-shape contract — column-array JSON

This is the single most important section in the chapter. Many teams write provider functions that return an array of row objects and wonder why nothing renders. The runtime expects a different shape.

### The expected shape

```json
{
  "_": { /* optional setting object */ },
  "products": [
    ["id", "name", "price"],
    [1, "Laptop", 1200],
    [2, "Phone", 600],
    [3, "Tablet", 800]
  ],
  "categories": [
    ["id", "label"],
    [10, "Electronics"],
    [11, "Books"]
  ]
}
```

Three rules.

### 1. Each top-level key (except `_`) is a table name

After conversion, each key becomes a separately published source named `<sourceId>.<key>`, where `<sourceId>` is the parent command's id. So:

```html
<basis core="dbsource" name="store" run="atclient">
  ...
</basis>
```

with the JSON above produces sources `store.products` and `store.categories`.

### 2. Each table is an array whose first element is the column headers

The verified `ConvertObject` body is:

```javascript
ConvertObject(rawResult) {
  const container = new TablesContainer();
  try { container.Setting = rawResult._; } catch {}

  Object.getOwnPropertyNames(rawResult).forEach(name => {
    if (name === "_") return;
    const rows = rawResult[name];
    const headers = rows.shift();   // first row → column names
    const converted = [];
    rows.forEach(row => {
      const obj = {};
      headers.forEach((header, idx) => obj[header] = row[idx]);
      converted.push(obj);
    });
    container.Tables.push(new Table(name, converted));
  });
  return container;
}
```

So:

- the first sub-array is destructively shifted off and treated as the column header list,
- each subsequent sub-array is mapped into an object using those headers as keys,
- the result is a normal BasisCore `rows[]` array.

This is a **compact wire format** designed to save bandwidth: instead of repeating column names in every row, they appear once at the top.

### 3. The `_` key is reserved for settings

If the returned object has a top-level `_` key, its value becomes `container.Setting`. The bundle stores it but does not expose a public surface for reading it — it is reserved for future or deployment-specific use. Treat it as inert.

### Why this shape

The same shape is used by the verified `ParseJsonString(jsonText)` method that the `web` provider uses to convert HTTP response bodies. So a Local provider function is essentially **a client-side replacement for an HTTP endpoint** that would otherwise be reached through the `web` provider.

This is the right way to think about Local: a provider function plays the role of a server handler, just one that runs in the browser.

### Authoring example — a provider function

```javascript
// /scripts/local-provider.js — must be globally accessible

async function getCachedTables(parameters) {
  // Suppose we cache in IndexedDB.
  const products   = await readFromIndexedDB("products");
  const categories = await readFromIndexedDB("categories");

  return {
    products: [
      ["id", "name", "price"],
      ...products.map(p => [p.id, p.name, p.price])
    ],
    categories: [
      ["id", "label"],
      ...categories.map(c => [c.id, c.label])
    ]
  };
}
```

The runtime then:

1. calls `getCachedTables(parameters)`,
2. converts the result via `ConvertObject`,
3. publishes `<dbsourceName>.products` and `<dbsourceName>.categories` as sources,
4. triggers any commands bound to those sources to re-render.

---

## How a `dbsource` uses a Local connection

The consuming side is identical to the WebSocket and ChunkBased patterns — the `<basis core="dbsource">` element selects a connection by name through the `source` attribute, and BasisCore resolves it to the `LocalConnectionOptions` instance.

```html
<basis core="dbsource" name="store" run="atclient" source="cache">
  <member name="products"></member>
  <member name="categories"></member>
</basis>

<script>
  const host = {
    settings: {
      "connection.local.cache": "/scripts/local-provider.js|getCachedTables"
    }
  };
</script>
```

When the runtime processes this `dbsource`:

1. It resolves `source="cache"` to the local provider configuration.
2. It calls `loadDataAsync("store", "cache", params, onDataReceived)`.
3. The provider lazy-loads the script and calls `getCachedTables(params)`.
4. The returned object is converted into BasisCore tables.
5. Each table is published as a source named `store.<tableName>`.

The behavior from the consuming command's perspective is identical to a `web` provider — just faster and offline-capable.

For broader `dbsource` authoring, see [`02-10-dbsource.md`](./02-10-dbsource.md).

---

## Distinguishing `connection.local.*` from `host.sources`

This is the most common confusion in this area. The verified runtime treats them as completely different mechanisms.

| aspect | `host.sources` | `connection.local.*` |
|---|---|---|
| timing | published immediately at runtime startup | published when a command requests data |
| trigger | none (eager) | a `<basis core="dbsource">` with `source="..."` |
| shape | plain rows or `{data, options}` per source | column-array JSON returned by a function |
| dynamic | no — set once at startup | yes — function runs on each request |
| parameters | n/a | the function receives the command's parameters |
| typical use | bootstrap data, hydration, fixtures | computed or cached data, IndexedDB-backed sources |

The right mental model is:

- **`host.sources`** is the equivalent of "data injected at page load."
- **`connection.local.*`** is the equivalent of "an HTTP endpoint that happens to live in JavaScript."

If your data is static and known at page load, use `host.sources` (see [`06-host-configuration.md`](./06-host-configuration.md) → `host.sources` and [`07-builtin-sources.md`](./07-builtin-sources.md)). If it is computed, cached, or parameterized, use `connection.local.*`.

---

## Distinguishing `connection.local.*` from `LocalDataBase`

`LocalDataBase` (covered in [`28-alasql-client-side-sql.md`](./28-alasql-client-side-sql.md)) is a localStorage-backed AlaSQL engine. It is a separate API and serves a different need.

| aspect | `connection.local.*` | `LocalDataBase` |
|---|---|---|
| purpose | data delivery to BasisCore commands | persistent client-side SQL store |
| API | declarative connection registration | imperative `executeAsync(...)` |
| persistence | none unless your provider implements it | localStorage-backed, persists across reloads |
| query language | none (the function returns whatever it wants) | SQL via AlaSQL |
| BasisCore source integration | automatic | manual (you must call `setAsSource`) |
| typical use | parameterized data delivery | offline cache, recent searches, draft state |

The two compose well: a provider function for `connection.local.*` can read from a `LocalDataBase`, transform the rows into column-array form, and return them to BasisCore.

```javascript
const db = new $bc.LocalDataBase("appCache", () => /* schema */);

async function getRecentSearches(parameters) {
  const rows = await db.executeAsync(
    "SELECT * FROM recentSearches ORDER BY timestamp DESC LIMIT 10"
  );
  return {
    recent: [
      ["id", "query", "timestamp"],
      ...rows.map(r => [r.id, r.query, r.timestamp])
    ]
  };
}
```

This composition gives you **persistent client storage** + **BasisCore-native source publication** in a single coherent system.

---

## Distinguishing `connection.local.*` from inline SQL members

`<basis core="inlinesource">` with `format="sql"` (see [`28-alasql-client-side-sql.md`](./28-alasql-client-side-sql.md)) lets you join already-published sources via SQL. It is a different mechanism.

| aspect | `connection.local.*` | `format="sql"` member |
|---|---|---|
| input | parameters from the dbsource | rows from already-published sources |
| computation | arbitrary JavaScript | SQL via AlaSQL |
| dependency model | none — the provider runs whenever asked | waits for source dependencies first |
| typical use | "fetch data from somewhere outside BasisCore" | "transform data already inside BasisCore" |

Use `connection.local.*` for data acquisition. Use `format="sql"` for data shaping after acquisition.

---

## Verified pitfalls and implementation nuances

### 1. The provider function name must be globally accessible

A function inside an ES module, a closure, or an IIFE is not visible. Either expose it on `window` explicitly or define it in a regular `<script>` tag.

### 2. The split on `|` is strict

The string form must be exactly two parts. `"/script.js|fn|extra"` throws. So does `"/script.js"` without a function name.

### 3. The return shape is column-array, not row-object

A provider that returns:

```javascript
return [
  { id: 1, name: "Laptop" },
  { id: 2, name: "Phone" }
];
```

is silently rejected because there are no top-level keys to iterate. The correct shape requires a wrapping object whose keys are table names.

### 4. The first sub-array is destructively shifted

The `ConvertObject` body calls `rows.shift()` on the headers, which mutates the array. If you cache the same array between calls, the second call will lose its headers. Always return a fresh object from the provider function.

### 5. The `Function` field is cached after first load

Subsequent `loadDataAsync` calls use the already-loaded function. If you need to reload the provider script (for example because you replaced it on disk), you must reload the entire page.

### 6. `loadPageAsync` throws

A `<basis core="call">` cannot use a Local connection.

### 7. Errors from the provider function propagate

If the provider function throws or rejects, the error propagates through `loadDataAsync` and reaches the consuming command's error path. There is no automatic retry. Wrap risky provider bodies in try/catch and return a sensible empty shape on failure.

### 8. Parameters are passed verbatim

The runtime does not transform `parameters` before handing them to the function. Whatever the consuming command sent as its handshake body is what your function receives. For dbsource, this is typically `{ command, dmnid }`.

### 9. The `_` settings key is reserved

Do not use `_` as a table name. The `ConvertObject` body specifically excludes it from table iteration.

### 10. There is no streaming model

A Local provider returns a single result per call. There is no streaming, no chunking, no incremental delivery. If you need streaming semantics with client-side data, you have to build it yourself by re-triggering the dbsource (e.g., through `bc-triggers`) or use a different connection family.

---

## Authoring example — IndexedDB-backed product catalog

```javascript
// /scripts/catalog-provider.js
async function getCatalog(parameters) {
  const tx = (await openDB()).transaction("products", "readonly");
  const all = await tx.objectStore("products").getAll();

  // Filter by parameters (sent from the dbsource as JSON body)
  let filtered = all;
  if (parameters?.category) {
    filtered = all.filter(p => p.category === parameters.category);
  }

  return {
    items: [
      ["id", "name", "price", "stock"],
      ...filtered.map(p => [p.id, p.name, p.price, p.stock])
    ]
  };
}
```

```html
<basis core="dbsource" name="catalog" run="atclient" source="cache">
  <member name="items">{"category":"electronics"}</member>
</basis>

<script>
  const host = {
    settings: {
      "connection.local.cache": "/scripts/catalog-provider.js|getCatalog"
    }
  };
</script>
```

What happens:

1. The `dbsource` is processed.
2. The runtime resolves `source="cache"` to the Local provider.
3. `getCatalog` is loaded once and cached.
4. The runtime calls `getCatalog({ command: '<basis...>', dmnid: '' })` — and, if the dbsource includes inline filter parameters, those are passed too depending on how the command is wired.
5. The function reads from IndexedDB, filters, returns column-array JSON.
6. BasisCore publishes `catalog.items` as a source.
7. Any `<basis core="print" datamembername="catalog.items">` renders the products.

---

## Debugging guide

### 1. Confirm the configuration entry exists

```javascript
console.log(host.settings["connection.local.cache"]);
```

If it is undefined, the lookup key is wrong.

### 2. Confirm the provider script is reachable

Open DevTools → Network and reload. The script URL should appear and return 200. If it 404s, the URL is wrong.

### 3. Confirm the function name resolves to a global

```javascript
console.log(typeof window.getCatalog);
```

If this is `"undefined"` after the script loaded, the function was defined inside a closure or module and is not visible.

### 4. Confirm the return shape

Add a `console.log` at the top of your provider function and another just before `return`. The returned value should be a plain object whose top-level keys are table names and whose values are arrays-of-arrays starting with a header row.

### 5. Confirm the published source

After the dbsource runs, check whether the source was actually published:

```javascript
console.log(context.tryToGetSource("catalog.items"));
```

If this returns `null` or `undefined`, the conversion may have failed silently due to a malformed shape.

### 6. Confirm the parameters

If your provider depends on parameters but the function receives `{}`, your dbsource is not passing what you expected. Log the parameters object on entry to see what BasisCore is sending.

---

## When to use Local Data Providers

Use `connection.local.*` when:

- you have data that lives in IndexedDB, localStorage, or computed JS state,
- you want BasisCore to consume that data through the normal `dbsource`/`source` model,
- you need parameterized requests against client-side state,
- and you can write or maintain a provider function with the documented return shape.

Avoid it when:

- the data is static and small — use `host.sources` instead,
- the transformation is purely within BasisCore — use `format="sql"` on an `inlinesource` member,
- you need persistent SQL storage — use `LocalDataBase` directly,
- or you need request/response semantics with the actual server — use `web` or `rest`.

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, a Local connection is **a script-loaded global function that plays the role of a server endpoint, called with the consuming command's parameters and expected to return column-array JSON whose top-level keys become published BasisCore source names**.

Internalizing that single picture explains every authoring choice and every debugging step in the rest of the chapter.

---

## Suggested progression

After this chapter, the most useful next readings are:

- [`02-10-dbsource.md`](./02-10-dbsource.md) for the typical authoring entry point
- [`06-host-configuration.md`](./06-host-configuration.md) for the broader host model and `host.sources`
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md) for `$bc.util.getLibAsync` mechanics
- [`28-alasql-client-side-sql.md`](./28-alasql-client-side-sql.md) for `LocalDataBase` and SQL-backed local state
- [`29-websocket-realtime-connections.md`](./29-websocket-realtime-connections.md) and [`30-chunkbased-streaming.md`](./30-chunkbased-streaming.md) for comparison with streaming connections

---

## Summary

The Local connection provider in BasisCore Client v2.39.6 is implemented as:

- a `LocalConnectionOptions` class configured by either `URL|FunctionName` or `{Url, Function}`,
- a `LoadLibAsync` mechanism that lazy-loads the script through `$bc.util.getLibAsync`,
- a single-call provider function with signature `async function(parameters) → columnArrayJSON`,
- a strict return shape: top-level object whose keys (except `_`) name tables, each table being an array whose first element is the column headers,
- a shared `ConvertObject` parser identical to what the `web` provider uses for HTTP responses,
- and a clean separation from `host.sources` (eager startup data), `LocalDataBase` (imperative localStorage SQL), and `inlinesource` SQL members (in-runtime data shaping).

Treating those six facts as the working model is the version-accurate way to design, deploy, and debug client-resident data delivery on a BasisCore page.
