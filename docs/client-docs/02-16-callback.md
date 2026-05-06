# §2.16 — `callback` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §16 Group & Callback & Exposer Commands](./BasisCore-Complete-Reference-v2.39.6.md#16-group--callback--exposer-commands)

This chapter explains **what the `callback` command actually does in BasisCore Client v2.39.6, how it bridges BasisCore updates to plain JavaScript, how `triggers` and `events` affect execution, and how to use it safely in real client-side projects**.

At a high level, `callback` is the BasisCore command used to **run JavaScript when a source changes or when a configured event/timer fires**.

That is the most important mental model:

> `callback` is a **JavaScript bridge command**.

It does not render UI by itself.
It does not create a new source by itself.
It simply gives your JavaScript code a controlled way to react to BasisCore runtime activity.

Related chapters:

- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-12-cookie.md`](./02-12-cookie.md)
- [`02-15-repeater.md`](./02-15-repeater.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`04-run-modes.md`](./04-run-modes.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`19-dom-events.md`](./19-dom-events.md)
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)

---

## What `callback` is for

Use `callback` when you want BasisCore to notify ordinary JavaScript code that something important happened.

Typical use cases include:

- reacting to a source update,
- syncing BasisCore data with custom DOM code,
- implementing lazy loading or infinite scroll logic,
- handling timers without writing your own interval setup outside the command,
- bridging a BasisCore source into third-party JavaScript,
- running custom diagnostic logging,
- or coordinating multiple sources in one procedural function.

A useful mental model is this:

> `callback` is where declarative BasisCore flow meets imperative JavaScript.

That makes it especially useful in projects where most of the page is declarative, but a few pieces of logic are easier to express procedurally.

---

## What the validated v2.39.6 client source actually shows

The uploaded client source includes a dedicated implementation:

- `src/component/source/CallbackComponent.ts`

It also includes several practical examples under:

- `example/component/source/callback/simple/`
- `example/component/source/callback/event/`
- `example/component/source/callback/timer/`
- `example/component/source/callback/partial-load/`

From those files, the following behaviors are clear and can be documented with confidence.

### 1. `callback` is a command with `Priority.none`

The implementation declares:

```ts
readonly priority: Priority = Priority.none;
```

That means `callback` is not intended to participate as a visual rendering stage such as `print`, `view`, or `schema`.
Instead, it reacts when BasisCore decides to invoke it.

In practical terms:

- it is not a layout command,
- it is not a templating command,
- and it should be thought of as a **listener/bridge command**.

### 2. `callback` allows repeated processing

The constructor sets:

```ts
this.allowMultiProcess = true;
```

That is important.
It confirms the command is expected to fire many times during a page lifetime.

This matches real usage:

- repeated source updates,
- repeated timer ticks,
- repeated scroll events,
- repeated keyup events,
- and repeated websocket/chunk/push updates.

### 3. `method` is resolved dynamically and called as plain JavaScript

The command reads the `method` attribute and resolves it like this:

```ts
const methodName = await this.methodToken.getValueAsync();
const method = eval(methodName);
```

Then it calls the result with:

```ts
Reflect.apply(method, null, [param]);
```

This has several practical consequences.

#### The handler must be globally reachable

Your function should usually be defined in global scope, for example:

```html
<script>
  function onSource(arg) {
    console.log(arg.source);
  }
</script>
```

A local function inside a closed scope is much less reliable here unless that scope deliberately exposes the function name to the global environment.

#### The handler is called synchronously

The command does **not** `await` the handler.
So although you can technically define an `async function`, the command itself does not wait for the returned promise.

That means:

- synchronous logic is the safest pattern,
- promise-based work should be managed explicitly by your own code,
- and asynchronous failures are not handled the same way as synchronous exceptions.

#### Only synchronous handler errors are caught here

The implementation wraps the `Reflect.apply(...)` call in `try/catch`.
That catches errors thrown immediately by the handler.
It does **not** provide full lifecycle management for asynchronous failures that happen later.

### 4. If `method` is omitted, the command logs the source

When no `method` attribute is provided, the implementation falls back to:

```ts
this.context.logger.logSource(arg);
```

That makes `callback` useful as a lightweight debugging probe.

This is an important real behavior, because it means a minimal callback like this is valid:

```html
<basis core="callback" run="atclient" triggers="app.users"></basis>
```

In that case, BasisCore logs the source whenever the callback runs.

### 5. The callback argument includes `context`, `node`, and `source`

`CallbackComponent` creates the argument through `createCallbackArgument<SourceCallbackArgument>({...})`.
The actual type in `src/CallbackArgument.ts` is:

```ts
type SourceCallbackArgument = {
  context: IContext;
  node: Node;
  source?: ISource;
}
```

So your handler receives an object with at least these useful fields:

| field | meaning |
|---|---|
| `arg.context` | current BasisCore context |
| `arg.node` | the `<basis core="callback">` DOM node |
| `arg.source` | the source or event-generated source that caused the run |

This is why `callback` is much more useful than a plain DOM event listener.
It gives your JavaScript direct access to the BasisCore context repository.

### 6. If invoked with a source, the handler runs once for that source

The command logic is:

```ts
if (source) {
  callbackFunction(source);
} else {
  this.triggers.forEach((sourceId) => {
    const source = this.context.tryToGetSource(sourceId);
    if (source) {
      callbackFunction(source);
    }
  });
}
```

This means there are two execution modes.

#### Source-pushed execution

If the command is triggered by a specific source update or by an event-generated source, your handler runs once and receives that source as `arg.source`.

#### Existing-trigger scan

If the command runs without an incoming source object, it loops over the configured `triggers` and calls the handler once for each source currently found in the context.

This is a subtle but important behavior.
It means `callback` can act both as:

- a **reactive listener**, and
- a **current-state scanner** for already available trigger sources.

### 7. `events` support comes from the shared component base

The event behavior is not implemented only inside `CallbackComponent.ts`.
It comes from the inherited base class logic in `src/component/ElementBaseComponent.ts`.

That code reads an `events` attribute and supports the following patterns:

- `document.click`
- `window.scroll`
- `timer.1000`
- `selector.event`, for example `#box.scroll` or `input[type='text'].keyup`

When one of those events occurs, the base class creates a new source and calls `renderAsync(source)`.
For callback commands, that source then becomes `arg.source`.

This makes `callback` especially powerful because it can bridge:

- real BasisCore sources,
- DOM events,
- and timers

through one consistent handler signature.

### 8. Event-generated sources use the event descriptor as the source id

The inherited event code creates the source with:

```ts
const source = new Source(item, x);
```

where `item` is the literal event descriptor such as:

- `document.click`
- `window.scroll`
- `#data-area.scroll`
- `timer.5000`

That means your handler can branch on:

```js
arg.source.id
```

This exact pattern appears in the uploaded `partial-load` example.
It checks whether the incoming source id is:

- `#data-area.scroll`
- or `timer.5000`

and uses that to decide whether more data should be appended.

### 9. Timer events pass the interval handle through `arg.source.rows[0].value`

For timer events, the base class creates the source like this:

```ts
const timerId = setInterval(() => {
  const source = new Source(item, timerId);
  this.renderAsync(source);
}, parseInt(event));
```

Because `Source` wraps non-object values as:

```ts
[{ value: data }]
```

this means the timer handle is available here:

```js
arg.source.rows[0].value
```

That is exactly how the uploaded timer example clears the interval.

### 10. `preventDefault` and `stopPropagation` are supported for event-driven callbacks

The shared base class reads these attributes:

- `preventDefault`
- `stopPropagation`

When set to `true`, they are applied to DOM event objects before the callback is triggered.

This is useful when your callback should not merely observe the event, but also control browser behavior.

### 11. The command uses lowercased source ids internally

The `Source` constructor lowercases the id:

```ts
this._id = id.toLowerCase();
```

That means comparisons against `arg.source.id` should be written carefully and consistently.
In most real projects this simply means using lowercase event descriptors and lowercase source names throughout your logic.

---

## What `callback` is **not**

To use this command correctly, it is important to avoid overloading it conceptually.

In the inspected v2.39.6 client source, `callback` is **not**:

- a UI rendering command,
- a replacement for `OnProcessing`, `OnProcessed`, `OnRendering`, or `OnRendered`,
- a replacement for `schemaCallback` or schema-specific callback mechanisms,
- a data transformation pipeline by itself,
- or a guaranteed async-safe orchestration system.

Its real job is narrower and clearer:

> run a JavaScript function when BasisCore or configured events tell it to.

That clarity is important.
The best `callback` handlers are usually small, explicit, and purposeful.

---

## Verified attribute surface

Based on the uploaded client source and examples, the following attributes are directly relevant.

### Command-specific attributes

| attribute | status | meaning |
|---|---|---|
| `method` | verified | global JavaScript function name to execute |
| `triggers` | verified | source ids to watch |
| `events` | verified through inherited base logic | DOM/timer event descriptors that should cause execution |
| `preventDefault` | verified through inherited base logic | prevents default browser behavior for matching DOM events |
| `stopPropagation` | verified through inherited base logic | stops propagation for matching DOM events |

### Common inherited command attributes

Because `callback` inherits from the common command base, it also participates in broader command behavior such as:

| attribute | status | meaning |
|---|---|---|
| `run` | common | usually `atclient` for client-side use |
| `if` | inherited | conditional execution guard |
| `ignoreNullSource` | inherited | skip execution when no source is supplied |
| `OnRendering` | inherited | hook before the command run |
| `OnRendered` | inherited | hook after the command run |
| `OnProcessing` | inherited | pre-processing hook |
| `OnProcessed` | inherited | post-processing hook |

For `callback`, the most important practical attributes are still `method`, `triggers`, and `events`.

---

## Minimal source-trigger example

This is the simplest and most common pattern.

```html
<basis core="callback"
       run="atclient"
       triggers="local.print"
       method="onSource">
</basis>

<script>
  function onSource(arg) {
    console.log("from callback", arg.source);
  }

  let i = 0;
  setInterval(() => {
    $bc.setSource("local.print", [
      { id: i + 0, name: `row-${i + 0}` },
      { id: i + 1, name: `row-${i + 1}` },
      { id: i + 2, name: `row-${i + 2}` }
    ]);
    i += 3;
  }, 2000);
</script>
```

What happens here:

1. the callback watches `local.print`,
2. `setSource(...)` publishes a new source,
3. BasisCore triggers the callback command,
4. and `onSource(arg)` receives the updated source.

This pattern is ideal for logging, calculations, or triggering non-BasisCore JavaScript behavior.

---

## Minimal debugging example without `method`

Because the command logs the source when `method` is missing, you can use it as a quick diagnostic tool.

```html
<basis core="callback"
       run="atclient"
       triggers="app.users app.orders">
</basis>
```

This is useful when you want to confirm:

- whether a source is being published,
- whether a trigger name is correct,
- and whether a render/update path is actually firing.

In other words, `callback` can temporarily behave like a source monitor.

---

## Event-driven example

The uploaded client examples show that a callback can listen to DOM events as well as source updates.

```html
<basis core="callback"
       run="atclient"
       triggers="local.print"
       events="document.click window.scroll input[type='button'].click input[type='text'].keyup"
       preventDefault="true"
       stopPropagation="true"
       method="onEventOrSource">
</basis>

<input type="button" value="Click Me">
<input type="text" value="Hello">

<script>
  function onEventOrSource(arg) {
    console.log("source id:", arg.source.id);
  }
</script>
```

The important idea here is that the same handler signature can process:

- a real data source,
- a click event,
- a scroll event,
- or a keyup event.

You inspect `arg.source.id` to determine what happened.

---

## Timer example

The timer pattern is particularly useful because it keeps timer-driven behavior inside the BasisCore command model.

```html
<basis core="callback"
       run="atclient"
       events="timer.1000"
       method="timerCallback">
</basis>

<script>
  let count = 5;

  function timerCallback(arg) {
    const timerHandler = arg.source.rows[0].value;
    console.log(`tick from ${arg.source.id}; remaining = ${--count}`);

    if (count <= 0) {
      clearInterval(timerHandler);
    }
  }
</script>
```

This pattern is useful for:

- polling,
- periodic checks,
- delayed UI refreshes,
- and time-based orchestration.

Just remember that timer events are still routed through the callback command as synthetic sources.

---

## Practical infinite-scroll style example

One of the uploaded examples uses `callback` as an orchestration point between:

- incoming chunked data,
- scroll state,
- and timer checks.

A simplified version looks like this:

```html
<basis core="callback"
       run="atclient"
       triggers="user.chunk-base-list"
       events="#data-area.scroll timer.5000"
       method="onSource">
</basis>

<script>
  let mustUpdate = true;
  let newDataCame = false;

  function onSource(arg) {
    const div = document.getElementById("data-area");
    const hasVerticalScrollbar = div.scrollHeight > div.clientHeight;

    if (arg.source.id === "#data-area.scroll" || arg.source.id === "timer.5000") {
      mustUpdate = true;
    } else if (arg.source.id === "user.chunk-base-list") {
      newDataCame = true;
    }

    if (mustUpdate && newDataCame) {
      mustUpdate = !hasVerticalScrollbar;
      newDataCame = false;

      const userList = arg.context.tryToGetSource("user.list");
      const source = arg.context.tryToGetSource("user.chunk-base-list");

      arg.context.setAsSource(
        "user.list",
        source.rows.filter(x => !userList?.rows.includes(x)),
        {
          keyFieldName: "id",
          mergeType: basiscore.MergeType.append
        }
      );
    }
  }
</script>
```

This example shows why `callback` matters.
It gives you one place to combine:

- BasisCore repository access,
- browser event state,
- scrolling conditions,
- and source append logic.

That is precisely the kind of procedural coordination that is hard to express as plain declarative markup.

---

## How to think about `arg.context`

The strongest part of the callback argument is often not `arg.source`, but `arg.context`.

Through `arg.context`, your handler can access the active BasisCore source repository.
That allows patterns such as:

```js
function onSource(arg) {
  const users = arg.context.tryToGetSource("app.users");
  const filters = arg.context.tryToGetSource("app.filters");

  if (!users || !filters) return;

  const filtered = users.rows.filter(x => x.status === filters.rows[0].status);
  arg.context.setAsSource("app.filteredUsers", filtered);
}
```

This is one of the best ways to use `callback`:

> treat it as a small orchestration layer around the source repository.

---

## Best practices

### Keep handlers small

A callback should usually coordinate or route logic, not become a giant application controller.
If the function grows too much, split the logic into smaller ordinary JavaScript functions.

### Prefer lowercase source ids and comparisons

Because source ids are normalized to lowercase, lowercase comparisons are the safest and clearest style.

### Use `arg.source.id` as the first branch condition

If one callback handles multiple triggers or events, branch by source id first.
That makes the function easier to read and debug.

### Use `arg.context.tryToGetSource(...)` defensively

Not every expected source is guaranteed to exist at every moment.
Always code defensively when reading cross-source state.

### Use `callback` for orchestration, not rendering

If the main goal is to render UI, prefer `print`, `list`, `view`, `tree`, or `schema`.
Use `callback` only for the procedural logic around them.

### Be careful with fast events

Scroll, keyup, websocket, chunk, and timer-driven callbacks can fire frequently.
If needed, implement throttling or debouncing in your own JavaScript logic.

### Do not assume async return values are managed by BasisCore

If your handler performs asynchronous work, manage the lifecycle yourself.
The command does not provide a built-in `await` pipeline for the `method` function.

---

## Common mistakes

### Mistake 1: expecting `callback` to render output

`callback` does not render HTML by itself.
If you want visible UI changes, your handler must either:

- update sources used by render commands,
- or manipulate the DOM directly.

### Mistake 2: using a non-global handler function name

Because the implementation uses `eval(methodName)`, the function name should resolve in the current global execution environment.

### Mistake 3: confusing `callback` with lifecycle hooks

A callback command is different from:

- `OnProcessing`
- `OnProcessed`
- `OnRendering`
- `OnRendered`

Those hooks belong to other command executions.
`callback` is its own dedicated bridge command.

### Mistake 4: forgetting that event-driven callbacks produce synthetic sources

A DOM event does not arrive as a raw `Event` object in your handler.
It arrives wrapped inside `arg.source`.
So the first inspection point is usually:

```js
arg.source.id
arg.source.rows
```

### Mistake 5: putting too much business logic in one callback

A giant callback quickly becomes fragile.
Small, explicit, source-focused handlers are easier to maintain.

---

## Debugging tips

When a callback does not fire as expected, check the following.

### 1. Verify `run="atclient"`

In most practical uses, callback logic belongs on the client side.

### 2. Verify the source id in `triggers`

A typo in `triggers` is one of the most common causes of silent failure.

### 3. Temporarily remove `method`

If you omit `method`, the command logs the source through the internal logger.
That is a quick way to verify whether the command is firing at all.

### 4. Log `arg.source.id`

When multiple triggers/events are involved, always log the incoming source id first.

### 5. Inspect the repository through `arg.context`

When the handler depends on multiple sources, inspect them directly with:

```js
arg.context.tryToGetSource("name")
```

### 6. Be careful with rapid-fire events

If the handler fires too often, the issue may be normal behavior rather than a bug.
Scroll and keyup can generate many executions quickly.

---

## When to use `callback` vs other mechanisms

Use `callback` when:

- the logic is procedural,
- the behavior depends on multiple sources or events,
- you need repository access from plain JavaScript,
- or you want a deliberate bridge between declarative BasisCore and imperative code.

Prefer lifecycle attributes such as `OnProcessing` or `OnRendered` when:

- you are customizing one specific command’s execution lifecycle.

Prefer ordinary source/render commands when:

- your goal is mostly data rendering, not procedural orchestration.

---

## Summary

`callback` in BasisCore Client v2.39.6 is a **small but very important bridge command**.
Its job is not to render content, but to connect BasisCore activity to JavaScript.

The verified implementation shows that it:

- resolves a `method` name dynamically,
- falls back to source logging when no method is provided,
- passes `{ context, node, source }` to the handler,
- supports normal source triggers,
- supports event and timer descriptors through inherited base logic,
- and is designed to run many times during the page lifecycle.

If you use it with discipline, the command becomes one of the cleanest ways to add advanced client-side behavior without abandoning the BasisCore source model.

The best final mental model is still this:

> `callback` is BasisCore’s JavaScript bridge.
