# §2.6 — `schema` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §13-schema-component-—-the-form-builder](./BasisCore-Complete-Reference-v2.39.6.md#13-schema-component-the-form-builder)

This chapter explains **what the `schema` command really does in BasisCore v2.39.6, how it loads schema definitions, how `new`, `edit`, and `view` modes differ, how validation and submission actually work, how question parts are mapped to controls, and how to use the command safely in real projects without treating it like a generic form black box**.

The short reverse-engineered reference correctly says that `schema` is the schema-driven form renderer.

That is true, but still too short for implementation work.

The validated v2.39.6 client source shows that `schema` is not merely “a dynamic form tag.” It is a **form engine** that:

- loads a question schema from a URL or callback,
- optionally loads existing answers through `datamembername`,
- builds form sections and question containers dynamically,
- chooses a control implementation for each `viewType`,
- applies validation rules at question-part level,
- supports nested sub-schemas,
- optionally publishes submission results to a source,
- and renders in either editable or read-only mode depending on `displayMode`.

So the best mental model is this:

> `schema` is a **metadata-driven UI compiler for structured answer payloads**.

That is why it becomes one of the most important commands in larger BasisCore systems.

If you understand `schema`, then these related chapters become much easier to use correctly:

- [`02-07-schemalist.md`](./02-07-schemalist.md)
- [`02-08-schemauploader.md`](./02-08-schemauploader.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`13-schema-component.md`](./13-schema-component.md)
- [`17-data-bc-inventory.md`](./17-data-bc-inventory.md)

---

## What `schema` is for

Use `schema` when the form structure comes from metadata rather than from handwritten HTML.

Typical cases include:

- CMS-driven forms,
- configurable product specification forms,
- multilingual data-entry screens,
- reference-driven questionnaires,
- forms whose controls are determined at runtime,
- answer editing for previously saved records,
- and view-mode rendering of stored answer objects.

A practical example:

- the backend returns a schema that says property `13057` has three parts,
- part 1 is a `select`,
- part 2 is an integer text field,
- part 3 is another text field,
- and the client renders the correct UI automatically.

That is exactly the problem `schema` solves well.

If your form is static and will not change by metadata, a hand-built form with [`input`](./02-17-input.md), [`select`](./02-18-select.md), and regular HTML may be simpler.

If the form definition belongs to the server and should drive rendering centrally, `schema` is the right tool.

---

## The validated mental model

The client source shows the following lifecycle:

1. read command attributes,
2. bind the submit button selector,
3. decide mode from `displayMode`,
4. in `new` mode render immediately without an answer source,
5. in `edit` or `view` mode wait for answer data from `datamembername`,
6. load the question schema via `schemaUrl` or `schemaCallback`,
7. build question containers and section containers,
8. create controls based on each part’s `viewType`,
9. validate values when the form is collected,
10. publish the resulting answer payload to `resultSourceId` when valid.

That means `schema` is not just “render on page load.”

It is really two coordinated systems:

- a **schema loader and UI builder**, and
- an **answer collector and validator**.

Understanding that separation makes debugging much easier.

---

## The most important correction: `callback` is not the main submit mechanism

A common assumption is that the `callback` attribute on `<basis core="schema">` is the form submit callback.

The validated source does **not** support that mental model.

What the source actually does:

- clicking the button selected by `button="..."` calls `getAnswersAsync(false)`,
- if the result is valid, BasisCore publishes it to `resultSourceId`,
- `callback` is passed into question-part options and is used by several controls when values change or when read-only values are interacted with,
- `schemaCallback` is the hook for **loading the schema definition**, not for submit.

So in practice:

- `resultSourceId` is the real submission handoff,
- `callback` is a field-level interaction hook,
- `schemaCallback` is the schema-loading override.

This distinction is very important in production work.

---

## Minimal examples by mode

### 1) New mode

`new` mode builds a blank form from the schema definition.

```html
<button data-btn-add>Add</button>

<basis core="schema"
       run="atclient"
       schemaUrl="/schema/questions/1161"
       displayMode="new"
       button="[data-btn-add]"
       resultSourceId="demo.data"
       errorResultSourceId="demo.error"
       qs_rKey="www"
       qs_name="haha"
       direction="rtl">
</basis>

<basis core="callback" run="atclient" triggers="demo.data"></basis>
<basis core="callback" run="atclient" triggers="demo.error" method="onValidationFailed"></basis>

<script>
  function onValidationFailed(args) {
    console.log("Validation failed", args.source.rows);
  }
</script>
```

Use this when there is no existing answer object yet.

---

### 2) Edit mode

`edit` mode loads an existing answer source and renders editable controls populated with current values.

```html
<basis core="api"
       url="/schema/answers?id=[##inline.object.id##]"
       method="get"
       run="atclient">
</basis>

<button data-btn-edit>Save</button>

<basis core="schema"
       datamembername="answer.data"
       run="atclient"
       schemaUrl="/schema/questions"
       displayMode="edit"
       button="[data-btn-edit]"
       resultSourceId="demo.data"
       filesPath="siteName/"
       direction="rtl">
</basis>
```

Use this when the backend already has an answer record and you want to edit only the changes.

---

### 3) View mode

`view` mode renders the answer source in read-only form.

```html
<basis core="api"
       url="/schema/answers?id=[##inline.object.id##]"
       method="get"
       run="atclient">
</basis>

<basis core="schema"
       datamembername="answer.data"
       run="atclient"
       schemaUrl="/schema/questions"
       displayMode="view"
       qs_rkey="123">
</basis>
```

Use this when the user should inspect data, not modify it.

---

## The key attributes and what they really do

The short reference lists the main attributes, but the client source clarifies their exact role.

| Attribute | Real behavior in v2.39.6 |
|---|---|
| `schemaUrl` | Base URL used to fetch the question schema |
| `paramUrl` | Optional suffix passed into schema loading; by default it is appended to `schemaUrl` |
| `displayMode` | One of `new`, `edit`, or `view` |
| `button` | CSS selector used with `document.querySelectorAll(...)` to bind click handlers |
| `resultSourceId` | Source that receives the collected answer payload when validation succeeds |
| `errorResultSourceId` | Source that receives a validation-failed signal when validation fails |
| `callback` | Field-level callback used by parts, not the main submit callback |
| `schemaCallback` | Function name used to override schema loading |
| `cell` | Column count used by the default skin layout manager |
| `filesPath` | Prefix used by upload/blob controls when rendering existing files |
| `direction` | Fallback direction (`rtl`/`ltr`) if schema data does not override it |
| `skin` | In the source, the actual values are `default` and `template2` |
| `min_width`, `max_width`, `min_height`, `max_height` | Mainly used by the HTML popup control for iframe sizing |
| `options` | Global variable name evaluated at runtime and passed into validation configuration |

Two practical notes matter a lot:

### `button` is global, not local to the form element

The source uses:

```ts
document.querySelectorAll(this.buttonSelector)
```

So if your selector matches multiple buttons, they all trigger the same form collection.

This can be useful, but it can also cause surprising behavior if your selector is too broad.

### `skin` is not `template1` in the shipped source

The short reference describes `template1 | template2`, but the validated TypeScript source uses:

- `default`
- `template2`

So when documenting or implementing against the actual client source, prefer `default` and `template2`.

---

## How loading works

### Schema loading

If `schemaCallback` is **not** provided, the component creates a default loader.

That default loader behaves like this:

- if a schema path or suffix exists, it fetches `schemaUrl + paramUrl`
- otherwise it fetches `schemaUrl`

In other words, the command treats `schemaUrl` as the base and `paramUrl` as the extra path segment.

This explains why these two patterns both work:

```html
schemaUrl="/schema/questions/1161"
```

and

```html
schemaUrl="/schema/questions"
paramUrl="/1163"
```

### Where `paramUrl` comes from

In `new` mode, `paramUrl` usually comes from the command attribute.

In `edit` and `view` modes, if `paramUrl` is not explicitly set on the element, the component falls back to:

- `answer.paramUrl`

from the loaded answer object.

That makes edit/view pages more flexible, because the answer payload itself can tell the client which schema version path it belongs to.

---

## `schemaCallback`: the real schema-loading override

The source evaluates `schemaCallback` as a global function name.

The effective signature is:

```javascript
async function getSchemaAsync(context, schemaUrl) {
  // return one schema object
}
```

Example:

```html
<button data-btn-add>Add</button>

<basis core="schema"
       run="atclient"
       schemaCallback="getSchemaAsync"
       button="[data-btn-add]"
       resultSourceId="demo.data">
</basis>

<script>
  async function getSchemaAsync(context, schemaUrl) {
    const r = await fetch("/schema/questions/1161");
    const json = await r.json();
    return json.sources[0].data[0];
  }
</script>
```

Use `schemaCallback` when:

- schema loading needs custom authorization,
- you need preprocessing before returning the schema object,
- the schema comes from a nonstandard source,
- or you want to choose a schema dynamically in JavaScript.

Because the attribute is evaluated via `eval(...)`, keep the function global and explicit.

---

## `displayMode`: what really changes

The source uses exactly three modes:

- `new`
- `edit`
- `view`

### `new`

- no answer source is required,
- the component renders immediately,
- submit collects only newly entered values,
- if nothing meaningful is entered, no result is published.

### `edit`

- answer data is expected through `datamembername`,
- controls are pre-populated from the answer object,
- collected result contains only changed parts in `edited`, new repeated entries in `added`, and removals in `deleted`.

### `view`

- answer data is expected through `datamembername`,
- read-only control implementations are used,
- no submit source is published,
- only questions that have corresponding answer properties are rendered.

That last point is important.

In the client source, `view` mode does **not** blindly render every question from the schema. It checks whether a matching answer property exists first.

So if a schema defines ten questions but the answer object only contains values for three properties, view mode will show only the three populated questions.

---

## When `datamembername` is required

A very practical rule:

- in `new` mode, `datamembername` is usually unnecessary,
- in `edit` and `view` modes, it is usually required.

Typical edit/view pattern:

```html
<basis core="api"
       url="/schema/answers?id=1423330"
       method="get"
       run="atclient">
</basis>

<basis core="schema"
       datamembername="answer.data"
       run="atclient"
       schemaUrl="/schema/questions"
       displayMode="edit">
</basis>
```

If the form renders blank in edit/view mode, check these first:

1. is the API source actually publishing rows?
2. does `datamembername` point to the correct member?
3. does the answer object contain the expected shape?
4. is the schema URL resolving correctly?

For source and member basics, see [`03-binding-syntax.md`](./03-binding-syntax.md) and [`09-context-source-api.md`](./09-context-source-api.md).

---

## The question schema structure

The source expects a schema object with fields such as:

```json
{
  "schemaId": 1161,
  "paramUrl": "/1161",
  "schemaVersion": 1.1,
  "lid": 1,
  "direction": "rtl",
  "sections": [...],
  "questions": [...]
}
```

Each question has fields such as:

```json
{
  "prpId": 13057,
  "typeId": 262,
  "title": "Emergency Power",
  "multi": true,
  "sectionId": 1,
  "help": "help data",
  "parts": [
    {
      "part": 1,
      "viewType": "select",
      "caption": "Unit",
      "link": "/schema/fix-data/${prpId}/${part}?rkey=${rkey}",
      "validations": { "required": true }
    },
    {
      "part": 2,
      "viewType": "text",
      "caption": "Speed",
      "validations": { "required": true, "min": 200, "max": 4000, "dataType": "int" }
    }
  ]
}
```

So the main hierarchy is:

- schema
  - sections
  - questions
    - parts
      - validations / fix values / links / options

That is the core model you should keep in mind while designing schemas.

---

## How questions become controls

The command creates a `QuestionCollection` per schema question and then uses `QuestionPartFactory` to choose the correct control implementation for each part.

The validated source maps these editable view types:

### Basic inputs

- `text`
- `textarea`
- `password`
- `color`
- `time`

### Selection controls

- `select`
- `checklist`
- `radio`

### Search/reference controls

- `autocomplete`
- `simpleautocomplete`
- `reference`
- `simplereference`
- `lookup`

### Rich and file controls

- `html`
- `upload`
- `blob`

### Dynamic controls

- any `viewType` starting with `component.`

If the part type is unknown and does not start with `component.`, the source falls back to an unknown-control renderer.

In `view` mode the factory switches many part types to read-only implementations.

Examples:

- `select` → `ReadOnlySelectType`
- `checklist` → `ReadonlyCheckListType`
- `textarea` → `ReadOnlyTextAreaType`
- `upload` / `blob` → `ReadonlyUploadType`
- `component.bc.timepicker` → `ReadOnlyTime`
- `component.calendar.datepicker` → `ReadOnlyDate`

This matters because the displayed behavior in `view` mode is not just “disabled form inputs.”

Several controls have dedicated read-only rendering classes.

---

## The role of `multi`

`multi` is one of the most important question-level flags.

If `question.multi` is `true` and the form is not in view mode, the source enables add/remove behavior for repeated question instances.

That means a single schema question can produce multiple user answer blocks.

In practice:

- one question definition,
- many answer instances,
- each instance containing the same set of parts.

This is why the collected result uses `added`, `edited`, and `deleted` arrays for each property.

The client source treats repeated answers as first-class data, not as a hack around cloned HTML blocks.

---

## Layout behavior: `cell`, `skin`, sections, `colSpan`

The layout engine is more nuanced than the short reference suggests.

### Default skin

In the default skin, the command uses `QuestionCellManager`.

That manager creates a fixed number of schema columns based on:

- `cell`

So this:

```html
<basis core="schema"
       run="atclient"
       schemaUrl="/schema/questions/1161"
       displayMode="new"
       button="[data-btn-add]"
       cell="2"
       resultSourceId="demo.data">
</basis>
```

means: distribute questions across two columns in the default skin.

### `template2` skin

In `template2`, the source switches to `QuestionGridManager` instead of `QuestionCellManager`.

That has two important consequences:

1. the layout becomes grid-like,
2. question width is influenced by section `gridColumns` and question `colSpan`.

So for `template2`, `cell` is **not** the main layout driver in the same way it is for the default skin.

### Sections

If a question has `sectionId` and the schema contains matching sections, the renderer creates section containers first and then adds the question into that section’s own manager.

If a section title is missing, the title node is removed.

So sections are not cosmetic only; they influence layout grouping too.

---

## `direction` and schema override

You can set direction on the command:

```html
direction="rtl"
```

or

```html
direction="ltr"
```

But the source also checks `schema.direction`.

The effective rule is:

- use the schema’s own direction if present,
- otherwise fall back to the command’s `direction` attribute,
- otherwise default to `rtl`.

This is useful in multilingual projects where direction should be decided by schema metadata.

---

## `min_width`, `max_width`, `min_height`, `max_height`: what they are really used for

A common reading is that these attributes control overall form layout size.

That is **not** how the source uses them most directly.

The validated TypeScript source shows that these values are primarily used by the `html` part control when it opens an iframe-based popup.

In other words, they are especially relevant for `viewType="html"`, where BasisCore loads a linked HTML editor/view inside a modal iframe and sizes it between the configured minimum and maximum values.

So treat them mainly as **HTML popup sizing controls**, not as the master sizing system for the entire form container.

---

## Validation: what really happens

Validation is performed per question part.

The source validates rules such as:

- `required`
- `dataType`
- `regex`
- `minLength`
- `maxLength`
- `min`
- `max`
- file `size`
- file `mimes`
- mime-specific size rules

Errors are rendered inline through the question-part UI.

### `errorResultSourceId` behavior

The short reference says this source is for validation errors, which is broadly true, but the exact behavior matters.

When validation fails, the source does:

```ts
this.context.setAsSource(errorResultSourceId, hasValidationError)
```

So what gets published is effectively a **validation-failed signal**, not a full structured error object.

That means:

- use inline field UI for detailed error visibility,
- use `errorResultSourceId` to trigger page-level UX such as banners, toast messages, or status indicators.

Example:

```html
<basis core="callback"
       run="atclient"
       triggers="demo.error"
       method="onValidationFailed"></basis>

<script>
  function onValidationFailed(args) {
    document.getElementById("errorBox").textContent = "Validation failed.";
  }
</script>
```

### Validation message customization via `options`

The source supports an `options` attribute whose value is evaluated as a global variable name.

Example from the shipped project examples:

```html
<basis core="schema"
       run="atclient"
       schemaUrl="/schema/questions/1161"
       displayMode="new"
       button="[data-btn-add]"
       resultSourceId="demo.data"
       errorResultSourceId="demo.error"
       options="optionsConfig">
</basis>

<script>
  var optionsConfig = {
    validationErrors: {
      required: 111,
      type: 222,
      regex: 333,
      length: 444,
      range: 555,
      size: 666,
      mime: 777,
      "mime-size": 888
    },
    messagesApi: "/validation"
  };
</script>
```

If provided, `ValidationHandler` will try to fetch translated/customized validation messages using the schema `lid` culture.

If that fetch fails, it falls back to built-in default messages.

---

## The result payload: what gets published to `resultSourceId`

When validation succeeds, the command publishes a `IUserActionResult`-shaped object.

The structure is effectively:

```json
{
  "lid": 1,
  "paramUrl": "/1161",
  "schemaId": 1161,
  "schemaVersion": 1.1,
  "usedForId": 1423330,
  "ownerid": 999,
  "properties": [
    {
      "propId": 13057,
      "multi": true,
      "added": [...],
      "edited": [...],
      "deleted": [...]
    }
  ]
}
```

Each answer entry contains parts and values.

So the output is not a flat `{ field: value }` object.

It is a **schema-aware change payload**.

This is one of the strongest reasons to keep your backend and client aligned on schema semantics.

### Important nuance

If no valid user action exists, the component may produce `null` and **not publish anything** to `resultSourceId`.

So if your callback on the result source never fires, check whether:

- the form actually changed,
- required values were entered,
- and the generated payload was non-empty.

---

## `callback`: what it is good for in practice

The source passes `callback` into parts as a field-level interaction handler.

Its runtime shape is effectively:

```javascript
function onFieldInteraction({ element, prpId, typeId, value }) {
  // custom behavior
}
```

This is useful for:

- analytics,
- linked UI reactions,
- preview logic,
- custom detail popups,
- or synchronizing external components when a schema part changes.

Do not confuse it with the main submit pipeline.

For submit, the primary handoff is still `resultSourceId`.

---

## `qs_*`: query string parameters passed into part requests

The source scans attributes beginning with `qs_` and turns them into a data object.

So this:

```html
<basis core="schema"
       run="atclient"
       schemaUrl="/schema/questions/1161"
       displayMode="new"
       qs_rKey="www"
       qs_name="haha">
</basis>
```

creates query-string values approximately like:

```json
{
  "rKey": "www",
  "name": "haha"
}
```

These values are then made available to parts that load remote options, lookup data, autocomplete results, and similar resources.

This is especially useful when part links contain placeholders such as:

```text
/schema/fix-data/${prpId}/${part}?rkey=${rkey}
```

In other words, `qs_*` is one of the cleanest ways to contextualize a schema form without hard-coding values into every part definition.

---

## Dependencies between parts

Several list/reference/autocomplete controls also support dependency resolution.

A part can declare dependencies on other property parts.

At runtime, BasisCore:

- inspects all current question values,
- builds a dependency parameter object,
- injects those values into the dependent request,
- and if a dependency is marked `required` but empty, it raises validation feedback on the related source parts.

This is a powerful pattern for forms such as:

- choose country → then load cities,
- choose category → then load product families,
- choose parent option → then activate a dependent sub-schema.

So if your remote list endpoint needs the current value of another part, the dependency system is the supported way to model that.

---

## Sub-schema support

One of the most important advanced behaviors is nested schema rendering.

The source supports fix values that include embedded `schema` metadata.

When a selected item includes schema information, controls such as `select` can load a sub-schema dynamically.

That sub-schema is rendered as another `schema` command internally, with its own component collection.

This means BasisCore supports not only:

- dynamic form controls,

but also:

- **dynamic form branches whose structure changes based on the chosen value**.

That is a major capability.

### Practical example

A select option can carry:

- `schemaId`
- `paramUrl`
- `schemaVersion`
- `lid`

When selected, the control loads the corresponding nested schema into the UI.

When the parent form is collected, the child schema answers are embedded under the selected value.

This is why the answer payload can contain nested `answer` objects inside part values.

---

## Upload and blob controls

The `schema` command can render `upload` and `blob` parts, but developers should think about them together with [`02-08-schemauploader.md`](./02-08-schemauploader.md).

Why?

Because `schema` itself collects the answer payload, while `schemauploader` handles the file-upload workflow and blob binding afterward.

Important practical notes:

- existing uploaded files are rendered with `filesPath + file.url`,
- `filesPath` therefore matters when view/edit mode should show previously saved files,
- raw file values in the answer payload are not the end of the upload story,
- for production upload flows, pair schema submission with `schemauploader`.

If you only learn the `schema` side and ignore `schemauploader`, file fields will remain only half-understood.

---

## Custom components via `component.*`

If a part `viewType` starts with `component.`, the source creates a dynamic component container instead of using a built-in form control.

Examples seen in the project and source include patterns such as:

- `component.bc.timepicker`
- `component.calendar.datepicker`

These rely on the component repository system and can be backed by `host.repositories`.

This is one of the strongest extension points in the schema system.

Use it when:

- a built-in control is not enough,
- you need a richer domain-specific input,
- or you want schema-driven forms to host reusable custom widgets.

For dynamic component loading fundamentals, also read [`02-21-component.md`](./02-21-component.md).

---

## The HTML part is special

`viewType="html"` is not a normal text or select control.

The source opens a modal, loads an iframe from `part.link`, exchanges data through `postMessage`, and stores the returned object as the value.

This means the HTML part behaves more like an embedded micro-editor than a regular input.

It is useful when:

- the field needs its own dedicated editing UI,
- a structured object must be edited externally,
- or the field should be managed by an isolated embedded page.

Because it uses iframe messaging, it deserves more care than ordinary controls.

---

## Debugging checklist

When `schema` does not behave as expected, check these in order.

### The form does not render

- Is `run="atclient"` correct for your page?
- Is `schemaUrl` reachable?
- If using `schemaCallback`, is the function global and returning the schema object, not the whole HTTP response envelope?
- In edit/view mode, does `datamembername` point to the correct answer source?

### Clicking the button does nothing

- Does the `button` selector match a real element?
- Is it too broad or too narrow?
- Did the form generate a non-null result payload?
- Did validation fail and redirect into `errorResultSourceId` instead?

### Validation errors show, but no result source is published

That is expected behavior.

The source only publishes to `resultSourceId` when the collected answer is valid.

### `callback` is firing, but submit is not

That is also expected.

Remember:

- `callback` is a field interaction hook,
- `resultSourceId` is the main form submission handoff.

### Uploads or existing file links look broken

Check `filesPath` and your post-submit upload pipeline through [`02-08-schemauploader.md`](./02-08-schemauploader.md).

### `template2` layout is not respecting `cell`

That is expected.

In `template2`, layout behavior is driven primarily by grid behavior and section column logic, not by the default-skin cell manager.

---

## Best practices

### 1) Treat `schema` as a contract, not just a UI renderer

Your backend schema structure and your client expectations must stay aligned.

### 2) Keep submit handling source-based

Publish to `resultSourceId`, then let downstream commands or callbacks react to that source.

That fits BasisCore’s architecture better than trying to force direct imperative submit logic into the command itself.

### 3) Use `schemaCallback` only when needed

If the standard URL loading is enough, keep it simple.

### 4) Keep `button` selectors explicit

Prefer specific selectors such as:

```html
button="#product-form-save"
```

or

```html
button="[data-product-save]"
```

instead of broad selectors like `button` or `.btn`.

### 5) Use `qs_*` deliberately

It is one of the best ways to inject context into schema-driven parts.

### 6) Separate view/edit/new mentally

They share one command name, but they do not behave the same way.

### 7) Pair file fields with `schemauploader`

This prevents incomplete file workflows.

### 8) Be cautious with `eval`-based attributes

The source evaluates names for:

- `callback`
- `schemaCallback`
- `options`

So keep those references controlled, explicit, and globally accessible.

---

## When to use `schema` and when not to

Use `schema` when:

- the server decides what the form is,
- the form evolves by metadata,
- answer payloads must preserve schema semantics,
- you need nested or dynamic question behavior,
- or the same question set must support new/edit/view flows consistently.

Avoid `schema` when:

- the form is small and static,
- HTML is easier to maintain than metadata,
- or the backend does not actually own a meaningful schema model.

In those cases, a manual form is often simpler and easier to reason about.

---

## Final takeaway

The `schema` command is one of the most powerful parts of BasisCore.

But it is powerful for a very specific reason:

> it turns **schema metadata into runtime UI and schema-aware answer payloads**.

If you treat it like a normal HTML form helper, it will feel confusing.

If you treat it like a metadata-driven form engine with:

- schema loading,
- mode-specific rendering,
- part factories,
- inline validation,
- source-based submission,
- and optional nested schemas,

then its behavior becomes coherent and predictable.

That is the right mental model for medium-to-large BasisCore applications.

---

## Related chapters

- [`02-07-schemalist.md`](./02-07-schemalist.md)
- [`02-08-schemauploader.md`](./02-08-schemauploader.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-21-component.md`](./02-21-component.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`13-schema-component.md`](./13-schema-component.md)
- [`17-data-bc-inventory.md`](./17-data-bc-inventory.md)
