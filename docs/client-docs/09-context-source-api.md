# §9 — Context / Source Repository API

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §9 Context / Source Repository API](./BasisCore-Complete-Reference-v2.39.6.md#9-context--source-repository-api)

This chapter explains **what `context` is in BasisCore Client v2.39.6, which source-related methods are actually verified in the inspected source, how source publication and lookup work, what the repository does behind the scenes, how local contexts inherit from owner contexts, how source options affect runtime behavior, and how medium-to-advanced JavaScript developers should use the API safely in custom components, callbacks, and advanced client-side workflows**.

If you write only declarative BasisCore markup, you may rarely think about `context` directly.
But the moment you build:

- a custom component,
- a dynamic loader,
- a JavaScript callback,
- a source transformation helper,
- or any extension code that needs to read or publish data,

`context` becomes one of the most important runtime objects in the framework.

This chapter connects especially closely to:

- [`01-library-entry-point.md`](./01-library-entry-point.md)
- [`02-09-inlinesource.md`](./02-09-inlinesource.md)
- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-12-cookie.md`](./02-12-cookie.md)
- [`02-13-call.md`](./02-13-call.md)
- [`02-14-group.md`](./02-14-group.md)
- [`02-15-repeater.md`](./02-15-repeater.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`02-17-input.md`](./02-17-input.md)
- [`02-18-select.md`](./02-18-select.md)
- [`02-19-form.md`](./02-19-form.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`07-builtin-sources.md`](./07-builtin-sources.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`18-ioc-container.md`](./18-ioc-container.md)
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)

---

## What `context` is

In BasisCore, `context` is the runtime object that gives a component access to:

- source publication,
- source lookup,
- source-change subscriptions,
- connection-based loading,
- host options,
- logging,
- and a small set of framework services such as lazy database-library loading.

A useful mental model is this:

- **commands produce, consume, or transform sources**;
- **the repository stores and updates sources**;
- **the context is the API layer that components use to interact with that repository**.

So when you call something like:

```javascript
context.tryToGetSource("products.list")
```

you are not bypassing the framework.
You are using the framework's official runtime channel for source access.

---

## The verified API surface

The inspected v2.39.6 source verifies the following public members on `IContext` and the base `Context` implementation:

```javascript
// read
context.tryToGetSource(sourceId)
context.waitToGetSourceAsync(sourceId)

// write
context.setAsSource(sourceId, data, options, preview)
context.setSource(source, preview)
context.setSourceFromOwner(source)

// subscribe
context.addOnSourceSetHandler(sourceId, handler)
context.removeOnSourceSetHandler(sourceId, handler)

// loading and infrastructure
context.loadDataAsync(sourceId, connectionName, parameters, onDataReceived)
context.loadPageAsync(pageName, parameters, method, url)
context.getOrLoadDbLibAsync()
context.checkSourceHeartbeatAsync(sourceId)

// config and services
context.options
context.logger
```

Two important notes:

1. `setSourceFromOwner(...)` is implemented in the inspected `Context` class, even though the `IContext` interface file shown in the uploaded source does not list it.
2. `checkSourceHeartbeatAsync(...)` exists, but in the inspected base implementation it is still marked as incomplete and throws `Method not implemented.`

That means this chapter should be read as a description of the **verified runtime API**, not merely the narrow TypeScript interface declaration.

---

## Where `context` lives in the source tree

The key implementation files are:

- `src/context/IContext.ts`
- `src/context/Context.ts`
- `src/context/RootContext.ts`
- `src/context/BasisCoreRootContext.ts`
- `src/context/LocalContext.ts`
- `src/context/ISourceOptions.ts`
- `src/repository/IContextRepository.ts`
- `src/repository/Repository.ts`
- `src/data/ISource.ts`
- `src/data/Source.ts`

This matters because it tells you the design is layered:

- `IContext` defines the main contract,
- `Context` implements the shared behavior,
- `RootContext` adds real loading and startup features,
- `BasisCoreRootContext` adds browser-specific default sources,
- `LocalContext` creates scoped child behavior,
- and `Repository` performs the actual storage, merge, and handler dispatch.

---

## The most important idea: sources live in a repository

A BasisCore source is not just an arbitrary JavaScript object.
Internally, the runtime wraps source data in a `Source` object with a stable structure.

The inspected `ISource` / `Source` implementation verifies these key members:

```javascript
source.id
source.rows
source.mergeType
source.keyFieldName
source.statusFieldName
source.versions
source.extra
```

And these important methods:

```javascript
source.cloneOptions()
source.addRow(row)
source.addRows(rows)
source.replace(source)
source.replaceRowFromIndex(index, row)
source.removeRowFormIndex(index)
source.getVersion(row)
```

This means the repository does not merely store raw arrays.
It stores **normalized source objects**.

---

## How data is normalized when you publish a source

One of the most useful verified behaviors in `Source.ts` is how incoming data is normalized.

When you call:

```javascript
context.setAsSource("example", data)
```

the `Source` constructor converts the data like this:

- if `data` is an array → it becomes `rows = data`
- if `data` is an object → it becomes `rows = [data]`
- otherwise → it becomes `rows = [{ value: data }]`

This is extremely important in practice.

### Example

```javascript
context.setAsSource("demo.object", { id: 1, title: "Book" });
context.setAsSource("demo.array", [{ id: 1 }, { id: 2 }]);
context.setAsSource("demo.scalar", "hello");
```

The runtime will treat them as:

```javascript
// demo.object
rows = [{ id: 1, title: "Book" }]

// demo.array
rows = [{ id: 1 }, { id: 2 }]

// demo.scalar
rows = [{ value: "hello" }]
```

So if you publish primitive values, remember that consumers will usually need to read `value`.

---

## Source IDs are normalized to lowercase

The inspected `Source` constructor lowercases the source id:

```javascript
this._id = id.toLowerCase();
```

The repository also looks up handlers and stored entries using lowercased keys.

### Practical implication

These two calls target the same source:

```javascript
context.setAsSource("Products.List", data);
context.tryToGetSource("products.list");
```

This is convenient, but it also means:

- do not rely on case distinctions in source names,
- do not create naming schemes where only case differentiates sources,
- and write documentation/examples in lowercase whenever possible.

---

## `tryToGetSource(sourceId)`

### What it does

`tryToGetSource` performs a synchronous lookup.
If the source is already available, it returns the `ISource` object.
If the source does not exist yet, it returns `null` / `undefined`.

```javascript
const source = context.tryToGetSource("products.list");

if (source) {
  console.log(source.rows);
}
```

### When to use it

Use `tryToGetSource(...)` when:

- the source should already exist,
- your component is being triggered by that source anyway,
- or you want a non-blocking read.

### When not to use it

Do not use it when the source may arrive later and your logic depends on it.
In those cases, use `waitToGetSourceAsync(...)` or register a source-set handler.

---

## `waitToGetSourceAsync(sourceId)`

### What it does

`waitToGetSourceAsync` first tries a synchronous lookup.
If the source is already present, it resolves immediately.
If not, it waits until the source is published.

This behavior is implemented in `Context.ts`:

```javascript
var retVal = this.tryToGetSource(sourceId);
if (!retVal) {
  retVal = await this.repository.waitToGetAsync(sourceId);
}
return retVal;
```

### Example

```javascript
async function bootstrapComponent(context) {
  const source = await context.waitToGetSourceAsync("cms.query");
  console.log(source.rows[0]);
}
```

### Why it matters

This is one of the cleanest ways to coordinate source timing in custom JavaScript.
You do not need to poll.
You do not need to guess render order.
You simply await the first publication.

### Important nuance

The waiting logic is implemented through an internal `resolves` map in the repository.
Once the source is published, the pending handlers are triggered and cleared.
This is primarily a **wait-for-first-availability** pattern, not a streaming subscription mechanism.

---

## `addOnSourceSetHandler(sourceId, handler)`

### What it does

Registers a callback that runs whenever the target source is set or updated.

```javascript
const handler = (source) => {
  console.log("Source changed:", source.id, source.rows);
};

context.addOnSourceSetHandler("products.list", handler);
```

### Verified repository behavior

The repository keeps a per-source `EventManager<ISource>`.
When a source is stored or updated, the matching handlers are triggered.

The logger also records messages such as:

```text
handler Added for products.list...
```

### When it is useful

This is the right tool when you need continuous observation rather than one-time waiting.

Examples:

- live dashboards,
- custom widgets,
- source-linked UI state,
- derived-source recomputation,
- extension code that must react to every update.

---

## `removeOnSourceSetHandler(sourceId, handler)`

### What it does

Removes a previously registered source-set handler.

```javascript
context.removeOnSourceSetHandler("products.list", handler);
```

### Why this matters

If you create handlers dynamically and never remove them, you can easily end up with:

- duplicate reactions,
- memory leaks,
- repeated DOM updates,
- and hard-to-debug multiple event firing.

If your component has a lifecycle or disposal path, always remove handlers you added manually.

---

## `setAsSource(sourceId, data, options, preview)`

### What it does

`setAsSource(...)` is the most convenient way to publish data.
It builds a new `Source` object for you and then passes it to `setSource(...)`.

```javascript
context.setAsSource("products.list", [
  { id: 1, title: "Book" },
  { id: 2, title: "Pen" }
]);
```

### Signature

```javascript
context.setAsSource(sourceId, data, options?, preview?)
```

### Common example

```javascript
context.setAsSource(
  "cart.items",
  [{ id: 10, qty: 2 }],
  {
    keyFieldName: "id",
    mergeType: "append"
  },
  true
);
```

### What `preview` does

If `preview` is truthy, the repository logs the source through the logger before/while publishing it.
This is primarily a debugging aid.

---

## `setSource(source, preview)`

### What it does

Publishes an already created `ISource` object directly.

```javascript
const source = $bc.util.source.data("inventory.items", data, {
  mergeType: "replace"
});

context.setSource(source);
```

### When to use it

Use `setSource(...)` when:

- you already built an `ISource` object,
- you want to preserve source options exactly,
- you are working with `$bc.util.source.*` helpers,
- or you are forwarding/transforming sources inside custom infrastructure code.

Most application code will use `setAsSource(...)` more often.

---

## `setSourceFromOwner(source)`

### What it does

This is mainly part of local-context propagation.
The method stores or mirrors a source from an owner context into the local one and then triggers local handlers.

In the base `Context` implementation:

```javascript
this.repository.setSourceFromOwner(source);
this.onDataSourceSetHandler(source);
```

In the repository, owner propagation does **not** merge into a separate local copy in the same way as `setSource(...)`.
Instead, it updates the local repository visibility and triggers handlers.

### Why it matters

This is one of the mechanisms that makes local contexts feel like scoped views over a parent context rather than fully isolated worlds.

---

## `loadDataAsync(...)`

### What it does

Loads data through a configured connection provider.

```javascript
await context.loadDataAsync(
  "products.list",
  "rest.products",
  { category: "books" },
  (rows) => {
    console.log(rows);
    return true;
  }
);
```

### What it is for

This is a lower-level runtime API used by source-backed commands and advanced custom code.
It is not usually the first choice for normal authoring, because commands like `api`, `call`, and `dbsource` already wrap the common use cases declaratively.

### Good use cases

- custom components that need dynamic data loading,
- integration layers,
- advanced runtime services,
- JavaScript-first extensions that still want to use BasisCore connection configuration.

---

## `loadPageAsync(...)`

### What it does

Loads page or fragment content through the configured page-loading provider.

In the inspected `RootContext` implementation, it uses:

- a direct `WebConnectionOptions(url, url)` when a URL is passed explicitly,
- otherwise the configured `callcommand` connection.

### Why it matters

This is part of the infrastructure behind features such as the `call` command and dynamic fragment/page loading.

For many developers, the most important point is conceptual:

- `loadDataAsync(...)` is about **source data**,
- `loadPageAsync(...)` is about **page/markup content**.

---

## `getOrLoadDbLibAsync()`

### What it does

Loads `alasql` lazily if it is not already present.

This is implemented in `RootContext` and uses `$bc.util.getLibAsync(...)` together with `host.dbLibPath`.

### Why this belongs in the context API

Database-like client-side operations such as `dbsource` and some source wrapper helpers depend on AlaSQL.
The context acts as the shared service for loading that dependency exactly when needed.

### Practical implication

If you are building advanced custom code that depends on AlaSQL in the same way as BasisCore, prefer:

```javascript
const alasql = await context.getOrLoadDbLibAsync();
```

over manually injecting your own duplicate script tag.

---

## `context.options`

### What it gives you

`context.options` exposes the effective context/host options object.
This is how components read:

- default settings,
- connection definitions,
- binding regex settings,
- host-level configuration,
- and scoped overrides introduced by constructs such as `group`.

### Why it matters

A component should not hardcode behavior that the host has already declared in configuration.
`context.options` is the proper channel for honoring that configuration.

See also:

- [`06-host-configuration.md`](./06-host-configuration.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)

---

## `context.logger`

### What it gives you

`context.logger` exposes the runtime logger used by the framework.

This is useful for:

- debugging,
- custom diagnostics,
- keeping extension logs consistent with BasisCore log output,
- understanding source publication order.

### Example

```javascript
context.logger.logInformation("Custom component initialized.");
```

In practice, source publication already generates messages like:

```text
products.list Added... 2 Row(s)
handler Added for products.list...
wait for cms.query
```

These log patterns are discussed more in [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md).

---

## Source options

The verified source-options shape is:

```javascript
{
  mergeType?: MergeType,
  keyFieldName?: string,
  statusFieldName?: string,
  extra?: any
}
```

This is defined in `ISourceOptions.ts` and copied into real `Source` objects.

### `mergeType`

Controls how a newly published source interacts with an existing source of the same id.

Typical values include:

- `replace`
- `append`
- `push`
- `join`

The repository merge behavior is discussed in detail in [`10-merge-strategies.md`](./10-merge-strategies.md).

### `keyFieldName`

Defines the row key for update-aware append behavior.

### `statusFieldName`

Defines which field contains row status when append/upsert logic is used.
This becomes important for added / edited / deleted row workflows.

### `extra`

Carries arbitrary metadata.
This is useful when you want a source to carry more than rows alone.

---

## How the repository actually updates a source

The inspected repository implementation verifies several important behaviors.

### Replace mode

If merge type is `replace`:

- an existing source is updated in place through `oldSource.replace(newSource)`,
- otherwise the new source is stored directly.

This means consumers often continue to observe the same logical source object while its rows are replaced.

### Append mode

If merge type is `append` and both old and new sources define key fields:

- added rows can be inserted,
- edited rows can replace matching existing rows,
- deleted rows can be removed.

If key fields are not available, rows are appended more simply.

### Handler triggering

After storage/update, the repository triggers source handlers and logs the action.

This explains why many BasisCore workflows feel automatically reactive: source publication itself is the trigger point.

---

## Local context vs root context

This is one of the most important conceptual parts of the chapter.

### Root context

`RootContext` / `BasisCoreRootContext` is the main application-level context.
It:

- owns connection managers,
- loads page/data content,
- lazy-loads AlaSQL,
- prepublishes `host.sources`,
- and creates builtin browser-derived sources such as `cms.query`, `cms.cookie`, `cms.request`, and `cms.cms`.

### Local context

`LocalContext` is a scoped child context.
It:

- delegates many services back to the owner/root context,
- subscribes to the owner's `onDataSourceSet` event,
- and can resolve a source first from itself, then from the owner.

The verified lookup behavior is:

```javascript
return super.tryToGetSource(sourceId) ?? this.owner.tryToGetSource(sourceId)
```

### Why this matters

This gives BasisCore a very useful scoped model:

- child areas can have local sources,
- but they can still see owner-level sources,
- and updates from the owner can flow into the child context.

This is one of the reasons grouped/scoped rendering in BasisCore can remain expressive without requiring everything to be globally flat.

---

## Example: waiting for a source, then publishing a derived source

```javascript
async function buildFilteredProducts(context) {
  const products = await context.waitToGetSourceAsync("products.list");

  const filtered = products.rows.filter((row) => row.stock > 0);

  context.setAsSource("products.available", filtered, {
    mergeType: "replace"
  });
}
```

### Why this is a good pattern

It is:

- explicit,
- async-safe,
- easy to debug,
- and fully aligned with how BasisCore expects sources to flow.

---

## Example: subscribing to changes continuously

```javascript
function mountWidget(context) {
  const handler = (source) => {
    renderWidget(source.rows);
  };

  context.addOnSourceSetHandler("sales.summary", handler);

  return () => {
    context.removeOnSourceSetHandler("sales.summary", handler);
  };
}
```

This is a good pattern for custom widgets or long-lived components with explicit mount/unmount behavior.

---

## Example: publishing scalar state carefully

```javascript
context.setAsSource("ui.mode", "compact");

const modeSource = context.tryToGetSource("ui.mode");
console.log(modeSource.rows[0].value); // "compact"
```

This example matters because many developers expect a scalar source to expose the raw string directly.
In BasisCore's normalized source model, it becomes `{ value: scalar }`.

---

## Example: using source options for append/update logic

```javascript
context.setAsSource(
  "cart.items",
  [{ id: 100, quantity: 2, status: 1 }],
  {
    mergeType: "append",
    keyFieldName: "id",
    statusFieldName: "status"
  }
);
```

This kind of source is much more meaningful than a plain unstructured array because the repository can apply row-level logic rather than replacing everything blindly.

---

## How this API differs from `$bc.util.source`

A lot of developers will naturally mix these up at first.

### `context`

`context` is for:

- repository interaction,
- source publication,
- source lookup,
- subscriptions,
- framework-level loading,
- runtime services.

### `$bc.util.source`

`$bc.util.source` is for:

- creating or transforming source objects,
- running client-side filter/sort/sql helper operations,
- working with source-shaped values in JavaScript.

A good practical division is:

- use `$bc.util.source.*` to **prepare** source objects or source-like data,
- use `context.*` to **publish, retrieve, or observe** them inside the runtime.

---

## Things this chapter does **not** mean

To avoid confusion, `context` is **not**:

- a replacement for command markup,
- a general global store outside BasisCore's source model,
- a React-like hook system,
- a Promise-based universal loader for every feature,
- or a guarantee that every method is complete across every provider.

The inspected source clearly shows some methods are richer than others, and some infrastructure points are still incomplete or provider-dependent.

---

## Verified limitations and caution points

### 1. `checkSourceHeartbeatAsync(...)` is incomplete in the inspected base implementation

Do not build production logic around it unless you have verified the concrete provider path in your own project version.

### 2. Interface files do not always show the full effective runtime surface

`setSourceFromOwner(...)` is a good example.
The runtime implementation is real even if one interface file does not advertise it.

### 3. Source IDs are case-insensitive in practice

Use a consistent lowercase naming convention.

### 4. Scalar values are wrapped

If you publish a non-object, non-array value, expect it under `rows[0].value`.

### 5. Handler cleanup matters

If you add handlers from custom code, remove them when the component or widget is disposed.

---

## Recommended authoring patterns

For medium-to-advanced JavaScript developers, the safest patterns are usually these:

### Prefer `setAsSource(...)` for straightforward publication

It is simpler and clearer.

### Prefer `waitToGetSourceAsync(...)` when timing is uncertain

It avoids race conditions.

### Prefer `addOnSourceSetHandler(...)` for continuous observation

It is more correct than repeated polling.

### Use `keyFieldName` and `statusFieldName` intentionally

Do not set them casually; they change merge behavior.

### Keep source IDs stable and lowercase

That matches real runtime normalization.

### Treat local contexts as scoped, not isolated

A child context can still see owner sources.

---

## A practical mental model

If you want one compact mental model for this entire chapter, use this:

- a **source** is the normalized runtime data unit,
- the **repository** stores and merges those units,
- the **context** is the component-facing API for reading, publishing, and subscribing to them,
- and **local/root context relationships** determine how source visibility and propagation work across scopes.

Once that model is clear, a large part of BasisCore's runtime behavior becomes much easier to reason about.

---

## See also

- [`06-host-configuration.md`](./06-host-configuration.md)
- [`07-builtin-sources.md`](./07-builtin-sources.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`18-ioc-container.md`](./18-ioc-container.md)
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)
