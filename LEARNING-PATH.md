# BasisCore Client Learning Path

This file explains how a new developer should learn BasisCore Client using this repository.

## Goal

By following this learning path, a developer should be able to:

- understand the basic BasisCore Client architecture
- load data using BasisCore commands
- render data using templates
- use API and DBSource commands
- configure host settings
- use callbacks and triggers
- run local demos with mock data
- build a real BasisCore page

---

## Step 1 — Understand the Basic Idea

BasisCore Client uses declarative HTML commands.

Example:

```html
<basis core="api">
<basis core="print">
```

The general flow is:

```txt
Data command loads data
        ↓
BasisCore stores data in a source
        ↓
Print command reads source
        ↓
HTML is rendered from template
```

Important commands:

```html
<basis core="api">
<basis core="dbsource">
<basis core="print">
<basis core="callback">
```

---

## Step 2 — Learn `core="print"`

Start with `core="print"`.

`print` is used to render data from a source.

Basic example:

```html
<basis core="print" run="atclient" datamembername="api.products.items">
  <face>
    <script type="text/template">
      <article>
        <h3>@name@</h3>
        <p>@price@</p>
      </article>
    </script>
  </face>
</basis>
```

Learn these concepts:

- `datamembername`
- `layout`
- `face`
- `else-layout`
- `@field@`
- `@child`

Read related docs from:

```txt
docs/client-docs/
```

Then check examples from:

```txt
examples-bank/tune-jsonl/
```

Look for files related to:

```txt
print
list
template
```

---

## Step 3 — Learn `core="api"`

`core="api"` loads data from an API endpoint.

Example:

```html
<basis core="api"
       run="atclient"
       name="api.products"
       url="/products"
       method="get">
  <member name="items" />
</basis>
```

A `print` command can render the loaded source:

```html
<basis core="print" run="atclient" datamembername="api.products.items">
  <face>
    <script type="text/template">
      <article>@name@</article>
    </script>
  </face>
</basis>
```

Learn:

- `url`
- `method`
- `name`
- `member`
- response shape
- `tableName`
- source naming

Important rule:

For `core="api"`, the response `tableName` must match the `datamembername` used by `print`.

---

## Step 4 — Learn `core="dbsource"`

`core="dbsource"` loads data using a configured source connection.

Example:

```html
<basis core="dbsource" run="atclient" name="db.products" source="db">
  <member name="list" command="SELECT * FROM products" />
</basis>
```

Print example:

```html
<basis core="print" run="atclient" datamembername="db.products.list">
  <face>
    <script type="text/template">
      <article>@name@</article>
    </script>
  </face>
</basis>
```

Learn:

- `source`
- `name`
- `member`
- `command`
- host connection settings
- source naming

Important rule:

For `core="dbsource"`, source name is usually:

```txt
basis name + member name
```

Example:

```txt
db.products + list = db.products.list
```

---

## Step 5 — Learn Host Configuration

BasisCore uses a `host` object for configuration.

Example:

```html
<script>
  const host = {
    settings: {
      'connection.web.callcommand': window.location.origin,
      'connection.web.db': window.location.origin + '/db',
      'default.call.verb': 'GET',
      'default.source.verb': 'POST'
    },
    sources: {}
  };
</script>
```

Learn:

- `host.settings`
- `connection.web.*`
- default verbs
- source connections

Important:

`core="dbsource"` uses `host.settings` to find the request URL.

---

## Step 6 — Learn Callback

`core="callback"` is used to run JavaScript after a source is loaded.

Example:

```html
<basis core="callback"
       run="atclient"
       triggers="api.products.items"
       method="productsLoaded">
</basis>

<script>
  function productsLoaded(args) {
    console.log('Products source loaded', args);
  }
</script>
```

Learn:

- `triggers`
- `method`
- callback timing
- source updates

---

## Step 7 — Learn Triggers and Source Propagation

BasisCore commands can react to source changes.

Learn:

- how one command triggers another
- how data flows between commands
- how callbacks run after source changes
- how UI can update when a source changes

---

## Step 8 — Learn Mock-Based Local Demo

For local demos without a backend, use:

```txt
runtime/BasisCore_Mock_1.js
```

Mock example:

```html
<script src="../../runtime/BasisCore_Mock_1.js"></script>

<script>
  BasisCoreMock.route({
    url: '/products',
    method: 'GET',
    response: function () {
      return BasisCoreMock.bc.api(
        [
          { id: 1, name: 'Product 1', price: 100 },
          { id: 2, name: 'Product 2', price: 200 }
        ],
        {
          tableName: 'api.products.items',
          keyField: 'id'
        }
      );
    }
  });
</script>
```

Important:

Mock is only for local training and demos.

Do not use it in production.

---

## Step 9 — Run Runnable Examples

Open examples from:

```txt
runnable-examples/
```

Recommended order:

```txt
01-print-basic
02-api-products
03-dbsource-list
04-api-pagination
05-categories-pagination-detail
```

For local testing, use a local server.

Example:

```bash
python -m http.server 8000
```

Then open:

```txt
http://localhost:8000
```

---

## Step 10 — Build a Real Page

A real BasisCore page usually contains:

1. host configuration
2. one or more data commands
3. one or more print commands
4. optional callbacks
5. optional UI scripts

Example structure:

```html
<!doctype html>
<html>
<head>
  <meta charset="UTF-8">

  <script>
    const host = {
      settings: {
        'connection.web.callcommand': window.location.origin,
        'connection.web.db': window.location.origin + '/db',
        'default.call.verb': 'GET',
        'default.source.verb': 'POST'
      },
      sources: {}
    };
  </script>

  <script src="./runtime/basiscore-2.39.6.min.js"></script>
</head>
<body>

  <basis core="api" run="atclient" name="api.products" url="/products" method="get">
    <member name="items" />
  </basis>

  <basis core="print" run="atclient" datamembername="api.products.items">
    <face>
      <script type="text/template">
        <article>@name@</article>
      </script>
    </face>
  </basis>

</body>
</html>
```

---

## Step 11 — Learn Advanced Features

After learning the basics, continue with:

- forms
- schema
- components
- dialogs
- file upload
- charts
- tree
- advanced triggers
- streaming
- source propagation
- composite pages

Use:

```txt
docs/client-docs/
```

as the main documentation source.

Use:

```txt
examples-bank/tune-jsonl/
```

to find similar examples.

---

## Final Learning Rule

Use this order:

```txt
1. docs for rules
2. tune-jsonl for examples
3. runnable-examples for practice
4. project-templates for new work
5. mock only for local demo/testing
```
