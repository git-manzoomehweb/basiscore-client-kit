# §20 — DOM Elements Created

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §20 DOM Elements the Library Creates](./BasisCore-Complete-Reference-v2.39.6.md#20-dom-elements-the-library-creates)

This chapter explains **which DOM elements BasisCore Client v2.39.6 clearly creates at runtime, where those elements come from in the uploaded source, why they are created, how they relate to rendering and user interaction, and what JavaScript developers should keep in mind when debugging pages that dynamically grow beyond the original HTML markup**.

The master reference gives a short but useful high-level inventory of elements the library creates:

- `div`
- `iframe`
- `li`
- `option`
- `script`
- `span`
- `style`

That inventory is correct as a compact summary.
However, it is much more useful when expanded into a practical development model.

Because in real BasisCore pages, those elements are not all created for the same reason.
Some are created to:

- build runtime containers,
- construct schema layouts,
- populate suggestion lists,
- load external JavaScript,
- host embedded HTML editors,
- inject CSS into the page,
- or provide small inline wrappers used by the schema UI.

This chapter turns that short list into a complete explanation.

It connects closely to:

- [`02-02-list.md`](./02-02-list.md)
- [`02-05-chart.md`](./02-05-chart.md)
- [`02-06-schema.md`](./02-06-schema.md)
- [`02-07-schemalist.md`](./02-07-schemalist.md)
- [`02-17-input.md`](./02-17-input.md)
- [`02-18-select.md`](./02-18-select.md)
- [`02-21-component.md`](./02-21-component.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`12-chart-component.md`](./12-chart-component.md)
- [`13-schema-component.md`](./13-schema-component.md)
- [`17-data-bc-inventory.md`](./17-data-bc-inventory.md)
- [`19-dom-events.md`](./19-dom-events.md)
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)

---

## Why this chapter matters

When developers inspect a BasisCore page in browser devtools, they often expect to see only the markup they wrote themselves:

- `<basis ...>` commands,
- ordinary HTML nodes,
- and server-rendered content.

But once the client runtime starts, BasisCore creates additional DOM nodes of its own.
Those nodes are part of the framework’s working surface.

That means a page can contain three different categories of DOM at the same time:

1. **author markup** — what you wrote in HTML,
2. **parsed/generated markup** — what BasisCore builds from templates and XML-like fragments,
3. **runtime support markup** — small helper elements created programmatically for interaction, layout, dialogs, suggestions, and dependency loading.

If you do not separate those three categories mentally, several things become confusing:

- “Where did this `div` come from?”
- “Why do I see an `iframe` even though I did not write one?”
- “Why did a `script` tag suddenly appear in `<head>`?”
- “Why are there `li` items inside a schema control even though my HTML did not include them?”
- “Why does the page now contain `style` tags that were not in the source file?”

A good working model is:

> **BasisCore creates only a small set of element types directly, but those elements are strategically important because they enable the runtime to render, compose, load, and interact.**

So this chapter is not only about memorizing tag names.
It is about understanding **why those tags are created** and **how they participate in the client runtime**.

---

# Part 1 — The verified inventory

## The compact verified list

The high-level verified list from the reverse-engineered reference is:

| Element | Typical BasisCore role |
|---|---|
| `div` | runtime containers, wrappers, schema layout cells, chart tooltips, fallback elements |
| `iframe` | HTML dialog / embedded custom editor in schema controls |
| `li` | autocomplete and lookup result rows |
| `option` | select control items |
| `script` | dynamic library loading |
| `span` | small inline schema title wrappers |
| `style` | CSS injection from the bundled runtime |

That table is the correct place to start.
But in practice we should divide these created elements into two groups.

---

## Two important creation styles in BasisCore

### 1. Explicit `document.createElement(...)`

These are the easiest to verify in the uploaded TypeScript source.
The runtime directly calls `document.createElement(...)` for concrete tags such as:

- `div`
- `iframe`
- `li`
- `option`
- `script`
- `span`

These direct creations appear in the schema subsystem, list rendering helpers, dynamic library loading, and chart tooltips.

### 2. Generated DOM from fragments, parsers, and loader runtime

Some DOM is not created by a simple `document.createElement("...")` call in application code.
Instead, it is produced by:

- `document.createRange().createContextualFragment(...)`,
- XML-to-HTML conversion helpers,
- Webpack style-loader runtime,
- D3 `.append(...)` operations,
- or template parsing utilities such as `Util.parse(...)`.

This matters because the master list includes `style`, and that tag is typically inserted through the bundler/runtime support layer rather than through ordinary application code in the TypeScript files you author directly.

So the correct interpretation is:

> **The inventory is a runtime DOM inventory, not only a literal list of `createElement()` calls in handwritten TypeScript.**

That is the most accurate way to read §20.

---

# Part 2 — Verified implementation sources in the uploaded project

The most useful uploaded files for this chapter are:

```text
src/wrapper/UtilWrapper.ts
src/component/renderable/ListComponent.ts
src/component/renderable/schema/SchemaComponent.ts
src/component/renderable/schema/QuestionGridManager.ts
src/component/renderable/schema/QuestionCellManager.ts
src/component/renderable/schema-list/SchemaListComponent.ts
src/component/renderable/schema/question-container/QuestionContainer.ts
src/component/renderable/schema/part-control/auto-fill/AutoFillSimpleType.ts
src/component/renderable/schema/part-control/auto-fill/SearchPopup.ts
src/component/renderable/schema/part-control/lookup/Lookup.ts
src/component/renderable/schema/part-control/html/HTMLFieldType.ts
src/component/renderable/schema/part-control/select/SelectType.ts
src/component/chart/BarChart.ts
src/component/chart/StackedChart.ts
src/component/chart/LineChart.ts
src/component/chart/FunnelChart.ts
src/component/chart/DonutChart.ts
src/component/chart/HalfDonutChart.ts
basiscore-2.39.6.min.js
```

These files show both the direct element creation calls and the broader runtime behavior that explains why those elements exist.

---

# Part 3 — `div`

## Why `div` is the most common created element

`div` is the framework’s general-purpose runtime container.
Whenever BasisCore needs a neutral wrapper with no semantic constraints, `div` is the default choice.

That happens in several places:

- schema root containers,
- schema grid containers,
- schema columns,
- list fallbacks,
- schema-list temporary output,
- chart tooltips,
- HTML field loading placeholders,
- answer-title wrappers,
- and other “safe generic container” situations.

So even though `div` looks simple, it plays a major structural role in the runtime.

---

## Verified `div` creation points

### Schema root container

In `SchemaComponent.ts`, the UI bootstrapping process creates the root schema container:

```ts
const container = document.createElement("div") as Element;
container.setAttribute("data-bc-schema-main-container", "");
this.setContent(container, false);
```

This is one of the most important runtime-created elements in the schema system.
It becomes the outer working container for the rendered form.

### List incomplete filler fallback

In `ListComponent.ts`, when a `<list>` has a divider/incomplete layout and no explicit incomplete template is provided, the component falls back to a newly created `div`:

```ts
const incompleteTemplate = incompleteTemplateStr
  ? $bc.util.toElement(incompleteTemplateStr)
  : document.createElement("div");
```

This `div` is not a visual feature by itself.
It is a **safe placeholder node** used to complete the list layout.

### Schema grid container

In `QuestionGridManager.ts`:

```ts
this._column = document.createElement("div");
this._column.setAttribute("data-bc-schema-grid-container", "");
```

This created `div` acts as the container for question placement when a grid-based layout is used.

### Schema columns

In `QuestionCellManager.ts`:

```ts
var cell = document.createElement("div");
cell.setAttribute("data-bc-schema-column", "");
```

These `div` elements are the runtime-generated columns that receive individual question UI blocks.

### Schema-list output wrapper

In `SchemaListComponent.ts`:

```ts
const div = document.createElement("div");
div.appendChild(document.createTextNode(item.title));
this.setContent(div, true);
```

This is a straightforward example of a lightweight wrapper created to hold rendered content.

### Inline answer-title wrapper

In `QuestionContainer.ts`, BasisCore creates a `div` for answer titles in some schema situations:

```ts
const template = document.createElement("div");
template.setAttribute("data-bc-answer-title", "");
```

This is another good example of a tiny framework-generated structure node.

### Chart tooltips

Chart components such as `BarChart.ts`, `StackedChart.ts`, `LineChart.ts`, `FunnelChart.ts`, `DonutChart.ts`, and `HalfDonutChart.ts` create tooltip containers with `div`:

```ts
const tooltip = document.createElement("div");
tooltip.setAttribute("id", "tooltip");
tooltip.setAttribute("class", "tooltip");
document.body.appendChild(tooltip);
```

This is important because chart rendering is often thought of as “pure SVG.”
In reality, BasisCore charts mix SVG output with HTML-based tooltip overlays.

### HTML field loading placeholder

In `HTMLFieldType.ts`:

```ts
const loading = document.createElement("div");
loading.innerText = "loading ...";
```

So even the embedded HTML editor workflow uses runtime `div` creation for its temporary UI state.

---

## Practical meaning of `div` in BasisCore

When you find new `div` elements in devtools, they are usually one of these things:

- a **layout container**,
- a **temporary wrapper**,
- a **placeholder**,
- a **tooltip**,
- or a **dialog/body support node**.

That means `div` in BasisCore is mostly **infrastructure DOM**, not business data DOM.

A useful debugging rule is:

> If a created `div` has `data-bc-*` attributes, it is usually part of the schema/layout runtime. If it has generic classes like `tooltip`, it is usually part of a specific widget behavior.

---

# Part 4 — `iframe`

## Where `iframe` is used

The clearest verified runtime use of `iframe` in the uploaded client source is the schema HTML field control.

In `HTMLFieldType.ts`:

```ts
const iframe = document.createElement("iframe");
iframe.setAttribute("data-bc-iframe", "");
```

This `iframe` is appended into the schema HTML dialog body and used as an embedded external editing surface.

---

## Why BasisCore creates an `iframe` here

The HTML field type is not a simple textarea.
It opens a dialog-like UI, loads `this.part.link` into an embedded document, and communicates with that document using `window.postMessage(...)`.

That means the `iframe` exists because BasisCore wants to support a **contained custom editing environment**.

This is useful when the value being edited is not a primitive string or number, but a structured object exchanged between:

- the BasisCore schema control,
- and an external HTML page or tool.

---

## Runtime shape

The resulting DOM conceptually looks like this:

```html
<div data-bc-html-container>
  <div data-bc-html>
    <div data-bc-body>
      <iframe data-bc-iframe src="..."></iframe>
      <div>loading ...</div>
    </div>
  </div>
</div>
```

The exact final shape may differ based on the template assets and timing, but this is the correct working model.

---

## Developer implications

If you use HTML-type schema parts:

- expect an `iframe` to appear at runtime,
- expect `message` events to become important,
- expect size calculation and load timing to matter,
- and debug the embedded page separately from the main page.

This is not just a cosmetic element.
It is a **runtime boundary between the host schema and a child document**.

---

# Part 5 — `li`

## Why BasisCore creates list items dynamically

`li` appears mainly in search/suggestion controls such as:

- autocomplete popup,
- simple autocomplete,
- and lookup.

These controls fetch suggestion results at runtime and then build the visible list from those results.
So the list items cannot be authored statically in HTML.
They must be generated dynamically.

---

## Verified `li` creation points

### Search popup

In `SearchPopup.ts`:

```ts
const li = document.createElement("li");
li.setAttribute("data-bc-value", item.value);
li.innerHTML = item.value;
```

### Simple autocomplete

In `AutoFillSimpleType.ts`:

```ts
const li = document.createElement("li");
li.setAttribute("data-bc-value", item.value);
li.innerHTML = item.value;
```

### Lookup

In `Lookup.ts`:

```ts
const li = document.createElement("li");
li.setAttribute("data-bc-value", item.value);
li.innerHTML = item.value;
```

These are consistent implementations of the same pattern.

---

## What these `li` elements represent

Each generated `li` usually represents one fetched `IFixValue` result.
It is not merely decorative.
It carries:

- a visible label,
- a `data-bc-value` attribute,
- and an interaction handler such as `click` or `dblclick`.

So the generated `li` is both:

- a **rendered suggestion row**,
- and a **selection action target**.

---

## Practical implications

When debugging autocomplete-style controls:

- inspect the generated `li` nodes,
- verify whether `ul.innerHTML = ""` is clearing old results,
- check whether the fetched result array is actually non-empty,
- and verify whether the expected event (`click` or `dblclick`) is attached.

If the network request succeeds but the suggestion UI looks empty, the generated `li` layer is one of the first things to inspect.

---

# Part 6 — `option`

## Why `option` is created dynamically

A schema `select` control usually receives its possible values from runtime data, not from hardcoded HTML.
That means its `<option>` elements must be built programmatically.

In `SelectType.ts`:

```ts
const option = document.createElement("option");
option.value = item.id.toString();
option.text = item.value;
```

This is a very clear and direct implementation.

---

## More than just label/value

The generated option may also carry schema-related metadata:

```ts
option.setAttribute("data-schema-id", item.schema.schemaId ?? "");
option.setAttribute("data-lid", item.schema.lid?.toString() ?? "");
option.setAttribute("data-param-url", item.schema.paramUrl);
option.setAttribute("data-schema-version", item.schema.schemaVersion ?? "");
```

This is important.
It means a generated `<option>` in BasisCore is sometimes not just a selectable value.
It can also be a **carrier of sub-schema activation metadata**.

So selecting an option may do more than set a value.
It may trigger nested schema loading.

---

## Developer implications

If a select behaves unexpectedly, inspect the runtime `<option>` nodes.
You may find that the issue is not the selected value itself, but missing metadata such as:

- `data-schema-id`,
- `data-param-url`,
- or `data-schema-version`.

That is why the generated option layer matters.

---

# Part 7 — `script`

## Why BasisCore creates script elements

`script` is created when the runtime needs to load a JavaScript dependency dynamically.

The clearest example is in `UtilWrapper.ts`:

```ts
script = document.createElement("script");
script.setAttribute("type", "text/javascript");
script.setAttribute("src", url);
document.getElementsByTagName("head")[0].appendChild(script);
```

This logic is used by `$bc.util.getLibAsync(...)`.

---

## What this means in practice

Dynamic script creation is used when a library is needed at runtime and may not already be present.
Typical scenarios include:

- loading AlaSQL,
- loading external component dependencies,
- or loading auxiliary client-side libraries configured by the host.

This behavior is important because it makes the runtime more flexible.
But it also means failures can happen late, at runtime, rather than during initial page parse.

---

## Event interaction

The dynamic script element is not only created; it also becomes an event source:

- `load`
- `error`

That connects this chapter directly to [`19-dom-events.md`](./19-dom-events.md).

---

## Debugging guidance

When a dynamic dependency does not load correctly:

- inspect `<head>` for generated `<script src="...">` tags,
- verify that the URL is correct,
- verify whether a `load` or `error` event occurred,
- and check whether the global object name BasisCore expects actually exists after loading.

In other words, the existence of a runtime-created `<script>` tag is often the fastest proof that `$bc.util.getLibAsync(...)` was invoked.

---

# Part 8 — `span`

## Why `span` appears in the inventory

`span` is used much less often than `div`, but it is still part of the runtime element inventory.

The clearest verified case in the uploaded TypeScript source appears in `QuestionContainer.ts`, where a small inline element is created for answer-title management:

```ts
const span = document.createElement("span");
```

This appears in a context where BasisCore is assembling small UI fragments for schema question presentation.

---

## Why `span` is the right choice here

Unlike `div`, which is block-like and structural, `span` is suitable for:

- inline labeling,
- compact text wrappers,
- and tiny non-structural UI markers.

So when BasisCore creates a `span`, it usually means the runtime is adding a **small inline UI fragment**, not a large layout block.

---

## Practical implication

If you see generated `span` elements inside schema question wrappers, do not assume they are accidental noise.
They may be part of the title/caption/answer-label structure produced by the runtime.

---

# Part 9 — `style`

## Why `style` is in the inventory even though you may not see it in handwritten TypeScript

The uploaded handwritten TypeScript source focuses mostly on application and component logic.
But the distributed bundle also contains CSS modules and style-loader/runtime behavior.

That is why `style` legitimately appears in the master inventory.

A practical reading is:

- BasisCore’s bundled CSS assets are injected into the document at runtime,
- and that injection results in generated `<style>` nodes.

This is especially relevant for:

- schema control styling,
- chart tooltip styling,
- autocomplete styling,
- upload styling,
- lookup styling,
- question container styling,
- and other UI assets bundled with the client runtime.

---

## Why this matters for developers

If you inspect the DOM and find `<style>` elements that you did not author manually, that is expected.
They are part of the client bundle’s CSS delivery mechanism.

This also means:

- CSS may arrive only after the JS bundle executes,
- UI appearance can depend on runtime style injection,
- and removing or altering those style tags in devtools may break widgets that otherwise look correct.

So `style` belongs in the DOM inventory even if its creation path is mostly bundler/runtime infrastructure rather than ordinary feature code.

---

# Part 10 — Elements created through conversion helpers

## Not everything comes from a hardcoded tag name

One of the most important details for advanced developers is that BasisCore also creates DOM indirectly through utility conversion functions.

In `UtilWrapper.ts`:

### XML/HTML to HTMLElement

```ts
const element = document.createElement(xmlElement.tagName);
```

### XML/HTML to Element with namespace support

```ts
const element = document.createElementNS(namespace, xmlElement.tagName);
```

These helpers are important because they mean the runtime can create many element types based on template input, not only the small static inventory listed in §20.

So the chapter title should be understood like this:

> **§20 lists the important recurring runtime-created element classes that developers commonly encounter, not the absolute mathematical limit of all tags BasisCore could ever materialize from parsed templates.**

That distinction matters.

For example:

- a template fragment may produce ordinary HTML nodes,
- XML conversion may recreate arbitrary nested markup,
- and SVG-aware conversion may create namespaced SVG elements.

But those are **template-driven reconstructions**, whereas the inventory in §20 focuses on the most visible and recurring runtime-created elements in normal client behavior.

---

# Part 11 — What developers should and should not assume

## What you should assume

You should assume that BasisCore may create supporting DOM around your authored markup.
That is normal.

You should also assume that generated DOM often has one of these roles:

- layout support,
- suggestion/result display,
- embedded editing,
- runtime library loading,
- or UI enhancement.

---

## What you should not assume

You should **not** assume that every generated node is stable API.

For example:

- a wrapper `div` may be an implementation detail,
- a generated tooltip may change shape in future versions,
- and CSS injection structure may vary with bundling/runtime details.

So do not build fragile application logic around exact incidental wrappers unless the relevant element is part of the documented public contract, such as well-known `data-bc-*` nodes inside schema controls.

A safe rule is:

> **Use generated DOM for debugging and understanding. Use documented attributes and command contracts for long-term application logic.**

---

# Part 12 — Debugging checklist by element type

## If you see unexpected `div` nodes

Check whether they are:

- schema containers,
- question columns,
- list placeholders,
- chart tooltips,
- or loading blocks.

Inspect for:

- `data-bc-*` attributes,
- `tooltip` class,
- position in the schema container tree.

## If an `iframe` appears

Check whether a schema HTML field is active.
Inspect:

- `data-bc-iframe`,
- `src`,
- related `message` traffic,
- and load/close behavior.

## If `li` results are missing

Inspect the corresponding suggestion `<ul>` and verify whether:

- network data returned rows,
- old rows were cleared,
- new `li` items were appended,
- and event handlers are attached.

## If a `select` has no options

Inspect the generated `<option>` layer and verify:

- the data source returned values,
- the `fillUI(...)` path ran,
- and any sub-schema metadata was attached.

## If a dynamic library never appears

Inspect `<head>` for generated `<script>` tags and verify:

- the URL,
- the `load`/`error` outcome,
- and whether the expected global object exists after load.

## If styles seem to appear “magically”

Inspect injected `<style>` nodes and remember that bundled CSS can be runtime-inserted rather than statically authored in page HTML.

---

# Part 13 — A concise mental model

If you want one short practical summary of this chapter, it is this:

- `div` = runtime structure and support containers
- `iframe` = embedded HTML editor/dialog surface
- `li` = dynamic result row
- `option` = dynamic selectable item
- `script` = runtime dependency loader
- `span` = small inline wrapper
- `style` = runtime CSS injection

That short map is enough to orient yourself quickly in devtools.

But the deeper lesson is more valuable:

> **BasisCore does not create many kinds of elements directly, but the elements it does create are central to how the client runtime becomes interactive.**

Those nodes are the visible trace of the framework’s internal work.

---

# Part 14 — Practical examples

## Example 1 — Chart tooltip container

A chart may create an HTML tooltip even though the visible chart body is SVG-based:

```ts
const tooltip = document.createElement("div");
tooltip.setAttribute("id", "tooltip");
tooltip.setAttribute("class", "tooltip");
document.body.appendChild(tooltip);
```

This means chart debugging may require inspecting both:

- the SVG tree,
- and the HTML tooltip layer in `document.body`.

---

## Example 2 — Schema select options

A schema select control creates options from runtime values:

```ts
values.forEach((item) => {
  const option = document.createElement("option");
  option.value = item.id.toString();
  option.text = item.value;
  select.options.add(option);
});
```

So if your select is visually empty, the first question is often not “Is the HTML wrong?” but:

- “Did the runtime receive and convert the values?”

---

## Example 3 — Lookup suggestions

A lookup field builds result rows dynamically:

```ts
const li = document.createElement("li");
li.setAttribute("data-bc-value", item.value);
li.innerHTML = item.value;
ul.appendChild(li);
```

This means the suggestion list is not static UI.
It is created fresh from fetched data.

---

## Example 4 — Dynamic script loading

The runtime can inject a dependency into `<head>`:

```ts
script = document.createElement("script");
script.setAttribute("src", url);
document.getElementsByTagName("head")[0].appendChild(script);
```

This is the clearest sign that BasisCore is trying to load something on demand.

---

# Part 15 — Final guidance

For medium-to-advanced JavaScript developers, the right way to use this chapter is not as an isolated list of tag names.
It is as a bridge between:

- DOM inspection,
- framework internals,
- runtime debugging,
- and extension work.

When you inspect a live BasisCore page, ask these questions:

1. Was this node authored, parsed, or programmatically created?
2. Is it structural, interactive, or infrastructural?
3. Is it stable public contract, or implementation detail?
4. Which subsystem probably created it — schema, chart, util loader, or list interaction?

If you follow that pattern, the generated DOM stops looking mysterious.
It becomes readable.

And once the generated DOM becomes readable, BasisCore itself becomes much easier to debug and extend.

---

## Cross-reference summary

For the event side of these generated elements, continue with:

- [`19-dom-events.md`](./19-dom-events.md)

For internal runtime markers attached to many generated nodes, continue with:

- [`17-data-bc-inventory.md`](./17-data-bc-inventory.md)

For the schema subsystem that creates many of these runtime elements, continue with:

- [`13-schema-component.md`](./13-schema-component.md)

For the next chapter in this sequence, continue with:

- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)
