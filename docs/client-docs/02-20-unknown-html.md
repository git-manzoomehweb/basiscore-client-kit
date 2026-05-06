# §2.20 — `unknown-html` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §2 The 18 Core Commands / Form & interactive](./BasisCore-Complete-Reference-v2.39.6.md#2-the-18-core-commands-ioc-registered)

This chapter explains **what `unknown-html` actually does in BasisCore Client v2.39.6, why the name is slightly misleading, how the runtime routes normal HTML elements into this component, and how to use it safely in practical client-side work**.

The most important thing to understand is this:

> `unknown-html` is not mainly a command you author explicitly. In real client-side usage, it is the runtime fallback component that BasisCore attaches to any `bc-triggers` element whose tag is **not** `form`, `input`, or `select`.

That means the name can be misunderstood.
It sounds like a handler for invalid or exotic markup only.
In practice, it is much broader than that.
It often powers perfectly normal elements such as:

- `<button>`
- `<div>`
- `<span>`
- `<td>`
- custom elements and web components
- and any other tag that carries `bc-triggers` but is not one of the three specialized HTML handlers

Related chapters:

- [`02-17-input.md`](./02-17-input.md)
- [`02-18-select.md`](./02-18-select.md)
- [`02-19-form.md`](./02-19-form.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`19-dom-events.md`](./19-dom-events.md)

---

## What `unknown-html` is for

Use `unknown-html` behavior when you want a non-specialized HTML element to **publish a BasisCore source**.

Typical use cases include:

- turning a `<button>` into a source publisher,
- publishing a sort key from a clickable table header cell,
- emitting a filter or action value from a `<span>` or `<div>`,
- wiring a custom element or web component into the BasisCore source system,
- emitting state from a simple clickable UI element without wrapping it in a `<basis>` command,
- and building lightweight UI interactions that feed `print`, `list`, `view`, `api`, `dbsource`, or user-defined components.

A useful mental model is this:

> `unknown-html` is the **generic HTML element publisher** in the BasisCore client runtime.

It does not render templates.
It does not create visual structure.
It simply takes an element, listens for events, extracts an id and a value, creates a source, and publishes that source into the current context.

---

## What the validated v2.39.6 client source actually shows

The uploaded client source includes the following relevant files:

- `src/component/html-element/HTMLIUnknownComponent.ts`
- `src/component/html-element/HTMLComponent.ts`
- `src/ComponentCollection.ts`
- `src/extension/ElementExtensions.ts`
- `src/tsyringe.config.ts`
- `example/component/html-element/simple/index.html`
- several other examples that attach `bc-triggers` to `button`, `span`, and `td`

Together, these files clarify the real behavior much better than the short reverse-engineered inventory alone.

### 1. `unknown-html` is a registered runtime component

In `src/tsyringe.config.ts`, the runtime registers:

```ts
container.register("unknown-html", { useToken: HTMLIUnknownComponent });
```

So `unknown-html` is a real command token in the IoC container.
But that alone does not tell you when it is used.

### 2. The implementation is intentionally minimal

`HTMLIUnknownComponent.ts` is very small:

```ts
export default class HTMLIUnknownComponent extends HTMLComponent<HTMLElement> {
  constructor(element: HTMLElement, context: IContext) {
    super(element, context);
  }
}
```

This is an important design signal.
It tells us that `unknown-html` has **no special tag-specific behavior of its own**.
It simply reuses the generic HTML publishing logic from `HTMLComponent`.

In other words:

- `input` has specialized input behavior,
- `select` has specialized select behavior,
- `form` has specialized form serialization behavior,
- but `unknown-html` is the generic fallback for everything else.

### 3. The runtime routes most `bc-triggers` elements into `unknown-html`

`ComponentCollection.ts` defines the recognized specialized HTML element list as:

```ts
static readonly knowHtmlElement = ["form", "input", "select"];
```

When the runtime scans elements with `bc-triggers`, it does this:

```ts
const key =
  ComponentCollection.knowHtmlElement.indexOf(tagName) != -1
    ? tagName
    : "unknown-html";
```

That means the fallback is used for **everything outside those three tags**.

This is the single most important fact in the chapter.
It means `unknown-html` is not just for weird tags.
It is also the default handler for many ordinary HTML elements such as:

- `button`
- `div`
- `span`
- `td`
- `th`
- `a`
- custom elements

### 4. Any element becomes a BasisTag when it has `bc-triggers`

In `ElementExtensions.ts`, `isBasisTag()` is defined as:

```ts
this.nodeType == Node.ELEMENT_NODE && this.hasAttribute("bc-triggers")
```

So the trigger is simple:

> If an element has `bc-triggers`, BasisCore treats it as a source-aware HTML runtime element.

Then the tag name decides whether the runtime uses `input`, `select`, `form`, or `unknown-html`.

### 5. The shipped examples validate `button`, `div`, and `span` usage

The uploaded project includes a real example file:

- `example/component/html-element/simple/index.html`

That example contains patterns like these:

```html
<button name="cms.test" bc-triggers="click" value="button.value">
  with button tag
</button>

<button
  name="cms.test"
  bc-triggers="click"
  bc-value="button.bc-value = [##cms.cms.date##]"
>
  with button tag
</button>

<div
  name="cms.test"
  bc-triggers="click"
  bc-value="div.bc-value = [##cms.cms.date##]"
>
  div
</div>

<span
  name="cms.test"
  bc-triggers="click"
  bc-value="span.bc-value = [##cms.cms.date##]"
>
  span
</span>
```

This is strong evidence that the intended runtime use is exactly what the code suggests:
`unknown-html` is the generic HTML-element source publisher.

### 6. The default source id can become `cms.unknown`

`HTMLComponent.ts` resolves the target source id like this:

1. try `bc-name`,
2. if not present, try `name`,
3. if still missing, publish to `cms.unknown`.

The example page explicitly demonstrates this behavior by displaying both:

- `cms.unknown.value`
- `cms.test.value`

That is an important operational detail.
If you forget `bc-name` and `name`, your element may still publish, but it will land in the generic fallback source.

### 7. The value extraction is generic and conservative

`HTMLComponent.ts` resolves the value in this order:

1. if the component is a checkbox and unchecked, use `bc-off-value` or `"off"`,
2. otherwise try `bc-value`,
3. otherwise try `this.node.value`,
4. if reading `.value` fails, leave the value as `null`.

For `unknown-html`, this matters a lot.
Many generic HTML elements do **not** expose a meaningful `.value` property.
So for tags such as `div`, `span`, `td`, and many custom elements, `bc-value` is usually the safest choice.

### 8. `unknown-html` is event-driven, not render-driven

Like the other HTML-element publishers, it inherits this priority from `HTMLComponent.ts`:

```ts
readonly priority: Priority = Priority.none;
```

That means it is not a rendering command.
It is an event-driven publisher.

---

## The mental model you should use

When a non-specialized HTML element has `bc-triggers`, the runtime does the following:

1. detects the element as a BasisTag,
2. sees that its tag is not `form`, `input`, or `select`,
3. resolves the `unknown-html` component,
4. attaches listeners for the listed DOM events,
5. reads the target source id from `bc-name` or `name`,
6. reads the value from `bc-value` or the element’s `.value` if available,
7. builds a `Source`,
8. and stores that source in the current context.

That gives you the full lifecycle in one sentence:

> **DOM event on a generic element → extract id and value → create source → publish into context**

---

## The attributes that matter most

The following attributes are the most important ones in `unknown-html` usage.

### `bc-triggers`

This is required for the element to participate as a BasisTag.
Without it, the runtime treats the element as normal HTML.

Example:

```html
<button name="app.action" bc-triggers="click" bc-value="refresh">
  Refresh
</button>
```

### `bc-name`

Sets the source id explicitly.

```html
<div bc-triggers="click" bc-name="app.sort" bc-value="age">
  Sort by age
</div>
```

### `name`

Fallback source id if `bc-name` is missing.

```html
<span name="app.mode" bc-triggers="click" bc-value="compact">
  Compact mode
</span>
```

### `bc-value`

This is usually the most important value attribute for `unknown-html`.
On generic tags, it is often safer than relying on `.value`.

```html
<td name="app.sort-by" bc-triggers="click" bc-value="name">Name</td>
```

### `bc-keyField`

Sets the key field for source merges.
This matters when the same source id is updated repeatedly and you want structured merge behavior.

### `bc-statusField`

Sets the status field name for the published source.
Use it only when your downstream logic expects that metadata.

### `bc-merge`

Controls merge behavior.
Supported merge semantics are covered in detail in [`10-merge-strategies.md`](./10-merge-strategies.md).

### `if`

Allows conditional publication.
If the expression resolves to false, the publish step is skipped.

### `OnProcessing`, `OnProcessed`, `OnRendering`, `OnRendered`

These lifecycle hooks are inherited from `ElementBaseComponent` and `HTMLComponent`.
They allow you to inspect or alter the publish workflow around a generic HTML event source.

### `bc-ignore`

Prevents the element from being treated as a BasisCore runtime element.
This is useful when you want the markup to remain fully inert from the runtime’s point of view.

---

## How value resolution works in practice

This is one of the most important practical topics in this chapter.

### Case 1: Button with `bc-value`

```html
<button name="app.cmd" bc-triggers="click" bc-value="save">Save</button>
```

Published source:

```json
{
  "id": "app.cmd",
  "value": "save"
}
```

This is the safest and clearest pattern.

### Case 2: Button without `bc-value`, but with `value`

```html
<button name="app.cmd" bc-triggers="click" value="save">Save</button>
```

The runtime will try to read `this.node.value`.
For buttons, that may work in browsers because buttons commonly expose a `value` property.
But `bc-value` is still clearer and more explicit in documentation and maintenance.

### Case 3: `div` without `bc-value`

```html
<div name="app.cmd" bc-triggers="click">Save</div>
```

Now the runtime tries:

1. `bc-value` → not present,
2. `this.node.value` → likely not meaningful on `div`,
3. value becomes `null`.

This can still publish a source, but probably not the source you intended.

For that reason, this pattern is usually better:

```html
<div name="app.cmd" bc-triggers="click" bc-value="save">Save</div>
```

### Case 4: Missing source id

```html
<span bc-triggers="click" bc-value="hello">Click</span>
```

No `bc-name` and no `name` means the runtime falls back to:

```text
cms.unknown
```

That may be useful for quick experiments, but it is usually too ambiguous for production code.

---

## Practical usage patterns

### Pattern 1: Action buttons

```html
<button name="app.action" bc-triggers="click" bc-value="reload">
  Reload
</button>

<button name="app.action" bc-triggers="click" bc-value="export">
  Export
</button>
```

This is a very clean way to drive downstream logic from a simple command source.

### Pattern 2: Sort headers in a table

The uploaded example set also contains real patterns like this:

```html
<td name="demo.sort-by" bc-triggers="click" bc-value="id">Id</td>
<td name="demo.sort-by" bc-triggers="click" bc-value="name">Name</td>
<td name="demo.sort-by" bc-triggers="click" bc-value="age">Age</td>
```

This is one of the best examples of `unknown-html` in real UI work.
The cell itself becomes the sort trigger.
No extra wrapper command is needed.

### Pattern 3: Simple clickable modes

```html
<span name="app.layout" bc-triggers="click" bc-value="grid">Grid</span>
<span name="app.layout" bc-triggers="click" bc-value="list">List</span>
```

This keeps the markup minimal while still integrating with the source repository.

### Pattern 4: Clickable custom component shell

```html
<product-card
  bc-triggers="click"
  bc-name="app.selected-product"
  bc-value="42"
></product-card>
```

This works well when you want a custom element to publish a BasisCore source but do not need a specialized runtime component for it.

---

## Example: generic click publisher

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Unknown HTML Example</title>

  <script>
    const host = {
      settings: {
        "connection.local.default": window.location.origin
      }
    };
  </script>
  <script src="/basiscore-2.39.6.min.js"></script>
</head>
<body>

  <button name="app.action" bc-triggers="click" bc-value="reload">
    Reload data
  </button>

  <button name="app.action" bc-triggers="click" bc-value="export">
    Export report
  </button>

  <basis core="print" datamembername="app.action" run="atclient">
    <layout>
      <div style="margin-top: 16px; padding: 8px; border: 1px solid #ccc;">
        Last action: @value@
      </div>
    </layout>
  </basis>

</body>
</html>
```

What happens here:

1. clicking either button triggers `click`,
2. the button publishes `app.action`,
3. the payload contains the chosen `bc-value`,
4. `print` receives the updated source,
5. the page reflects the current command.

---

## Example: sort UI built from normal table cells

```html
<table border="1" cellpadding="6">
  <thead>
    <tr>
      <td name="app.sort-by" bc-triggers="click" bc-value="id">Id</td>
      <td name="app.sort-by" bc-triggers="click" bc-value="name">Name</td>
      <td name="app.sort-by" bc-triggers="click" bc-value="age">Age</td>
    </tr>
  </thead>
</table>

<basis core="print" datamembername="app.sort-by" run="atclient">
  <layout>
    <div style="margin-top: 12px;">Current sort key: @value@</div>
  </layout>
</basis>
```

This is a good example of where `unknown-html` is more elegant than inventing extra wrapper markup.

---

## Example: why `bc-value` matters on non-input tags

### Risky version

```html
<div name="app.mode" bc-triggers="click">Compact</div>
```

This may publish a null or implementation-dependent value.

### Safer version

```html
<div name="app.mode" bc-triggers="click" bc-value="compact">Compact</div>
```

That is the better production pattern.

---

## Direct `<basis core="unknown-html">` usage

Because the token is registered, you may be tempted to write:

```html
<basis core="unknown-html" run="atclient"></basis>
```

However, the validated v2.39.6 client evidence strongly suggests that the intended and useful runtime form is the **HTML element + `bc-triggers` pattern**, not explicit authoring of the command token.

So for documentation and practical maintenance, this chapter recommends the following rule:

> Treat `unknown-html` as an internal runtime mapping for generic BasisTag elements, not as a first-choice authored `<basis>` command.

That keeps your markup aligned with the shipped examples and with the actual component routing logic.

---

## Relationship to `input`, `select`, and `form`

This comparison helps avoid confusion.

### `input`

Use when the element is literally an `<input>` and you want input-specific value behavior.

### `select`

Use when the element is a `<select>` and you want option-selection behavior.

### `form`

Use when the element is a `<form>` and you want full form serialization into a single source.

### `unknown-html`

Use when the element is any other `bc-triggers` element and you want a generic publish operation.

That is why `unknown-html` is often the right choice for:

- buttons,
- clickable containers,
- header cells,
- text spans,
- custom tags,
- and lightweight UI controls.

---

## Debugging tips

### 1. The click happens, but no source appears

Check these first:

- does the element actually have `bc-triggers`?
- is the event name correct, such as `click`?
- is the page running in the intended client-side BasisCore mode?
- is the element blocked by `bc-ignore`?

### 2. The source is published to the wrong id

Check whether you forgot `bc-name` or `name`.
If both are missing, the runtime falls back to `cms.unknown`.

### 3. The source id is correct, but the value is empty or null

This usually means one of two things:

- you relied on `.value` for an element that does not have a meaningful value,
- or your `bc-value` expression resolved to nothing.

On generic tags, prefer explicit `bc-value` whenever possible.

### 4. The event seems to fire more than once

Check whether the element is being mounted repeatedly by surrounding UI logic.
`HTMLComponent` uses `data-bc-init` as an internal guard, but repeated DOM replacement can still create fresh elements that need fresh listeners.

### 5. Lifecycle hooks behave unexpectedly

Remember that `OnProcessing`, `OnProcessed`, `OnRendering`, and `OnRendered` are string-resolved callback hooks.
Make sure the referenced functions are globally reachable in the execution context.

---

## Best practices

### Prefer explicit `bc-value` on non-input tags

For `button`, `div`, `span`, `td`, and custom elements, this is the clearest and safest option.

### Prefer explicit source ids

Use `bc-name` or `name` deliberately.
Do not rely on `cms.unknown` in production code unless you intentionally want a shared scratch source.

### Use it for lightweight event publishing, not layout rendering

`unknown-html` is a publisher, not a renderer.
If your goal is visual output, combine it with `print`, `view`, `list`, or another renderable command.

### Keep action values stable and semantic

Prefer values like:

- `reload`
- `sort:name`
- `layout:grid`
- `mode:compact`

instead of ad hoc human text that downstream logic must parse unpredictably.

### Use custom tags only when they truly help readability

`unknown-html` works with custom elements, but a simple `<button>` or `<span>` is often easier for other developers to understand unless you are already using a componentized UI system.

---

## Common mistakes

### Mistake 1: assuming the name means “broken HTML only”

It does not.
In practice, it is the generic handler for most `bc-triggers` elements outside `form`, `input`, and `select`.

### Mistake 2: using a `div` without `bc-value`

That often leads to null publication.

### Mistake 3: forgetting that `button`, `span`, and `td` also land here

Even though they are valid HTML elements, they still route through `unknown-html` because the specialized element list is intentionally small.

### Mistake 4: expecting rendering behavior

This component publishes sources.
It does not produce visual rendering by itself.

### Mistake 5: overusing `cms.unknown`

That makes downstream logic harder to reason about, especially in larger screens with multiple event publishers.

---

## Summary

`unknown-html` in BasisCore Client v2.39.6 is best understood as the **generic HTML-event source publisher**.

Its name is slightly deceptive.
It is not just for obscure or invalid markup.
It is the runtime fallback used for any `bc-triggers` element whose tag is not one of the three specialized HTML handlers:

- `form`
- `input`
- `select`

That makes it highly relevant in real client-side BasisCore work.
You will meet it whenever you wire up:

- buttons,
- spans,
- divs,
- table cells,
- custom elements,
- or other lightweight interactive UI fragments.

If you remember only one practical rule from this chapter, remember this one:

> For generic clickable elements, always think in terms of **`bc-triggers` + explicit source id + explicit `bc-value`**.

That pattern is simple, stable, and fully aligned with the validated v2.39.6 client implementation.
