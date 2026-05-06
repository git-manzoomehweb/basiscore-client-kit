# §2.14 — `group` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §16 Group & Callback & Exposer Commands](./BasisCore-Complete-Reference-v2.39.6.md#16-group--callback--exposer-commands)

This chapter explains **what the `group` command actually does in BasisCore Client v2.39.6, how its local context is created, how the `options` attribute changes behavior for all child nodes, and how to use `group` safely in real client-side projects**.

At a high level, `group` is the BasisCore command used to **create an isolated child rendering scope**.
That scope can inherit from the parent context, but it can also have its **own sources, settings, and host options**.

That is the most important idea to understand:

> `group` does not render data by itself. It creates a **new local execution environment** for the commands inside it.

If you remember that sentence, most of the command’s behavior becomes easy to reason about.

Related chapters:

- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`02-13-call.md`](./02-13-call.md)
- [`02-15-repeater.md`](./02-15-repeater.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`04-run-modes.md`](./04-run-modes.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)

---

## What `group` is for

Use `group` when a section of the page should behave as a **self-contained BasisCore scope**.

Typical use cases include:

- isolating a subtree from parent option changes,
- applying a custom binding syntax only inside one section,
- injecting local sources into one fragment without polluting the outer page,
- rendering repeated blocks where each block gets its own local configuration,
- building nested UI structures with predictable source visibility,
- or showing and hiding a subtree while keeping its BasisCore processing organized.

A useful mental model is this:

> `group` is a **scope boundary**.

It is not a data loader, not a visual component, and not a templating command by itself.
It is an organizational and runtime-scoping command.

---

## What the validated v2.39.6 client source actually shows

The uploaded client source includes a dedicated `GroupComponent.ts` implementation.
Its behavior is short, but it is very revealing.

### 1. `group` captures its original child nodes

In the constructor, the component stores:

```ts
this.childNodes = [...element.childNodes];
```

Then it moves them into a document fragment and places them inside the command range.
This means the command keeps a stable snapshot of the subtree it is responsible for processing.

### 2. `group` creates a child dependency container

On each run, the component creates a child DI container:

```ts
this.currentDC = this.container.createChildContainer();
```

It then registers:

- `parent.context`
- `dc`
- `parent.dc`

This matters because the subtree is not processed in the exact same container as the outer page.
A new container is created for the group scope.

### 3. `group` creates a new local root context

If no custom `options` are provided, the component still resolves a fresh `LocalRootContext`.
That means a `group` always creates a local context boundary, even when it does not redefine settings.

This is one of the most important implementation details in the command.
A plain group is still useful because it creates a local scope.

### 4. `options` are deep-merged with the parent host options

When `options` exists, the component evaluates it and deep-merges it with the current original host options:

```ts
const newOptions = defaultsDeep(
  eval(options),
  this.context.options.originalOptions
);
```

Then the merged object is registered as `IHostOptions`, and a new `LocalRootContext` is created from that merged configuration.

That means `group` does **inherit first, then override**.
It does not discard the parent options unless your overrides explicitly replace something meaningful.

### 5. Child nodes are processed inside the group’s local context

After creating the local context, the component resolves a new `ComponentCollection` and processes the saved child nodes inside that collection.

So the real sequence is:

1. create a new scope,
2. optionally merge new options,
3. create a local context,
4. process the subtree inside that new context.

### 6. Hiding a `group` disposes its local context

When the group is hidden, the component disposes the local context and removes the rendered contents from the range.
On re-run, it reconstructs and reprocesses the subtree.

That behavior is especially relevant when a group is controlled by general command attributes such as `if` and `triggers`.

---

## What `group` is **not**

It is important not to over-document this command.
In the inspected v2.39.6 client source, `group` is **not**:

- a replacement for `print`, `view`, `list`, or `tree`,
- a built-in layout engine,
- a persistent state container by itself,
- a sandbox that blocks all access to parent values,
- or a data source command.

Its real job is more precise:

> create a local context and process the subtree inside that context.

That is why `group` often appears alongside other commands rather than alone.

---

## Minimal example

A minimal example looks like this:

```html
<basis core="group" run="atclient">
  <h2>Users</h2>

  <basis core="print" datamembername="app.users" run="atclient">
    <face>
      <div>@id@ — @name@</div>
    </face>
  </basis>
</basis>

<script>
  $bc.setSource("app.users", [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" }
  ]);
</script>
```

This is already useful even without an `options` attribute.
The `print` command is processed inside the group’s own local scope.

---

## The `options` attribute

The most important command-specific feature of `group` is `options`.

It allows you to supply a host-options object for the subtree.
In practical terms, this means you can redefine things such as:

- `settings`
- `sources`
- debugging flags
- and other host-level configuration values

for one branch of the page only.

### Example: define local sources inside a group

```html
<basis core="group" run="atclient" options="groupOptions">
  <basis core="print" datamembername="data.test" run="atclient">
    <face>
      <div>@id@ — @name@</div>
    </face>
  </basis>
</basis>

<script>
  const groupOptions = {
    sources: {
      "data.test": [
        { id: 1, name: "Data #1" },
        { id: 2, name: "Data #2" }
      ]
    }
  };
</script>
```

Here, `data.test` is made available to the subtree through the group’s local options.
That is a clean pattern when the data belongs only to that subtree.

### Example: customize binding syntax inside one subtree

The uploaded client examples also show a more advanced pattern: redefining the binding regex.

```html
<basis core="group" run="atclient" options="groupOptions">
  Time: {cms.cms.time}
  <br />
  User: {app.user.name|(no user)}
</basis>

<script>
  const groupOptions = {
    settings: {
      "default.binding.regex": /\{([^\{\}]*)\}/
    },
    sources: {
      "app.user": [{ id: 1, name: "User #1" }]
    }
  };
</script>
```

In that subtree, `{...}` becomes the active binding syntax instead of the default `[##...##]` syntax.

This is a powerful feature, but it should be used carefully because it changes how the subtree is parsed.

---

## Nested groups

Nested `group` commands are fully supported and appear in the uploaded source examples.

This works because each group creates:

- its own child DI container,
- its own local root context,
- and its own component collection.

So nesting groups creates a chain of local scopes.

### Example

```html
<basis core="group" run="atclient">
  <h2>Outer group</h2>

  <basis core="group" run="atclient" options="innerOptions">
    <h3>Inner group</h3>
    <basis core="print" datamembername="inner.users" run="atclient">
      <face>
        <div>@name@</div>
      </face>
    </basis>
  </basis>
</basis>

<script>
  const innerOptions = {
    sources: {
      "inner.users": [
        { name: "Nested A" },
        { name: "Nested B" }
      ]
    }
  };
</script>
```

A good way to think about nested groups is that each one can add or refine local configuration for the branch below it.

---

## `group` with `if` and `triggers`

Although `if` and `triggers` are not exclusive to `group`, they are very useful with it.

The client examples show a pattern like this:

```html
<basis core="group"
       run="atclient"
       triggers="local.group"
       if="[##local.group.value##]">
  <h2>Visible only when local.group.value is true</h2>
</basis>
```

This matters because hiding the group does not merely hide the DOM visually.
The component disposes the local context and removes the subtree from the rendered range.
When the condition becomes true again, the subtree is reprocessed.

That makes `group` useful as a **lifecycle boundary** for conditional sections.

Use this pattern when a subtree should:

- appear only in certain states,
- rebuild itself when activated,
- or be cleanly disposed when no longer needed.

---

## `group` inside repeaters

The uploaded examples also show `group` used inside `repeater`.
This is a very practical pattern.

Each repeated row can pass different `options` into a nested group, allowing each rendered block to have its own local sources or settings.

### Example pattern

```html
<basis core="repeater" name="rep" datamembername="page.data" run="atclient">
  <basis core="group" run="atclient" options="[##rep.current.options##]">
    <fieldset>
      <legend>[##rep.current.title##]</legend>

      <basis core="print" datamembername="data.test" run="atclient">
        <face>
          <div>@id@ — @name@</div>
        </face>
      </basis>
    </fieldset>
  </basis>
</basis>
```

This is an excellent design when each repeated block should act like a small self-contained module.

---

## Important implementation notes

### `options` is evaluated, not JSON-parsed

In the inspected source, the value of `options` is processed with:

```ts
eval(options)
```

That means the attribute is treated as a JavaScript expression, not as strict JSON.

This is flexible, but it also means:

- syntax errors will break evaluation,
- unsafe or untrusted expressions are dangerous,
- and maintainability suffers if the expression becomes too clever.

For production work, keep `options` simple and predictable.
Prefer referencing a well-named JavaScript object or a binding that resolves to one.

### Deep merge behavior matters

Because `defaultsDeep(...)` is used, the group options are not applied as a blind full replacement.
This is good, because it preserves parent defaults unless overridden.

It also means you should think in terms of **partial overrides** rather than “build a complete host object from scratch.”

### A group is recreated when it reruns

When the group is hidden and shown again, or otherwise reprocessed, a fresh local context is created.
Do not treat the inner subtree as a permanent singleton unless your own page architecture guarantees that behavior.

---

## Practical recommendations

### 1. Use `group` to isolate complexity

If one section of a page needs special bindings, local sources, or experimental behavior, put that complexity behind a group boundary.
That keeps the rest of the page easier to reason about.

### 2. Keep `options` readable

This is good:

```html
<basis core="group" run="atclient" options="userPanelOptions">
```

This is harder to maintain:

```html
<basis core="group" run="atclient" options="{settings:{...},sources:{...},...}">
```

Both may work, but the first approach is usually better for real projects.

### 3. Use nested groups intentionally

Nested groups are powerful, but too many scope boundaries can make a page harder to debug.
Use them when they express a real architectural boundary.

### 4. Combine `group` with `repeater` for modular repeated sections

This is one of the strongest real-world patterns shown by the uploaded examples.
It lets each repeated block act like an isolated mini-application.

### 5. Be careful when changing binding syntax

Changing `default.binding.regex` inside a group can be useful, but it also changes how the subtree is interpreted.
Only do this when the benefit is clear and the scope is tightly controlled.

---

## Debugging advice

When a group behaves unexpectedly, check these points first:

### The subtree renders nothing

Check:

- whether child commands inside the group have the correct `run` mode,
- whether the inner sources actually exist in the group scope,
- whether `if` has evaluated to false,
- and whether `options` evaluation failed silently because of invalid JavaScript syntax.

### Bindings inside the group do not resolve as expected

Check:

- whether the group changed the binding regex,
- whether the source is local to the group rather than global,
- and whether a nested group further changed the local configuration.

### A source works outside the group but not inside it

Check whether the local context now expects a different source set or whether the relevant source was only defined in another scope.

### Conditional show/hide behaves like a full rebuild

That is normal.
In the validated implementation, the group disposes its local context when hidden and recreates it when run again.

---

## Production-oriented example

The following example shows a realistic pattern for a self-contained panel with local sources and conditional rendering:

```html
<div>
  <button onclick="togglePanel()">Toggle panel</button>
</div>

<basis core="group"
       run="atclient"
       triggers="ui.panel"
       if="[##ui.panel.visible##]"
       options="panelOptions">

  <section>
    <h2>User panel</h2>

    <basis core="print" datamembername="panel.users" run="atclient">
      <face>
        <div class="user-row">@id@ — @name@</div>
      </face>
    </basis>
  </section>
</basis>

<script>
  const panelOptions = {
    sources: {
      "panel.users": [
        { id: 1, name: "User A" },
        { id: 2, name: "User B" }
      ]
    }
  };

  $bc.setSource("ui.panel", { visible: true });

  function togglePanel() {
    const current = $bc.global.context?.tryToGetSource?.("ui.panel")?.rows?.[0]?.visible;
    $bc.setSource("ui.panel", { visible: !current });
  }
</script>
```

The main architectural idea is strong even if your project uses a different UI pattern:

- the visibility state is external,
- the panel data is local to the group,
- and the subtree has a clear lifecycle boundary.

---

## Summary

`group` is one of the most important **architectural** commands in BasisCore.
It does not generate output by itself, but it gives structure and isolation to the commands inside it.

In BasisCore Client v2.39.6, the validated implementation shows that `group`:

- creates a child DI container,
- creates a new local root context,
- deep-merges custom `options` with inherited host options,
- processes its child nodes inside that local context,
- and disposes that local context when the subtree is hidden or destroyed.

That makes it ideal for:

- scoped configuration,
- local sources,
- nested modular sections,
- repeater-driven isolated blocks,
- and conditionally rendered BasisCore subtrees.

If you think of `group` as **the command that defines a local BasisCore scope**, you will usually design with it correctly.
