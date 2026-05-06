# §11 — Component Priority

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §11 Component Priority](./BasisCore-Complete-Reference-v2.39.6.md#11-component-priority-execution-order)

This chapter explains **what component priority means in BasisCore Client v2.39.6, where it is implemented in the runtime, which priority levels are actually verified in the uploaded TypeScript source, how those levels affect the first render pass, why `none` behaves differently from `high`/`normal`/`low`, and how medium-to-advanced JavaScript developers should reason about dependencies between commands without assuming that DOM order alone controls execution**.

Component priority is one of the hidden but important parts of the BasisCore client runtime.
It is not a visual feature.
It is not a markup feature.
It is not something end users interact with.

Instead, it is part of the internal scheduler that decides **which components are processed first during a render cycle**.

That matters because many BasisCore pages mix together different kinds of work:

- loading remote or inline data,
- building local context scopes,
- rendering markup from sources,
- reacting to source updates,
- and synchronizing plain HTML controls back into sources.

If you understand component priority correctly, you can reason much more accurately about:

- why one command appears to run before another,
- why some components react immediately while others wait for a trigger,
- why a page may succeed or fail depending on how data is produced,
- and why changing markup order does not always produce the effect you expected.

This chapter connects especially closely to:

- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`02-09-inlinesource.md`](./02-09-inlinesource.md)
- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-13-call.md`](./02-13-call.md)
- [`02-14-group.md`](./02-14-group.md)
- [`02-15-repeater.md`](./02-15-repeater.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`02-17-input.md`](./02-17-input.md)
- [`02-18-select.md`](./02-18-select.md)
- [`02-19-form.md`](./02-19-form.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`12-chart-component.md`](./12-chart-component.md)
- [`13-schema-component.md`](./13-schema-component.md)
- [`14-call-command.md`](./14-call-command.md)
- [`15-api-command.md`](./15-api-command.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)

---

## The most important clarification first

The reverse-engineered master reference summarizes component priority like this:

- `high`
- `normal`
- `low`
- `none`

and it briefly states that:

- `call` is `high`,
- `print`, `list`, and similar renderable commands are `normal`,
- source-backed attribute components are `none`.

However, the **uploaded TypeScript source tree** gives a more precise and, for this documentation pack, more authoritative picture.

In the inspected v2.39.6 source:

- `Priority` is indeed a four-value enum.
- the runtime scheduler really executes **`high` → `normal` → `low`**.
- components with `priority == none` are **not** part of the initial run loop.
- `CallComponent` is clearly `high`.
- `APIComponent`, `InlineSourceComponent`, and `DbSourceComponent` clearly go through the **`normal`** path.
- many renderable or consumer-style commands in the uploaded source actually inherit **`low`**, not `normal`.

So the safest conclusion for v2.39.6 is:

> **Priority is real, but you should document it from the actual class hierarchy in the uploaded client source, not from a generalized summary alone.**

That is exactly what this chapter does.

---

## The verified enum

The uploaded source defines priority as a numeric enum:

```typescript
export enum Priority {
  high,
  normal,
  low,
  none,
}
```

Conceptually, the four values mean:

- **`high`** — run before normal and low components;
- **`normal`** — run after high components and before low components;
- **`low`** — run after high and normal components;
- **`none`** — do not participate in the standard first-pass scheduler.

This is an internal runtime enum.
You do not normally set it from markup.
Instead, it is determined by the component class that BasisCore instantiates for a given command or HTML integration path.

---

## Where priority is actually enforced

The real scheduler is visible in `ComponentCollection.ts`.
The relevant logic is very straightforward:

```typescript
private async runAsync(): Promise<void> {
  await Promise.all(
    this.components
      .filter((x) => x.priority == Priority.high)
      .map((x) => x.processAsync())
  );
  await Promise.all(
    this.components
      .filter((x) => x.priority == Priority.normal)
      .map((x) => x.processAsync())
  );
  await Promise.all(
    this.components
      .filter((x) => x.priority == Priority.low)
      .map((x) => x.processAsync())
  );
}
```

This tells us several important things.

### 1. Priority is a **batch scheduler**

BasisCore does not process components one by one in a single global queue.
Instead, it processes three batches in sequence:

1. all `high` components,
2. then all `normal` components,
3. then all `low` components.

### 2. Components inside the same priority bucket run **concurrently**

Each batch uses `Promise.all(...)`.
That means two components with the same priority should be treated as **parallel work**, not as a stable ordered sequence.

This is one of the most important practical details in the chapter.
A developer might assume:

> “This command appears earlier in the DOM, so it must run first.”

That is **not** a safe assumption when both components are in the same priority bucket.

### 3. `none` is intentionally excluded from the first-pass scheduler

Notice that the scheduler never runs a batch for `Priority.none`.
That means `none` components depend on some other trigger path:

- event listeners,
- source update handlers,
- explicit runtime calls,
- or other indirect activation paths.

So `none` does not mean “very low.”
It means **“not part of the standard high/normal/low startup pass.”**

---

## The default priority at the base class level

At the root of the component hierarchy, the abstract `Component` base class defines:

```typescript
readonly priority: Priority = Priority.low;
```

This is a very useful anchor point.
It means:

- unless a subclass overrides priority,
- the component defaults to **`low`**.

This is why a documentation writer should not assume that every command is automatically `normal`.
The actual priority depends on the inheritance path and whether the class explicitly overrides the default.

---

## The four priority levels in practical terms

## `high`

`high` is for components that must complete their primary work **before ordinary data rendering or low-priority consumers continue**.

In the uploaded v2.39.6 source, the clearest verified `high` component is:

- `CallComponent`

```typescript
readonly priority: Priority = Priority.high;
```

### Why `call` is high

`call` loads external content, injects it into the DOM, and then creates a new `ComponentCollection` over the returned fragment.
That means it often acts as a **page-expansion step**.

If `call` were not high priority, later components might attempt to render before the external fragment had been loaded and processed.

### Mental model

Treat `high` as:

> “The runtime wants this structural or content-loading work to happen first.”

---

## `normal`

`normal` is the middle execution tier.
In the uploaded source, it is clearly used by **source-producing command classes** that inherit from `SourceComponent`.

`SourceComponent` explicitly overrides the base default:

```typescript
export default abstract class SourceComponent extends CommandComponent {
  readonly priority: Priority = Priority.normal;
}
```

The verified classes that follow this path include:

- `APIComponent extends SourceComponent`
- `MemberBaseSourceComponent extends SourceComponent`
  - `InlineSourceComponent`
  - `DbSourceComponent`

This is a strong and practical result.
It means that several core **source publishers** are clearly placed in the `normal` batch.

### Why this makes sense

These commands typically create or refresh sources that later consumer components depend on.
Placing them in `normal` gives them a chance to publish data before low-priority consumer components render from that data.

### Mental model

Treat `normal` as:

> “This component participates in the initial render pass and usually contributes data or state that lower-priority consumers may use.”

---

## `low`

`low` is both:

- the **base default** for the abstract `Component`, and
- the effective priority for many built-in components that do not override it.

This is where the uploaded source becomes especially important.
Several frequently used consumer-style components inherit through classes that do **not** override the default low priority.

Examples from the inspected source tree include these inheritance patterns:

- `SourceBaseComponent extends CommandComponent` → no priority override
- `RenderableComponent extends SourceBaseComponent`
- `ChartComponent extends SourceBaseComponent`
- `SchemaComponent extends SourceBaseComponent`
- `SchemaListComponent extends SourceBaseComponent`
- `SchemaUploader extends SourceBaseComponent`
- `RepeaterComponent extends SourceBaseComponent`
- `GroupComponent extends CommandComponent` → no priority override
- `CookieComponent extends CommandComponent` → no priority override

This strongly suggests that many consumer-side rendering commands in the uploaded TypeScript source actually operate in the **low** bucket.

### Why this is reasonable

A common pattern in the runtime is:

1. publish or load data first,
2. then render or consume it.

That pattern lines up well with:

- `normal` for source producers,
- `low` for source consumers and renderers.

### Mental model

Treat `low` as:

> “This is the default execution tier for components that do not need to preempt data-loading work.”

---

## `none`

`none` is special.
It is not “lower than low.”
It is **outside the startup scheduler**.

The uploaded source explicitly assigns `none` to several important reactive component types:

```typescript
// Text token renderer
readonly priority: Priority = Priority.none;

// Attribute token renderer
readonly priority: Priority = Priority.none;

// HTML-backed input/select/form bridge
readonly priority: Priority = Priority.none;

// Callback bridge
readonly priority: Priority = Priority.none;
```

More concretely, the inspected source verifies:

- `TextComponent` → `none`
- `AttributeComponent` → `none`
- `HTMLComponent` → `none`
- `CallbackComponent` → `none`

### Why this matters

These components are mostly **reactive bridges**, not startup render passes.
They react to:

- source updates,
- HTML events,
- or specific trigger wiring.

For example:

- text and attribute token components exist to update text or attributes when data changes;
- HTML input/select/form wrappers react to DOM events and publish sources;
- callback components react to trigger sources and call JavaScript methods.

### Mental model

Treat `none` as:

> “This component is trigger-driven rather than startup-pass-driven.”

---

## A verified class-level map

The following table summarizes the clearest verified assignments from the uploaded v2.39.6 TypeScript source.

| Class / family | Verified priority | Why it matters |
|---|---:|---|
| `CallComponent` | `high` | external fragments are loaded before later work |
| `SourceComponent` family | `normal` | source producers such as `api`, `inlinesource`, `dbsource` |
| base `Component` | `low` | default when nothing overrides priority |
| `SourceBaseComponent` family | effectively `low` | many consumer/renderer commands inherit here |
| `GroupComponent` | effectively `low` | scoped child processing does not override the default |
| `CookieComponent` | effectively `low` | command exists, but does not override the default |
| `TextComponent` | `none` | token-driven text updates |
| `AttributeComponent` | `none` | token-driven attribute updates |
| `HTMLComponent` family | `none` | event-driven input/select/form bridging |
| `CallbackComponent` | `none` | trigger-driven JS callback bridge |

This table is a better operational model for the uploaded client source than the shorter generalized summary alone.

---

## What this means for common BasisCore commands

Based on the uploaded source structure, the most useful practical grouping is this.

## Likely `high`

- `call`

## Clearly `normal`

- `api`
- `inlinesource`
- `dbsource`

## Very likely `low` in the uploaded source tree

- `print`
- `list`
- `view`
- `tree`
- `chart`
- `schema`
- `schemalist`
- `schemauploader`
- `repeater`
- `group`
- `cookie`
- and similar consumer or rendering commands that inherit the default path

## Clearly `none`

- source-backed text token rendering
- source-backed attribute rendering
- HTML `input` / `select` / `form` wrappers
- `callback`

The important wording here is intentional.
Where the TypeScript class hierarchy is explicit, this chapter states that explicitly.
Where the command-to-class mapping is inferred from the source tree and surrounding chapters, it uses careful wording such as “very likely” or “in the uploaded source tree.”

That approach keeps the documentation accurate and intellectually honest.

---

## Real execution scenarios

## Scenario 1 — `call` plus a renderable command

Consider:

```html
<basis core="call" file="fragment.html"></basis>
<basis core="print" datamembername="products.list">
  ...
</basis>
```

At the scheduler level, the important rule is:

- `call` is `high`,
- `print` is likely on a lower bucket in the uploaded source hierarchy.

So the runtime gives `call` the chance to resolve first.

### Why this helps

If `fragment.html` introduces additional components or source publications, those can be made available before lower-priority consumer work proceeds.

### What not to assume

Do not assume this guarantees all downstream async work is fully settled everywhere before every low-priority component runs.
Priority controls the component scheduler, not every possible asynchronous side effect in your application.

---

## Scenario 2 — `api` followed by `print`

Consider:

```html
<basis core="api"
       name="products.list"
       url="/api/products"
       method="GET"
       run="atclient">
</basis>

<basis core="print" datamembername="products.list">
  ...
</basis>
```

In the uploaded source structure, this is one of the clearest useful patterns:

- `api` is clearly on the `normal` path;
- renderable consumption is very plausibly on the `low` path.

That means the producer is scheduled before the consumer.

This is exactly the kind of design priority exists to support.

---

## Scenario 3 — inline or DB data production before rendering

The same pattern applies to:

```html
<basis core="inlinesource" name="products.list" source="local.main">
  ...
</basis>

<basis core="print" datamembername="products.list">
  ...
</basis>
```

and:

```html
<basis core="dbsource" name="products.list" source="local.main">
  ...
</basis>

<basis core="list" datamembername="products.list">
  ...
</basis>
```

The practical mental model is again:

- source creation first,
- rendering second.

---

## Scenario 4 — callback is not part of the startup pass

Consider:

```html
<basis core="callback"
       method="window.onProductsChanged"
       triggers="products.list">
</basis>
```

Because `callback` is `none`, it does not take part in the `high → normal → low` startup sequence.
Instead, it becomes useful when:

- its trigger source is set,
- or its internal trigger path is otherwise invoked.

This makes callback a **reactive bridge**, not a page-building phase.

That is an important conceptual distinction.

---

## Priority does **not** give you deterministic ordering inside one bucket

This deserves its own section because it is one of the easiest mistakes to make.

Because each batch uses `Promise.all(...)`, the runtime does **not** promise stable ordering within a single bucket.

So if two components are both `low`, you should not rely on:

- their markup order,
- their source-code file order,
- or their DOM position,

as a reliable sequencing mechanism.

### Wrong mental model

> “This `print` is above that `tree`, so it will definitely finish first.”

### Better mental model

> “If two components share a priority bucket, they are scheduled together. If order matters, I should use a data dependency, a trigger, or a different architectural arrangement.”

This is especially important for custom integrations and advanced pages.

---

## Priority is internal, not a normal authoring attribute

In the inspected v2.39.6 client source, priority is assigned by class design.
It is not exposed as a standard markup attribute like:

```html
<basis core="print" priority="high">
```

There is no verified support for that kind of author-level priority override in the uploaded source.

So if you need a different runtime order, the correct approach is usually one of these:

- move work into a different command family whose class already has the needed priority behavior;
- publish a source first, then consume it reactively;
- use `call` or a local grouping strategy for structural loading;
- use triggers and callbacks for reactive updates rather than startup sequencing;
- or redesign the dependency so components do not require hidden same-bucket ordering.

---

## How priority interacts with triggers

Priority mainly affects the **initial component processing pass** created by `ComponentCollection.runAsync()`.

After that, many components continue to participate in the runtime through triggers.

For example:

- `SourceBaseComponent` attaches source handlers to `dataMemberName`;
- `CallbackComponent` reacts when one of its trigger sources updates;
- `HTMLComponent` listens to DOM events from `bc-triggers`;
- text and attribute components react to source changes as token-bound updates.

So a useful rule is:

> **Priority explains startup scheduling; trigger registration explains later reactivity.**

Do not confuse the two.

They are related, but they are not the same mechanism.

---

## Debugging priority-related problems

When a page seems to run “in the wrong order,” use this checklist.

## 1. Identify the actual component family

Ask:

- is this a `call` command?
- is it a source producer (`api`, `inlinesource`, `dbsource`)?
- is it a renderable consumer (`print`, `list`, `view`, `tree`, `chart`, `schema`)?
- is it a trigger-driven bridge (`callback`, token renderer, HTML input/select/form)?

This is often enough to reveal the true priority path.

## 2. Separate startup execution from trigger execution

A component may not be “late.”
It may simply be **trigger-driven** rather than part of the startup pass.

This is especially common with:

- `callback`,
- HTML `bc-*` bridges,
- text token updates,
- attribute token updates.

## 3. Do not assume DOM order is enough

If two components likely share a priority bucket, DOM order alone is not a safe dependency mechanism.

## 4. Look for source publication timing

The real question is often not:

> “Which component ran first?”

but rather:

> “When did the needed source become available?”

That is a much better debugging question in BasisCore.

## 5. Use logging and exposed callbacks

Chapters such as [`16-group-callback-exposer.md`](./16-group-callback-exposer.md) and [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md) are useful here.
You can instrument:

- source publication,
- callback invocation,
- component method exposure,
- and runtime lifecycle points.

That usually gives better visibility than trying to infer behavior visually from the DOM alone.

---

## Design guidance for medium-to-advanced developers

The best way to work with component priority is not to “fight” it.
It is to design pages that align with it.

### Good design pattern

- publish data in source-producing commands,
- consume data in renderable commands,
- react to later changes through triggers,
- and use `call` only when you really need structural fragment loading.

### Weak design pattern

- assume sibling DOM order is your scheduler,
- assume a callback behaves like a startup step,
- or rely on undocumented side effects between same-priority components.

### Stronger mental model

Think of BasisCore in layers:

1. **structural loading** (`high` where needed)
2. **source creation / publication** (`normal` where clearly verified)
3. **rendering / consuming** (`low` in many inspected consumer classes)
4. **reactive bridges** (`none`, driven by events or source updates)

That model matches the uploaded source much better than a flat “all commands just run top to bottom” assumption.

---

## A concise operational summary

If you want the shortest accurate mental model for v2.39.6, use this:

- BasisCore has four internal priority levels: `high`, `normal`, `low`, `none`.
- The startup scheduler runs only three batches: **high → normal → low**.
- `none` components are trigger-driven and do not join the startup pass.
- `call` is clearly `high`.
- source-producing commands like `api`, `inlinesource`, and `dbsource` are clearly on the `normal` path.
- many renderable consumer commands in the uploaded TypeScript source appear on the `low` path through the base class hierarchy.
- components in the same bucket are scheduled together via `Promise.all(...)`, so same-bucket ordering is not guaranteed.

That is the most practically useful and source-aligned understanding of component priority for this documentation pack.

---

## Final takeaways

Component priority is one of the internal mechanisms that makes BasisCore pages behave sensibly even when many different component types coexist.

But it only helps if you interpret it correctly.

The key ideas are:

- priority is an internal scheduler, not a markup feature;
- startup scheduling and reactive triggers are separate concerns;
- `none` means “outside the startup pass,” not “last in line”;
- same-priority components should be treated as parallel work;
- and the uploaded v2.39.6 TypeScript source provides a more reliable class-level picture than a simplified summary alone.

Once you understand those points, many confusing runtime behaviors become much easier to explain and design around.
