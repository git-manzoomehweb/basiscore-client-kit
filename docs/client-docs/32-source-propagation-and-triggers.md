# §32 — Source Propagation and Triggers

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §5 Special `bc-*` attributes / §9 Context / Source Repository API](./BasisCore-Complete-Reference-v2.39.6.md#5-special-bc--attributes-on-any-html-element)
>
> Related chapters in this documentation pack:
> [`05-bc-attributes.md`](./05-bc-attributes.md),
> [`09-context-source-api.md`](./09-context-source-api.md),
> [`16-group-callback-exposer.md`](./16-group-callback-exposer.md),
> [`19-dom-events.md`](./19-dom-events.md),
> [`27-component-lifecycle-hooks.md`](./27-component-lifecycle-hooks.md)

This chapter explains **how source updates actually propagate through a BasisCore page in v2.39.6, what the four distinct trigger mechanisms really do, why `bc-triggers` and `triggers` look identical but mean completely different things, how the `_busy` guard and `allowMultiProcess` flag interact with rapid updates, and how to debug "the source updated but nothing re-rendered" issues**.

The propagation system is the single most important runtime concept in BasisCore. It is what makes a page feel reactive without a virtual DOM, without observables, and without an explicit dispatch loop. It is also one of the most cross-cutting topics in the codebase — bits of it appear in [`05-bc-attributes.md`](./05-bc-attributes.md), [`09-context-source-api.md`](./09-context-source-api.md), [`16-group-callback-exposer.md`](./16-group-callback-exposer.md), and [`19-dom-events.md`](./19-dom-events.md). This chapter consolidates them and clarifies the verified semantics that are easy to get wrong.

---

## Why this chapter matters

The trigger system has four distinct mechanisms with overlapping names and similar-looking syntax:

- `triggers="..."` on `<basis core="callback">` — names sources to listen to
- `bc-triggers="..."` on a plain HTML element — names DOM events on the element itself
- `events="..."` on any command — names DOM events on resolved CSS targets
- **implicit** subscription for source-backed renderable commands (print, list, view, etc.)

These four often produce the same end effect ("when something changes, do something") but they listen to fundamentally different signals. Confusing them is one of the most common sources of "source updated but nothing re-rendered" bugs.

This chapter explains each mechanism with verified bundle evidence, then ties them together with a single mental model.

---

## Verified implementation evidence in v2.39.6

The trigger system in the bundle is built on three small pieces:

1. The **EventManager** class — a Set of handlers with `Add`, `Remove`, and `Trigger` methods. Each subscriber is a `(source) => void` function.
2. The **source repository** — a Map of source names to `EventManager` instances, exposed through `addOnSourceSetHandler(name, handler)` and `removeOnSourceSetHandler(name, handler)` on the context.
3. The **component-side `Trigger`** — every long-lived component (anything extending `RenderableComponent` or similar) has a bound handler `onTrigger` that gets registered with the repository for each source it cares about.

The verified `Trigger` body on a component is:

```javascript
async Trigger(source) {
  if (!this._disposed && (!this._busy || this.allowMultiProcess)) {
    this._busy = true;
    try {
      await this.renderAsync(source);
    } finally {
      this._busy = false;
    }
  }
}
```

So every dispatched event flows through the `_busy`/`allowMultiProcess` gate and ends up calling `renderAsync(source)`. We will return to both fields below.

Subscription registration is done through `addTrigger`:

```javascript
addTrigger(sourceNames) {
  sourceNames?.forEach(name => {
    if (!this._handlingSource.includes(name)) {
      this.context.addOnSourceSetHandler(name, this._handler);
      this._handlingSource.push(name);
    }
  });
}
```

And on disposal:

```javascript
async disposeAsync() {
  this._handlingSource.forEach(name => {
    this.context.removeOnSourceSetHandler(name, this._handler);
  });
  this._disposed = true;
}
```

So every component tracks the sources it has subscribed to, registers itself as a handler for each, and cleanly unsubscribes when it disposes. That is the leak-prevention design.

---

## The propagation system in one sentence

In BasisCore Client v2.39.6, source propagation is **a name-keyed handler registry where every component-of-interest registers a `_busy`-gated `onTrigger` callback for each source name it cares about, and every `setSource(...)` call broadcasts to that source's registered handlers in registration order**.

That single sentence accounts for everything else in the chapter.

---

## The four trigger mechanisms

These are the four ways a page can react to changes in BasisCore. They are not interchangeable.

### Mechanism 1 — Implicit subscription on source-backed renderables

This is what you get for free when you write:

```html
<basis core="print" run="atclient" datamembername="products.list">
  <face><div>@name@</div></face>
</basis>
```

The `print` command (and `list`, `view`, `tree`, `chart`, `schema`) extends `SourceBaseComponent`, which automatically subscribes its `datamembername` source. You do not need any `triggers` or `bc-triggers` attribute. When `products.list` updates, the component re-renders.

This is the implicit, "just works" path. It applies only to commands that are themselves source-backed renderables.

### Mechanism 2 — Explicit `triggers` on `<basis core="callback">`

The `callback` command is the canonical "fire JavaScript when sources change" tool:

```html
<basis core="callback"
       method="onProductsChanged"
       triggers="products.list cms.session">
</basis>
```

The `triggers="..."` attribute is a **space-separated list of source names**. The verified resolution is:

```javascript
const triggers = await this.getAttributeValueAsync("triggers");
if (triggers) {
  this._triggers = triggers.split(" ");
  this.addTrigger(this._triggers);
}
```

Each name is registered through `addTrigger(...)` (see verified body above). When any of those sources updates, the component's `Trigger(source)` runs, which (for the `callback` command) calls the user-supplied function with the updated source.

### Mechanism 3 — `bc-triggers` on plain HTML elements

This is the most easily confused mechanism. Despite its similar name to `triggers`, the verified semantics are completely different.

```html
<input type="text" bc-name="search.query" bc-triggers="keyup change" />
```

The verified processing inside HTMLInputComponent is:

```javascript
const value = await this.getAttributeValueAsync("bc-triggers");
const alreadyInit = this.node.hasAttribute("data-bc-init");

if (value && !alreadyInit) {
  this.eventTriggers = value.split(" ");
  this.eventTriggers.forEach(name => {
    this.node.addEventListener(name, this.eventHandler);
  });
  this.node.setAttribute("data-bc-init", "");
}
```

Three rules follow.

#### `bc-triggers` lists DOM event names, not source names

`bc-triggers="keyup change"` adds DOM event listeners for `keyup` and `change` on the element itself. The element does **not** subscribe to BasisCore sources through this attribute.

#### The element becomes a *publisher*, not a *subscriber*

When the user fires one of those DOM events, the element's `eventHandler` runs, builds a source object from its `bc-name` and `bc-value`, and **publishes** it through `context.setSource(...)`. So the element is on the producing side of the propagation chain, not the consuming side.

#### `data-bc-init` prevents double-binding

The element is marked with `data-bc-init` after the first registration so that a re-run of the BasisCore tree does not double-bind the listeners. This is a small but important guard for stability across re-renders.

For more on the HTML control side, see [`05-bc-attributes.md`](./05-bc-attributes.md) and the HTML control chapters [`02-17-input.md`](./02-17-input.md), [`02-18-select.md`](./02-18-select.md), [`02-19-form.md`](./02-19-form.md).

### Mechanism 4 — `events="..."` on any command

The `events` attribute is the most flexible of the four. It listens to DOM events on resolved targets and triggers the component's `renderAsync(...)` directly, bypassing the source-name registry.

```html
<basis core="callback" method="poll"
       events="document.click window.scroll input[type='text'].keyup timer.5000">
</basis>
```

The verified processing is:

```javascript
const eventsValue = await this.getAttributeValueAsync("events");
if (eventsValue) {
  const pd = await this.getAttributeBooleanValueAsync("preventDefault", false);
  const sp = await this.getAttributeBooleanValueAsync("stopPropagation", false);

  eventsValue.split(" ").forEach(spec => {
    const [target, eventName] = spec.split(".", 2);
    const handler = (e) => {
      if (pd) e.preventDefault();
      if (sp) e.stopPropagation();
      this.renderAsync(new SyntheticSource(spec, e));
    };

    switch (target.toLowerCase()) {
      case "document":
        document.addEventListener(eventName, handler);
        break;
      case "window":
        window.addEventListener(eventName, handler);
        break;
      case "timer":
        setInterval(() => this.renderAsync(new SyntheticSource(spec)), parseInt(eventName));
        break;
      default:
        document.querySelectorAll(target).forEach(el =>
          el.addEventListener(eventName, handler)
        );
    }
  });
}
```

Four target kinds are supported.

| target | resolution |
|---|---|
| `document` | global `document` |
| `window` | global `window` |
| `timer` | `setInterval` with the period parsed from the event-name slot |
| any other | CSS selector via `document.querySelectorAll` |

So `events="document.click"` listens to clicks on the document, `events="window.scroll"` listens to window scrolls, `events="timer.5000"` ticks every 5 seconds, and `events="#myDiv.click input.keyup"` listens to DOM events on selected elements.

This is fundamentally different from `triggers="..."`: it does not interact with the source-name registry at all. It is direct DOM-to-component plumbing. For deeper coverage, see [`19-dom-events.md`](./19-dom-events.md).

---

## How they compare side by side

Two attributes look almost identical on first read: `triggers` and `bc-triggers`. Three attributes look related: `triggers`, `bc-triggers`, `events`. Here is the compact disambiguation:

| attribute | where it goes | what it lists | what it does |
|---|---|---|---|
| `triggers` | on `<basis core="callback">` | source names | registers as subscriber to source-set events |
| `bc-triggers` | on any plain HTML element | DOM event names | registers DOM listeners; element publishes source on event |
| `events` | on any command | `target.eventName` pairs | registers DOM listeners on targets; component re-renders on event |
| `datamembername` | on source-backed renderables | a single source name | implicit subscriber via `SourceBaseComponent` |

A useful mnemonic:

> **`bc-triggers` makes you a publisher. `triggers` and `datamembername` make you a subscriber. `events` is direct DOM wiring.**

Internalizing that one line resolves most propagation confusion.

---

## The source-publication side

When a publisher publishes a source — typically through `context.setSource(...)`, `context.setAsSource(...)`, or `$bc.setSource(...)` — the verified flow is:

```
1. Repository.setSource(source, isSilent)
   - Apply merge logic (replace, append, push, join — see chapter 10)
   - Compute the "effective" source after merging.
   - If isSilent is false, log the row count.

2. context.onDataSourceSetHandler(source)
   - For each handler registered via addOnSourceSetHandler(source.id, fn):
     - call fn(source)

3. Each handler is a component's bound onTrigger.
   - onTrigger checks _disposed, _busy, allowMultiProcess.
   - If allowed, sets _busy = true and runs renderAsync(source).
   - renderAsync resolves the data, runs hooks, applies the render.
   - On completion, _busy = false.
```

For the merge step in detail, see [`10-merge-strategies.md`](./10-merge-strategies.md).
For the lifecycle hooks fired during render, see [`27-component-lifecycle-hooks.md`](./27-component-lifecycle-hooks.md).

---

## The `_busy` and `allowMultiProcess` guard

This is one of the most operationally important pieces of the propagation system, and it is rarely discussed in user-facing documentation.

### What `_busy` does

The verified `Trigger(source)` body refuses to start a new render while one is already in flight:

```javascript
if (!this._disposed && (!this._busy || this.allowMultiProcess)) {
  this._busy = true;
  try {
    await this.renderAsync(source);
  } finally {
    this._busy = false;
  }
}
```

So if a component is mid-render and a second source-set arrives for the same component, the second one is **silently dropped** unless `allowMultiProcess` is true.

This is intentional. It prevents:

- reentrant rendering corrupting the DOM,
- hooks firing twice for the same render cycle,
- and accumulated state that depends on serialization.

### When `allowMultiProcess` is true

The verified default is `false` for most components. The exceptions are source-producing commands like `dbsource` and `inlinesource`, where the verified declaration is:

```javascript
this.allowMultiProcess = true;
```

That makes sense: a source-producing command must be able to handle multiple concurrent data loads from members or remote endpoints, even when an earlier load is still in flight.

For ordinary renderable components (`print`, `list`, `view`, `tree`, `chart`, `schema`), `allowMultiProcess` stays false.

### The practical consequence — fast bursts may drop renders

If your application publishes a source 10 times in rapid succession (faster than the render completes), only the first publish renders. The next 9 are discarded by the `_busy` guard.

This is rare in practice because real renders complete within milliseconds, but it can show up in:

- live ticker-style UIs where source updates arrive faster than the DOM can paint,
- testing where mock data is published synchronously in tight loops,
- and complex schemas that take long enough to render that subsequent updates pile up.

If your design genuinely needs concurrent renders, the only verified way is to author a custom component (see [`02-21-component.md`](./02-21-component.md)) and set `allowMultiProcess = true` in its constructor. There is no host-level option.

---

## The component subscription lifecycle

For long-lived components — anything that survives across many source updates — the subscription lifecycle is:

```
1. initializeAsync
   - Read attributes (triggers, datamembername, events, etc.)
   - Build _handler = onTrigger.bind(this)
   - Initialize _handlingSource = []

2. processAsync (the first run)
   - Resolve all triggers from attributes
   - For each, call addTrigger(source-name)
   - Each addTrigger pushes into _handlingSource and registers _handler

3. (steady state)
   - Each external setSource fires Trigger via the registry
   - Trigger gates on _busy/_disposed/allowMultiProcess
   - On allow, runs renderAsync

4. disposeAsync
   - For each name in _handlingSource:
       removeOnSourceSetHandler(name, _handler)
   - Set _disposed = true
```

Three rules follow.

### 1. The `_handler` reference is identity-stable

The handler is bound once during init and used as the registration key in the repository. That stability is what allows clean removal — registering and removing must use the same function reference, not two equivalent inline functions. Custom components must follow the same pattern.

### 2. Disposing one component does not affect siblings

Each component holds its own `_handlingSource` array and removes only its own handlers. Siblings that registered for the same source remain subscribed and continue to fire.

### 3. Repository handlers do not auto-clean

If a component fails to call `removeOnSourceSetHandler` on dispose (typically because `disposeAsync` is not awaited or threw), the handler stays registered indefinitely and will fire for every subsequent setSource. This is the canonical leak shape in BasisCore. Always make sure component disposal completes.

For the broader source repository API surface, see [`09-context-source-api.md`](./09-context-source-api.md).

---

## The implicit subscription for source-backed renderables

Most authors never call `addTrigger` directly because the renderable commands handle subscription internally. The verified pattern is:

```javascript
async processAsync() {
  const sourceName = await this.dataMemberNameToken?.getValueAsync();
  if (sourceName) {
    this.addTrigger([sourceName]);
    // Try to render immediately if the source is already published.
    const existing = this.context.tryToGetSource(sourceName);
    if (existing) await this.Trigger(existing);
  }
}
```

So a `<basis core="print" datamembername="products.list">`:

1. Reads `datamembername="products.list"`.
2. Calls `addTrigger(["products.list"])`, registering as a subscriber.
3. Synchronously checks if the source already exists and renders immediately if so.
4. Otherwise waits for the next `setSource("products.list", ...)`.

That last detail is important: the component re-renders both for already-published sources at startup and for updates afterward. There is no "miss the first publish" race condition.

---

## Multiple subscribers, multiple publishers

The propagation registry is many-to-many. Any number of components can subscribe to the same source name, and any number of components can publish to it.

```html
<basis core="api" run="atclient" url="/api/products" name="products"></basis>

<basis core="print" run="atclient" datamembername="products">
  <face><div>@name@ — @price@</div></face>
</basis>

<basis core="callback"
       method="auditProductsUpdate"
       triggers="products">
</basis>

<basis core="chart" run="atclient"
       datamembername="products"
       chartType="bar"
       x="name" y="price">
</basis>
```

When the `api` command publishes `products`, three subscribers fire in registration order:

1. `print` re-renders the list.
2. `callback` invokes `auditProductsUpdate(products)`.
3. `chart` re-draws the chart.

Each subscriber runs through its own `_busy` gate independently. One slow subscriber does not block the others — the registry calls each handler synchronously, but each handler's `renderAsync` is awaited internally so they can interleave.

---

## Why is my component not re-rendering?

The verified flow gives a clear diagnostic ladder. Walk these in order.

### 1. Was the source actually published?

```javascript
console.log(context.tryToGetSource("products.list"));
```

If this returns `null`, the source was never published. Check the producing command (typically `api`, `dbsource`, `inlinesource`, or a `bc-triggers` element).

### 2. Was the component subscribed at all?

If the component is a source-backed renderable, check that `datamembername` is spelled exactly the same way (case-insensitive, but the name must match the published id).

If the component is a `callback`, check the `triggers` attribute the same way.

### 3. Did the publisher use the right source name?

Source ids are lowercased automatically. So `setAsSource("Products.List", ...)` becomes `products.list`. If your subscriber listens to `Products.List` as-written, the case difference does not matter — but if your publisher writes to one name and your subscriber listens to another, nothing connects.

### 4. Is the component disposed?

A component inside a destroyed `group` no longer subscribes. If you re-render the surrounding `<basis>` tree, ensure the consuming component is part of the new tree.

### 5. Is `_busy` blocking the update?

If the component is mid-render when the source publishes, the publish is silently dropped (unless `allowMultiProcess` is true, which is the default for source-producing commands but not for renderables). To see this in real time, enable `host.debug = true` and watch the order of "setSource" log lines versus rendered output.

### 6. Did the merge strategy reject the update?

If the merge strategy produces an empty diff (`replace` with the same content, or `append` with all-existing keys), the source is treated as published but no rows changed. Renderables typically still re-run, but lifecycle hooks may treat the result as a no-op. See [`10-merge-strategies.md`](./10-merge-strategies.md).

### 7. Is the consumer inside an `if`-gated branch?

If the component has an `if` attribute that resolves to false, neither rendering nor `OnRendering` fires. Remove `if` temporarily to isolate.

---

## Patterns and anti-patterns

### Pattern 1 — Use implicit subscription whenever possible

```html
<basis core="print" datamembername="orders.list" run="atclient">
  <face>...</face>
</basis>
```

This is the most idiomatic shape. No `triggers`, no `events`, no `bc-triggers`. The renderable does the subscription internally.

### Pattern 2 — Use `triggers` for cross-source coordination

```html
<basis core="callback"
       method="syncDashboard"
       triggers="orders.list customers.list metrics.daily">
</basis>
```

When you need a single function that runs whenever any of several sources update, `callback` with `triggers` is the right tool.

### Pattern 3 — Use `events` only for non-source-driven updates

```html
<basis core="callback"
       method="checkStatus"
       events="timer.10000">
</basis>
```

Use `events` when the trigger is genuinely a DOM event or a timer, not a BasisCore source. Mixing `events` and `triggers` on the same component is allowed but rarely necessary.

### Pattern 4 — Use `bc-triggers` for HTML inputs

```html
<input type="text" bc-name="cms.search" bc-triggers="keyup" />
```

This is the canonical "input drives a source" pattern. The input is the publisher; downstream commands subscribe through `datamembername="cms.search"` or `triggers="cms.search"`.

### Anti-pattern — Mixing `triggers` and `events` for the same logical update

```html
<basis core="callback"
       method="onUpdate"
       triggers="products.list"
       events="document.click">
</basis>
```

This is technically legal but produces two unrelated kinds of triggering for the same callback. The function will be called both on source updates and on document clicks. If that is genuinely what you want, write two separate `<basis core="callback">` elements with descriptive method names instead.

### Anti-pattern — Calling `setSource` from inside a subscriber for the same source

```javascript
function mySubscriber(source) {
  // BAD: this fires the same handler again immediately
  $bc.setSource(source.id, [...source.rows, { fresh: 1 }]);
}
```

This creates an infinite loop. The runtime does not detect it. Either set a different source, or use the `_busy` guard implicitly by reentering through `setTimeout`.

---

## Verified pitfalls and implementation nuances

### 1. `bc-triggers` and `triggers` are completely different

`bc-triggers` lists DOM event names on the element. `triggers` lists source names on `<basis core="callback">`. The bundle's HTMLInputComponent uses `bc-triggers` to call `addEventListener`; the CallbackComponent uses `triggers` to call `addTrigger`. These do not overlap.

### 2. Source names are lowercased

Repository keys are normalized to lowercase. Subscriptions via `addOnSourceSetHandler` should use the lowercased form. The runtime accepts either case at the call site but stores them lowercase.

### 3. `_busy` drops updates silently

There is no log line for a dropped concurrent update. If you suspect this is happening, instrument by logging at the publish site and at the subscriber site to count attempts.

### 4. `allowMultiProcess` is component-level, not author-level

There is no attribute to set this from markup. Only custom components built through `<basis core="component">` can set it. Built-in renderables always use the default of `false`.

### 5. Handler registration order determines fire order

If three components subscribe to the same source, they fire in the order their `addTrigger` calls happened. That is usually parse order in the document, but `group` re-runs and dynamic insertions can change it. Do not rely on subscriber order.

### 6. Disposing a component must complete

If `disposeAsync` throws or is not awaited, the handler stays registered. Use `try/finally` in custom components to guarantee `removeOnSourceSetHandler` is called.

### 7. The `events` attribute does not interact with source registry

Re-renders triggered by `events` skip the source-name handler registry entirely. This means `OnProcessing` and `OnRendering` fire as if `source` was the synthetic event payload, not a real BasisCore source. Custom hooks should handle both shapes.

### 8. `data-bc-init` is the double-bind guard

The HTMLInputComponent marks elements with `data-bc-init` after first registration to prevent re-binding. If you manually clone elements with `bc-triggers`, copy the attribute through carefully — a stale `data-bc-init` on a cloned input will silently prevent re-binding.

### 9. `cms.*` sources behave differently in fallback chains

When an expression like `[##cms.query.id|(0)##]` reaches a missing `cms.*` source, the runtime does not wait for it. Other namespaces wait. See [`26-token-and-prototype-extensions.md`](./26-token-and-prototype-extensions.md).

### 10. The `Trigger` body catches handler errors

The verified `EventManager.Trigger(...)` body is:

```javascript
this.handlers.forEach(handler => {
  try { handler(source); }
  catch (e) { console.error(e); }
});
```

Errors thrown by one handler are logged and **do not block other handlers** for the same source. This is robust but means a buggy handler can silently swallow what should have been a rendering bug. Always log inside your subscribers during debugging.

---

## Worked example — a coordinated dashboard

```html
<!-- Publishers -->
<basis core="api"      run="atclient" url="/api/orders"    name="orders"></basis>
<basis core="api"      run="atclient" url="/api/customers" name="customers"></basis>

<input type="text" bc-name="filter.keyword" bc-triggers="keyup" />

<!-- Implicit subscribers -->
<basis core="print" run="atclient" datamembername="orders">
  <face filter="status='paid' AND name LIKE '%[##filter.keyword##]%'">
    <div>@id@ — @name@</div>
  </face>
</basis>

<basis core="chart" run="atclient" datamembername="orders" chartType="bar" x="status" y="amount">
</basis>

<!-- Explicit cross-source subscriber -->
<basis core="callback"
       method="syncSummary"
       triggers="orders customers filter.keyword">
</basis>

<!-- Direct DOM-event subscriber -->
<basis core="callback"
       method="periodicCheck"
       events="timer.30000">
</basis>
```

What the four trigger mechanisms each do here:

- `bc-triggers="keyup"` makes the input a publisher of `filter.keyword` whenever the user types.
- The `print` and `chart` commands implicitly subscribe to `orders` through `datamembername`.
- The `print` command also re-evaluates its `face filter` whenever `filter.keyword` changes, because `[##filter.keyword##]` inside the filter establishes a token-level dependency (see [`26-token-and-prototype-extensions.md`](./26-token-and-prototype-extensions.md)).
- The first `callback` subscribes through `triggers` to three sources. Whenever any one updates, `syncSummary` runs.
- The second `callback` ignores all sources and fires every 30 seconds via `events="timer.30000"`.

This is the typical shape of a coordinated reactive dashboard in BasisCore.

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, propagation is **a name-keyed handler registry**. Every long-lived component registers a `_busy`-gated `onTrigger` for each source name it cares about, and every source publication broadcasts to that source's registered handlers in registration order. `bc-triggers` makes you a publisher. `triggers` and `datamembername` make you a subscriber. `events` is direct DOM wiring outside the source registry.

Internalizing that single picture explains every authoring choice and every debugging step in the rest of the chapter.

---

## Suggested progression

After this chapter, the most useful next readings are:

- [`05-bc-attributes.md`](./05-bc-attributes.md) for the publisher side via `bc-triggers`, `bc-name`, `bc-value`
- [`09-context-source-api.md`](./09-context-source-api.md) for the imperative source API and `addOnSourceSetHandler`
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md) for the `callback` command's full surface
- [`19-dom-events.md`](./19-dom-events.md) for the `events` attribute mechanics
- [`27-component-lifecycle-hooks.md`](./27-component-lifecycle-hooks.md) for the hooks that fire during the dispatched render
- [`10-merge-strategies.md`](./10-merge-strategies.md) for what happens to source data before subscribers see it

---

## Summary

Source propagation in BasisCore Client v2.39.6 is implemented as:

- a name-keyed handler registry on the source repository, exposed through `addOnSourceSetHandler` / `removeOnSourceSetHandler`,
- per-component `_handlingSource` arrays that track active subscriptions and ensure cleanup on dispose,
- a `Trigger(source)` method on each component, gated by `_busy` and `allowMultiProcess`, that bridges from the registry to `renderAsync`,
- four distinct trigger mechanisms — implicit `datamembername` subscription, explicit `triggers`, publishing via `bc-triggers`, and direct DOM wiring via `events` — each with verified semantics and authoring patterns,
- and many-to-many fan-out: any number of publishers and subscribers can coexist for the same source name, with handlers invoked in registration order and errors isolated per handler.

Treating those five facts as the working model is the version-accurate way to design, debug, and extend any reactive flow on a BasisCore page.
