# §16 — Group, Callback & Exposer

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §16 Group & Callback & Exposer Commands](./BasisCore-Complete-Reference-v2.39.6.md#16-group-callback-exposer-commands)

This chapter explains three small but strategically important BasisCore building blocks:

- **`group`** for creating a scoped execution context,
- **`callback`** for bridging BasisCore events and source updates into JavaScript,
- **`exposer`** for exposing a component-facing handle into the global runtime.

These features are not primarily about rendering UI.
They are about **composition, orchestration, isolation, and integration**.
When a BasisCore project becomes larger, these primitives often determine whether the codebase stays maintainable.

This chapter is especially useful if you want to:

- isolate part of a page from the outer source graph,
- override settings for a subsection without touching the whole host,
- react to BasisCore changes in plain JavaScript,
- listen to timers, DOM events, and source updates through one mechanism,
- expose a custom component or helper to external scripts,
- or understand where lifecycle hooks fit relative to standalone callback commands.

This chapter connects closely to:

- [`02-14-group.md`](./02-14-group.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`02-21-component.md`](./02-21-component.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`04-run-modes.md`](./04-run-modes.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`11-component-priority.md`](./11-component-priority.md)
- [`14-call-command.md`](./14-call-command.md)
- [`15-api-command.md`](./15-api-command.md)
- [`17-data-bc-inventory.md`](./17-data-bc-inventory.md)

---

## Why these three belong together

At first glance, these commands seem unrelated.
One creates scope, one calls JavaScript, and one exposes a runtime handle.
In practice, they solve neighboring problems:

| primitive | main job | visual output | typical role |
|---|---|---:|---|
| `group` | create a nested context and process children inside it | indirect | local composition and isolation |
| `callback` | run JavaScript when a source or event fires | none | integration and orchestration |
| `component.basiscore.exposer` | expose a helper object globally and optionally invoke a global method | none | external access to a component-oriented helper |

A good mental model is:

> **`group` changes where code runs.**  
> **`callback` changes when JavaScript runs.**  
> **`exposer` changes who can access a runtime object.**

---

## Verified implementation sources in v2.39.6

The uploaded client source contains these directly relevant files:

```text
src/component/collection/GroupComponent.ts
src/component/source/CallbackComponent.ts
src/component/user-define-component/component/ExposerComponent.ts
src/component/user-define-component/UserDefineComponent.ts
src/component/ElementBaseComponent.ts
src/context/LocalRootContext.ts
src/context/Context.ts
```

And the examples folder contains useful usage references such as:

```text
example/component/collection/group/simple/index.html
example/component/collection/group/scope/index.html
example/component/collection/group/custom-options/simple/index.html
example/component/source/callback/event/index.html
example/component/source/callback/timer/index.html
example/component/source/callback/partial-load/index.html
example/component/user-component/builtin-component/exposer/index.html
example/bc/rendering-event/index.html
```

This chapter is based on those implementation files and examples.
Where the reverse-engineered reference suggests a broader behavior than the uploaded TypeScript source proves directly, that distinction is called out explicitly.

---

# Part 1 — `group`

## What `group` really is

At the markup level, `group` looks deceptively simple:

```html
<basis core="group" run="atclient">
  <!-- child nodes -->
</basis>
```

Under the hood, the validated client source shows that `group` is a **scoped component collection runner**.
It does not merely act like a visual wrapper.
It creates a **child dependency container**, resolves a **local root context**, and processes its child nodes inside that new scope.

That makes `group` the right primitive when you want to:

- keep child sources local to a subsection,
- override host settings only inside one subtree,
- create nested application fragments,
- reuse the same source names in different areas safely,
- or structure a large page into predictable local islands.

---

## Verified `group` runtime behavior

The uploaded `GroupComponent.ts` shows this execution pattern:

1. collect the original child nodes,
2. restore them when needed,
3. create a child DI container,
4. register references to the parent context and parent container,
5. read the `options` attribute,
6. if `options` exists, evaluate it and deep-merge it with the current option set,
7. resolve a `LocalRootContext`,
8. register that local context as `context`,
9. build a new `ComponentCollection`,
10. process the child nodes inside that new scoped context.

The important architectural consequence is this:

> **Children inside a `group` do not run in the exact same context object as the outer page.**
> They run in a nested context that can still fall back to the parent when needed.

That fallback behavior is implemented in `LocalRootContext`:

- local lookup is attempted first,
- if the source is not found locally, lookup falls back to the owner context.

So `group` gives you **shadowing**, not total isolation.
That is usually exactly what you want.

---

## The simplest useful pattern

```html
<basis core="group" run="atclient">
  <basis core="print" datamembername="local.products" run="atclient">
    <face>
      <div>@name@</div>
    </face>
  </basis>
</basis>

<script>
$bc.setSource("local.products", [
  { id: 1, name: "Item A" },
  { id: 2, name: "Item B" }
]);
</script>
```

This works well when the local source name is already unique.
But the real value appears when multiple regions use the **same local source ids** without colliding.

---

## Nested scope and source shadowing

The project examples show a useful nested pattern with `local.name`.
A simplified version is:

```html
<basis core="group" run="atclient">
  <basis core="print" datamembername="local.name" run="atclient">
    <face>
      <div>Outer: @value@</div>
    </face>
  </basis>

  <basis core="group" run="atclient">
    <basis core="print" datamembername="local.name" run="atclient">
      <face>
        <div>Inner: @value@</div>
      </face>
    </basis>

    <form bc-triggers="submit" name="local.name">
      <input type="text" name="value" value="[##local.name.value##]" bc-triggers="change" />
      <input type="submit" />
    </form>
  </basis>
</basis>
```

The mental model here is:

- the outer group can have one meaning for `local.name`,
- the inner group can define another meaning for `local.name`,
- children inside the inner group see the inner version first,
- and when a source does not exist locally, the parent context is still available.

This is one of the cleanest BasisCore patterns for large pages.
Instead of inventing long global source names for everything, you can use **small local names with clear scope**.

---

## `options` and local host overrides

One of the strongest `group` features is the `options` attribute:

```html
<basis core="group" run="atclient" options="groupOptions">
  ...
</basis>
```

In the validated source, `options` is:

1. read as an attribute value,
2. evaluated with `eval(...)`,
3. merged with the current option set through `lodash.defaultsdeep`,
4. then used to build the local root context.

That means a group can locally override things such as:

- binding regex settings,
- debug mode,
- default settings,
- local sources,
- connection-related values,
- or other host-style options recognized by the runtime.

### Example: local binding syntax override

The uploaded example set demonstrates a pattern like this:

```html
<script>
const groupOptions = {
  debug: true,
  settings: {
    "default.binding.regex": /\{([^\{\}]*)\}/,
  },
  sources: {
    "app.user": [{ id: 1, name: "User #1" }]
  }
};
</script>

<basis core="group" run="atclient" options="groupOptions">
  user => {app.user.name|(no user)}
</basis>
```

This is a powerful technique, but use it carefully.
If your team is not disciplined, different sections of the same page can start speaking different “dialects” of BasisCore markup.

A good rule is:

> Use local option overrides only when they solve a real modularity problem.
> Do not use them just because you can.

---

## A practical `group` pattern for local transport rules

Because `group` creates a nested host-style context, it is a natural place for local request settings.
For example:

```html
<script>
const reportGroupOptions = {
  settings: {
    "default.call.verb": "GET"
  }
};
</script>

<basis core="group" run="atclient" options="reportGroupOptions">
  <basis core="call" run="atclient" file="report.html"></basis>
</basis>
```

The real benefit is not that this saves a few attributes.
The benefit is that the **subtree becomes a self-contained behavioral module**.

---

## Re-run and disposal behavior

The implementation also shows that `group` is not a one-time wrapper.
On re-run:

- the old local context is disposed,
- a fresh child container is created,
- a fresh component collection is processed.

On hide or disposal:

- the local context is disposed,
- tracked component collections are disposed,
- DI instances are cleared.

This is good for correctness, but it means you should not assume child state will survive a re-run unless that state lives in sources or in your own persistent storage.

### Practical implication

Avoid putting hidden, fragile, one-time side effects inside a `group` subtree unless you understand when that subtree may re-run.

---

## When to use `group`

Use `group` when:

- a subsection needs its own local source namespace,
- nested widgets should not accidentally overwrite outer sources,
- a reusable block needs local settings,
- you want to compose a page from independent BasisCore islands,
- or your bindings and transport defaults should differ inside one part of the tree.

Do **not** use `group` as a meaningless wrapper around every block.
If you do not need scoping or local options, a plain HTML wrapper is simpler.

---

# Part 2 — `callback`

## What `callback` really is

At the markup level:

```html
<basis core="callback"
       run="atclient"
       method="onSourceChange"
       triggers="products filters">
</basis>
```

The validated `CallbackComponent.ts` shows that `callback` is a **JavaScript bridge component with no UI output**.
Its job is to react when BasisCore decides it should run, then invoke a global JavaScript function with a structured callback argument.

That makes it ideal when you want to:

- coordinate multiple sources,
- react to source updates without rendering HTML,
- bridge BasisCore to custom JavaScript logic,
- listen to synthetic timer or DOM-event sources,
- or perform orchestration work that does not belong inside a display command.

---

## Verified `callback` runtime behavior

The uploaded source proves the following:

- `CallbackComponent` extends `CommandComponent`.
- It sets `allowMultiProcess = true`.
- Its priority is `Priority.none`.
- It reads the `method` attribute as a token.
- If `method` exists, it resolves the method name with `eval(...)`.
- It creates a `SourceCallbackArgument` and invokes the function with that single argument.
- If `method` is missing, it falls back to internal source logging.
- If a source is passed to `runAsync(source)`, it runs only for that source.
- If no source is passed, it iterates the configured trigger sources and invokes the callback for each existing one.

So the safest mental model is:

> **`callback` is a non-visual component that turns source or event activity into a JavaScript function call.**

---

## The callback argument shape

The validated callback argument type is:

```ts
{
  context: IContext;
  node: Node;
  source?: ISource;
}
```

In normal usage, your handler receives something like:

```js
function onSourceChange(arg) {
  console.log(arg.context);
  console.log(arg.node);
  console.log(arg.source);
}
```

That is important because the callback receives **more than raw data**.
It receives the current runtime context, so it can inspect or publish sources directly.

---

## Basic source-triggered callback

```html
<basis core="callback"
       run="atclient"
       method="onProductsUpdate"
       triggers="products filters">
</basis>

<script>
function onProductsUpdate(arg) {
  const source = arg.source;
  console.log("Changed source:", source.id, source.rows);
}
</script>
```

Use this when you want JavaScript to respond to source changes without producing DOM output.

---

## `events` support comes from the shared base class

A very important detail is that `callback` is not limited to `triggers`.
Because it inherits from `ElementBaseComponent`, it also supports the generic `events` mechanism.

The validated implementation supports event tokens like:

- `document.click`
- `window.scroll`
- `timer.1000`
- `selector.eventName`, such as `input[type='text'].keyup`

When one of these fires, the runtime creates a synthetic source whose id is the event token itself.

Examples:

- `document.click`
- `window.scroll`
- `timer.5000`
- `#saveBtn.click`

The event object or timer id becomes the source payload.
For primitive values, BasisCore wraps them as:

```js
[{ value: ... }]
```

That is why timer examples access `arg.source.rows[0].value`.

---

## Timer example

This pattern is directly aligned with the uploaded example set:

```html
<basis core="callback"
       run="atclient"
       events="timer.1000"
       method="timerCallback">
</basis>

<script>
let count = 5;

function timerCallback(arg) {
  const timerId = arg.source.rows[0].value;
  console.log("tick", arg.source.id);

  count -= 1;
  if (count <= 0) {
    clearInterval(timerId);
  }
}
</script>
```

This is a clean BasisCore-native way to schedule recurring work without wiring your own timer bootstrap separately.

---

## DOM event example

```html
<basis core="callback"
       run="atclient"
       method="onUiEvent"
       events="document.click window.scroll input[type='text'].keyup"
       preventDefault="true"
       stopPropagation="true">
</basis>

<script>
function onUiEvent(arg) {
  console.log("Event source id:", arg.source.id);
  console.log("Event payload:", arg.source.rows[0].value);
}
</script>
```

The important detail is that `preventDefault` and `stopPropagation` are handled by the shared base class before the callback is triggered.

So `callback` can act as a lightweight event gateway.

---

## A realistic orchestration pattern

One of the project examples uses `callback` to combine timer-based checks, scroll events, and incoming chunk data.
That pattern is more representative of production work than a trivial console log.

A simplified version:

```html
<basis core="callback"
       run="atclient"
       method="onChunkState"
       triggers="user.chunk-base-list"
       events="#data-area.scroll timer.5000">
</basis>

<script>
function onChunkState(arg) {
  const list = arg.context.tryToGetSource("user.list");
  const incoming = arg.context.tryToGetSource("user.chunk-base-list");

  if (!incoming) return;

  arg.context.setAsSource(
    "user.list",
    incoming.rows,
    {
      keyFieldName: "id",
      mergeType: basiscore.MergeType.append
    }
  );
}
</script>
```

This is a strong use case for `callback`:

- it is not UI rendering,
- it is not a single-source transformation,
- and it is easier to reason about as an orchestration hook than as inline script inside a face.

---

## Error handling behavior

The validated source shows that method execution is wrapped in `try/catch`.
When the invoked function throws:

- BasisCore logs an error through the runtime logger,
- and the return value records the exception.

That means `callback` failures are visible, but they are not silently swallowed.
You should still keep handlers small and predictable.

A good practice is:

```js
function onSourceChange(arg) {
  try {
    // small, explicit logic
  } catch (err) {
    console.error("onSourceChange failed", err);
  }
}
```

---

## When to use `callback`

Use `callback` when:

- you need non-visual orchestration,
- multiple triggers must be combined,
- you want BasisCore-aware access to `context` inside a JS handler,
- you want timer or event work to live inside the BasisCore page definition,
- or you want a clean place for custom state coordination.

Do **not** use `callback` for every small UI effect.
If a behavior clearly belongs to `OnRendering`, `OnRendered`, `OnProcessing`, or `OnProcessed` on a specific component, those local hooks are often a better fit.

---

# Part 3 — Exposer

## The safest verified interpretation

The reverse-engineered reference describes an **exposer pattern** with `Component` and `Method` attributes that can expose a runtime object globally.

In the uploaded TypeScript source, the directly validated implementation is more specific:

- it exists as **`ExposerComponent.ts`**,
- it is used through the built-in user-defined component path,
- and the concrete markup example is:

```html
<basis core="component.basiscore.exposer"
       run="atclient"
       component="global_variable_component"
       method="runInLoad">
</basis>
```

So the most accurate statement we can make from the uploaded source is:

> **The verified v2.39.6 client source includes a built-in exposer component under the `component.*` mechanism.**

That is the behavior this chapter documents with full confidence.

---

## Verified Exposer behavior in the uploaded source

`ExposerComponent.ts` does two things:

### During initialization

It reads the `Component` attribute.
If present, it stores the exposer object globally by calling:

```ts
this.owner.storeAsGlobal(this, component)
```

That delegates to `$bc.util.storeAsGlobal(...)`, which eventually writes to `window[name]`.

### During run

It reads the `Method` attribute.
If present, it resolves the function with `eval(...)` and invokes it as:

```ts
Reflect.apply(callBack, null, [this, source])
```

So the global callback receives:

1. the exposer instance,
2. the current source or trigger payload passed into the component run.

---

## Minimal example

This mirrors the uploaded example:

```html
<basis core="component.basiscore.exposer"
       run="atclient"
       component="global_variable_component"
       method="runInLoad">
</basis>

<script>
function runInLoad(component, source) {
  console.log(component);
  console.log(source);
  console.log(global_variable_component);
}
</script>
```

The two practical outcomes are:

- `window.global_variable_component` becomes available,
- `runInLoad(...)` is invoked by the component runtime.

---

## What is exposed exactly?

This is where precision matters.

In the uploaded TypeScript source, the object stored globally is the **ExposerComponent helper instance itself**.
It is **not directly shown** as “the full original command component instance” in the validated source.

So for this docs set, the safest guidance is:

- treat the exposed object as a **runtime bridge/helper**,
- use it as an integration point,
- and do not rely on undocumented internal fields unless you have tested your exact build.

If your local build exposes more than this, consider that a build-specific behavior rather than a guaranteed cross-project contract.

---

## Where Exposer is useful

Exposer is helpful when:

- a custom component must be reachable from external JavaScript,
- you need a global handle during debugging,
- non-BasisCore scripts need a stable point of integration,
- or you want a component-centric startup callback without manually wiring everything after `$bc.run()`.

It is less useful for ordinary pages that can already use `callback`, lifecycle hooks, or direct source updates.

---

## Relationship to `component.*`

Exposer only makes full sense when you understand the `component.*` family from [`02-21-component.md`](./02-21-component.md).
The chain is roughly:

1. a `core` beginning with `component.` is routed into the user-defined component subsystem,
2. the component manager is loaded,
3. that manager may expose methods such as `initializeAsync()` and `runAsync(source)`,
4. the exposer helper provides a bridge from that component world to plain global JavaScript.

So exposer is best thought of as a **custom-component integration utility**, not as a universal page command.

---

# Part 4 — Lifecycle hook attributes

The original stub for this chapter included lifecycle hooks together with group, callback, and exposer.
That grouping is useful because developers often need to decide:

- should I add a separate `callback` component,
- or should I attach a hook directly to the component I already have?

The validated `ElementBaseComponent.ts` proves that the following hook attributes are supported in the shared element base:

- `OnRendering`
- `OnRendered`
- `OnProcessing`
- `OnProcessed`

However, **their concrete meaning depends on the command that uses them**.

---

## Hook semantics at a glance

| hook | general timing | common use |
|---|---|---|
| `OnRendering` | before the component runs or renders | cancel or gate execution |
| `OnRendered` | after the component completes and returns a result | post-render UI work |
| `OnProcessing` | before data processing in commands that support it | pre-process request or source input |
| `OnProcessed` | after data processing in commands that support it | transform output or observe completion |

### Important nuance

These hooks are **not identical across all commands**.
For example:

- in `api`, `OnProcessing` can inject a response and `OnProcessed` can replace the default parsed result pipeline,
- in HTML input-like components, `OnProcessed` may run after a value is converted into a source update,
- in render commands, `OnRendering` and `OnRendered` are the more natural pair.

So this chapter documents the shared model, while the command-specific chapters document the exact semantics.

---

## `OnRendering`

The shared implementation builds a callback argument like:

```js
{
  context,
  node,
  prevent: false,
  source
}
```

If your hook sets `prevent = true`, the component does not continue its normal execution path.

Example:

```html
<basis core="call"
       run="atclient"
       file="report.html"
       OnRendering="beforeCall">
</basis>

<script>
async function beforeCall(arg) {
  if (!window.canLoadReport) {
    arg.prevent = true;
  }
}
</script>
```

This is better than a standalone `callback` when the logic is specifically about whether that one component should run.

---

## `OnRendered`

When a component completes successfully and returns a non-null result, `OnRendered` can observe the outcome.

The shared callback argument is shaped like:

```js
{
  context,
  node,
  result,
  source
}
```

Example:

```html
<basis core="print"
       run="atclient"
       datamembername="products"
       OnRendered="afterPrint">
  <face>
    <div>@name@</div>
  </face>
</basis>

<script>
function afterPrint(arg) {
  console.log("Rendered with source:", arg.source?.id);
}
</script>
```

Use this when the behavior belongs to the component that just ran.

---

## `OnProcessing` and `OnProcessed`

These are most useful for source-producing or transformation-oriented components.

Examples:

- `api` request/response interception,
- HTML input processing,
- schema-related result shaping.

For deeper command-specific details, see:

- [`14-call-command.md`](./14-call-command.md)
- [`15-api-command.md`](./15-api-command.md)
- [`13-schema-component.md`](./13-schema-component.md)

---

## Hooks vs `callback`: how to choose

Choose a **hook** when:

- the logic belongs to one specific component,
- you are intercepting that component's lifecycle,
- the behavior is local and tightly coupled to one execution path.

Choose a **standalone `callback`** when:

- the logic combines multiple sources,
- the logic also depends on timers or DOM events,
- the behavior is orchestration rather than one component's local lifecycle,
- or you want to keep integration code separate from UI markup.

A simple rule:

> **Local behavior → hook**  
> **Cross-component behavior → callback**

---

# Design guidance for real projects

## A good pattern

- Use `group` to create local scope.
- Use `callback` to coordinate state across that scope.
- Use hooks only where a single component needs interception.
- Use exposer only when something outside BasisCore truly needs a global handle.

That separation keeps responsibilities clear.

---

## A bad pattern

Avoid combining all of these in a single uncontrolled region:

- many nested groups with different regex rules,
- multiple global callbacks resolved with `eval(...)`,
- global variables created through exposer,
- and component hooks that also mutate the same sources.

That combination can work, but it becomes hard to debug because too many mechanisms can trigger the same state change.

---

# Common pitfalls

## 1. Forgetting that `group` re-creates local runtime objects

Do not assume a local component instance inside a group will stay alive forever.
A re-run may rebuild that subtree.

## 2. Treating `callback` like a UI renderer

`callback` should coordinate or integrate.
If it starts building HTML manually, your BasisCore design usually needs refactoring.

## 3. Overusing `eval(...)`-driven integration

Both `callback` and exposer rely on globally resolvable function names.
That is powerful, but also brittle.
Keep function names explicit and avoid generating them dynamically unless necessary.

## 4. Polluting the global namespace with exposer names

Prefer narrowly named globals:

```js
app_invoice_editor_exposer
```

instead of vague names like:

```js
manager
```

## 5. Using hooks when a standalone callback would be clearer

If the logic depends on multiple sources, timers, and DOM events, a dedicated `callback` component is usually easier to understand.

---

# Debugging checklist

When one of these mechanisms does not behave as expected, check the following.

## For `group`

- Is the subtree actually running `atclient` where needed?
- Is the source being set in the expected context?
- Did a local source shadow an outer source with the same name?
- Is the `options` attribute evaluating to a valid object?
- Did a nested group override a binding rule unexpectedly?

## For `callback`

- Is the function name globally reachable?
- Are the `triggers` source ids correct?
- Is the callback firing from `events` instead of `triggers`, or both?
- Is the expected payload in `arg.source.rows[0].value`?
- Are `preventDefault` or `stopPropagation` changing the surrounding page behavior?

## For exposer

- Did you use the verified `component.basiscore.exposer` pattern?
- Is the global name actually present on `window`?
- Is the method name globally reachable?
- Are you expecting the exposed object to be richer than the validated implementation guarantees?

## For hooks

- Does that specific command actually support the hook meaning you expect?
- Are you mutating the hook argument correctly?
- Did `OnRendering` cancel execution by setting `prevent = true`?
- Are you looking for `OnProcessed` behavior in a command that only meaningfully uses `OnRendered`?

---

# Summary

`group`, `callback`, and exposer sit close to the architectural center of BasisCore pages even though they are not flashy commands.

- **`group`** gives you scoped composition and local context.
- **`callback`** gives you a clean bridge from BasisCore runtime activity to JavaScript.
- **Exposer** gives you a controlled global integration point in the verified `component.basiscore.exposer` form.
- **Lifecycle hooks** let you keep component-local interception near the component itself.

If you apply them with discipline, they make large BasisCore applications easier to organize.
If you mix them carelessly, they can make control flow opaque.

The most reliable approach is:

- scope with `group`,
- orchestrate with `callback`,
- expose only when necessary,
- and reserve hooks for component-local lifecycle concerns.
