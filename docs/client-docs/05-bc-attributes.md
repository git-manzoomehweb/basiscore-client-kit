# §5 — `bc-*` Attributes

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §5 Special `bc-*` attributes (on any HTML element)](./BasisCore-Complete-Reference-v2.39.6.md#5-special-bc--attributes-on-any-html-element)

This chapter explains **how `bc-*` attributes turn ordinary HTML elements into BasisCore-aware runtime publishers, which attributes are verified in the inspected v2.39.6 client source, how value publishing actually works, how `bc-ignore` changes traversal, and how to use these attributes safely in production pages without confusing them with `<basis core="...">` commands or internal `data-bc-*` runtime markers**.

For many teams, `bc-*` attributes are one of the most practical parts of BasisCore Client because they let you connect plain HTML controls directly to the source system without wrapping every interaction in a `<basis>` command. That makes them especially useful for:

- quick UI interactions,
- live filters,
- sort toggles,
- form submission into a source,
- search boxes,
- status switches,
- event-driven client-side workflows,
- and progressive enhancement on pages that already contain standard HTML.

This chapter connects especially closely to:

- [`02-16-callback.md`](./02-16-callback.md)
- [`02-17-input.md`](./02-17-input.md)
- [`02-18-select.md`](./02-18-select.md)
- [`02-19-form.md`](./02-19-form.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`04-run-modes.md`](./04-run-modes.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`17-data-bc-inventory.md`](./17-data-bc-inventory.md)

---

## What `bc-*` attributes are for

The `bc-*` attribute family gives you a lightweight way to make **regular HTML elements participate in BasisCore's source system**.

In practical terms, that means:

- the element listens for one or more DOM events,
- when one of those events fires, BasisCore reads the element's configured source id and value,
- BasisCore creates a source object,
- and that source is published into the current context.

This is fundamentally different from a render command such as `print`, `view`, `tree`, or `schema`.

Those commands are usually about **reading sources and producing UI output**.

`bc-*` attributes are usually about **capturing UI actions and publishing sources back into the runtime**.

So a good mental model is:

- `<basis core="print">` → *render from source to UI*
- `bc-triggers="..."` on a normal element → *publish from UI to source*

That distinction makes many real BasisCore pages much easier to understand.

---

## The short version

If you only remember a few rules, remember these:

1. `bc-triggers` is the attribute that makes an HTML element “active” for BasisCore.
2. Without `bc-triggers`, the element is just ordinary HTML.
3. Source id resolution is:
   - `bc-name`, if present,
   - otherwise `name`,
   - otherwise fallback to `cms.unknown`.
4. Value resolution is:
   - for an unchecked checkbox: `bc-off-value`, otherwise the literal string `"off"`,
   - otherwise `bc-value`,
   - otherwise the element's native `.value`, if it has one,
   - otherwise `null`.
5. `bc-ignore` tells the runtime to skip that element **and its subtree** during component extraction.
6. `bc-keyField`, `bc-statusField`, and `bc-merge` attach source options to the published source.
7. These attributes are evaluated at client side, so token expressions inside them can use the same binding system explained in [`03-binding-syntax.md`](./03-binding-syntax.md).

---

## Verified `bc-*` attributes in the inspected v2.39.6 source

The reverse-engineered reference lists the following special attributes for HTML elements:

| attribute | documented purpose |
|---|---|
| `bc-triggers` | event/source watch list that activates the element |
| `bc-name` | explicit source id |
| `bc-value` | explicit value expression |
| `bc-key` | row key for multi-row merges |
| `bc-keyField` | source key field name |
| `bc-statusField` | source status field name |
| `bc-merge` | merge strategy |
| `bc-off-value` | value for unchecked checkboxes |
| `bc-ignore` | skip the element during processing |

However, when documenting a production-grade guide, it is important to distinguish between **listed in the reverse-engineered inventory** and **clearly verified in the inspected source files**.

### Clearly verified in source code

The following are explicitly handled in the inspected TypeScript source:

- `bc-triggers`
- `bc-name`
- `bc-value`
- `bc-keyField`
- `bc-statusField`
- `bc-merge`
- `bc-off-value`
- `bc-ignore`

### Listed in the reference, but not clearly verified in the inspected TS files here

- `bc-key`

In this inspected client-source snapshot, `bc-key` is not clearly consumed by the same HTML element path that handles the other attributes. That means you should treat it as **reserved or unverified for this specific chapter**, unless you validate it in a broader code path or a runtime case of your own.

That is a good example of a general documentation rule for BasisCore:

> When a reverse-engineered inventory mentions an attribute, but the currently inspected implementation path does not clearly consume it, document it honestly as unverified instead of presenting it as fully confirmed behavior.

---

## `bc-*` vs `<basis core="...">`

A common source of confusion is that both systems are part of the same runtime, but they operate differently.

### `<basis core="...">`

A `<basis>` element with `run="atclient"` becomes a **client command component**.

Examples:

- `print`
- `view`
- `tree`
- `api`
- `dbsource`
- `schema`

These are discovered through the client command pipeline described in [`04-run-modes.md`](./04-run-modes.md).

### `bc-*` attributes on ordinary HTML

A normal HTML element becomes a **Basis tag** when it has `bc-triggers`.

Examples:

```html
<input type="text" bc-triggers="keyup" name="filter.keyword" />
<button bc-triggers="click" bc-name="event.refresh" bc-value="1">Refresh</button>
<form bc-triggers="submit" name="page.form"></form>
```

These are not `<basis>` commands. They are HTML elements that participate in BasisCore through the HTML-element component path.

This is why a page can contain both of these patterns at the same time:

- a `print` command that renders from a source,
- and normal HTML controls that publish new source values back into the page.

That combination is one of the most useful real-world BasisCore patterns.

---

## `bc-*` vs internal `data-bc-*`

Do not confuse the author-facing `bc-*` attributes with the much larger internal `data-bc-*` vocabulary documented in [`17-data-bc-inventory.md`](./17-data-bc-inventory.md).

### `bc-*`

These are author-facing attributes you write in your own markup.

Examples:

- `bc-triggers`
- `bc-name`
- `bc-value`
- `bc-ignore`

### `data-bc-*`

These are mostly runtime/internal attributes used by the framework itself.

Examples:

- `data-bc-init`
- `data-bc-answer-container`
- `data-bc-result`
- `data-bc-title`
- `data-bc-invalid`

Some `data-bc-*` attributes are created by the framework dynamically. Others belong to schema-generated markup. They are not the same as the lightweight HTML publishing attributes covered in this chapter.

A useful rule is:

> You usually **author** `bc-*`, but you usually **inspect** `data-bc-*` when debugging runtime output.

---

## How the client recognizes a `bc-*` element

In the inspected v2.39.6 client source, `Element.prototype.isBasisTag()` returns `true` when an element has `bc-triggers`.

That is the critical activation rule.

So for plain HTML elements:

- `bc-name` alone does not activate anything,
- `bc-value` alone does not activate anything,
- `bc-ignore` only changes traversal,
- but `bc-triggers` is what turns the element into an active BasisCore HTML publisher.

Conceptually, the rule is:

```ts
this.nodeType == Node.ELEMENT_NODE && this.hasAttribute("bc-triggers")
```

That is why the most important attribute in this family is `bc-triggers`.

---

## `bc-triggers`

### Purpose

`bc-triggers` defines **which DOM events will cause the element to publish a source**.

### Format

It is a space-separated list of event names.

Examples:

```html
<input bc-triggers="keyup" name="filter.keyword" />
<input bc-triggers="change input" name="range.age" type="range" />
<button bc-triggers="click" name="event.refresh">Refresh</button>
<form bc-triggers="submit" name="page.form"></form>
```

### Verified implementation behavior

During initialization, the client:

1. reads `bc-triggers`,
2. splits the string by spaces,
3. adds an event listener for each event name,
4. and marks the node with `data-bc-init` so listeners are not attached repeatedly.

This gives `bc-triggers` three important properties.

#### 1) It is event-driven, not polling-based

Nothing happens until one of the registered DOM events fires.

#### 2) It supports multiple events per element

For example, a text input can publish on both `change` and `keyup`.

#### 3) It is raw DOM event naming

The client does not impose a special custom syntax here. It simply registers listeners for the event names you provide.

So values such as these are natural and useful:

- `click`
- `change`
- `keyup`
- `input`
- `submit`
- `focus`
- `dblclick`

You should still choose events deliberately. For example:

- use `keyup` for live filtering,
- use `change` for deliberate field commitment,
- use `input` for sliders or color pickers,
- use `submit` for form serialization,
- use `click` for action buttons or sort toggles.

### Example — live keyword filter

```html
<label>
  Search:
  <input type="text" name="filter.keyword" bc-triggers="keyup change" />
</label>
```

This lets the field publish `filter.keyword` on every keyup and again on change.

### Practical advice

For text boxes, `keyup change` is often a good compromise.

For large pages or expensive downstream rendering, you may still prefer:

- only `change`,
- or a debounced custom layer on top of the published source.

`bc-triggers` itself does not add debounce logic.

---

## `bc-name`

### Purpose

`bc-name` explicitly sets the source id that will be published when the event fires.

### Resolution order

In the inspected source, the id is resolved like this:

1. `bc-name`
2. `name`
3. fallback to `cms.unknown`

This means `bc-name` is an **override**, not the only way to name a source.

### Example — explicit source id

```html
<button bc-triggers="click" bc-name="event.refresh" bc-value="1">
  Refresh
</button>
```

When clicked, this publishes a source whose id is `event.refresh`.

### Example — falling back to native `name`

```html
<input type="text" name="filter.city" bc-triggers="change" />
```

This publishes to `filter.city` even though `bc-name` is omitted.

### Example — no name at all

```html
<div bc-triggers="click" bc-value="hello">Click me</div>
```

Without `bc-name` or `name`, the client falls back to `cms.unknown`.

That is sometimes useful for quick debugging, but not a good habit in production code.

### Practical advice

Use `name` when the HTML element already semantically has a single source purpose.

Use `bc-name` when:

- you want to avoid conflicting with normal form naming semantics,
- the element is not a native input/form control,
- or you want the publishing name to be explicit and self-documenting.

---

## `bc-value`

### Purpose

`bc-value` explicitly defines the value that will be published.

If it is absent, the runtime tries to use the element's native `.value`.

### Resolution order

For non-checkbox flows, value resolution is:

1. `bc-value`
2. native element `.value`
3. `null` if no value can be read

### Why this matters

This is what makes `bc-*` useful on elements that are **not** traditional form controls.

Examples include:

- `<button>`
- `<div>`
- `<span>`
- clickable table headers
- custom UI wrappers

Because these may not have meaningful native values, `bc-value` lets you publish a controlled literal or tokenized value.

### Example — button publishes its native `value`

```html
<button name="cms.test" bc-triggers="click" value="button.value">
  Publish native value
</button>
```

### Example — button publishes a tokenized `bc-value`

```html
<button name="cms.test" bc-triggers="click" bc-value="button.bc-value = [##cms.cms.date##]">
  Publish computed value
</button>
```

### Example — clickable column sort headers

```html
<th bc-triggers="click" name="demo.sort-by" bc-value="name">Name</th>
<th bc-triggers="click" name="demo.sort-by" bc-value="age">Age</th>
```

This is a very natural BasisCore pattern.
Each click publishes a sort key into the same source id.

### Token support

Because attribute values are resolved through the runtime token system, `bc-value` can include binding expressions.

That means constructs like these are valid and useful:

```html
<button bc-triggers="click" name="event.time" bc-value="[##cms.cms.time2##]">
  Publish current time token
</button>
```

See [`03-binding-syntax.md`](./03-binding-syntax.md) for the token rules.

### Practical advice

Use `bc-value` when:

- the element does not have a meaningful `.value`,
- the published value should not depend on the visible label,
- you want a constant command-like payload,
- or you want to publish a tokenized/computed value.

---

## `bc-off-value`

### Purpose

`bc-off-value` defines the value to publish when a checkbox is **unchecked**.

This behavior is special to the checkbox path in the inspected source.

### Verified behavior

For checkbox elements, if the box is not checked:

1. the runtime first tries `bc-off-value`,
2. if that is missing, it falls back to the literal string `"off"`.

If the box **is** checked, the normal value flow is used instead:

1. `bc-value`,
2. otherwise native `.value`.

### Example — explicit on/off strings

```html
<input
  type="checkbox"
  bc-triggers="change"
  name="filter.active"
  bc-value="1"
  bc-off-value="0"
/>
```

This gives you very stable downstream semantics.

### Example — default unchecked fallback

```html
<input type="checkbox" bc-triggers="change" name="cms.cbox" value="enabled" />
```

When checked, this publishes `enabled`.
When unchecked, it publishes `off`.

### Why this matters

Without `bc-off-value`, many UI toggles become ambiguous after they are unchecked. Publishing an explicit off value usually makes filters, state toggles, and server communication much easier to reason about.

### Practical advice

Whenever a checkbox controls business logic, prefer an explicit pair such as:

- `1` / `0`
- `true` / `false`
- `enabled` / `disabled`
- `view` / `edit`

This avoids relying on the framework default `"off"` unless that is actually what you want.

---

## `bc-keyField`

### Purpose

`bc-keyField` sets the `keyFieldName` option on the source being published.

This matters when the receiving source will be merged instead of just replaced.

### Practical meaning

When a source is published with a key field, downstream merge logic can treat rows as identifiable records rather than anonymous append-only items.

### Example

```html
<form bc-triggers="submit" name="page.form" bc-keyField="id">
  <input name="id" />
  <input name="name" />
  <button type="submit">Save</button>
</form>
```

Now the resulting source carries the key field name `id`.

### Why it is useful

This is especially relevant for add/edit/delete flows where repeated submissions should update or remove a row by its id instead of producing uncontrolled duplicates.

See [`10-merge-strategies.md`](./10-merge-strategies.md) for the merge model.

---

## `bc-statusField`

### Purpose

`bc-statusField` sets the `statusFieldName` option on the source being published.

### Typical use

This is usually paired with row-oriented workflows where the payload indicates not just *which* record is being sent, but also *what operation* the row represents.

Typical examples include:

- add,
- edit,
- delete,
- activate,
- deactivate.

### Example

```html
<form
  bc-triggers="submit"
  name="page.form"
  bc-keyField="id"
  bc-statusField="status"
>
  <input name="id" />
  <input name="name" />
  <select name="status">
    <option value="0">Add</option>
    <option value="1">Edit</option>
    <option value="2">Delete</option>
  </select>
  <button type="submit">Submit</button>
</form>
```

This is a very practical pattern because the published source now carries both:

- the record key, and
- the field that expresses the intended operation.

---

## `bc-merge`

### Purpose

`bc-merge` sets the merge strategy used when the source is published.

In the inspected HTML component source, the runtime:

1. reads the raw attribute value,
2. lowercases it,
3. maps it into the merge enum,
4. and attaches it as source metadata.

### Documented values

The broader reference lists these merge strategies:

- `replace`
- `append`
- `push`
- `join`

For interactive HTML publishing, the most common and practical values are usually:

- `replace`
- `append`

### Example — append form submissions into a row collection

```html
<form
  bc-triggers="submit"
  name="page.form"
  bc-keyField="id"
  bc-statusField="status"
  bc-merge="append"
>
  <input name="id" />
  <input name="name" />
  <select name="status">
    <option value="0">Add</option>
    <option value="1">Edit</option>
    <option value="2">Delete</option>
  </select>
  <button type="submit">Submit</button>
</form>
```

### Example — tokenized merge selection

```html
<select name="form.mergeMode" bc-triggers="change">
  <option value="append">Append</option>
  <option value="replace">Replace</option>
</select>

<form
  bc-triggers="submit"
  name="page.form"
  bc-keyField="id"
  bc-statusField="status"
  bc-merge="[##form.mergeMode.value|(append)##]"
>
  ...
</form>
```

This pattern appears naturally in the example set and is very useful when experimenting with client-side row updates.

### Practical advice

Use:

- `replace` when the element should overwrite the source,
- `append` when you are publishing record-like items into a growing dataset,
- `push` only when you clearly want append-only behavior,
- and treat `join` as a more advanced/source-level concept unless you have validated a specific use case for interactive HTML publishing.

---

## `bc-ignore`

### Purpose

`bc-ignore` tells the runtime to **skip an element during traversal/extraction**.

### Verified behavior

In the inspected component collection logic, `isIgnoreTag()` is checked while walking the DOM.
If an element is ignored, the runtime does not process that element as a Basis tag or as a text/attribute-bearing element in that traversal path.

Practically, that means the subtree under an ignored node is treated as outside the active BasisCore extraction pipeline.

### Why it matters

`bc-ignore` is useful when you have a subtree that contains markup which should remain untouched by the client scanner.

Examples:

- third-party widgets,
- embedded HTML fragments,
- copied template samples,
- code examples shown to users,
- or regions that accidentally contain token-like syntax you do not want processed.

### Example

```html
<div bc-ignore>
  <input type="text" bc-triggers="keyup" name="this.will.not.activate" />
  [##this.token.will.not.be.processed.here##]
</div>
```

### Practical advice

Use `bc-ignore` sparingly and intentionally.

It is very useful for isolating special regions, but overusing it can make a page hard to debug because you may forget that an entire subtree is invisible to the normal BasisCore extraction pass.

---

## The runtime publishing flow

It is worth understanding the real runtime flow, because most practical debugging questions eventually reduce to one of these steps.

### Step 1 — the page is scanned

The runtime walks the DOM and looks for:

- client `<basis>` commands,
- HTML Basis tags (`bc-triggers`),
- attribute tokens,
- and text tokens.

Ignored regions are skipped.

### Step 2 — `bc-triggers` elements are initialized

For each HTML Basis tag, the runtime reads the trigger list and attaches DOM listeners.

It also sets `data-bc-init` so initialization is not duplicated.

### Step 3 — an event fires

A user action such as `click`, `keyup`, `change`, or `submit` triggers the element's handler.

### Step 4 — `preventDefault()` is called

In the inspected HTML component implementation, the event handler calls `event?.preventDefault()`.

This is a very important behavior.

It means:

- `submit` will not perform the browser's default page submission,
- a clickable control may suppress its default native action,
- and BasisCore takes ownership of that interaction path.

For forms, this is usually exactly what you want.

### Step 5 — source id is resolved

The runtime resolves:

- `bc-name`, otherwise
- `name`, otherwise
- fallback `cms.unknown`.

### Step 6 — value is resolved

The runtime resolves the outgoing value using the rules described earlier.

### Step 7 — source options are attached

If present, the following options are attached to the outgoing source:

- `keyFieldName`
- `statusFieldName`
- `mergeType`

### Step 8 — lifecycle hooks may intercept

The HTML element path can participate in the same broader lifecycle callback model:

- `OnProcessing`
- `OnRendering`
- `OnRendered`
- `OnProcessed`

These are discussed more broadly in [`16-group-callback-exposer.md`](./16-group-callback-exposer.md).

### Step 9 — the source is published into context

The runtime publishes the source through the context.

From that point onward, any listening commands or callbacks can react to the new source state.

---

## Real-world usage patterns

The most useful way to learn `bc-*` attributes is through patterns rather than isolated syntax.

### Pattern 1 — live filter input

```html
<label>
  Keyword:
  <input type="text" name="filter.keyword" bc-triggers="keyup change" />
</label>

<basis core="callback" run="atclient" triggers="filter.keyword" method="onKeywordChanged"></basis>
```

Use this when the page should respond immediately as the user types.

### Pattern 2 — sort toggles in a table header

```html
<table>
  <thead>
    <tr>
      <th name="demo.sort-by" bc-triggers="click" bc-value="id">Id</th>
      <th name="demo.sort-by" bc-triggers="click" bc-value="name">Name</th>
      <th name="demo.sort-by" bc-triggers="click" bc-value="age">Age</th>
    </tr>
  </thead>
</table>
```

This is a very clean pattern because:

- no special button wrapper is required,
- the clicked UI element directly expresses the published sort key,
- and the rest of the page can simply react to `demo.sort-by`.

### Pattern 3 — explicit action button

```html
<button bc-triggers="click" bc-name="event.refresh" bc-value="1">
  Refresh Data
</button>
```

Use this when you want a command-like event source.

### Pattern 4 — checkbox as state toggle

```html
<label>
  <input
    type="checkbox"
    name="ui.mode"
    bc-triggers="change"
    bc-value="view"
    bc-off-value="edit"
    checked
  />
  View mode
</label>
```

This is especially nice because it makes the unchecked state explicit.

### Pattern 5 — client-side form row publishing

```html
<form
  bc-triggers="submit"
  name="page.form"
  bc-keyField="id"
  bc-statusField="status"
  bc-merge="append"
>
  <label>Id: <input name="id" /></label>
  <label>Name: <input name="name" /></label>
  <label>
    Status:
    <select name="status">
      <option value="0">Add</option>
      <option value="1">Edit</option>
      <option value="2">Delete</option>
    </select>
  </label>
  <button type="submit">Submit</button>
</form>

<basis core="print" run="atclient" datamembername="page.form">
  <face>
    <div>@id@ — @name@ (@status@)</div>
  </face>
</basis>
```

This is one of the best patterns for understanding how HTML event publishing and render commands work together.

### Pattern 6 — non-input element as publisher

```html
<div
  name="cms.test"
  bc-triggers="click"
  bc-value="div clicked at [##cms.cms.time2##]"
  style="display:inline-block;border:1px solid #999;padding:6px;cursor:pointer"
>
  Click me
</div>
```

This shows why `bc-*` is broader than “form binding.”
It can turn many ordinary HTML elements into lightweight event publishers.

---

## Practical debugging checklist

When a `bc-*` element does not seem to work, check these in order.

### 1) Does the element have `bc-triggers`?

Without `bc-triggers`, it is not an active Basis tag.

### 2) Is the event name correct?

Examples:

- `keyup`
- `change`
- `click`
- `submit`
- `input`

A typo here means no listener will fire.

### 3) Is the element inside a `bc-ignore` subtree?

If so, it will be skipped during extraction.

### 4) Does the element have a source name?

Check whether you intended:

- `bc-name`, or
- `name`.

If neither is present, the source becomes `cms.unknown`.

### 5) Is the value really what you think it is?

Remember the resolution order:

- unchecked checkbox → `bc-off-value` or `"off"`
- otherwise `bc-value`
- otherwise native `.value`

### 6) Are you depending on default browser behavior?

Remember that the runtime calls `preventDefault()` inside the event handler.

That is usually good for forms, but it matters when you expect a native action such as normal form submission or default navigation.

### 7) Are downstream commands listening to the same source id?

If the HTML element publishes `demo.sort-by`, but the callback or render command expects `demo.sort`, nothing will connect.

### 8) Are tokens inside `bc-value` resolvable in the current context?

If your `bc-value` includes `[##...##]`, verify that the referenced source exists.

### 9) Is the page actually running BasisCore Client?

Make sure the client library is loaded and initialized in a normal page lifecycle.

### 10) Was the element initialized more than once?

Normally the runtime guards against duplicate initialization using `data-bc-init`. If you are manipulating DOM fragments dynamically, make sure your fragment lifecycle is coherent.

---

## Design guidelines for production use

### Prefer stable, descriptive source ids

Good:

- `filter.keyword`
- `event.refresh`
- `page.form`
- `demo.sort-by`

Weak:

- `test`
- `x`
- unnamed fallbacks into `cms.unknown`

### Prefer explicit off-states for checkboxes

This makes downstream logic much cleaner.

### Use `bc-value` for command-like interactions

If the element acts like a command button, a literal or tokenized `bc-value` is usually clearer than relying on a visible label or a native value by accident.

### Keep HTML publishers small and composable

Do not try to encode too much business logic into a single element. Publish a clean source, then let callbacks, sources, or render commands respond.

### Use `bc-ignore` as a boundary tool, not as a patch for confusion

It is powerful, but it should mark intentional boundaries.

### Keep naming consistent across the page

If your filter sources are under `filter.*`, keep them under `filter.*`.
If your event sources are under `event.*`, keep them under `event.*`.

This matters more than it first appears because BasisCore pages often become much easier to debug when source namespaces are disciplined.

---

## Important implementation nuances worth remembering

These details are small, but they matter.

### `bc-triggers` uses space splitting

So write:

```html
bc-triggers="keyup change"
```

not comma-separated forms such as:

```html
bc-triggers="keyup,change"
```

unless you have separately validated that in your own layer.

### The handler always calls `preventDefault()`

This is a very important operational behavior, especially for forms and interactive controls.

### The element is marked with `data-bc-init`

That is an internal runtime marker used to avoid duplicate listener wiring.

### Merge metadata is attached to the source object, not magically applied by the element alone

The element publishes a source plus options. The usefulness of those options depends on how downstream consumers and source merge logic process them.

### `bc-key` is not clearly verified in this inspected HTML element path

Do not build critical documentation or production assumptions around it until you confirm it in your own runtime tests or a broader source inspection.

---

## A complete mini example

The following page demonstrates several `bc-*` attributes working together.

```html
<label>
  Search:
  <input type="text" name="filter.keyword" bc-triggers="keyup change" />
</label>

<label>
  Active only:
  <input
    type="checkbox"
    name="filter.active"
    bc-triggers="change"
    bc-value="1"
    bc-off-value="0"
  />
</label>

<div style="margin-top:10px">
  <button bc-triggers="click" bc-name="event.refresh" bc-value="1">Refresh</button>
  <button bc-triggers="click" bc-name="demo.sort-by" bc-value="name">Sort by name</button>
  <button bc-triggers="click" bc-name="demo.sort-by" bc-value="age">Sort by age</button>
</div>

<form
  style="margin-top:16px"
  bc-triggers="submit"
  name="page.form"
  bc-keyField="id"
  bc-statusField="status"
  bc-merge="append"
>
  <input name="id" placeholder="id" />
  <input name="name" placeholder="name" />
  <select name="status">
    <option value="0">Add</option>
    <option value="1">Edit</option>
    <option value="2">Delete</option>
  </select>
  <button type="submit">Submit row</button>
</form>

<basis core="callback" run="atclient" triggers="filter.keyword filter.active event.refresh demo.sort-by page.form" method="logChanges"></basis>

<script>
  function logChanges(args) {
    console.log("Source changed:", args?.source);
  }
</script>
```

This single page demonstrates:

- text publishing,
- checkbox on/off publishing,
- button-driven event publishing,
- sort-key publishing,
- form submission into a row source,
- and callback-based observation of the resulting source updates.

That is already enough to power a large number of real admin/workspace interactions.

---

## Summary

`bc-*` attributes are the lightweight HTML-side publishing system in BasisCore Client.

Their main role is to let ordinary HTML elements produce source updates without needing to wrap every interaction inside a `<basis>` command.

The most important rules are:

- `bc-triggers` activates the element,
- `bc-name` overrides `name` for source id selection,
- `bc-value` overrides native element value resolution,
- `bc-off-value` gives checkboxes a stable unchecked payload,
- `bc-keyField`, `bc-statusField`, and `bc-merge` attach merge-oriented source metadata,
- and `bc-ignore` excludes a subtree from normal extraction.

When used well, `bc-*` attributes make BasisCore pages feel much more natural because you can keep standard HTML semantics while still participating in the same source-driven runtime model that powers commands like `print`, `view`, `dbsource`, `api`, and `schema`.

The best way to think about them is simple:

> `bc-*` attributes are the bridge from **user interaction** to **BasisCore source publication**.

---

## Suggested next reading

After this chapter, the most natural follow-up files are:

- [`06-host-configuration.md`](./06-host-configuration.md)
- [`07-builtin-sources.md`](./07-builtin-sources.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`17-data-bc-inventory.md`](./17-data-bc-inventory.md)

These chapters complete the operational picture around how HTML publishers, runtime context, and source-driven rendering work together.
