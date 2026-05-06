# §2 — Core Commands Overview

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §2-the-18-core-commands-ioc-registered](./BasisCore-Complete-Reference-v2.39.6.md#2-the-18-core-commands-ioc-registered)

This chapter explains **what BasisCore commands are, how they are grouped, when each group participates in the rendering lifecycle, and how the command families work together in a real page**.

If chapter 1 explained **how BasisCore enters the page**, this chapter explains **what BasisCore actually does once it starts processing the DOM**.

In practice, almost every BasisCore page is built from a combination of these command families:

- **data commands** that create or publish sources,
- **display commands** that render those sources,
- **control-flow commands** that orchestrate composition and behavior,
- **form and schema commands** that turn metadata and user input into live UI.

---

## Why this chapter matters

Developers often learn BasisCore command by command, which is useful at the beginning, but it can also hide the architectural pattern of the library.

When you understand the full command inventory as a system, several things become clearer:

- why some commands produce data while others only consume it,
- why some commands are mainly declarative and others are lifecycle-oriented,
- why `call` behaves differently from `print`,
- why `schema` is much larger than a typical render command,
- and why later chapters such as [`11-component-priority.md`](./11-component-priority.md), [`14-call-command.md`](./14-call-command.md), [`15-api-command.md`](./15-api-command.md), and [`16-group-callback-exposer.md`](./16-group-callback-exposer.md) matter to real-world debugging.

This overview gives you the mental map you need before going deeper into each individual command file from [`02-01-print.md`](./02-01-print.md) through [`02-21-component.md`](./02-21-component.md).

---

## What a “core command” means in BasisCore

A BasisCore command is a **registered runtime component** that is normally declared with the `<basis>` element and selected by its `core` attribute.

A simple example:

```html
<basis core="api" run="atclient" name="products" url="/api/products"></basis>

<basis core="print" datamembername="products.list" run="atclient">
  <face>
    <div>@name@ — @price@</div>
  </face>
</basis>
```

Here, two different commands cooperate:

- `api` retrieves data and publishes it as a source,
- `print` consumes that source and turns rows into HTML.

That pattern is fundamental in BasisCore: **commands are small runtime roles with clear responsibilities**.

---

## The command inventory in one view

The reverse-engineered reference groups the commands into five families. In day-to-day work, this is the most practical classification to memorize.

| Family | Purpose | Commands |
|---|---|---|
| **Display** | Render data into visual output | `print`, `list`, `view`, `tree`, `chart` |
| **Schema & forms** | Build metadata-driven form systems | `schema`, `schemalist`, `schemauploader` |
| **Data sources** | Produce or expose data to the runtime | `inlinesource`, `dbsource`, `api`, `cookie` |
| **Control flow** | Compose, scope, repeat, or react | `call`, `group`, `repeater`, `callback` |
| **Form / interactive** | Attach interactive behavior to inputs and dynamic controls | `input`, `select`, `form`, `unknown-html`, `component` |

Related deeper chapters:

- Display details: [`02-01-print.md`](./02-01-print.md), [`02-02-list.md`](./02-02-list.md), [`02-03-view.md`](./02-03-view.md), [`02-04-tree.md`](./02-04-tree.md), [`02-05-chart.md`](./02-05-chart.md), and the full chart chapter [`12-chart-component.md`](./12-chart-component.md)
- Schema details: [`02-06-schema.md`](./02-06-schema.md), [`02-07-schemalist.md`](./02-07-schemalist.md), [`02-08-schemauploader.md`](./02-08-schemauploader.md), and the larger schema chapter [`13-schema-component.md`](./13-schema-component.md)
- Data commands: [`02-09-inlinesource.md`](./02-09-inlinesource.md), [`02-10-dbsource.md`](./02-10-dbsource.md), [`02-11-api.md`](./02-11-api.md), [`02-12-cookie.md`](./02-12-cookie.md)
- Control flow: [`02-13-call.md`](./02-13-call.md), [`02-14-group.md`](./02-14-group.md), [`02-15-repeater.md`](./02-15-repeater.md), [`02-16-callback.md`](./02-16-callback.md)
- Interactive: [`02-17-input.md`](./02-17-input.md), [`02-18-select.md`](./02-18-select.md), [`02-19-form.md`](./02-19-form.md), [`02-20-unknown-html.md`](./02-20-unknown-html.md), [`02-21-component.md`](./02-21-component.md)

---

## A note about the “18 commands” label

The master reference section is titled **“The 18 Core Commands”**, but the grouped inventory shown there surfaces more names when listed family by family, especially in the interactive family.

For documentation and practical development, the safest approach is:

- treat the section as the authoritative **command overview**,
- treat the family lists above as the authoritative **developer-facing inventory**,
- and verify the exact runtime registration in the bundle only when you need strict low-level counting for reverse-engineering or framework maintenance.

In other words, for building applications, you should focus less on the historical count in the title and more on **which command is appropriate for the job**.

---

## The five command families, explained

## 1. Display commands

Display commands take a source, a current context, or a structured dataset and turn it into visible output.

### Included commands

- [`print`](./02-01-print.md)
- [`list`](./02-02-list.md)
- [`view`](./02-03-view.md)
- [`tree`](./02-04-tree.md)
- [`chart`](./02-05-chart.md)

### When to use them

Use these commands when you already have data and your main problem is **presentation**.

### Mental model

- `print` is the general-purpose row renderer.
- `list` is a list-oriented renderer with pagination semantics.
- `view` is optimized for a single-record perspective.
- `tree` is for hierarchical relationships such as parent/child records.
- `chart` renders numeric and grouped data into D3-based charts.

### Example

```html
<basis core="api" run="atclient" name="products" url="/api/products"></basis>

<basis core="print" datamembername="products.list" run="atclient">
  <face>
    <article class="product-card">
      <h3>@name@</h3>
      <p>Price: @price@</p>
    </article>
  </face>
</basis>
```

In this example, the display command is not responsible for fetching the data. It only renders what it receives.

---

## 2. Schema & forms commands

These commands power BasisCore’s metadata-driven form subsystem.

### Included commands

- [`schema`](./02-06-schema.md)
- [`schemalist`](./02-07-schemalist.md)
- [`schemauploader`](./02-08-schemauploader.md)

### When to use them

Use these commands when your UI should be generated from schema definitions rather than handwritten form HTML.

### Mental model

- `schema` is the large form builder and renderer.
- `schemalist` works with collections of schema-driven items.
- `schemauploader` handles schema-aware file upload workflows.

### Why this family matters

This is one of the most powerful parts of BasisCore, but also one of the most complex. It introduces its own vocabulary, internal structure, `data-bc-*` attributes, control factories, layout system, and lifecycle behavior.

For serious implementation work, this overview is not enough; you should continue into [`13-schema-component.md`](./13-schema-component.md).

---

## 3. Data source commands

These commands produce data for the rest of the system.

### Included commands

- [`inlinesource`](./02-09-inlinesource.md)
- [`dbsource`](./02-10-dbsource.md)
- [`api`](./02-11-api.md)
- [`cookie`](./02-12-cookie.md)

### When to use them

Use these commands when your main goal is to **create, fetch, transform, or expose a source** that other commands can consume.

### Mental model

- `inlinesource` publishes static or host-provided data.
- `dbsource` works with AlaSQL and SQL-like client-side data operations.
- `api` connects to REST or HTTP endpoints.
- `cookie` exposes cookie-backed values as a source.

### Example

```html
<basis core="inlinesource" name="settings" run="atclient">
  <member name="ui" format="json">{"theme":"dark","language":"en"}</member>
</basis>

<basis core="view" datamembername="settings.ui" run="atclient">
  <face>
    <div>Theme: @theme@</div>
  </face>
</basis>
```

The pattern is always the same:

1. a source command publishes data,
2. another command consumes it.

---

## 4. Control-flow commands

These commands do not primarily exist to display data. They manage **composition, scoping, repetition, or reaction**.

### Included commands

- [`call`](./02-13-call.md)
- [`group`](./02-14-group.md)
- [`repeater`](./02-15-repeater.md)
- [`callback`](./02-16-callback.md)

### When to use them

Use these commands when you need to control **how the page is assembled or how runtime behavior should respond to source changes**.

### Mental model

- `call` includes external content or executes fetch-based composition.
- `group` creates a scoped context and can override options for children.
- `repeater` repeats a child structure over a source.
- `callback` bridges source updates into JavaScript functions.

### Example

```html
<basis core="group" options="{ settings: { 'default.call.verb': 'GET' } }">
  <basis core="callback" method="logState" triggers="cms.query products"></basis>
</basis>
```

This is not about visual rendering. It is about **behavior and scope**.

---

## 5. Form / interactive commands

These commands support interactive HTML controls and dynamic, user-facing behavior.

### Included commands

- [`input`](./02-17-input.md)
- [`select`](./02-18-select.md)
- [`form`](./02-19-form.md)
- [`unknown-html`](./02-20-unknown-html.md)
- [`component`](./02-21-component.md)

### When to use them

Use these commands when you need command-driven behavior around input elements, form containers, fallback HTML handling, or pluggable dynamic components.

### Mental model

- `input` wraps and coordinates BasisCore-aware input behavior.
- `select` does the same for select controls.
- `form` provides the form-level container logic.
- `unknown-html` acts as a fallback renderer.
- `component` loads a dynamic component, such as `component.bc.timepicker`.

### Important perspective

This family is where BasisCore starts to feel more like a UI runtime than a simple template engine. It is also the family most likely to intersect with the schema subsystem and `bc-*` attributes described later in [`05-bc-attributes.md`](./05-bc-attributes.md).

---

## How these commands cooperate in a real page

The easiest way to understand BasisCore is to see commands as a pipeline.

### Typical pipeline

1. **Data is created or fetched**
   - `inlinesource`, `api`, `dbsource`, or `cookie`
2. **Scope or composition is prepared**
   - `group`, `call`, `repeater`, `callback`
3. **UI is rendered**
   - `print`, `view`, `list`, `tree`, `chart`
4. **Interaction is attached**
   - `input`, `select`, `form`, `component`
5. **Schema subsystems build richer interfaces when needed**
   - `schema`, `schemalist`, `schemauploader`

### A compact example

```html
<!-- 1) Fetch data -->
<basis core="api"
       run="atclient"
       name="products"
       url="/api/products"
       method="POST">
</basis>

<!-- 2) React to source changes -->
<basis core="callback"
       method="onProductsUpdated"
       triggers="products">
</basis>

<!-- 3) Render cards -->
<basis core="print"
       run="atclient"
       datamembername="products.list">
  <face>
    <div class="card">
      <strong>@name@</strong>
      <span>@price@</span>
    </div>
  </face>
</basis>
```

This pattern is simple, but it captures the whole architectural idea:

- one command produces data,
- another reacts to lifecycle changes,
- another renders the result.

---

## Choosing the right command

A common beginner mistake is to choose commands by syntax similarity instead of by responsibility.

Use this decision guide:

### If your main task is… fetch or expose data
Use:

- `api`
- `inlinesource`
- `dbsource`
- `cookie`

### If your main task is… show existing data
Use:

- `print`
- `view`
- `list`
- `tree`
- `chart`

### If your main task is… generate a form from metadata
Use:

- `schema`
- `schemalist`
- `schemauploader`

### If your main task is… compose or control runtime behavior
Use:

- `call`
- `group`
- `repeater`
- `callback`

### If your main task is… add command-driven interactivity
Use:

- `input`
- `select`
- `form`
- `component`
- `unknown-html`

This distinction sounds obvious, but it reduces a lot of design confusion in medium and large BasisCore projects.

---

## Command selection and lifecycle timing

Not all commands behave at the same stage of execution.

For example:

- `call` is high-priority and tends to participate early because it may bring in external fragments.
- render commands usually run in the normal rendering phase.
- source-aware attribute behavior may be triggered later or reactively.

This is why a page may behave differently depending on whether you are:

- loading fragments externally,
- setting sources before render,
- or depending on callbacks after sources are published.

To understand that in detail, continue to [`11-component-priority.md`](./11-component-priority.md) and [`09-context-source-api.md`](./09-context-source-api.md).

---

## Relationship between commands and `bc-*` attributes

Not every interactive feature in BasisCore must be expressed through a `<basis>` command.

Some behavior can also be attached through HTML attributes such as:

- `bc-triggers`
- `bc-name`
- `bc-value`
- `bc-key`
- `bc-merge`

That means BasisCore has **two complementary control surfaces**:

1. **command-based behavior** through `<basis core="...">`
2. **attribute-based behavior** through `bc-*` attributes on native HTML elements

This becomes especially important in forms and custom UI work.

See [`05-bc-attributes.md`](./05-bc-attributes.md) for the full attribute model.

---

## A practical reading path for developers

If you are studying the framework progressively, this order is effective:

1. [`01-library-entry-point.md`](./01-library-entry-point.md)
2. this file: `02-00-core-commands-overview.md`
3. [`03-binding-syntax.md`](./03-binding-syntax.md)
4. [`06-host-configuration.md`](./06-host-configuration.md)
5. data commands: [`02-09-inlinesource.md`](./02-09-inlinesource.md), [`02-11-api.md`](./02-11-api.md)
6. render commands: [`02-01-print.md`](./02-01-print.md), [`02-03-view.md`](./02-03-view.md)
7. orchestration commands: [`02-13-call.md`](./02-13-call.md), [`02-14-group.md`](./02-14-group.md), [`02-16-callback.md`](./02-16-callback.md)
8. advanced systems: [`12-chart-component.md`](./12-chart-component.md), [`13-schema-component.md`](./13-schema-component.md)

That sequence moves from **bootstrapping**, to **command map**, to **binding**, to **sources**, to **rendering**, to **advanced runtime patterns**.

---

## Common misunderstandings

### “All commands render HTML.”
No. Many commands primarily create sources or control runtime flow.

### “`api` and `print` are interchangeable because both appear in the page.”
No. `api` is a data producer. `print` is a visual consumer.

### “`schema` is just a prettier `form`.”
No. `schema` is a much larger metadata-driven subsystem.

### “Control-flow commands are optional extras.”
Not in serious projects. `call`, `group`, `callback`, and `repeater` are often what make larger BasisCore applications maintainable.

### “Interactive behavior always requires custom JavaScript.”
Not necessarily. BasisCore supports a large amount of declarative behavior through commands and `bc-*` attributes.

---

## Summary

The Core Commands chapter is the command map of BasisCore.

At a practical level, you should remember this structure:

- **Data commands** create sources.
- **Display commands** render sources.
- **Control-flow commands** orchestrate composition and reaction.
- **Schema commands** build metadata-driven form systems.
- **Interactive commands** connect runtime logic to user-facing controls.

Once this model is clear, the rest of the documentation becomes much easier to navigate because you stop seeing BasisCore as a collection of unrelated tags and start seeing it as a **runtime with distinct command roles**.

---

## Next files to read

- [`02-01-print.md`](./02-01-print.md)
- [`02-09-inlinesource.md`](./02-09-inlinesource.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-13-call.md`](./02-13-call.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`11-component-priority.md`](./11-component-priority.md)

---

## Notes for future refinement

This chapter intentionally focuses on the architectural overview. Low-level attributes, per-command edge cases, and implementation-specific behavior are documented in the dedicated command files and advanced chapters.
