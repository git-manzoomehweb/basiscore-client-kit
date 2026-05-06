# §2.12 — `cookie` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §2 The 18 Core Commands / Data sources](./BasisCore-Complete-Reference-v2.39.6.md#2-the-18-core-commands-ioc-registered)

This chapter explains **what the `cookie` command actually does in BasisCore Client v2.39.6, which attributes are truly supported by the inspected client source, how it relates to the built-in `cms.cookie` source, and how to use it safely in production-oriented client-side work**.

At a glance, `cookie` is one of the smallest commands in the client bundle.
It is a **browser-side cookie writer**.

That short description matters, because developers may incorrectly expect it to behave like a full cookie management subsystem.
In the inspected v2.39.6 source, it is much narrower than that:

- it reads a few attributes,
- builds a cookie string,
- and assigns that string to `document.cookie`.

It does **not** fetch remote data, does **not** publish a new data source by itself, does **not** parse cookies for you during execution, and does **not** expose a rich option model.

Related chapters:

- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`02-09-inlinesource.md`](./02-09-inlinesource.md)
- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`02-11-api.md`](./02-11-api.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`04-run-modes.md`](./04-run-modes.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`07-builtin-sources.md`](./07-builtin-sources.md)
- [`09-context-source-api.md`](./09-context-source-api.md)

---

## What `cookie` is for

Use `cookie` when you want BasisCore markup to write a browser cookie declaratively.

Typical use cases include:

- storing a lightweight preference,
- remembering a recently selected value,
- persisting a short-lived client-side token,
- writing a value that should survive page refreshes,
- or updating a cookie whenever another BasisCore source changes.

A good mental model is this:

> `cookie` is a **declarative wrapper around `document.cookie = ...`**.

That is the right way to think about it in v2.39.6.
If you keep the scope that narrow, the command becomes easy to use correctly.

---

## What the validated v2.39.6 client source actually shows

The inspected client source contains a dedicated `CookieComponent` class.
Its implementation is extremely small and very clear.

Conceptually, the command does this on each execution:

1. reads `name`,
2. reads `value`,
3. reads `max-age`,
4. reads `path`,
5. builds a cookie string beginning with `name=value`,
6. optionally appends `;max-age=...`,
7. optionally appends `;path=...`,
8. and writes the final string into `document.cookie`.

That behavior leads to several high-confidence conclusions:

- `cookie` is a **client-only browser command in practice**,
- the command is fundamentally a **write operation**,
- the supported attribute surface is intentionally small,
- and the real browser handles final cookie storage rules, path rules, expiry rules, and policy restrictions.

This also means the command should not be documented as a generic cookie abstraction.
It is a focused convenience command built on top of the native browser cookie mechanism.

---

## Minimal example

A minimal example looks like this:

```html
<basis core="cookie"
       run="atclient"
       name="last_time"
       value="[##cms.cms.time2##]"
       max-age="55"
       path="/">
</basis>
```

When the command runs, it writes a cookie similar to:

```text
last_time=153045;max-age=55;path=/
```

The exact final behavior still depends on the browser, current origin, and cookie policy.
But from BasisCore’s point of view, that is the whole job.

---

## Verified supported attributes

In the inspected v2.39.6 client source, the command explicitly reads these attributes:

- `name`
- `value`
- `max-age`
- `path`

That means these are the attributes you should treat as **validated** for this version.

### `name`

The cookie key.
This is effectively required.
The source code calls `name.trim()`, so a missing or invalid `name` is not something you should rely on BasisCore to handle gracefully.

Example:

```html
<basis core="cookie"
       run="atclient"
       name="theme"
       value="dark">
</basis>
```

### `value`

The cookie value.
If the evaluated value is empty or missing, the command falls back to an empty string.

Example:

```html
<basis core="cookie"
       run="atclient"
       name="customerId"
       value="[##session.user.id##]">
</basis>
```

### `max-age`

Optional cookie max-age in seconds.
If provided, the command appends `;max-age=<value>` to the final cookie string.

Example:

```html
<basis core="cookie"
       run="atclient"
       name="searchMode"
       value="advanced"
       max-age="3600">
</basis>
```

### `path`

Optional cookie path.
If provided and non-empty, the command appends `;path=<value>`.

Example:

```html
<basis core="cookie"
       run="atclient"
       name="wizardStep"
       value="3"
       path="/account">
</basis>
```

---

## What is **not** validated in the inspected source

This is one of the most important parts of the chapter.

The inspected `CookieComponent.ts` does **not** read or append attributes for:

- `domain`
- `expires`
- `secure`
- `SameSite`
- `HttpOnly`
- `priority`
- `partitioned`

So although broader browser cookie discussions may mention these concepts, they are **not part of the validated attribute surface of the BasisCore v2.39.6 `cookie` command** in the uploaded client source.

That does not automatically prove they are impossible in every environment or custom extension.
It only means they are **not implemented by the inspected command class** and should not be presented as native command features in this documentation set.

Two especially important consequences:

### 1) No `HttpOnly`

`HttpOnly` cookies cannot be created from JavaScript anyway.
That is a browser/platform rule, not just a BasisCore limitation.

So `cookie` should never be used as if it could create server-grade secure session cookies.

### 2) No validated `SameSite` or `secure` support through the command

If your application needs strict modern cookie policy control, do not assume the command covers it.
In that case, server-issued cookies are usually the safer architecture.

---

## Practical examples from the uploaded client source

The uploaded BasisCore client source includes several cookie command examples.
They are useful because they show the intended usage pattern directly from the project source.

### Example 1 — simple value write

From the example set, the basic pattern is:

```html
[##cms.cookie.last_time|(not set)##]
[##cms.cms.time2##]

<basis core="cookie"
       name="last_time"
       value="[##cms.cms.time2##]"
       max-age="55"
       path=""
       run="atclient">
</basis>
```

This demonstrates a very common pattern:

- display the previous cookie-backed value,
- compute a new value from a built-in source,
- then write the new cookie.

It is a good starter example, but it also exposes an important behavior explained later in this chapter: `cms.cookie` is not automatically refreshed by the `cookie` command itself.

### Example 2 — write from another client-side source

Another source example uses a custom local source:

```html
Now cookie is : [##local.cookie.value|()##]

<basis core="cookie"
       name="lid"
       value="[##local.cookie.value##]"
       max-age="55"
       path=""
       run="atclient">
</basis>

<script>
  $bc.setSource("local.cookie", 345);
</script>
```

This shows that `cookie` works well when the value comes from a source you publish in JavaScript.

This is often cleaner than writing custom `document.cookie = ...` code in every component or page.

### Example 3 — dynamic updates using triggers

The example pack also includes a dynamic pattern:

```html
<basis core="cookie"
       name="last_time"
       value="[##data.time.value|(none)##]"
       max-age="55"
       path=""
       run="atclient"
       triggers="data.time">
</basis>

<script>
  function setTimeSource() {
    const date = new Date();
    $bc.setSource("data.time", date.getUTCMilliseconds());
  }

  setTimeSource();
  setInterval(setTimeSource, 2000);
</script>
```

This example is particularly useful because it shows how `cookie` can participate in the wider BasisCore source-driven update model.

The command itself is just a cookie writer, but when combined with source bindings and trigger-driven reruns, it becomes a simple persistence endpoint for changing client-side values.

---

## Relationship with `cms.cookie`

This is the most important operational detail in the entire chapter.

BasisCore Client v2.39.6 creates a built-in source called `cms.cookie` during root-context initialization.
In the inspected source, that happens by reading `document.cookie`, splitting it, and publishing the parsed result as a normal BasisCore source.

That means `cms.cookie` is a **startup snapshot of the browser cookies visible at that moment**.

This is a subtle but very important distinction:

> The `cookie` command writes to `document.cookie`, but the inspected command does **not** publish an updated `cms.cookie` source by itself.

So you should not assume this sequence is automatically reactive:

1. `cookie` command writes a new cookie,
2. `cms.cookie` instantly changes everywhere,
3. all templates bound to `cms.cookie` update automatically.

That behavior is **not** validated by the inspected source.

### Practical implication

If you need a fully reactive in-memory value, keep the primary truth in a normal BasisCore source such as:

```text
ui.preference
```

and treat the cookie as persistence.

For example:

```html
<basis core="cookie"
       run="atclient"
       name="theme"
       value="[##ui.preference.theme##]"
       max-age="86400"
       path="/"
       triggers="ui.preference">
</basis>
```

Then your UI continues to react to `ui.preference`, while the cookie stores the value for later visits.

This is usually a more reliable architecture than trying to treat `cms.cookie` as a live state store.

---

## A good production mental model

For daily engineering work, use this model:

- `cms.cookie` = **cookie snapshot available to the page context**
- `cookie` command = **declarative browser write**
- normal BasisCore source = **reactive application state**

That separation keeps your page logic clear.

### Good usage pattern

1. keep interactive UI state in a normal source,
2. render from that source,
3. write the value into a cookie for persistence,
4. optionally read the cookie during initial bootstrap and seed your application source.

That architecture is easier to debug and usually behaves more predictably.

---

## Useful patterns

### Pattern 1 — persist a selected language

```html
<basis core="cookie"
       run="atclient"
       name="lang"
       value="[##ui.lang.value##]"
       max-age="2592000"
       path="/"
       triggers="ui.lang">
</basis>
```

Use this when:

- the language selection changes in the UI,
- you want that choice to survive a refresh,
- but your actual reactive rendering still comes from `ui.lang`.

### Pattern 2 — remember a view mode

```html
<basis core="cookie"
       run="atclient"
       name="catalog_view"
       value="[##catalog.mode.value##]"
       max-age="86400"
       path="/catalog"
       triggers="catalog.mode">
</basis>
```

Use this when only one section of the site needs the cookie.
The narrower `path` can help reduce unintended cross-page use.

### Pattern 3 — store a lightweight identifier

```html
<basis core="cookie"
       run="atclient"
       name="customer_ref"
       value="[##session.customer.ref##]"
       max-age="600"
       path="/">
</basis>
```

This can be reasonable for short-lived, low-sensitivity client hints.
It is **not** a substitute for secure server session handling.

---

## What `cookie` does **not** do

The command becomes much easier to use when you stay clear about its boundaries.

It does **not**:

- create a BasisCore source from the cookie value,
- refresh `cms.cookie` on its own,
- parse JSON for you,
- encode or decode complex values,
- manage secure cookie policy,
- delete cookies through a dedicated API,
- or provide browser-independent guarantees beyond the normal cookie mechanism.

If you need any of those capabilities, you should add them at a higher layer.

For example:

- publish your own source with `$bc.setSource(...)`,
- normalize data with `callback` or JavaScript,
- or delegate secure cookie management to the server.

---

## Deleting or clearing a cookie

There is no special delete attribute in the inspected command.
But because the command exposes `max-age`, you can still model a removal pattern in the normal browser way by setting the value to empty and using a zero or negative max-age.

Example:

```html
<basis core="cookie"
       run="atclient"
       name="theme"
       value=""
       max-age="0"
       path="/">
</basis>
```

This is a reasonable practical pattern, but note the distinction:

- the browser decides final cookie removal behavior,
- BasisCore simply writes the cookie string.

So this is a **browser cookie pattern used through BasisCore**, not a special built-in delete feature of the command.

---

## Binding and triggers

Like other BasisCore commands, `cookie` becomes more useful when its attributes are bound to dynamic values.

Example:

```html
<basis core="cookie"
       run="atclient"
       name="filters"
       value="[##ui.filters.serialized##]"
       max-age="1800"
       path="/search"
       triggers="ui.filters">
</basis>
```

In this pattern:

- `ui.filters` is your reactive application source,
- `cookie` persists the current serialized state,
- the cookie write happens whenever the source-driven rerun occurs.

This is often the cleanest way to make a UI preference survive navigation or refresh.

---

## Encoding considerations

The command simply writes the `value` string it receives.
That means **value preparation is your responsibility**.

If your value can contain characters that are awkward for cookie storage, you should normalize it before writing.

For example, instead of storing a raw object-like string directly, store a simple encoded representation from JavaScript or from a controlled source.

A safe engineering habit is:

- keep cookie values small,
- keep them simple,
- avoid storing large structured payloads,
- and avoid putting sensitive information into client-writable cookies.

---

## Security and architecture guidance

The `cookie` command is convenient, but it should be used with discipline.

### Good uses

- UI preferences
- non-sensitive mode flags
- short-lived client hints
- simple persistence of view selections

### Risky or incorrect uses

- authentication secrets
- sensitive personal data
- privileged session state
- anything that should only be set by a trusted server

Because this command is client-side and based on `document.cookie`, it should be treated as a convenience mechanism for low-risk client persistence, not as a secure session platform.

---

## Debugging checklist

When the command does not seem to work, check these points in order.

### 1) Confirm `run="atclient"`

This command is browser-oriented in practice.
Always make the execution mode explicit.

```html
<basis core="cookie" run="atclient" ...></basis>
```

### 2) Confirm `name` exists and is non-empty

Because the implementation trims `name`, bad input here is a common failure source.

### 3) Confirm your `value` binding actually resolves

If the bound source is not present or not what you expect, the written cookie may end up empty.

### 4) Confirm `path`

A cookie written to one path may not behave as expected on another page.
If you want broad visibility, `path="/"` is often the safest choice.

### 5) Do not assume `cms.cookie` is live-updating

This is the most common conceptual mistake.
If the cookie is written successfully but your page is still showing an old `cms.cookie` value, the issue may be your data-flow assumption rather than the cookie write itself.

### 6) Check browser policy and devtools

Modern browsers apply cookie restrictions.
Use browser devtools to inspect the actual stored cookie state.

---

## Recommended production pattern

A clean production-oriented pattern is:

1. initialize application state from server data or a bootstrap snapshot,
2. optionally read `cms.cookie` once at startup,
3. publish normalized UI state into a regular BasisCore source,
4. render from that normal source,
5. and use `cookie` only to persist selected values.

This creates a healthy separation between:

- application state,
- persistence,
- and rendering.

That approach is easier to maintain than making cookies part of your primary reactive graph.

---

## Summary

`cookie` in BasisCore Client v2.39.6 is a **small, explicit, browser-side cookie writer**.

What is clearly validated by the inspected source:

- it reads `name`, `value`, `max-age`, and `path`,
- it builds a cookie string,
- it writes that string to `document.cookie`,
- and it can be used with normal BasisCore bindings and trigger-driven execution.

What is equally important to understand:

- it is **not** a full cookie management framework,
- it does **not** automatically republish `cms.cookie`,
- it does **not** provide secure-cookie features such as `HttpOnly`,
- and it should be used mainly for **lightweight client persistence**, not for sensitive session control.

If you treat it as a declarative persistence helper rather than as a security or state-management primitive, it fits very naturally into real BasisCore applications.
