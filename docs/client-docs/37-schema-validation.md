# §37 — Schema Validation

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §13 Schema component / Validation](./BasisCore-Complete-Reference-v2.39.6.md#13-schema-component)
>
> Related chapters in this documentation pack:
> [`02-06-schema.md`](./02-06-schema.md),
> [`13-schema-component.md`](./13-schema-component.md),
> [`35-file-upload-subsystem.md`](./35-file-upload-subsystem.md),
> [`36-schema-lookup-autocomplete-reference.md`](./36-schema-lookup-autocomplete-reference.md),
> `38-schema-helper-uis.md` (next)

This chapter explains **how the schema validation system actually works in BasisCore Client v2.39.6 — the nine verified validation rules and exactly what each one tests, the i18n mechanism that ships error messages in 16 cultures, the `messagesApi` mechanism that lets a server override the bundled messages, the `data-bc-invalid` and `data-bc-validation-part` DOM markers that drive visual feedback, the `errorResultSourceId` attribute that publishes validation results as a BasisCore source, and the per-part orchestration that walks rules in deterministic order and aggregates failures into a single error array**.

[`02-06-schema.md`](./02-06-schema.md) mentions validation as one of the schema's responsibilities. This chapter goes deeper: every rule with its verified regex or test logic, the placeholder substitution in error messages, the relationship between part validation and sub-schema validation, and the precise DOM and source-level signals that the validation pipeline emits.

---

## Why this chapter matters

Validation in BasisCore is implemented by a small, predictable set of rules — but the bundle does not surface them through high-level documentation. Teams typically discover them one at a time:

- "Why is my regex not firing?" because the value was empty and most rules skip when there's no value.
- "Why does the error appear once but not twice?" because the validation aggregates per part, not per validation rule.
- "Why is the message in English when I want Persian?" because the culture mapping uses numeric codes, not language strings.
- "How do I subscribe to validation errors elsewhere on the page?" because `errorResultSourceId` is the verified hook.

This chapter makes all four answerable from one place.

---

## Verified implementation evidence in v2.39.6

The bundle contains a `ValidationHandler` class that owns the i18n message catalog and renders error elements, plus per-part `ValidateValue` methods that walk through configured rules and accumulate failures.

The verified `ValidateValue(value, hasFailingSubSchema)` body is:

```javascript
async ValidateValue(value, hasFailingSubSchema = false) {
  const errors = [];

  if (hasFailingSubSchema) {
    errors.push(await this.owner.owner.validationHandler.getErrorElement("sub-schema", {}));
  }

  const isArray  = Array.isArray(value);
  const hasValue = isArray ? value && value.length > 0
                           : value && value.toString() !== "";

  if (this.part.validations) {
    // required
    if (this.part.validations.required && !hasValue) {
      errors.push(await ...getErrorElement("required", {}));
    }

    if (hasValue) {
      // type, regex, length, range, size, mime, mime-size — described below
    }
  }

  return errors;
}
```

The verified `ValidationHandler.getErrorElement(type, params)` body returns an object of shape:

```javascript
{
  type:        "<rule-name>",
  description: "<localized message with ${placeholder} resolved>",
  params:      <the params object>
}
```

Each part collects an array of these and renders them in its `data-bc-validation-part` element when any error is present.

These two pieces — the rule walk in `ValidateValue` and the message resolution in `getErrorElement` — are the heart of validation.

---

## The validation system in one sentence

In BasisCore Client v2.39.6, validation is **a per-part rule walk that produces an array of localized error elements, where rules are skipped when the value is empty (except `required`), where each error carries a `type`, `description`, and `params`, and where the schema aggregates all part errors and optionally publishes them as a source via `errorResultSourceId`**.

That single sentence accounts for everything else in the chapter.

---

## The nine verified rules

The bundled message catalog defines the following rules. Each is described with its verified test logic.

### `required`

Fires when:

- the value is `null`, `undefined`, empty string, or
- the value is an array with zero entries.

Verified test:

```javascript
const isArray  = Array.isArray(value);
const hasValue = isArray ? value && value.length > 0
                         : value && value.toString() !== "";
if (this.part.validations.required && !hasValue) errors.push(...);
```

Verified messages:

| culture | message |
|---|---|
| fa | پر کردن این فیلد الزامیست |
| en | this field is required. |

This is the only rule that fires on missing values. All the rest are skipped when `hasValue` is false.

### `regex`

Fires when the value (as string) does not match the part's `regex` pattern.

Verified test:

```javascript
if (this.part.validations.regex && !isArray) {
  if (!new RegExp(this.part.validations.regex).test(value.toString())) {
    errors.push(...);
  }
}
```

Verified messages:

| culture | message |
|---|---|
| fa | فرمت وارد شده صحیح نیست. |
| en | invalid format |

Two rules to remember.

- The pattern is wrapped in `new RegExp(...)`. Special characters in the pattern must be JSON-escaped for the schema definition. A pattern like `^\d+$` becomes the JSON string `"^\\d+$"`.
- This rule skips arrays — only scalar values are tested.

### `type`

Fires when the value does not match the configured `dataType`. Two types are verified: `int` and (anything else, treated as float).

Verified test:

```javascript
if (this.part.validations.dataType && !isArray) {
  const regex = (this.part.validations.dataType === "int")
    ? /^[+-]?\d+$/
    : /^[+-]?\d+(\.\d+)?$/;
  if (!regex.test(value.toString())) errors.push(...);
}
```

Verified messages:

| culture | message |
|---|---|
| fa | عدد وارد شده صحیح نیست |
| en | invalid type of variable. |

So:

- `dataType: "int"` requires `[+-]?\d+`
- `dataType: "float"` (or anything else) requires `[+-]?\d+(\.\d+)?`

A scientific-notation number like `1e5` would fail the `int` and `float` tests.

### `length`

Fires when the string length is outside the configured `minLength` / `maxLength`.

Verified test:

```javascript
let lengthOk = true;
if (this.part.validations.minLength) lengthOk = value.length >= this.part.validations.minLength;
if (lengthOk && this.part.validations.maxLength) lengthOk = value.length <= this.part.validations.maxLength;
if (!lengthOk) errors.push(...);
```

Verified messages with `${minLength}` and `${maxLength}` placeholders:

| culture | message |
|---|---|
| fa | طول رشته وارد شده باید در بازه ${minLength} و ${maxLength} باشد |
| en | the length of string should be in range of ${minLength} and ${maxLength}. |

Two rules.

- `minLength` and `maxLength` are independent. You can set just one.
- The error message is the same whether `minLength`, `maxLength`, or both fail.

### `range`

Fires when a numeric value is outside the configured `min` / `max`.

Verified test:

```javascript
if (!isArray) {
  let rangeOk = true;
  if (this.part.validations.min) rangeOk = value >= this.part.validations.min;
  if (rangeOk && this.part.validations.max) rangeOk = value <= this.part.validations.max;
  if (!rangeOk) errors.push(...);
}
```

Verified messages with `${min}` and `${max}` placeholders:

| culture | message |
|---|---|
| fa | عدد وارد شده باید در بازه ${min} و ${max} باشد |
| en | the entered number should be in range of ${min} and ${max}. |

Note that range validation does **not** check that the value is numeric first — that is the job of the `type` rule. If you set both `dataType: "int"` and `range: {min: 0, max: 100}`, both rules apply but in independent passes.

### `size`

Fires when the **total** size of file uploads exceeds the configured `size` limit.

Verified test:

```javascript
if (this.part.validations.size && isArray) {
  let totalSize = 0;
  value.forEach(f => totalSize += f.size);
  if (this.part.validations.size < totalSize) errors.push(...);
}
```

This rule only fires for array values (i.e., file uploads where each entry has a `size` property).

The verified `formatBytes(...)` helper is used to render the human-readable size in the message.

### `mime`

Fires when any file's MIME type is not in the configured allow-list.

Verified test (paraphrased — the verified body is intricate):

```javascript
if (this.part.validations.mimes && isArray) {
  let allTypesAllowed = true;
  const allowed = this.part.validations.mimes; // [{mime, minSize, maxSize}, ...]
  value.forEach(file => {
    const matching = allowed.filter(a => a.mime === file.type);
    if (matching.length === 0) allTypesAllowed = false;
  });
  if (!allTypesAllowed) errors.push(...);
}
```

Verified messages with `${mimesArray}` placeholder:

| culture | message |
|---|---|
| fa | نوع فایل در بین انواع فایل مجاز (${mimesArray}) نیست |
| en | the file mime is not in valid mimes (${mimesArray}) |

The `mimesArray` placeholder receives a comma-separated list of allowed MIME types, useful for letting the user know exactly what to upload.

### `mime-size`

Fires when a file's size is outside its MIME-specific bounds.

Verified test (paraphrased):

```javascript
if (this.part.validations.mimes && isArray) {
  let allSizesOk = true;
  value.forEach(file => {
    const matching = this.part.validations.mimes.filter(a => a.mime === file.type);
    if (matching.length > 0) {
      const limit = matching[0];
      if (!(limit.minSize <= file.size && file.size <= limit.maxSize)) {
        allSizesOk = false;
      }
    }
  });
  if (!allSizesOk) errors.push(...);
}
```

Verified messages with `${mimeSizeArray}` placeholder:

| culture | message |
|---|---|
| fa | سایز فایل در بین سایزهای فایل مجاز (${mimeSizeArray}) نیست |
| en | the file size are not in valid mime size array (${mimeSizeArray}) |

This is a more nuanced version of `size` — it lets you say "PDFs up to 10MB but images only up to 2MB" by configuring different bounds per MIME type.

For more on file-side validation, see [`35-file-upload-subsystem.md`](./35-file-upload-subsystem.md).

### `sub-schema`

Fires when a nested sub-schema (attached to a selected lookup value) fails its own validation.

Verified test:

```javascript
if (hasFailingSubSchema) {
  errors.push(await validationHandler.getErrorElement("sub-schema", {}));
}
```

This rule is unique in two ways:

- it fires before any other rule check,
- and it has no configurable parameters — sub-schema validation either passes or fails.

The actual nested validation runs inside the sub-schema's own `ValidateValue` call. The parent part only learns that something failed and reports a single sub-schema error. To find out *what* failed, look at the sub-schema's own validation output.

For sub-schema activation, see [`36-schema-lookup-autocomplete-reference.md`](./36-schema-lookup-autocomplete-reference.md) → "Sub-schema linkage."

---

## The skip-on-empty rule

Eight of the nine rules (`regex`, `type`, `length`, `range`, `size`, `mime`, `mime-size`, plus the implicit "data is well-formed" check) skip when `hasValue` is false. Only `required` fires on empty input.

This is intentional. It means:

- a non-required field with `regex: "^\\d+$"` accepts both `42` and an empty string,
- but a required field with the same regex rejects an empty string with `required` and rejects non-numeric input with `regex`.

If your form needs "required AND must match a pattern," set both `required: true` and `regex: "..."`. The error array can contain both errors.

If your form needs "optional but if present must match a pattern," set just `regex` and leave `required` false. Empty input is silently allowed.

---

## The 16-culture localization

The verified `ValidationHandler` constructor maps culture integers to language codes:

```javascript
this.culture = {
  1: "fa",  2: "en",  3: "ar",  4: "fr",  5: "de",
  6: "es",  7: "ru",  8: "zh",  9: "tr",  10: "ka",
  11: "hy", 12: "az", 13: "id", 14: "th", 15: "ur",
  16: "hi"
}[code] || "fa";
```

So 16 cultures are supported, with `fa` (Persian) as the default fallback when the code is unrecognized.

The bundled message catalog only ships **`fa` and `en` translations** for each rule. For other cultures, the runtime falls back to `en` automatically:

```javascript
return n[t][this.culture] ? n[t][this.culture] : n[t].en;
```

So selecting culture 7 (Russian) produces English error messages unless you supply Russian overrides through the `messagesApi` or `validationErrors` configuration.

---

## Custom messages via `messagesApi`

The verified config supports two ways to override bundled messages.

### Inline `validationErrors`

Pass a `validationErrors` object in the schema's options:

```javascript
{
  validationErrors: {
    required: {
      fa: "این فیلد الزامی است",
      en: "This field cannot be empty"
    }
  }
}
```

This replaces the bundled message for that rule and culture.

### Server-side `messagesApi`

Provide a URL endpoint:

```javascript
{
  messagesApi: "https://example.com/i18n/validation"
}
```

The verified runtime sends `POST ${messagesApi}/${culture}` with the local override config as JSON, expecting the server to return a complete message catalog.

Use cases:

- centralizing message text across multiple deployments,
- letting non-developers edit messages through a CMS,
- providing seasonal or campaign-specific tone,
- supporting cultures beyond `fa`/`en` without hard-coding.

The server is expected to return the same shape: `{ <rule>: { <culture>: <message> } }`.

---

## Placeholder substitution

The verified `replacePlaceholders` body is:

```javascript
replacePlaceholders(template, params) {
  return template.replace(/\$\{([^}]+)\}/g, (match, name) =>
    params[name] !== undefined ? params[name] : match
  );
}
```

So any `${name}` in a message is replaced with the corresponding key on the `params` object. Unknown placeholders are left as the literal `${name}` string.

The verified placeholders for each rule:

| rule | placeholders |
|---|---|
| `required` | (none) |
| `regex` | (none) |
| `type` | `${dataType}` |
| `length` | `${minLength}`, `${maxLength}` |
| `range` | `${min}`, `${max}` |
| `size` | `${size}` (formatted via `formatBytes`) |
| `mime` | `${mimesArray}` (comma-joined list) |
| `mime-size` | `${mimeSizeArray}` (formatted list of "mime: size" pairs) |
| `sub-schema` | (none) |

If you customize messages, use these placeholders so your localized text remains accurate.

---

## Visual feedback — `data-bc-invalid` and `data-bc-validation-part`

The verified DOM contract for showing errors is:

### `data-bc-invalid` on the part container

When a part fails validation, the runtime adds the `data-bc-invalid` attribute to the part container. Verified call:

```javascript
this.element.setAttribute("data-bc-invalid", "");
```

The attribute is removed when validation passes.

### `data-bc-validation-part` for the error list

Each part renders a `<ul data-bc-validation-part>` (initially `display: none`) that becomes visible only when the parent has `data-bc-invalid`.

Verified CSS:

```css
[data-bc-part] [data-bc-validation-part] {
  display: none;
}

[data-bc-part][data-bc-invalid] [data-bc-validation-part] {
  display: block;
  list-style: none;
  margin: 5px 0;
  color: #B40020;
  font-size: 14px;
}

[data-bc-part][data-bc-invalid] [data-bc-validation-part] li {
  color: #B40020;
  font-size: 14px;
}

[data-bc-schema-direction="rtl"] [data-bc-part][data-bc-invalid] [data-bc-validation-part] {
  padding-right: 10px;
}

[data-bc-schema-direction="ltr"] [data-bc-part][data-bc-invalid] [data-bc-validation-part] {
  padding-left: 10px;
}
```

So validation errors render as a red unordered list directly below the failing part, in the schema's configured RTL or LTR direction.

### Field-level error styling

The verified bundle also adds a red border and a subtle box-shadow to invalid input fields:

```css
[data-bc-answer-container] [data-bc-invalid] input[type="text"] {
  border: 1px solid #B40020;
  box-shadow: 0px 0px 4px rgba(180, 0, 32, 0.25);
}
```

So failed fields visually flash with the same `#B40020` red as their error messages.

---

## Source-level publication via `errorResultSourceId`

For programmatic access to validation results, the verified bundle reads the `errorResultSourceId` attribute on the schema element:

```javascript
this.errorResultSourceIdToken = this.getAttributeToken("errorResultSourceId");
```

When validation completes, the schema publishes an aggregate error structure as a source with that name:

```javascript
const sourceId = await this.errorResultSourceIdToken?.getValueAsync();
this.context.setAsSource(sourceId, errorList);
```

So:

```html
<basis core="schema"
       run="atclient"
       schemaId="123"
       errorResultSourceId="errors.contact-form">
</basis>

<basis core="callback"
       method="onValidationResult"
       triggers="errors.contact-form">
</basis>
```

Whenever validation fires, `onValidationResult` receives the latest error array. Useful for:

- tracking validation events for analytics,
- showing aggregate error counts elsewhere on the page,
- enabling/disabling submit buttons based on validity,
- routing focus to the first failing field.

For the broader source-propagation model, see [`32-source-propagation-and-triggers.md`](./32-source-propagation-and-triggers.md).

---

## The validation order

The verified `ValidateValue` body walks rules in this fixed order:

```
1. sub-schema    (if sub-schema failed earlier)
2. required      (if value empty)
3. (skip rest if value still empty)
4. type          (int or float regex)
5. regex         (custom regex)
6. length        (minLength / maxLength)
7. range         (min / max)
8. size          (file total size)
9. mime          (file types)
10. mime-size    (per-mime size limits)
```

Each rule that fails contributes a separate entry to the error array. The schema does not stop on first failure — it accumulates all applicable errors and shows them together.

This means a single submission can produce up to 10 errors per part (sub-schema + 9 rules), all rendered as a list.

---

## Worked example — a contact form

```html
<basis core="schema"
       run="atclient"
       schemaId="contact-form"
       errorResultSourceId="errors.contact">
</basis>

<basis core="callback"
       method="updateSubmitButton"
       triggers="errors.contact">
</basis>

<button id="submit" disabled>Submit</button>

<script>
  function updateSubmitButton(source) {
    const errors = source.rows;
    document.getElementById("submit").disabled = errors.length > 0;
  }
</script>
```

With a part configuration like:

```json
{
  "parts": [
    {
      "propId": "email",
      "viewType": "text",
      "validations": {
        "required":  true,
        "regex":     "^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$",
        "minLength": 5,
        "maxLength": 100
      }
    },
    {
      "propId": "age",
      "viewType": "text",
      "validations": {
        "dataType": "int",
        "min":       0,
        "max":       150
      }
    }
  ]
}
```

What happens at submit time:

1. The schema iterates each part and calls `ValidateValue(value)`.
2. For email: required → regex → length, in that order. Each that fails contributes one error.
3. For age: type → range. (Note: not required, so empty age is fine.)
4. All errors collected into a single array.
5. The array is published as `errors.contact`.
6. The `updateSubmitButton` callback enables or disables the button.
7. Each failing part also gets `data-bc-invalid` and renders its `data-bc-validation-part` list.

For the schema component lifecycle that orchestrates this, see [`13-schema-component.md`](./13-schema-component.md).

---

## Verified pitfalls and implementation nuances

### 1. All rules except `required` skip empty values

A field with `regex` configured but `required: false` will accept empty input without error. To require both presence and pattern, set both `required: true` and `regex: "..."`.

### 2. Regex patterns must be JSON-escaped twice

JavaScript regex `\d` becomes JSON string `"\\d"`. If you write `"\d"` in JSON, the parser strips the backslash and you get `"d"`, which is a different regex. Test your patterns at the runtime — log the resulting `new RegExp(...)` to verify.

### 3. `type: "float"` is the default for any non-`int` value

The verified condition is `dataType === "int" ? intRegex : floatRegex`. So `dataType: "decimal"`, `dataType: "number"`, or any typo all use the float regex. There is no error for unrecognized `dataType` values.

### 4. Scientific notation fails `type` validation

`1e5` is technically a valid number in JavaScript but does not match `^[+-]?\d+(\.\d+)?$`. If your form expects scientific notation, write your own `regex` rule and skip `type`.

### 5. `range` does not check that the value is numeric

If a value of `"abc"` reaches the `range` rule with `min: 0, max: 100`, the comparison `"abc" >= 0` is false (string comparison), so `range` fires. If `type: "int"` is also configured, you also get a `type` error. Two errors for the same root cause.

### 6. Bundled translations are only `fa` and `en`

For other cultures, the runtime silently falls back to `en`. If you want Russian or Chinese messages, supply them through `validationErrors` config or `messagesApi`.

### 7. The fallback chain is per-rule, not per-language

If you provide custom messages for `required` only, other rules still use the bundled defaults. There is no "if you customize anything, you must customize everything" rule.

### 8. Sub-schema errors are flagged but not detailed

The parent part's error array contains a single `sub-schema` entry when nested validation fails. To find which sub-schema field failed, navigate to the sub-schema's own error output. There is no aggregation across parent and child.

### 9. `errorResultSourceId` publishes on every validation pass

Even when validation passes (empty error array), the source is updated. Subscribers should test the array length, not assume non-empty.

### 10. The `data-bc-invalid` attribute is set per-part, not per-field

A part with multiple inputs (e.g., a date range with start and end) gets one `data-bc-invalid` attribute on its container. The visual feedback is whole-part, not per-field. If you need finer granularity, design the schema with separate parts.

---

## Debugging guide

### 1. Confirm `validations` is on the part config

If a rule does not fire, check the JSON: `validations: { required: true, ... }` must be on the part. A misspelled key (e.g., `validation` singular) is silently ignored.

### 2. Confirm the value reaches `ValidateValue`

Add a `console.log("validating", value)` at the top of the rule. If nothing logs, the validate step is not running. The schema's submit pipeline must call `ValidateValue` before `getAddedAsync` etc.

### 3. Confirm the regex actually works

Run your regex separately:

```javascript
console.log(new RegExp(yourPattern).test(yourValue));
```

If false, the pattern is the problem, not the runtime.

### 4. Confirm the culture mapping

Log `validationHandler.culture` after init. If you set `culture: 5` expecting German but see "fa", the constructor mapping is what determines the lookup key.

### 5. Confirm message customization is reaching the runtime

Log `await validationHandler.fetchPromiseAsync()` to see the active message catalog. If your custom message is missing, the `messagesApi` may not be returning the expected shape.

### 6. Confirm the error list renders in DOM

Search for `data-bc-validation-part` in DevTools. If it is `display: none`, the parent does not have `data-bc-invalid`. If it has the attribute but no `<li>` inside, the error array was empty or the rendering missed.

### 7. Confirm `errorResultSourceId` propagation

In DevTools console:

```javascript
context.tryToGetSource("errors.contact-form")
```

If null, the schema has not published yet. If non-null but empty, validation passed.

---

## When to use validation

Use the bundled validation rules when:

- the form is a schema and the rules already cover your needs (8 of 9 are common cases),
- you need RTL-aware visual feedback for free,
- you want validation results published as a source for cross-component coordination.

Avoid them when:

- you need custom rules not expressible by the bundled set (use part-level `OnRendering` hooks; see [`27-component-lifecycle-hooks.md`](./27-component-lifecycle-hooks.md)),
- you need cross-field rules (e.g., "endDate must be after startDate") — those have to be expressed in code,
- you need debounced or async validation — the bundled rules are synchronous and run only at submit time.

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, validation is **a per-part rule walk over nine bundled rules** — `sub-schema`, `required`, `type`, `regex`, `length`, `range`, `size`, `mime`, `mime-size` — where every rule except `required` skips empty values, where each failure produces a localized error element with placeholder substitution, and where the schema aggregates all errors into a `data-bc-invalid` attribute on the failing part plus an optional source publication via `errorResultSourceId`.

Internalizing that single picture explains every authoring choice and every debugging step in the rest of the chapter.

---

## Suggested progression

After this chapter, the most useful next readings are:

- [`02-06-schema.md`](./02-06-schema.md) for the broader schema part configuration model
- [`13-schema-component.md`](./13-schema-component.md) for the schema component lifecycle that triggers validation
- [`35-file-upload-subsystem.md`](./35-file-upload-subsystem.md) for how `mime`, `mime-size`, and `size` rules apply to uploads
- [`36-schema-lookup-autocomplete-reference.md`](./36-schema-lookup-autocomplete-reference.md) for sub-schema linkage that triggers `sub-schema` validation
- `38-schema-helper-uis.md` (next, final chapter) for the helper UIs that surface validation alongside form fields

---

## Summary

Schema validation in BasisCore Client v2.39.6 is implemented as:

- a `ValidationHandler` class managing the i18n catalog with 16 culture mappings (only `fa` and `en` ship with the bundle),
- a per-part `ValidateValue` method that walks nine verified rules in deterministic order,
- a skip-on-empty pattern where only `required` fires on missing input,
- placeholder substitution via `${name}` syntax with rule-specific parameters,
- two override mechanisms: `validationErrors` config (inline) and `messagesApi` URL (server-side),
- visual feedback through `data-bc-invalid` on the part container plus a `data-bc-validation-part` list,
- source-level publication via `errorResultSourceId` for programmatic access to results,
- and a non-stopping aggregation that surfaces multiple errors per part in a single submit.

Treating those eight facts as the working model is the version-accurate way to design, deploy, and debug any validation-driven form on a BasisCore page.
