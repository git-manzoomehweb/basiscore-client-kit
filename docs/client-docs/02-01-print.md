# §2.1 — `print` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §2-the-18-core-commands-ioc-registered / Display layer](./BasisCore-Complete-Reference-v2.39.6.md#2-the-18-core-commands-ioc-registered)

This chapter explains **what the `print` command does, how it renders rows, how `face`, `layout`, and `else-layout` work together, how to combine `print` with live data updates, and when `print` is the correct display command compared to `list`, `view`, or `tree`**.

For many BasisCore projects, `print` is the first truly important render command to learn.

Why? Because it teaches the most reusable pattern in the framework:

1. publish a source,
2. point a render command at that source,
3. define a row template,
4. optionally wrap the result in a layout,
5. react to new source data without rebuilding your mental model.

If you understand `print` well, later commands such as [`02-02-list.md`](./02-02-list.md), [`02-03-view.md`](./02-03-view.md), [`02-04-tree.md`](./02-04-tree.md), and even parts of [`13-schema-component.md`](./13-schema-component.md) become much easier to understand.

---

## What `print` is for

The `print` command is the **general-purpose row renderer** in BasisCore.

Its job is simple:

- read a source or datamember,
- iterate through its rows,
- choose a matching `<face>` template for each row,
- generate row-level HTML,
- optionally wrap all generated rows inside a `<layout>`,
- or fall back to `<else-layout>` if nothing is rendered.

In other words, `print` is the command you use when you want **template-driven rendering of one or more records** without pagination semantics, hierarchical tree logic, or chart behavior.

A practical way to think about it is:

- `print` is the flexible everyday renderer,
- `list` is the list-oriented renderer with paging concerns,
- `view` is better when you conceptually have one record,
- `tree` is for parent/child structure,
- `chart` is for visual data graphics.

---

## When to choose `print`

Use `print` when:

- you want to render cards, rows, table bodies, badges, menus, or repeated blocks,
- your data is already available as a source,
- you want one template per row,
- you need conditional row rendering with multiple `<face>` blocks,
- you want a wrapper around all rows using `<layout>`,
- or you want to react to source updates with `triggers`, `OnProcessing`, or `$bc.setSource()`.

Avoid `print` when:

- you need built-in pagination behavior and a list-oriented UX model, in which case [`02-02-list.md`](./02-02-list.md) is a better fit,
- you are rendering a single-record detail panel and want a more explicit “single item” semantics, in which case [`02-03-view.md`](./02-03-view.md) is often cleaner,
- your data is hierarchical, in which case [`02-04-tree.md`](./02-04-tree.md) is the correct tool,
- or you are generating charts, where [`02-05-chart.md`](./02-05-chart.md) and [`12-chart-component.md`](./12-chart-component.md) apply.

---

## The minimal syntax

The smallest useful `print` command looks like this:

```html
<basis core="print" datamembername="inlineSource.products" run="atclient">
  <face>
    <div>@name@ — @price@</div>
  </face>
</basis>
```

This tells BasisCore:

- use the `print` command,
- read rows from `inlineSource.products`,
- run on the client,
- and for each row, render the `<face>` content.

That is the core behavior. Everything else in this chapter expands on that model.

---

## The most important attributes

From the reverse-engineered reference, the most relevant `print` attributes are:

| Attribute | Purpose |
|---|---|
| `datamembername` | Selects the source member to render |
| `run` | Controls client/server execution mode |
| `if` | Conditionally enables the command |
| `ignoreNullSource` | Helps control behavior when a source is missing or null |

In real projects, you will also often see `print` used with general source-backed component attributes such as:

| Attribute | Purpose |
|---|---|
| `triggers` | Re-run the component when listed sources change |
| `OnProcessing` | Intercept and transform the source before rendering |
| `OnProcessed` | Observe the processed result |
| `OnRendering` | Hook before DOM output is written |
| `OnRendered` | Hook after DOM rendering completes |
| `Component` / `Method` | Expose the instance or run lifecycle handlers |

Those lifecycle attributes are not unique to `print`, but they are especially useful with `print` because it is so frequently used as the visual endpoint of a data flow.

For the larger lifecycle model, see [`16-group-callback-exposer.md`](./16-group-callback-exposer.md).

---

## Understanding `datamembername`

`datamembername` is the heart of the command.

It tells BasisCore **which source member should be rendered**.

Typical forms include:

```html
<basis core="print" datamembername="products.list" run="atclient">
```

or

```html
<basis core="print" datamembername="inlineSource.print" run="atclient">
```

The exact shape depends on how the source was published.

### A practical rule

If your data command publishes a source named `products`, then `datamembername` usually points to either:

- the whole member you want to render, or
- the source/member path expected by that source type.

When `print` renders nothing, the first thing to verify is almost always the `datamembername` value.

For source structure and access patterns, also read:

- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`02-09-inlinesource.md`](./02-09-inlinesource.md)
- [`02-11-api.md`](./02-11-api.md)

---

## The template model: `face`, `layout`, and `else-layout`

The `print` command is best understood as a **two-level template system**:

1. **Row template** → one `<face>` per rendered row
2. **Container template** → one optional `<layout>` around the full rendered result

### `face`

A `<face>` block is the template used for a row.

```html
<face>
  <div class="product">@name@ — @price@</div>
</face>
```

If there is only one `<face>`, all rows are rendered with that template.

If there are multiple `<face>` blocks, BasisCore can choose between them based on conditions such as `filter`.

### `layout`

A `<layout>` block wraps all rendered row output.

```html
<layout>
  <ul class="products">@child</ul>
</layout>
```

Here, `@child` means: insert the HTML generated by the row templates.

Without `layout`, each row is rendered directly in sequence.

### `else-layout`

An `<else-layout>` block is the fallback when no row output is produced.

That can happen when:

- the source is empty,
- no rows match the filters,
- or processing replaces the source with an empty result.

```html
<else-layout>
  <div class="empty-state">No products found.</div>
</else-layout>
```

This is one of the cleanest ways to implement empty-state UX without extra JavaScript.

---

## Basic example: one row template

```html
<script>
  const host = {
    sources: {
      "inlineSource.products": [
        { id: 1, name: "Keyboard", price: 120 },
        { id: 2, name: "Mouse", price: 70 },
        { id: 3, name: "Monitor", price: 450 }
      ]
    }
  };
</script>

<basis core="print" datamembername="inlineSource.products" run="atclient">
  <face>
    <article class="product-row">
      <strong>@name@</strong>
      <span>Price: @price@</span>
    </article>
  </face>
</basis>
```

### What happens here

- BasisCore reads three rows from `inlineSource.products`.
- For each row, it evaluates the `<face>` template.
- `@name@` and `@price@` are replaced using face binding syntax.
- The final output becomes three repeated `<article>` blocks.

For binding syntax details, see [`03-binding-syntax.md`](./03-binding-syntax.md).

---

## Example with `layout`

```html
<basis core="print" datamembername="inlineSource.products" run="atclient">
  <layout>
    <section class="product-grid">@child</section>
  </layout>

  <face>
    <div class="product-card">
      <h3>@name@</h3>
      <p>Price: @price@</p>
    </div>
  </face>
</basis>
```

### Why `layout` matters

Without `layout`, your rows are simply written one after another.

With `layout`, you gain a clean container for:

- grid wrappers,
- table shells,
- list containers,
- section headings,
- and any markup that should appear once around the full set.

A useful way to remember it is:

- `<face>` = per item,
- `<layout>` = once for the whole result.

---

## Example with `else-layout`

```html
<basis core="print" datamembername="inlineSource.products" run="atclient">
  <layout>
    <div class="grid">@child</div>
  </layout>

  <face filter="@inStock@ = 1">
    <div class="product available">@name@ — @price@</div>
  </face>

  <face>
    <div class="product unavailable">@name@</div>
  </face>

  <else-layout>
    <div class="empty">No matching products were found.</div>
  </else-layout>
</basis>
```

### Important point

`else-layout` is not only for a physically empty source.

It is also useful when your filters cause all rows to be excluded.

That makes it a natural partner for live-search and client-side filtering patterns.

---

## Multiple `face` blocks and row selection

One of the most useful `print` features is the ability to define more than one row template.

For example:

```html
<basis core="print" datamembername="inlineSource.users" run="atclient">
  <face filter="@role@ = 'admin'">
    <div class="user admin">Admin: @name@</div>
  </face>

  <face filter="@role@ = 'editor'">
    <div class="user editor">Editor: @name@</div>
  </face>

  <face>
    <div class="user">User: @name@</div>
  </face>
</basis>
```

This pattern lets you keep rendering logic declarative instead of scattering conditionals through custom JavaScript.

### A good practice

When you use multiple faces, place the most specific rules first and the most general fallback last.

That makes the file easier to read and debug.

---

## Using `<script type="text/template">` inside `face` and `layout`

In the uploaded BasisCore client examples, many templates are written inside script tags:

```html
<face>
  <script type="text/template">
    <span>@id@ (name is: @name@)</span>
    <br />
  </script>
</face>
```

You will also see this style in `<layout>` and `<else-layout>`.

### Why use this form?

It is especially helpful when:

- your template is multiline,
- you want to avoid HTML parsing side effects during authoring,
- or you want a clearer separation between the command structure and the template body.

Both inline HTML and template-script usage are common in BasisCore codebases. Choose the style that keeps the file easiest to maintain.

---

## Live updates with `$bc.setSource()`

`print` becomes much more useful once you understand that it is not only for initial rendering.

When a source changes, `print` can re-render based on the updated state.

Example:

```html
<input type="button" value="Set Source" onclick="clickHandler()" />

<basis core="print" datamembername="local.print" run="atclient">
  <layout>
    <script type="text/template">
      <ul>@child</ul>
    </script>
  </layout>

  <face>
    <li>@id@ — @name@</li>
  </face>
</basis>

<script>
  let i = 0;

  function clickHandler() {
    $bc.setSource("local.print", {
      id: i,
      name: `button-click-${i}`
    });
    i += 1;
  }
</script>
```

### What this demonstrates

- the UI is not fixed after the first render,
- `print` can react to runtime source updates,
- and the source itself becomes the contract between your JavaScript and your DOM.

That pattern is one of the key reasons BasisCore scales well in data-driven pages.

---

## `triggers`: re-render when other sources change

A `print` command can also depend on other sources through `triggers`.

```html
<basis core="print"
       datamembername="demo.data"
       run="atclient"
       triggers="demo.sort-by demo.filter-name"
       OnProcessing="manipulation">
  ...
</basis>
```

In this model:

- `demo.data` is the source being rendered,
- but `demo.sort-by` and `demo.filter-name` decide *when* the component should re-run,
- and `OnProcessing` can transform the source before it is rendered.

This is a very common pattern for:

- client-side sorting,
- live filtering,
- top-N lists,
- search result previews,
- and dashboard widgets.

---

## `OnProcessing`: transform data before rendering

One of the most practical advanced patterns is intercepting the source before the DOM is written.

Example:

```html
<basis core="print"
       datamembername="demo.data"
       run="atclient"
       triggers="demo.sort-by demo.filter-name"
       OnProcessing="manipulation">
  <layout>
    <script type="text/template">
      <table>
        <tbody>@child</tbody>
      </table>
    </script>
  </layout>

  <face>
    <script type="text/template">
      <tr>
        <td>@id@</td>
        <td>@name@</td>
        <td>@age@</td>
      </tr>
    </script>
  </face>
</basis>

<script>
  async function manipulation(args) {
    let sql = "select top 10 * from ? order by id desc";
    args.source = await $bc.util.source.runSqlAsync(args.source, sql, args.context);
  }
</script>
```

### Why this is powerful

It lets you keep your final HTML declarative while still doing advanced source logic such as:

- sorting,
- filtering,
- replacing the source,
- switching to a different source,
- generating derived rows,
- or shrinking a large dataset before display.

### Important caution

When you use `OnProcessing`, you are effectively introducing a data-transformation step into the rendering lifecycle.

That is powerful, but it also means debugging should start with the source state, not only the template.

---

## Key fields, append behavior, and stable rendering

The uploaded client examples also show an important real-world concern: **how repeated updates interact with row identity**.

When you publish data with a `keyFieldName`, BasisCore can treat rows as stable entities instead of anonymous repeated blocks.

Example source definition:

```javascript
const host = {
  sources: {
    'inlineSource.withKey': {
      options: {
        keyFieldName: 'id'
      },
      data: [
        { id: 1, name: 'A' },
        { id: 2, name: 'B' },
        { id: 3, name: 'C' }
      ]
    }
  }
};
```

And later:

```javascript
$bc.setSource('inlineSource.withKey', [
  { id: 1, name: 'A updated' },
  { id: 2, name: 'B updated' },
  { id: 3, name: 'C updated' }
], {
  keyFieldName: 'id',
  mergeType: basiscore.MergeType.append
});
```

### Why this matters for `print`

When row identity is stable:

- updates are more predictable,
- append/upsert behavior becomes safer,
- and interactive state tied to repeated rows is less likely to behave unexpectedly.

For merge behavior, see [`10-merge-strategies.md`](./10-merge-strategies.md).

---

## `if` on the `print` command

Like other BasisCore commands, `print` can be conditionally enabled.

```html
<basis core="print"
       datamembername="inlineSource.users"
       run="atclient"
       if="[##cms.user.isLoggedIn##]">
  <face>
    <div>@name@</div>
  </face>
</basis>
```

Use this when the *entire command* should be skipped unless a condition is true.

This is different from face-level filtering:

- `if` decides whether the command runs at all,
- `filter` decides which rows use which face.

That distinction is important in larger pages.

---

## `ignoreNullSource`

The reference lists `ignoreNullSource` as one of the important `print` attributes.

Use this conceptually when your page may render before a source is available, or when a missing source should not be treated as a hard failure in that render phase.

This is especially relevant in:

- progressively loaded pages,
- optional widgets,
- partial fragments,
- and pages where sources are published later through async flows.

Because source timing varies between projects, always test `ignoreNullSource` behavior together with your chosen run mode and source publication strategy.

For startup timing, see [`01-library-entry-point.md`](./01-library-entry-point.md) and [`04-run-modes.md`](./04-run-modes.md).

---

## A realistic table example

The `print` command is often used for table rendering.

```html
<basis core="print" datamembername="demo.users" run="atclient">
  <layout>
    <script type="text/template">
      <table class="users-table">
        <thead>
          <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Role</th>
          </tr>
        </thead>
        <tbody>@child</tbody>
      </table>
    </script>
  </layout>

  <face>
    <script type="text/template">
      <tr>
        <td>@id@</td>
        <td>@name@</td>
        <td>@role@</td>
      </tr>
    </script>
  </face>

  <else-layout>
    <div class="empty-table">No users available.</div>
  </else-layout>
</basis>
```

This pattern is simple, readable, and production-friendly.

---

## Common mistakes and debugging tips

## 1. Wrong `datamembername`

If nothing renders, first verify that the datamember path is correct.

This is the most common error.

## 2. Source exists, but the command does not re-run

If your UI should respond to changes in other sources, add the correct `triggers`.

## 3. All rows disappear because of filters

When you use multiple faces or restrictive filters, `else-layout` may render instead. That is often correct behavior, not a framework bug.

## 4. You changed the data, but the visual result is unstable

Check whether your source should have a `keyFieldName` and whether your merge strategy is appropriate.

## 5. Client/server confusion

If you use host-provided client-side sources, make sure the command is running in the correct mode, usually `run="atclient"`.

## 6. Lifecycle hooks make the result look “mysterious”

If `OnProcessing` is present, inspect that function before assuming the template is wrong. The source may have been replaced or transformed before rendering.

## 7. Empty output with no obvious error

Check all three layers:

1. did the source publish,
2. did `print` run,
3. did the template actually match and produce child output?

---

## A helpful mental model for medium-to-advanced JavaScript developers

If you come from React, Vue, template engines, or direct DOM scripting, the easiest way to understand `print` is this:

- it is **not** a virtual DOM,
- it is **not** just a string formatter,
- it is a **declarative row renderer attached to the BasisCore source lifecycle**.

That means your design work is usually split into two clean responsibilities:

- **JavaScript** decides what the source should be,
- **`print`** decides how that source becomes markup.

That separation is one of the strongest habits you can build when working with BasisCore.

---

## Recommended learning path after this chapter

Once `print` is clear, the next best chapters are:

- [`02-02-list.md`](./02-02-list.md) for list-oriented rendering and pagination semantics
- [`02-03-view.md`](./02-03-view.md) for single-record rendering
- [`03-binding-syntax.md`](./03-binding-syntax.md) for token and face binding details
- [`04-run-modes.md`](./04-run-modes.md) for client/server execution behavior
- [`09-context-source-api.md`](./09-context-source-api.md) for source access and lifecycle APIs
- [`10-merge-strategies.md`](./10-merge-strategies.md) for update behavior
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md) for lifecycle hooks and advanced orchestration

---

## Summary

`print` is the most generally useful display command in BasisCore.

Use it when you want:

- row-by-row rendering,
- declarative templates,
- optional wrapper markup,
- empty-state output,
- conditional row faces,
- and clean cooperation with BasisCore sources and lifecycle hooks.

If you master `print`, you have already learned one of the most important architectural patterns in the framework.
