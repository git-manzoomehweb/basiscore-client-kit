# BasisCore Mock Layer — `BasisCore_Mock_1.js`

A single-file mock backend for BasisCore Client v2.39.x. Drop it into any
training page or local sandbox to make `core="api"`, `core="dbsource"`,
`core="schema"` / `core="schemauploader"`, and plain REST commands work
without a real server.

**Version:** 1.4.1   **License:** MIT-style — free to use, modify, redistribute.

---

## Table of Contents

1. [What it is and when to use it](#1-what-it-is-and-when-to-use-it)
2. [Quick Start (5 minutes)](#2-quick-start-5-minutes)
3. [Loading order — read this first](#3-loading-order-read-this-first)
4. [How it works (mental model)](#4-how-it-works-mental-model)
5. [BasisCore response shape](#5-basiscore-response-shape)
6. [The two core types: `api` vs `dbsource`](#6-the-two-core-types-api-vs-dbsource)
7. [Response helpers](#7-response-helpers)
8. [Custom routes](#8-custom-routes)
9. [Body types supported](#9-body-types-supported)
10. [Sample datasets](#10-sample-datasets)
11. [Schema and SchemaUploader samples](#11-schema-and-schemauploader-samples)
12. [Scenarios, latency, and error simulation](#12-scenarios-latency-and-error-simulation)
13. [Control panel](#13-control-panel)
14. [Event logging](#14-event-logging)
15. [Switching to a real backend](#15-switching-to-a-real-backend)
16. [Template gotchas — read before writing `<face>`](#16-template-gotchas-read-before-writing-face)
17. [Troubleshooting](#17-troubleshooting)
18. [Full API reference](#18-full-api-reference)
19. [Limitations](#19-limitations)
20. [Changelog](#20-changelog)

---

## 1. What it is and when to use it

`BasisCore_Mock_1.js` patches `window.fetch` so that requests matching
your registered routes return canned data instead of going to the network.
BasisCore Client uses `fetch` for both `core="api"` and `core="dbsource"`
data commands, so once the patch is installed those commands behave as if
they're talking to a real backend.

**Use it for:**

- Training files and tutorials that need to work offline
- Front-end development before a backend exists
- Reproducing edge cases (empty results, errors, slow networks)
- Debugging BasisCore template behavior independent of server bugs
- Running `schema` / `schemauploader` training flows without schema,
  edit-parameter, answer, or blob-upload backend services

**Don't use it for:**

- Production. The library writes itself onto `window.fetch`. Remove
  it (and the `BasisCoreMock.*()` setup calls) before you ship.
- Anything that uses `XMLHttpRequest`, WebSocket, or `EventSource`. Only
  `fetch` is intercepted.

---

## 2. Quick Start (5 minutes)

Put the mock script and your bundle alongside an HTML file:

```
training/
├── BasisCore_Mock_1.js
├── basiscore-2.39.6.min.js
└── index.html
```

Then in `index.html`:

```html
<!doctype html>
<html>
<head>
  <meta charset="UTF-8" />

  <!-- 1. Mock layer FIRST -->
  <script src="./BasisCore_Mock_1.js"></script>

  <!-- 2. Register a mock endpoint -->
  <script>
    BasisCoreMock.bcResource('/products', BasisCoreMock.samples.products, {
      tableName: 'api.products.items',
      keyField:  'id'
    });
  </script>

  <!-- 3. host config -->
  <script>
    const host = {
      settings: {
        'connection.web.callcommand': window.location.origin,
        'default.call.verb': 'GET'
      },
      sources: {}
    };
  </script>

  <!-- 4. BasisCore LAST -->
  <script src="./basiscore-2.39.6.min.js"></script>
</head>
<body>
  <basis core="api" run="atclient" name="api.products"
         url="/products?_limit=8" method="get" connection="web">
    <member name="items" />
  </basis>

  <basis core="print" run="atclient" datamembername="api.products.items">
    <face>
      <script type="text/template">
        <article>
          <h3>@name@</h3>
          <p>@brand@ · @price@ @currency@</p>
        </article>
      </script>
    </face>
  </basis>

  <script>BasisCoreMock.panel();</script>
</body>
</html>
```

Open the file in any browser (use a local web server — `python -m http.server`
works fine). You should see eight product cards rendered from the bundled
sample data, plus a small floating panel showing recent intercepted requests.

---

## 3. Loading order — read this first

Order is non-negotiable:

1. **`BasisCore_Mock_1.js`** — must run before BasisCore so `window.fetch`
   is already patched when BasisCore makes its first call.
2. **Your `BasisCoreMock.*()` setup calls** — register routes, pick a
   scenario, set latency, etc. These can also be deferred until later
   if your routes don't fire on page load.
3. **Your `host` configuration** — BasisCore reads this on startup.
4. **`basiscore-2.39.6.min.js`** — last.
5. (Optional) `BasisCoreMock.panel()` — mounts the floating control UI.

If you load the bundle before the mock, BasisCore will capture a
reference to the real `fetch` function, and patching after that does
nothing for those calls.

---

## 4. How it works (mental model)

The library replaces `window.fetch` with a wrapper that:

1. Parses the request URL and reads its method, headers, and body.
2. Looks for a matching registered route.
3. **No match** → forwards the call unchanged to the real `fetch`.
4. **Match** → runs the route's response function, optionally adds
   simulated latency, and returns a `Response` object that looks
   identical to a real one.

It exposes a global `BasisCoreMock` object with everything you need:

```js
BasisCoreMock.route(...)         // register a single custom route
BasisCoreMock.routes([...])      // register many at once
BasisCoreMock.resource(...)      // shortcut for plain REST CRUD
BasisCoreMock.bcResource(...)    // shortcut for BasisCore-shaped GET
BasisCoreMock.bc.api(...)        // wrap rows in BasisCore shape
BasisCoreMock.bc.apiMulti(...)   // wrap multiple sources in one response
BasisCoreMock.samples            // bundled sample datasets
BasisCoreMock.scenario(...)      // define a named scenario
BasisCoreMock.useScenario(...)   // switch to a scenario
BasisCoreMock.setLatency(ms)     // simulate network delay
BasisCoreMock.setErrorRate(0..1) // random failure rate
BasisCoreMock.setEnabled(bool)   // pause/resume interception
BasisCoreMock.onEvent(cb)        // listen to every intercepted call
BasisCoreMock.clearLog()         // wipe the event log
BasisCoreMock.reset()            // remove all routes, listeners, scenarios
BasisCoreMock.panel(...)         // mount the floating UI
BasisCoreMock.unpatch()          // restore original fetch
BasisCoreMock.state()            // read current state (debugging)
BasisCoreMock.useSchemaUploaderSamples(opts) // register schema/upload routes
BasisCoreMock.schemaUploaderState()          // inspect saved answers/uploads
```

---

## 5. BasisCore response shape

This is the single most important thing to get right.

When BasisCore receives a response from `core="api"` or `core="dbsource"`,
it does this internally:

```js
const i = JSON.parse(text);
callback(i.sources.map(t => new Data(t.options.tableName, t.data, t.options)));
```

So your response **must** be a JSON object with this exact shape:

```json
{
  "sources": [
    {
      "data": [
        { "id": 1, "name": "Row 1" },
        { "id": 2, "name": "Row 2" }
      ],
      "options": {
        "tableName":    "api.products.items",
        "keyFieldName": "id"
      }
    }
  ]
}
```

Common mistakes:

- ❌ Returning a flat array `[{...}, {...}]`
- ❌ Naming the rows field `rows` instead of `data`
- ❌ Missing `options.tableName`

If you're using the `bc.*` helpers (next section), the shape is taken
care of for you. If you're writing your own response by hand, follow
the structure above exactly.

---

## 6. The two core types: `api` vs `dbsource`

`core="api"` and `core="dbsource"` look similar but differ in three
important ways. Understanding this saves a lot of debugging.

### 6.1. How the URL is determined

|  | `core="api"` | `core="dbsource"` |
|---|---|---|
| Source of URL | `url="..."` attribute on the basis tag | Looked up in `host.settings` via the `source="..."` attribute |
| Method | From `method="..."` (default GET) | Always POST |
| Body | From `body="..."` attribute or none | The SQL command from `<member command="...">`, form-encoded |

For `api`, you write:

```html
<basis core="api" url="/products?page=2" method="get" connection="web">
  <member name="items" />
</basis>
```

The `connection="web"` attribute is decorative — `core="api"` ignores it
and just calls `fetch(url, ...)` directly.

For `dbsource`, you write:

```html
<basis core="dbsource" name="db.users" source="db">
  <member name="list" command="SELECT * FROM users" />
</basis>
```

…and you must register a connection in `host.settings`:

```js
host.settings = {
  'connection.web.db': window.location.origin + '/db',
  // ...
};
```

That tells BasisCore: "when you see `source='db'`, POST to
`origin + '/db'`". The SQL goes in the body as
`application/x-www-form-urlencoded`:

```
command=SELECT+*+FROM+users&dmnid=1
```

### 6.2. How the source ID is built

This is the tricky one — and the cause of a lot of "data loaded but
print shows nothing" issues.

|  | `core="api"` | `core="dbsource"` |
|---|---|---|
| Source ID | `tableName` from your response | `${command.name}.${memberName}` — built locally |
| What `<member name="x">` does | Triggers an extra source request | Names a member that becomes part of the source ID |
| What `tableName` in your response does | **Becomes the source ID** | Just a label — ignored for naming |

For `core="api"`, the consuming print command does this:

```html
<basis core="print" datamembername="api.products.items">
```

…and `api.products.items` must match the `tableName` your mock returns.
If they don't match, the print sees no data.

For `core="dbsource"`, the consuming print does:

```html
<basis core="print" datamembername="db.users.list">
```

…and `db.users.list` is built from the basis tag's `name="db.users"` plus
the `<member name="list">`. You can return any `tableName` you like in the
response — it has no effect on what the print finds. We use a label like
`'db.users.list'` for clarity, but it could be `'whatever'`.

### 6.3. How the body is encoded

|  | `core="api"` | `core="dbsource"` |
|---|---|---|
| GET requests | Query string built from `body=` attribute | n/a |
| POST/PUT/etc. | JSON or whatever you put in `body=` | Always `application/x-www-form-urlencoded`, body is `URLSearchParams` |

The mock library handles all of these — see [§9 Body types](#9-body-types-supported).

### 6.4. Quick summary table

```
                    api                      dbsource
URL source          url="..."                host.settings.connection.web.<source>
URL value           literal                  base URL (SQL goes in body)
Method              from method=             always POST
Body                from body=               URLSearchParams { command, dmnid }
tableName meaning   the source ID itself     a label (ignored for naming)
Source ID built as  tableName from response  ${command.name}.${memberName}
```

---

## 7. Response helpers

These produce the BasisCore response shape so you don't have to write
`{ sources: [{ data: ..., options: ... }] }` by hand.

### 7.1. `bc.api(rows, opts)` — single source

```js
BasisCoreMock.route({
  url: '/users',
  response: () => BasisCoreMock.bc.api(
    [{ id: 1, name: 'Ali' }, { id: 2, name: 'Sara' }],
    { tableName: 'api.users.list', keyField: 'id' }
  )
});
```

`opts.tableName` is required. `opts.keyField` defaults to `'id'`.

### 7.2. `bc.apiMulti(members)` — multiple sources in one response

When a basis tag has several `<member>` children, BasisCore expects
**one response with multiple sources**:

```html
<basis core="api" name="api.products" url="/products">
  <member name="items" />
  <member name="pages" />
  <member name="meta"  />
</basis>
```

Your route returns:

```js
BasisCoreMock.bc.apiMulti([
  { tableName: 'api.products.items', rows: products },
  { tableName: 'api.products.pages', rows: pageButtons },
  { tableName: 'api.products.meta',  rows: [{ total: 12, page: 2 }] }
]);
```

This is how you keep a grid, its pagination buttons, and a "page X of Y"
badge in sync from a single fetch.

### 7.3. `bcResource(basePath, dataset, opts)` — auto-CRUD for `core="api"`

For simple reads, this gives you `GET /basePath` and `GET /basePath/:id`
already wired up:

```js
BasisCoreMock.bcResource('/products', BasisCoreMock.samples.products, {
  tableName: 'api.products.items',
  keyField:  'id'
});
```

It supports query params:

| Param | Effect |
|---|---|
| `_q=foo` | Substring search across all string fields |
| `_sort=price&_order=desc` | Sort |
| `_limit=10` | Slice |
| `_page=2&_limit=10` | Paginate (offset = `(page-1) * limit`) |
| `field=value` | Equality filter |

For anything more complex (joins, computed fields, multi-source responses,
filtering with arrays of values), use `route()` directly with `bc.api` or
`bc.apiMulti` inside.

### 7.4. `resource(basePath, dataset, opts)` — plain REST CRUD

Use this when your front end isn't BasisCore (e.g. a vanilla `fetch`
demo). It exposes the standard verbs:

- `GET    /basePath`         → list with same query params as `bcResource`
- `GET    /basePath/:id`     → one item or 404
- `POST   /basePath`         → create
- `PUT    /basePath/:id`     → replace
- `PATCH  /basePath/:id`     → partial update
- `DELETE /basePath/:id`     → remove

The response is the raw item or array — **not** the BasisCore shape. If
you point a BasisCore command at a `resource()` endpoint, you'll see
"property 'sources' not found" errors.

---

## 8. Custom routes

For anything `bcResource` and `resource` can't express, register a route
by hand:

```js
BasisCoreMock.route({
  url:        '/orders/:id',
  method:     'GET',
  response:   (ctx) => { /* ... */ },
  status:     200,                          // optional, default 200
  scenario:   'happy-path',                 // optional, see §12
  skipChaos:  false,                        // optional, opts out of error injection
  bodyMatch:  /SELECT .+ FROM .../i         // optional, body content match
});
```

### 8.1. URL patterns

The `url` field supports:

- Literal paths — `/products`
- Path parameters — `/users/:id`, `/orgs/:org/users/:id`
- Wildcards — `/files/*` (matches `/files/anything/here`)

Path parameters are exposed via `ctx.params`.

### 8.2. The handler context

The function in `response` receives a context object:

```js
{
  url:      "/users/42?include=profile",   // full URL string
  pathname: "/users/42",                   // path only
  method:   "GET",                         // upper-cased
  query:    { include: "profile" },        // parsed query
  params:   { id: "42" },                  // parsed path params
  body:     "...",                         // raw body string
  bodyJSON: { /* ... */ },                 // parsed: JSON or form
  headers:  { /* ... */ }                  // request headers
}
```

`ctx.bodyJSON` parses both JSON bodies (`{...}`) and
`application/x-www-form-urlencoded` bodies (`a=1&b=2`). For `dbsource`
posts, this means `ctx.bodyJSON.command` is the SQL text directly.

### 8.3. Return values

Your response function can return:

- A plain object/array → JSON-serialized with status 200
- `Response` instance → returned as-is
- A Promise of either → awaited
- `null` / `undefined` → empty 204 response

To return an error:

```js
response: () => ({
  __status: 404,
  __body:   { error: 'Not found' }
})
```

…or just throw and use `setErrorRate` for chaos testing.

### 8.4. Body matching

If multiple routes share the same URL+method (common for `dbsource`,
where everything POSTs to `/db`), use `bodyMatch` to disambiguate:

```js
BasisCoreMock.route({
  url:       '/db',
  method:    'POST',
  bodyMatch: /SELECT .+ FROM users/i,
  response:  () => BasisCoreMock.bc.api(users, { tableName: 'db.users.list' })
});

BasisCoreMock.route({
  url:       '/db',
  method:    'POST',
  bodyMatch: /SELECT .+ FROM orders/i,
  response:  () => BasisCoreMock.bc.api(orders, { tableName: 'db.orders.list' })
});
```

`bodyMatch` can be a string (substring match) or a regex. As of v1.4.0
the regex is tested against both the raw body and the form-decoded body,
so `\s+` matches both real spaces and `+` (the URL-encoded form of
space). You can write natural-looking SQL regexes without worrying
about encoding.

---

## 9. Body types supported

The mock reads the request body regardless of how it was sent:

| You send | We read it as |
|---|---|
| `init.body` is a `string` | the string verbatim |
| `init.body` is a `URLSearchParams` (used by `core="dbsource"`) | `.toString()` |
| `init.body` is a `FormData` | flattened to URL-encoded form |
| `init.body` is `Blob`/`ArrayBuffer` | empty (binary, can't text-match) |
| `init.body` is a plain object | `JSON.stringify(body)` |
| `fetch(new Request(url, { body }))` | `request.clone().text()` |

`ctx.body` is always a string. `ctx.bodyJSON` parses it as JSON first, then
as `application/x-www-form-urlencoded` if that fails.

---

## 10. Sample datasets

`BasisCoreMock.samples` ships with seven realistic datasets you can use
for training and demos:

| Name | Rows | Notable fields |
|---|---|---|
| `products` | 12 | id, name, brand, sku, price, currency, rating, reviewCount, stock, category, imageUrl, releaseDate, tags |
| `users` | 10 | id, name, email, role, joinedAt, isActive, country |
| `orders` | 8 | id, userId, total, currency, status, placedAt, items |
| `posts` | 8 | id, title, author, publishedAt, tags, excerpt, body |
| `categories` | 11 | id, name, icon, slug |
| `countries` | 12 | id, name, code, region, population |
| `tasks` | 10 | id, title, status, assignee, dueDate, priority |

All product names use the typographic prime character (`″`) for
inches instead of the ASCII double-quote (`"`), so they're safe to drop
into HTML attributes without breaking XML parsing.

You can mutate these in place if you need to simulate writes:

```js
BasisCoreMock.samples.products.push({ id: 99, name: 'New' /* ... */ });
```

…or shallow-copy them if you don't want to share state:

```js
const localProducts = BasisCoreMock.samples.products.slice();
```

---


## 11. Schema and SchemaUploader samples

`BasisCoreMock.useSchemaUploaderSamples()` registers a complete mock surface
for training pages that use `core="schema"` together with
`core="schemauploader"`.

### 11.1. Required loading order

Register these routes before BasisCore loads:

```html
<script src="./BasisCore_Mock_1.js"></script>

<script>
  BasisCoreMock.useSchemaUploaderSamples();
</script>

<script>
  const host = {
    settings: {
      "connection.web.local": window.location.origin
    },
    sources: {}
  };
</script>

<script src="./basiscore-2.39.6.min.js"></script>
```

For edit-mode pages, publish `cms.query` before loading BasisCore:

```js
const host = {
  settings: {
    "connection.web.local": window.location.origin
  },
  sources: {
    "cms.query": [
      { "answerId": "1003" }
    ]
  }
};
```

### 11.2. Registered schema routes

| Scenario | `schemaUrl` |
|---|---|
| Customer Profile | `/schema/customer-profile` |
| Product Catalog | `/schema/product-catalog` |
| KYC Documents | `/schema/kyc-documents` |
| Job Application | `/schema/job-application` |

Each bundled schema includes a file-upload field suitable for the
two-phase uploader flow.

### 11.3. Registered edit-mode parameter routes

| Scenario | `paramUrl` pattern |
|---|---|
| Customer Profile | `/api/customerProfile/params/:id` |
| Product Catalog | `/api/productCatalog/params/:id` |
| KYC Documents | `/api/kycDocuments/params/:id` |
| Job Application | `/api/jobApplication/params/:id` |

The handlers accept `answerId` from the query string and return a
schema-parameter response for `displayMode="edit"`.

### 11.4. Registered answer and blob routes

JSON-answer endpoints:

```text
POST /api/schema/customer-profile/answer
POST /api/catalog/answer
POST /api/kyc/answer
POST /api/hr/application/answer
```

Blob-upload endpoints:

```text
POST /api/schema/customer-profile/blob
POST /api/catalog/blob
POST /api/kyc/blob
POST /api/hr/application/blob
```

The JSON-answer endpoint returns:

```json
{
  "usedforid": 5001,
  "ok": true
}
```

The counter starts at `5001` by default. Override it when registering:

```js
BasisCoreMock.useSchemaUploaderSamples({
  startUsedForId: 9000
});
```

The blob endpoint returns upload metadata such as:

```json
{
  "ok": true,
  "usedforid": "5001",
  "blobid": "21014",
  "uploadtoken": "token-value",
  "filename": "passport.jpg"
}
```

### 11.5. Two-phase upload flow

```text
schema publishes one answer source
→ schemauploader POSTs the JSON answer
→ the answer endpoint returns usedforid
→ schemauploader POSTs File values to the blob endpoint
→ <name>.uploading and <name>.uploaded publish progress
```

`schemauploader` is not a UI renderer and not a batch uploader. Its
`datamembername` should point to one answer source, normally the
`resultSourceId` of the schema command.

### 11.6. Inspecting captured state

After registration, inspect captured answers and uploads with:

```js
const snapshot = BasisCoreMock.schemaUploaderState();

console.log(snapshot.answers);
console.log(snapshot.uploads);
```

The returned object contains deep-cloned arrays:

```js
{
  answers: [
    {
      usedforid: 5001,
      url: "/api/kyc/answer",
      answer: { /* parsed request body */ },
      at: "2026-06-13T10:00:00.000Z"
    }
  ],
  uploads: [
    {
      ok: true,
      usedforid: "5001",
      blobid: "21014",
      uploadtoken: "token-value",
      filename: "passport.jpg"
    }
  ]
}
```

### 11.7. Scope and limitations

The helper only covers the four scenarios listed above. Other
`schemaUrl`, `paramUrl`, answer, or blob paths are not matched
automatically. Unmatched requests pass through to the real network and
may produce `404`, `405`, or `Failed to fetch`.

Register the helper once per page load. Calling it repeatedly adds
duplicate routes and replaces `schemaUploaderState()` with the state
belonging to the latest registration.

---

## 12. Scenarios, latency, and error simulation

### 12.1. Latency

```js
BasisCoreMock.setLatency(800);   // every match waits 800ms
BasisCoreMock.setLatency(0);     // instant (default)
```

### 12.2. Random errors

```js
BasisCoreMock.setErrorRate(0.2); // ~20% of calls return 503
BasisCoreMock.setErrorRate(0);   // disable (default)
```

Routes registered with `skipChaos: true` opt out of random failures —
useful for the auth route in a "10% of calls fail" demo.

### 12.3. Named scenarios

Group a set of routes under a label and switch between them:

```js
BasisCoreMock.scenario('happy-path', function () {
  BasisCoreMock.bcResource('/products', BasisCoreMock.samples.products, {
    tableName: 'api.products.items'
  });
});

BasisCoreMock.scenario('empty-catalog', function () {
  BasisCoreMock.bcResource('/products', [], {
    tableName: 'api.products.items'
  });
});

BasisCoreMock.scenario('flaky-network', function () {
  BasisCoreMock.bcResource('/products', BasisCoreMock.samples.products, {
    tableName: 'api.products.items'
  });
  BasisCoreMock.setLatency(2000);
  BasisCoreMock.setErrorRate(0.3);
});

BasisCoreMock.useScenario('flaky-network'); // switch on demand
```

`useScenario(name)` resets routes, runs the named scenario function, and
clears the event log. The control panel exposes a dropdown to pick
scenarios at runtime.

---

## 13. Control panel

```js
BasisCoreMock.panel({
  title:    'My demo',     // header text
  position: 'bottom-right',// 'top-left' | 'top-right' | 'bottom-left' | 'bottom-right'
  width:    320,
  collapsed: false
});
```

The panel shows:

- The mock layer version
- A live count of intercepted calls
- A scenario picker (if you've defined any)
- Latency and error-rate sliders
- An on/off toggle
- A scrolling log of recent requests with status, URL, and timing

It's intentionally unobtrusive — z-index above your UI, semi-transparent
when not hovered. To omit it entirely, just don't call `panel()`.

---

## 14. Event logging

Every intercepted call (matched or not) emits an event:

```js
BasisCoreMock.onEvent(function (e) {
  console.log(e.method, e.url, '→', e.status, 'in', e.elapsedMs, 'ms');
});
```

Events look like:

```js
{
  url:          'http://localhost:8000/products?_limit=4',
  pathname:     '/products',
  method:       'GET',
  status:       200,
  matched:      true,
  routeUrl:     '/products',
  scenario:     'happy-path',
  body:         '',
  responseBody: '{"sources":[...]}',
  elapsedMs:    5
}
```

Useful for asserting in tests, building your own dev-tools panel, or just
console-tracing when something doesn't render.

---

## 15. Switching to a real backend

When your real API is ready, the cutover is small:

1. Remove the `<script src="./BasisCore_Mock_1.js"></script>` line.
2. Remove all `BasisCoreMock.*()` setup calls.
3. Remove the `BasisCoreMock.panel()` call if you used it.
4. Make sure your real backend returns the same response shape — see §5
   for `core="api"` and §6 for the `dbsource` POST body handling.

If you keep your routes in a separate file (e.g. `mock-routes.js`),
removing it for production is a one-line change. The `<basis>` tags in
your HTML don't change at all.

---

## 16. Template gotchas — read before writing `<face>`

These two issues are not specific to the mock layer, but they affect
every BasisCore template, so we document them here.

### 16.1. Wrap face content in `<script type="text/template">`

BasisCore reads `face.innerHTML` and parses it with a strict XML parser
(`DOMParser` with `application/xml`). The catch: **browsers normalize
void elements during HTML serialization.** Even if you write
`<img src="..." />`, when BasisCore reads back the innerHTML, the
browser returns it as `<img src="...">` — without the trailing `/`. The
strict XML parser then rejects it as malformed and rendering fails.

**The fix: wrap the face content in a single `<script type="text/template">`.**
BasisCore detects this pattern (verified directly in the bundle's
`Element.getXMLTemplate()`) and uses `script.outerHTML` instead, which
preserves the raw text exactly as you wrote it.

```html
<!-- Breaks: browser drops the `/`, XML parse fails on void elements -->
<face>
  <article>
    <img class="thumb" src="@imageUrl@" alt="@name@" />
    <h3>@name@</h3>
  </article>
</face>

<!-- Works: script wrapper preserves raw text -->
<face>
  <script type="text/template">
    <article>
      <img class="thumb" src="@imageUrl@" alt="@name@" />
      <h3>@name@</h3>
    </article>
  </script>
</face>
```

This applies to `<img>`, `<br>`, `<hr>`, `<input>`, `<meta>`, `<link>`,
`<source>`, `<area>`, `<col>`, `<embed>`, `<param>`, `<track>`, `<wbr>`.
The same goes for `<layout>` and `<else-layout>` if they contain any
of these.

**Recommendation:** use the `<script type="text/template">` wrapper
unconditionally for every face/layout. It costs nothing, prevents
this whole class of bugs, and is the canonical BasisCore pattern.

### 16.2. HTML-escape ampersands in URL fields

BasisCore substitutes `@field@` values **verbatim** into the template,
then parses the result with the XML parser. If you put a URL with raw
`&` separators into an attribute, the XML parser sees an entity
reference that doesn't terminate, and you get an `EntityRef: expecting ';'`
error.

```js
// Broken — `&` becomes part of an unterminated entity reference
detailHref: '?category=Audio&page=2&detail=4'

// Works — XML parser accepts `&amp;`, browser decodes it back to `&` on click
detailHref: '?category=Audio&page=2&detail=4'.replace(/&/g, '&amp;')
```

A small helper avoids the boilerplate:

```js
function escapeHref(url) {
  return url.replace(/&/g, '&amp;');
}
```

The same applies to any data field that ends up in an HTML attribute.
For text content (`<span>@name@</span>`), `&` is normally fine, but
`<`, `>`, and stray `]]>` will still break the parser, so consider
escaping any user-generated text:

```js
function escapeText(s) {
  return String(s)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;');
}
```

### 16.3. `</script>` inside a JS template literal

If your route handler builds HTML using a JS template literal, the
browser's HTML parser will end the surrounding `<script>` block at the
first `</script>` it sees — even one that's just a substring inside a
string. To prevent this, escape it as `<\/script>`:

```js
// Broken: this closing tag terminates the OUTER <script>, not the template
container.innerHTML = `
  <basis core="print" datamembername="things">
    <face>
      <script type="text/template">
        <div>@name@</div>
      </script>            <!-- ← ends the outer script too! -->
    </face>
  </basis>
`;

// Fixed:
container.innerHTML = `
  ...
  <\/script>
  ...
`;
```

The backslash is consumed by the JS string parser, so the resulting
string contains a real `</script>` when assigned to `innerHTML`. The
same trick is needed inside comments — yes, `// </script>` will
terminate the script too.

---

## 17. Troubleshooting

### `Uncaught ReferenceError: BasisCoreMock is not defined`

The mock script didn't load before your setup script. Check the script
tag ordering — `BasisCore_Mock_1.js` must come first.

### `<source-name> Added... N Row(s)` but the print never renders

The data loaded fine, but the source ID doesn't match the print's
`datamembername`. See §6.2. For `core="api"`, your response's
`tableName` must equal the print's `datamembername` exactly. For
`core="dbsource"`, it's the basis tag's `name` plus the member's `name`,
e.g. `db.users.list` from `name="db.users"` + `<member name="list">`.

### `<source-name> Added... 1 Row(s)` but you expected many

Your dataset is correct but the response shape is wrong. The most common
case: returning an object directly instead of wrapping it in an array.
The `data` field of each source must always be an array, even for a
single result.

### `In 'host.settings' object, property 'null' not configured!`

A `core="dbsource"` tag is missing its `source` attribute, so the lookup
becomes `host.settings['connection.web.null']` which doesn't exist. Set
`source="..."` on the tag and add a matching `connection.web.<name>`
entry to `host.settings`. See §6.1.

### `Failed to load resource: 501 (Unsupported method ('POST'))`

The mock didn't intercept the POST, so it went to your local dev server,
which doesn't accept POSTs. Possible causes:

1. The mock script loaded after BasisCore — fix the order.
2. The route's `bodyMatch` doesn't match — check the regex and remember
   it now tests both raw and decoded body forms (v1.4.0+).
3. The URL doesn't match — paths are matched against `pathname` only,
   not the full URL. `/db` matches `http://anything/db` but not
   `http://anything/api/db`.
4. The body is a type the mock doesn't recognize — v1.4.1+ handles
   `string`, `URLSearchParams`, `FormData`, plain objects, and `Request`
   instances.

### Pink boxes saying "This page contains the following errors..." inside rendered cards

Your face content has an XML parse error. Either:

1. A void element (`<img>`, `<br>`, etc.) without the `<script type="text/template">`
   wrapper — see §16.1.
2. A raw `&` in an attribute value (usually a URL) — see §16.2.
3. A literal `<`, `>`, or `&` in interpolated text content — escape it
   server-side or in your route handler.
4. A product name or other field with an ASCII `"` that breaks an
   attribute value — replace with `″` (U+2033 PRIME) or escape.

### `@fieldName@` appears literally in the rendered HTML

The placeholder didn't match any field on the row. Check spelling and
case — placeholders are case-sensitive. If your data has `imageURL` you
can't write `@imageUrl@`.

### Routes registered but requests still go to the real network

Run `BasisCoreMock.state()` in the console:

- `enabled: false` — turn it back on with `setEnabled(true)`.
- `routes: []` — your registration code didn't run. Check for errors
  earlier in the console.
- Routes are listed but the request URL doesn't match — log the actual
  request with `onEvent` to see what URL BasisCore used.

### The control panel doesn't appear

If the panel is called before `<body>` exists, it waits for
`DOMContentLoaded` and mounts then — usually fine. If it still doesn't
appear, check that no CSS rule is hiding `#bc-mock-panel` or its
container.


### Schema or edit form returns `404` / `Failed to fetch`

Confirm that the helper runs before BasisCore:

```html
<script src="./BasisCore_Mock_1.js"></script>
<script>
  BasisCoreMock.useSchemaUploaderSamples();
</script>
<script>
  const host = {
    settings: {
      "connection.web.local": window.location.origin
    }
  };
</script>
<script src="./basiscore-2.39.6.min.js"></script>
```

Also confirm that every `schemaUrl`, `paramUrl`, answer URL, and blob URL
matches one of the routes in §11.

### `BasisCoreMock.schemaUploaderState is not a function`

This function is installed by `useSchemaUploaderSamples()`:

```js
BasisCoreMock.useSchemaUploaderSamples();
console.log(BasisCoreMock.schemaUploaderState());
```

### JSON answer succeeds but no file upload occurs

Check that:

1. The schema answer contains a browser `File` object.
2. `schemauploader` has a valid `blob="..."` URL.
3. The blob URL matches a registered POST route.
4. The answer response includes `usedforid`.
5. `datamembername` matches the schema's `resultSourceId`.

A filename, URL, or base64 string is not equivalent to a browser `File`.


### A stale service worker is intercepting requests before the mock

If a previous version of your project registered a service worker, it
will continue to intercept fetches across reloads. Open DevTools →
Application → Service Workers → click **Unregister** for any worker
listed for the current origin, then hard-reload (`Ctrl+Shift+R` /
`Cmd+Shift+R`).

---

## 18. Full API reference

### `BasisCoreMock.route(definition)`

Register a single route. See §8 for the full definition shape. Returns
the route object so you can hold onto it for `removeRoute`.

### `BasisCoreMock.routes(definitions)`

Register many routes at once. `definitions` is an array of route
objects.

### `BasisCoreMock.removeRoute(route)`

Remove a previously registered route.

### `BasisCoreMock.resource(basePath, dataset, opts?)`

Plain REST CRUD scaffold. `opts.idField` (default `'id'`),
`opts.useBcShape` (default `false`), `opts.list` / `opts.show` /
`opts.create` / `opts.update` / `opts.destroy` per-action overrides.

### `BasisCoreMock.bcResource(basePath, dataset, opts)`

BasisCore-shaped GET scaffold. `opts.tableName` is required;
`opts.keyField` defaults to `'id'`. Only handles GET — use `route()` for
write methods that need to return BasisCore-shaped data.

### `BasisCoreMock.bc.api(rows, opts)`

Returns `{ sources: [{ data: rows, options: opts }] }`. `opts.tableName`
is required.

### `BasisCoreMock.bc.apiMulti(members)`

Returns `{ sources: [...] }` from an array of `{ tableName, rows, keyField? }`
objects.


### `BasisCoreMock.useSchemaUploaderSamples(opts?)`

Registers the bundled schema documents, edit-parameter routes, JSON-answer
routes, and blob-upload routes described in §11.

Supported option:

- `startUsedForId` — counter value before the first generated
  `usedforid`; defaults to `5000`.

Returns `BasisCoreMock` for chaining.

### `BasisCoreMock.schemaUploaderState()`

Available after `useSchemaUploaderSamples()` runs. Returns deep-cloned
captured data:

```js
{
  answers: [...],
  uploads: [...]
}
```


### `BasisCoreMock.scenario(name, fn)` / `useScenario(name)`

Define and switch between named groups of routes. Calling
`useScenario` resets all current routes, runs the scenario function, and
clears the event log.

### `BasisCoreMock.setLatency(ms)`

Apply a fixed delay before responding. `0` disables.

### `BasisCoreMock.setErrorRate(rate)`

Probability (0..1) that a matching call is replaced with a 503 error.
Routes with `skipChaos: true` are exempt.

### `BasisCoreMock.setEnabled(bool)`

Pause or resume interception. When disabled, every call passes through
to the real network.

### `BasisCoreMock.onEvent(callback)`

Subscribe to intercepted-call events. Returns an unsubscribe function.
See §14 for the event shape.

### `BasisCoreMock.clearLog()`

Wipe the in-memory event log (visible in the panel).

### `BasisCoreMock.reset()`

Remove all routes, scenarios, and event listeners. Resets latency to 0
and error rate to 0. Leaves `setEnabled` alone.

### `BasisCoreMock.panel(opts?)`

Mount the floating UI. Defers until `<body>` is available. Calling it
twice is a no-op.

### `BasisCoreMock.unpatch()`

Restore the original `window.fetch`. Useful for unit tests that
intentionally talk to the network in a teardown.

### `BasisCoreMock.state()`

Returns a plain object snapshot of the library's state — for debugging
and assertions. Includes routes, scenarios, latency, error rate, enabled
flag, and recent events.

### `BasisCoreMock.samples`

The bundled datasets. See §10. Mutable.

### `BasisCoreMock.version`

Current version string, e.g. `'1.4.1'`.

---

## 19. Limitations

- **`fetch` only.** Calls made via `XMLHttpRequest`, WebSocket,
  `EventSource`, or `Beacon` are not intercepted.
- **No streaming.** Response bodies are always one-shot strings or JSON.
  If your code expects a streaming `ReadableStream`, the mock won't
  reproduce that exactly.
- **Single tab.** State (routes, samples, log) is in-memory in the
  current tab. Use `localStorage` yourself if you want persistence.
- **No authentication simulation.** You can mock a 401 with a custom
  route, but there's no built-in token / session machinery.
- **Fixed schema-helper scope.** `useSchemaUploaderSamples()` only
  registers Customer Profile, Product Catalog, KYC Documents, and Job
  Application. Other schema scenarios require custom routes.
- **Last-write-wins on route conflicts.** If two routes match the same
  request, the most recently registered one wins. Use `bodyMatch` to
  disambiguate routes that share URL+method.
- **Service workers.** A service worker registered by a previous build
  can intercept fetches before the mock does. Unregister it once via
  DevTools → Application → Service Workers.

---

## 20. Changelog

### 1.4.1 (current)

- Added `useSchemaUploaderSamples(opts)` with bundled schema, edit-params,
  JSON-answer, and blob-upload routes for Customer Profile, Product
  Catalog, KYC Documents, and Job Application.
- Added `schemaUploaderState()` to inspect captured answer and upload
  metadata after the helper is registered.
- `readBody` accepts `URLSearchParams` (the body type
  `core="dbsource"` actually sends), `FormData`, plain objects (auto
  JSON), `Blob` / `ArrayBuffer` (skipped), and `Request` instances.
  Earlier versions only handled string bodies, which caused `bodyMatch`
  to fail silently on `dbsource` posts and led to 501 errors when
  requests fell through to the real server.

### 1.4.0

- `bodyMatch` regex tests now apply against the form-decoded body
  too, so `/SELECT .+ FROM users/i` matches `dbsource` posts where space
  is encoded as `+`.
- `ctx.bodyJSON` parses both JSON and `application/x-www-form-urlencoded`
  bodies.

### 1.3.1

- Sample data sanitized: replaced `"` in product names with `″` (U+2033
  PRIME) so they're safe to interpolate into HTML attributes.

### 1.3.0

- Added `bc.api`, `bc.apiMulti`, `bcResource`, and the BasisCore-shaped
  response format.
- Distinguished `core="api"` (tableName is the source id) from
  `core="dbsource"` (tableName is just a label; source id is built from
  `${command.name}.${member.name}`).

### 1.2.0

- Returns the correct `{sources: [{data, options}]}` shape per the
  BasisCore web connection's `i.sources.map(...)` parsing.

### 1.1.0

- Defers panel mount until `<body>` is available.

### 1.0.0

- Initial release: fetch patching, sample datasets, control panel.
