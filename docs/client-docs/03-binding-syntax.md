# §3 — Binding Syntax

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §3 Binding Syntax (three kinds)](./BasisCore-Complete-Reference-v2.39.6.md#3-binding-syntax-three-kinds)

This chapter explains **how BasisCore Client v2.39.6 parses bindings, where each syntax is valid, how source references are resolved, how fallback values work, what the token conversion APIs really do, and what advanced users should know before customizing the binding system**.

Binding is one of the most important foundations in BasisCore.
Almost every command depends on it.
When you write a `<face>`, a `url`, a `filter`, a `body`, a `bc-value`, or a template fragment that reacts to sources, you are using the binding system.

The runtime does **not** treat all bindings as one generic text replacement feature.
The shipped v2.39.6 client clearly separates **three different syntaxes**, and each one has a different parsing path and a different mental model.

If you understand this chapter well, many other chapters become easier immediately:

- [`02-01-print.md`](./02-01-print.md)
- [`02-02-list.md`](./02-02-list.md)
- [`02-03-view.md`](./02-03-view.md)
- [`02-04-tree.md`](./02-04-tree.md)
- [`02-06-schema.md`](./02-06-schema.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-13-call.md`](./02-13-call.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`09-context-source-api.md`](./09-context-source-api.md)

---

## The three binding syntaxes at a glance

The default `host.settings` in the inspected v2.39.6 source define these three patterns:

| setting key | default pattern | primary use |
|---|---|---|
| `default.binding.face-regex` | `@fieldName@` | `<face>` content templates |
| `default.binding.regex` | `[##expression##]` | attributes and general string bindings |
| `default.binding.codeblock-regex` | `{{javascript}}` | inline JavaScript blocks |

A practical summary:

- `@...@` is the **template-face syntax**.
- `[##...##]` is the **general source-binding syntax**.
- `{{...}}` is the **inline code syntax**.

These are related, but they are not interchangeable.
You should choose them based on **where the content lives** and **how dynamic the logic needs to be**.

---

## A useful mental model

Before going into details, keep this model in mind:

> BasisCore binding is not simple text replacement.
> It is a token system that converts strings into executable objects, then resolves them against the current BasisCore context and its sources.

That matters because the runtime does things such as:

- parse a string into multiple token parts,
- wait for missing sources in some cases,
- return scalars for single-row members,
- return arrays for multi-row members,
- run code blocks as JavaScript,
- and interpret fallback values inside a single expression.

So when you see this:

```html
<div>[##cms.query.id|(0)##]</div>
```

BasisCore is not merely replacing a substring.
It is building a token object, resolving the source reference, applying fallback behavior, and then returning the final value.

---

## Where each syntax is actually used

### `@...@` — face-template syntax

This is primarily for renderable templates such as:

- `print`
- `list`
- `view`
- `tree`
- some schema-rendered templates that internally use the same content-template pipeline

Typical example:

```html
<basis core="print" datamembername="db.products" run="atclient">
  <face>
    <div class="product-card">
      <h3>@name@</h3>
      <div>Code: @code@</div>
      <div>Price: @price@</div>
    </div>
  </face>
</basis>
```

Here the template is evaluated **per row**.
Each `@...@` expression is executed against the current rendered row.

### `[##...##]` — general binding syntax

This is the broadest and most common syntax.
It is used in:

- attributes such as `url`, `body`, `filter`, `method`, `displayMode`, `if`, and many others,
- plain text nodes that pass through the standard text/attribute token path,
- `bc-*` HTML attributes,
- and many component configuration values.

Typical example:

```html
<basis core="api"
       name="api.product"
       run="atclient"
       url="/api/products/[##cms.query.id##]"
       method="GET">
</basis>
```

### `{{...}}` — inline code block syntax

This is for JavaScript logic that is more flexible than a simple source/member reference.
It is especially useful when:

- you need conditional logic,
- you need to call `$bc.tryToGetSource(...)` or `$bc.waitToGetSourceAsync(...)`,
- you need formatting logic that is awkward in plain token syntax,
- or you want small inline behavior without creating a full custom component.

Example:

```html
<div>{{
  const source = $bc.tryToGetSource('api.product');
  return source?.rows?.length > 0 ? 'Loaded' : 'Not loaded';
}}</div>
```

---

## 1) Face-template syntax: `@expression@`

### What it is

Face-template syntax is the syntax used inside renderable content templates.
Internally, the client source uses `ContentTemplate` and `ExpressionTemplate` for this path.
Each face template is parsed into string segments and expression segments.

The expression itself is compiled with `new Function(...)` and is evaluated against the **current data row**.

That is why `@name@` works inside a `<face>` without having to write a source name.
The row fields are mapped directly into the generated function scope.

### Simple examples

```html
<face>
  <div>@name@</div>
</face>
```

```html
<face>
  <div>@firstName@ @lastName@</div>
</face>
```

```html
<face>
  <div>@price.toLocaleString()@</div>
</face>
```

### Important behavior verified in the source

The shipped implementation builds the expression function roughly like this:

- every property of the current row becomes a local constant,
- reserved keys may also be injected,
- the expression is returned directly,
- `ReferenceError` becomes an empty string,
- other errors are thrown.

That leads to several real-world consequences.

#### A. It is row-oriented, not source-oriented

Inside a face, write this:

```html
@name@
```

not this:

```html
[##db.products.name##]
```

The first is the natural face syntax.
The second may still be useful in some hybrid situations, but it is not the main design pattern.

#### B. Missing row fields usually render as empty output

Because `ReferenceError` is caught and converted to `""`, this usually behaves gracefully:

```html
<face>
  <div>@unknownField@</div>
</face>
```

You typically get an empty string rather than a hard crash.

#### C. Keep face expressions compact

The face regex is designed for compact `@...@` expressions.
In practice, simple field references and short property chains are the safest style.
For more complex logic, prefer `{{...}}`.

### Layout placeholders such as `@child`

Renderable components also use `@child` inside layout processing.
That placeholder is special and should be treated as a structural placeholder, not as an ordinary row field.

Example:

```html
<layout>
  <section class="products-layout">
    <header>Products</header>
    <main>@child</main>
  </section>
</layout>
```

This is not saying “read a field named `child` from the row.”
It is saying “insert the rendered child content here.”

This distinction matters when you write advanced print/list/view/tree layouts.

---

## 2) General binding syntax: `[##expression##]`

### What it is

This is the most common and most flexible binding syntax in BasisCore.
Internally, strings are converted into token objects through methods like:

```js
"...".ToStringToken(context)
"...".ToIntegerToken(context)
"...".ToBooleanToken(context)
"...".ToObjectToken(context)
```

The parser scans a string and splits it into a sequence of:

- plain literal values,
- source/object tokens from `[##...##]`,
- and code-block tokens from `{{...}}`.

If there is only one token, that token is returned directly.
If there are multiple pieces, BasisCore wraps them into a composite array token that concatenates results.

### Basic examples

#### Attribute binding

```html
<basis core="api"
       name="api.orders"
       run="atclient"
       url="/api/orders/[##cms.query.orderId##]"
       method="GET">
</basis>
```

#### Text binding

```html
<div>Selected ID: [##cms.query.id##]</div>
```

#### Mixed literal + token

```html
<div>User: [##app.user.name##]</div>
```

### Source member syntax

The core reference is this:

```text
sourceName.memberName           -> whole member / source-level availability check behavior
sourceName.memberName.column    -> scalar if 1 row, array if >1 rows
```

In real work, the most useful form is:

```text
sourceName.memberName.column
```

Examples:

```html
<div>[##user.profile.email##]</div>
<div>[##user.profile.fullName##]</div>
<div>[##cms.query.id##]</div>
```

### Single-row versus multi-row behavior

This is one of the most important implementation details in the source.
When a token resolves `source.member.column`, the extractor behaves like this:

- if `source.rows.length == 1`, BasisCore returns a **single scalar value**;
- if `source.rows.length > 1`, BasisCore returns an **array** built from all rows.

Example:

```html
<div>[##db.product.name##]</div>
```

If `db.product` has one row, the result is something like:

```text
Laptop Pro
```

If `db.product` has many rows, the result becomes something like:

```js
["Laptop Pro", "Monitor 27", "Keyboard"]
```

That is extremely useful, but it also causes confusion if you forget it.

### Why this matters in practice

A token that you expect to be a simple string may suddenly stringify as a comma-separated array or an object-like result in the DOM if the source shape changes.

So in production work:

- use single-row sources when you want a scalar output,
- use renderable commands when you want list rendering,
- and be careful about directly printing multi-row token results.

---

## Fallback values with `|`

The shipped client source supports a very useful fallback chain syntax that deserves explicit documentation.
It is visible both in the token implementation and in the uploaded examples.

### Example 1 — simple fallback literal

```html
<div>[##cms.query.id|(0)##]</div>
```

Meaning:

- try `cms.query.id`,
- if no useful value is available, use `0`.

### Example 2 — fallback text

```html
<div>[##app.user.name|(no user)##]</div>
```

### Example 3 — intentionally empty fallback

```html
<div>[##rep.current.name|('')##]</div>
```

### Example 4 — time display with safe defaults

```html
<div>
  Time: [##data.time.hh|(00)##]:[##data.time.mm|(00)##]:[##data.time.ss|(00)##]
</div>
```

### How it works internally

The object token splits its content by `|`.
Each part becomes either:

- a source token, or
- a literal default value when wrapped in parentheses.

So this:

```text
cms.query.id|(0)
```

is interpreted as:

1. source-based value: `cms.query.id`
2. fallback literal: `0`

The runtime walks through the parts from left to right and returns the first meaningful value it can resolve.

### Production recommendation

Use fallback syntax generously in UI-facing bindings.
It makes templates much more stable and removes a large number of awkward empty-state bugs.

---

## Binding without a column: advanced note

The source implementation shows that when a token points to a source/member without a final column, the runtime does **not** behave like a normal field extractor.
It moves into source-presence / state-oriented behavior.

This is an advanced internal capability and is less common in normal document examples.
For most application work, prefer the explicit and readable form:

```text
source.member.column
```

rather than relying on source-only or member-only shorthand behavior.

That makes your templates more predictable and easier for teams to maintain.

---

## 3) Inline code blocks: `{{ javascript }}`

### What they are

Code blocks are compiled into an `AsyncFunction`.
That is a very important verified implementation detail.

In the shipped v2.39.6 source, the runtime creates a function with this signature:

```js
AsyncFunction("$bc", "$data", "...")
```

So code blocks are not pseudo-templates.
They are **real JavaScript executed by the client runtime**.

### What you get inside a code block

You can use:

- `$bc` — the BasisCore context/runtime object,
- `$data` — current row data in row-aware template execution paths.

Example:

```html
<face>
  <div>
    {{
      return $data.price > 0
        ? $data.price.toLocaleString()
        : 'Free';
    }}
  </div>
</face>
```

### Using BasisCore source access inside a code block

```html
<div>
  {{
    const profile = $bc.tryToGetSource('app.user');
    return profile?.rows?.[0]?.name ?? 'Guest';
  }}
</div>
```

Or, if you truly want to wait:

```html
<div>
  {{
    const source = await $bc.waitToGetSourceAsync('api.product');
    return source?.rows?.[0]?.name ?? 'Unknown';
  }}
</div>
```

### An important nuance: `$data` is not always available

This point is easy to miss.

When code blocks are used inside **row-aware content templates** such as `<face>` parsing, they are executed with row data.
In that case, `$data` is useful.

When code blocks are used through the **general string token pipeline**, they may be evaluated without row data.
In that case, `$data` may be `undefined`.

So:

- inside `<face>` templates, `$data` is a reasonable tool,
- inside generic attribute/text bindings, do not assume `$data` exists.

That distinction comes directly from the shipped source implementation.

### Error behavior

The code block wrapper catches errors, logs them with `console.error(...)`, and returns the error object or an empty fallback depending on the path.

This means code blocks are powerful, but you should still keep them:

- small,
- readable,
- side-effect-light,
- and easy to test manually.

### Recommendation

Use `{{...}}` for:

- formatting logic,
- short conditional logic,
- asynchronous lookup when you really need it,
- and one-off computed values.

Do **not** use it as a replacement for good source design or proper reusable components.

---

## Token conversion APIs

The runtime extends both `String.prototype` and `Element.prototype` with helper methods.
This is how most built-in commands convert raw HTML attributes and text into executable bindings.

### String-side APIs

```js
"url is [##api.data.url##]".ToStringToken(context)
"[##cms.query.id##]".ToIntegerToken(context)
"[##config.enabled##]".ToBooleanToken(context)
"{...}".ToObjectToken(context)
```

### Element-side APIs

```js
el.GetStringToken(attrName, context)
el.GetIntegerToken(attrName, context)
el.GetBooleanToken(attrName, context)
el.GetObjectToken(attrName, context)
el.GetTemplateToken(context)
el.GetXMLTemplateToken(context)
el.getTemplate()
el.isBasisCore()
el.isBasisTag()
el.isIgnoreTag()
```

These are not “public business APIs” in the same sense as `$bc.util`, but they are important internal primitives and they explain a lot of BasisCore behavior.

---

## What the Element helpers actually do

### `GetStringToken`, `GetIntegerToken`, `GetBooleanToken`, `GetObjectToken`

These methods:

1. read the attribute value,
2. convert it into the corresponding token type,
3. return a token object that can later be evaluated.

For example, this attribute:

```html
<div data-id="[##cms.query.id|(0)##]"></div>
```

can be processed through something conceptually equivalent to:

```js
el.GetIntegerToken('data-id', context)
```

### `GetTemplateToken(context)`

This reads the element’s template content and converts it to a string token.
The implementation supports two cases:

- `innerHTML` directly,
- or a single child `<script type="text/template">...</script>` block.

That means these two patterns are effectively supported:

```html
<face>
  <div>@name@</div>
</face>
```

and:

```html
<face>
  <script type="text/template">
    <div>@name@</div>
  </script>
</face>
```

### `GetXMLTemplateToken(context)`

This is similar, but returns the XML-style wrapper form that some renderable workflows use internally.
It is mainly important to understand **why layouts and else-layouts behave as they do**.

### `isBasisCore()`

Returns `true` when the element is a `<basis>` tag with `run="atclient"`.

### `isBasisTag()`

Returns `true` when the element has a `bc-triggers` attribute.
This is how normal HTML elements become BasisCore-aware interactive elements.

### `isIgnoreTag()`

Returns `true` when the element has `bc-ignore`.
That lets the runtime skip it.

---

## String-side type conversion behavior

The token type you choose matters.

### `ToStringToken(...)`

Use this for normal display text and attribute strings.
It is the most common path.

### `ToIntegerToken(...)`

This attempts numeric conversion.
If a value cannot be parsed well, you should not assume strict validation.
Use it when the target is genuinely numeric.

### `ToBooleanToken(...)`

This interprets `true` / `false` style values and is appropriate for flags such as:

- `if`
- boolean-style settings
- display flags
- feature toggles

### `ToObjectToken(...)`

This is the most general and is useful when a token may resolve to richer non-string content or when a component expects object-like behavior.

---

## How the parser walks through a string

The shipped `TokenUtil.ToToken(...)` implementation reveals the actual parsing approach.

In simplified terms, it does this repeatedly:

1. look for a `[##...##]` match,
2. if none is found, look for a `{{...}}` match,
3. push plain text before the match as a literal token,
4. push the matched binding as an object token or code-block token,
5. continue until the full string is consumed.

This means a single attribute can legally mix several pieces:

```html
<div title="User [##app.user.id##] — {{ return new Date().getFullYear(); }}"></div>
```

That is more powerful than many developers initially realize.

---

## Customizing binding regex patterns

The uploaded client source and examples show that binding patterns can be overridden through `host.settings`.
For example, examples in the project demonstrate alternative binding regex values.

Conceptually:

```html
<script>
  const host = {
    settings: {
      "default.binding.regex": /\{([^\}]*)\}/
    }
  };
</script>
```

or string-based pattern overrides in group-scoped options.

### Why this exists

This gives advanced projects flexibility when:

- another templating system already uses `[##...##]`,
- a legacy codebase has different placeholder conventions,
- or a deeply customized BasisCore environment wants a different syntax.

### Why you should be careful

Changing binding syntax is powerful but risky.
It affects readability, examples, onboarding, and shared team conventions.

Production recommendation:

> keep the default syntax unless you have a very strong architectural reason to change it.

Otherwise, your code becomes harder to compare with official or community examples.

---

## Practical examples

## Example 1 — simple query binding

```html
<div>Product ID: [##cms.query.id|(0)##]</div>
```

Why this is good:

- readable,
- safe if the query string is missing,
- does not require a custom component.

## Example 2 — building an API URL

```html
<basis core="api"
       name="api.product"
       run="atclient"
       url="/api/product/[##cms.query.id|(0)##]"
       method="GET">
</basis>
```

This is one of the most common real uses of `[##...##]`.

## Example 3 — readable print face

```html
<basis core="print" datamembername="db.product" run="atclient">
  <face>
    <article>
      <h2>@name@</h2>
      <div>SKU: @code@</div>
      <div>Price: @price.toLocaleString()@</div>
    </article>
  </face>
</basis>
```

This is the natural use of face syntax.

## Example 4 — conditional inline logic in a face

```html
<basis core="print" datamembername="db.product" run="atclient">
  <face>
    <div>
      {{
        return $data.stock > 0 ? 'In stock' : 'Out of stock';
      }}
    </div>
  </face>
</basis>
```

## Example 5 — safe composite output

```html
<div>
  Welcome, [##app.user.firstName|(Guest)##] [##app.user.lastName|()##]
</div>
```

---

## Common mistakes and how to avoid them

### Mistake 1 — using source-style syntax where face syntax is clearer

Less ideal inside a face:

```html
<face>
  <div>[##db.products.name##]</div>
</face>
```

Better:

```html
<face>
  <div>@name@</div>
</face>
```

### Mistake 2 — forgetting that multi-row values become arrays

```html
<div>[##db.products.name##]</div>
```

This may not produce a clean user-facing string if the source has multiple rows.
Use `print`, `list`, `view`, or `tree` when the data is really a collection.

### Mistake 3 — assuming `$data` always exists in `{{...}}`

It is reliable in row-aware template execution.
It is not universally guaranteed in generic string-token execution.

### Mistake 4 — overusing inline JavaScript

If a binding becomes long, hard to read, or full of side effects, move the logic into:

- source preparation,
- a dedicated command flow,
- or a custom component.

### Mistake 5 — omitting fallbacks in UI-facing text

This:

```html
<div>[##app.user.name##]</div>
```

may render awkwardly when data is delayed or missing.
Often this is better:

```html
<div>[##app.user.name|(Guest)##]</div>
```

---

## Debugging guidance

When a binding does not behave as expected, check these things first:

### 1. Is the syntax correct for the location?

- inside `<face>` -> prefer `@...@`
- inside attributes -> prefer `[##...##]`
- for inline logic -> use `{{...}}`

### 2. Does the source exist yet?

Many apparent binding bugs are actually source timing issues.
Check the relevant source in the browser and confirm that it has been published.

### 3. Is the source shape what you think it is?

A single-row source and a multi-row source do not resolve the same way.

### 4. Are you missing a fallback?

Fallbacks solve many rendering edge cases cleanly.

### 5. Is your code block depending on `$data` in a context where no row is present?

That is a very common source of confusion in mixed template scenarios.

### 6. Did you customize the binding regex earlier?

If a project changed `default.binding.regex` or related settings, normal examples may no longer match the current environment.

---

## Design recommendations for production projects

For medium-to-large projects, these conventions work well:

### Prefer `@...@` inside render faces

This keeps templates readable and makes intent obvious.

### Prefer `[##...##]` for configuration and attribute values

This is where it fits naturally.

### Use `{{...}}` sparingly and deliberately

Treat code blocks as a precision tool, not your default templating style.

### Add fallbacks for user-facing strings

This makes screens more resilient and avoids ugly blank UI states.

### Keep source design predictable

Binding becomes much easier when:

- single-item sources are truly single-item,
- collection sources are rendered through renderable commands,
- and naming conventions are stable.

---

## Final takeaway

The verified v2.39.6 client implementation shows that BasisCore binding is a **layered token system**, not a single text replacement rule.

Use these three syntaxes intentionally:

- `@...@` for row-based face templates,
- `[##...##]` for general source and attribute binding,
- `{{...}}` for controlled inline JavaScript.

And remember the two most practical advanced rules from the actual source:

1. `source.member.column` returns a scalar for one row and an array for multiple rows.
2. fallback syntax such as `|(default)` is built into the token system and should be used often in real UI work.

If you internalize those rules, your BasisCore templates become much easier to write, debug, and maintain.
