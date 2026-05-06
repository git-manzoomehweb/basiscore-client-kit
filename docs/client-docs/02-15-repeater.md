# §2.15 — `repeater` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §16 Group & Callback & Exposer Commands](./BasisCore-Complete-Reference-v2.39.6.md#16-group--callback--exposer-commands)

This chapter explains **what the `repeater` command actually does in BasisCore Client v2.39.6, how it creates one local scope per row, how the `name.current` pattern works, and how `replace` changes rendering behavior in real projects**.

`repeater` is one of the commands that was explicitly listed in the reverse-engineered reference as **present in the shipped library but not documented in the original public docs**.
That makes it especially important to document carefully and honestly.

At a high level, `repeater` is the BasisCore command used to:

- read a source identified by `datamembername`,
- iterate over every row in that source,
- create a **local row-scoped context** for each row,
- publish that row as `name.current`,
- and process the command’s child nodes once per row.

That is the core mental model:

> `repeater` is not a formatting command like `print` or `view`. It is a **row-by-row scope generator**.

If you remember that sentence, the command becomes much easier to use correctly.

Related chapters:

- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`02-01-print.md`](./02-01-print.md)
- [`02-02-list.md`](./02-02-list.md)
- [`02-03-view.md`](./02-03-view.md)
- [`02-14-group.md`](./02-14-group.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)

---

## What `repeater` is for

Use `repeater` when you want to run a block of BasisCore markup **once for each row** of a source, while also giving each run its **own local row source**.

That makes it especially useful when:

- the child markup needs a stable per-row source such as `rep.current`,
- the repeated block contains nested BasisCore commands,
- you want more than plain string templating,
- you need repeated sections with isolated child contexts,
- or you want to re-run the same subtree repeatedly against the rows of a source.

A good mental model is this:

> `repeater` behaves more like a **scoped loop** than like a simple text renderer.

This is why it often overlaps conceptually with `print`, but is not the same thing.
`print` is primarily a rendering command.
`repeater` is primarily a **context-producing iteration command**.

---

## What the validated v2.39.6 client source actually shows

The uploaded client source includes a dedicated implementation:

- `src/component/collection/RepeaterComponent.ts`

The behavior in that file is clear enough to document several important facts with confidence.

### 1. `repeater` is a source-backed command

`RepeaterComponent` inherits from `SourceBaseComponent`.
That means it automatically uses the standard source-backed command flow:

- it reads `datamembername`,
- registers that source as a trigger,
- and re-renders when the source changes.

So although `repeater` is not a “display layer” command like `print`, it still follows the normal source-driven lifecycle.

### 2. The command iterates over `dataSource.rows`

The implementation loops directly over the current source rows:

```ts
for (let index = 0; index < dataSource.rows.length; index++) {
  const row = dataSource.rows[index];
  ...
}
```

That means the command processes the **current repository view** of the source, not just the newly pushed rows.
This becomes very important when the source itself uses `mergeType: append`.

### 3. The command creates a child DI container and local context **per row**

For each row, the component does all of the following:

- creates a child dependency container,
- registers `parent.context`,
- registers `dc` and `parent.dc`,
- resolves a fresh `ILocalContext`,
- and processes the repeated child nodes inside that local context.

So each repeated block is not just a textual duplication.
It is a **separately processed subtree** with its own local BasisCore context.

That is one of the most important implementation details in the command.

### 4. Each row is published as `${name}.current`

Inside the row loop, the command runs:

```ts
localContext.setAsSource(
  `${name}.current`,
  row,
  dataSource.cloneOptions()
);
```

This is the key to using `repeater` correctly.
If `name="rep"`, then each repeated subtree receives a local source:

```text
rep.current
```

and inside bindings you typically access fields like:

```text
rep.current.id
rep.current.name
rep.current.status
```

This is the command’s defining usage pattern.

### 5. `name` is effectively required for practical use

The source code does not enforce `name` with an explicit error message.
However, because the per-row source is created as `${name}.current`, omitting `name` produces an unusable or confusing source identifier.

So in practice:

> treat `name` as a required attribute.

If you do not provide it, the repeated children lose the clean row-scoped source that makes the command useful.

### 6. `replace` controls whether old rendered output is cleared first

The implementation reads:

```ts
const replace = await this.getAttributeBooleanValueAsync("replace", true);
```

Then:

```ts
if (replace) {
  this.range.deleteContents();
  await this.disposeExistingObjectAsync();
}
```

This means:

- `replace="true"` clears previously rendered DOM and disposes previous row contexts before rendering again,
- `replace="false"` leaves previous output in place and appends new repeated output after it.

The default is `true`.

### 7. Existing row contexts and nested collections are explicitly disposed

The component stores:

- `oldChildContexts`
- `collections`

and disposes them when replacement happens or when the command itself is disposed.

This is important because `repeater` can host other BasisCore commands inside its repeated subtree.
Disposal is not only about DOM cleanup; it is also about **releasing child BasisCore runtime objects**.

### 8. The source options are cloned into the row-local source

The row source is created with:

```ts
dataSource.cloneOptions()
```

That means key fields, status fields, and other source options are preserved for the local `name.current` source.
This is useful when you rely on source metadata in downstream logic.

### 9. The repeated template comes from the command’s inner content

The command clones from its captured initial content and processes the child nodes inside the original `<basis core="repeater"> ... </basis>` block.

So the reusable template is the command’s **inner markup**, not an external face system like `print` or `view`.

---

## Verified attribute surface

Based on the uploaded client source and shipped examples, the following attributes are directly relevant.

### Command-specific attributes

| attribute | status | meaning |
|---|---|---|
| `name` | verified | local prefix used to expose each row as `name.current` |
| `datamembername` | verified | source to iterate |
| `replace` | verified | whether previous rendered output is cleared before rerender; default is `true` |

### Common inherited source-backed attributes

Because `repeater` inherits from the standard command/base hierarchy, it also participates in the broader command lifecycle and therefore can use common command attributes such as:

| attribute | status | meaning |
|---|---|---|
| `run` | inherited/common | normal run-mode behavior |
| `triggers` | inherited/common | additional source triggers besides `datamembername` |
| `if` | inherited/common | conditionally render or hide |
| `ignoreNullSource` | inherited/common | skip rendering when no source is supplied |
| `OnProcessing` | inherited/common | callback before source rendering |
| `OnProcessed` | inherited/common | callback after processing |
| `OnRendering` | inherited/common | callback before render |
| `OnRendered` | inherited/common | callback after render |

Be careful not to over-document unverified command-specific attributes.
In the inspected v2.39.6 client source, the only clear repeater-specific ones are:

- `name`
- `datamembername`
- `replace`

---

## Minimal example

A minimal example looks like this:

```html
<ul>
  <basis core="repeater"
         run="atclient"
         name="rep"
         datamembername="app.users">
    <li>
      User: [##rep.current.id##] — [##rep.current.name##]
    </li>
  </basis>
</ul>

<script>
  $bc.setSource("app.users", [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" },
    { id: 3, name: "Carol" }
  ]);
</script>
```

What happens here:

1. `repeater` reads `app.users`.
2. It loops over all rows in that source.
3. For each row, it creates a local source named `rep.current`.
4. It processes the `<li>` block inside that row-local context.

This is why the bindings can safely reference:

```text
rep.current.id
rep.current.name
```

---

## The row-scoped source model

This is the most important thing to learn when working with `repeater`.

If you write:

```html
<basis core="repeater" name="item" datamembername="shop.products" run="atclient">
  ...
</basis>
```

then each row is exposed as:

```text
item.current
```

So your bindings become:

```html
<div>[##item.current.title##]</div>
<div>[##item.current.price##]</div>
<div>[##item.current.category##]</div>
```

This is very different from commands like `print`, where the command’s rendering model is more directly tied to face templates and field substitution.

With `repeater`, the repeated subtree can contain:

- plain HTML,
- bound text,
- nested BasisCore commands,
- conditional behavior,
- child source-aware elements,
- and additional logic that depends on the row-local source.

That flexibility is the reason to choose `repeater`.

---

## Example with nested commands

Because each iteration gets its own local context, nested commands can consume the row-local source naturally.

```html
<div class="cards">
  <basis core="repeater"
         run="atclient"
         name="card"
         datamembername="crm.contacts">
    <section class="card">
      <h3>[##card.current.fullName##]</h3>
      <p>Email: [##card.current.email##]</p>
      <p>Company: [##card.current.company##]</p>

      <button bc-name="ui.selectedContactId"
              bc-value="[##card.current.id##]"
              bc-triggers="click">
        Select
      </button>
    </section>
  </basis>
</div>
```

Here, each repeated card is processed separately.
That keeps the per-row bindings simple and readable.

---

## `replace="true"` vs `replace="false"`

The `replace` attribute is small, but its effect is major.

### Default behavior: `replace="true"`

This is the default.
On rerender:

- old DOM inside the command range is removed,
- old child contexts are disposed,
- old nested collections are disposed,
- then the command renders again from the current source state.

This is the safest and most predictable mode.

### Append behavior: `replace="false"`

With `replace="false"`, the command does **not** clear old output first.
It simply appends new repeated output after the already-rendered content.

That can be useful in special cases, but it also creates the easiest source of confusion.

### Practical rule

> Use `replace="true"` unless you deliberately want cumulative DOM growth.

---

## Important interaction: source merge type vs repeater replace mode

To understand `repeater` correctly, you should separate two different concepts:

1. **source merge behavior** in the repository (`replace`, `append`, etc.),
2. **DOM replacement behavior** in the repeater (`replace="true"` or `replace="false"`).

These are not the same setting.

### Source merge behavior

When you call:

```js
$bc.setSource("append.data", rows, { mergeType: basiscore.MergeType.append })
```

you are controlling how the source rows are stored in the repository.

### Repeater DOM behavior

When you write:

```html
<basis core="repeater" replace="false" ...>
```

you are controlling whether previously rendered DOM is removed before the next render.

### Why this matters

Suppose your source is append-based and now contains 6 rows.
If `repeater` rerenders with `replace="true"`, it clears the old DOM and renders those 6 rows once.

If `repeater` rerenders with `replace="false"`, it keeps the existing DOM and appends another rendering of the current 6 rows.
That can produce duplicates very quickly.

---

## Reconstructed behavior matrix

The following matrix matches the validated source logic and the shipped examples.

| repository source state | repeater `replace` | rerender result |
|---|---|---|
| source replaced with 3 rows | `true` | DOM is cleared, then 3 rows are rendered |
| source replaced with 3 rows | `false` | 3 new rows are appended to existing DOM |
| source appended from 3 to 6 rows | `true` | DOM is cleared, then the full 6-row source is rendered |
| source appended from 3 to 6 rows | `false` | existing DOM remains, then the full 6-row source is appended again |
| unchanged source manually retriggered | `true` | DOM is rebuilt from the same current source |
| unchanged source manually retriggered | `false` | the same current source is appended again |

This is one of the most useful tables to keep in mind when debugging repeated output.

---

## Example based on the shipped client examples

The uploaded client source includes two repeater example pages:

- `example/component/collection/repeater/simple/index.html`
- `example/component/collection/repeater/replace-append/index.html`

A simplified version of that pattern is below.

```html
<input type="button" value="Set Source" onclick="setData()" />

<fieldset>
  <legend>Source.MergeType = replace / repeater.replace = true</legend>
  <ul>
    <basis core="repeater"
           name="rep"
           datamembername="replace.data"
           run="atclient">
      <li>hi [##rep.current.id##] [##rep.current.name##]</li>
    </basis>
  </ul>
</fieldset>

<fieldset>
  <legend>Source.MergeType = append / repeater.replace = false</legend>
  <ul>
    <basis core="repeater"
           name="rep"
           datamembername="append.data"
           run="atclient"
           replace="false">
      <li>hi [##rep.current.id##] [##rep.current.name##]</li>
    </basis>
  </ul>
</fieldset>

<script>
  let i = 0;

  function setData() {
    $bc.setSource(
      "replace.data",
      [
        { id: i, name: `data ${i}` },
        { id: i + 1, name: `data ${i + 1}` }
      ],
      { mergeType: basiscore.MergeType.replace }
    );

    $bc.setSource(
      "append.data",
      [
        { id: i, name: `data ${i}` },
        { id: i + 1, name: `data ${i + 1}` }
      ],
      { mergeType: basiscore.MergeType.append }
    );

    i += 2;
  }
</script>
```

In a real page, the second block is exactly the one you must watch carefully.
If it rerenders repeatedly, the DOM will continue growing.

---

## Using `triggers` with `repeater`

Because `repeater` is a standard source-backed command, it already reacts to its own `datamembername` source.
But it can also use additional `triggers`.

For example:

```html
<basis core="repeater"
       run="atclient"
       name="rep"
       datamembername="orders.data"
       triggers="event.refresh"
       replace="true">
  <div>Order #[##rep.current.id##]</div>
</basis>
```

This means the command can rerender:

- when `orders.data` changes,
- and also when `event.refresh` is triggered.

That can be useful, but you should think through the consequences.
If `replace="false"`, every extra trigger can append the same source again.

So the safe rule is:

> additional triggers are usually fine with `replace="true"`, but dangerous with `replace="false"` unless accumulation is intentional.

---

## What `repeater` is **not**

It is important not to overstate this command.
In the inspected v2.39.6 client source, `repeater` is **not**:

- a face-based renderer like `print`,
- a grouped single-record renderer like `view`,
- a hierarchical renderer like `tree`,
- a pagination command like `list`,
- or a source creation command.

Its actual job is more precise:

> iterate the current source rows and process the child subtree once per row in a fresh local context.

That precision matters when choosing the right command.

---

## `repeater` vs `print`

This is the comparison most developers need.

### Prefer `print` when

- you mainly want markup output from a source,
- you want normal face-based rendering,
- you do not need a special per-row local source name,
- and the repeated content is mostly display-oriented.

### Prefer `repeater` when

- you want each iteration to create a dedicated local source like `item.current`,
- the repeated subtree contains nested BasisCore commands,
- you want stronger per-row scoping,
- or you need row-local runtime behavior rather than only row-local text substitution.

A concise way to say it:

> `print` is usually the better pure rendering command. `repeater` is the better scoped-iteration command.

---

## `repeater` vs `group`

`group` creates **one local scope for a subtree**.
`repeater` creates **one local scope per row**.

That means:

- use `group` when one block needs a local context,
- use `repeater` when the same block must run many times, each with a different current row.

You can also combine them.
For example, a repeater can host a `group` inside each row if that row needs its own overridden settings.

---

## Common pitfalls

### 1. Forgetting `name`

This is the most common authoring mistake.
Without `name`, the command cannot provide a clean row-scoped source such as `rep.current`.

Always write:

```html
<basis core="repeater" name="rep" ...>
```

not just:

```html
<basis core="repeater" ...>
```

### 2. Using `replace="false"` accidentally

Many developers expect rerendering to refresh content.
With `replace="false"`, it does not refresh first.
It appends.

If the command reruns several times, your DOM can grow unexpectedly.

### 3. Combining append-based sources with append-based DOM rendering

This is the highest-risk combination:

- repository source uses `mergeType: append`,
- repeater uses `replace="false"`.

That can be valid, but only if you explicitly want cumulative output.
Otherwise it produces duplicates and performance issues.

### 4. Expecting face-level features from `repeater`

`repeater` does not use the same face-driven rendering model as `print`, `view`, or `tree`.
Its strength is row-local scope creation, not specialized face semantics.

### 5. Putting very large trees inside the repeated block without thinking about disposal cost

Each row creates:

- a child dependency container,
- a local context,
- a processed component subtree.

That is powerful, but not free.
For very large data sets, measure performance and choose the command intentionally.

---

## Debugging tips

When `repeater` does not behave as expected, check the following in order.

### 1. Confirm the source exists

Make sure the source named in `datamembername` is actually being published.

```js
$bc.setSource("app.users", [...])
```

must match:

```html
datamembername="app.users"
```

### 2. Confirm `name` is present and bindings use `name.current`

If your command is:

```html
<basis core="repeater" name="rep" ...>
```

then bindings inside it should use:

```text
rep.current.fieldName
```

not a different prefix.

### 3. Check whether the command is rerendering more often than you think

If output keeps growing, inspect:

- `replace="false"`
- extra `triggers`
- repeated `$bc.setSource(...)` calls
- append-based source updates

### 4. Distinguish repository duplication from DOM duplication

Sometimes the source itself has grown.
Sometimes the source stayed the same, but the repeater appended the same rows again.
Those are different problems.

### 5. Watch nested command cost

If each repeated row contains nested commands, a large source can lead to heavy subtree processing.
That is correct behavior, but it may feel “slow” if the repeated block is too large or too complex.

---

## Best practices

For most projects, the following rules are good defaults.

### Recommended defaults

- always provide `name`,
- start with `replace="true"`,
- keep the repeated block focused,
- use `repeater` when you need row-local scope, not just repeated markup,
- and avoid unnecessary additional triggers.

### Good naming convention

Use short, readable local names:

- `item`
- `row`
- `rep`
- `card`
- `user`
- `order`

Then bind to:

- `item.current`
- `row.current`
- `user.current`

This keeps templates easy to read.

### Good architectural rule

If your repeated block is mostly static display, try `print` first.
If your repeated block contains logic, nested commands, or row-scoped interactions, `repeater` is often the right choice.

---

## A practical selection rule

When choosing between `print` and `repeater`, ask this question:

> “Do I need each row to become a real local source and processing scope?”

If the answer is **yes**, choose `repeater`.
If the answer is **no**, and you mainly want formatted output, `print` is usually simpler.

---

## Summary

`repeater` in BasisCore Client v2.39.6 is a **row-by-row local-scope command**.
It:

- reads a source from `datamembername`,
- iterates through `dataSource.rows`,
- creates a child container and local context per row,
- exposes the row as `name.current`,
- processes the child subtree once per row,
- and optionally clears previous output depending on `replace`.

The most important implementation facts to remember are:

1. `name.current` is the core usage pattern.
2. `replace` defaults to `true`.
3. `replace="false"` appends DOM instead of refreshing it.
4. Source merge behavior and repeater DOM behavior are separate concepts.
5. `repeater` is most valuable when each row needs its own local BasisCore execution scope.

If you keep those five points in mind, you will avoid most real-world mistakes with this command.
