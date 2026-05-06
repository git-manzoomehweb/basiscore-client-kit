# §13 — Schema Component

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §13 Schema Component — The Form Builder](./BasisCore-Complete-Reference-v2.39.6.md#13-schema-component--the-form-builder)

This chapter explains **how the `SchemaComponent` subsystem actually works in BasisCore Client v2.39.6, how a `<basis core="schema">` element is turned into a runtime form, how the schema and answer contracts are interpreted, how question parts are dispatched by `viewType`, how validation and submission really behave, and what practical rules you should follow when using this subsystem in real applications**.

This chapter is intentionally deeper than the earlier [`02-06-schema.md`](./02-06-schema.md) command chapter.
The earlier chapter focuses on **authoring the `schema` command**.
This chapter focuses on the **component internals, rendering pipeline, data contracts, control factory, validation flow, and real operational behavior**.

It is especially relevant when you need to:

- build dynamic forms from server-provided schema definitions,
- understand the difference between `new`, `edit`, and `view`,
- wire schema output into an API or uploader pipeline,
- debug why a part is not rendered or not validated,
- customize validation messages or layout skins,
- work with dependent selects and sub-schemas,
- or reason about the exact payload that `resultSourceId` receives.

This chapter connects closely to:

- [`02-06-schema.md`](./02-06-schema.md)
- [`02-07-schemalist.md`](./02-07-schemalist.md)
- [`02-08-schemauploader.md`](./02-08-schemauploader.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)

---

## What the schema subsystem really is

At the markup level, BasisCore exposes schema-based forms through the `schema` command.
Under the hood, the validated v2.39.6 client source implements that command through **`SchemaComponent`**, which is one of the largest subsystems in the client library.

The correct mental model is not:

> “`schema` is just a prebuilt form widget.”

The better mental model is:

> **`SchemaComponent` is a runtime form engine that loads a question schema, maps an optional answer object onto it, creates question containers and part controls dynamically, validates user input, and publishes a structured user-action payload back into the BasisCore source system.**

That distinction matters because this subsystem is not only responsible for visual rendering.
It also owns:

- schema loading,
- answer hydration,
- direction and skin setup,
- section and layout management,
- control selection by `viewType`,
- multi-value question behavior,
- validation handling,
- sub-schema handling,
- and payload extraction on submit.

So when you use `schema`, you are not using a simple HTML form helper.
You are using a **full schema-driven UI and data-collection pipeline**.

---

## Verified source structure in v2.39.6

The uploaded client source shows the schema subsystem under:

```text
src/component/renderable/schema/
```

The most important files for understanding the runtime are:

- `SchemaComponent.ts`
- `IFormMakerOptions.ts`
- `IQuestionSchema.ts`
- `IAnswerSchema.ts`
- `IUserActionResult.ts`
- `QuestionContainer.ts`
- `Question.ts`
- `QuestionCellManager.ts`
- `QuestionGridManager.ts`
- `section/Section.ts`
- `part-control/QuestionPartFactory.ts`
- `part-control/*`

This tells you immediately that the subsystem is layered:

1. **component layer** — loads schema and answer data,
2. **layout layer** — organizes sections, cells, and grids,
3. **question layer** — manages one logical property,
4. **part layer** — renders one `part` of a property,
5. **value extraction layer** — produces user-action payloads,
6. **validation layer** — builds errors and updates the UI.

That layered design is the reason schema forms in BasisCore can support very different question types while still producing a consistent output structure.

---

## High-level lifecycle

The runtime lifecycle of `SchemaComponent` in the validated source is:

1. **initialize attributes**
2. **bind submit buttons**
3. **choose the run path based on `displayMode`**
4. **load the schema definition**
5. **optionally read the first answer row**
6. **build sections and container managers**
7. **create `QuestionContainer` objects**
8. **create `Question` instances**
9. **dispatch part controls by `viewType`**
10. **validate and extract user actions on submit**
11. **publish the result into `resultSourceId`**

That sounds simple, but there are important details at each stage.

---

## Initialization phase

During `initializeAsync()`, the component reads these major attributes into tokens or plain values:

- `schemaUrl`
- `paramUrl`
- `displayMode`
- `button`
- `resultSourceId`
- `errorResultSourceId`
- `callback`
- `schemaCallback`
- `cell`
- `filesPath`
- `direction`
- `skin`
- `min_width`
- `max_width`
- `min_height`
- `max_height`

It also binds click handlers to every element matched by the `button` selector.
That means the component treats the submit action as an **external trigger**, not an internal built-in button.

This is a useful design choice because it lets you:

- place submit buttons outside the form block,
- reuse one selector for more than one visual button,
- and keep the form layout independent from the page layout.

But it also means the schema component itself does **not** render the submit button for you.

---

## Run behavior by `displayMode`

One of the most important verified details in the source is that `SchemaComponent` has two different entry paths depending on `displayMode`.

### `displayMode="new"`

In `new` mode, the component does **not** wait for a source-backed answer.
It directly calls:

```ts
await this.initUIAsync(null)
```

So the form is built from the question schema alone.

This is the right mode when:

- you are creating a new record,
- you do not yet have an answer object,
- or you want a blank form that later publishes a new payload into `resultSourceId`.

### `displayMode="edit"` and `displayMode="view"`

For non-`new` modes, the component follows the normal source-backed path and eventually calls:

```ts
await this.initUIAsync(dataSource.rows[0])
```

That means the current implementation reads **the first row** of the bound source and treats that row as the answer object.

So for `edit` and `view`, the practical rule is:

> **Provide one answer object in the first row of `datamembername`.**

If your source contains multiple answer rows, the schema component itself does not iterate all of them.
That is one reason `schemalist` exists as a separate command.

---

## What `initUIAsync()` actually does

`initUIAsync()` is the center of the subsystem.
It resets state, resolves all runtime options, loads the question schema, and builds the UI.

At a high level, it performs these steps:

1. store the current answer,
2. reset the current container manager,
3. clear the internal question collection,
4. clear the cached submit callback,
5. create a fresh root container with `data-bc-schema-main-container`,
6. resolve runtime settings from tokens,
7. resolve the schema loader callback,
8. gather `qs_*` query-string parameters,
9. build `IFormMakerOptions`,
10. load the question schema,
11. build `ValidationHandler`,
12. set `data-bc-schema-direction` and `data-bc-schema-skin`,
13. build sections and question containers,
14. create the submit extraction function when applicable.

That means the schema UI is **fully rebuilt** when the component reruns.
So you should think of it as a dynamic renderer, not a static DOM enhancer.

---

## Schema loading model

The validated source supports two schema loading approaches.

### 1. Default schema loader

If `schemaCallback` is not provided, the component builds a default loader that fetches JSON from `schemaUrl`.

The exact logic is:

- if a `schemaUrl` argument is passed into the callback, the component appends it to the configured `schemaUrl` attribute,
- otherwise it uses the configured `schemaUrl` directly,
- then it expects a server response containing `sources[0].data[0]`.

In practice, this makes `schemaUrl` behave like a **base endpoint or prefix**.
That is why examples such as these both make sense:

```html
<basis core="schema"
       run="atclient"
       schemaUrl="/schema/questions/1161"
       displayMode="new">
</basis>
```

and:

```html
<basis core="schema"
       run="atclient"
       schemaUrl="/schema/questions"
       paramUrl="/1163"
       displayMode="new">
</basis>
```

### 2. Custom `schemaCallback`

If `schemaCallback` is provided, the runtime resolves it using `eval(...)` and calls it as:

```js
async function getSchemaAsync(context, schemaUrl) { ... }
```

This gives you full control over:

- where the schema comes from,
- how it is cached,
- how errors are handled,
- whether the schema is transformed before rendering,
- and whether multiple backends are combined.

Example from the uploaded examples:

```html
<basis core="schema"
       run="atclient"
       schemaCallback="getSchemaAsync"
       button="[data-btn-add]"
       resultSourceId="demo.data">
</basis>

<script>
  async function getSchemaAsync(context, schemaUrl) {
    const r = await fetch('/schema/questions/1161');
    const json = await r.json();
    return json.sources[0].data[0];
  }
</script>
```

### Practical interpretation

Use the default loader when your backend already returns the expected schema shape.
Use `schemaCallback` when your application needs to customize loading or transform the contract before it reaches the renderer.

---

## `paramUrl` and why it matters

A subtle but important implementation detail is that `paramUrl` is resolved like this:

```ts
paramUrl: paramUrlStr ?? this._answer?.paramUrl
```

That means `paramUrl` can come from either:

- the command attribute, or
- the answer object itself.

This is useful because the schema system often carries schema metadata together with the answer.
If you are editing an existing answer, the answer row can already include:

- `schemaId`
- `paramUrl`
- `schemaVersion`
- `lid`

and the runtime can reuse them.

In practical terms:

- **new forms** often provide `paramUrl` explicitly,
- **edit/view forms** often inherit it from the answer row.

---

## `qs_*` attributes and dynamic request parameters

One of the most practical verified details in the source is the built-in support for `qs_*` attributes.

The component scans its own attributes for names starting with `qs_` and builds a dictionary like:

```js
{
  rKey: "www",
  name: "haha"
}
```

from markup such as:

```html
<basis core="schema"
       run="atclient"
       schemaUrl="/schema/questions/1161"
       displayMode="new"
       qs_rKey="www"
       qs_name="haha">
</basis>
```

These values are then made available to parts and helper logic through `getQueryStringParamsAsync()`.
This is especially important for controls that load option lists from the server using `part.link`.

So `qs_*` is not a random convenience feature.
It is part of how dynamic controls such as selects, autocomplete, references, and dependent loaders receive external parameters.

---

## The effective form options object

Internally, `SchemaComponent` builds an `IFormMakerOptions` object.
This is the object passed down into questions and parts.

The verified `IFormMakerOptions` surface includes:

| field | role |
|---|---|
| `displayMode` | `new`, `edit`, or `view` |
| `paramUrl` | schema parameter URL |
| `schemaId` | current schema identifier |
| `version` | schema version |
| `lid` | language identifier |
| `minWidth`, `maxWidth` | optional sizing metadata |
| `minHeight`, `maxHeight` | optional sizing metadata |
| `direction` | `rtl` or `ltr` |
| `skin` | `default` or `template2` |
| `callback` | edit callback function |
| `subSchemaOptions` | configuration passed into nested schema instances |
| `dc` | dependency container |
| `getQueryStringParamsAsync` | function that resolves `qs_*` and dependency values |
| `filesPath` | upload-related path prefix |

This matters because it explains how deep subsystems receive their context.
For example, a select control does not independently read the original command attributes.
It reads from the already prepared `options` object.

---

## Core data contracts

The schema subsystem works with three main contracts:

1. **question schema**
2. **answer schema**
3. **user action result**

Understanding these three shapes is one of the keys to using the system effectively.

---

## Question schema shape

The validated `IQuestionSchema` interface looks like this conceptually:

```ts
{
  schemaId: string,
  schemaVersion: string,
  paramUrl: string,
  lid: number,
  direction?: 'rtl' | 'ltr',
  schemaName: string,
  baseVocab: string,
  sections: ISection[],
  questions: IQuestion[]
}
```

Each `question` includes information such as:

- `prpId`
- `typeId`
- `ord`
- `title`
- `wordId`
- `multi`
- `sectionId`
- `cssClass`
- `help`
- `disabled`
- `parts`
- `colSpan`

Each `part` includes information such as:

- `part`
- `viewType`
- `cssClass`
- `validations`
- `caption`
- `link`
- `uploadToken`
- `fixValues`
- `dependency`
- `method`
- `disabled`
- `readonly`
- `options`
- `multiple`
- `formIdContent`
- `placeHolder`

This means the server controls far more than just field labels.
It can define:

- the type of control,
- the validation rules,
- the choice source,
- CSS classes,
- placeholder text,
- sub-schema behavior,
- and whether the question is multi-valued.

---

## Answer schema shape

The validated `IAnswerSchema` contract is conceptually:

```ts
{
  usedForId: number,
  ownerid?: number,
  schemaId: string,
  schemaVersion: string,
  paramUrl: string,
  lid: number,
  lastUpdate: string,
  properties: [
    {
      prpId: number,
      answers: [
        {
          id?: number,
          parts: [
            {
              part: number,
              values: [
                { id?: number, value: any, answer?: IAnswerSchema }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

This structure is important because a property can contain:

- multiple answers,
- multiple parts per answer,
- multiple values per part,
- and even nested schema answers through `answer` on a part value.

That is why the schema subsystem must be more complex than a standard flat HTML form.
It is designed to work with **property-part-value hierarchies**, not only name/value pairs.

---

## User action result shape

When the form is submitted through the external `button` trigger, the component produces a `IUserActionResult` payload.
Conceptually, it looks like this:

```ts
{
  lid,
  paramUrl,
  schemaId,
  schemaVersion,
  usedForId?,
  ownerid?,
  properties: [
    {
      propId,
      multi,
      added?: [...],
      edited?: [...],
      deleted?: [...]
    }
  ]
}
```

This is a very important practical point:

> **`schema` does not automatically submit to the server.**

Instead, it produces a structured payload and publishes it into the source named by `resultSourceId`.
Then a later command, callback, uploader, or API pipeline can decide what to do with that payload.

That is why `schema` works well together with:

- [`02-08-schemauploader.md`](./02-08-schemauploader.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-16-callback.md`](./02-16-callback.md)

---

## Rendering pipeline

After the schema is loaded, `SchemaComponent` starts converting it into UI.

### Root container

The component creates a fresh root element with:

```html
<div data-bc-schema-main-container></div>
```

and then sets:

- `data-bc-schema-direction`
- `data-bc-schema-skin`

based on the resolved direction and skin.

### Validation handler

A `ValidationHandler` instance is created using the schema language ID and optional validation-message configuration.

### Sections

If a question has `sectionId` and the schema defines matching sections, the component creates a section container and places the question there.

### Container managers

If the question is not inside a section, or the current section has already established a container manager, the question is placed through one of two layout managers:

- `QuestionCellManager`
- `QuestionGridManager`

### Question containers

For each schema question, the component creates a `QuestionContainer`.
That object becomes the logical owner for all visual instances of that property.

### Questions

A `QuestionContainer` then creates one or more `Question` instances.
This is especially important for multi-value questions.

### Parts

Each `Question` creates one `QuestionPart` instance per schema part, using `QuestionPartFactory.generate(...)`.

So the rendering stack is effectively:

```text
SchemaComponent
  → Section / ContainerManager
    → QuestionContainer
      → Question
        → QuestionPart(s)
```

That hierarchy is one of the most useful things to understand when debugging complex schema behavior.

---

## Layout model: sections, cells, grids, and `colSpan`

The validated source uses two layout strategies depending on the active skin.

### Default skin

When the skin is not `template2`, the runtime uses `QuestionCellManager`.
That manager creates a fixed number of columns based on the `cell` value and distributes incoming questions round-robin across those columns.

So with:

```html
<basis core="schema" cell="2" ...>
</basis>
```

questions are distributed across two schema columns.

### `template2` skin

When the skin is `template2`, the runtime uses `QuestionGridManager` instead.
This manager supports `gridColumns` at the section level and respects question-level `colSpan`.

This is a stronger layout model for dashboard-like or modern admin UIs because a question can occupy more than one logical grid column.

### Section-aware behavior

Sections use their own container manager.
So a section can effectively reset the layout context.
This is useful when different sections need different visual density.

---

## Direction and skin resolution

The final direction is resolved using this logic:

1. use `schema.direction` if present,
2. otherwise use the command attribute `direction`,
3. otherwise fall back to the component default (`rtl` in the source path used here).

This means server-provided schema metadata can override the command attribute.
That is worth remembering when a form appears to ignore the direction you set in markup.

The validated skin surface is:

- `default`
- `template2`

`template2` is not just a CSS theme.
It changes several rendering decisions, including:

- section layout behavior,
- grid-based question placement,
- part caption rendering,
- and some specific control templates.

---

## How questions are mapped to answers

For each schema question, the component tries to find the matching answer property using:

```ts
this._answer?.properties.find(x => x.prpId == question.prpId)
```

That means matching is driven by `prpId`.

### Important `view`-mode nuance

The validated source contains a very important behavior in `view` mode:

- if a question has matching answer data, the question is rendered,
- if it does not have matching answer data, the question is skipped.

So `view` mode is not simply “edit mode with readonly controls.”
It is more selective.

A good practical interpretation is:

> **`view` mode behaves like a display of answered properties, not necessarily a display of every possible property in the schema.**

That makes sense for content display screens, profile read views, and answer-review UIs.

---

## Question containers and multi-value behavior

A `QuestionContainer` owns all visual instances of one logical property.
If the property is multi-valued, the container may create multiple `Question` instances.

### What `multi` means in practice

When `question.multi` is true and the display mode is not `view`, the runtime adds plus/minus behavior so the user can add or remove repeated answer items.

That means `multi` is not only a data flag.
It directly changes the UI interaction model.

### Removal model

When an existing answer instance is removed, its answer ID is tracked so the final user action payload can include deletion information.

So the submit payload is not just a snapshot of what is visible now.
It is a change-aware payload that can express:

- additions,
- edits,
- deletions.

---

## The part-control factory

One of the clearest verified parts of the implementation is `QuestionPartFactory.generate(...)`.
This is where the subsystem selects the concrete control class based on `viewType` and `displayMode`.

### Editable mode mappings

In non-`view` modes, the validated mappings include:

| `viewType` | runtime class |
|---|---|
| `text` | `TextType` |
| `textarea` | `TextAriaType` |
| `password` | `PasswordType` |
| `time` | `TimeType` |
| `color` | `ColorType` |
| `select` | `SelectType` |
| `checklist` | `CheckListType` |
| `radio` | `RadioListTypeDefault` or `RadioListTypeTemplate2` |
| `html` | `HTMLFieldType` |
| `autocomplete` | `AutoCompleteSingleType` or `AutoCompleteMultiType` |
| `simpleautocomplete` | `AutoCompleteSimpleType` |
| `reference` | `ReferenceSingleType` or `ReferenceMultiType` |
| `simplereference` | `ReferenceSimpleType` |
| `lookup` | `Lookup` |
| `upload` | `UploadType` |
| `blob` | `BlobType` |
| `component.*` | `ComponentContainer` |
| unknown | `UnknownType` |

### View mode mappings

In `view` mode, the factory uses a different set of classes for several types:

| `viewType` | runtime class in `view` |
|---|---|
| `checklist` | `ReadonlyCheckListType` |
| `radio` | `ReadonlyRadioType` |
| `textarea` | `ReadOnlyTextAriaType` |
| `select` | `ReadOnlySelectType` |
| `color` | `ReadonlyColorType` |
| `upload` / `blob` | `ReadonlyUploadType` |
| `component.bc.timepicker` | `ReadOnlyTime` |
| `component.calendar.datepicker` | `ReadOnlyDate` |
| default fallback | `ReadOnlyText` |

This is another reason the schema subsystem is not just a passive renderer.
It contains a substantial type system for both edit and view behavior.

---

## Supported control families

From the source tree and the factory, the schema subsystem clearly supports these control families.

### Basic textual inputs

- text
- textarea
- password
- time
- color

### Choice controls

- select
- checklist
- radio

### Search and reference controls

- autocomplete
- simpleautocomplete
- reference
- simplereference
- lookup

### Rich and embedded controls

- html
- upload
- blob
- component.*

### Fallback behavior

Unknown or unsupported `viewType` values do not silently disappear.
They are routed to an explicit unknown-control path.
That is good for debugging because the UI can expose that a control type was not resolved properly.

---

## Validation model

Validation in the schema subsystem is implemented per part through `QuestionPart.ValidateValue(...)`.

The validated rule surface includes:

- `required`
- `dataType` (`int` or `float`)
- `regex`
- `minLength`
- `maxLength`
- `min`
- `max`
- `size`
- `mimes`
- sub-schema validity

### Important behavior

Validation happens during answer extraction.
If a part fails validation:

- the part updates its own UI into an invalid state,
- a structured error object is produced,
- the question reports validation failure,
- and the schema submission process is affected.

### `throwError` behavior in `getAnswersAsync()`

The component supports two validation result modes:

- **throwing mode** — used when callers explicitly want failure to throw,
- **non-throwing mode** — used when the component wants to keep running but still publish an error signal.

This becomes important for:

- submit-button handling,
- sub-schema validation,
- and any custom code that calls `getAnswersAsync(true)` directly.

---

## Validation messages and `options`

The validated source supports custom validation-message configuration through the command attribute:

```html
options="optionsConfig"
```

where `optionsConfig` can contain:

```js
{
  validationErrors: {
    required: 111,
    type: 222,
    regex: 333,
    length: 444,
    range: 555,
    size: 666,
    mime: 777,
    'mime-size': 888
  },
  messagesApi: '/validation'
}
```

Internally, `ValidationHandler` maps `lid` to a language code and can fetch localized validation text.
If that fetch fails or is not configured, it falls back to built-in default messages.

This is a strong design choice because it lets you improve human-facing validation messages without rewriting the whole form engine.

---

## `errorResultSourceId` behavior

A practical point that should be documented very clearly:

> **In the validated implementation, `errorResultSourceId` is used to publish a simple validation-failure signal, not a rich structured error report.**

When validation fails and `throwError` is false, the component calls:

```ts
this.context.setAsSource(errorResultSourceId, hasValidationError)
```

where `hasValidationError` is effectively a boolean.

So if you bind a callback to that source, you should expect a lightweight signal such as “validation failed,” not a full tree of validation details.

That matches the shipped examples, where the error callback simply shows a message such as “error in validation.”

---

## Submission model and `resultSourceId`

The validated submission flow is:

1. a button matched by `button` is clicked,
2. `SchemaComponent.onClick()` calls an internally prepared function,
3. the component collects answers via `getAnswersAsync(false)`,
4. if the result is valid and non-empty, it publishes that result into `resultSourceId`.

Example:

```html
<button data-btn-add>Add</button>

<basis core="schema"
       run="atclient"
       schemaUrl="/schema/questions/1161"
       displayMode="new"
       button="[data-btn-add]"
       resultSourceId="demo.data"
       errorResultSourceId="demo.error">
</basis>

<basis core="callback"
       run="atclient"
       triggers="demo.data"
       method="onSchemaResult">
</basis>

<script>
  function onSchemaResult(args) {
    console.log(args.source.rows[0]);
  }
</script>
```

This is a clean architecture because the schema component is responsible only for building and validating the payload.
A different command or callback can then:

- send it to a server,
- persist it locally,
- convert it to blob upload format,
- or combine it with other data.

---

## What the result payload really represents

The payload published into `resultSourceId` is best understood as a **change-oriented user action object**.

That means:

- in **new** forms, it largely behaves like a complete set of added values,
- in **edit** forms, it can distinguish between `added`, `edited`, and `deleted`,
- and in nested schemas, part values can themselves carry nested `answer` objects.

This is one of the reasons the schema system integrates naturally with uploader and API workflows.
It already produces a semantically meaningful update object.

---

## Dependent values and dynamic option loading

The schema subsystem contains real support for dependent fields.
This is especially visible in `ListBaseType`.

### Server-loaded options

If a part does not have inline `fixValues`, it can load values from the server using `part.link`.
The URL is formatted using:

- `prpId`
- `part`
- `qs_*` values
- dependency-derived values

### Dependency rules

A part can define dependencies such as:

```json
{
  "prpId": 13057,
  "part": 1,
  "name": "rkey",
  "required": true
}
```

The runtime then reads the related question values and injects them into the request parameter map.
If a required dependency is missing, the related field can be marked invalid before the next request is made.

This is powerful because it allows schema authors to express real form dependency graphs without hardcoding page-specific JavaScript.

---

## Sub-schema support

One of the more advanced verified features in the source is **nested sub-schema support**.

The key idea is:

- some choice items can carry nested schema metadata,
- when the item is selected, the runtime loads another schema instance inside the current control region,
- the nested schema is rendered through another real `SchemaComponent`,
- and its collected result can be attached back to the selected value as `answer`.

### Where this appears in the code

This is implemented through `ListBaseType` and its sub-schema helpers, especially:

- `loadSubSchemaAsync(...)`
- `getSubSchemaValueAsync(...)`
- `allSubSchemaIsOkAsync()`

### Why it matters

This means BasisCore schema is not limited to flat forms.
It can express patterns like:

- choose a type, then show a type-specific nested editor,
- choose a reference item, then open a related structured answer area,
- or embed property-specific dynamic form branches.

### Important behavior

If a sub-schema fails validation, the parent part can receive a `sub-schema` validation error.
So nested validation participates in the main submit flow.

---

## Practical authoring examples

### New form

```html
<button data-btn-add>Save</button>

<basis core="schema"
       run="atclient"
       schemaUrl="/schema/questions/1161"
       displayMode="new"
       button="[data-btn-add]"
       resultSourceId="demo.data"
       errorResultSourceId="demo.error"
       qs_rKey="www"
       qs_name="sample"
       direction="rtl">
</basis>
```

Use this when you want a blank form generated from a schema definition.

### Edit form

```html
<basis core="api"
       run="atclient"
       url="/schema/answers?id=[##inline.object.id##]"
       method="get">
</basis>

<button data-btn-edit>Edit</button>

<basis core="schema"
       run="atclient"
       datamembername="answer.data"
       schemaUrl="/schema/questions"
       displayMode="edit"
       button="[data-btn-edit]"
       resultSourceId="demo.data"
       filesPath="siteName/"
       direction="rtl">
</basis>
```

Use this when you already have an answer object and want an editable form.

### View mode

```html
<basis core="api"
       run="atclient"
       url="/schema/answers?id=[##inline.object.id##]"
       method="get">
</basis>

<basis core="schema"
       run="atclient"
       datamembername="answer.data"
       schemaUrl="/schema/questions"
       displayMode="view">
</basis>
```

Use this when you want a read-oriented display of existing answers.
Remember that unanswered properties are not necessarily rendered in `view` mode.

### Template2 grid form

```html
<button data-btn-add>Save</button>

<basis core="schema"
       run="atclient"
       schemaUrl="/schema/questions/1167"
       displayMode="new"
       button="[data-btn-add]"
       resultSourceId="demo.data"
       errorResultSourceId="demo.error"
       skin="template2"
       cell="2"
       direction="rtl">
</basis>
```

Use this when you want the newer grid-oriented visual model.

### Custom schema callback

```html
<button data-btn-add>Save</button>

<basis core="schema"
       run="atclient"
       schemaCallback="getSchemaAsync"
       button="[data-btn-add]"
       resultSourceId="demo.data">
</basis>

<script>
  async function getSchemaAsync(context, schemaUrl) {
    const r = await fetch('/schema/questions/1161');
    const json = await r.json();
    return json.sources[0].data[0];
  }
</script>
```

Use this when loading is more complex than a direct fetch.

---

## Debugging guide

When a schema form does not behave as expected, the fastest debugging path is usually this order:

### 1. Confirm the schema contract

Check that the schema endpoint returns the expected:

- `schemaId`
- `schemaVersion`
- `lid`
- `questions`
- `sections`
- `parts`

### 2. Confirm the answer shape

For `edit` and `view`, confirm that the first row of `datamembername` really matches `IAnswerSchema`.
The most common failure is a shape mismatch in:

- `properties`
- `answers`
- `parts`
- `values`

### 3. Confirm `viewType`

If a control renders incorrectly, confirm the `viewType` value.
Unknown values are routed to the unknown-control path.

### 4. Confirm `prpId` matching

If a question does not show answer data, confirm that the answer property uses the same `prpId` as the question definition.

### 5. Confirm `button` and `resultSourceId`

If clicking “save” appears to do nothing, confirm that:

- the `button` selector matches a real element,
- the schema is not in `view` mode,
- and `resultSourceId` is defined.

### 6. Confirm validation dependencies

If select/reference-like controls do not load their values correctly, inspect:

- `part.link`
- `qs_*`
- `dependency`
- and upstream property values.

### 7. Confirm nested schema paths

If a sub-schema is involved, check whether the selected value actually contains nested schema metadata and whether the nested schema validates successfully.

---

## Practical limitations and cautions

The validated v2.39.6 implementation is strong, but there are some practical rules worth keeping in mind.

### It is source-publishing, not server-submitting

`schema` does not save data by itself.
It only publishes the structured result.

### It expects one answer object in source-backed runs

`edit` and `view` use the first row of the bound source.
If you need many answers rendered, use `schemalist` or another wrapper approach.

### It uses `eval()` for callback resolution

The runtime resolves `callback`, `schemaCallback`, and some option references using `eval(...)`.
So these hooks should be treated as **global JavaScript integration points**.

### View mode is selective

Unanswered questions may not be rendered in `view` mode.
So do not assume view mode is a one-to-one readonly mirror of the full question schema.

### Error signaling is intentionally lightweight

`errorResultSourceId` is a practical trigger channel, not a full validation-report source.

---

## When to use `schema`, `schemalist`, and `schemauploader`

A useful way to position the related commands is:

### Use `schema` when:

- you need one schema-driven form,
- you are editing or viewing one answer object,
- or you want one interactive schema UI that publishes a result payload.

### Use `schemalist` when:

- you need to render multiple schema-backed answers as a list,
- or you need repeated answer rendering, not just the first row.

### Use `schemauploader` when:

- you already have a schema-generated payload,
- and now need to send it to a backend or blob-storage workflow.

In other words:

- **`schema` builds**,
- **`schemalist` repeats**,
- **`schemauploader` persists**.

---

## Recommended mental model for production work

If you are building with BasisCore schema in a real application, the most useful mental model is this:

1. the server defines the shape of the form,
2. the client schema engine turns that shape into UI,
3. optional answer data hydrates that UI,
4. the user edits values,
5. the engine validates them,
6. the engine emits a structured change payload,
7. another BasisCore command or your own JS decides what to do with that payload.

That model is much closer to the real implementation than thinking of `schema` as “an HTML form generator.”

---

## Summary

`SchemaComponent` is one of the most capable parts of BasisCore Client v2.39.6.
It combines:

- schema-driven rendering,
- answer hydration,
- edit/view/new modes,
- typed part dispatch,
- layout management,
- validation,
- dependency-aware loading,
- sub-schema nesting,
- and structured result publishing.

The most important practical truths to remember are:

- `new` mode renders without an answer source,
- `edit` and `view` use the first answer row,
- `view` mode only renders properties that actually exist in the answer,
- `resultSourceId` receives a structured user-action payload,
- `errorResultSourceId` is a lightweight validation-failure signal,
- and the control system is driven by `viewType`, not by hardcoded page markup.

Once you understand those rules, the schema subsystem becomes much easier to design around, debug, and extend.

