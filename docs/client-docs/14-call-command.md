# §14 — Call Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §14 Call Command Specifics](./BasisCore-Complete-Reference-v2.39.6.md#14-call-command-specifics)

This chapter explains **how the `CallComponent` really works in BasisCore Client v2.39.6, how a `<basis core="call">` element is converted into a fragment request, how the request payload differs between `POST` and non-`POST` execution, how the returned markup is inserted and reprocessed, and which practical limitations you should account for in production markup**.

This chapter is intentionally deeper than the earlier [`02-13-call.md`](./02-13-call.md) command chapter.
The earlier chapter focuses on **authoring the `call` command safely**.
This chapter focuses on the **component internals, request-shaping rules, runtime flow, fragment processing model, and verified implementation constraints**.

It is especially relevant when you need to:

- build a page from reusable external fragments,
- understand why `call` executes earlier than most render commands,
- know exactly which attributes are forwarded in a request,
- debug fragment-loading failures,
- decide when to use `call` instead of [`15-api-command.md`](./15-api-command.md),
- reason about nested fragment composition,
- or understand why some GET-style expectations do not behave like a traditional query-string request in the inspected client implementation.

This chapter connects closely to:

- [`02-13-call.md`](./02-13-call.md)
- [`02-11-api.md`](./02-11-api.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`04-run-modes.md`](./04-run-modes.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`11-component-priority.md`](./11-component-priority.md)
- [`15-api-command.md`](./15-api-command.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)

---

## What the call subsystem really is

At the markup level, BasisCore exposes fragment loading through the `call` command.
Under the hood, the validated v2.39.6 client source implements that behavior through **`CallComponent`**.

The best mental model is not:

> “`call` is just an HTML include.”

The better mental model is:

> **`CallComponent` is a high-priority fragment loader that builds a request from command attributes, fetches external markup, replaces its own render range with that markup, and then runs BasisCore processing on the returned nodes.**

That last step is what makes the command powerful.
A plain include system usually stops after text insertion.
`CallComponent` continues by turning the loaded fragment into **active BasisCore content**.

So when a `call` succeeds, the returned fragment can contain:

- additional `<basis>` commands,
- bindings such as `[##...##]`,
- nested `call` commands,
- layout fragments,
- reusable template blocks,
- or command trees that publish sources and render data.

That makes `call` foundational for modular page composition.

---

## Verified source structure in v2.39.6

The uploaded client source shows the component at:

```text
src/component/collection/CallComponent.ts
```

The most important related runtime pieces are:

- `CallComponent.ts`
- `RootContext.ts`
- `WebConnectionOptions.ts`
- `ComponentCollection.ts`
- `CommandComponent.ts`
- `UtilWrapper.ts` / `$bc.util`

That source layout already tells you something important:

1. `CallComponent` owns command-level request preparation,
2. the active context owns page loading,
3. connection options own transport behavior,
4. and the component collection reprocesses returned nodes.

So `call` is not a one-class feature.
It is a small but important pipeline across **component → context → connection → DOM reprocessing**.

---

## High-level lifecycle

The validated runtime flow of `CallComponent` is:

1. initialize tokens for `url`, `pagesize`, `method`, and `file`,
2. capture the command element’s `outerHTML` as a tokenized string,
3. resolve the final HTTP method,
4. build request parameters based on that method,
5. load the page through `context.loadPageAsync(...)`,
6. convert the returned markup string into DOM content,
7. replace the command range with the new content,
8. resolve a fresh `ComponentCollection`,
9. process the returned child nodes as BasisCore content.

That means the fragment becomes part of the current live render tree.

---

## Initialization phase

During `initializeAsync()`, the component stores tokens for:

- `url`
- `pagesize`
- `method`
- `file`
- and the current node’s `outerHTML`

The source code is explicit:

```ts
this.urlToken = this.getAttributeToken("url");
this.pageSizeToken = this.getAttributeToken("pagesize");
this.methodeToken = this.getAttributeToken("method");
this.fileToken = this.getAttributeToken("file");
this.contentToken = this.node.outerHTML.ToStringToken(this.context);
```

This matters for two reasons.

First, `call` supports normal token-based attribute resolution, so values such as these are legal:

```html
<basis core="call"
       file="[##cms.query.section##].html"
       method="[##config.loaderMethod##]">
</basis>
```

Second, the component captures **its own outer markup** as input for non-`POST` execution.
That is a very specific behavior and it explains why the runtime can forward a full `command` payload to the server.

---

## Priority and why it matters

The validated source sets:

```ts
readonly priority: Priority = Priority.high;
```

This is one of the most important design decisions in the component.

Why?
Because a fragment loader should generally run **before later render consumers** that depend on the loaded markup being present.

In practical terms, this makes `call` suitable for:

- loading a shell fragment before child commands render,
- injecting shared headers or toolbars early,
- building nested layouts in stages,
- and ensuring returned fragments are available before lower-priority renderable commands execute inside them.

You should think of `call` as a **structure-first command**.
It helps create the render surface that later commands will use.

---

## Final method resolution

When `runAsync()` executes, the component resolves:

- `filename`
- `methodValue`
- `url`

It then computes the final HTTP method like this:

```ts
const method = (
  methodValue ?? this.context.options.getDefault<string>("call.verb")
).toUpperCase() as HttpMethod;
```

So the final rule is:

- if `method` is present on the command, use it,
- otherwise use the configured default call verb from host options.

This means `call` is directly shaped by host configuration and should be documented together with [`06-host-configuration.md`](./06-host-configuration.md).

A typical setup looks like this:

```html
<script>
const host = {
  settings: {
    "default.call.verb": "GET",
    "connection.web.callcommand": "/fragments/"
  }
};
</script>
```

---

## Request construction model

The request construction logic is the most useful part of the inspected implementation.
The component uses **two different payload strategies** depending on whether the final method is `POST`.

### Reserved attributes

The component keeps this internal list:

```ts
private defaultAttributeNames = ["core", "run", "file", "method", "pagesize"];
```

These attributes are treated as control metadata and are **not** forwarded as custom request parameters in the `POST` branch.

### POST branch

If the final method is `POST`, the component creates an empty parameter object and iterates through all element attributes.
Every attribute that is **not** in the reserved list is forwarded after token resolution.

That means this markup:

```html
<basis core="call"
       run="atclient"
       file="user-list.html"
       method="POST"
       userId="42"
       role="admin"
       section="active">
</basis>
```

produces a parameter object conceptually similar to:

```js
{
  userId: "42",
  role: "admin",
  section: "active"
}
```

This is a very convenient authoring model for fragment endpoints that accept form-style parameters.

### Non-POST branch

If the final method is anything other than `POST`, the component builds a fixed object with these fields:

```ts
{
  fileNames: filename,
  dmnid: this.context.options.getDefault("dmnid"),
  siteSize: pageSize ?? "0",
  command: command,
}
```

This is one of the strongest verified behaviors in the v2.39.6 source.
It means a non-`POST` `call` request is not shaped as “all my element attributes become request data.”
Instead, it follows a predefined fragment-loading contract.

That contract assumes a server side that understands:

- `fileNames`
- `dmnid`
- `siteSize`
- `command`

So if your backend expects arbitrary query-string parameters for GET, that expectation may not match the current client implementation.

---

## A very important validated limitation

The inspected `WebConnectionOptions.xmlAjax()` implementation contains a TODO block showing that GET parameters are **prepared** but are **not currently appended to the request URL** in that path.

The relevant code is effectively:

```ts
if (httpMethod === "GET") {
  // TODO:not work on send command send as query string. must edit
  // if (query) {
  //   const separator = requestUrl.includes("?") ? "&" : "?";
  //   requestUrl += `${separator}${query}`;
  // }
}
```

This is important enough to state plainly:

> In the inspected v2.39.6 client source, GET-style `call` parameters are not implemented as a normal query-string append in `xmlAjax()`.

So for production usage, you should not assume that a non-`POST` `call` behaves like a browser-style `GET ?a=1&b=2` request.
If your fragment endpoint depends on traditional GET query strings, validate the real behavior in your environment before relying on it.

From a practical standpoint, **`POST` is usually the safer choice** when you need predictable parameter transport.

---

## How the URL is chosen

`CallComponent` does not itself implement connection routing.
It simply passes the resolved `filename`, `parameters`, `method`, and optional `url` into:

```ts
this.context.loadPageAsync(filename, parameters, method, url)
```

In `RootContext`, the rule is:

```ts
const provider = url
  ? new WebConnectionOptions(url, url)
  : this.connections.getConnection("callcommand");
```

This has two important consequences.

### 1. The default provider is `callcommand`

If `url` is not supplied, BasisCore resolves the connection named `callcommand` from host settings.
That is why this host configuration matters:

```js
settings: {
  "connection.web.callcommand": "/fragments/"
}
```

### 2. `url` bypasses the named connection lookup

If `url` is supplied on the command, the runtime creates a new `WebConnectionOptions(url, url)` directly.

So this markup:

```html
<basis core="call"
       run="atclient"
       url="https://example.com/fragments/"
       file="menu.html">
</basis>
```

bypasses the configured `callcommand` connection and uses the explicit URL path.

This is useful for exceptions and targeted overrides.

---

## What the command does after the response arrives

Once the request succeeds, `CallComponent` performs four major actions.

### 1. Convert the returned string to DOM content

```ts
const content = $bc.util.toNode(result);
```

So the component expects the response to be **markup**, not JSON.

### 2. Capture the returned child nodes

```ts
const childNodes = [...content.childNodes];
```

### 3. Replace the current command range

```ts
this.range.setContent(content);
```

This removes the visual placeholder range previously owned by the `call` command and replaces it with the returned fragment.

### 4. Reprocess the returned nodes

```ts
this.collection = this.container.resolve(ComponentCollection);
await this.collection.processNodesAsync(childNodes);
```

This step is what turns the loaded fragment into active BasisCore content.
It is the reason you can place commands inside the returned markup and expect them to run.

---

## Why `call` can load active BasisCore markup

Because returned child nodes are pushed through `ComponentCollection.processNodesAsync(...)`, the loaded fragment is not treated as inert HTML.

That means a response such as this is meaningful:

```html
<div class="toolbar">Toolbar</div>
<basis core="api" run="atclient" name="products" url="/api/products">
  <member name="items" />
</basis>
<basis core="print" datamembername="products.items">
  <layout>
    <ul>@child</ul>
  </layout>
  <face>
    <li>@name</li>
  </face>
</basis>
```

When returned by `call`, that fragment is inserted and then processed as a command tree.
This is exactly why `call` is useful for composable UI architecture.

---

## When to use `call` instead of `api`

A simple rule helps here.

Use **`call`** when the server returns **markup that should become part of the render tree**.

Use **`api`** when the server returns **structured data that should become a source**.

### Good `call` use cases

- shared headers, menus, and footers,
- modular page sections,
- server-generated markup fragments,
- nested layout composition,
- loading a fragment that itself contains BasisCore commands.

### Good `api` use cases

- loading rows into a source,
- returning JSON data,
- calling REST endpoints,
- feeding `print`, `view`, `tree`, or `schema` from structured results.

If you find yourself forcing `call` to behave like a JSON source, you are probably using the wrong command.

---

## Safe authoring patterns

### Pattern 1 — Shared layout fragment

```html
<basis core="call"
       run="atclient"
       file="layout/header.html">
</basis>
```

Use this when the fragment is static or mostly static and the default `callcommand` connection is configured.

### Pattern 2 — Parameterized `POST` fragment request

```html
<basis core="call"
       run="atclient"
       file="widgets/user-card.html"
       method="POST"
       userId="[##cms.query.id##]"
       compact="true">
</basis>
```

Use this when the server should return a markup fragment customized by request parameters.

### Pattern 3 — URL override

```html
<basis core="call"
       run="atclient"
       url="https://cdn.example.com/fragments/"
       file="promo/banner.html">
</basis>
```

Use this when one fragment should load from a different base URL than the default connection.

### Pattern 4 — Nested composition

A loaded fragment can itself contain another `call`.
That is useful when building pages from layered reusable pieces.
Just use it carefully so the dependency tree stays understandable.

---

## Patterns to avoid

### Avoid treating `call` as a generic query-string loader

Because the validated `GET` transport path contains an unfinished query-string append, do not assume arbitrary GET parameters will be encoded into the URL in the normal way.

### Avoid using `call` for primary data loading

If the goal is to publish a source from JSON, prefer `api`.
It is clearer, more predictable, and closer to the intended data-loading model.

### Avoid overloading one fragment with too much business logic

A `call` fragment can contain many nested commands, but that does not always mean it should.
Large opaque fragments become hard to debug because the loading boundary hides the composition details.

### Avoid undocumented connection assumptions

In the inspected client source, `CallComponent` does **not** read a `connection` attribute as part of its verified behavior.
So if your markup style historically uses something like:

```html
<basis core="call" connection="local" ...>
```

be careful.
That is **not** supported by the validated `CallComponent.ts` logic itself.
Base your documentation and production assumptions on `url` plus the configured `callcommand` connection unless your environment adds extra behavior outside the inspected client source.

---

## Error behavior and debugging approach

The transport layer for page loading eventually goes through `XMLHttpRequest` in `WebConnectionOptions.xmlAjax()`.
The validated implementation rejects on:

- non-2xx HTTP status,
- network error,
- request timeout.

This means a failed `call` usually surfaces as a transport failure rather than a soft render warning.

A practical debugging workflow is:

1. verify the resolved `file` value,
2. verify the final method,
3. verify the `connection.web.callcommand` host setting,
4. verify whether `url` is overriding the connection,
5. inspect the server response text,
6. confirm the response is markup rather than JSON,
7. confirm the returned markup is valid enough to be converted into DOM nodes,
8. then inspect any nested command failures inside the loaded fragment.

A common mistake is stopping at “the request succeeded.”
For `call`, success means more than transport success.
The fragment must also be valid and processable as DOM and, potentially, as BasisCore content.

---

## Disposal behavior

`CallComponent` stores the `ComponentCollection` it used for the returned fragment and disposes it later:

```ts
public async disposeAsync(): Promise<void> {
  await this.collection?.disposeAsync();
  return super.disposeAsync();
}
```

This matters in dynamic interfaces.
If a `call` command is rerendered or removed, the runtime attempts to dispose the component collection created for its fragment.
That is part of why `call` can safely host active nested commands.

---

## Practical mental model for medium-to-advanced JavaScript developers

If you come from a JavaScript component mindset, a useful analogy is this:

- `api` behaves more like **fetching data into state**,
- `call` behaves more like **loading a remote template or remote component fragment**,
- and the returned fragment is then recursively hydrated by the BasisCore runtime.

That is not exactly React, Vue, or server-side include behavior.
But it is close enough to guide your architectural decisions.

The key difference is that BasisCore does not stop at “render the response string.”
It **re-enters its own processing pipeline** for the loaded nodes.

---

## Example: practical modular page shell

```html
<script>
const host = {
  settings: {
    "default.call.verb": "POST",
    "connection.web.callcommand": "/fragments/"
  }
};
</script>

<basis core="call"
       run="atclient"
       file="layout/header.html"
       tenant="[##cms.query.tenant##]">
</basis>

<main class="dashboard-shell">
  <basis core="call"
         run="atclient"
         file="dashboard/summary.html"
         method="POST"
         userId="[##cms.query.userId##]"
         siteMode="admin">
  </basis>
</main>
```

In this design:

- the page shell is assembled from fragments,
- request shaping stays simple,
- each fragment can contain additional BasisCore commands,
- and the architecture remains easier to split and maintain than one large page file.

---

## Practical rules to remember

1. **Use `call` for markup fragments, not for primary structured data loading.**
2. **Treat `POST` as the safer path when you need predictable parameter transport.**
3. **Remember that `call` runs early because it has high priority.**
4. **Expect the returned fragment to be processed as BasisCore content, not inserted as inert text.**
5. **Configure `connection.web.callcommand` carefully when `url` is not provided.**
6. **Do not rely on a `connection` attribute unless your environment adds custom behavior beyond the validated source.**
7. **Validate GET parameter behavior in your actual environment before building around it.**

---

## Summary

`CallComponent` in BasisCore Client v2.39.6 is best understood as a **high-priority fragment loader and reprocessor**.
It resolves a small set of command attributes, constructs a request using one of two payload strategies, loads markup through the page-loading context, replaces its own render range with the returned fragment, and then hands the returned nodes back to the BasisCore pipeline.

That makes `call` one of the core building blocks for modular BasisCore page architecture.
But the inspected implementation also shows real constraints, especially around non-`POST` transport expectations.
So the strongest production strategy is to use `call` deliberately, keep fragment boundaries clear, prefer `POST` when parameters matter, and use `api` whenever your real goal is structured data rather than markup composition.
