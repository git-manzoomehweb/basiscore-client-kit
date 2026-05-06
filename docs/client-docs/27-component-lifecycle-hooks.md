# §27 — Component Lifecycle Hooks

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §16 Lifecycle hook attributes](./BasisCore-Complete-Reference-v2.39.6.md#16-group--callback--exposer-commands)
>
> Related chapters in this documentation pack:
> [`05-bc-attributes.md`](./05-bc-attributes.md),
> [`15-api-command.md`](./15-api-command.md),
> [`16-group-callback-exposer.md`](./16-group-callback-exposer.md),
> [`19-dom-events.md`](./19-dom-events.md),
> [`23-gaps-unverified.md`](./23-gaps-unverified.md)

This chapter explains **how the four lifecycle hook attributes (`OnProcessing`, `OnProcessed`, `OnRendering`, `OnRendered`) actually work in BasisCore Client v2.39.6, what their callback argument really contains in each command family, what you can mutate inside a hook versus what is observation-only, why the hook system is intentionally not identical across all commands, and how `preventDefault` and `stopPropagation` relate to (but are not the same as) lifecycle hooks**.

[`16-group-callback-exposer.md`](./16-group-callback-exposer.md) introduces the hooks at a high level and explains when to choose a hook versus a standalone `callback`. This chapter goes deeper: the exact attribute resolution mechanism, the three distinct invocation patterns visible in the bundle, payload shapes per command family, mutation semantics, and the precise relationship with the `if` attribute and the `events`/`preventDefault`/`stopPropagation` family.

---

## Why this chapter matters

The four lifecycle hooks are some of the most useful escape hatches in BasisCore — they are the right place to:

- intercept an HTTP request before it goes out (in `api`),
- transform a response before it becomes a source (in `api`),
- prevent a render conditionally (in any source-backed renderer),
- observe a render outcome (in any source-backed renderer),
- mutate a value before it is published as a source (in HTML input controls).

But they are also one of the most common areas where people misread the documentation, because their **payload shape is not the same in every command family**. Reading the hook signature once for `print` and assuming it applies to `api` leads to surprised teams and broken interceptors.

The verified runtime contains three distinct hook invocation patterns. Once you have seen them side by side, the system stops feeling inconsistent and starts feeling like what it is: a small, deliberate set of interception points placed where each command actually has something to intercept.

---

## Verified implementation evidence in v2.39.6

The runtime treats hooks as **attribute names that resolve to globally accessible function names**. The verified resolution code in the bundle is the same for all four hooks:

```javascript
const t = await this.getAttributeValueAsync("OnRendering");
if (t) {
  this.onRenderingAsync = new Function(
    "callbackArgument",
    `return ${t}(callbackArgument);`
  );
}
```

Three things are worth noting from this snippet:

1. The attribute is resolved at `initializeAsync` time, not on every run. So the function name is fixed for the lifetime of the component instance.
2. The attribute value is the **name** of a function, not the function body. The runtime wraps the name into `new Function("callbackArgument", "return <name>(callbackArgument);")`. That wrapper is what the rest of the runtime calls.
3. There is exactly one positional argument: `callbackArgument`. Whatever fields the runtime puts on that object is the entire contract.

The shape of `callbackArgument` is set by the verified `createCallbackArgument` method:

```javascript
createCallbackArgument(t) {
  return Object.assign({ context: this.context, node: this.node }, t);
}
```

So **every callback argument always contains `context` and `node`**, plus whatever extra fields the specific call site provides. That extra payload is what differs between command families.

The four canonical attribute names — `OnRendering`, `OnRendered`, `OnProcessing`, `OnProcessed` — are spelled exactly that way in the bundle. They are CamelCase. Lowercase variants like `onrendering` would not match the verified `getAttributeValueAsync(...)` lookups.

---

## The four hooks in one sentence

In BasisCore Client v2.39.6, lifecycle hooks are **author-supplied global function names attached to specific phases of a command's run loop, where each command family decides which hooks it offers, what payload it provides, and which payload fields the hook is allowed to mutate**.

That single sentence accounts for everything else in the chapter.

---

## The three invocation patterns

The bundle contains three distinct call-site shapes. Each represents one family of commands.

### Pattern A — Renderable source-backed components

Used by: `print`, `list`, `view`, `tree`, `chart`, `schema`, `schemalist`, and similar commands inheriting from `SourceBaseComponent`.

The verified flow is:

```javascript
let go = await this.getIfValueAsync();

if (go && this.onRenderingAsync) {
  const arg = this.createCallbackArgument({ prevent: false, source: t });
  await this.onRenderingAsync(arg);
  go = !arg.prevent;
}

let result = null;
if (go) {
  result = await this.runAsync(t);
  this.isHide = false;
  if (result !== null && this.onRenderedAsync) {
    await this.onRenderedAsync(this.createCallbackArgument({ result, source: t }));
  }
} else if (!this.isHide) {
  await this.hideAsync();
  this.isHide = true;
}
```

This pattern offers `OnRendering` and `OnRendered`.

#### `OnRendering` payload

```javascript
{
  context,    // the runtime context
  node,       // the <basis> element
  prevent: false,
  source      // the data source about to drive rendering
}
```

You may set `arg.prevent = true` to skip the render. If you do, neither `OnRendered` nor any DOM update will happen, and the component will switch to its hidden state on the next pass.

#### `OnRendered` payload

```javascript
{
  context,
  node,
  result,    // the result returned from runAsync — usually a DOM range or token
  source
}
```

`OnRendered` only fires when the render actually produced a non-null result. That means a `<basis core="print">` that has no matching `<face>` rule will not fire `OnRendered` for that source pass.

### Pattern B — HTML input/select/form controls

Used by: `input`, `select`, `form`, and any element with `bc-triggers` that participates in the HTML control family.

This pattern offers all four hooks, in this order:

```javascript
let id    = await this.getSourceIdAsync();
let value = await this.getSourceValueAsync(event);

// 1) OnProcessing — before source object is built
if (this.onProcessingAsync) {
  const arg = this.createCallbackArgument({ id, value });
  await this.onProcessingAsync(arg);
  id    = arg.id;       // mutation is honored
  value = arg.value;
}

// ... build the source object (Source/Data record) using the resolved id and value

let go = await this.getIfValueAsync();

// 2) OnRendering — gate the actual source publication
if (go && this.onRenderingAsync) {
  const arg = this.createCallbackArgument({ prevent: false, source });
  await this.onRenderingAsync(arg);
  go = !arg.prevent;
}

if (go) {
  this.context.setSource(source);

  // 3) OnRendered — after source publication
  if (this.onRenderedAsync) {
    await this.onRenderedAsync(this.createCallbackArgument({ result: null, source }));
  }
}

// 4) OnProcessed — final, regardless of go
if (this.onProcessedAsync) {
  const arg = this.createCallbackArgument({ id, value });
  await this.onProcessedAsync(arg);
}
```

The mental model here is:

- `OnProcessing` is **value mutation**: change what gets published.
- `OnRendering` is **gating**: decide whether to publish at all.
- `OnRendered` is **observation**: notice that publication just happened.
- `OnProcessed` is **finalization**: notice the cycle is complete, regardless of whether publication went through.

#### `OnProcessing` payload (HTML control)

```javascript
{
  context,
  node,
  id,       // the source name (e.g. "cms.search")
  value     // the value to be published
}
```

You may set `arg.id` and `arg.value`. Both mutations are honored after the hook returns.

#### `OnProcessed` payload (HTML control)

```javascript
{
  context,
  node,
  id,
  value
}
```

This is observation-only. Mutating `id` or `value` here does nothing — the source has already been published (or skipped).

The `OnRendering` and `OnRendered` payloads in this pattern are the same as in Pattern A.

### Pattern C — API request/response interception

Used by: `api`.

This is the most distinctive hook flow in the runtime. It is essentially an HTTP interceptor.

```javascript
const request = new Request(url, init);

// 1) OnProcessing — interceptor before fetch
let response;
if (this.onProcessingAsync) {
  const arg = this.createCallbackArgument({ request });
  await this.onProcessingAsync(arg);
  if (arg.response) {
    response = await arg.response;   // hook can supply a pre-built response
  }
}

if (!response) {
  response = await fetch(request);
}

// 2) OnProcessed — full response handler / parser override
let sources;
if (this.onProcessedAsync) {
  const arg = this.createCallbackArgument({ request, response });
  await this.onProcessedAsync(arg);
  sources = arg.results;             // hook supplies parsed sources
} else {
  // default JSON-shape parsing
}
```

The semantics here are completely different from Patterns A and B.

#### `OnProcessing` payload (API)

```javascript
{
  context,
  node,
  request,    // the prepared Request object
  // hook may set:
  response    // (optional) a Promise<Response> to skip the fetch
}
```

Setting `arg.response` makes BasisCore **skip the network call entirely** and use what you provided. That is the supported way to:

- inject a cached response,
- short-circuit during testing,
- or implement custom transport (e.g., reading from IndexedDB and synthesizing a Response).

#### `OnProcessed` payload (API)

```javascript
{
  context,
  node,
  request,
  response,
  // hook may set:
  results     // an array of source records to publish
}
```

If you provide `arg.results`, BasisCore uses your array directly and **skips the default JSON parsing**. That is the supported way to:

- accept non-standard response shapes,
- transform a single object into multiple sources,
- decode binary responses,
- or apply application-specific schema mapping.

If you do not provide `arg.results`, BasisCore falls back to its default behavior: parse the response as JSON, look for a `sources` array, and publish each entry as a separate source.

For the default API flow, see [`15-api-command.md`](./15-api-command.md).

---

## The order of the gate, the hooks, and the render

Across all three patterns, one ordering rule is invariant: the **`if` attribute is evaluated before any rendering decision**, and `OnRendering` only fires when `if` already passed.

The combined gate is:

```
if-evaluation:
  → if false: no hooks fire on this pass; component may hide
  → if true:
       → fire OnRendering (if attribute present)
       → if hook sets prevent=true: skip render
       → otherwise: render
       → if render returned a result: fire OnRendered
```

That has two practical consequences worth memorizing.

### 1. `if` is the cheaper gate

If you have a static condition that should suppress rendering (a feature flag, a user role, an environment toggle), use the `if` attribute. It is evaluated as a simple boolean expression and skips even the cost of building a callback argument.

### 2. `OnRendering` is the dynamic gate

When the gating decision depends on multi-source state, on a fetch result, or on user-driven UI state, use `OnRendering` and set `arg.prevent = true` from JavaScript. That is the only place a hook can cancel rendering.

You should not put both `if` and `OnRendering`-with-prevent on the same component when one would do. They are the same gate at different layers.

---

## What `hideAsync()` does

When the gate fails (either `if` returned false or `OnRendering` set `prevent=true`), the runtime calls `this.hideAsync()` on the next pass and sets `this.isHide = true`. The verified `hideAsync()` body is a no-op `Promise.resolve()` for `SourceBaseComponent`, but specific commands can override it.

That means:

- in the default case, gating just stops adding new content; previous content remains visible,
- specific commands may legitimately remove or hide their previous output when gating fails,
- and your hooks should not assume anything about the visual state of the page after a `prevent=true` decision.

If your application requires explicit visual clearing on gating, do it inside `OnRendering` (e.g., `arg.node.querySelector(...)` to clear a region), not by relying on `hideAsync()` semantics.

---

## Hook resolution is global by name, not by closure

Because the verified resolution wraps the attribute value via `new Function("callbackArgument", "return ${name}(callbackArgument);")`, three rules follow.

### 1. The hook function must exist on the global scope

```html
<basis core="print" OnRendered="afterPrint">
```

requires `window.afterPrint` to exist by the time the hook fires — typically because a `<script>` earlier on the page declared:

```javascript
function afterPrint(arg) { ... }
```

A function declared inside an IIFE, an ES module, or a closure is not reachable from `new Function(...)` and will throw at hook time.

### 2. The hook attribute is resolved once, at component init

```html
<basis core="api" OnProcessed="parseV1">
```

If `parseV1` is later reassigned globally (e.g., `window.parseV1 = newImpl`), the next hook invocation will pick up the new implementation — because the wrapper resolves the global by name on every call. So hot-swapping is supported.

But the wrapper itself is built once. Changing the **attribute** on the element after `initializeAsync` does not change which name the wrapper looks up.

### 3. The hook receives exactly one positional argument

The wrapper signature is fixed:

```javascript
function (callbackArgument) {
  return userFn(callbackArgument);
}
```

So your hook must accept exactly one parameter. If you write:

```javascript
function afterPrint(arg, extra) {
  // extra is always undefined
}
```

the second parameter will always be undefined.

---

## Async semantics

Every hook is awaited:

```javascript
await this.onRenderingAsync(arg);
```

That has two implications.

### Synchronous hooks are fine

```javascript
function afterPrint(arg) {
  console.log("rendered");
}
```

`await` on a non-promise resolves immediately, so synchronous hooks are perfectly legitimate.

### Async hooks block the next phase

```javascript
async function beforeApi(arg) {
  arg.response = await myCachedResponse(arg.request);
}
```

The runtime waits for your promise before continuing. In `api`, that means the fetch is genuinely skipped until your interceptor resolves. In `OnRendering`, that means rendering does not start until your hook decides whether to gate.

This makes the hook system a real interception layer, not a fire-and-forget event.

---

## Mutation semantics — what you can change versus what you can only observe

This is the single most useful summary in the chapter.

| pattern | hook | mutable fields | effect |
|---|---|---|---|
| A — renderable | `OnRendering` | `prevent` | skip the render |
| A — renderable | `OnRendered` | none | observation only |
| B — HTML control | `OnProcessing` | `id`, `value` | change what gets published |
| B — HTML control | `OnRendering` | `prevent` | skip the publication |
| B — HTML control | `OnRendered` | none | observation only |
| B — HTML control | `OnProcessed` | none | observation only (fires regardless) |
| C — API | `OnProcessing` | `response` | replace the fetch |
| C — API | `OnProcessed` | `results` | replace the JSON parser |

If a field is not in the "mutable fields" column, mutating it inside the hook has no effect.

---

## `preventDefault` and `stopPropagation` — companions, not hooks

These two are often listed alongside the four hooks because they look similar. They are not lifecycle hooks. They are **companion attributes for the `events="..."` attribute**, which is described in detail in [`19-dom-events.md`](./19-dom-events.md).

The verified bundle code is:

```javascript
const pd = await this.getAttributeBooleanValueAsync("preventDefault", false);
const sp = await this.getAttributeBooleanValueAsync("stopPropagation", false);

eventsAttribute.split(" ").forEach(spec => {
  const [target, eventName] = spec.split(".", 2);
  const handler = (e) => {
    if (pd) e.preventDefault();
    if (sp) e.stopPropagation();
    // ... continue with normal event-driven render
  };
  // attach handler to the resolved target
});
```

So:

- `preventDefault="true"` makes every event handled through `events="..."` call `event.preventDefault()` automatically.
- `stopPropagation="true"` makes every such event call `event.stopPropagation()`.
- Both default to `false`.
- Both are only meaningful on components that also use `events="..."`.

They have **no relationship** with `OnProcessing`, `OnProcessed`, `OnRendering`, or `OnRendered`. They control browser-level event behavior; the hooks control component-level lifecycle behavior.

If you set `preventDefault="true"` on a component without `events="..."`, the attribute is silently ignored — there is nothing for it to prevent.

---

## Per-command quick reference

| command family | OnProcessing | OnProcessed | OnRendering | OnRendered |
|---|---|---|---|---|
| `print`, `list`, `view`, `tree`, `chart` | — | — | gate render | observe result |
| `schema`, `schemalist` | — | — | gate render | observe result |
| `input`, `select`, `form`, `unknown-html` | mutate id/value | observe finalization | gate publication | observe publication |
| `api` | inject response | replace parser | — | — |
| `call` | — | — | gate the call | observe completion |
| `callback` | — | — | gate the trigger handling | observe completion |
| `dbsource`, `inlinesource` | mutate request body | observe parse | — | — |
| `cookie` | — | — | gate write | observe write |

This table reflects the verified call sites in the bundle. Empty cells mean the hook has no useful payload for that command family — the runtime may still call the hook with the bare `{context, node}` shape, but nothing else is provided.

For the deeper details of each command, see the corresponding chapter:

- [`02-01-print.md`](./02-01-print.md) and friends for renderable commands,
- [`02-11-api.md`](./02-11-api.md) and [`15-api-command.md`](./15-api-command.md) for `api`,
- [`02-13-call.md`](./02-13-call.md) and [`14-call-command.md`](./14-call-command.md) for `call`,
- [`02-16-callback.md`](./02-16-callback.md) and [`16-group-callback-exposer.md`](./16-group-callback-exposer.md) for `callback`,
- [`02-17-input.md`](./02-17-input.md), [`02-18-select.md`](./02-18-select.md), [`02-19-form.md`](./02-19-form.md), [`02-20-unknown-html.md`](./02-20-unknown-html.md) for HTML controls.

---

## Worked example 1 — gating a render

```html
<basis core="print"
       run="atclient"
       datamembername="orders"
       OnRendering="onlyIfReady"
       OnRendered="logRender">
  <face>
    <div>@orderId@ — @customer@</div>
  </face>
</basis>

<script>
  function onlyIfReady(arg) {
    if (!window.appReady) {
      arg.prevent = true;
    }
  }

  function logRender(arg) {
    console.log(`rendered ${arg.source.id} with ${arg.source.rows.length} rows`);
  }
</script>
```

What happens:

- when `orders` becomes available, `OnRendering` fires,
- if `appReady` is false, the render is skipped and `OnRendered` does not fire,
- if `appReady` is true, the render runs,
- if the render produced a non-null result, `OnRendered` logs the row count.

This is the canonical "gate now, observe later" pattern.

---

## Worked example 2 — request interception

```html
<basis core="api"
       run="atclient"
       url="/api/products"
       method="GET"
       OnProcessing="injectMockIfTesting"
       OnProcessed="adaptLegacyShape">
</basis>

<script>
  async function injectMockIfTesting(arg) {
    if (window.__mockMode) {
      arg.response = Promise.resolve(new Response(
        JSON.stringify({ items: [/* ... */] }),
        { status: 200, headers: { "Content-Type": "application/json" } }
      ));
    }
  }

  async function adaptLegacyShape(arg) {
    const data = await arg.response.json();
    // turn { items: [...] } into BasisCore source shape
    arg.results = [{
      id: "products.list",
      rows: data.items,
      options: {}
    }];
  }
</script>
```

What happens:

- `injectMockIfTesting` decides whether to short-circuit the network call,
- `adaptLegacyShape` translates a legacy server shape into BasisCore's `{ id, rows, options }` source shape,
- BasisCore publishes the resulting sources as if they had come from a normal JSON response.

This is the canonical full-interception pattern. It is the right place for translation logic that must apply to **this `<basis core="api">` element only**. For app-wide translation, you typically write a thin server-side adapter instead.

---

## Worked example 3 — value mutation in an HTML control

```html
<input type="text"
       bc-triggers="change"
       bc-name="cms.search"
       OnProcessing="normalizeSearch"
       OnProcessed="logFinalQuery">

<script>
  function normalizeSearch(arg) {
    arg.value = arg.value.trim().toLowerCase();
  }

  function logFinalQuery(arg) {
    console.log("final query:", arg.value);
  }
</script>
```

What happens:

- when the user changes the input, `OnProcessing` fires before the source is published,
- the value is normalized,
- `cms.search` is published with the normalized value,
- `OnProcessed` logs the final value.

For more on `bc-*` attributes on plain HTML elements, see [`05-bc-attributes.md`](./05-bc-attributes.md).

---

## Verified pitfalls and implementation nuances

### 1. CamelCase exactly

`OnProcessing`, `OnProcessed`, `OnRendering`, `OnRendered`. The `getAttributeValueAsync(...)` calls are case-sensitive. `onrendering` will not be picked up.

### 2. The hook function must be globally accessible

A function inside a closure or inside an ES module is not visible to `new Function(...)`. Either expose it on `window`, or use a standalone `<basis core="callback">` with a manual reference.

### 3. The hook signature is exactly one parameter

Extra parameters will be `undefined`. There is no second argument and no rest-spread support.

### 4. Hooks are awaited

The runtime waits for hook promises before continuing. Long-running hooks block the next phase. Make sure that is what you intend, especially in `OnProcessing` for `api`.

### 5. Mutating the wrong field is silent

If you mutate `arg.value` inside an `OnRendered` hook for a renderable command, nothing happens. The runtime does not warn you. Use the per-command quick reference table above to check.

### 6. Errors thrown inside hooks are not caught by BasisCore

If your hook throws, the surrounding pipeline rejects. In renderable components, that means the render does not complete. In `api`, that means no source is published. Always wrap risky hook bodies in `try/catch`.

### 7. `OnRendered` does not always fire

It fires only when `runAsync(...)` returned a non-null result. A render that completed but produced no DOM does not fire `OnRendered`. Do not use `OnRendered` to detect "the source arrived" — use `<basis core="callback" triggers="...">` for that.

### 8. `OnProcessed` in HTML controls fires regardless of `OnRendering` decision

In Pattern B, `OnProcessed` runs even when `OnRendering` set `prevent=true`. That is intentional — `OnProcessed` is the "I saw the user action complete" hook, not "the source was published" hook. If you need the latter, use `OnRendered`.

### 9. `OnProcessing` in API can completely skip the network

Setting `arg.response = somePromise` short-circuits `fetch(...)`. That is powerful but easy to misuse — make sure your synthetic Response object has a sensible status, headers, and body.

### 10. Hook names live in the host page's global scope

Two `<basis core="api">` components on the same page that both use `OnProcessed="parser"` will share the same `parser` function. If different APIs need different parsers, use different function names.

---

## Debugging guide

### 1. Confirm the hook is even being resolved

Add a console log at the top of the hook function. If it never fires, the most likely causes are:

- the attribute name is misspelled (use exact CamelCase),
- the function is not on the global scope,
- the hook does not exist for this command family (see the per-command table).

### 2. Confirm the payload shape

Log the entire `callbackArgument`:

```javascript
function probe(arg) {
  console.log("hook arg:", arg);
}
```

Compare the keys you see against the table in **Mutation semantics**. If a key you expect is missing, you are reading the wrong pattern.

### 3. Confirm the `if` attribute

If `OnRendering` never fires, check whether you have an `if` attribute on the same component that is evaluating to false. Remove it temporarily to isolate.

### 4. Confirm execution order

In Pattern B, the order is fixed: `OnProcessing` → `OnRendering` → `OnRendered` → `OnProcessed`. If you see a different order in console logs, the most likely cause is a mismatch between command family and hook expectations.

### 5. Confirm async behavior

If your hook returns a promise that never resolves, the entire pipeline stalls. Add a timeout watchdog during development.

---

## When to use a hook versus a `callback`

This question is also addressed briefly in [`16-group-callback-exposer.md`](./16-group-callback-exposer.md). The version-accurate rule is:

Use a **hook** when:

- the logic is local to one specific component,
- you need to mutate the component's input or output,
- you need to gate the component's run,
- or you need access to the component's `node` and `context` directly.

Use a **`callback`** when:

- the logic spans multiple sources,
- you need timer-based or event-based triggers,
- or you want orchestration code separated from rendering markup.

If you find yourself using a hook to coordinate state across two components, you almost always want a `callback` instead. Hooks are interception points; callbacks are orchestration points.

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, the four lifecycle hooks are **interception points placed where each command family has something specific to intercept**. The hook attribute is a global function name; the runtime gives you `{context, node}` plus a small command-specific payload; you can mutate exactly the fields documented for that pattern.

That single picture explains why the same hook name can have different payloads in different commands, why mutation has different effects in different places, and why some commands offer all four hooks while others offer only two.

---

## Suggested progression

After this chapter, the most useful next readings are:

- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md) for the higher-level decision between hooks and callbacks
- [`15-api-command.md`](./15-api-command.md) for the full `api` interception pattern
- [`02-17-input.md`](./02-17-input.md), [`02-18-select.md`](./02-18-select.md), [`02-19-form.md`](./02-19-form.md) for HTML control specifics
- [`19-dom-events.md`](./19-dom-events.md) for the `events="..."` mechanism and the real role of `preventDefault`/`stopPropagation`
- [`23-gaps-unverified.md`](./23-gaps-unverified.md) §4.8 for the consistency boundary acknowledged by the project itself

---

## Summary

Lifecycle hooks in BasisCore Client v2.39.6 are implemented as:

- four CamelCase attribute names (`OnProcessing`, `OnProcessed`, `OnRendering`, `OnRendered`),
- resolved at init time into wrappers that call a globally accessible function by name,
- invoked along three distinct call-site patterns (renderable, HTML control, API), each with its own payload shape and mutation rules,
- awaited individually so that hooks can run async work and block the pipeline meaningfully,
- and intentionally not identical across commands — the payload shape reflects what each command actually has to intercept at that phase.

Treating those five facts as the working model is the version-accurate way to design, debug, and use hooks in BasisCore.
