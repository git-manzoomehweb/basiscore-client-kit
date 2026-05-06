# §15 — API Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §15 API Command Attributes](./BasisCore-Complete-Reference-v2.39.6.md#15-api-command-attributes)

This chapter explains **how the `api` command really works in BasisCore Client v2.39.6, how the request is built, how lifecycle hooks can intercept the request and response, how returned JSON becomes one or more BasisCore sources, and what practical constraints you should account for in production**.

This chapter is intentionally deeper than [`02-11-api.md`](./02-11-api.md).
The earlier chapter focuses on **authoring and everyday usage**.
This chapter focuses on the **component internals, request/response flow, hook semantics, data publication rules, and implementation-backed behavior**.

It is most useful when you need to:

- connect BasisCore directly to a REST or HTTP endpoint,
- understand the difference between `api` and [`02-10-dbsource.md`](./02-10-dbsource.md),
- reshape a third-party response into BasisCore-friendly sources,
- debug why a response did not publish a source,
- intercept or replace the request before it is sent,
- publish multiple custom sources from a single response,
- or decide whether to use `api`, [`14-call-command.md`](./14-call-command.md), or manual JavaScript.

This chapter connects closely to:

- [`02-11-api.md`](./02-11-api.md)
- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`04-run-modes.md`](./04-run-modes.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)

---

## What `api` really is

At the markup level, `api` looks simple:

```html
<basis core="api"
       run="atclient"
       url="/api/products"
       method="get"
       name="products">
</basis>
```

Under the hood, the validated v2.39.6 client source implements this through a dedicated **`APIComponent`**.

The best mental model is:

> **`api` is a client-side Fetch-based source command.**
> It performs an HTTP request, converts the returned JSON into `Data` objects, and publishes them into the BasisCore source graph.

That definition matters because `api` is often confused with `dbsource`.
They are not the same subsystem.

- `dbsource` is a **connection-based** source command that delegates transport and request formatting to a configured connection provider.
- `api` is a **direct browser request** command built around the native Fetch API.

So if you already know what plain `fetch(...)` does in JavaScript, `api` will feel familiar.
Its value is not that it invents a new networking model.
Its value is that it **publishes the result as BasisCore sources** and plugs into the same trigger and callback model as the rest of the runtime.

---

## Verified source implementation in v2.39.6

The uploaded client source contains the command at:

```text
src/component/source/APIComponent.ts
```

And the most relevant neighboring runtime pieces are:

```text
src/component/source/APIComponent.ts
src/component/source/SourceComponent.ts
src/component/ElementBaseComponent.ts
src/CallbackArgument.ts
src/data/Data.ts
src/wrapper/SourceWrapper.ts
```

Those files tell us several important things with high confidence:

1. `api` is a **source command**, not a render command.
2. It inherits **`Priority.normal`** from `SourceComponent`.
3. It uses the browser's **native `Request` and `fetch`** pipeline.
4. It supports `OnProcessing` and `OnProcessed` through the shared element base class.
5. It expects **JSON by default**.
6. It publishes either:
   - multiple sources from a `sources` envelope, or
   - one fallback source from the raw JSON payload.

That makes `api` one of the easier commands to reason about because its runtime is small and direct.

---

## High-level execution lifecycle

At runtime, the command behaves like this:

1. read the command attributes,
2. build a browser `RequestInit` object,
3. create a native `Request`,
4. optionally let `OnProcessing` replace the response,
5. otherwise call `fetch(request)`,
6. optionally let `OnProcessed` convert the response into `Data[]`,
7. otherwise parse the response as JSON,
8. convert the result into one or more `Data` objects,
9. wrap each `Data` object in a `Source`,
10. publish those sources into the current context.

That pipeline is the real center of the command.
`api` does **not** render HTML.
It only creates or updates sources.

---

## Initialization and attribute tokens

During construction, `APIComponent` reads tokens for these attributes:

- `url`
- `method`
- `body`
- `name`
- `Content-Type`
- `noCache`

In other words, these are the attributes that are **explicitly validated in the inspected source implementation**.

That means values such as these are legal and useful:

```html
<basis core="api"
       run="atclient"
       url="/api/users/[##cms.query.id##]"
       method="[##config.httpMethod##]"
       body='{"search":"[##filters.search.value##]"}'
       name="user.detail">
</basis>
```

Because these are normal BasisCore tokens, they are resolved at runtime in the current context before the request is made.

---

## Canonical request attributes

The implementation-backed request attributes are:

| attribute | verified role in the client implementation |
|---|---|
| `url` | request URL |
| `method` | HTTP method; uppercased before request creation |
| `body` | raw request body passed into `RequestInit.body` |
| `name` | fallback source id when the response JSON does not contain `sources` |
| `Content-Type` | request header value; defaults to `application/json` |
| `noCache` | when `true`, adds `pragma: no-cache` and `cache-control: no-cache` |
| `triggers` | inherited source-trigger mechanism from `ElementBaseComponent` |
| `OnProcessing` | hook before default fetch execution |
| `OnProcessed` | hook after response is available, before default JSON publication |
| `OnRendering` | inherited generic hook, less central for source commands |
| `OnRendered` | inherited generic hook, less central for source commands |
| `if` | inherited conditional execution |
| `ignoreNullSource` | inherited trigger behavior |
| `events` | inherited event-driven trigger mechanism |

The master reverse-engineered reference also lists `max-age` in the short attribute inventory.
However, in the validated `APIComponent.ts` implementation, **`max-age` is not read or applied by the command itself**.
So you should not treat it as a verified working request-level option for `api` unless you have a project-specific wrapper around it.

---

## Request construction details

The core request-building logic is straightforward.
The command resolves:

- `method`
- `url`
- `body`
- `Content-Type`
- `noCache`

Then it builds:

```ts
const init: RequestInit = {
  method: method,
  body: body,
};
```

After that:

- if `Content-Type` exists, it adds the header,
- otherwise it uses the default `application/json`,
- and if `noCache="true"`, it appends `pragma: no-cache` and `cache-control: no-cache`.

Finally it creates a native browser request:

```ts
const request = new Request(url, init);
```

This tells us a few practical things.

### 1. `body` is passed through as-is

The command does **not** automatically call `JSON.stringify(...)` for you.
If you want to send JSON, you must provide JSON text yourself.

Good:

```html
<basis core="api"
       run="atclient"
       url="/api/users"
       method="post"
       Content-Type="application/json"
       body='{"name":"Sara","role":"admin"}'>
</basis>
```

Not good:

```html
<body="{ name: 'Sara' }">
```

unless your endpoint explicitly expects that exact non-JSON text.

### 2. `Content-Type` defaults to JSON

If you omit `Content-Type`, the command uses:

```text
application/json
```

This is convenient for JSON APIs, but it also means that if you are sending plain text or some custom payload format, you should set the header explicitly.

### 3. `noCache` only adds headers

The command does **not** append a cache-busting query parameter.
It only adds request headers.
So if your environment requires a URL-level cache busting strategy, you must handle that yourself.

### 4. The command does not protect you from invalid method/body combinations

If you set a body on a `GET` request, the component does not strip it first.
That can result in browser-level request errors.
So in practice, use `body` with methods such as `POST`, `PUT`, or `PATCH`, not with `GET` or `HEAD`.

---

## Minimal request examples

### Simple GET

```html
<basis core="api"
       run="atclient"
       url="/api/products"
       method="get"
       name="products">
</basis>
```

### POST JSON

```html
<basis core="api"
       run="atclient"
       url="/api/users"
       method="post"
       Content-Type="application/json"
       body='{"name":"Sara","role":"admin"}'
       name="user.create.response">
</basis>
```

### URL with bindings

```html
<basis core="api"
       run="atclient"
       url="/api/users/[##cms.query.id##]"
       method="get"
       name="user.detail">
</basis>
```

### Triggered reload

```html
<button name="events.fetch" bc-triggers="click" bc-value="null">
  Reload
</button>

<basis core="api"
       run="atclient"
       url="/api/products"
       method="get"
       name="products"
       triggers="events.fetch">
</basis>
```

This pattern is important:
`api` does not need custom JavaScript to become reactive.
It can re-run when another source changes, just like other BasisCore commands.

---

## Source-triggered and event-driven execution

Because `api` inherits from `ElementBaseComponent`, it supports the same trigger and event model used by other commands.

### Source-triggered execution

If you use:

```html
triggers="filters.changed auth.session"
```

then the command re-runs whenever one of those sources is set.

### Event-driven execution

The base component also supports `events`.
For example:

```html
<basis core="api"
       run="atclient"
       url="/api/time"
       method="get"
       name="server.time"
       events="timer.5000">
</basis>
```

This makes the command execute every 5000 milliseconds.

Or:

```html
<basis core="api"
       run="atclient"
       url="/api/reload"
       method="get"
       name="reload.result"
       events="window.focus">
</basis>
```

This re-runs the command when the browser window regains focus.

That capability is often overlooked, but it makes `api` useful for lightweight polling, manual refresh, and event-bound data loading without writing extra JavaScript.

---

## `OnProcessing`: intercepting or replacing the request phase

The `OnProcessing` hook runs **after the `Request` object has been created but before the default `fetch(request)` call is executed**.

The callback argument type in the client source is:

```ts
type APIProcessingCallbackArgument = {
  context: IContext;
  node: Node;
  request: Request;
  response: Promise<Response> | Response;
}
```

That means the hook receives the actual `Request` object.

### What `OnProcessing` is for

Use `OnProcessing` when you want to:

- replace the request URL,
- inject custom fetch logic,
- short-circuit the default request,
- attach custom credentials or headers through your own `fetch(...)`,
- or redirect the request through a different transport strategy.

### Important runtime rule

If your `OnProcessing` callback sets:

```js
args.response = fetch(newRequest)
```

or returns a concrete `Response` / `Promise<Response>` through `args.response`, the component uses that response and **skips the default fetch**.

If you do **not** set `args.response`, the component performs the normal request:

```ts
response = await fetch(request)
```

### Example: request rewrite

```html
<basis core="api"
       run="atclient"
       url="/api/products"
       method="get"
       name="products"
       OnProcessing="rewriteRequest">
</basis>

<script>
async function rewriteRequest(args) {
  const oldRequest = args.request;
  const newUrl = oldRequest.url + '?_ts=' + Date.now();
  const newRequest = new Request(newUrl, {
    method: oldRequest.method,
    headers: oldRequest.headers
  });

  args.response = fetch(newRequest);
}
</script>
```

### Example: custom credentials strategy

```html
<basis core="api"
       run="atclient"
       url="/api/profile"
       method="get"
       name="profile"
       OnProcessing="withCredentialsFetch">
</basis>

<script>
async function withCredentialsFetch(args) {
  args.response = fetch(args.request.url, {
    method: args.request.method,
    headers: args.request.headers,
    credentials: 'include'
  });
}
</script>
```

This is useful because the default component request creation does not expose every fetch option directly as markup attributes.

---

## `OnProcessed`: intercepting the publication phase

The `OnProcessed` hook runs **after a `Response` exists but before the default source publication logic runs**.

The callback argument type in the client source is:

```ts
type APIProcessedCallbackArgument = {
  context: IContext;
  node: Node;
  request: Request;
  response: Response;
  results: Data[];
}
```

This hook is the most powerful part of the command.
It lets you fully control what sources get published.

### What `OnProcessed` is for

Use `OnProcessed` when you want to:

- remap a third-party API payload into BasisCore-friendly rows,
- publish multiple sources from one response,
- rename source ids,
- filter or transform rows before publication,
- preserve only part of a large payload,
- handle non-standard response shapes,
- or enforce your own success/error logic based on HTTP status.

### Critical runtime rule

If `OnProcessed` exists, the component does **not** run its normal JSON-to-source fallback path.
It expects **you** to populate:

```js
args.results
```

with an array of `Data` objects.

If you forget to set `args.results`, the component publishes nothing.
That behavior is important and should be remembered during debugging.

### Example: rename and transform response sources

```html
<basis core="api"
       run="atclient"
       url="data/book.json"
       method="get"
       OnProcessed="mapBookSources">
</basis>

<script>
async function mapBookSources(args) {
  const json = await args.response.json();

  args.results = json.sources.map(x =>
    $bc.util.source.data(
      'my-' + x.options.tableName,
      x.data.map(row => ({
        ...row,
        id: row.id * 10
      })),
      x.options
    )
  );
}
</script>
```

### Example: project an external REST payload into one custom source

```html
<basis core="api"
       run="atclient"
       url="https://reqres.in/api/users"
       method="get"
       OnProcessed="mapExternalUsers">
</basis>

<script>
async function mapExternalUsers(args) {
  const json = await args.response.json();

  args.results = [
    $bc.util.source.data(
      'api.users',
      json.data.map(user => ({
        id: user.id,
        fullName: user.first_name + ' ' + user.last_name,
        email: user.email,
        avatar: user.avatar
      }))
    )
  ];
}
</script>
```

### Example: handle HTTP status explicitly

```html
<basis core="api"
       run="atclient"
       url="/api/orders"
       method="get"
       OnProcessed="safeOrdersResponse">
</basis>

<script>
async function safeOrdersResponse(args) {
  if (!args.response.ok) {
    args.results = [
      $bc.util.source.data('orders.error', [{
        status: args.response.status,
        ok: false
      }])
    ];
    return;
  }

  const json = await args.response.json();
  args.results = [
    $bc.util.source.data('orders.list', json)
  ];
}
</script>
```

This is often a better production pattern than assuming every response is successful JSON.

---

## Default publication logic when `OnProcessed` is absent

If you do not use `OnProcessed`, the component uses a simple built-in rule.

### Mode A — response contains `sources`

If the parsed JSON looks like this conceptually:

```json
{
  "sources": [
    {
      "data": [{ "id": 1, "title": "A" }],
      "options": { "tableName": "book.list" }
    },
    {
      "data": [{ "id": 10, "name": "Fiction" }],
      "options": { "tableName": "book.type" }
    }
  ]
}
```

then the component publishes one source per envelope item.
Each source id is taken from:

```text
x.options.tableName
```

That means the command-level `name` attribute is **not** the final source id in this mode.
The envelope wins.

### Mode B — response does not contain `sources`

If the parsed JSON does not contain a `sources` property, the component creates one fallback `Data` object from the raw JSON value.

The source id becomes:

- the `name` attribute, if present,
- otherwise `cms.api`.

Because `Data` behaves like this internally:

- array → rows are that array,
- object → rows become `[object]`,
- scalar → rows become `[{ value: scalar }]`,

plain JSON is still easy to consume downstream.

### Example: plain object fallback

Response:

```json
{ "id": 12, "name": "Sara" }
```

Markup:

```html
<basis core="api"
       run="atclient"
       url="/api/profile"
       method="get"
       name="profile.data">
</basis>
```

Published source:

```text
profile.data
```

Rows:

```json
[
  { "id": 12, "name": "Sara" }
]
```

### Example: array fallback

Response:

```json
[
  { "id": 1, "title": "Notebook" },
  { "id": 2, "title": "Pen" }
]
```

Published rows are the array items themselves.

---

## Rendering the result

Because `api` only publishes sources, you usually pair it with commands such as `print`, `view`, `list`, or `callback`.

### Render with `print`

```html
<basis core="api"
       run="atclient"
       url="/api/products"
       method="get"
       name="products">
</basis>

<basis core="print" datamembername="products" run="atclient">
  <face>
    <div class="product-row">
      <strong>@title</strong>
      <span>@price</span>
    </div>
  </face>
</basis>
```

### Observe with `callback`

```html
<basis core="callback"
       run="atclient"
       triggers="products"
       method="onProductsChanged">
</basis>

<script>
function onProductsChanged(args) {
  console.table(args.source.rows);
}
</script>
```

This pattern is especially useful during debugging.

---

## Relationship to `dbsource`

Developers often ask when to choose `api` versus `dbsource`.
A practical distinction is:

### Choose `api` when:

- the endpoint is a normal REST or HTTP endpoint,
- you want a direct browser request,
- you are comfortable with JSON,
- you want to use native request/response semantics,
- or you need `OnProcessing` / `OnProcessed` to fully control the exchange.

### Choose `dbsource` when:

- you are using a BasisCore connection provider,
- you need command/member serialization,
- the endpoint is designed around BasisCore transport conventions,
- or you want the richer connection-based loading model.

So a simple rule is:

> use `api` for **plain web APIs**, and use `dbsource` for **BasisCore-style source backends and connection-driven loading**.

---

## Error handling and important production realities

The implementation is intentionally light.
That simplicity is good, but it also means you should understand what the command does **not** do for you.

### 1. No built-in `response.ok` handling

The default implementation does not check `response.ok` before calling `response.json()`.
So HTTP 404 or 500 responses do not automatically become BasisCore error sources.

If your backend may return non-2xx responses or non-JSON bodies, use `OnProcessed` and inspect:

```js
args.response.ok
args.response.status
```

### 2. No automatic retry logic

If the request fails, the command does not retry.
Add your own logic in `OnProcessing` or in the surrounding page behavior.

### 3. No automatic timeout configuration

The command uses normal `fetch`, so any timeout policy must be implemented by your own wrapper logic.

### 4. No automatic JSON serialization

The body is not stringified for you.
Send the exact payload text you need.

### 5. No automatic credentials customization

If you need `credentials: 'include'`, custom fetch modes, or special fetch options, implement them in `OnProcessing`.

### 6. `OnProcessed` fully replaces default publication

If you attach `OnProcessed`, you become responsible for assigning `args.results`.
That is a common reason for “the API ran, but no source appeared.”

---

## Debugging checklist

When an `api` command appears not to work, check the following in order.

### The command never runs

Check:

- `run="atclient"` is present,
- any `if` expression evaluates to true,
- any `triggers` source is actually being published,
- and the command is present in the live DOM.

### The request runs but no source appears

Check:

- whether `OnProcessed` exists,
- whether `args.results` is actually assigned,
- whether the response JSON contains `sources`,
- whether the source names you expect come from `name` or from `x.options.tableName`.

### The source name is not what you expected

Remember:

- `name` only controls the fallback single-source path,
- `sources[*].options.tableName` controls the multi-source path.

### The response is successful in DevTools but the page still fails

Check:

- whether the response body is valid JSON,
- whether the backend returns plain text or HTML unexpectedly,
- whether your `Content-Type` and body format match,
- and whether your `OnProcessed` callback consumes the body more than once.

### You need to inspect the result quickly

Add a temporary callback:

```html
<basis core="callback"
       run="atclient"
       triggers="products profile.data api.users"
       method="debugSource">
</basis>

<script>
function debugSource(args) {
  console.log(args.source.id, args.source.rows);
}
</script>
```

---

## Recommended production patterns

### Pattern 1 — direct JSON API with explicit source name

Use when the response is already clean and you only need one source.

```html
<basis core="api"
       run="atclient"
       url="/api/products"
       method="get"
       name="products">
</basis>
```

### Pattern 2 — external API projection through `OnProcessed`

Use when the response shape is not already BasisCore-friendly.

```html
<basis core="api"
       run="atclient"
       url="https://example.com/users"
       method="get"
       OnProcessed="mapUsers">
</basis>
```

### Pattern 3 — custom fetch policy through `OnProcessing`

Use when you need credentials, extra headers, AbortController logic, or cache-busting.

```html
<basis core="api"
       run="atclient"
       url="/api/secure"
       method="get"
       name="secure.data"
       OnProcessing="secureFetch">
</basis>
```

### Pattern 4 — reactive reloading through triggers

Use when the request should re-run after another command or input changes a source.

```html
<basis core="api"
       run="atclient"
       url="/api/search?q=[##filters.search.value##]"
       method="get"
       name="search.results"
       triggers="filters.search">
</basis>
```

---

## Practical dos and don'ts

### Do

- keep `api` focused on transport and source publication,
- use `OnProcessed` for shape conversion,
- use `OnProcessing` for transport customization,
- pair the command with `print`, `view`, or `callback`,
- and keep source ids predictable.

### Don't

- assume `name` always controls the final published source id,
- assume `OnProcessed` merges with the default parser,
- assume `body` is automatically JSON-serialized,
- assume HTTP errors become structured BasisCore errors automatically,
- or use `api` when your endpoint is really designed for `dbsource` semantics.

---

## Summary

The validated v2.39.6 `api` command is a **small, reliable, Fetch-based source command**.
Its power comes from three things:

1. direct browser HTTP requests,
2. publication into the BasisCore source graph,
3. and two hook points that let you replace both the request phase and the publication phase.

If you remember only one operational rule, remember this:

> **`api` is not primarily a rendering command; it is a source publication command.**
> It becomes useful when the rest of your page listens to the sources it creates.

And if you remember only one debugging rule, remember this:

> **when `OnProcessed` is present, you must assign `args.results`, or nothing will be published.**

That single fact explains a large percentage of “the API ran but no data appeared” issues in real projects.

---

## See also

- [`02-11-api.md`](./02-11-api.md)
- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`04-run-modes.md`](./04-run-modes.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`14-call-command.md`](./14-call-command.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`BasisCore-Complete-Reference-v2.39.6.md`](./BasisCore-Complete-Reference-v2.39.6.md)
