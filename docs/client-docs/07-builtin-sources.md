# §7 — Built-in Auto-Populated Sources

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §7 Built-in Auto-Populated Sources](./BasisCore-Complete-Reference-v2.39.6.md#7-built-in-auto-populated-sources)

This chapter explains **which sources BasisCore Client creates for you automatically at startup, where they come from in the inspected v2.39.6 source, when they exist, what shape they publish, how they are typically consumed in bindings and callbacks, and which implementation details matter in real projects**.

Built-in sources are small, but they are used everywhere:

- query-string driven pages read `cms.query`,
- cookie-aware pages read `cms.cookie`,
- environment-sensitive logic reads `cms.request`,
- and many quick examples use `cms.cms` for date/time output and simple dynamic values.

This chapter connects especially closely to:

- [`01-library-entry-point.md`](./01-library-entry-point.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`04-run-modes.md`](./04-run-modes.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)

---

## What “built-in sources” means in BasisCore Client

In the inspected v2.39.6 client source, the root client context creates a small set of sources automatically during startup.

These are not declared with `<basis core="inlinesource">`.
They are not fetched with `api` or `call`.
They are not provided by your own page markup.
They are created by the runtime itself.

In practice, this gives you a small “ambient context” that is available before your own application-specific sources arrive.

That is useful for:

- reading URL parameters,
- reading browser cookies,
- knowing the current host and port,
- generating simple time-based values,
- quick diagnostics during development,
- and conditional behavior that should work even on pages with no custom startup data.

---

## Where these sources are created

In the uploaded client source, the logic appears in:

`src/context/BasisCoreRootContext.ts`

The constructor does two important things immediately:

1. it reads `window.location.search` and calls `addQueryString(...)`;
2. it calls `addRequestRelatedSources()`.

That means these sources are part of the **root client context bootstrap**, not a late optional plugin.

A simplified view of the logic is:

```ts
const queryString = window.location.search.substring(1);
this.addQueryString(queryString);
this.addRequestRelatedSources();
```

So from an authoring perspective, the mental model is:

- BasisCore starts,
- the root context is created,
- built-in environment sources are published,
- then normal rendering and source consumption begin.

---

## The verified built-in sources in v2.39.6

The inspected source clearly creates the following source names:

| source | purpose | created when |
|---|---|---|
| `cms.query` | URL query-string values | only if the query string is non-empty |
| `cms.cookie` | browser cookies | only if `document.cookie` is non-empty |
| `cms.request` | current host metadata | always |
| `cms.cms` | simple date/time values | always |

This table already reveals an important nuance:

**not all built-in sources are unconditional**.

The master reference lists them together as built-in startup sources, which is correct at a high level, but the inspected implementation shows:

- `cms.query` is only published when the page actually has query parameters;
- `cms.cookie` is only published when at least one cookie is present;
- `cms.request` and `cms.cms` are always published in the client runtime path.

That matters because many examples online assume these sources always exist.
In real code, you should author defensively when the source may legitimately be absent.

---

## `cms.query`

### What it is

`cms.query` is the source created from `window.location.search`.

If the URL is:

```text
https://example.com/page?id=42&type=admin&mode=edit
```

then BasisCore strips the leading `?`, splits the remaining string by `&`, splits each pair by `=`, decodes the value with `decodeURIComponent`, and publishes a single-row source.

Conceptually, the result is:

```json
{
  "id": "42",
  "type": "admin",
  "mode": "edit"
}
```

### When it exists

Only when the query string is not empty.

If `window.location.search` is empty, the inspected source does **not** publish `cms.query` at all.

### Common usage

Use it when you need a page parameter to drive another command.

```html
<basis core="api"
       run="atclient"
       name="user.info"
       url="/api/users/[##cms.query.id##]"
       method="GET">
</basis>
```

You can also use it directly in output bindings.

```html
<div>Mode: [##cms.query.mode##]</div>
```

### Practical caveats

- All values arrive as strings.
- Missing keys are simply absent.
- There is no advanced query parser here for repeated keys, arrays, or nested objects.
- The implementation is intentionally simple.

So if your page relies on more complex query conventions, handle that in your own application logic rather than assuming BasisCore normalizes it for you.

---

## `cms.cookie`

### What it is

`cms.cookie` is created from `document.cookie`.

The implementation splits the cookie string by `;`, then splits each item by `=` and reduces the result into a single object.

Conceptually, a cookie string like this:

```text
session=abc123; theme=dark; last_time=101530
```

becomes approximately:

```json
{
  "session": "abc123",
  " theme": "dark",
  " last_time": "101530"
}
```

### Important implementation detail

The inspected source does **not** trim the cookie key after splitting by `;`.

That means later cookie names may contain a leading space if the browser formats the cookie string with `; ` separators, which is the common browser behavior.

So while the conceptual purpose is clear, the exact runtime object may not be as clean as many developers expect.

If you depend heavily on cookie values, test the actual published shape in your target environment rather than assuming normalized keys.

### When it exists

Only when `document.cookie` is non-empty.

If the browser currently has no cookies for the page, `cms.cookie` is not published.

### Common usage

Reading a cookie with a binding:

```html
<div>Saved token: [##cms.cookie.authToken##]</div>
```

A more defensive pattern is to use it in combination with the `cookie` command or your own application logic when you control naming and defaults.

A simple example from the uploaded project examples writes a cookie based on `cms.cms.time2` and then reads it back:

```html
[##cms.cookie.last_time|(not set)##]
[##cms.cms.time2##]
<basis core="cookie"
       name="last_time"
       value="[##cms.cms.time2##]"
       max-age="55"
       path=""
       run="atclient"></basis>
```

### Practical caveats

- Keys may contain leading spaces depending on cookie formatting.
- Values are raw string fragments after the first `=` split.
- This is convenient for lightweight usage, but it is not a full cookie-management abstraction.

---

## `cms.request`

### What it is

`cms.request` is a small runtime source describing the current browser location environment.

In the inspected source, it is always created with this shape:

```json
{
  "requestId": -1,
  "hostip": window.location.hostname,
  "hostport": window.location.port
}
```

Despite the property name `hostip`, the implementation actually uses `window.location.hostname`, so in normal browser usage this is a **hostname**, not necessarily a literal IP address.

### When it exists

Always, in the inspected client startup path.

### Common usage

It is useful when you need to inspect or display the current environment.

```html
<div>Host: [##cms.request.hostip##]</div>
<div>Port: [##cms.request.hostport##]</div>
```

You may also use it in callbacks or diagnostic views.

```html
<basis core="callback"
       method="logRequestInfo"
       triggers="cms.request">
</basis>

<script>
  function logRequestInfo({ source }) {
    console.log(source.rows[0]);
  }
</script>
```

### Practical caveats

- `requestId` is hardcoded to `-1` in the inspected source.
- `hostip` is a misleading name if you interpret it literally; it is sourced from `window.location.hostname`.
- `hostport` may be an empty string when the page uses the default port for the scheme.

So this source is helpful mainly as a lightweight environment source, not as a full transport/request abstraction.

---

## `cms.cms`

### What it is

`cms.cms` is a simple date/time source generated from a JavaScript `Date` object at startup.

In the inspected source, it publishes:

```json
{
  "date":  "YYYY/MM/DD",
  "time":  "HH:MM",
  "date2": "YYYYMMDD",
  "time2": "HHMMSS",
  "date3": "YYYY.MM.DD"
}
```

This source is often used for:

- quick demo output,
- request cache-busting tokens,
- simple timestamps,
- cookie-writing examples,
- and small bindings where you do not want to introduce a dedicated data source.

### Common usage

```html
<div>Current short time: [##cms.cms.time##]</div>
<div>Compact date: [##cms.cms.date2##]</div>
<div>Compact timestamp: [##cms.cms.time2##]</div>
```

The uploaded examples also use it in “zero configuration” scenarios:

```html
Time is [##cms.cms.time2##]
```

### Important verified caveat in the inspected source

The generated `date`, `date2`, and `date3` fields use:

- `getMonth()` for the month,
- and `getDay()` for the day portion.

In standard JavaScript:

- `getMonth()` returns **0–11**,
- `getDay()` returns **day of week** (`0–6`), not day of month.

So the inspected implementation appears to generate date-like fields using values that do **not** match normal calendar date expectations.

This is a very important practical point.

If you need reliable calendar dates, do not blindly trust `cms.cms.date*` as a production-grade date source without validating the actual output in your environment.

For anything business-critical, prefer one of these approaches:

- provide your own server-side date source,
- generate a custom client-side source yourself,
- or use a dedicated date library in your application layer.

### Another practical nuance

`cms.cms` is a **startup snapshot**, not a live clock.

The inspected root context creates it once during startup. It is not continuously refreshed by the runtime.

So if your page stays open for a long time, `cms.cms.time` does not keep advancing automatically unless your own code republishes a newer source.

---

## How to think about these sources in bindings

All of these sources behave like normal BasisCore sources once published.
That means you can consume them through the usual binding syntax described in [`03-binding-syntax.md`](./03-binding-syntax.md).

Examples:

### In an attribute binding

```html
<basis core="api"
       run="atclient"
       url="/api/orders/[##cms.query.id##]?host=[##cms.request.hostip##]"
       method="GET">
</basis>
```

### In plain HTML with `bc-*` attributes

```html
<input type="text"
       bc-triggers="cms.cms"
       bc-value="[##cms.cms.time2##]" />
```

### In a callback trigger list

```html
<basis core="callback"
       method="onBuiltinsReady"
       triggers="cms.request cms.cms">
</basis>
```

### In a template output

```html
<div>Current environment: [##cms.request.hostip##]:[##cms.request.hostport##]</div>
```

---

## Startup order and debugging expectations

Because these sources are created very early in the client root context, they often appear among the first entries in debug output.

The master reference notes the console patterns:

```text
cms.query Added... 1 Row(s)
cms.cookie Added... 1 Row(s)
cms.request Added... 1 Row(s)
cms.cms Added... 1 Row(s)
```

In practice, the exact set you see depends on whether the conditional sources actually exist.

For example:

- no query string → no `cms.query` line;
- no cookies → no `cms.cookie` line;
- `cms.request` and `cms.cms` should still appear in the normal client bootstrap path.

This makes the built-in sources a useful first checkpoint when you are diagnosing whether BasisCore initialized correctly at all.

---

## Practical authoring guidance

### Use built-in sources for lightweight context, not business data

These sources are ideal for:

- route parameters,
- small UI conditions,
- environment hints,
- quick timestamps,
- and debugging.

They are **not** a replacement for application-specific sources.

### Treat `cms.query` and `cms.cookie` as optional

Because the inspected implementation publishes them conditionally, your markup should not assume they always exist.

### Be careful with `cms.cms` in production logic

It is convenient, but in the inspected source it is clearly not a full date/time service.
The verified `getMonth()` / `getDay()` implementation detail is too important to ignore.

### Prefer explicit custom sources for critical workflows

If a value affects pricing, authorization, scheduling, or persistence, publish your own source and use that as the system of record.

---

## Verified limitations and non-goals

Based on the inspected v2.39.6 client source, this built-in source system does **not** try to provide:

- typed query parsing,
- normalized cookie parsing,
- continuously updated time values,
- locale-aware date formatting,
- request headers,
- request body metadata,
- protocol-level connection details,
- or full browser/environment introspection.

It is intentionally small and pragmatic.

That simplicity is useful, but it also means authors should avoid over-interpreting these sources as a full runtime context API.

---

## Summary

The built-in sources in BasisCore Client provide a lightweight runtime context immediately after startup:

- `cms.query` for URL parameters,
- `cms.cookie` for browser cookies,
- `cms.request` for current host information,
- `cms.cms` for simple date/time strings.

They are convenient, widely useful, and easy to bind against.
But the inspected v2.39.6 implementation also shows important nuances:

- `cms.query` and `cms.cookie` are conditional,
- `cms.request.hostip` is really the hostname,
- `cms.cms` is a startup snapshot,
- and the inspected date-generation logic should be treated carefully in production.

Used with those caveats in mind, these built-in sources are a valuable part of the BasisCore authoring model.
