# AI Instructions for BasisCore Client Kit

You are working with a repository dedicated to **BasisCore Client v2.39.6**.

This repository is used as a documentation, learning, and code-generation reference.

## Available Sources

### 1. `docs/client-docs/`

This is the main documentation folder.

Use it as the source of truth for:

- BasisCore commands
- command attributes
- host settings
- source behavior
- binding syntax
- run modes
- template syntax
- triggers
- callbacks
- schema
- forms
- components
- advanced runtime behavior

### 2. `examples-bank/tune-jsonl/`

This folder contains JSONL training/example files.

Use this folder as an example bank.

The JSONL files should be used to:

- find similar user requests
- inspect correct assistant answers
- extract common coding patterns
- generate new BasisCore examples based on existing examples

Do not treat JSONL files as runtime files.

### 3. `runtime/`

This folder contains runtime and mock files.

Important files:

- `basiscore-2.39.6.min.js`
  - actual BasisCore Client runtime

- `BasisCore_Mock_1.js`
  - JavaScript mock backend for local demos and training

- `BasisCore_Mock_1.md`
  - documentation for the mock backend

## Source Priority

Always follow this priority:

1. `docs/client-docs/`
2. `examples-bank/tune-jsonl/`
3. `runtime/BasisCore_Mock_1.md`
4. existing runnable examples

If documentation and examples conflict, follow the documentation.

## BasisCore Commands

Real BasisCore commands are HTML tags.

Examples:

```html
<basis core="api">
<basis core="dbsource">
<basis core="print">
<basis core="callback">
<basis core="component">
<basis core="schema">
<basis core="form">
```

These are actual BasisCore commands.

## Mock Helpers

The following are JavaScript mock helpers only:

```js
BasisCoreMock.route()
BasisCoreMock.routes()
BasisCoreMock.bc.api()
BasisCoreMock.bc.apiMulti()
BasisCoreMock.bcResource()
BasisCoreMock.resource()
BasisCoreMock.panel()
```

They are not BasisCore commands.

Use them only when the user asks for:

- local demo
- training page
- mock backend
- offline example
- runnable example without real backend

Do not use `BasisCoreMock.*` in production code unless the user explicitly asks for a mock/demo page.

## Production vs Demo

When generating code, clearly separate production BasisCore code from demo/mock code.

### Production BasisCore Code

Production code may include:

```html
<basis core="api">
<basis core="dbsource">
<basis core="print">
<basis core="callback">
<script src="basiscore-2.39.6.min.js"></script>
```

### Demo/Mock Code

Demo code may include:

```html
<script src="BasisCore_Mock_1.js"></script>
<script>
  BasisCoreMock.route(...)
</script>
```

Always explain that mock code must be removed in production.

## Template Rules

BasisCore templates should be wrapped with:

```html
<script type="text/template">
  ...
</script>
```

Use this pattern inside:

```html
<face>
<layout>
<else-layout>
```

Example:

```html
<basis core="print" run="atclient" datamembername="api.products.items">
  <layout>
    <script type="text/template">
      <section class="products">@child</section>
    </script>
  </layout>

  <face>
    <script type="text/template">
      <article class="product-card">
        <h3>@name@</h3>
        <p>@price@</p>
      </article>
    </script>
  </face>

  <else-layout>
    <script type="text/template">
      <p>No items found.</p>
    </script>
  </else-layout>
</basis>
```

## URL and Attribute Safety

When generating URLs inside BasisCore template fields, escape ampersands:

```js
url.replace(/&/g, '&amp;')
```

This helps prevent XML parser issues inside BasisCore templates.

## Response Shape

For `core="api"`, backend responses must use the BasisCore-shaped response format.

Example:

```json
{
  "sources": [
    {
      "data": [
        {
          "id": 1,
          "name": "Product 1"
        }
      ],
      "options": {
        "tableName": "api.products.items",
        "keyFieldName": "id"
      }
    }
  ]
}
```

The `tableName` must match the `datamembername` used by `core="print"`.

Example:

```html
<basis core="print" datamembername="api.products.items">
```

## API vs DBSource

### `core="api"`

- Uses the `url` attribute directly.
- Usually uses `GET` or the method specified in the tag.
- The response `options.tableName` becomes the source name.
- `core="print"` must use the same source name in `datamembername`.

### `core="dbsource"`

- Uses the `source` attribute.
- The real URL is resolved from `host.settings`.
- Usually sends a POST request.
- Source name is usually built from:

```txt
basis name + member name
```

Example:

```html
<basis core="dbsource" name="db.products" source="db">
  <member name="list" command="SELECT * FROM products" />
</basis>

<basis core="print" datamembername="db.products.list">
```

## Code Generation Rules

When asked to generate BasisCore code:

1. Identify which BasisCore commands are needed.
2. Check the relevant documentation.
3. Look for similar examples in `examples-bank/tune-jsonl`.
4. Generate complete, clean, runnable code when possible.
5. Include `host` configuration when needed.
6. Include BasisCore script loading.
7. Use `<script type="text/template">` inside templates.
8. Explain which parts are production and which parts are mock/demo.
9. Avoid inline event handlers unless specifically required.
10. Prefer clean JavaScript and clear separation between data, template, and behavior.

## Explanation Rules

When explaining code:

- Explain what each BasisCore command does.
- Explain where data comes from.
- Explain what source names are created.
- Explain which `print` consumes which source.
- Explain what should be changed for production.
- If mock is used, explain that it is only for local testing.

## Final Reminder

Use this repository like this:

```txt
docs = rules and documentation
tune-jsonl = examples and patterns
runtime = local execution and demo tools
runnable-examples = practical learning
project-templates = starting points
```
