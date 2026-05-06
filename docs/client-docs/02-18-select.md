# §2.18 — `select` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §2 The 18 Core Commands / Form & interactive](./BasisCore-Complete-Reference-v2.39.6.md#2-the-18-core-commands-ioc-registered)

This chapter explains **what `select` really means in BasisCore Client v2.39.6, how HTML `<select>` elements publish values into the BasisCore source repository, what the validated source code actually does, and how to use this behavior safely in production client-side work**.

The most important point is the same structural point that also appears in the `input` chapter:

> In real client-side BasisCore usage, `select` is best understood as the runtime behavior attached to a plain HTML `<select>` element that has `bc-triggers`.

That matters because many developers initially expect a rich `<basis core="select">...</basis>` authoring style similar to rendering commands.
The validated v2.39.6 client source points much more strongly toward the **HTML element mode**.

Related chapters:

- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`02-06-schema.md`](./02-06-schema.md)
- [`02-17-input.md`](./02-17-input.md)
- [`02-19-form.md`](./02-19-form.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`19-dom-events.md`](./19-dom-events.md)

---

## What `select` is for

Use `select` behavior when you want a user’s choice in a dropdown to become a **BasisCore source**.

Typical use cases include:

- publishing the selected item in a simple dropdown,
- driving client-side filters,
- choosing sort order,
- switching view modes,
- selecting an API parameter before calling a source,
- choosing a status or workflow stage,
- wiring a dropdown into a form submission flow,
- or re-publishing the current selection when another source or event triggers the component again.

A simple mental model is:

> `select` turns an HTML dropdown into a source publisher.

That means `select` is not mainly about visual rendering.
It is about **publishing structured user intent into the current BasisCore context**.

---

## What the validated v2.39.6 client source actually shows

The uploaded project contains these relevant files:

- `src/component/html-element/HTMLSelectComponent.ts`
- `src/component/html-element/HTMLComponent.ts`
- `src/component/ComponentCollection.ts`
- `src/tsyringe.config.ts`
- `example/component/html-element/input/index.html`

These files make the runtime behavior much clearer than the short command inventory alone.

### 1. `select` is registered as a known component token

In `src/tsyringe.config.ts`, the runtime registers the `select` token.
That confirms `select` is a first-class component in the dependency container.

However, the practical question is not only whether the token exists.
The practical question is **how the runtime reaches it**.

### 2. The runtime auto-detects raw HTML `<select>` elements with `bc-triggers`

`ComponentCollection.ts` defines the known HTML element names used by the runtime:

```ts
static readonly knowHtmlElement = ["form", "input", "select"];
```

When BasisCore scans the DOM, an element with `bc-triggers` is treated as a Basis-aware HTML element.
If the element tag name is `select`, the runtime resolves the `select` component automatically.

This is the most important authoring fact for real work.
The primary pattern is:

```html
<select bc-triggers="change" name="app.status">
  <option value="draft">Draft</option>
  <option value="published">Published</option>
</select>
```

Not this:

```html
<basis core="select" ...>
```

### 3. The shipped example validates the HTML element pattern

The uploaded project includes a working example in:

- `example/component/html-element/input/index.html`

That file contains a real `<select>` example:

```html
<select bc-triggers="change" name="cms.cmb">
  <option value="default"></option>
  <option>1</option>
  <option>2</option>
  <option>3</option>
  <option>4</option>
  <option value='[##cms.cms.time##]'>max</option>
</select>
[##cms.cmb.value|(not set)##]
```

This example is valuable for three reasons:

1. it proves the intended usage is plain HTML `<select>`,
2. it shows that the dropdown publishes into a source named `cms.cmb`,
3. and it shows that option values can participate in normal BasisCore token substitution.

### 4. The actual `HTMLSelectComponent` implementation is very small and very direct

The validated TypeScript implementation is:

```ts
export default class HTMLSelectComponent extends HTMLComponent<HTMLSelectElement> {
  protected async getSourceValueAsync(event: Event): Promise<any> {
    return this.node.value ?? (await super.getSourceValueAsync(event));
  }
}
```

This tells us something important:

- the specialized `select` behavior is intentionally small,
- it prefers the dropdown’s current `node.value`,
- and then falls back to the generic `HTMLComponent` behavior only if needed.

That is exactly what you would want from a dropdown publisher.
It is simple, predictable, and aligned with the browser’s native `<select>` behavior.

### 5. `select` inherits the general HTML component publication pipeline

Because `HTMLSelectComponent` extends `HTMLComponent`, it inherits the same broader publication workflow used by other HTML elements:

- read `bc-triggers`,
- attach DOM event listeners,
- resolve the source id from `bc-name` or `name`,
- resolve the source value,
- apply `OnProcessing` if defined,
- build a `Source`,
- apply conditional/lifecycle behavior such as `if`, `OnRendering`, and `OnRendered`,
- publish the source into context,
- and finally call `OnProcessed` if defined.

So even though `HTMLSelectComponent` itself is tiny, it sits inside a capable runtime pipeline.

### 6. `select` is event-driven, not a rendering command

Like the other HTML element components, this path runs with `Priority.none` through the inherited `HTMLComponent` base.
That means `select` does not behave like `print`, `view`, or `tree`.

In practice:

- it does not render faces,
- it does not iterate rows,
- it does not build view output,
- it listens for events and publishes values.

This difference is essential.
If you need a dropdown that is visually generated from schema metadata, that is usually the job of the **schema subsystem**, not the plain HTML `select` publisher.

---

## The mental model you should use

When a user changes a BasisCore-enabled dropdown, the runtime does roughly this:

1. recognizes the element as a BasisCore HTML element because it has `bc-triggers`,
2. resolves it as a `select` component because the tag name is `select`,
3. listens to the configured DOM event such as `change`,
4. reads the source id from `bc-name` or `name`,
5. reads the currently selected value from `this.node.value`,
6. builds a `Source` object,
7. and stores that source in the current context.

That lifecycle can be summarized like this:

> **dropdown event → current selected value → Source → context publication**

That is the core of `select`.

---

## Attributes that matter most

The most important attributes for HTML `select` behavior are the following.

### `bc-triggers`

This is the activation point.
Without it, the runtime will not treat the dropdown as a BasisCore HTML component.

```html
<select bc-triggers="change" name="app.status">
  <option value="new">New</option>
  <option value="done">Done</option>
</select>
```

For most dropdown scenarios, `change` is the correct event.

### `bc-name`

Explicitly sets the source id to publish.

```html
<select bc-triggers="change" bc-name="app.sortBy">
  <option value="name">Name</option>
  <option value="date">Date</option>
</select>
```

### `name`

If `bc-name` is absent, the runtime falls back to the standard HTML `name` attribute.
This is why most simple examples use `name` only.

```html
<select bc-triggers="change" name="app.sortBy">
  <option value="name">Name</option>
  <option value="date">Date</option>
</select>
```

### `bc-value`

This attribute is inherited from the generic HTML component base.
For `select`, however, the specialized component first returns `this.node.value`.
That means the dropdown’s live selected value is the main and most reliable publication value.

In other words:

> For a real `<select>`, you should normally think in terms of the selected option’s value, not `bc-value`.

Use `bc-value` only if you fully understand why you want to override the normal publication path.
In most dropdown work, you do **not** need it.

### `bc-keyField`

Publishes a source option named `keyFieldName`.
This matters in advanced merge scenarios where the published source is not just a scalar signal but participates in row-oriented source merging.

### `bc-statusField`

Publishes the `statusFieldName` option on the source.
This is mainly useful in workflows that track stateful row updates.

### `bc-merge`

Determines merge behavior when the source is stored in context.
In the validated HTML publication path, merge type is resolved from the merge token and mapped to the merge enum.

For HTML element publication, the validated source path clearly supports the normal runtime merge handling inherited from `HTMLComponent`.
In practical documentation, the main useful values to think about are still:

- `replace`
- `append`

For simple dropdown selection, `replace` is almost always the correct mental model.
A new choice replaces the old one.

---

## Inherited lifecycle and control attributes

Because `HTMLSelectComponent` inherits from `HTMLComponent` and `ElementBaseComponent`, several additional attributes matter even though they are not specific to dropdowns.

### `if`

Conditional execution.
If the `if` expression resolves to false, publication is skipped.

```html
<select
  bc-triggers="change"
  name="filters.city"
  if="[##ui.filtersEnabled.value##]"
>
  <option value="">All cities</option>
  <option value="tehran">Tehran</option>
  <option value="dubai">Dubai</option>
</select>
```

### `OnProcessing`

Runs before the final source is constructed and published.
Use it when you want to transform or normalize the outgoing id/value pair.

### `OnProcessed`

Runs after processing completes.
Useful for diagnostics, logging, or side effects.

### `OnRendering`

Despite the name, for HTML element components this behaves like a final pre-publication interception point.
It can prevent publication.

### `OnRendered`

Runs after the source has been placed into context.
Useful when the dropdown choice should trigger custom JavaScript behavior after publication.

These hooks make even a simple dropdown surprisingly flexible in advanced applications.

---

## How the value is actually resolved

This is one of the most important implementation details in the chapter.

For `select`, the specialized method is:

```ts
return this.node.value ?? (await super.getSourceValueAsync(event));
```

So the resolution order is effectively:

1. use the current browser-reported `select.value`,
2. if that is somehow nullish, fall back to the generic HTML component logic.

In practical terms, this means the published value follows normal HTML semantics:

- if the selected `<option>` has a `value` attribute, that value is used,
- if no explicit `value` is provided, the browser uses the option text content as the value,
- and if the first option is empty, the published value may be an empty string.

That is why this example works exactly as you would expect:

```html
<select bc-triggers="change" name="cms.cmb">
  <option value="default"></option>
  <option>1</option>
  <option>2</option>
</select>
```

Likely outcomes:

- first option publishes `default`,
- second option publishes `1`,
- third option publishes `2`.

This is standard browser behavior, and the BasisCore component preserves that behavior rather than replacing it with a custom interpretation layer.

---

## Simple usage patterns

### Example 1 — Basic dropdown publishing

```html
<select bc-triggers="change" name="filters.status">
  <option value="">All</option>
  <option value="new">New</option>
  <option value="processing">Processing</option>
  <option value="done">Done</option>
</select>

Selected status: [##filters.status.value|(not set)##]
```

What happens:

- when the user changes the dropdown,
- BasisCore publishes a source named `filters.status`,
- and `.value` contains the selected option value.

### Example 2 — Using dropdown choice as a sort input

```html
<select bc-triggers="change" name="ui.sortBy">
  <option value="name">Name</option>
  <option value="createdAt">Created At</option>
  <option value="priority">Priority</option>
</select>
```

A later source or callback can read `ui.sortBy.value` and apply the selected sort logic.

### Example 3 — Option values with BasisCore tokens

```html
<select bc-triggers="change" name="app.runtimeValue">
  <option value="static">Static</option>
  <option value="[##cms.cms.time##]">Current Time</option>
</select>
```

This pattern is validated by the uploaded example package.
It shows that option values can be tokenized like other HTML attributes in a client-side BasisCore page.

### Example 4 — Explicit source id with `bc-name`

```html
<select bc-triggers="change" bc-name="search.country">
  <option value="ir">Iran</option>
  <option value="ae">UAE</option>
  <option value="nl">Netherlands</option>
</select>
```

This is useful when the plain HTML `name` attribute is already reserved for another convention in your page or framework.

---

## Real-world filtering example

One of the most practical uses of a BasisCore-enabled dropdown is filtering other components.

```html
<select bc-triggers="change" name="page.filterStatus">
  <option value="">All</option>
  <option value="active">Active</option>
  <option value="inactive">Inactive</option>
</select>

<basis core="api"
       name="users"
       url="/api/users"
       method="POST"
       run="atclient"
       body='{"status":"[##page.filterStatus.value##]"}'>
</basis>

<basis core="print" datamembername="users.list" run="atclient">
  <layout>
    <ul>@child</ul>
  </layout>
  <face>
    <li>@name</li>
  </face>
</basis>
```

Conceptually:

- the dropdown publishes `page.filterStatus`,
- the API body consumes that source,
- the API result updates,
- and the print command re-renders.

This is a good example of how small HTML publishers and larger rendering components cooperate.

---

## Real-world form-oriented example

A dropdown often participates in a form context rather than standing alone.

```html
<form bc-triggers="submit" name="order.form">
  <label>
    Priority
    <select name="priority">
      <option value="low">Low</option>
      <option value="normal">Normal</option>
      <option value="high">High</option>
    </select>
  </label>

  <input type="submit" value="Save" />
</form>
```

In this pattern:

- the dropdown is not publishing itself independently,
- instead, the form publishes a combined source on submit,
- and the selected option becomes one field inside the form payload.

This is often the better choice when the dropdown belongs to a larger submission unit.

So a useful rule is:

- use standalone `select` behavior when you want immediate publication on change,
- use `form` when the dropdown is only one field inside a submit-time payload.

---

## What `select` does **not** do by itself

This chapter is more useful when it also explains the boundaries.

A plain HTML `select` with `bc-triggers` does **not** by itself:

- fetch option rows from a source,
- automatically render `<option>` tags from `datamembername`,
- apply schema-driven labels and validation rules,
- create a search-enabled lookup UI,
- support advanced autocomplete behavior,
- or build a multi-select array publication model in a documented, verified way.

If you need those richer behaviors, look at other subsystems:

- `schema` for schema-driven form controls,
- schema select/reference/autocomplete control types,
- `print` or `view` to generate HTML option markup,
- or `form` when the dropdown belongs to a multi-field submission.

This boundary is important because many documentation problems come from describing the plain HTML `select` publisher as if it were a rich form framework component.
It is not.
It is intentionally smaller than that.

---

## About option generation

Because the verified `HTMLSelectComponent` simply publishes the current value, it does not attempt to generate options from source data.

If your options must come from data, the common pattern is to generate them with another BasisCore command and then let the HTML `<select>` publish the user choice.

Conceptually, that architecture looks like this:

1. fetch or build source rows,
2. render `<option>` elements into a `<select>`,
3. add `bc-triggers="change"`,
4. publish the selected value.

This separation is clean and easy to reason about.

---

## Multi-select considerations

The validated implementation uses `this.node.value`.
That is a very important detail.

For a normal single-select dropdown, that is exactly what you want.
But for a browser `<select multiple>`, native DOM usage can involve `selectedOptions` and array-like interpretation.
The validated `HTMLSelectComponent` does **not** implement custom multi-value extraction logic in the inspected source.

So the safe production guidance is:

> In the validated v2.39.6 HTML `select` path, assume scalar publication, not array publication.

If you need multi-select semantics, you should test them explicitly in your own project rather than assuming the runtime will publish a full array of selected values.

That is a good example of honest documentation:

- single value behavior is clearly verified,
- multi-value publication is **not** clearly implemented in the inspected component.

---

## Debugging strategies

Dropdown publishing issues are usually easy to debug when you check the system in the correct order.

### 1. Verify the event fires

For dropdowns, `change` is the normal trigger.
If the source never appears, first confirm that `bc-triggers="change"` is present.

### 2. Verify the source id

If `bc-name` is absent, the runtime uses `name`.
If neither exists, you will not get the source id you expect.

Bad:

```html
<select bc-triggers="change">
```

Good:

```html
<select bc-triggers="change" name="app.mode">
```

### 3. Check the selected option value

Remember that BasisCore publishes `select.value`.
If the option does not have the value you think it has, the published source will also not have that value.

### 4. Confirm the source in bindings

A simple debug pattern is:

```html
<select bc-triggers="change" name="app.mode">
  <option value="light">Light</option>
  <option value="dark">Dark</option>
</select>

Current mode: [##app.mode.value|(not set)##]
```

This tells you immediately whether the source publication path is working.

### 5. Use callbacks for runtime inspection

You can attach a callback command to inspect what gets published:

```html
<basis core="callback" run="atclient" triggers="app.mode" method="debugMode"></basis>

<script>
  function debugMode(args) {
    console.log(args.source);
  }
</script>
```

### 6. Inspect lifecycle hooks when values seem transformed

If a dropdown publishes but the final value is unexpected, check whether `OnProcessing` or `OnProcessed` is modifying or reacting to the value.

---

## Common mistakes

### Mistake 1 — expecting `select` to render option markup from data automatically

A plain HTML `select` publisher does not do that.
You still need a rendering strategy for the `<option>` elements.

### Mistake 2 — forgetting `bc-triggers`

Without `bc-triggers`, the element is just a normal browser dropdown.
No BasisCore publication happens.

### Mistake 3 — forgetting `name` or `bc-name`

Without a source id, the result will not land where you expect.

### Mistake 4 — teaching `select` as though it were identical to schema select controls

Schema select controls belong to the schema subsystem and can include richer behavior.
The plain HTML `select` publisher is much simpler.

### Mistake 5 — assuming `<select multiple>` publishes an array automatically

The validated component reads `node.value`.
That means you should not document multi-select array behavior as guaranteed unless you have project-specific validation.

### Mistake 6 — overusing `bc-value`

For dropdowns, the native selected value is already the most natural publication value.
`bc-value` is usually unnecessary in plain `<select>` work.

---

## Practical design guidance

For intermediate and advanced JavaScript developers, the cleanest way to think about BasisCore HTML `select` behavior is this:

- let the browser handle the UI semantics of selection,
- let BasisCore publish the chosen value as a source,
- let other commands consume that source.

That architecture is strong because it preserves normal HTML behavior instead of fighting it.

A good production separation looks like this:

- HTML handles the dropdown,
- BasisCore handles publication,
- another command handles rendering,
- and callbacks or APIs handle side effects.

This makes pages easier to debug and easier to evolve.

---

## When to use plain `select` vs. something else

Use plain HTML `select` with `bc-triggers` when:

- the dropdown is simple,
- the selected value is scalar,
- immediate publication is useful,
- you want minimal runtime complexity,
- and the options are already present or easy to render.

Use `form` when:

- the dropdown is one field inside a larger payload,
- and submission should happen as a single event.

Use `schema`-driven controls when:

- the control comes from schema metadata,
- you need richer validation,
- or the control belongs to a dynamic schema-generated form.

This distinction prevents many design mistakes.

---

## Summary

The `select` command in practical BasisCore Client v2.39.6 work is best documented as the runtime behavior attached to a plain HTML `<select>` element with `bc-triggers`.

The validated source shows that:

- the runtime auto-detects `select` as a known HTML element component,
- `HTMLSelectComponent` publishes `this.node.value`,
- source id resolution follows the shared HTML component rules,
- publication uses the same inherited lifecycle and merge pipeline as other HTML components,
- and the primary real-world authoring style is **plain HTML dropdown + BasisCore attributes**.

That leads to the correct mental model:

> `select` is a lightweight event-driven source publisher, not a rich visual rendering command.

If you keep that model in mind, the command becomes easy to use, easy to debug, and easy to combine with the rest of the BasisCore runtime.

---

## Cross-reference map

- Core command inventory: [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- Schema-generated forms: [`02-06-schema.md`](./02-06-schema.md)
- HTML input publishing: [`02-17-input.md`](./02-17-input.md)
- Form submission model: [`02-19-form.md`](./02-19-form.md)
- Binding syntax and token resolution: [`03-binding-syntax.md`](./03-binding-syntax.md)
- `bc-*` authoring attributes: [`05-bc-attributes.md`](./05-bc-attributes.md)
- Context/source methods: [`09-context-source-api.md`](./09-context-source-api.md)
- Merge behavior: [`10-merge-strategies.md`](./10-merge-strategies.md)
- DOM events used by the runtime: [`19-dom-events.md`](./19-dom-events.md)
