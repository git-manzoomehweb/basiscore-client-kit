# §17 — Full `data-bc-*` Inventory

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §17 Full `data-bc-*` Attribute Inventory](./BasisCore-Complete-Reference-v2.39.6.md#17-full-data-bc--attribute-inventory)

This chapter explains **what the internal `data-bc-*` runtime markers are, why they appear in the DOM, how they are grouped inside the v2.39.6 client source, how you can use them for styling, debugging, automation, and test targeting, and where you should be careful not to treat them as stable author-facing APIs in the same way as `bc-*` attributes or `<basis core="...">` commands**.

This is an important chapter because many real BasisCore troubleshooting sessions eventually move from:

- “Why did my schema render this way?”
- “Which element is the actual answer container?”
- “Why is this upload field in invalid state?”
- “Where is the popup for autocomplete?”
- “Which part of the DOM belongs to this question?”

into:

- “Which `data-bc-*` markers did the runtime generate?”

That shift matters because these attributes are often the **most practical inspection layer** for schema debugging.
They also become useful when you need to:

- write CSS without guessing internal structure,
- inspect runtime-generated layouts,
- create reliable selectors for automation or QA,
- understand how a schema question is decomposed into parts,
- distinguish popup UI from inline UI,
- or verify whether a control is in view, invalid, readonly, interactive, or nested mode.

This chapter connects closely to:

- [`02-06-schema.md`](./02-06-schema.md)
- [`02-07-schemalist.md`](./02-07-schemalist.md)
- [`02-08-schemauploader.md`](./02-08-schemauploader.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`12-chart-component.md`](./12-chart-component.md)
- [`13-schema-component.md`](./13-schema-component.md)

---

## What `data-bc-*` attributes really are

The `data-bc-*` family is best understood as an **internal runtime DOM vocabulary**.

These attributes are not the same thing as:

- `bc-*` authoring attributes such as `bc-triggers` or `bc-name`,
- command attributes such as `datamembername`, `method`, or `schemaUrl`,
- or user-defined business data.

Instead, they are **markers generated or expected by BasisCore components** so that the runtime can:

- identify important DOM regions,
- wire child controls,
- attach event handlers,
- apply skins and direction-aware styles,
- locate nested containers,
- and keep a predictable internal structure across dynamic rendering operations.

A helpful mental model is:

- `bc-*` = **author-facing integration attributes**
- `data-bc-*` = **runtime-facing structural markers**

In most projects, you **read** `data-bc-*` much more often than you **write** it yourself.

---

## Should you write these attributes manually?

Usually, **no**.

In normal production authoring, you should let BasisCore generate these markers.
That is the safest and most future-friendly approach.

There are a few exceptions where manually referencing them is entirely reasonable:

- CSS selectors,
- DOM inspection tools,
- browser automation,
- integration tests,
- visual debugging,
- and carefully controlled custom wrappers around schema-generated output.

But even then, the recommended rule is:

> **Select them, inspect them, and style them — but avoid hand-authoring large fake internal structures unless you fully control the rendering contract.**

Why this matters:

- some markers are clearly intended as internal hooks,
- some exist because of one specific skin or control type,
- and some may shift across future releases even if command-level APIs stay stable.

So the safest posture is:

- **commands and `bc-*` attributes** are your main authoring surface,
- **`data-bc-*` markers** are your inspection and adaptation surface.

---

## Verified scope in the inspected v2.39.6 source

The master reference summarizes roughly **85 internal `data-bc-*` markers**.
In the uploaded TypeScript/CSS source tree, a scan of schema-related files reveals **86 distinct `data-bc-*` strings**, with one extra anomalous key:

- `data-bc-schema-info-part-`

That extra key appears to be an implementation artifact rather than part of the intended public inventory.
So for documentation purposes, the authoritative inventory is still the master-reference set, while the anomalous key is best treated as:

- an internal source quirk,
- not a recommended selector,
- and not something you should rely on in production code.

---

## Where these markers come from in the source tree

In the inspected client source, the `data-bc-*` markers are concentrated mainly in the schema subsystem, especially under:

```text
src/component/renderable/schema/
├── part-control/
│   ├── auto-fill/
│   ├── html/
│   ├── lookup/
│   ├── select-list/
│   ├── text/
│   ├── unknown/
│   └── upload/
├── question-container/
├── question-part/
├── question/
└── section/
```

This tells you something important immediately:

> **Most `data-bc-*` markers belong to the schema/form runtime, not to the whole BasisCore library equally.**

So if you are not using schema-driven forms, you may encounter very few of them.
If you are using `schema`, `schemalist`, `schemauploader`, upload fields, lookup fields, autocomplete fields, or nested parts, you will encounter many of them.

---

## How to read this inventory

The most useful way to understand these markers is by **role**, not by alphabetical order.

That is why this chapter is organized into the following layers:

1. form answer and question structure,
2. part and control structure,
3. popups and interactive controls,
4. layout and skin markers,
5. upload and HTML dialog markers,
6. debugging and validation markers,
7. and finally an alphabetical appendix.

---

## 1) Answer and question structure

These markers define the top-level shape of a rendered schema question and its answer area.

| Marker | Role |
|---|---|
| `data-bc-question` | Main question block rendered by the schema runtime. |
| `data-bc-question-title` | Question label/title text region. |
| `data-bc-title-container` | Wrapper around the title/help/title-layout region. |
| `data-bc-answer-container` | Main answer-area wrapper where the actual control UI appears. |
| `data-bc-answer` | A rendered answer item or answer block in question layouts. |
| `data-bc-answer-collection` | Container used when multiple answer blocks or repeated answer UI are present. |
| `data-bc-answer-title-container` | Wrapper for answer title/caption text near the answer UI. |
| `data-bc-answer-title` | Visible answer-side title text element. |

### Why these matter

When a schema question looks wrong, your first inspection steps are often:

- is the question wrapper present?
- is the title container rendered?
- is the answer container empty or hidden?
- is the answer collection being repeated unexpectedly?

These markers are therefore extremely useful for:

- layout debugging,
- CSS targeting,
- and automation selectors.

### Example — inspect missing answer content

```javascript
const q = document.querySelector('[data-bc-question]');
const answer = q?.querySelector('[data-bc-answer-container]');

console.log({
  hasQuestion: !!q,
  hasAnswerContainer: !!answer,
  answerHTML: answer?.innerHTML
});
```

---

## 2) Question part structure

A single schema question may be decomposed into one or more **parts**.
This is especially important in complex controls, validation handling, and nested schema layouts.

| Marker | Role |
|---|---|
| `data-bc-part` | A generic question part wrapper. |
| `data-bc-part-container` | Container around multiple parts or a part region inside a question. |
| `data-bc-part-ctl` | A low-level part-control marker, especially visible in unknown-control layouts. |
| `data-bc-validation-part` | Validation-scoped part wrapper used by the question-part subsystem. |
| `data-bc-part-related-cell` | Cell/wrapper used when a part participates in cell/grid layout logic. |

### Why parts matter

Many developers think in terms of “one question = one input.”
In the real schema runtime, the model is often closer to:

> **one question = one container + one or more parts + one or more control renderers**

That is why some layout, validation, or skin issues only become visible when you inspect part-level markers instead of only question-level markers.

---

## 3) Selection-list and radio/checklist markers

These markers are used by select-list style controls such as radio groups and checklists.

| Marker | Role |
|---|---|
| `data-bc-items` | Generic items wrapper used by list-like controls. |
| `data-bc-item` | Individual item inside a list-like control. |
| `data-bc-part-checkbox` | Checkbox-style list item region. |
| `data-bc-part-radio` | Radio-style list item region. |
| `data-bc-part-radio-container` | Wrapper around radio-list content. |
| `data-bc-part-radio-tab-container` | Template2/tab-style radio layout container. |
| `data-bc-part-radio-tab-button` | A tab-like clickable radio option. |
| `data-bc-part-radio-tab-active` | Marker for the currently active radio tab. |
| `data-bc-btn-cross` | Decorative/action sub-element used in template2 radio layouts. |

### Practical use

These are very useful when customizing radio/checklist layouts without rewriting the control.
For example:

```css
[data-bc-part-radio-tab-button] {
  cursor: pointer;
}

[data-bc-part-radio-tab-active] {
  font-weight: 600;
}
```

A safer customization strategy is to style the **runtime markers** rather than depending on fragile element nesting such as:

```css
.section > div > div > button
```

---

## 4) Autocomplete and search markers

These markers belong to the autocomplete subsystem, including popup and inline variants.

| Marker | Role |
|---|---|
| `data-bc-auto-complete` | Generic autocomplete wrapper. |
| `data-bc-auto-complete-container` | Container around autocomplete input and related controls. |
| `data-bc-auto-complete-single-type` | Input area for single-value autocomplete mode. |
| `data-bc-auto-complete-single-type-btn` | Adjacent button/action region for single-value autocomplete. |
| `data-bc-autocomplete-popup-container` | Full-screen or overlay popup wrapper for popup autocomplete. |
| `data-bc-autocomplete-popup` | The popup box itself. |
| `data-bc-fm-simple-autocomplete` | Inline/simple autocomplete wrapper. |
| `data-bc-search` | Search input inside popup or inline autocomplete layouts. |
| `data-bc-result` | Result list container. |
| `data-bc-show-search-popup-btn` | Button/trigger used to open popup-style search. |
| `data-bc-add-item` | Visual container for a selected autocomplete item. |
| `data-bc-value` | Storage/display slot for selected value in some interactive controls. |
| `data-bc-title` | Title/header text in popup item or dialog layouts. |
| `data-bc-body` | Body/content region inside popup layouts. |
| `data-bc-btn-close` | Close button for popup layouts. |
| `data-bc-btn-remove` | Remove/delete action for selected item entries. |

### Verified design insight

The source and CSS make it clear that BasisCore supports at least:

- popup autocomplete,
- simple inline autocomplete,
- single-type autocomplete,
- and multi-item add/remove behavior.

So when debugging autocomplete, do not assume you are dealing with only one DOM pattern.
The `data-bc-*` markers reveal which variant the runtime actually chose.

### Example — detect popup autocomplete at runtime

```javascript
const popup = document.querySelector('[data-bc-autocomplete-popup-container]');
if (popup) {
  console.log('Popup autocomplete is currently rendered.');
}
```

---

## 5) Lookup markers

Lookup is related to autocomplete, but it is its own subsystem.

| Marker | Role |
|---|---|
| `data-bc-fm-lookup` | Main lookup wrapper. |
| `data-bc-lookup-select-value` | The lookup-side selector/input area. |
| `data-bc-lookup-set-value` | The region where the chosen lookup value is shown or assigned. |
| `data-bc-text-input` | Text-like field wrapper used by lookup and other text-oriented controls. |

### Why these matter

Developers often group lookup and autocomplete together conceptually, but the runtime keeps them distinct.
If your CSS or tests target the wrong subsystem, you can easily style or inspect the wrong control.

---

## 6) Upload markers

These markers belong to upload and readonly-upload rendering.

| Marker | Role |
|---|---|
| `data-bc-file-input` | Underlying file input element. |
| `data-bc-upload-file-select` | Select/open-file wrapper region. |
| `data-bc-upload-file-list` | List container for uploaded items. |
| `data-bc-upload-file-item` | One uploaded-file item entry. |
| `data-bc-item-btn-delete` | Delete/remove button for an uploaded item. |
| `data-bc-item-download` | Download/open link for an uploaded item. |
| `data-bc-item-icon-frame` | Frame around file icon/preview. |
| `data-bc-item-icon` | File icon or preview image. |
| `data-bc-item-title` | File title or filename text. |

### Practical use

These markers are particularly helpful when you need to style upload previews consistently across:

- editable upload mode,
- readonly upload mode,
- image-preview mode,
- or custom validation states.

Example:

```css
[data-bc-upload-file-item] {
  margin-bottom: 12px;
}

[data-bc-item-title] {
  font-size: 12px;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

---

## 7) HTML dialog markers

These markers belong to HTML/iframe-based field rendering.

| Marker | Role |
|---|---|
| `data-bc-html-container` | Overlay/dialog container. |
| `data-bc-html` | Main HTML dialog box. |
| `data-bc-html-field-row` | Field row within HTML content layout. |
| `data-bc-iframe` | Embedded iframe used by the HTML field subsystem. |
| `data-bc-input-overlay` | Overlay layer covering input area in HTML layouts. |
| `data-bc-footer` | Footer region in HTML field templates. |
| `data-bc-body` | Main dialog body/content region. |
| `data-bc-title` | Dialog title/header region. |
| `data-bc-btn-close` | Close action element. |

### Why this matters

Without these markers, HTML-field layouts can look like arbitrary DOM blocks.
With them, you can immediately see:

- where the modal starts,
- where the iframe lives,
- which node is the actual body region,
- and where to attach inspection or styles.

---

## 8) Layout, grid, direction, and skin markers

These markers describe overall schema layout and presentation mode.

| Marker | Role |
|---|---|
| `data-bc-schema-main-container` | Root schema-rendering container. |
| `data-bc-schema-grid-container` | Grid manager container for schema layout. |
| `data-bc-schema-column` | Individual grid/cell column marker. |
| `data-bc-section` | Section wrapper inside a schema. |
| `data-bc-section-title` | Title region for a schema section. |
| `data-bc-schema-skin` | Current skin marker, such as `template1` or `template2`. |
| `data-bc-schema-direction` | Current direction marker, such as `rtl` or `ltr`. |

### These are among the most useful selectors in the entire inventory

For styling and localization, these markers are often safer than relying on body classes or project-specific wrappers.

Example:

```css
[data-bc-schema-direction="rtl"] [data-bc-title-container] {
  text-align: right;
}

[data-bc-schema-skin="template2"] [data-bc-section-title] {
  border-radius: 4px;
}
```

### Important distinction

`data-bc-schema-direction` and `data-bc-schema-skin` are **runtime-applied state markers**.
They are not the original command attributes themselves.

That means the runtime has already interpreted the schema configuration and reflected it into the DOM.
This is exactly why they are so useful for CSS.

---

## 9) Sub-schema and schema metadata markers

These markers are used for nested schema scenarios and internal question metadata.

| Marker | Role |
|---|---|
| `data-bc-sm-sub-schema-container` | Container for nested/sub-schema related UI. |
| `data-bc-schema-info-part` | Internal schema metadata marker related to parts. |
| `data-bc-schema-info-multi` | Metadata indicating multi-answer or multi-instance behavior. |
| `data-bc-schema-info-prpid` | Property id metadata region. |
| `data-bc-schema-info-type` | Schema/control type metadata marker. |
| `data-bc-schema-info-word` | Word/token metadata marker used by the question runtime. |

### Practical interpretation

These markers are usually less useful for visual styling and more useful for:

- runtime inspection,
- debugging generated schema structure,
- and understanding why a question was rendered with a certain internal contract.

In other words, this group is closer to **diagnostic metadata** than to user-visible layout.

---

## 10) Validation and state markers

These markers tell you when the runtime considers a control or part invalid or otherwise stateful.

| Marker | Role |
|---|---|
| `data-bc-invalid` | Invalid-state marker used by multiple controls and question parts. |
| `data-bc-keyword-verification` | Special state/styling hook related to keyword verification layouts. |
| `data-bc-init` | Initialization marker found in generic HTML component handling. |
| `data-bc-view-pass` | Password visibility toggle element. |
| `data-bc-view-pass-status` | Password visibility state marker. |
| `data-bc-schema-unknown-control` | Unknown-control fallback marker. |

### Why `data-bc-invalid` is especially important

If you only learn one internal marker from this chapter, learn this one.

`data-bc-invalid` is the most useful cross-control diagnostic hook because it appears across several control types and styles.
It lets you target invalid state consistently even when the inner element type changes.

Example:

```css
[data-bc-invalid] input,
[data-bc-invalid] select,
[data-bc-invalid] textarea {
  border-color: #b40020;
}
```

And for inspection:

```javascript
const invalidNodes = [...document.querySelectorAll('[data-bc-invalid]')];
console.log('Invalid schema regions:', invalidNodes.length);
```

---

## 11) Buttons and action helpers

A number of markers exist mainly to identify buttons and action regions.

| Marker | Role |
|---|---|
| `data-bc-btn` | Generic action/button region. |
| `data-bc-btns` | Buttons wrapper area. |
| `data-bc-btn-add` | Add action button. |
| `data-bc-btn-close` | Close action button. |
| `data-bc-btn-container` | Container around one or more action buttons. |
| `data-bc-btn-remove` | Remove/delete action button. |
| `data-bc-pair-btn-container` | Container for paired action buttons. |

### Practical use

These are helpful when you need to:

- restyle add/remove controls,
- identify popup close buttons,
- or hide/show action regions selectively.

Be careful, though:

- the same marker can appear in multiple control subsystems,
- so always scope button selectors under a larger subsystem marker when possible.

Safer:

```css
[data-bc-autocomplete-popup-container] [data-bc-btn-close] {
  opacity: 0.8;
}
```

Less safe:

```css
[data-bc-btn-close] {
  /* too global */
}
```

---

## 12) Miscellaneous structural markers

The remaining markers are small but still useful.

| Marker | Role |
|---|---|
| `data-bc-caption-title` | Caption/title text in certain question-part layouts. |
| `data-bc-content` | Generic content wrapper used in question-part layouts. |
| `data-bc-title` | Generic title/header region used in popup and item layouts. |

These should usually be selected only within a subsystem scope.
On their own, they are too generic to be good global selectors.

---

## Patterns that are safe to rely on

The following usage patterns are usually reasonable in real projects:

### 1. Skin-aware styling

```css
[data-bc-schema-skin="template2"] [data-bc-question] {
  margin-bottom: 0;
}
```

### 2. Direction-aware styling

```css
[data-bc-schema-direction="rtl"] [data-bc-question-title] {
  text-align: right;
}
```

### 3. Validation-aware styling

```css
[data-bc-invalid] [data-bc-text-input] {
  box-shadow: 0 0 0 1px #b40020;
}
```

### 4. Popup-specific styling

```css
[data-bc-autocomplete-popup-container] [data-bc-result] {
  max-height: 240px;
}
```

### 5. Automation selectors

```javascript
const uploadItems = document.querySelectorAll('[data-bc-upload-file-item]');
const sections = document.querySelectorAll('[data-bc-section]');
const questions = document.querySelectorAll('[data-bc-question]');
```

---

## Patterns to avoid

### Avoid treating internal markers as your only public contract

Do not build your entire app around the assumption that every internal marker is permanently stable across major releases.
Use them where they are helpful, but keep your main integration model centered on:

- commands,
- schema contracts,
- source contracts,
- and documented `bc-*` attributes.

### Avoid unscoped generic selectors

This is risky:

```css
[data-bc-title] {
  font-weight: 700;
}
```

Because `data-bc-title` appears in several contexts.

Prefer:

```css
[data-bc-html-container] [data-bc-title] {
  font-weight: 700;
}
```

### Avoid hand-writing fake internal trees unless necessary

If you manually create many `data-bc-*` nodes yourself, you risk:

- confusing the runtime,
- creating CSS collisions,
- misleading QA selectors,
- and hiding the true rendered structure.

---

## A good debugging workflow

When a schema UI is not behaving as expected, the following inspection order is very effective:

### Step 1 — confirm root layout state

Check:

- `[data-bc-schema-main-container]`
- `[data-bc-schema-direction]`
- `[data-bc-schema-skin]`

### Step 2 — inspect section/question structure

Check:

- `[data-bc-section]`
- `[data-bc-question]`
- `[data-bc-title-container]`
- `[data-bc-answer-container]`

### Step 3 — identify control subtype

Check whether the control is actually rendered as:

- lookup,
- autocomplete,
- upload,
- HTML dialog,
- radio list,
- checklist,
- or unknown-control fallback.

### Step 4 — inspect state

Check:

- `[data-bc-invalid]`
- `[data-bc-view-pass-status]`
- popup open/closed containers

### Step 5 — inspect nested/sub-schema metadata if needed

Check:

- `[data-bc-sm-sub-schema-container]`
- `[data-bc-schema-info-*]`

This is often faster than reading rendered HTML visually without semantic anchors.

---

## Full inventory by group

Below is the authoritative grouped inventory based on the master reference.

### Answer system

- `data-bc-answer`
- `data-bc-answer-container`
- `data-bc-answer-collection`
- `data-bc-answer-title`
- `data-bc-answer-title-container`

### Questions and parts

- `data-bc-question`
- `data-bc-question-title`
- `data-bc-part`
- `data-bc-part-container`
- `data-bc-part-ctl`
- `data-bc-part-checkbox`
- `data-bc-part-radio`
- `data-bc-part-radio-container`
- `data-bc-part-radio-tab-active`
- `data-bc-part-radio-tab-button`
- `data-bc-part-radio-tab-container`
- `data-bc-part-related-cell`
- `data-bc-validation-part`

### Autocomplete

- `data-bc-auto-complete`
- `data-bc-auto-complete-container`
- `data-bc-auto-complete-single-type`
- `data-bc-auto-complete-single-type-btn`
- `data-bc-autocomplete-popup`
- `data-bc-autocomplete-popup-container`
- `data-bc-fm-simple-autocomplete`
- `data-bc-result`
- `data-bc-search`
- `data-bc-show-search-popup-btn`
- `data-bc-add-item`

### Lookup

- `data-bc-fm-lookup`
- `data-bc-lookup-select-value`
- `data-bc-lookup-set-value`

### Upload

- `data-bc-file-input`
- `data-bc-upload-file-item`
- `data-bc-upload-file-list`
- `data-bc-upload-file-select`
- `data-bc-item-btn-delete`
- `data-bc-item-download`
- `data-bc-item-icon`
- `data-bc-item-icon-frame`
- `data-bc-item-title`
- `data-bc-items`
- `data-bc-item`

### HTML dialog

- `data-bc-html`
- `data-bc-html-container`
- `data-bc-html-field-row`
- `data-bc-iframe`
- `data-bc-input-overlay`

### Sub-schema and nested metadata

- `data-bc-sm-sub-schema-container`
- `data-bc-schema-info-part`
- `data-bc-schema-info-multi`
- `data-bc-schema-info-prpid`
- `data-bc-schema-info-type`
- `data-bc-schema-info-word`

### Layout

- `data-bc-schema-main-container`
- `data-bc-schema-grid-container`
- `data-bc-schema-column`
- `data-bc-section`
- `data-bc-section-title`
- `data-bc-schema-skin`
- `data-bc-schema-direction`

### Miscellaneous

- `data-bc-btn`
- `data-bc-btns`
- `data-bc-btn-add`
- `data-bc-btn-close`
- `data-bc-btn-container`
- `data-bc-btn-cross`
- `data-bc-btn-remove`
- `data-bc-caption-title`
- `data-bc-footer`
- `data-bc-help-btn`
- `data-bc-help-tooltip`
- `data-bc-invalid`
- `data-bc-keyword-verification`
- `data-bc-pair-btn-container`
- `data-bc-title`
- `data-bc-title-container`
- `data-bc-text-input`
- `data-bc-value`
- `data-bc-view-pass`
- `data-bc-view-pass-status`
- `data-bc-init`
- `data-bc-schema-unknown-control`
- `data-bc-content`
- `data-bc-body`

---

## Alphabetical appendix

This appendix is useful for search, QA lookup, and quick cross-checking.

- `data-bc-add-item`
- `data-bc-answer`
- `data-bc-answer-collection`
- `data-bc-answer-container`
- `data-bc-answer-title`
- `data-bc-answer-title-container`
- `data-bc-auto-complete`
- `data-bc-auto-complete-container`
- `data-bc-auto-complete-single-type`
- `data-bc-auto-complete-single-type-btn`
- `data-bc-autocomplete-popup`
- `data-bc-autocomplete-popup-container`
- `data-bc-body`
- `data-bc-btn`
- `data-bc-btn-add`
- `data-bc-btn-close`
- `data-bc-btn-container`
- `data-bc-btn-cross`
- `data-bc-btn-remove`
- `data-bc-btns`
- `data-bc-caption-title`
- `data-bc-content`
- `data-bc-file-input`
- `data-bc-fm-lookup`
- `data-bc-fm-simple-autocomplete`
- `data-bc-footer`
- `data-bc-help-btn`
- `data-bc-help-tooltip`
- `data-bc-html`
- `data-bc-html-container`
- `data-bc-html-field-row`
- `data-bc-iframe`
- `data-bc-init`
- `data-bc-input-overlay`
- `data-bc-invalid`
- `data-bc-item`
- `data-bc-item-btn-delete`
- `data-bc-item-download`
- `data-bc-item-icon`
- `data-bc-item-icon-frame`
- `data-bc-item-title`
- `data-bc-items`
- `data-bc-keyword-verification`
- `data-bc-lookup-select-value`
- `data-bc-lookup-set-value`
- `data-bc-pair-btn-container`
- `data-bc-part`
- `data-bc-part-checkbox`
- `data-bc-part-container`
- `data-bc-part-ctl`
- `data-bc-part-radio`
- `data-bc-part-radio-container`
- `data-bc-part-radio-tab-active`
- `data-bc-part-radio-tab-button`
- `data-bc-part-radio-tab-container`
- `data-bc-part-related-cell`
- `data-bc-question`
- `data-bc-question-title`
- `data-bc-result`
- `data-bc-schema-column`
- `data-bc-schema-direction`
- `data-bc-schema-grid-container`
- `data-bc-schema-info-multi`
- `data-bc-schema-info-part`
- `data-bc-schema-info-prpid`
- `data-bc-schema-info-type`
- `data-bc-schema-info-word`
- `data-bc-schema-main-container`
- `data-bc-schema-skin`
- `data-bc-schema-unknown-control`
- `data-bc-search`
- `data-bc-section`
- `data-bc-section-title`
- `data-bc-show-search-popup-btn`
- `data-bc-sm-sub-schema-container`
- `data-bc-text-input`
- `data-bc-title`
- `data-bc-title-container`
- `data-bc-upload-file-item`
- `data-bc-upload-file-list`
- `data-bc-upload-file-select`
- `data-bc-validation-part`
- `data-bc-value`
- `data-bc-view-pass`
- `data-bc-view-pass-status`

---

## Final guidance

The best way to think about `data-bc-*` is this:

- they are **extremely useful**,
- they are often the fastest way to understand the runtime DOM,
- they are excellent for CSS, QA, debugging, and inspection,
- but they are still mostly **internal structural markers**, not the primary authoring API.

So use them confidently — but use them with the right mindset.

If you need to **build** a BasisCore page, start from commands and source contracts.
If you need to **understand** a BasisCore page after it renders, start from `data-bc-*`.
