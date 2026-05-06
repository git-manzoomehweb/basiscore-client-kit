# §2.17 — `input` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §2 The 18 Core Commands / Form & interactive](./BasisCore-Complete-Reference-v2.39.6.md#2-the-18-core-commands-ioc-registered)

This chapter explains **what `input` really means in BasisCore Client v2.39.6, how input values become sources, how HTML input elements are wired into the runtime, and how to use this behavior safely in real client-side projects**.

The most important thing to understand is this:

> In practical BasisCore client work, `input` is usually not authored as a visual wrapper command. It is the runtime behavior attached to plain HTML `<input>` elements that have `bc-triggers`.

That distinction matters.
The docs pack names this chapter after the registered command token, but the verified client source shows that the most important real-world usage is the **HTML element mode**.

Related chapters:

- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`02-18-select.md`](./02-18-select.md)
- [`02-19-form.md`](./02-19-form.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`19-dom-events.md`](./19-dom-events.md)

---

## What `input` is for

Use `input` behavior when you want a user interaction on an `<input>` element to **publish a BasisCore source**.

Typical use cases include:

- publishing the value of a text box,
- capturing checkbox and radio changes,
- emitting a range slider or number value,
- pushing a date, time, or color selection into a source,
- turning an input into a source-driven filter control,
- re-publishing current input state when another source changes,
- or attaching lifecycle hooks around input publication.

A useful mental model is this:

> `input` turns a normal HTML `<input>` into a source publisher.

That is why it matters so much in client-side BasisCore work.
It is one of the main bridges between raw browser interaction and the BasisCore source repository.

---

## What the validated v2.39.6 client source actually shows

The uploaded client source includes the following relevant files:

- `src/component/html-element/HTMLInputComponent.ts`
- `src/component/html-element/HTMLComponent.ts`
- `src/component/ElementBaseComponent.ts`
- `src/ComponentCollection.ts`
- `src/tsyringe.config.ts`
- `example/component/html-element/input/index.html`

Together, these files make the runtime behavior much clearer than the short reverse-engineered inventory alone.

### 1. `input` is registered as a specialized HTML element component

In `src/tsyringe.config.ts`, the runtime registers:

```ts
container.register("input", { useToken: HTMLInputComponent });
```

That tells us the token `input` exists in the IoC container.
But the more important question is **how that token is reached at runtime**.

### 2. Raw HTML `<input>` elements are auto-detected when they have `bc-triggers`

`ComponentCollection.ts` defines these known HTML element types:

```ts
static readonly knowHtmlElement = ["form", "input", "select"];
```

When the runtime scans the DOM, it treats any element with `bc-triggers` as a **BasisTag**.
If that element’s tag name is `input`, it resolves the `input` component automatically.

This is the crucial design point.
In real client-side usage, the following pattern is the primary one:

```html
<input bc-triggers="keyup change" name="app.search" />
```

Not this:

```html
<basis core="input" ...>
```

### 3. The shipped examples validate the HTML element pattern

The uploaded project includes a real example file:

- `example/component/html-element/input/index.html`

That example uses plain HTML elements such as:

```html
<input bc-triggers="change" name="cms.text" />
<input bc-triggers="keyup" name="cms.text1" />
<input type="checkbox" bc-triggers="change" name="cms.cbox" value="val1" />
<input type="radio" bc-triggers="change" name="cms.g1" value="item-1" />
<input type="file" bc-triggers="change" name="cms.file" />
```

This is strong evidence that the intended authoring style is the raw HTML element approach.

### 4. There is no shipped example of `<basis core="input">`

In the uploaded source package, no practical example was found that uses:

```html
<basis core="input">
```

That does not prove such markup is impossible in every environment, but it does mean the **validated and demonstrated runtime style** is the HTML element style.

For production documentation, that is the safer and more useful thing to teach first.

### 5. `input` runs with `Priority.none`

`HTMLComponent.ts` declares:

```ts
readonly priority: Priority = Priority.none;
```

That means `input` is not a rendering command like `print`, `view`, or `tree`.
It behaves like an event-driven publishing component.

In practice:

- it does not render template output,
- it does not build visual layout,
- it listens and publishes,
- and it usually matters only when a configured event or trigger occurs.

---

## The mental model you should use

When you attach BasisCore behavior to an input element, the runtime does the following:

1. detects that the element has `bc-triggers`,
2. maps the HTML tag name `input` to `HTMLInputComponent`,
3. subscribes to the listed DOM events,
4. reads the source id from `bc-name` or `name`,
5. reads the value from `bc-value`, `value`, checkbox state, file state, or the input’s current `.value`,
6. creates a BasisCore `Source`,
7. and stores that source into the current context.

That is the whole lifecycle in one sentence:

> **DOM event → extract id and value → create source → publish into context**

---

## Attributes that matter most

The following attributes are the most important ones for `input` behavior.

### `bc-triggers`

This is the most important attribute.
Without it, a plain HTML input will not be treated as a BasisCore HTML component.

Example:

```html
<input bc-triggers="keyup change" name="app.query" />
```

This means the input publishes when `keyup` or `change` occurs.

### `bc-name`

Explicitly sets the source id.

```html
<input bc-triggers="keyup" bc-name="app.search" />
```

### `name`

If `bc-name` is not present, the runtime falls back to `name`.

```html
<input bc-triggers="keyup" name="app.search" />
```

This is why many examples use `name` directly.

### `bc-value`

Overrides the value that will be published.

```html
<input
  type="button"
  bc-triggers="click"
  name="app.action"
  bc-value="refresh"
/>
```

This is useful when the value should not come from the element’s current `.value`.

### `bc-off-value`

Important for checkboxes.
When an unchecked checkbox publishes, the base HTML component logic uses `bc-off-value` if provided, otherwise it uses the literal string `"off"`.

```html
<input
  type="checkbox"
  bc-triggers="change"
  name="app.enabled"
  value="yes"
  bc-off-value="no"
/>
```

### `bc-keyField`

Sets the source option `keyFieldName` when publishing.
This matters more in advanced merge scenarios than in simple scalar inputs.

### `bc-statusField`

Sets the source option `statusFieldName` when publishing.
Again, this is mainly useful in workflows where published rows are merged or interpreted as updatable records.

### `bc-merge`

Determines merge behavior on the published source.
The validated HTML publication path resolves this to the `MergeType` enum.
In the uploaded TypeScript source, the enum only contains:

- `replace`
- `append`

So for this specific HTML input publication path, those are the two merge modes that are clearly validated in source.

---

## Inherited BasisCore lifecycle attributes

Because `HTMLInputComponent` inherits from `HTMLComponent`, which inherits from `ElementBaseComponent`, several additional attributes are available.

These are easy to miss, but they are important.

### `if`

Controls whether the component is allowed to publish.

```html
<input
  bc-triggers="keyup"
  name="app.query"
  if="window.appCanSearch === true"
/>
```

If the expression evaluates to false, publication is skipped.

### `ignoreNullSource`

This matters mainly when the component is triggered by BasisCore sources instead of direct DOM events.

### `OnProcessing`

Runs before publication and can mutate the outgoing id and value.
This is one of the most useful advanced hooks.

### `OnProcessed`

Runs after processing.

### `OnRendering`

Runs before the source is committed into the context and can prevent publication.

### `OnRendered`

Runs after the source is committed.

### `triggers`

This is different from `bc-triggers`.

- `bc-triggers` listens to **DOM events on the input itself**.
- `triggers` listens to **BasisCore sources**.

That means this is valid:

```html
<input
  bc-triggers="keyup"
  triggers="app.refresh"
  name="app.query"
/>
```

In that case:

- typing in the input publishes the source,
- and when `app.refresh` changes, the input also re-publishes its current value.

### `events`

Inherited event-based triggering is also available here, although it is less common for input components.

---

## Source id resolution

The source id is resolved in this order:

1. `bc-name`
2. `name`

The relevant method in `HTMLComponent.ts` is effectively:

```ts
let retVal = await this.getAttributeValueAsync("bc-name");
if (!retVal) {
  retVal = await this.getAttributeValueAsync("name");
}
```

So if both are present, `bc-name` wins.

### Example

```html
<input
  bc-triggers="keyup"
  bc-name="app.primary"
  name="app.fallback"
/>
```

This publishes to `app.primary`, not `app.fallback`.

---

## Value resolution rules

The value logic is split between `HTMLComponent.ts` and `HTMLInputComponent.ts`.
That means the runtime does not treat all input types identically.

This is the most important section in the chapter.

### General rule

The runtime first tries to get a value from:

1. `bc-value`,
2. otherwise the element’s `.value`,
3. otherwise some type-specific fallback.

### Text-like inputs

For normal text-like inputs, the published value is the current `.value` unless `bc-value` overrides it.

This includes cases such as:

- `text`
- `password`
- `date`
- `number`
- `range`
- `time`
- `color`
- and other standard input types that expose `.value`

Example published source shape:

```js
app.query = [{ value: "hotel" }]
```

That shape happens because scalar values are wrapped by the `Source` constructor into an object row with a `value` field.

### Checkbox inputs

Checkboxes deserve special attention.

#### Unchecked checkbox

If the checkbox is not checked, the base HTML component publishes:

- `bc-off-value`, if present,
- otherwise the literal string `"off"`.

Example:

```html
<input
  type="checkbox"
  bc-triggers="change"
  name="app.enabled"
  value="yes"
  bc-off-value="no"
/>
```

Unchecked publication becomes:

```js
app.enabled = [{ value: "no" }]
```

Without `bc-off-value`, it becomes:

```js
app.enabled = [{ value: "off" }]
```

#### Checked checkbox

When checked, the component first tries:

- `bc-value`,
- otherwise the native `.value`.

That means a checked checkbox usually publishes its configured value string, not a boolean.

For example:

```html
<input
  type="checkbox"
  bc-triggers="change"
  name="app.enabled"
  value="yes"
/>
```

Checked publication is effectively:

```js
app.enabled = [{ value: "yes" }]
```

This is an important practical rule:

> In normal usage, BasisCore checkboxes behave more like value emitters than boolean emitters.

The TypeScript source contains a fallback path that can return the checkbox’s `checked` state, but in many real checkbox configurations the value string is already available first.
So documentation should not teach “checkbox always publishes true/false.”
That would be misleading.

### Radio inputs

A radio input uses the standard input-value path.
When the selected radio fires, the published value is its `.value` unless `bc-value` overrides it.

Example:

```html
<input type="radio" bc-triggers="change" name="app.sort" value="id" />
<input type="radio" bc-triggers="change" name="app.sort" value="name" />
<input type="radio" bc-triggers="change" name="app.sort" value="date" />
```

If the second radio is selected, the source becomes effectively:

```js
app.sort = [{ value: "name" }]
```

### File inputs

File inputs need careful documentation.

The validated source includes a special fallback branch:

```ts
case "file": {
  value = { value: (this.node as any).files };
  break;
}
```

However, that fallback only runs if the earlier value resolution did not already return a truthy scalar.
So the safest documentation statement is this:

> The implementation contains explicit file-input support and may publish a `{ value: FileList }` object when no simpler scalar value is available, but file workflows should always be validated in the target browser and upload pipeline.

In practical project work:

- use `input` for detecting file selection,
- but use dedicated upload flows, `form`, or `schemauploader` when the real requirement is file transfer.

See also:

- [`02-08-schemauploader.md`](./02-08-schemauploader.md)
- [`02-19-form.md`](./02-19-form.md)

---

## The difference between `bc-triggers` and `triggers`

This distinction is extremely important.

### `bc-triggers`

This listens to DOM events on the element itself.

```html
<input bc-triggers="keyup change" name="app.query" />
```

This means the input publishes when the user interacts with the input.

### `triggers`

This listens to BasisCore sources.

```html
<input bc-triggers="keyup" triggers="app.refresh" name="app.query" />
```

This means the input also re-publishes when `app.refresh` is updated.

### Practical rule

Use:

- `bc-triggers` for browser events,
- `triggers` for BasisCore source-driven re-execution.

---

## Basic examples

## Example 1 — Simple live text input

```html
<input bc-triggers="keyup" name="app.query" />
<div>Current query: [##app.query.value|(not set)##]</div>
```

What happens:

- every keyup event publishes the current text,
- the source id is `app.query`,
- the scalar input is exposed as `app.query.value`.

---

## Example 2 — Change-only text input

```html
<input bc-triggers="change" name="app.title" />
<div>Title: [##app.title.value|(not set)##]</div>
```

This publishes only when the browser fires `change`, not on every key press.

That is usually better when:

- immediate reactivity is unnecessary,
- change volume should be reduced,
- or the downstream source triggers expensive work.

---

## Example 3 — Checkbox with explicit off value

```html
<label>
  <input
    type="checkbox"
    bc-triggers="change"
    name="app.enabled"
    value="enabled"
    bc-off-value="disabled"
  />
  Enabled
</label>

<div>Status: [##app.enabled.value|(not set)##]</div>
```

Typical output:

- checked → `enabled`
- unchecked → `disabled`

This is a better production pattern than relying on the default `off` literal.

---

## Example 4 — Radio group

```html
<label><input type="radio" bc-triggers="change" name="app.sort" value="id" /> Id</label>
<label><input type="radio" bc-triggers="change" name="app.sort" value="name" /> Name</label>
<label><input type="radio" bc-triggers="change" name="app.sort" value="date" /> Date</label>

<div>Sort by: [##app.sort.value|(not set)##]</div>
```

This is a clean and common pattern for client-side filtering or sorting controls.

---

## Example 5 — Publish a custom value instead of the input’s visible value

```html
<input
  type="button"
  value="Reload"
  bc-triggers="click"
  name="app.action"
  bc-value="reload"
/>

<div>Last action: [##app.action.value|(none)##]</div>
```

This is useful when the input should behave more like a trigger than a field.

---

## Example 6 — Normalize value before publication with `OnProcessing`

```html
<script>
  function normalizeQuery(arg) {
    arg.value = String(arg.value ?? "").trim().toLowerCase();
  }
</script>

<input
  bc-triggers="keyup change"
  name="app.query"
  OnProcessing="normalizeQuery"
/>

<div>Normalized query: [##app.query.value|(not set)##]</div>
```

This is one of the best patterns for real projects.
It lets you keep HTML simple while still publishing normalized source values.

---

## Example 7 — Re-publish current state when another source changes

```html
<input
  bc-triggers="keyup"
  triggers="app.refresh"
  name="app.query"
/>

<basis core="callback" run="atclient" triggers="app.query"></basis>
```

In this setup:

- typing publishes `app.query`,
- and later, if `app.refresh` changes, the input publishes again using its current field value.

This can be useful in coordinated client-side workflows.

---

## Example 8 — File selection notification

```html
<input type="file" bc-triggers="change" name="app.file" />
<basis core="callback" run="atclient" triggers="app.file"></basis>
```

This is appropriate when the immediate goal is to detect selection and hand the result to custom JavaScript.

For full upload workflows, prefer the dedicated upload-related mechanisms described in:

- [`02-08-schemauploader.md`](./02-08-schemauploader.md)
- [`02-19-form.md`](./02-19-form.md)

---

## How published source shapes usually look

Because the `Source` constructor wraps scalar values into an object row, most simple input publications become a one-row source shaped like this:

```js
source.rows = [
  { value: "current text" }
]
```

That is why bindings usually read:

```html
[##app.query.value##]
```

not just:

```html
[##app.query##]
```

### Common result shapes

| scenario | practical result shape |
|---|---|
| text input | `[{ value: "hello" }]` |
| checked checkbox with `value="yes"` | `[{ value: "yes" }]` |
| unchecked checkbox with no `bc-off-value` | `[{ value: "off" }]` |
| radio item selected | `[{ value: "item-2" }]` |
| normalized `OnProcessing` result | depends on your modified `arg.value` |
| file fallback path | potentially `[{ value: FileList }]` |

---

## Advanced usage patterns

## Pattern 1 — Use `name` for simple cases, `bc-name` for deliberate overrides

For most pages:

```html
<input bc-triggers="keyup" name="app.search" />
```

is enough.

Use `bc-name` when:

- you want to keep the HTML `name` for another reason,
- or you want the BasisCore source id to differ from the DOM-oriented name.

---

## Pattern 2 — Use `OnProcessing` to publish objects, not just strings

The raw input path is naturally scalar-oriented.
But `OnProcessing` lets you reshape the outgoing value before publication.

Example:

```html
<script>
  function buildSearchPayload(arg) {
    arg.value = {
      query: String(arg.value ?? "").trim(),
      timestamp: Date.now()
    };
  }
</script>

<input
  bc-triggers="change"
  name="app.searchPayload"
  OnProcessing="buildSearchPayload"
/>
```

Now the published source is object-shaped rather than scalar-shaped.
That can be very useful in custom client applications.

---

## Pattern 3 — Keep checkbox semantics explicit

Do not assume another developer will know what unchecked means.
Prefer this:

```html
<input
  type="checkbox"
  bc-triggers="change"
  name="app.newsletter"
  value="subscribed"
  bc-off-value="unsubscribed"
/>
```

instead of relying on the implicit default:

```html
"off"
```

Explicit values are easier to debug and safer for downstream consumers.

---

## Pattern 4 — Use `change` when you do not need per-keystroke publication

`keyup` is reactive, but noisy.

Use `change` when:

- the next step is expensive,
- you only care about committed input,
- or the value should update less frequently.

This matters especially when an input drives:

- API calls,
- large client-side filters,
- or expensive render chains.

---

## What to prefer in production

For most projects, the most reliable authoring pattern is:

```html
<input bc-triggers="..." name="..." />
```

not a wrapper command.

That recommendation is based on the uploaded v2.39.6 source package itself:

- automatic HTML tag mapping is clearly implemented,
- plain-input examples are shipped,
- and no validated `<basis core="input">` example was found.

So the safest production guidance is:

> Treat `input` as a built-in HTML input behavior inside the BasisCore runtime.

---

## Common mistakes

### Mistake 1 — forgetting `bc-triggers`

This will look like a normal input, but BasisCore will not treat it as a publishing component.

Wrong:

```html
<input name="app.query" />
```

Correct:

```html
<input bc-triggers="keyup" name="app.query" />
```

### Mistake 2 — assuming checkboxes always publish booleans

In normal usage, checked checkboxes usually publish a string-like value such as `yes`, `on`, or the configured `bc-value`.
Unchecked checkboxes publish `bc-off-value` or `off`.

### Mistake 3 — confusing `bc-triggers` with `triggers`

Remember:

- `bc-triggers` = browser event listeners on the element,
- `triggers` = BasisCore source listeners.

### Mistake 4 — using file input publication as if it were a complete upload solution

`input` can participate in file workflows, but it is not a full upload system by itself.
Use upload-specific patterns for real transfer requirements.

### Mistake 5 — publishing raw strings when downstream code expects normalized data

If another component expects trimmed, lowercase, or structured data, normalize the value in `OnProcessing`.

---

## Debugging tips

### Use `callback` to inspect published input sources

```html
<input bc-triggers="keyup change" name="app.query" />
<basis core="callback" run="atclient" triggers="app.query"></basis>
```

With no `method`, the callback command logs the source through the internal logger.
That is a simple way to inspect what the input is actually publishing.

### Check whether the element is really being treated as a BasisTag

The runtime only auto-wires raw HTML elements when `bc-triggers` is present.
If publication does not happen, that should be the first thing you verify.

### Check the actual published field

For most scalar input cases, the published binding is:

```html
[##sourceName.value##]
```

not simply `sourceName`.

### Be careful with checkbox defaults

If you forgot `bc-off-value`, an unchecked checkbox publishes `off`.
That can look surprising if your downstream code expected `false`.

---

## When to use `input`, `select`, or `form`

Use `input` when the interaction is centered on a single `<input>` element.

Use [`02-18-select.md`](./02-18-select.md) when the control is a `<select>` element.

Use [`02-19-form.md`](./02-19-form.md) when you want to publish a whole form as one structured object.

A useful rule is this:

- `input` → single field,
- `select` → dropdown field,
- `form` → grouped submission payload.

---

## Final recommendations

If you remember only a few things from this chapter, remember these:

1. In real v2.39.6 usage, `input` is primarily the runtime behavior behind plain HTML `<input>` elements with `bc-triggers`.
2. `bc-triggers` is required for raw HTML input publication.
3. The source id comes from `bc-name`, then `name`.
4. Scalar publications are usually consumed as `sourceName.value`.
5. Checkboxes normally publish configured values, not simple booleans.
6. `bc-triggers` and `triggers` are different and should not be confused.
7. `OnProcessing` is the cleanest place to normalize or reshape outgoing values.

With that model, `input` becomes easy to reason about and very effective in real BasisCore client applications.
