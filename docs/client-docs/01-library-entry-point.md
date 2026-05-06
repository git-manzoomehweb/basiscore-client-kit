# §1 — Library Entry Point

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §1-library-entry-point](./BasisCore-Complete-Reference-v2.39.6.md#1-library-entry-point)

This chapter explains **how BasisCore enters the page, how it bootstraps in the browser, what it exposes on `window`, what auto-render actually does, and which startup patterns you should use in real projects**.

In very compact form:

- `basiscore-2.39.6.min.js` exposes a **global API** named `$bc`.
- That API can render either the whole document or selected DOM fragments.
- If `host.autoRender !== false`, the library automatically runs after `window.load`.
- If you need more control, you can create an isolated instance with `$bc.new()` and render only the fragments you explicitly choose.

---

## Why this chapter matters

Almost every practical BasisCore usage starts here. If the entry-point model is not clear, later topics such as [`03-binding-syntax.md`](./03-binding-syntax.md), [`06-host-configuration.md`](./06-host-configuration.md), [`09-context-source-api.md`](./09-context-source-api.md), and most of the core commands in chapter 2 will appear inconsistent or “magical”, while in reality they are simply following the bootstrap rules described here.

This chapter answers questions such as:

- What exactly is `$bc`?
- When does the library run automatically?
- When should auto-render be disabled?
- What is the difference between `$bc.run()` and `$bc.new().addFragment(...).run()`?
- How do you inject data after rendering?
- How do you work with multiple instances on the same page?

---

## A simple mental model

For day-to-day work, it helps to think about BasisCore like this:

1. **Host configuration** is read.
2. The library attaches itself to `window.$bc`.
3. On `window.load`, if auto-render is enabled, BasisCore scans and processes the document.
4. During this pass, commands, bindings, sources, and elements with `bc-*` attributes are activated.
5. From that point onward, you can push new state through `setSource()` and update the UI.

So `$bc` is not just a render function. It is **the public entry to the client-side lifecycle of the library**.

---

## The global object: `$bc`

After the library is loaded, you get a single global object:

```javascript
window.$bc
// and effectively:
globalThis.$bc
```

This object is the public entry point for BasisCore in the browser.

### Main methods and properties

| Member | Type | Purpose |
|---|---|---|
| `$bc.run()` | method | Run the global/default instance |
| `$bc.new()` | method | Create a new wrapper/instance |
| `$bc.addFragment(el \| selector)` | method | Add a fragment to be rendered |
| `$bc.setOptions(hostOptions)` | method | Apply host options before `run()` |
| `$bc.setSource(name, data, opts)` | method | Inject or update a source |
| `$bc.global` | property | The default wrapper |
| `$bc.all` | property | All created wrappers |
| `$bc.util` | property | Utility namespace |
| `$bc.GetCommandList()` | method | List created commands |
| `$bc.GetCommandListByCore(core)` | method | List commands by core type |
| `$bc.GetComponentList()` | method | List created components |

> For the utility namespace, see [`08-bc-util-namespace.md`](./08-bc-util-namespace.md).

---

## The bootstrap contract

The standard bootstrap pattern is:

```html
<script>
  const host = {
    /* settings + sources + repositories + push + ... */
  };
</script>
<script src=".../basiscore-2.39.6.min.js"></script>
```

### Critical rule

The global `host` object must be defined **before the library file is loaded**.

Why does that matter?

Because BasisCore reads its initial configuration from `host` during bootstrap and merges that object with its own defaults. If `host` is defined after the script has already loaded, your expectations about `autoRender`, `settings`, `sources`, connections, and startup behavior will often not match the actual runtime.

### Correct order

```html
<script>
  const host = {
    autoRender: true,
    settings: {
      'connection.web.local': window.location.origin
    }
  };
</script>
<script src="/assets/basiscore-2.39.6.min.js"></script>
```

### Incorrect order

```html
<script src="/assets/basiscore-2.39.6.min.js"></script>
<script>
  const host = {
    autoRender: false
  };
</script>
```

In the second example, the library has already bootstrapped before it ever sees `host`.

---

## What auto-render actually does

By default, BasisCore listens to `window.load`. If no manual run has already happened and `autoRender !== false`, the library runs the global instance and renders the entire `document.documentElement` as the root.

### Practical result

If you simply include the script and write bindings in the page, BasisCore will process them after the page finishes loading.

```html
<body>
  Time is [##cms.cms.time2##]
</body>
```

That is the **zero-configuration startup model**.

### When auto-render is a good fit

Use auto-render when:

- the whole page is under BasisCore control,
- the page is small or straightforward,
- you want a minimal setup,
- or you already have rendered HTML and mainly want binding activation.

### When you should disable auto-render

Disable it when:

- the page is large and only a portion should be managed by BasisCore,
- BasisCore is embedded inside a larger shell, SPA, dashboard, or micro-frontend,
- you need to prepare custom options before rendering,
- or you want explicit control over lifecycle timing.

---

## Global instance vs isolated instances

### Option 1 — Use the global/default instance

The simplest possible usage is:

```javascript
$bc.run();
```

Or, if auto-render is enabled, the library may do that for you automatically.

In this mode, you are using the default wrapper stored in `$bc.global`.

### Option 2 — Create an isolated instance

```javascript
const bc = $bc
  .new()
  .addFragment('#my-zone')
  .run();
```

This becomes important when you need:

- multiple independent render zones,
- different options per zone,
- or explicit control over which DOM subtree is processed.

### The important distinction

`$bc.run()` operates on the **global wrapper**.

`$bc.new()` creates a new wrapper, and that wrapper is also tracked in `$bc.all`.

This means that multi-instance usage is a first-class pattern, not a workaround.

---

## What `addFragment()` does

`addFragment()` tells BasisCore **which element or DOM fragment should become the root of processing**.

Two common forms are:

```javascript
$bc.addFragment('#container')
$bc.addFragment(document.getElementById('container'))
```

### Important behavior notes

- If the selector does not match any element, you should expect a warning or a no-op depending on context.
- If you try to add fragments after the instance has already been built and run, you should not expect that wrapper to behave like a fresh one.
- If no fragment is added to a new wrapper, BasisCore will effectively fall back to `document.documentElement` as the root.

### Practical implication

If BasisCore should manage only a small widget or one section of a larger page, `addFragment()` is the clean starting point.

---

## When to call `setOptions()`

Call it **before** `run()`.

```javascript
const bc = $bc
  .new()
  .addFragment('#my-zone')
  .setOptions({
    settings: {
      'default.binding.regex': /\{([^\}]*)\}/
    }
  })
  .run();
```

If you try to change core options after an instance has already been built and executed, do not assume the whole internal bootstrap process will restart. The safe pattern is:

1. create or select the wrapper,
2. add fragments,
3. apply options,
4. then call `run()`.

> For deeper configuration details, see [`06-host-configuration.md`](./06-host-configuration.md).

---

## The role of `setSource()` in the lifecycle

After an instance is running, `setSource()` is usually the most important runtime API you will use.

```javascript
$bc.setSource('data.time', {
  hh: 10,
  mm: 35,
  ss: 12
});
```

Or, when working with an isolated instance:

```javascript
const bc = $bc.new().addFragment('#clock').run();

bc.setSource('data.time', {
  hh: 10,
  mm: 35,
  ss: 12
});
```

### Typical use cases

Use `setSource()` when you need to:

- push new data from JavaScript into the UI,
- refresh views, print commands, and dependent bindings,
- trigger callbacks that react to source updates,
- connect external events to internal BasisCore state.

### Important note

If the global instance has not yet run, `$bc.setSource(...)` may still cause the library to initialize the required path internally. However, for real projects, the better engineering pattern is to keep lifecycle explicit: **run first, then set sources**.

> For more on sources and context, see [`07-builtin-sources.md`](./07-builtin-sources.md), [`09-context-source-api.md`](./09-context-source-api.md), and [`10-merge-strategies.md`](./10-merge-strategies.md).

---

## Anatomy of `host`

At the entry point, you will usually see an object like this:

```javascript
const host = {
  debug: false,
  autoRender: true,
  serviceWorker: false,
  dbLibPath: '/alasql.min.js',
  settings: {
    'connection.web.local': window.location.origin,
    'default.source.verb': 'POST'
  },
  sources: {
    // optional bootstrap data
  },
  repositories: {
    // optional repositories
  },
  push: {
    // optional push settings
  }
};
```

### What this object usually defines

- whether rendering is automatic,
- how binding regex patterns behave,
- where web / websocket / REST connections point,
- which initial sources exist,
- whether service worker or push features are enabled.

In other words, `host` is the **bootstrap contract between your application and the BasisCore runtime**.

---

## Practical examples

### Example 1 — Zero-config: the simplest possible startup

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8" />
  <script src="/basiscore-2.39.6.min.js"></script>
  <title>Zero Config</title>
</head>
<body>
  Time is [##cms.cms.time2##]
</body>
</html>
```

### What this example shows

- No custom `host` object is provided.
- Default auto-render remains active.
- BasisCore scans the full page.
- The built-in `cms.cms` source is available.
- The binding is resolved automatically.

This is a very good smoke test when you only want to confirm that the library is alive and processing the page.

---

### Example 2 — Bootstrap with `host`

```html
<script>
  const host = {
    debug: false,
    autoRender: true,
    settings: {
      'connection.web.local': window.location.origin,
      'default.source.verb': 'POST'
    }
  };
</script>
<script src="/basiscore-2.39.6.min.js"></script>
```

### What this example shows

- Settings are prepared in advance.
- The library bootstraps against an explicit contract.
- In real projects, you will almost always have a `host`, even if it is small.

---

### Example 3 — Disable auto-render and control rendering manually

```html
<div id="my-container">
  Current time: [##data.time.hh|(00)##]:[##data.time.mm|(00)##]:[##data.time.ss|(00)##]
</div>

<script>
  const host = {
    autoRender: false
  };
</script>
<script src="/basiscore-2.39.6.min.js"></script>
<script>
  const bc = $bc
    .new()
    .addFragment('#my-container')
    .run();

  function setTimeSource() {
    const now = new Date();
    bc.setSource('data.time', {
      hh: now.getHours(),
      mm: now.getMinutes(),
      ss: now.getSeconds()
    });
  }

  setTimeSource();
  setInterval(setTimeSource, 1000);
</script>
```

### What this example shows

- Nothing is processed until you explicitly call `run()`.
- Only the target fragment becomes active.
- Data is injected from external JavaScript.
- This pattern is excellent for widgets, embedded zones, and integration inside larger shells.

---

### Example 4 — Two isolated fragments with different binding syntax

```html
<div id="section-1">
  Local time: [##data.time.hh|(00)##]:[##data.time.mm|(00)##]:[##data.time.ss|(00)##]
</div>

<div class="section-2">
  UTC time: {data.time.hh|(00)}:{data.time.mm|(00)}:{data.time.ss|(00)}
</div>

<script>
  const localClock = $bc
    .new()
    .addFragment('#section-1')
    .run();

  const utcClock = $bc
    .new()
    .addFragment('.section-2')
    .setOptions({
      settings: {
        'default.binding.regex': /\{([^\}]*)\}/
      }
    })
    .run();

  setInterval(() => {
    const d = new Date();
    localClock.setSource('data.time', {
      hh: d.getHours(),
      mm: d.getMinutes(),
      ss: d.getSeconds()
    });
  }, 1000);

  setInterval(() => {
    const d = new Date();
    utcClock.setSource('data.time', {
      hh: d.getUTCHours(),
      mm: d.getUTCMinutes(),
      ss: d.getUTCSeconds()
    });
  }, 1000);
</script>
```

### What this example shows

- Each instance can have its own configuration.
- Each instance can receive its own source updates on its own schedule.
- BasisCore does not have to behave as one monolithic global renderer; it can operate as multiple coordinated wrappers.

---

### Example 5 — Inject initial data through `host.sources`

```html
<div>
  First user: [##inlineSource.users.name##]
</div>

<script>
  const host = {
    sources: {
      'inlineSource.users': {
        data: [
          { id: 1, name: 'Ali' }
        ],
        options: {
          keyFieldName: 'id'
        }
      }
    }
  };
</script>
<script src="/basiscore-2.39.6.min.js"></script>
```

### What this example shows

- You can provide bootstrap-time source data before rendering starts.
- This is useful when some data is already available on page load.
- Later, you can still update the same source with `setSource()`.

> For more on sources, see chapter 2 and especially [`02-09-inlinesource.md`](./02-09-inlinesource.md).

---

## Recommended pattern for real projects

In production-oriented work, this sequence is usually the safest and clearest:

1. Define `host` explicitly and early.
2. If BasisCore does not own the whole page, set `autoRender: false`.
3. Create isolated instances with `$bc.new()`.
4. Select only the fragments that should be managed with `addFragment()`.
5. Apply `setOptions()` before `run()` when needed.
6. After `run()`, feed runtime data through `setSource()`.

This pattern makes the page:

- more predictable,
- easier to debug,
- easier to scale,
- and easier to reason about when multiple zones and sources are involved.

---

## Debugging and inspection from the entry point

At bootstrap time, these tools are especially useful:

### 1. List created commands

```javascript
$bc.GetCommandList()
```

This is the first place to look when you want to confirm which commands were built during rendering.

### 2. Filter commands by core type

```javascript
$bc.GetCommandListByCore('print')
$bc.GetCommandListByCore('api')
$bc.GetCommandListByCore('schema')
```

This is very useful when debugging only one subsystem.

### 3. Inspect active components

```javascript
$bc.GetComponentList()
```

If both commands and HTML bindings are involved, this gives you a wider view of what the runtime has actually created.

### 4. Count active instances

```javascript
$bc.all.length
```

If you accidentally create duplicate wrappers, or if a SPA mount/unmount flow is not clean, this number can reveal the problem quickly.

---

## Common mistakes and misunderstandings

### Mistake 1 — Defining `host` too late

If `host` is declared after the library script loads, much of the bootstrap behavior will not reflect your intended configuration.

### Mistake 2 — Forgetting to call `run()` when `autoRender` is disabled

```javascript
const host = { autoRender: false };
```

In this case, nothing will be processed unless you manually call `run()`.

### Mistake 3 — Trying to add fragments after the instance is already built

Once an instance has been created and run, treat it as already initialized. If you need a new fragment scope, create a new wrapper.

### Mistake 4 — Using the global instance for unrelated zones

This is acceptable in small pages, but for larger applications it becomes harder to manage, reason about, and debug.

### Mistake 5 — Leaving lifecycle ambiguous

If it is unclear when `run()` happened, when `setSource()` was called, and which fragment belongs to which instance, debugging becomes unnecessarily difficult.

---

## Global approach vs modular approach

### Global approach

```javascript
$bc.run();
$bc.setSource('page.data', data);
```

**Advantages:**

- fast to start,
- simple mental model,
- good for small pages and proof-of-concept work.

**Disadvantages:**

- harder to control in large pages,
- less explicit scoping,
- harder to debug when multiple regions behave differently.

### Modular / fragment-based approach

```javascript
const ordersBC = $bc.new().addFragment('#orders').run();
const usersBC  = $bc.new().addFragment('#users').run();
```

**Advantages:**

- clearer scoping,
- better separation of concerns,
- more suitable for dashboards, widgets, and micro-frontends.

**Disadvantages:**

- instance management becomes part of your architecture,
- and careless usage can clutter `$bc.all`.

---

## Short FAQ

### Do I always need a `host` object?

No. For quick experiments and smoke tests, zero-config may be enough. In real applications, however, having an explicit `host` is almost always better.

### Do I always need to call `$bc.run()`?

Not always. If auto-render is enabled, the library may run automatically. But when lifecycle clarity matters, explicit startup is usually the better choice.

### Can I render only one part of the page?

Yes. That is one of the most important uses of `$bc.new().addFragment(...).run()`.

### Can I inject data after render?

Yes. That is one of the standard usage patterns of `setSource()`.

### Are multiple simultaneous instances supported?

Yes. The library clearly supports that model.

---

## How this chapter connects to the next chapters

Once the entry point is clear, the most natural next steps are:

- [`03-binding-syntax.md`](./03-binding-syntax.md) — to understand how bindings resolve after bootstrap
- [`04-run-modes.md`](./04-run-modes.md) — to understand `atclient` and related execution modes
- [`05-bc-attributes.md`](./05-bc-attributes.md) — to understand source-aware `bc-*` HTML attributes
- [`06-host-configuration.md`](./06-host-configuration.md) — to fully understand the `host` object
- [`07-builtin-sources.md`](./07-builtin-sources.md) — to understand built-in sources such as `cms.query`, `cms.cookie`, and `cms.cms`
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md) — to understand `$bc.util`
- [`09-context-source-api.md`](./09-context-source-api.md) — to understand the internal source/context layer

---

## Summary

The library entry point is not just an introduction. It defines the **startup contract of BasisCore in the browser**.

If you remember the following rules, most real-world scenarios will remain understandable:

- define `host` before the library loads,
- know whether auto-render is on or off,
- prefer isolated instances for complex pages,
- apply `setOptions()` before `run()`,
- inject runtime data with `setSource()` after bootstrap,
- and use `GetCommandList()` / `GetComponentList()` during debugging.

These are the foundational client-side skills for working with BasisCore, and almost every later topic depends on them.

---

## Status of this file

This file is no longer a stub. It is now a usable instructional chapter intended for human readers, especially developers at an intermediate to advanced level who are comfortable with JavaScript and need a clear mental model of BasisCore startup behavior.
