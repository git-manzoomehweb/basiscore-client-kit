# §36 — Schema `lookup`, `autocomplete`, and `reference` Patterns

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §13 Schema component / Search-and-reference controls](./BasisCore-Complete-Reference-v2.39.6.md#13-schema-component)
>
> Related chapters in this documentation pack:
> [`02-06-schema.md`](./02-06-schema.md),
> [`13-schema-component.md`](./13-schema-component.md),
> [`33-iframe-postmessage-protocol.md`](./33-iframe-postmessage-protocol.md),
> [`34-dialog-and-popup-system.md`](./34-dialog-and-popup-system.md),
> [`35-file-upload-subsystem.md`](./35-file-upload-subsystem.md),
> `37-schema-validation.md` (next),
> `38-schema-helper-uis.md` (upcoming)

This chapter explains **how the five "search and reference" viewTypes inside a schema actually differ in BasisCore Client v2.39.6 — what `lookup`, `autocomplete`, `simpleautocomplete`, `reference`, and `simplereference` each render, how their URL templates are built, what the `qs_*` attribute prefix does, how `part.dependency` powers cascading selection, when fixed values bypass the server, and how sub-schemas attach to selected values for nested form composition**.

[`02-06-schema.md`](./02-06-schema.md) and [`13-schema-component.md`](./13-schema-component.md) list the five viewType names. This chapter goes deeper: the verified DOM each one produces, the verified URL template substitution, the verified dependency resolution at submit time, and the verified sub-schema linkage that lets a selected value carry its own nested form.

---

## Why this chapter matters

These five viewTypes look almost identical from the outside — "the user picks a value from a server-driven list" — but their implementations differ in important ways:

- **`autocomplete`** opens a separate popup modal with a search input.
- **`simpleautocomplete`** is the same popup but enforces single-select.
- **`reference`** uses an inline search input with results displayed below.
- **`simplereference`** is the same inline pattern, single-select.
- **`lookup`** combines a select element with a search box and supports dependency-driven cascading.

Knowing which variant fits which UX intent saves trying the wrong one and refactoring later. This chapter explains the verified differences and gives a decision matrix.

---

## Verified implementation evidence in v2.39.6

The bundle contains four distinct DOM structures across these five viewTypes:

| viewType | container attribute | popup vs inline | multi-select |
|---|---|---|---|
| `autocomplete` | `data-bc-autocomplete-popup-container` | popup modal | yes (multi) |
| `simpleautocomplete` | `data-bc-autocomplete-popup-container` | popup modal | no (single) |
| `reference` | `data-bc-fm-lookup` (with `data-bc-result`) | inline | yes (multi) |
| `simplereference` | `data-bc-fm-lookup` | inline | no (single) |
| `lookup` | `data-bc-fm-lookup` | inline + select | configurable |

The verified server-query mechanism is shared across all five:

```javascript
const term = inputElement.value;
const queryStrings = await this.getQueryStringParamsAsync();
const url = Util.formatString(this.part.link, { term, ...queryStrings });
const data = await Util.getDataAsync(url);
// Render data as result list
```

So all five build a URL by template substitution, fetch JSON via GET, and render the array of results. The differences are entirely in the UI shell that wraps this query.

For the broader schema component model, see [`02-06-schema.md`](./02-06-schema.md).

---

## The five viewTypes in one sentence

In BasisCore Client v2.39.6, the search-and-reference viewTypes are **five UI variants over the same server-query mechanism, where the URL is built from a `${term}` template plus auto-collected `qs_*` parameters and resolved dependencies, and where the difference between variants is the popup-versus-inline shell, the single-versus-multi select cardinality, and the optional cascade and sub-schema linkages**.

That single sentence accounts for everything else in the chapter.

---

## The shared query mechanism

All five viewTypes use the same three-step query process at runtime.

### Step 1 — collect query string parameters

The verified `queryStringsMakerAsync` body (defined on the schema's main container):

```javascript
queryStringsMakerAsync = async () => {
  const params = {};
  const qsAttrs = Array.from(this.node.attributes)
    .filter(attr => attr.name.startsWith("qs_"))
    .map(attr => attr.name);

  for (const name of qsAttrs) {
    params[name.substring(3)] = await this.getAttributeToken(name).getValueAsync(true);
  }
  return params;
};
```

So **any attribute on the schema element starting with `qs_` becomes a query string parameter** with the prefix stripped. For example:

```html
<basis core="schema"
       run="atclient"
       schemaId="123"
       qs_lang="fa"
       qs_tenantId="[##cms.session.tenantId##]">
</basis>
```

produces `lang=fa&tenantId=42` (or whatever the source resolves) on every lookup query in this schema. This is the verified mechanism for passing global per-page context to every server query.

The values are token-aware (see [`26-token-and-prototype-extensions.md`](./26-token-and-prototype-extensions.md)), so they can reference sources, cookies, or static literals.

### Step 2 — merge with part-level dependencies

The verified `getQueryStringParamsAsync` body:

```javascript
async getQueryStringParamsAsync() {
  let params = await this.owner.options.getQueryStringParamsAsync();

  if (this.part.dependency) {
    params = params || {};
    const all = await Promise.all(
      this.owner.owner.AllQuestions.map(q => q.getAllValuesAsync())
    );

    this.part.dependency.forEach(async dep => {
      const dependentQuestion = all.find(q => q.propId === dep.propId);
      // ... pull values out and add to params
    });
  }
  return params;
}
```

So a part can declare it depends on another part's value via `part.dependency`. At query time, the dependent part's current value is read and merged into the params, which then feed the URL template.

This is the verified mechanism for **cascading lookups** — choosing a country in one field updates the city dropdown in another.

### Step 3 — substitute into the URL template and fetch

The verified URL composition:

```javascript
const url = Util.formatString(this.part.link, { term, ...queryStrings });
const data = await Util.getDataAsync(url);
```

`Util.formatString` is a backtick-template substitution: every `${name}` in `this.part.link` is replaced with the corresponding value. So if `part.link` is:

```
/api/cities?country=${country}&q=${term}&lang=${lang}
```

and the merged params are `{country: "IR", lang: "fa", term: "tehr"}`, the final URL becomes:

```
/api/cities?country=IR&q=tehr&lang=fa
```

`Util.getDataAsync(url)` does a plain `fetch(url, {method: "GET"})` and returns the parsed JSON array.

This three-step mechanism is identical across all five viewTypes. What differs is what they do with the returned array.

---

## Variant 1 — `autocomplete` and `simpleautocomplete`

These two share the popup-modal pattern.

### The verified popup template

```html
<div data-bc-autocomplete-popup-container>
  <div data-bc-autocomplete-popup data-sys-autocomplete-popup>
    <div data-bc-title>...</div>
    <input data-bc-search type="text" data-sys-input-text />
    <ul data-bc-result data-sys-search-result></ul>
  </div>
</div>
```

The container uses the verified popup CSS described in [`34-dialog-and-popup-system.md`](./34-dialog-and-popup-system.md): fixed-position backdrop, centered 400px modal, dimmed overlay.

### The verified user flow

1. The user clicks a "show search" button next to the field (`data-bc-show-search-popup-btn`).
2. The popup is created and appended to the document body.
3. The user types into the `<input data-bc-search>`.
4. The verified `keyup` handler runs the query and rebuilds the result list.
5. Each result is an `<li data-bc-value="..." data-sys-hover data-sys-text>${value}</li>`.
6. The user **double-clicks** a result to select it (note: dblclick, not click).
7. The selected value is added to the field. If `multi` is true, the popup stays open. If single (`simpleautocomplete`), the popup closes.

### The dblclick semantics

The verified handler:

```javascript
liElement.addEventListener("dblclick", e => {
  e.preventDefault();
  if (this._valueSelectCallback(item)) {
    liElement.remove();
    if (!this._multi) {
      this._element.remove();
    }
  }
});
```

Two rules follow.

- A **single click does nothing**. Users sometimes find this frustrating; the verified UI requires double-click to select.
- After selection, the chosen `<li>` is removed from the result list (so the user does not pick the same item twice in multi mode).
- If `multi` is false, the entire popup is also removed (single-select closes the picker).

### When to use `autocomplete` versus `simpleautocomplete`

Use **`autocomplete`** when:

- the user can pick multiple values,
- you want a dedicated popup so the search field has plenty of room,
- you do not need the field to show currently-selected values inline (they go elsewhere in the UI).

Use **`simpleautocomplete`** when:

- the user picks exactly one value,
- you want the popup-style search,
- and you want the popup to auto-close on selection.

---

## Variant 2 — `reference` and `simplereference`

These two share the inline search-and-result pattern. Despite the name "reference," the rendered DOM uses `data-bc-fm-lookup` as the container — a slight naming inconsistency in the bundle.

### The verified inline structure

```html
<div data-bc-fm-lookup>
  <input data-bc-search type="text" />
  <ul data-bc-result></ul>
</div>
```

The result list is rendered inline directly below the search input, scrolling within `max-height: 200px` if many results match.

### The verified user flow

1. The user types into the inline `<input data-bc-search>`.
2. The verified `keyup` handler runs the query and rebuilds the inline result list.
3. The user **clicks** a result (single click) to select it.
4. The selected value is committed.

### Click semantics — different from autocomplete

The verified handler:

```javascript
liElement.addEventListener("click", e => {
  e.preventDefault();
  if (this.setValue(item)) {
    liElement.remove();
  }
});
```

So unlike autocomplete, **single click selects**. This is the inline equivalent and matches user expectation for inline lists.

### Verified result list CSS

```css
[data-bc-fm-lookup] [data-bc-result] {
  width: 100%;
  background-color: #FFF;
  top: 35px;
  max-height: 200px;
  overflow-y: auto;
  scrollbar-width: thin;
  margin: 0;
  padding: 0;
  list-style: none;
}

[data-bc-fm-lookup] [data-bc-result] li {
  border: 1px solid #CBD3DD;
  border-top: none;
  padding: 5px 5px;
  cursor: pointer;
}

[data-bc-fm-lookup] [data-bc-result] li:hover {
  background-color: #f4faff;
}
```

The result list scrolls vertically if it overflows 200px and has a thin scrollbar styling.

### When to use `reference` versus `simplereference`

Use **`reference`** when:

- multi-select is required,
- you want the user to type and see results without clicking a button to open a popup,
- the page has room for the inline result list.

Use **`simplereference`** when:

- single-select is required,
- you want the inline search,
- and selecting one value commits it without further interaction.

---

## Variant 3 — `lookup`

The `lookup` viewType is the most distinctive of the five. It combines a "current value" display with the inline search pattern, and supports cascading via `part.dependency`.

### The verified DOM structure

```html
<div data-bc-fm-lookup>
  <span data-bc-lookup-select-value>${currentLabel}</span>
  <span data-bc-lookup-set-value>${currentValue}</span>
  <input data-bc-search type="text" />
  <ul data-bc-result></ul>
</div>
```

So `lookup` adds two extra span elements showing the current selected value alongside the search-and-result interface.

### Verified styling rules

```css
[data-bc-fm-lookup] [data-bc-lookup-select-value] {
  display: inline-block;
  width: calc((100% - 10px) / 2) !important;
}

[data-bc-fm-lookup] [data-bc-lookup-set-value] {
  width: calc((100% - 10px) / 2) !important;
  padding: 0.1em 0.4em;
  display: inline-block;
  border: 1px solid #C7D6DB;
  border-radius: 5px;
  height: 35px;
  font-size: 12px;
  color: #555;
  position: relative;
  line-height: 35px;
  vertical-align: top;
}
```

Both spans take half the width minus a 10px gap. The "set value" span looks like a styled input field; the "select value" span is the live label.

### Cascading via `part.dependency`

This is the verified killer feature of `lookup`. When the part is configured with `dependency: [{ propId: "<other-part-id>" }]`, the query string params at every lookup query include the dependent part's current value.

So a typical configuration is:

```
Country part:
  viewType: "lookup"
  link: "/api/countries?q=${term}"

City part:
  viewType: "lookup"
  link: "/api/cities?country=${countryId}&q=${term}"
  dependency: [{ propId: "country", paramName: "countryId" }]
```

When the user changes the country selection, the city lookup automatically receives the new `countryId` on its next query.

The verified resolution code reads each dependent question's current value at query time, so dependencies are always live — there is no caching that could go stale.

### When to use `lookup`

Use `lookup` when:

- you need cascading selections (country → city, category → subcategory, etc.),
- you want the display of the currently selected value alongside the search field,
- the data set is large enough to require server-side filtering rather than `select`,
- and the schema-internal dependency mechanism fits better than custom JavaScript.

For non-cascading single picks, `simplereference` is simpler. For non-cascading multi picks, `reference` is simpler.

---

## Sub-schema linkage — when a selected value carries a nested form

A subtle but important verified feature: any of these viewTypes can have **sub-schemas** attached to specific values.

The verified flow:

```javascript
hasSubSchema = false;
fillUI(values) {
  this.hasSubSchema = values.some(v => v.schema);
}
```

So if any value in the result list has a `schema` property, the part is flagged as having sub-schemas.

When the user selects a value with a sub-schema:

```javascript
async getSubSchemaValueAsync(valueStr) {
  if (this.hasSubSchema) {
    const subSchemaCollection = this._subSchemaCollections[valueStr];
    // collect values from the nested sub-schema
    return await subSchemaCollection.composedAnswer;
  }
  return null;
}
```

The selected value carries its own answer payload alongside the parent schema's answer.

This enables **conditional questions** in the form: pick "Other" and a sub-schema with a free-text reason appears; pick "Has dependents" and a sub-schema with dependent details appears.

For the broader schema lifecycle that handles these nested answers, see [`02-06-schema.md`](./02-06-schema.md) and [`13-schema-component.md`](./13-schema-component.md).

---

## `fixValues` — the static-list shortcut

In addition to server-driven queries, the verified bundle supports a `fixValues` shortcut on the part configuration:

```javascript
if (this.part.fixValues) {
  this.fillUI(this.part.fixValues);
} else {
  this.loadFromServerAsync();
}
```

So if `part.fixValues` is set, the values come from the configuration directly with no server round-trip. This is useful for:

- short fixed lists (a country list of 5 options, status enums, day-of-week selectors),
- offline scenarios,
- testing without a server.

The shape of `fixValues` is the same as the server response — an array of objects with `id`, `value`, and optionally `schema`.

---

## Decision matrix — choosing among the five

| need | use | reason |
|---|---|---|
| Multi-select with popup search | `autocomplete` | popup gives roomy search |
| Single-select with popup search | `simpleautocomplete` | popup auto-closes on pick |
| Multi-select inline search | `reference` | inline list, less click depth |
| Single-select inline search | `simplereference` | most common pattern |
| Cascading dependent select | `lookup` | dependency mechanism |
| Static option list | any of the above with `fixValues` | no server round-trip |
| Conditional nested questions | any with `schema` on values | sub-schema attachment |

For the most common case — single-select from a server-driven list — `simplereference` is usually the right starting choice. Switch to `lookup` when cascading is needed; switch to `simpleautocomplete` when you want a more deliberate "open the picker, search, pick" interaction; switch to multi variants when multi-select is required.

---

## Verified pitfalls and implementation nuances

### 1. `autocomplete` requires double-click to select

The verified `dblclick` handler is the only way to commit. Single click does nothing. This is intentional but surprising. If you want single-click selection, use `reference` or `simplereference`.

### 2. The popup width is fixed at 400px

The verified CSS hard-codes `width: 400px` on `data-bc-autocomplete-popup`. Long values wrap inside the result list rather than widening the popup. There is no host option to adjust this.

### 3. `qs_*` attributes are read at *every* query

`getQueryStringParamsAsync` runs on every keyup. If your `qs_*` values come from heavy token resolution, every keystroke triggers that resolution. Cache expensive computations elsewhere if necessary.

### 4. The `data-bc-fm-lookup` container name is shared

`reference`, `simplereference`, and `lookup` all use this container. The visible difference is whether `data-bc-lookup-select-value` and `data-bc-lookup-set-value` are present (lookup) or absent (the references). Keep that in mind when targeting specific viewTypes with CSS or DOM queries.

### 5. The result `<li>` is removed after selection

In both inline and popup variants, the verified handlers call `liElement.remove()` after a successful selection. This prevents picking the same item twice in multi mode. But it also means the result list does not "remember" its previous state if the user keeps typing.

### 6. The result `max-height: 200px` is fixed

Inline variants scroll if more than ~7 items match. There is no host option to widen this. For very large result sets, prefer the popup variants which give more room.

### 7. Dependencies resolve at query time, not at part-load time

Changing the country does not immediately re-run the city query. The city's next lookup will pick up the new country, but the current results stay until the user types again. To force a refresh on dependency change, listen for the dependent part's value change with a custom callback.

### 8. `fixValues` and `link` are mutually exclusive in practice

If both are configured, `fixValues` wins (the server query is skipped). The bundle does not warn about this. Consider it a "fall-through" model: server query is the fallback when no fixed values are configured.

### 9. Sub-schemas have their own validation lifecycle

A nested sub-schema runs its own validation when the parent submits. If the sub-schema has invalid fields, the parent submission fails — but the error appears on the sub-schema's part, not on the parent. Make sure your form layout makes the nested validation surface visible.

### 10. The `schema` property on values is what activates sub-schemas

If your server response includes a `schema` object on any value, the part automatically becomes a sub-schema host. This can surprise teams whose server returns extra metadata named `schema` for unrelated reasons. Use a different property name on the server side to avoid the implicit activation.

---

## Worked example — country/city cascading lookup

```html
<basis core="schema"
       run="atclient"
       schemaId="address-form"
       qs_lang="[##cms.session.lang|('en')##]">
</basis>
```

With a part configuration like:

```json
{
  "parts": [
    {
      "propId": "country",
      "viewType": "lookup",
      "link": "/api/countries?q=${term}&lang=${lang}",
      "caption": "Country"
    },
    {
      "propId": "city",
      "viewType": "lookup",
      "link": "/api/cities?country=${countryId}&q=${term}&lang=${lang}",
      "caption": "City",
      "dependency": [
        { "propId": "country", "paramName": "countryId" }
      ]
    }
  ]
}
```

What happens:

1. User clicks the Country lookup and types "Iran".
2. Schema query: `/api/countries?q=Iran&lang=fa` — returns `[{id:"IR", value:"Iran"}, ...]`.
3. User picks Iran. Country part stores `countryId: "IR"`.
4. User clicks the City lookup and types "Tehran".
5. Schema query: `/api/cities?country=IR&q=Tehran&lang=fa` — returns Tehran-area cities.
6. User picks Tehran. City part stores its value.

The cascading works because the city's `dependency` config tells the schema to read the country's current value at every city query.

---

## Debugging guide

### 1. Confirm the URL template is correct

Log the URL just before fetch:

```javascript
console.log("lookup URL:", url);
```

If `${term}` or `${lang}` show as literal in the URL, the substitution failed — `formatString` requires the named parameter to exist in the merged params.

### 2. Confirm `qs_*` attributes are in scope

If a query string parameter is missing, check whether the `qs_*` attribute is set on the schema element (not on the part). Only schema-level `qs_*` attributes are picked up.

### 3. Confirm dependency resolution

If a cascading lookup ignores the parent value, check `part.dependency` configuration. Each entry needs a `propId` matching the parent and (optionally) a `paramName` that becomes the URL parameter.

### 4. Confirm result shape

The fetch response should be an array of objects with `id` and `value` (and optionally `schema`). If the response is wrapped in `{data: [...]}` or has different field names, the result list will be empty without errors.

### 5. Confirm popup vs inline

If you expected an inline search but got a popup, check the viewType — `autocomplete` and `simpleautocomplete` open popups; `reference` and `simplereference` are inline.

### 6. Confirm dblclick vs click

In autocomplete variants, single-click does nothing. If users complain that "selection doesn't work," they may not realize they need to double-click. Consider a UX hint or switch to inline variants.

### 7. Confirm sub-schema activation

If a value with a sub-schema does not show the nested form, log the value's `schema` field. If the server is not returning it, the sub-schema cannot activate.

---

## When to use server-driven lookups

Use these viewTypes when:

- the option list is too large for `select`,
- the options come from a database or API,
- the user benefits from typing to filter,
- cascading selection is required (use `lookup` specifically),
- conditional questions depend on the selected value (use sub-schemas).

Avoid them when:

- the option list is small and static (use `select`),
- the options are inherently free-form (use `text` or `textarea`),
- you need a date or time picker (use `date`/`time`).

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, the five search-and-reference viewTypes are **layered variants over a shared three-step query mechanism** — collect schema-level `qs_*` plus part-level dependencies, substitute into the `${term}`-aware URL template, and fetch as JSON. The variants differ only in popup-versus-inline shell, single-versus-multi cardinality, and lookup-specific cascading. Sub-schemas attach to selected values when the server response includes a `schema` field.

Internalizing that single picture explains every authoring choice and every debugging step in the rest of the chapter.

---

## Suggested progression

After this chapter, the most useful next readings are:

- [`02-06-schema.md`](./02-06-schema.md) for the broader schema part configuration model
- [`13-schema-component.md`](./13-schema-component.md) for the schema component lifecycle
- `37-schema-validation.md` (next) for validation rules that apply to these viewTypes
- `38-schema-helper-uis.md` (upcoming) for the help button and other helper UIs
- [`34-dialog-and-popup-system.md`](./34-dialog-and-popup-system.md) for the popup scaffolding used by autocomplete variants
- [`26-token-and-prototype-extensions.md`](./26-token-and-prototype-extensions.md) for the token semantics that power `qs_*` resolution

---

## Summary

The five search-and-reference viewTypes in BasisCore Client v2.39.6 are implemented as:

- a shared three-step query mechanism (collect `qs_*` schema params, merge `part.dependency` parent values, substitute into `${term}`-aware URL template, fetch as JSON),
- two distinct UI shells: popup (autocomplete variants) versus inline (reference variants and lookup),
- two distinct interaction patterns: double-click to select (popup) versus single-click (inline),
- a cascading mechanism via `part.dependency` that resolves at query time, not at part-load time,
- a `lookup`-specific display of currently-selected value alongside the search field,
- a `fixValues` shortcut that bypasses the server entirely,
- a sub-schema linkage activated when result values include a `schema` field,
- and a fixed 400px popup width and 200px inline result-list height that cap layout flexibility.

Treating those eight facts as the working model is the version-accurate way to design, deploy, and debug any search-driven form on a BasisCore page.
