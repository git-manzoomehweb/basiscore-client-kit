# §26 — Token API and Prototype Extensions

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §3 Binding Syntax / Token conversion API](./BasisCore-Complete-Reference-v2.39.6.md#3-binding-syntax-three-kinds)
>
> Related chapters in this documentation pack:
> [`03-binding-syntax.md`](./03-binding-syntax.md),
> [`05-bc-attributes.md`](./05-bc-attributes.md),
> [`09-context-source-api.md`](./09-context-source-api.md),
> [`22-component-classes.md`](./22-component-classes.md)

This chapter explains **what the Token API really is in BasisCore Client v2.39.6, how the runtime extends `String.prototype` and `Element.prototype` to make every string and every element binding-aware, what the underlying token class hierarchy looks like, how the three binding syntaxes (`@field@`, `[##...##]`, `{{ js }}`) are turned into different token shapes, and how to use this surface safely when writing custom commands or advanced authoring patterns**.

The Token API is one of the few BasisCore features that is genuinely a public extension point even though most authors never call it directly. Most attributes you ever write are converted to tokens by these methods on your behalf — which is why understanding the layer pays off when you need to debug how a binding is actually evaluated, or when you write a custom component that takes attributes that should accept binding expressions.

[`03-binding-syntax.md`](./03-binding-syntax.md) introduces the API at a usage level. This chapter goes deeper into the implementation, the class hierarchy, the fallback chain syntax, and the practical rules that follow from how the runtime is actually wired.

---

## Why this chapter matters

If you only consume BasisCore through `<basis core="...">` markup, you may never call `el.GetStringToken(...)` directly. So why does this chapter exist?

Two reasons.

First, the Token API is the **mechanism** by which every binding expression in your markup becomes runnable code. Knowing what it does explains:

- why `[##source.member.col|other.member.col|(0)##]` works as a fallback chain,
- why `{{ js }}` blocks behave differently from `[##...##]` references,
- why `@child@` only works inside templates of certain commands,
- and why some attributes cannot legally accept binding expressions.

Second, when you write a **custom component** through the `component` family (see [`02-21-component.md`](./02-21-component.md)), you will almost certainly read attributes from your own element. The verified, idiomatic way to do that is exactly through these prototype extensions. Skipping them and reading raw `getAttribute(...)` strings means giving up binding evaluation entirely.

So the Token API is both a debugging surface and a custom-component authoring surface.

---

## Verified implementation evidence in v2.39.6

The runtime exposes its prototype extensions in two `Object.defineProperty(...)` blocks visible in the shipped bundle. The verified additions are:

On `String.prototype`:

- `Evaluating`
- `ToObjectToken`
- `ToStringToken`
- `ToIntegerToken`
- `ToBooleanToken`
- `isEqual`

On `Element.prototype`:

- `GetObjectToken`
- `GetStringToken`
- `GetIntegerToken`
- `GetBooleanToken`
- `GetTemplateToken`
- `GetXMLTemplateToken`
- `getTemplate`
- `getXMLTemplate`
- `isBasisCore`
- `isBasisTag`
- `isIgnoreTag`

Each is added with `writable: true, configurable: true`, which is significant — it means the runtime intentionally permits these names to be redefined, although you should not do so in practice.

The token class hierarchy is implemented in a separate webpack module, identified in the bundle through these classes (after demangling):

- a base **`ArrayToken`** (composite of multiple sub-tokens)
- a base **`ObjectToken`** (single source-member reference)
- a small **literal** wrapper (used for hardcoded fallback values)
- a typed family for each conversion target: string, integer, boolean, object
- a **`CodeBlockToken`** (used for `{{ js }}` inline blocks)
- a **`TokenUtil`** namespace that exposes the four `ToToken` static methods

These classes do not appear by name in normal author markup, but they are the runtime objects that every binding expression eventually becomes.

---

## The Token API in one sentence

In BasisCore Client v2.39.6, the Token API is **a small set of prototype methods that turn raw strings and raw elements into evaluatable token objects, where each token knows how to read its sources, fall back through alternative expressions, evaluate inline JavaScript, and finally produce a value of the target type**.

Everything else in this chapter is a consequence of that one sentence.

---

## What gets converted into what

To understand the API surface, it helps to see what each method produces.

| input | method | result |
|---|---|---|
| any string | `ToObjectToken(context)` | a token that returns an object value |
| any string | `ToStringToken(context)` | a token that returns a string value |
| any string | `ToIntegerToken(context)` | a token that returns an integer value |
| any string | `ToBooleanToken(context)` | a token that returns a boolean value |
| any element + attribute name | `GetObjectToken(name, context)` | reads the attribute and converts to ObjectToken |
| any element + attribute name | `GetStringToken(name, context)` | string token from the attribute |
| any element + attribute name | `GetIntegerToken(name, context)` | integer token from the attribute |
| any element + attribute name | `GetBooleanToken(name, context)` | boolean token from the attribute |
| any element + context | `GetTemplateToken(context)` | string token from the element's inner template |
| any element + context | `GetXMLTemplateToken(context)` | string token from the inner template, wrapped for XML safety |

All of the `Get*Token` methods on `Element.prototype` are **just thin wrappers** around the corresponding string-side methods. For example, the verified implementation of `GetStringToken` is approximately:

```javascript
Object.defineProperty(Element.prototype, "GetStringToken", {
  value: function (name, context) {
    var attr = this.getAttribute(name);
    return attr ? attr.ToStringToken(context) : undefined;
  }
});
```

This is important: if the attribute does not exist, the result is `undefined`, not a "null token". Custom commands must handle that case.

---

## The three syntaxes and how they map to tokens

[`03-binding-syntax.md`](./03-binding-syntax.md) covers the three binding syntaxes from an authoring perspective. Here is what each one means at the token level.

### `@field@`

This syntax is **only** active inside the templates that face/layout-style renderers parse — `print`, `list`, `view`, `tree`, and similar. It is matched by a separate **face regex** (`default.binding.face-regex`), not by the token utility's `binding.regex` or `codeblock-regex`.

So `@field@` references are not produced by the Token API at all. They are produced by the face renderer, which uses its own template-evaluation pipeline. See [`02-01-print.md`](./02-01-print.md) and [`02-02-list.md`](./02-02-list.md) for that side of the system.

### `[##expression##]`

This is the **primary syntax produced by the Token API**. The `binding.regex` default is `/\[##([^#]*)##\]/`. When `ToToken` finds a match, it constructs an **ObjectToken** whose body is the captured expression.

ObjectToken bodies have their own internal grammar, which is described below in **The expression grammar inside `[##...##]`**.

### `{{ javascript }}`

This is the **inline code-block syntax**. The `codeblock-regex` default is `/{{((?:[^{}][{}]?)*)}}/`. When `ToToken` finds a match, it constructs a **CodeBlockToken** that compiles the matched body into an `AsyncFunction`.

The verified body wrapping is:

```javascript
new AsyncFunction("$bc", "$data", `
  try {
    ${userBody}
  } catch (e) {
    console.error(e);
    return e;
  }
`);
```

Inside an inline code block:

- `$bc` is the BasisCore context object (with `tryToGetSource`, `waitToGetSourceAsync`, etc.),
- `$data` is the surrounding template data when one is provided,
- exceptions are caught and returned as the value, not thrown.

This last detail is important: an inline code block that errors does not crash the rendering pipeline; it simply emits the error object as if it were the value. That is by design and is good for resilience but makes silent bugs possible. Always log explicitly inside non-trivial code blocks.

### Auto-detection of source dependencies in code blocks

The CodeBlockToken implementation also scans the body for matches of:

```regex
\$bc\.(?:waitToGetSourceAsync|tryToGetSource)\('(.*)'\)
```

Each captured source name is stored on the token. That is how the runtime knows which sources should re-trigger the binding when they change. So:

```javascript
{{
  const products = await $bc.waitToGetSourceAsync('products.list');
  return products.rows.length;
}}
```

is automatically dependent on `products.list`. You do not need to declare that anywhere else.

---

## How `ToToken(...)` actually parses

The verified parser walks the input string left to right and emits tokens. In simplified terms:

```
loop:
  match binding.regex (the [##...##] pattern)
    if match:
      push literal-text segment (if any)
      push ObjectToken from the match body
      consume up to end of match
      continue
  match codeblock-regex (the {{...}} pattern)
    if match:
      push literal-text segment (if any)
      push CodeBlockToken from the match body
      consume up to end of match
      continue
  no match left
    push remaining text as literal
    break
```

If only one token results, it is returned directly. If multiple tokens result, they are wrapped in an **ArrayToken** of the requested target type. ArrayToken concatenates the values of its children at evaluation time.

That last detail explains why this attribute is legal:

```html
<div title="User [##app.user.id##] — {{ return new Date().getFullYear(); }}"></div>
```

The result is an ArrayToken with three children:

- a literal token `"User "`
- an ObjectToken for `app.user.id`
- a CodeBlockToken for the JS body

When evaluated, all three are resolved (some asynchronously), then joined into a single string.

---

## The expression grammar inside `[##...##]`

This is one of the most useful sections in this chapter, because it explains a feature that is barely mentioned in most BasisCore material: **the fallback chain**.

The verified ObjectToken constructor splits the expression on `|`:

```javascript
this.parts = t.split("|").map(part => {
  var pieces = part.split(".");
  const literalMatch = pieces[0].match(/^\s*\((.*)\)\s*$/);
  return literalMatch
    ? new LiteralPart(this.tryParse(literalMatch[1]))
    : new SourceRefPart(pieces, part);
});
```

That gives you two distinct part shapes inside an `[##...##]` expression.

### Source reference parts

A source reference has the form:

```
sourceName.memberName
sourceName.memberName.column
sourceName.memberName.deep.column.path
```

Each piece is **lowercased** at construction. The first piece becomes `source`, the second becomes `member`, and any remaining pieces are joined with `.` and treated as the column path.

If `column` is provided, the runtime auto-generates an extractor function:

```javascript
this.extractValue = new Function("source", `
  let retVal = null;
  if (source.rows.length == 1) {
    try {
      retVal = source.rows[0].${this.column};
    } catch (e) {
      try {
        retVal = source.rows[0]['${this.column}'];
      } catch {
        throw e;
      }
    }
  } else if (source.rows.length > 1) {
    retVal = source.rows.map((row) => row.${this.column});
  }
  return retVal;
`);
```

This is the verified source of the documented behavior:

> if the member has 1 row, the result is a scalar; if it has more than 1 row, the result is an array.

The extractor also tries dotted access first (`row.foo.bar`) and falls back to bracket access (`row['foo.bar']`) on failure, which is how column names that contain dots can still be retrieved.

### Literal fallback parts

A literal part is the form `(value)`. It is used to provide a hardcoded default when no preceding source reference resolves to anything. For example:

```html
<input bc-name="user.profile.age|cms.query.age|(0)" />
```

This evaluates as:

1. try `user.profile.age`,
2. if not available or empty, try `cms.query.age`,
3. if also not available or empty, fall back to `0`.

The literal value goes through `tryParse(...)` of the target token type — so the same literal `"true"` becomes the boolean `true` inside a BooleanToken, the integer `0` inside an IntegerToken, and the string `"true"` inside a StringToken.

### Important resolution rules

The verified `getValueAsync(...)` method for ObjectToken contains these rules:

- If a part is a literal, it always resolves immediately to its parsed value.
- If a part is a source reference with a column, the runtime checks the source synchronously first via `tryToGetSource(...)`.
- If the source is missing **and** the part is not the last part, the runtime moves on to try the next fallback.
- If the source is missing **and** the part is the last part **and** the source is not `cms.*` (built-in), the runtime awaits `waitToGetSourceAsync(...)` to wait for it.
- If the source exists but the extracted value is `null` or `""`, the runtime continues to the next fallback.

That explains a subtle production behavior: a fallback chain that ends in a `cms.*` reference will not block waiting for that source — because `cms.*` sources are auto-populated at startup or never. So:

```
[##cms.query.id|(0)##]
```

returns `0` immediately if `cms.query.id` is missing, never waiting.

But:

```
[##my.api.id|(0)##]
```

waits for `my.api.id` if it is missing, because `my` is not a built-in `cms` namespace.

This is one of the most useful runtime details to internalize. See [`07-builtin-sources.md`](./07-builtin-sources.md) for the `cms.*` built-in sources.

---

## The token class hierarchy

The verified runtime defines four parallel token families, one per target type. Each family has three members — a literal wrapper, an ObjectToken-derived class, and an ArrayToken-derived class:

| target type | literal | ObjectToken | ArrayToken |
|---|---|---|---|
| string | (string literal) | (string ObjectToken) | (string ArrayToken) |
| integer | (integer literal) | (integer ObjectToken) | (integer ArrayToken) |
| boolean | (boolean literal) | (boolean ObjectToken) | (boolean ArrayToken) |
| object | (object literal) | `ObjectObject` (uses `eval`) | `ObjectArray` (uses `eval`) |

The object-typed family is special: `ObjectObject` and `ObjectArray` both use `eval(...)` internally to support arbitrary JavaScript object expressions. That means an ObjectToken target should be reserved for trusted attributes such as `options=`, `chartStyle=`, or `chartContent=`, and **never** for user-controllable content.

The overall flow is:

- `ToStringToken` → wrap parts in StringToken classes
- `ToIntegerToken` → wrap parts in IntegerToken classes (parses with `parseInt` at evaluation time)
- `ToBooleanToken` → wrap parts in BooleanToken classes (compares to `"true"` via `Util.isEqual`)
- `ToObjectToken` → wrap parts in ObjectToken classes (uses `eval` for object literals)

Each family exposes the same shape: every token has `getValueAsync()`, `getDefault()`, and `getSourceNames()`. Custom commands therefore consume tokens uniformly without caring whether the underlying token came from a literal, a `[##...##]` reference, a `{{ js }}` block, or a composite of all three.

For the broader component class hierarchy that uses these tokens, see [`22-component-classes.md`](./22-component-classes.md) §641.

---

## `getTemplate()` vs `getXMLTemplate()`

Both methods read the inner template content of an element. They differ in two important ways.

### `getTemplate()` — for HTML rendering

The verified implementation is:

```javascript
function getTemplate() {
  return this.children.length == 1
      && this.children[0].nodeName.isEqual("script")
      && this.children[0].getAttribute("type").isEqual("text/template")
    ? this.textContent
    : this.innerHTML;
}
```

It returns:

- `this.textContent` if the element has a single `<script type="text/template">` child (so the template is uninterpreted),
- otherwise `this.innerHTML`.

Use `GetTemplateToken(context)` whenever the result will be inserted into the DOM as ordinary HTML.

### `getXMLTemplate()` — for renderable face/layout pipelines

The verified implementation differs:

```javascript
function getXMLTemplate() {
  return this.children.length == 1
      && this.children[0].nodeName.isEqual("script")
      && this.children[0].getAttribute("type").isEqual("text/template")
    ? this.children[0].outerHTML
    : `<basis-core-template-tag>${this.innerHTML}</basis-core-template-tag>`;
}
```

The key difference is the `<basis-core-template-tag>` wrapping. That tag exists because the renderable face/layout pipeline parses the template using `$bc.util.toElement(...)`, which goes through the browser's XML parser. XML parsing requires a single root element. Wrapping the inner HTML guarantees that the parser succeeds even when the user's template has multiple sibling top-level tags.

In practice:

- Use `GetTemplateToken(context)` for plain text / HTML interpolation tasks.
- Use `GetXMLTemplateToken(context)` when you are inside a renderable command that will parse the result as XML — usually print/list/view/tree-style template rendering.

If you confuse the two, the symptom is usually a "parsererror" element appearing in your output, because the multi-root template was rejected by the XML parser.

---

## The detection helpers

These three methods do not produce tokens. They classify elements.

### `isBasisCore()`

Verified body:

```javascript
function isBasisCore() {
  try {
    return this.nodeType == Node.ELEMENT_NODE
        && this.nodeName == "BASIS"
        && Util.isEqual(this.getAttribute("run"), "atclient");
  } catch { return false; }
}
```

Returns `true` only for `<basis run="atclient">`. The exact `run` value matters and is case-insensitively compared to `"atclient"` via `Util.isEqual`.

This explains a documented gotcha: `run="AtClient"` works, but `run="atClient_v2"` does not — the comparator is `isEqual`, not `startsWith`.

### `isBasisTag()`

Verified body:

```javascript
function isBasisTag() {
  try {
    return this.nodeType == Node.ELEMENT_NODE
        && this.hasAttribute("bc-triggers");
  } catch { return false; }
}
```

Returns `true` for any element that has a `bc-triggers` attribute. This is how plain HTML elements become BasisCore-aware without being wrapped in `<basis>`.

For the broader `bc-triggers` model and related attributes, see [`05-bc-attributes.md`](./05-bc-attributes.md).

### `isIgnoreTag()`

Verified body:

```javascript
function isIgnoreTag() {
  try {
    return this.nodeType == Node.ELEMENT_NODE
        && this.hasAttribute("bc-ignore");
  } catch { return false; }
}
```

Returns `true` for elements that should be skipped entirely by the runtime. Useful for letting plain HTML pass through a BasisCore tree without any processing.

All three return `false` rather than throwing on unexpected node types, which is robust for nodes such as text or comment nodes that may legitimately appear in traversal.

---

## The string `Evaluating(...)` extension

The bundle also defines a `String.prototype.Evaluating()` method that is used in a small number of internal paths. Its verified body is:

```javascript
Object.defineProperty(String.prototype, "Evaluating", {
  value: function Evaluating() {
    try {
      return Util.isEqual(eval(this.toString())?.toString(), "true");
    } catch (t) {
      throw new ClientException(...);
    }
  }
});
```

It uses `eval(...)` to evaluate the string and compares the result string to `"true"`. This is useful as an internal helper but is not intended as an authoring surface, and using it in user-facing markup is strongly discouraged. It is mentioned here for completeness only.

---

## Reading attributes idiomatically inside a custom component

When you build a custom component through the `component` family (see [`02-21-component.md`](./02-21-component.md)), the recommended pattern is:

```javascript
class MyManager {
  constructor(host) {
    this.host = host;
    this.element = host.element;
    this.context = host.context;
  }

  async initializeAsync() {
    // Read tokens once during init.
    this.titleToken = this.element.GetStringToken("title", this.context);
    this.minToken   = this.element.GetIntegerToken("min", this.context);
    this.maxToken   = this.element.GetIntegerToken("max", this.context);
    this.requiredToken = this.element.GetBooleanToken("required", this.context);
  }

  async runAsync(source) {
    const title = await this.titleToken?.getValueAsync();
    const min   = await this.minToken?.getValueAsync();
    const max   = await this.maxToken?.getValueAsync();
    const required = await this.requiredToken?.getValueAsync();

    // ... use the resolved values
  }
}
```

Three rules worth following.

### 1. Build tokens once, evaluate them many times

`Get*Token(...)` is the work-heavy step. It parses the attribute string into a tree of token objects. Once built, evaluation is cheap. So save tokens at `initializeAsync` time and reuse them.

### 2. Always handle missing attributes

`Get*Token(...)` returns `undefined` for missing attributes. Use optional chaining (`?.`) or explicit defaults.

### 3. Always `await` the result

Every token's `getValueAsync()` returns a `Promise`. Even literal tokens follow the same async signature for uniformity. Treat them as async always; never call without `await`.

For a richer custom-component example, see the worked patterns in [`02-21-component.md`](./02-21-component.md).

---

## Verified pitfalls and implementation nuances

### 1. Prototype pollution is real

Adding methods to `String.prototype` and `Element.prototype` is a deliberate choice in BasisCore. It means the runtime affects every string and every element on the page, not just elements within a `<basis>` tree. In practice this is harmless because the names (`ToObjectToken`, `GetStringToken`, etc.) are unusual enough that conflicts are rare. But if your application bundles a third-party library that also extends these prototypes with conflicting names, behavior is undefined.

### 2. `Get*Token` returns `undefined` for missing attributes, not a "null token"

Custom code that does `el.GetStringToken("foo", ctx).getValueAsync()` will throw `TypeError: Cannot read properties of undefined` if `foo` is not on the element. Always guard with `?.`.

### 3. Object tokens use `eval`

`ToObjectToken(...)` ultimately uses `eval(...)` to interpret object literals such as `{ foo: 1 }`. Never accept user-controlled input on attributes that flow into ObjectToken (e.g., `chartStyle=`, `options=`). Always treat ObjectToken inputs as trusted authoring-time content.

### 4. Code-block tokens swallow errors

`{{ js }}` blocks catch their own exceptions and return the error object as the value. That makes them resilient but can hide bugs. For non-trivial blocks, prefer `console.error` inside the body rather than relying on the outer catch.

### 5. Boolean parsing is `isEqual("true")`, not "truthy"

A BooleanToken evaluates `"true"` (case-insensitive) to `true`. **Anything else, including `"yes"`, `"1"`, `"on"`, and even truthy string content, evaluates to `false`.** This is stricter than JavaScript's truthiness rules.

### 6. Integer parsing uses `parseInt`

`ToIntegerToken` uses `parseInt(...)` on evaluation. That means `"42abc"` becomes `42`, not `NaN`. If your attribute must be strictly numeric, validate after retrieval.

### 7. The `cms.*` short-circuit

Source references in `cms.*` namespace never wait. If `cms.query.id` is missing, the fallback chain advances immediately. This is intentional and supports fast initial render against built-in sources, but it is surprising the first time you encounter it.

### 8. `getXMLTemplate` adds a wrapper element

`<basis-core-template-tag>` appears in many places in the BasisCore-rendered DOM. It is not a bug; it is the XML-safe wrapper. For the wrapper to be invisible in the final DOM, the renderable command unwraps it after parsing. If you ever consume `getXMLTemplate(...)` results manually, you must do the same.

---

## A worked example — string interpolation across all three syntaxes

```html
<basis core="callback"
       method="renderTitle"
       triggers="cms.query app.user">
  <face>
    Hello, [##app.user.name|cms.query.name|(guest)##].
    Today is {{
      const d = new Date();
      return d.toLocaleDateString();
    }}.
  </face>
</basis>
```

What happens at the token level:

1. The face template is read with `getTemplate()`.
2. `ToStringToken(template, context)` is invoked.
3. The parser produces an ArrayToken with five children:
   - the literal `"Hello, "`
   - an ObjectToken for `app.user.name|cms.query.name|(guest)` (three parts: two source references and one literal)
   - the literal `".\n  Today is "`
   - a CodeBlockToken wrapping the date logic
   - the literal `".\n"`
4. At evaluation time, all five children are resolved:
   - the ObjectToken tries `app.user.name`, then `cms.query.name`, then `(guest)`,
   - the CodeBlockToken runs through the AsyncFunction wrapper,
5. The ArrayToken concatenates them into one string.

The result reaches the DOM as ordinary HTML.

For the corresponding lifecycle inside a callback handler, see [`16-group-callback-exposer.md`](./16-group-callback-exposer.md).

---

## Debugging guide

### 1. Confirm whether the attribute is being read at all

Add a `console.log` to verify that the attribute exists and has the literal text you expect:

```javascript
console.log("raw attribute:", element.getAttribute("title"));
```

If the attribute is missing or empty, no token is built.

### 2. Confirm that the token resolves

```javascript
const token = element.GetStringToken("title", context);
console.log("resolved:", await token?.getValueAsync());
```

If the value is `undefined`, the attribute did not exist on the element.

### 3. Confirm fallback behavior

If `[##a|b|(c)##]` is producing unexpected results, log each fallback piece in isolation:

```html
<basis core="callback"
       triggers="a b"
       method="dump">
  <span>a: [##a##]</span>
  <span>b: [##b##]</span>
  <span>(c): [##(c)##]</span>
</basis>
```

Each of these uses the same parser as the chained version, so they diagnose at exactly the level the runtime sees.

### 4. Confirm code-block scope

If a `{{ js }}` block returns unexpected output:

- check whether `$bc` and `$data` are actually in scope (they always are inside a real CodeBlockToken),
- check whether the regex source-detection picked up your `waitToGetSourceAsync` call (it must use single quotes, e.g., `$bc.waitToGetSourceAsync('foo.bar')`).

### 5. Confirm template parsing for face renderers

If a multi-root template produces a "parsererror" node, the renderer is using `getXMLTemplate(...)` and the wrapper is being applied. Check that the inner content does not itself include unbalanced or malformed tags.

---

## When to use this surface directly

Most authoring never touches the Token API directly. The right places to use it are:

- inside a **custom component manager** consumed by the `component` family,
- inside a **callback function** invoked through `<basis core="callback">` when the function needs to inspect the calling element,
- inside an **ExposerComponent**-driven script that interacts with a particular element programmatically.

Outside of those cases, you should rely on the built-in commands and let them call the Token API on your behalf.

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, every binding expression in your markup ultimately becomes a token of one of four target types (string, integer, boolean, object), composed of source references, literal fallbacks, and inline code blocks, evaluated lazily and asynchronously. The prototype extensions on `String` and `Element` are how those tokens come into existence.

Internalizing that single picture explains most of what feels mysterious about how attributes and templates evaluate at runtime.

---

## Suggested progression

After this chapter, the most useful next readings are:

- [`03-binding-syntax.md`](./03-binding-syntax.md) for syntax-level authoring patterns
- [`05-bc-attributes.md`](./05-bc-attributes.md) for `bc-triggers` and friends
- [`09-context-source-api.md`](./09-context-source-api.md) for the `tryToGetSource` / `waitToGetSourceAsync` semantics referenced inside CodeBlockToken
- [`02-21-component.md`](./02-21-component.md) for using the Token API inside custom components
- [`22-component-classes.md`](./22-component-classes.md) for the broader component class hierarchy that consumes these tokens

---

## Summary

The Token API in BasisCore Client v2.39.6 is implemented as:

- prototype extensions on `String` and `Element` that serve as entry points,
- a static `TokenUtil` with four `ToToken` factory methods (one per target type),
- four parallel token class families (string, integer, boolean, object), each with literal, ObjectToken-derived, and ArrayToken-derived members,
- a CodeBlockToken that compiles `{{ js }}` blocks into AsyncFunctions with `$bc` and `$data` parameters and auto-detects source dependencies,
- and uniform `getValueAsync()` / `getDefault()` / `getSourceNames()` semantics so that consumers do not need to know which token shape they got.

Treating those five facts as the working model is the version-accurate way to read, debug, and extend any binding expression in BasisCore.
