# §4 — Run Modes

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §4 Run Modes](./BasisCore-Complete-Reference-v2.39.6.md#4-run-modes)

This chapter explains **what `run` means in BasisCore Client v2.39.6, what the shipped client actually treats as a runnable BasisCore command, how `run="atclient"` differs from omitting `run`, how mixed server/client pages behave, and what practical rules you should follow when designing pages that combine server-rendered markup with client-side BasisCore behavior**.

Run mode is a small feature on the surface, but it affects almost everything:

- whether the BasisCore client will recognize a `<basis>` node at all,
- whether a command will participate in the client render pipeline,
- whether `host.sources` can feed a command directly in the browser,
- whether a page can be progressively enhanced after load,
- and whether a piece of markup should be thought of as **server-owned** or **client-owned**.

This chapter connects especially closely to:

- [`01-library-entry-point.md`](./01-library-entry-point.md)
- [`02-09-inlinesource.md`](./02-09-inlinesource.md)
- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`02-11-api.md`](./02-11-api.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`07-builtin-sources.md`](./07-builtin-sources.md)

---

## The short version

In the inspected BasisCore Client v2.39.6 implementation, the practical run-mode model is:

- `run="atclient"` → the JavaScript client recognizes the `<basis>` node and turns it into a real client-side command.
- no `run` attribute → the JavaScript client does **not** treat that `<basis>` node as a client command.

That is the most important fact to internalize.

So when the reference says:

- `atclient` = client-side rendering,
- absent `run` = server-side rendering (default),

that is accurate as a **document-level model**, but you should understand the implementation nuance:

> In BasisCore Client, “server-side mode” is not a second active browser runtime mode.
> It is primarily the **absence of client activation** for a `<basis>` command.

In other words, the browser bundle actively processes `run="atclient"` commands, while markup without that attribute is assumed to belong to a server-rendered flow or to already-rendered HTML.

---

## The two practical modes

### 1) `run="atclient"`

This is the explicit client-side mode.

Example:

```html
<basis core="inlinesource" name="demo.data" run="atclient">
  <member name="list" format="json">[
    {"id": 1, "name": "Alice"},
    {"id": 2, "name": "Bob"}
  ]</member>
</basis>

<basis core="print" datamembername="demo.data.list" run="atclient">
  <face>
    <div>@id@ - @name@</div>
  </face>
</basis>
```

Here both commands are activated by the client runtime.
After `$bc.run()` executes, the client discovers these nodes, initializes the corresponding components, resolves their sources, and renders the output.

### 2) No `run` attribute

This is the “not client-activated” mode for `<basis>` commands.

Example:

```html
<basis core="print" datamembername="users.list">
  <face>
    <div>@name@</div>
  </face>
</basis>
```

In the client runtime, this node is **not** recognized as an active BasisCore command.
That usually means one of the following is true:

- the page is intended for a server-side BasisCore pipeline,
- the markup is a template for another environment,
- the output has already been rendered before the browser sees it,
- or the developer forgot to add `run="atclient"`.

That last case is common in debugging.

---

## Verified implementation behavior in the client source

The inspected source code is very clear on this point.

In `ElementExtensions.ts`, `Element.prototype.isBasisCore()` returns `true` only when all of the following are true:

- the node is an element,
- the node name is `BASIS`,
- and `run` is exactly `atclient`.

That means a `<basis>` command without `run="atclient"` is **not** considered a client-side BasisCore command by the JavaScript runtime.

The implementation is effectively this:

```ts
return (
  this.nodeType == Node.ELEMENT_NODE &&
  this.nodeName == "BASIS" &&
  Util.isEqual(this.getAttribute("run"), "atclient")
);
```

Then `ComponentCollection.findRootLevelComponentNode(...)` walks the DOM and only adds nodes to the command list when `child.isBasisCore()` returns `true`.

So the client behavior is not merely conventional or inferred.
It is directly encoded in the shipped source.

---

## Why the documentation still calls the missing `run` case “server-side”

From a full-platform point of view, the terminology still makes sense.

BasisCore as an ecosystem is not limited to the browser bundle.
A document can be authored in a way that some commands are intended to run on the server and never be activated by the browser client.

So the practical documentation model is:

- **Client-side mode** → “this command should be executed by the BasisCore browser runtime.”
- **Server-side mode** → “this command is not meant to be executed by the BasisCore browser runtime.”

That is a useful mental model for architecture.
Just do not interpret it as “the browser bundle contains two equally active execution engines.”
It does not.

---

## What `run="atclient"` really enables

When you add `run="atclient"`, you are opting that command into the client pipeline.
That gives you access to features such as:

- browser-side use of `host.sources`,
- browser-side source updates through `$bc.setSource(...)`,
- dynamic reaction to triggers,
- client-side API calls,
- client-side database processing,
- client-side schema rendering,
- and incremental rendering after the page has already loaded.

A simple example with `host.sources`:

```html
<script>
  const host = {
    sources: {
      "demo.people": {
        rows: [
          { id: 1, name: "Alice" },
          { id: 2, name: "Bob" }
        ]
      }
    }
  };
</script>

<script src="./basiscore-2.39.6.min.js"></script>

<basis core="print" datamembername="demo.people" run="atclient">
  <face>
    <div>@name@</div>
  </face>
</basis>
```

This works in the browser because the command is in client mode.
Without `run="atclient"`, the client runtime will ignore that `<basis>` node.

---

## What happens when `run` is missing

For a `<basis>` command, missing `run` means:

- the client runtime does not build a command component for that node,
- no client-side initialization happens for that command,
- no source-triggered client processing happens for that command,
- and any `<face>` inside it will not be interpreted by the client command pipeline.

That does **not** necessarily mean the markup is useless.
It simply means the **browser BasisCore client** is not the one responsible for it.

In real projects, that usually maps to one of these patterns.

### Pattern A — true server ownership

The page is rendered by a server process before it reaches the browser.
The browser receives finished HTML.
The `<basis>` command may have already been consumed upstream.

### Pattern B — shared template files for multiple runtimes

A codebase may keep some files that are intended for server rendering, some for client rendering, and some mixed.
The `run` attribute acts as a boundary marker.

### Pattern C — accidental non-activation

The developer intended client rendering but forgot `run="atclient"`.
This leads to the classic symptom:

> “My `<basis>` tag is in the DOM, but nothing happens.”

---

## Important nuance: `bc-*` HTML attributes are different

Run mode is mainly about **`<basis>` commands**.

Plain HTML elements with BasisCore attributes such as `bc-triggers` are discovered through a different path.
For example:

```html
<input bc-triggers="cms.query" bc-name="demo.search" />
```

Such elements do **not** need `run="atclient"` because they are not `<basis>` command nodes.
The client runtime detects them through `isBasisTag()`, which checks for the `bc-triggers` attribute.

So keep these two models separate:

- `<basis ... run="atclient">` → client-side command activation for BasisCore command nodes.
- `bc-*` attributes on normal HTML → client-side enhancement for ordinary HTML elements.

This distinction avoids a lot of confusion when mixing `form`, `input`, `select`, and plain HTML markup.

---

## Mixed-mode pages are normal

Many real BasisCore pages are mixed.
Some parts are intended to be server-owned or pre-rendered, while other sections are explicitly client-owned.

Example:

```html
<section>
  <h1>Static shell rendered by the server</h1>
</section>

<basis core="api"
       name="api.products"
       url="/api/products"
       method="GET"
       run="atclient">
</basis>

<basis core="print" datamembername="api.products" run="atclient">
  <face>
    <article class="product-card">
      <h3>@name@</h3>
      <div>@price@</div>
    </article>
  </face>
</basis>
```

Here the page shell may be ordinary HTML or server-rendered HTML, while the product area is explicitly client-rendered.
This is a healthy and common architecture.

---

## Auto-render and run mode

Run mode and auto-render are related, but they are not the same thing.

From the client source:

- the global `$bc` object is created when the library loads,
- a `window.load` listener is attached,
- and if no run has happened yet and `HostOptions.defaultSettings.autoRender` is `true`, the client calls `$bc.run()` automatically.

The important consequence is:

> Auto-render decides **when the client scans the page**.
> Run mode decides **which `<basis>` commands are eligible to be scanned as client commands**.

So even when `autoRender: true`, a `<basis>` node without `run="atclient"` is still ignored by the client command collector.

---

## Programmatic execution does not bypass run mode automatically

Suppose you manually call:

```js
$bc.run();
```

or:

```js
$bc.addFragment(document.querySelector("#panel")).run();
```

This changes **when** a fragment is processed, but it does not change the recognition rule for `<basis>` commands.
The client still only treats `<basis run="atclient">` as BasisCore commands.

So if you dynamically insert this:

```html
<basis core="print" datamembername="demo.people">
  <face>@name@</face>
</basis>
```

and then call `$bc.addFragment(...)`, the client still will not activate that command because it is missing `run="atclient"`.

But if you insert this:

```html
<basis core="print" datamembername="demo.people" run="atclient">
  <face>@name@</face>
</basis>
```

then the fragment can be processed correctly.

---

## Realistic examples

## Example 1 — correct client-side inline rendering

```html
<script>
  const host = {
    sources: {
      "page.users": {
        rows: [
          { id: 1, name: "Nina" },
          { id: 2, name: "Omid" }
        ]
      }
    }
  };
</script>
<script src="./basiscore-2.39.6.min.js"></script>

<basis core="print" datamembername="page.users" run="atclient">
  <face>
    <div class="user-row">@id@ — @name@</div>
  </face>
</basis>
```

This is the normal client-side pattern.

## Example 2 — same markup, but not activated

```html
<script>
  const host = {
    sources: {
      "page.users": {
        rows: [
          { id: 1, name: "Nina" },
          { id: 2, name: "Omid" }
        ]
      }
    }
  };
</script>
<script src="./basiscore-2.39.6.min.js"></script>

<basis core="print" datamembername="page.users">
  <face>
    <div class="user-row">@id@ — @name@</div>
  </face>
</basis>
```

The client runtime will not treat this as a command.
If no server pipeline processed it earlier, you will simply see that nothing useful happens.

## Example 3 — mixed shell + client widget

```html
<div class="dashboard-shell">
  <h2>Orders</h2>
  <div id="orders-panel"></div>
</div>

<basis core="api"
       name="api.orders"
       url="/api/orders"
       method="GET"
       run="atclient">
</basis>

<basis core="list" datamembername="api.orders.list" run="atclient">
  <face>
    <div class="order-card">
      <strong>@code@</strong>
      <span>@status@</span>
    </div>
  </face>
</basis>
```

This is often the cleanest mental model for modern projects.

---

## Programmatic detection helpers

The runtime extends `Element.prototype` with several helpers.
The three most relevant here are:

```js
element.isBasisCore()   // true only for <basis run="atclient">
element.isBasisTag()    // true for elements with bc-triggers
element.isIgnoreTag()   // true for elements with bc-ignore
```

These helpers are not just convenience functions for documentation.
They are directly used by the component extraction logic.

A useful debugging snippet:

```js
const items = [...document.querySelectorAll("basis")];
console.log(
  items.map(el => ({
    core: el.getAttribute("core"),
    run: el.getAttribute("run"),
    isBasisCore: el.isBasisCore()
  }))
);
```

If `isBasisCore` is `false`, the command will not be collected by the BasisCore client runtime.

---

## Common mistakes

### Mistake 1 — forgetting `run="atclient"`

This is the most common issue.
A developer copies a valid command example but removes or forgets the `run` attribute.
The page loads, the `<basis>` node is visible in DevTools, but nothing renders.

### Mistake 2 — assuming “no run” means the browser will still try a fallback mode

It will not.
In the client runtime, missing `run` does not mean “client mode with default settings.”
It means the command is not recognized as a client command.

### Mistake 3 — confusing `<basis>` commands with `bc-*` enhanced HTML

These are related but not identical.
A plain `<input bc-triggers="...">` can still be client-active without `run="atclient"`, because it is not activated through `isBasisCore()`.

### Mistake 4 — dynamically injecting commands without the correct mode

If you add fragments at runtime, the inserted `<basis>` nodes still need `run="atclient"`.
Fragment processing does not convert server-oriented nodes into client commands automatically.

### Mistake 5 — mixing server assumptions into purely static HTML files

If a page is just a static HTML file loaded in the browser and no upstream server-side BasisCore pipeline is present, then omitted `run` almost always means “this command will never execute.”

---

## Practical best practices

### Use `run="atclient"` whenever the browser is expected to execute the command

This is the safest default for static demos, local prototypes, documentation examples, and client-driven applications.

### Omit `run` only when you intentionally want non-client ownership

That usually means:

- a server pipeline owns the command,
- the markup is a shared template for another environment,
- or the command exists as a conceptual artifact rather than a browser-executed component.

### Be explicit in mixed systems

In documents that mix multiple rendering layers, treat `run="atclient"` as a boundary marker.
That makes maintenance easier for future developers.

### Test commands in isolation

When a component is not rendering, first verify the run mode before investigating bindings, sources, or triggers.
A missing `run="atclient"` can make every downstream debug step misleading.

### Teach the team the real rule

The simplest team-level rule is:

> In the browser, `<basis>` commands should normally include `run="atclient"` unless there is a deliberate architectural reason not to.

That rule prevents a large class of avoidable mistakes.

---

## A good mental model for advanced developers

If you come from a JavaScript framework background, a useful way to think about run modes is this:

- `run="atclient"` is similar to opting a node into a client runtime.
- no `run` is similar to leaving the node outside that runtime’s ownership.

This is not a perfect one-to-one analogy, but it is close enough to be helpful.

BasisCore Client does not “upgrade” all `<basis>` elements by default.
It upgrades only the ones that are explicitly marked for client execution.

---

## Final takeaway

The most accurate way to describe run modes in BasisCore Client v2.39.6 is:

- `run="atclient"` is the **explicit browser-execution mode** for `<basis>` commands.
- missing `run` means the command is **not activated by the browser client runtime** and is therefore effectively treated as server-owned, pre-rendered, or inactive from the browser’s point of view.

That single idea explains why some pages render correctly, why others appear inert, and why the same command can belong cleanly to different layers of the same application.

Once this is clear, the rest of the platform becomes much easier to reason about.
