# §8 — `$bc.util` Namespace

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §8 `$bc.util` Namespace](./BasisCore-Complete-Reference-v2.39.6.md#8-bcutil-namespace)

This chapter explains **what the public `$bc.util` namespace is in BasisCore Client v2.39.6, which helpers are actually verified in the inspected source, how they are grouped, when they are useful in real projects, what their implementation details imply for medium-to-advanced JavaScript developers, and how to use them safely without confusing utility helpers with the command system or the context/source API**.

The `$bc.util` namespace is one of the most practical parts of the client runtime because it gives you a small, direct, JavaScript-friendly surface for tasks that otherwise require internal framework knowledge.

In real projects, developers commonly need to:

- convert HTML strings into DOM nodes,
- dynamically load a library or user-defined component,
- expose an object globally for callbacks or debugging,
- generate unique names,
- format strings,
- filter or transform source rows through AlaSQL,
- or bridge service-worker messages into application code.

Those are exactly the kinds of jobs `$bc.util` is designed to help with.

This chapter connects especially closely to:

- [`01-library-entry-point.md`](./01-library-entry-point.md)
- [`02-09-inlinesource.md`](./02-09-inlinesource.md)
- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-13-call.md`](./02-13-call.md)
- [`02-15-repeater.md`](./02-15-repeater.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`02-17-input.md`](./02-17-input.md)
- [`02-21-component.md`](./02-21-component.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`12-chart-component.md`](./12-chart-component.md)
- [`13-schema-component.md`](./13-schema-component.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`18-ioc-container.md`](./18-ioc-container.md)
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)

---

## What `$bc.util` is

`$bc.util` is the **public utility wrapper** exposed by the BasisCore runtime.

It is not a command.
It is not a DOM component.
It is not a source.
It is not a replacement for `context`.

Instead, it is a **runtime helper namespace** designed to support author code, user-defined components, internal rendering helpers, and selected infrastructure features.

At a high level, `$bc.util` does four kinds of work:

1. **DOM conversion helpers**
   - turn markup strings into real nodes or elements;

2. **dynamic loading helpers**
   - load a JavaScript library or resolve a component constructor dynamically;

3. **small JavaScript conveniences**
   - deep cloning/default merging, formatting, random naming, global exposure;

4. **source helper functions**
   - filter, sort, run SQL, create data/source objects.

This makes `$bc.util` one of the main bridges between:

- BasisCore markup,
- BasisCore context/source infrastructure,
- and ordinary JavaScript code.

---

## Where `$bc.util` comes from

In the inspected source tree, the relevant implementation lives primarily in:

- `src/wrapper/UtilWrapper.ts`
- `src/wrapper/IUtilWrapper.ts`
- `src/wrapper/SourceWrapper.ts`
- `src/wrapper/ISourceWrapper.ts`

This is important because it tells you something about intent:

`$bc.util` is not an accidental collection of random globals.
It is a **formal wrapper object** with a defined interface.

That makes it much more stable than undocumented helper functions that happen to exist somewhere inside the minified bundle.

---

## The verified public surface in v2.39.6

The inspected reference and source verify the following public methods:

```javascript
$bc.util.toNode(htmlString)
$bc.util.toHTMLElement(rawXml)
$bc.util.toElement(rawXml)
$bc.util.format(pattern, ...params)
$bc.util.getRandomName(prefix, postfix)
$bc.util.storeAsGlobal(data, name, prefix, postfix)
$bc.util.getLibAsync(objectName, url)
$bc.util.getComponentAsync(context, key)
$bc.util.addMessageHandler(messageType, handler)
$bc.util.cloneDeep(obj)
$bc.util.defaultsDeep(data, defaults)
$bc.util.source.filterAsync(source, filter, context)
$bc.util.source.sortAsync(source, sort, context)
$bc.util.source.runSqlAsync(source, sql, context)
$bc.util.source.data(id, data, options)
$bc.util.source.new(sourceId, data, options)   // available on SourceWrapper class, though not declared in the interface
```

The master reference highlights the most visible members.
The uploaded source also verifies `cloneDeep`, `defaultsDeep`, and the richer `source` wrapper surface.

That matters because many developers will discover `$bc.util` from examples and assume it is only about DOM helpers.
In reality, it is broader and more useful than that.

---

## The two layers inside `$bc.util`

A good way to understand the namespace is to split it into two layers.

### Layer 1: general-purpose utility methods

These are directly about JavaScript objects, strings, DOM conversion, dynamic loading, and global exposure.

Examples:

- `toNode(...)`
- `toHTMLElement(...)`
- `toElement(...)`
- `format(...)`
- `getRandomName(...)`
- `storeAsGlobal(...)`
- `getLibAsync(...)`
- `getComponentAsync(...)`
- `addMessageHandler(...)`
- `cloneDeep(...)`
- `defaultsDeep(...)`

### Layer 2: source utilities

These are grouped under `$bc.util.source` and are specifically about BasisCore source objects.

Examples:

- `filterAsync(...)`
- `sortAsync(...)`
- `runSqlAsync(...)`
- `data(...)`
- `new(...)`

This separation is very useful mentally:

- use `$bc.util.*` for JavaScript/runtime support,
- use `$bc.util.source.*` when you are intentionally working with BasisCore source objects and row sets.

---

## Why `$bc.util` matters in real projects

Many BasisCore features are declarative when you are writing markup.
That is one of the strengths of the framework.

But as projects become more advanced, you almost always reach moments where you need imperative code.

Typical examples:

- a custom component wants to render some HTML string into a node;
- a component library must be lazy-loaded only when needed;
- a callback or exposer needs a stable global name;
- source rows need to be filtered in JavaScript but still through the same AlaSQL engine used by the framework;
- a push or service-worker workflow must bridge incoming messages into app handlers;
- you want to build a small extension without reimplementing internal framework helpers.

`$bc.util` exists for those moments.

It helps you write extension code that still feels like BasisCore code instead of raw, disconnected browser scripting.

---

## `cloneDeep(obj)`

### What it does

`cloneDeep` returns a deep copy of a value using `lodash.clonedeep` internally.

```javascript
const original = {
  user: {
    id: 42,
    roles: ["admin", "editor"]
  }
};

const copy = $bc.util.cloneDeep(original);
copy.user.roles.push("viewer");

console.log(original.user.roles); // ["admin", "editor"]
console.log(copy.user.roles);     // ["admin", "editor", "viewer"]
```

### Why it matters

This is useful whenever you are about to manipulate:

- host options,
- component options,
- schema-like configuration,
- nested source-derived objects,
- or any shared configuration object that should not be mutated in place.

### Practical note

Because BasisCore uses deep merge patterns in several places, cloning before modifying is often the safer extension strategy.

This method is especially relevant when you are writing custom components or wrappers and want to avoid unexpected side effects.

---

## `defaultsDeep(data, defaults)`

### What it does

`defaultsDeep` deep-merges `data` over `defaults`, internally using `lodash.defaultsdeep` together with a cloned copy of `data`.

```javascript
const options = $bc.util.defaultsDeep(
  {
    layout: { compact: true }
  },
  {
    layout: { compact: false, padding: 12 },
    theme: { mode: "light" }
  }
);

console.log(options);
// {
//   layout: { compact: true, padding: 12 },
//   theme: { mode: "light" }
// }
```

### Why it matters

This is one of the most useful helpers when building:

- component defaults,
- repository options,
- command-like wrappers,
- configuration builders,
- or test harnesses that need to override only a small part of a base object.

### Practical note

This is conceptually similar to how host options are merged in the framework.
So if you want your custom extension code to feel consistent with the rest of BasisCore, this helper is a good fit.

---

## `getRandomName(prefix, postfix)`

### What it does

This method generates a pseudo-random name string in the form:

```text
{prefix}_{timestamp}_{random36}_{postfix}
```

Example:

```javascript
const name = $bc.util.getRandomName("widget", "instance");
console.log(name);
// widget_1713291834000_k2j19jv0_instance
```

### Verified implementation behavior

In the inspected source, the implementation uses:

- `new Date().getTime()`
- `Math.random().toString(36).substring(2)`

So the result is not cryptographically secure.
It is designed for **practical uniqueness**, not security-sensitive identifiers.

### When to use it

This helper is useful for:

- temporary DOM ids,
- generated callback names,
- global object exposure names,
- internal component instance identifiers,
- or keys that only need to be unique within the page runtime.

### When not to use it

Do not use it for:

- secure tokens,
- authentication values,
- user secrets,
- or anything that depends on cryptographic unpredictability.

---

## `storeAsGlobal(data, name, prefix, postfix)`

### What it does

This helper stores a value on `window` and returns the global property name used.

If no explicit `name` is supplied, it generates one using `getRandomName(...)`.

```javascript
const globalName = $bc.util.storeAsGlobal({ debug: true }, "myRuntimeState");

console.log(globalName);         // "myRuntimeState"
console.log(window.myRuntimeState); // { debug: true }
```

Without a fixed name:

```javascript
const generated = $bc.util.storeAsGlobal(
  { ready: true },
  undefined,
  "cmp",
  "state"
);

console.log(generated);
// something like: cmp_1713291834000_kr3r2o_state
console.log(window[generated]);
// { ready: true }
```

### Why it matters

This method is very important in BasisCore because several patterns in the framework rely on global visibility.

Examples include:

- callback methods referenced by name,
- exposer patterns,
- temporary option objects for user-defined components,
- debugging component instances from DevTools,
- and cross-cutting integration code.

### Verified usage in the uploaded source

The client source uses this pattern in multiple places. For example:

- `ExposerComponent` stores itself globally;
- component container logic stores options globally for component consumption.

That means `storeAsGlobal(...)` is not just a convenience for external developers. It is part of the actual extension model.

### Practical caution

Because this writes to `window`, careless usage can:

- pollute the global namespace,
- overwrite existing properties,
- make cleanup harder,
- and hide coupling between modules.

Use it intentionally.
A good discipline is:

- provide a clear explicit name when the global should be stable;
- use generated names when the global is temporary;
- and clean up globals when they are no longer needed.

---

## `format(pattern, ...params)`

### What it does

`format` performs simple placeholder replacement using a C#-style `{0}`, `{1}`, `{2}` syntax.

```javascript
const text = $bc.util.format(
  "User {0} has {1} active session(s)",
  "Hamid",
  3
);

console.log(text);
// User Hamid has 3 active session(s)
```

### Verified implementation behavior

The inspected implementation uses:

```javascript
pattern.replace(/{(\d+)}/g, function (match, number) {
  return typeof params[number] !== "undefined" ? params[number] : match;
});
```

That means:

- placeholders are numeric only;
- missing indexes remain unchanged;
- there is no advanced formatting syntax for dates, decimals, padding, or named placeholders.

### Good use cases

Use it for:

- simple message formatting,
- URL fragments,
- labels and diagnostics,
- or generated HTML snippets where template literals are inconvenient.

### Poor use cases

Do not treat it as a full templating engine.
If you need conditionals, loops, escaping, or rich formatting rules, write normal JavaScript or use the appropriate BasisCore binding mechanism.

---

## `toNode(rawHtml)`

### What it does

`toNode` converts an HTML string into a `DocumentFragment` using:

```javascript
document.createRange().createContextualFragment(rawHtml)
```

Example:

```javascript
const frag = $bc.util.toNode(`
  <div class="card">
    <h3>Runtime note</h3>
    <p>Hello from BasisCore utility helpers.</p>
  </div>
`);

document.body.appendChild(frag);
```

### Why it matters

This is one of the most commonly useful helpers in custom code.

It lets you generate markup with JavaScript and turn it into real nodes without manually creating every element with `document.createElement(...)`.

### Verified usage in the uploaded source

The inspected client source uses `toNode(...)` in several practical places, including:

- rendering result HTML returned by `call`,
- building list fragments,
- rendering view/tree placeholders,
- upload-related UI pieces,
- user-defined component examples.

So `toNode(...)` is not peripheral. It is a normal part of how the client library itself handles fragment construction.

### Important behavior detail

Because `toNode(...)` returns a `DocumentFragment`, not a single `Element`, you should handle it accordingly.

For example:

```javascript
const frag = $bc.util.toNode("<li>A</li><li>B</li>");
console.log(frag.childNodes.length); // 2
```

This makes it ideal when you intentionally want multiple sibling nodes.

### Practical caution

`toNode(...)` assumes your input is already safe.
It does not sanitize HTML for you.

So:

- do not pass untrusted user input directly into raw HTML strings;
- sanitize first if the content is user-controlled;
- or build nodes manually for untrusted content.

---

## `toHTMLElement(rawXml)`

### What it does

`toHTMLElement(...)` parses a string as XML and converts the XML document element recursively into ordinary HTML elements.

```javascript
const element = $bc.util.toHTMLElement(`
  <section class="note">
    <h3>XML-style input</h3>
    <p>This becomes a normal HTMLElement tree.</p>
  </section>
`);

document.body.appendChild(element);
```

### Why it exists

This helper is useful when you want:

- one root element,
- a recursively converted DOM tree,
- and more XML-like parsing behavior than `toNode(...)` provides.

### Verified implementation behavior

The method:

1. uses `DOMParser.parseFromString(..., "application/xml")`;
2. recursively creates HTML elements with `document.createElement(...)`;
3. copies attributes;
4. copies text nodes only when trimmed text is non-empty;
5. treats `<textarea>` specially by copying `innerHTML` directly;
6. returns the XML parser error element if parsing fails.

That last point is important.
If the XML is malformed, you do not get `null` or an exception by default. You get the XML parser’s error element.

### Practical consequence

This means `toHTMLElement(...)` is stricter than `toNode(...)`.

`toNode(...)` is ideal for normal HTML snippets.
`toHTMLElement(...)` is more appropriate when you want structured XML-like input and a single resulting root element.

### Example: parser error handling

```javascript
const bad = $bc.util.toHTMLElement("<div><span></div>");

if (bad.tagName === "parsererror") {
  console.error("Invalid XML/markup input");
}
```

### Limitation to remember

Because it parses as XML, certain forgiving HTML behaviors you expect from browser HTML parsing may not apply here.
So use well-formed markup.

---

## `toElement(rawXml)`

### What it does

`toElement(...)` is similar to `toHTMLElement(...)`, but it creates elements using namespace-aware logic.

It is especially relevant when the markup contains SVG.

```javascript
const icon = $bc.util.toElement(`
  <svg viewBox="0 0 16 16" width="16" height="16">
    <circle cx="8" cy="8" r="6"></circle>
  </svg>
`);

document.body.appendChild(icon);
```

### Verified implementation behavior

The inspected source shows that `toElement(...)`:

- parses with `DOMParser(..., "application/xml")`;
- tracks whether the recursion is currently inside an SVG subtree;
- uses `document.createElementNS(...)`;
- switches namespace to SVG once it encounters an `svg` node;
- otherwise uses the XHTML namespace;
- copies attributes and non-empty text nodes recursively;
- returns the parser error element on invalid XML.

### Why this matters

If you try to create SVG content with plain HTML element creation, browser behavior can become inconsistent.
This helper solves that problem for you.

So the practical rule is:

- use `toNode(...)` for fast HTML fragment generation;
- use `toHTMLElement(...)` when you want XML-style parsing into HTML elements;
- use `toElement(...)` when namespaces matter, especially for SVG.

---

## `getLibAsync(objectName, url)`

### What it does

This helper dynamically loads a JavaScript library by script URL and resolves the named global object once the script is available.

```javascript
await $bc.util.getLibAsync("alasql", "/alasql.min.js");
console.log(window.alasql);
```

### Verified implementation behavior

The inspected source shows several important details.

#### 1. It first checks whether the global already exists

It uses:

```javascript
eval(`typeof(${objectName})`)
```

If the result is not `"undefined"`, it immediately resolves with `eval(objectName)`.

So repeated calls do not necessarily inject the script again.

#### 2. It reuses an existing `<script src="..."></script>` when possible

If a matching script tag already exists in the document head, it attaches listeners to that existing node rather than always creating a new one.

#### 3. It appends the script to `<head>` if necessary

If no matching script is found, it creates one and appends it to the document head.

#### 4. It resolves only when the script’s `load` event fires

That means you can safely `await` the returned promise.

#### 5. It logs a message to the console

The implementation logs:

```text
{objectName} loaded from {url}
```

That can be useful during debugging.

### Practical uses

This helper is useful for:

- loading AlaSQL manually,
- loading a charting library or domain library on demand,
- loading a repository-backed component script,
- or deferring a heavy dependency until the user actually needs it.

### Example: lazy-load only when needed

```javascript
async function ensureSqlReady() {
  const alasql = await $bc.util.getLibAsync("alasql", "/alasql.min.js");
  return alasql;
}
```

### Important caution

Because the implementation uses `eval(...)`, the `objectName` must match how the library exposes itself globally.

For example:

- good: `"alasql"`
- good: `"MyCompany.WidgetLib"`
- wrong: a package name that is not actually attached to `window`

This is not a module-loader abstraction like ESM `import()`.
It is a **global-script loader**.

---

## `getComponentAsync(context, key)`

### What it does

This helper dynamically resolves a component constructor or component object based on a repository key.

It is one of the most important extension helpers in the runtime because it supports the `component.*` family.

### Verified implementation behavior

The inspected source shows that `getComponentAsync(...)` supports three major resolution paths.

#### 1. `local.*`

If the key starts with `local.`, the remaining expression is evaluated directly from the current page environment.

```javascript
const cmp = await $bc.util.getComponentAsync(context, "local.MyWidget");
```

This means `MyWidget` must already exist in the page runtime.

#### 2. `basiscore.*`

If the key starts with `basiscore.`, the method evaluates that path directly.

```javascript
const cmp = await $bc.util.getComponentAsync(context, "basiscore.some.Component");
```

This is used for components already available from the BasisCore runtime namespace.

#### 3. repository-backed keys

For any other key, the method searches `context.options.repositories`.

It tries the full key first, then progressively removes the last dotted segment until it finds a matching repository URL.

That means a configuration like this can support hierarchical component naming:

```javascript
host = {
  repositories: {
    "mycompany.widgets": "/assets/mycompany-widgets.js"
  }
};
```

Then a request such as:

```javascript
await $bc.util.getComponentAsync(context, "mycompany.widgets.calendar.datepicker")
```

can still resolve through the repository of `mycompany.widgets`.

### If nothing resolves

The method throws a `ClientException`:

```text
'{key}' related repository setting not found
```

This is useful because it makes repository misconfiguration fail clearly.

### Why it matters

If you are building custom BasisCore extensions, this method is central.
It is how dynamic components become loadable without hard-coding every script on the page up front.

### Practical takeaway

`getLibAsync(...)` loads a global script object.
`getComponentAsync(...)` is the **component-aware resolver** built on top of runtime context and repository rules.

For command authoring, see also [`02-21-component.md`](./02-21-component.md).

---

## `addMessageHandler(messageType, handler)`

### What it does

This helper registers a handler for service-worker messages of a given type.

```javascript
$bc.util.addMessageHandler("inventory-updated", (payload) => {
  console.log("Inventory message received:", payload);
});
```

### Verified implementation behavior

The implementation has some important conditions.

#### 1. It only initializes message handling when service workers are supported

The constructor checks:

```javascript
if ("serviceWorker" in navigator)
```

If service workers are not supported, the internal handler map is not created.

#### 2. It listens to `navigator.serviceWorker` messages after window load

The implementation attaches a `message` listener inside a `window.load` callback.

#### 3. It expects a payload with the shape:

```javascript
{
  type: "some-key",
  message: any
}
```

So handlers are keyed by `event.data.type`, and the callback receives `event.data.message`.

#### 4. The return value is boolean

- `true` if message handling is available and the handler was registered;
- `false` if service-worker messaging is not available in this environment.

### Why it matters

This helper is small but useful when integrating:

- push notifications,
- service worker update messages,
- background sync messages,
- or any workflow where the service worker needs to notify the UI runtime.

### Example with defensive handling

```javascript
const ok = $bc.util.addMessageHandler("cache-refresh", (msg) => {
  console.log("Cache refresh message:", msg);
});

if (!ok) {
  console.warn("Service-worker message handlers are not available here.");
}
```

### Important boundary

This is not a generic `window.postMessage` helper for every message source.
It is specifically wired to service-worker messages through `navigator.serviceWorker`.

---

## `$bc.util.source`

The `$bc.util.source` object groups helper methods for working with BasisCore source data and source-like data containers.

This part is very useful when you want to stay inside the same source model the framework uses internally.

---

## `$bc.util.source.filterAsync(source, filter, context)`

### What it does

This method filters source rows using AlaSQL.

```javascript
const filteredRows = await $bc.util.source.filterAsync(
  mySource,
  "status = 'active' and price > 1000",
  context
);
```

### Verified implementation behavior

The inspected source shows that:

- if `filter` is empty, undefined, or null, it simply returns `source.rows`;
- otherwise it ensures the DB library is available through `context.getOrLoadDbLibAsync()`;
- then runs an AlaSQL query shaped like:

```sql
SELECT * FROM ? [source.id] where {filter}
```

using `source.rows` as the parameterized table input.

### Why it matters

This is useful when your custom code needs to apply the same style of row filtering that framework internals use.

That gives you consistency with:

- face filtering,
- list/view-like conditional data selection,
- and source-driven UI logic.

### Important detail

This method returns **rows**, not a new source object.
So the result is typically an array.

That differs from `sortAsync(...)` and `runSqlAsync(...)`, which return new `Source` objects.

### Example: use rows directly

```javascript
const rows = await $bc.util.source.filterAsync(source, "qty > 0", context);
rows.forEach((row) => {
  console.log(row);
});
```

---

## `$bc.util.source.sortAsync(source, sort, context)`

### What it does

This method sorts a source using AlaSQL and returns a **new source object**.

```javascript
const sorted = await $bc.util.source.sortAsync(
  source,
  "createdAt desc, id asc",
  context
);
```

### Verified implementation behavior

It runs:

```sql
SELECT * FROM ? order by {sort}
```

and wraps the result in a new `Source` instance that keeps:

- the original `source.id`,
- the sorted rows,
- a clone of the original source options.

### Why it matters

This is useful when you need to preserve the source abstraction rather than just extracting rows.

For example, you may want to:

- pass the result into another source-oriented helper,
- keep source options intact,
- or republish a transformed source into context.

---

## `$bc.util.source.runSqlAsync(source, sql, context)`

### What it does

This method runs an arbitrary AlaSQL statement against a source and returns a new `Source` object.

```javascript
const projected = await $bc.util.source.runSqlAsync(
  source,
  "SELECT id, title, qty * price as total FROM [products] WHERE qty > 0",
  context
);
```

### Verified implementation behavior

The implementation replaces `[source.id]` references in the SQL with a parameter placeholder and executes the query with `source.rows` as input.

That means you can write SQL against the source id in a natural BasisCore-like form, while the actual execution still uses a parameterized table value.

### Why it matters

This is the most flexible helper in `$bc.util.source`.

Use it when filtering alone is not enough and you need:

- projection,
- computed fields,
- grouping,
- aggregation,
- ordering,
- or more complex transformations.

### Example: derive a summarized source

```javascript
const summary = await $bc.util.source.runSqlAsync(
  salesSource,
  `
    SELECT region, SUM(total) as regionTotal
    FROM [sales]
    GROUP BY region
    ORDER BY regionTotal DESC
  `,
  context
);
```

---

## `$bc.util.source.data(id, data, options)`

### What it does

This helper creates a `Data` object from an id, raw data, and optional source options.

```javascript
const dataPacket = $bc.util.source.data("inventory.items", [
  { id: 1, title: "Keyboard" },
  { id: 2, title: "Mouse" }
]);
```

### Why it matters

This is useful when your code needs to prepare data in the same shape expected by BasisCore source-setting infrastructure.

It is especially useful when:

- publishing derived results,
- preparing an update for `context.setAsSource(...)`,
- or interoperating with APIs that expect a `Data` object rather than just a plain array.

### Practical note

This is a lower-level helper than most application authors need day to day, but it becomes valuable in advanced integrations and custom components.

---

## `$bc.util.source.new(sourceId, data, options)`

### What it does

The concrete `SourceWrapper` class in the uploaded code includes a `new(...)` method that returns a new `Source` instance.

```javascript
const source = $bc.util.source.new("products", [
  { id: 1, title: "Monitor" }
]);
```

### Important note about verification

This method exists in `SourceWrapper.ts`, but it is intentionally omitted from the public TypeScript interface comment because the name `new` conflicts conceptually with constructor usage.

So this is one of those cases where the concrete implementation is richer than the declared interface.

### When to use it

Use it only if you deliberately want a full `Source` object and you understand the surrounding source model.

In many cases, `context.setAsSource(...)` or `$bc.util.source.data(...)` is the cleaner public-facing choice.

---

## Choosing the right DOM helper

A practical decision table helps a lot here.

### Use `toNode(...)` when:

- your input is ordinary HTML,
- you may have multiple sibling nodes,
- you want a fast fragment,
- or you are assembling visual output dynamically.

### Use `toHTMLElement(...)` when:

- you want one root HTML element,
- your input is well-formed XML-like markup,
- and you do not need namespace-aware SVG creation.

### Use `toElement(...)` when:

- the markup may include SVG,
- namespace correctness matters,
- or you want the safer namespace-aware path.

---

## Choosing between `getLibAsync(...)` and `getComponentAsync(...)`

This is another common source of confusion.

### Use `getLibAsync(...)` when:

- you know the global object name,
- you know the script URL,
- and you simply want that library loaded into the page.

Example:

```javascript
await $bc.util.getLibAsync("alasql", "/alasql.min.js");
```

### Use `getComponentAsync(...)` when:

- you are resolving a BasisCore-style component key,
- you want repository-aware lookup,
- you are inside a custom component/runtime context,
- or the lookup should respect `local.*`, `basiscore.*`, and repository rules.

Example:

```javascript
const Ctor = await $bc.util.getComponentAsync(context, "mycompany.widgets.grid");
```

---

## Common patterns

### Pattern 1: turn returned markup into renderable nodes

```javascript
async function renderServerSnippet(url, target) {
  const response = await fetch(url);
  const html = await response.text();
  const frag = $bc.util.toNode(html);
  target.replaceChildren(frag);
}
```

### Pattern 2: lazy-load a dependency only on interaction

```javascript
document.getElementById("open-report").addEventListener("click", async () => {
  const alasql = await $bc.util.getLibAsync("alasql", "/alasql.min.js");
  console.log("AlaSQL ready:", alasql);
});
```

### Pattern 3: publish a stable global callback target

```javascript
const globalName = $bc.util.storeAsGlobal(
  {
    onReady(payload) {
      console.log("Ready:", payload);
    }
  },
  "appRuntimeBridge"
);

console.log(globalName); // appRuntimeBridge
```

### Pattern 4: filter source rows inside custom logic

```javascript
async function getVisibleRows(source, context) {
  return await $bc.util.source.filterAsync(
    source,
    "isDeleted = false and isVisible = true",
    context
  );
}
```

### Pattern 5: build SVG safely from a string

```javascript
const svg = $bc.util.toElement(`
  <svg viewBox="0 0 24 24" width="24" height="24">
    <path d="M12 2L2 22h20z"></path>
  </svg>
`);

document.body.appendChild(svg);
```

---

## Practical caveats and safety notes

### 1. Some helpers use `eval(...)`

Both `getLibAsync(...)` and `getComponentAsync(...)` rely on `eval(...)` in specific places.

That means:

- global names must be correct,
- repository keys should be trusted and well-defined,
- and you should not treat these methods as safe evaluators for arbitrary user input.

### 2. DOM conversion helpers do not sanitize content

`toNode(...)`, `toHTMLElement(...)`, and `toElement(...)` are conversion helpers, not sanitizers.

So do not pass unsanitized user-generated HTML into them directly.

### 3. `toHTMLElement(...)` and `toElement(...)` use XML parsing rules

Malformed markup will not be forgiven in the same way ordinary HTML sometimes is.

### 4. `$bc.util.source.*` depends on context DB loading

Filtering, sorting, and SQL execution rely on `context.getOrLoadDbLibAsync()`.
So if AlaSQL is missing or incorrectly configured, these helpers will fail for the same reason `dbsource`-style operations fail.

### 5. Service-worker message handlers are environment-dependent

`addMessageHandler(...)` returns `false` if the runtime cannot support that path.
So write defensively.

### 6. Global exposure is useful, but it increases coupling

`storeAsGlobal(...)` solves real problems, but overusing it can make large applications harder to reason about.

---

## Debugging tips

### Inspect what exists

```javascript
console.log($bc.util);
console.log($bc.util.source);
```

### Verify a loaded library

```javascript
await $bc.util.getLibAsync("alasql", "/alasql.min.js");
console.log(typeof alasql);
```

### Check parser errors explicitly

```javascript
const el = $bc.util.toElement("<div><span></div>");
if (el.tagName === "parsererror") {
  console.error("Invalid XML markup");
}
```

### Validate repository resolution

```javascript
try {
  const Ctor = await $bc.util.getComponentAsync(context, "mycompany.widgets.chart");
  console.log(Ctor);
} catch (err) {
  console.error("Component resolution failed", err);
}
```

### Inspect generated globals

```javascript
const name = $bc.util.storeAsGlobal({ ok: true }, undefined, "tmp", "bridge");
console.log(name, window[name]);
```

---

## Relationship to other BasisCore APIs

A frequent source of confusion is assuming `$bc.util` is the primary runtime API.
It is not.

A more accurate mental model is:

- **commands** define declarative behavior in markup;
- **context** manages sources, scope, and runtime data flow;
- **host** configures the environment and repositories;
- **`$bc.util`** provides supporting JavaScript helpers that make extension work easier.

That means when deciding where to solve a problem, ask yourself first:

- should this be declarative in markup?
- should this be a source/context operation?
- or is this truly a JavaScript helper task?

If the answer is the third one, `$bc.util` is probably the right layer.

---

## Recommended usage style for medium-to-advanced developers

If you are comfortable with JavaScript and want to use BasisCore cleanly, a good rule of thumb is:

- use `$bc.util` to support your runtime code,
- not to bypass the architecture.

Good usage looks like:

- small focused DOM generation,
- controlled dynamic loading,
- source filtering in extension code,
- component repository resolution,
- temporary global exposure for documented integration points.

Poor usage looks like:

- moving all rendering logic out of BasisCore markup into giant HTML strings,
- loading every dependency through ad hoc `eval`-driven names,
- making your application depend on many unmanaged globals,
- or using utility helpers where normal context/source authoring would be simpler.

---

## Summary

`$bc.util` is the **public runtime helper namespace** of BasisCore Client.

In the inspected v2.39.6 source, it provides verified support for:

- deep cloning and default merging,
- random naming and global exposure,
- simple string formatting,
- HTML/XML/SVG string conversion into DOM structures,
- dynamic library loading,
- dynamic component resolution,
- service-worker message registration,
- and source-level filter/sort/SQL/data helpers.

For everyday BasisCore authoring, you will not need it constantly.
But for serious client-side extension work, it becomes one of the most useful parts of the runtime.

Used well, it helps you write custom code that still feels native to the BasisCore ecosystem.

---

## See also

- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`02-21-component.md`](./02-21-component.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`18-ioc-container.md`](./18-ioc-container.md)
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)
