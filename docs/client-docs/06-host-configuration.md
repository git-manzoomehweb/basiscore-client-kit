# §6 — Host Configuration

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §6 Host Configuration](./BasisCore-Complete-Reference-v2.39.6.md#6-host-configuration)

This chapter explains **what the global `host` object does, which options are actually verified in the inspected v2.39.6 client source, how defaults are merged, how `settings`, `sources`, `repositories`, `serviceWorker`, and `push` are interpreted at runtime, how connection providers are resolved from `host.settings`, and how to configure BasisCore safely in real projects without confusing startup configuration with per-command attributes**.

Host configuration is one of the most important practical topics in BasisCore Client because many later behaviors depend on it indirectly:

- whether the page renders automatically,
- whether AlaSQL can be loaded for client-side database work,
- which endpoints `call`, `api`, source commands, and streaming connections use,
- whether startup sources exist before rendering begins,
- whether custom component repositories can be resolved,
- and whether service worker and push flows activate at all.

This chapter connects especially closely to:

- [`01-library-entry-point.md`](./01-library-entry-point.md)
- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-13-call.md`](./02-13-call.md)
- [`02-21-component.md`](./02-21-component.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`04-run-modes.md`](./04-run-modes.md)
- [`07-builtin-sources.md`](./07-builtin-sources.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`15-api-command.md`](./15-api-command.md)

---

## What host configuration is

In BasisCore Client, the `host` object is the **top-level runtime configuration contract**.

It is not a command.
It is not a source.
It is not a schema.
It is the object the client runtime reads to decide how to bootstrap itself.

At a high level, `host` controls five different things:

1. **startup behavior**
   - whether rendering starts automatically,
   - whether a service worker is registered,
   - whether debug-related options are available,
   - where the AlaSQL library should be loaded from;

2. **default runtime settings**
   - binding regexes,
   - default HTTP verbs,
   - default view grouping,
   - heartbeat defaults;

3. **connection definitions**
   - named `web`, `chunkbased`, `websocket`, `local`, `rest`, and `push` providers;

4. **startup sources**
   - in-memory sources prepublished from `host.sources` before commands render;

5. **runtime extension points**
   - custom repositories used by the `component.*` family,
   - push-notification configuration,
   - service worker activation.

That makes `host` the closest thing BasisCore Client has to an **application shell configuration object**.

---

## The two main ways configuration enters the runtime

In practice, configuration can reach BasisCore in two common ways.

### 1. Global `host` before the script loads

This is the classic bootstrap contract and the easiest pattern when you want one page-level configuration shared by the default instance.

```html
<script>
  const host = {
    autoRender: true,
    settings: {
      "connection.web.callcommand": window.location.origin
    }
  };
</script>
<script src="/assets/basiscore-2.39.6.min.js"></script>
```

In the inspected source, `HostOptions.defaultSettings` checks whether `host` exists and deep-merges it into the framework defaults.

That means the global variable is read **during framework setup**, not later as a normal data source.

### 2. Instance-level configuration via `$bc.new().setOptions(...)`

This is the better pattern when you want:

- isolated BasisCore instances,
- different configuration per fragment,
- manual startup,
- or test environments that should not depend on a global variable.

```html
<div id="app-a"></div>
<div id="app-b"></div>

<script src="/assets/basiscore-2.39.6.min.js"></script>
<script>
  $bc
    .new()
    .addFragment("#app-a")
    .setOptions({
      autoRender: false,
      settings: {
        "connection.web.callcommand": "/app-a/api/"
      }
    })
    .run();

  $bc
    .new()
    .addFragment("#app-b")
    .setOptions({
      settings: {
        "connection.web.callcommand": "/app-b/api/"
      }
    })
    .run();
</script>
```

In the inspected source, `BCWrapper.setOptions()` stores the object until `.run()` creates the child dependency-injection container.

So the mental model is:

- **global `host`** → default application-wide configuration,
- **`.setOptions()`** → instance-specific override.

---

## The verified default settings in v2.39.6

The inspected `HostOptions` source defines the following defaults:

```javascript
{
  debug: false,
  autoRender: true,
  serviceWorker: false,
  dbLibPath: "/alasql.min.js",
  settings: {
    "default.binding.regex": /\[##([^#]*)##\]/,
    "default.binding.codeblock-regex": /{{((?:[^{}][{}]?)*)}}/,
    "default.binding.face-regex": /([^@]|^)@(?:([^@\s]+)@|([^@\s]+))/,
    "default.call.verb": "POST",
    "default.dmnid": "",
    "default.source.verb": "POST",
    "default.viewcommand.groupcolumn": "prpid",
    "default.source.heartbeatverb": "GET"
  },
  repositories: {}
}
```

These defaults matter because later chapters often describe a command as if it always needs explicit attributes.
In practice, many commands rely on these host defaults when the markup does not override them.

For example:

- `call` falls back to `default.call.verb`,
- many source-loading paths fall back to `default.source.verb`,
- `view` can inherit the default grouping column,
- binding behavior depends on the regex settings,
- and `dbsource` depends on `dbLibPath` if AlaSQL is not already loaded.

---

## How default merging actually works

The inspected implementation uses `lodash.defaultsdeep` and `clonedeep`.

That has several practical consequences:

### Defaults are merged deeply

If you provide only part of `host.settings`, BasisCore keeps the remaining defaults.

```javascript
const host = {
  settings: {
    "default.call.verb": "GET"
  }
};
```

This does **not** remove the default binding regexes or other settings. It only overrides what you provide.

### The original options are preserved separately

`HostOptions` stores `originalOptions` as a clone of the incoming object before the deep-merge.

That means the runtime internally has access to:

- the merged configuration actually used,
- and the original partial object supplied by the host.

This is mostly an internal detail, but it explains why debugging and wrapper behavior can keep track of the supplied shape separately from the merged runtime shape.

### Global `host` participates in the default singleton

If the global `host` variable exists, it becomes part of `HostOptions.defaultSettings`, which are then used for later wrappers as well.

That means a global `host` is not just "one page object" in a loose sense. It becomes part of the default option set used by the framework.

For most applications this is convenient.
For complex multi-instance pages it means you should think carefully about whether some options belong globally or should be passed through `.setOptions()` per instance instead.

---

## The important top-level fields

The top-level fields verified in the inspected source are:

| field | purpose |
|---|---|
| `debug` | debug flag present in options |
| `autoRender` | auto-run default wrapper on `window.load` |
| `serviceWorker` | `false`, `true`, or a path string |
| `settings` | dictionary for runtime and connection settings |
| `sources` | startup source definitions |
| `dbLibPath` | path used to load AlaSQL on demand |
| `repositories` | custom component repositories |
| `push` | push-notification configuration |

Each of these deserves separate treatment.

---

## `debug`

`debug` is part of the verified host option surface, but in the inspected client source it is **not one of the most visibly consumed options** compared to `autoRender`, `dbLibPath`, `settings`, or `serviceWorker`.

That means you should treat it as:

- a legitimate configuration flag,
- available to the runtime,
- but not heavily documented here as a major control switch unless your broader project has additional code paths that use it explicitly.

A safe production documentation stance is:

> `debug` exists, but the inspected v2.39.6 source does not show it driving a large number of visible runtime branches by itself.

That is better than inventing a long list of debug behaviors that were not verified.

---

## `autoRender`

`autoRender` controls whether the default `$bc` instance starts automatically on page load.

In the inspected `src/index.ts`, the runtime checks this flag when deciding whether to create and run the default instance over `document.documentElement`.

### Default behavior

The default is:

```javascript
autoRender: true
```

So if you do nothing special, BasisCore tries to auto-render the page.

### When to leave it `true`

Use `autoRender: true` when:

- the page uses a single shared configuration,
- the whole document should be scanned,
- the startup order is simple,
- and the global `host` contract is acceptable.

### When to set it `false`

Use `autoRender: false` when:

- you want to start BasisCore manually,
- you need to control the exact fragment that should render,
- you have multiple instances,
- or page composition is asynchronous and you want to delay startup.

```javascript
const host = {
  autoRender: false
};
```

Then:

```javascript
$bc.addFragment("#app").run();
```

or:

```javascript
$bc.new().addFragment("#app").run();
```

### A common production guideline

On simple pages, `autoRender: true` is fine.
On complex SPAs, dashboards, hybrid pages, or test harnesses, `autoRender: false` is usually more predictable.

---

## `serviceWorker`

`serviceWorker` controls whether BasisCore attempts to register a service worker at startup.

In the inspected wrapper code, service worker registration happens after the BasisCore instance is created and only if `options.serviceWorker` is truthy.

### Accepted shapes

The verified forms are:

- `false`
- `true`
- a string path

### Behavior when set to `true`

If `serviceWorker` is `true`, the runtime uses the default file path:

```javascript
"basiscore-serviceWorker.js"
```

### Behavior when set to a string

If `serviceWorker` is a string, that exact string becomes the file path used in `navigator.serviceWorker.register(...)`.

```javascript
const host = {
  serviceWorker: "/sw.js"
};
```

### One important runtime safeguard

In the inspected `BCWrapper`, service worker registration is guarded by a static flag:

```ts
private static _serviceWorkerAdded: boolean = false;
```

That means the framework tries to avoid registering the service worker repeatedly across multiple wrappers.

If multiple instances all enable service worker registration, the runtime warns instead of silently registering the same worker many times.

That is a helpful detail in multi-instance pages.

### Production advice

Use service worker activation only when:

- you actually need offline or background features,
- the service worker file is deployed correctly,
- and push support or caching behavior is part of your application design.

Do not enable it “just in case.”

---

## `dbLibPath`

`dbLibPath` tells BasisCore where to load **AlaSQL** from if client-side database functionality is needed and the library is not already present.

In the inspected `RootContext.getOrLoadDbLibAsync()` method:

- if `alasql` is already available globally, BasisCore uses it;
- otherwise it tries to load it via `$bc.util.getLibAsync("alasql", this.options.dbLibPath)`;
- and if `dbLibPath` is empty or invalid, it throws a client exception.

### Default value

```javascript
dbLibPath: "/alasql.min.js"
```

### Why this matters

This is not merely a convenience setting. It is required for client-side database scenarios such as `dbsource` if AlaSQL is not already bundled elsewhere.

### Good examples

```javascript
const host = {
  dbLibPath: "/assets/vendor/alasql.min.js"
};
```

```javascript
const host = {
  dbLibPath: "https://cdn.example.com/libs/alasql.min.js"
};
```

### Typical failure mode

A common configuration failure looks like this conceptually:

- `dbsource` is used,
- AlaSQL is not globally loaded,
- `dbLibPath` is missing or wrong,
- runtime load fails,
- the page behaves as if client-side data transformation is broken.

So when `dbsource` appears broken, `dbLibPath` should be one of the first things you check.

---

## `settings`

`settings` is the most important host sub-object.

It contains:

- default behavioral settings,
- binding regex configuration,
- connection definitions,
- and any other keyed configuration that commands or runtime systems resolve through `context.options.getSetting(...)` or `getDefault(...)`.

### The basic shape

```javascript
const host = {
  settings: {
    "default.call.verb": "POST",
    "default.source.verb": "POST",
    "connection.web.callcommand": window.location.origin,
    "connection.websocket.realtime": "wss://example.com/stream"
  }
};
```

### Case-insensitive retrieval behavior

The inspected `HostOptions.getSetting()` implementation compares keys using `Util.isEqual(...)` rather than a naive direct lookup.

That means setting retrieval is effectively designed to be more tolerant than a strict case-sensitive JavaScript object access pattern.

Still, for maintainability, you should keep your setting names in the documented form rather than relying on tolerant lookup behavior.

### One subtle caveat: falsy values

The inspected `getSetting()` implementation uses:

```ts
if (!retVal) {
  ...
}
```

That means values such as:

- `false`
- `0`
- `""`

can be treated as “not found” and replaced by the fallback or trigger an exception path.

This is an implementation nuance worth knowing.

In practice, that means host settings are safest when they are meaningful strings, regexes, URLs, or other non-falsy values.

If you intentionally want a setting to behave as a boolean switch, validate that specific runtime path carefully.

---

## Connection settings in `host.settings`

Connection settings are defined by a naming convention:

```text
connection.{provider}.{name}
```

For example:

- `connection.web.callcommand`
- `connection.web.local`
- `connection.chunkbased.feed`
- `connection.websocket.realtime`
- `connection.rest.api`
- `connection.push.notifications`

In the inspected `ConnectionOptionsManager`, the framework parses every setting key, splits it by `.`, and registers any entry whose first segment equals `connection`.

That means your connection configuration is not discovered from a special array or nested object. It is discovered from string keys inside `host.settings`.

### Minimal example

```javascript
const host = {
  settings: {
    "connection.web.callcommand": "https://api.example.com/",
    "connection.websocket.realtime": "wss://stream.example.com/feed"
  }
};
```

---

## The verified provider types

The inspected `ConnectionOptionsManager` registers the following providers:

| provider | verified implementation path |
|---|---|
| `web` | `WebConnectionOptions` |
| `chunkbased` | `ChunkBasedConnectionOptions` |
| `websocket` | `WebSocketConnectionOptions` |
| `local` | `LocalStorageConnectionOptions` |
| `rest` | `RESTConnectionOptions` |
| `push` | `PushConnectionOptions` |

These providers are not all equal in maturity. Some are fully implemented. Some are partially implemented. That matters for documentation quality.

---

## `connection.web.*`

The `web` provider is the most straightforward general-purpose HTTP provider in the inspected source.

It supports:

- `loadDataAsync(...)` for source loading,
- `loadPageAsync(...)` for page/content loading,
- optional URL/verb/heartbeat settings.

### String form

```javascript
settings: {
  "connection.web.callcommand": "https://api.example.com/"
}
```

In this form, the value is treated as the connection URL.

### Object form

The inspected `UrlBaseConnectionOptions` also supports an object form with properties such as:

- `url`
- `verb`
- `heartbeat`
- `heartbeatverb`

```javascript
settings: {
  "connection.web.callcommand": {
    url: "https://api.example.com/",
    verb: "POST",
    heartbeat: "https://api.example.com/health",
    heartbeatverb: "GET"
  }
}
```

### Practical use

This is the provider family most often associated with:

- page loading,
- normal command calls,
- source retrieval over HTTP,
- and default “web API but not explicitly REST provider” scenarios.

### A verified nuance worth knowing

`WebConnectionOptions.loadPageAsync()` uses an `xmlAjax()` helper.
`WebConnectionOptions.loadDataAsync()` uses a `fetchAjax()` helper.

So while both belong to the same provider family, page loading and data loading are not implemented through the exact same internal function.

That difference matters when you debug GET/POST parameter behavior.

---

## `connection.chunkbased.*`

The `chunkbased` provider is the streaming HTTP provider in the inspected source.

It reads from a fetch response stream, progressively extracts JSON fragments, and publishes source updates as chunks arrive.

This is fundamentally different from the simpler `web` provider, which expects one conventional response body.

### Supported configuration patterns

The inspected source accepts either:

- a simple string URL,
- or a richer object with fields such as:
  - `Connection`
  - `method`
  - `body`
  - `bodyFactory`
  - `onClose`

### Practical meaning

Use `chunkbased` when the backend returns a continuous or incremental response rather than a single complete data snapshot.

### Important documentation note

This provider includes retry and stream parsing logic and is therefore more operationally sensitive than plain `web`.

It is powerful, but it should not be documented as a generic replacement for every HTTP scenario.

---

## `connection.websocket.*`

The `websocket` provider creates a WebSocket connection and publishes incoming server messages as BasisCore source updates.

It supports:

- connection startup,
- message parsing,
- disconnect by server keepalive flag,
- reconnect attempts,
- and receiver-driven disconnect behavior.

### Example

```javascript
const host = {
  settings: {
    "connection.websocket.realtime": "wss://stream.example.com/v2/feed"
  }
};
```

### Practical meaning

Use this when the backend is truly event-driven and you want the server to push updates to the client continuously.

It is usually a better fit than polling when:

- prices change live,
- dashboards stream events,
- logs are tailed in real time,
- status changes need to appear immediately.

---

## `connection.local.*`

This provider deserves special attention because it is easy to describe incorrectly.

In the inspected source, the `local` provider is implemented by `LocalStorageConnectionOptions`, but despite the name, it is **not simply a synonym for `host.sources`**.

The actual behavior is:

- it accepts either a string or object configuration,
- it expects a library path and function name,
- it lazy-loads that library through `$bc.util.getLibAsync(...)`,
- then it calls the loaded function with parameters,
- and converts the returned object into BasisCore data tables.

### String form

The inspected parser expects this format:

```text
URL|FunctionName
```

Example:

```javascript
settings: {
  "connection.local.clientdb": "/scripts/local-provider.js|getLocalTables"
}
```

### Object form

```javascript
settings: {
  "connection.local.clientdb": {
    Url: "/scripts/local-provider.js",
    Function: "getLocalTables"
  }
}
```

### Why this matters

Some earlier summaries may tempt people to think `local` means “just use `host.sources` in-browser.”
That is not how the inspected source actually implements it.

A more accurate distinction is:

- **`host.sources`** → startup in-memory sources prepublished immediately,
- **`connection.local.*`** → a named connection provider that loads a JS function and asks it for table data.

That distinction is important for architecture decisions.

---

## `connection.rest.*`

The `rest` provider exists in the provider registry, but the inspected `RESTConnectionOptions` implementation is only partially built.

### Verified behavior

- the provider class exists,
- it can be constructed,
- `loadPageAsync()` throws a client exception because page loading is not supported,
- `TestConnectionAsync()` is not implemented,
- `loadDataAsync()` is not implemented.

### Documentation stance

The correct production-grade way to document this is:

> `rest` is part of the recognized provider vocabulary in the inspected v2.39.6 source, but the currently inspected implementation is incomplete and should not be presented as a fully ready general-purpose provider.

This kind of honesty is valuable in reverse-engineered documentation.

---

## `connection.push.*`

The `push` provider is a message-driven provider tied to push-message handling.

In the inspected source:

- it registers a message handler through `$bc.util.addMessageHandler(...)`,
- it translates incoming `sources` payloads into BasisCore `Data` objects,
- it supports `loadDataAsync()` by subscribing the receiver to future pushed data,
- and it does **not** support page loading.

This should be understood as a specialized provider, not a normal request/response transport.

---

## `sources`

`host.sources` lets you prepublish sources into the root context before commands run.

This is one of the most useful host features for local testing, initial state injection, hydration-like page setup, and pages that already have data available at startup.

### Basic shape

```javascript
const host = {
  sources: {
    "users.list": {
      data: [
        { id: 1, name: "Sara" },
        { id: 2, name: "Reza" }
      ],
      options: { keyFieldName: "id" }
    }
  }
};
```

### Array shorthand

The inspected `RootContext.addHostOptionsSource()` supports two forms.

If the value is already an array:

```javascript
sources: {
  "users.list": [
    { id: 1, name: "Sara" },
    { id: 2, name: "Reza" }
  ]
}
```

BasisCore publishes it directly as a source.

If the value is an object with `data` and optional `options`, BasisCore publishes `source.data` with the provided source options.

### Important normalization detail

The source ids from `host.sources` are lowercased before publication in the inspected root context code:

```ts
this.setAsSource(key.toLowerCase(), ...)
```

That means:

```javascript
"Users.List"
```

and

```javascript
"users.list"
```

will effectively converge toward lowercase publication.

For maintainability, define startup source names in lowercase yourself.

### Practical use cases

`host.sources` is especially good for:

- bootstrapping CMS-provided JSON into the client runtime,
- demo pages,
- test fixtures,
- initial user/profile/config sources,
- server-injected context that should be available before rendering.

---

## `repositories`

`repositories` is part of the verified default host surface and is particularly relevant to custom dynamic component resolution.

This chapter only introduces it briefly because the deeper component behavior belongs in [`02-21-component.md`](./02-21-component.md).

### What it is for

In practical terms, `repositories` is the place where custom component sources can be registered so that the `component.*` family can resolve implementation code beyond the built-in namespaces.

### Why it matters

Without understanding `repositories`, teams often assume all dynamic components must come from a single built-in library or global script.

In fact, host-level repository registration is one of the extension points that makes larger BasisCore client deployments possible.

### Documentation principle

You should treat `repositories` as a **runtime extension registry**, not as an ordinary data source map.

---

## `push`

The top-level `push` object is not the same thing as `connection.push.*`, although they are related to the same general feature family.

### Verified `push` fields

The inspected `IPushOptions` interface verifies these fields:

| field | purpose |
|---|---|
| `applicationServerKey` | public VAPID key used for subscription |
| `url` | endpoint that receives client subscription data |
| `params` | extra values appended to the subscription request |
| `permissionDlg` | selector string or callback used for permission UI |
| `permissionSubmit` | selector for the permission-submit control |

### Example

```javascript
const host = {
  serviceWorker: "/sw.js",
  push: {
    url: "/api/subscribe",
    applicationServerKey: "BPublicVapidKey...",
    params: { userId: 42 },
    permissionDlg: ".permission-dialog",
    permissionSubmit: "#allow-notification"
  }
};
```

### Activation flow in the inspected wrapper

At a high level, the runtime sequence is:

1. BasisCore instance starts.
2. If `serviceWorker` is enabled, BasisCore registers the worker.
3. After registration, BasisCore checks `options.push`.
4. If push options exist, it moves into notification permission and subscription logic.
5. Subscription data is posted to `push.url`.

### Important UI behavior

`permissionDlg` can be either:

- a selector string,
- or a callback function.

If it is a selector string, the runtime toggles the target element's `display` state.
If it is a function, the runtime calls it with `true` or `false` to show or hide the permission UI.

That is a useful design detail because it allows either:

- declarative DOM toggling,
- or application-specific UI control logic.

---

## A realistic complete example

The following example is intentionally practical rather than minimal.
It shows a host object that many medium-sized applications could adapt directly.

```html
<script>
  const host = {
    autoRender: false,
    dbLibPath: "/assets/vendor/alasql.min.js",
    serviceWorker: "/sw.js",
    settings: {
      "default.call.verb": "POST",
      "default.source.verb": "POST",
      "default.viewcommand.groupcolumn": "prpid",

      "connection.web.callcommand": {
        url: window.location.origin + "/api/",
        verb: "POST",
        heartbeat: window.location.origin + "/health",
        heartbeatverb: "GET"
      },

      "connection.websocket.realtime": "wss://example.com/realtime",
      "connection.chunkbased.feed": {
        Connection: "https://example.com/chunk-feed",
        method: "POST"
      }
    },
    sources: {
      "app.config": {
        data: [
          {
            appName: "BasisCore Demo",
            language: "en",
            theme: "light"
          }
        ]
      },
      "user.profile": {
        data: [
          {
            id: 42,
            fullName: "Sara Ahmadi",
            role: "admin"
          }
        ],
        options: {
          keyFieldName: "id"
        }
      }
    },
    repositories: {
      // custom component repositories when needed
    },
    push: {
      url: "/api/push-subscribe",
      applicationServerKey: "BPublicVapidKey...",
      params: { userId: 42 },
      permissionDlg: ".permission-dialog",
      permissionSubmit: "#btn-allow-push"
    }
  };
</script>
<script src="/assets/basiscore-2.39.6.min.js"></script>
<script>
  $bc.addFragment("#app-root").run();
</script>
```

This example is intentionally explicit so that each host responsibility is easy to identify.

---

## A small but useful startup-only example

If you only need a simple page with startup data and a web connection, a smaller configuration is often enough.

```html
<script>
  const host = {
    settings: {
      "connection.web.callcommand": window.location.origin
    },
    sources: {
      "page.state": [
        { keyword: "", page: 1 }
      ]
    }
  };
</script>
<script src="/assets/basiscore-2.39.6.min.js"></script>
```

Because `autoRender` defaults to `true`, this is enough for many simple client pages.

---

## Host configuration vs command configuration

A common architectural mistake is to put host concerns inside command markup or command concerns inside `host`.

### Host concerns

These belong in `host`:

- connection registry,
- service worker choice,
- startup sources,
- default verbs,
- regex defaults,
- repositories,
- AlaSQL path.

### Command concerns

These belong in the command markup itself:

- `url` on a specific `api` call,
- `schemaUrl` on a specific `schema`,
- `method` on a specific `call`,
- `datamembername` on a renderer,
- `chartType` on a chart,
- `filter` on a `face` or data-driven output.

### The useful mental rule

Use `host` for **environment and runtime defaults**.
Use command markup for **the behavior of a specific command instance**.

---

## Verified pitfalls and implementation nuances

This section is especially useful when you are debugging configuration that "looks correct" but behaves unexpectedly.

### 1. `host.sources` keys are lowercased

If you publish startup sources with mixed-case keys and later look them up inconsistently, confusion can happen.

Prefer lowercase source ids everywhere.

### 2. `connection.local.*` is not just another name for `host.sources`

It is a different mechanism with a separate purpose.

### 3. `rest` exists but is not fully implemented in the inspected source

Do not document or architect around it as if it were a complete drop-in replacement for `web`.

### 4. `serviceWorker: true` uses a default filename

If your deployed file is not actually named `basiscore-serviceWorker.js`, use a string path instead of `true`.

### 5. Some falsy `settings` values can be treated as missing

This is a subtle implementation behavior of `getSetting()` that is worth remembering.

### 6. Global `host` is convenient, but instance options are often cleaner for advanced pages

When different page fragments need different connection or startup behavior, `.setOptions()` is usually the clearer design.

---

## Troubleshooting checklist

When host configuration appears broken, these are the first things to inspect.

### Nothing renders automatically

Check:

- was `autoRender` set to `false`?
- did you forget to call `.run()` manually?
- did you add the right fragment?
- was the script loaded after the page section you expect to scan?

### `dbsource` fails

Check:

- is AlaSQL already loaded?
- is `dbLibPath` correct?
- is the file actually reachable?

### A connection name is not found

Check:

- did you define `connection.{provider}.{name}` in `host.settings`?
- did you misspell the connection name in markup?
- are you assuming a provider exists that was never registered?

### Push does not activate

Check:

- is `serviceWorker` enabled?
- is the service worker file reachable?
- is `push` configured?
- does the permission UI selector exist?
- is the VAPID public key valid for your setup?

### Startup data is missing

Check:

- does `host.sources` use the expected shape?
- did you accidentally use mixed-case source ids?
- are you expecting `connection.local.*` behavior when you really wanted prepublished startup data?

---

## Recommended production patterns

For medium-sized and larger projects, the following patterns are usually the safest.

### Pattern 1: keep startup configuration small and explicit

Avoid giant host objects full of unrelated values. Keep `host` focused on runtime concerns.

### Pattern 2: prefer lowercase source and connection names

This reduces ambiguity and keeps naming predictable.

### Pattern 3: use `host.sources` for bootstrap state, not for everything

Startup state belongs there. Large dynamic workflows usually belong in real data-loading commands.

### Pattern 4: use `autoRender: false` when page orchestration matters

Manual control is usually easier to reason about in advanced pages.

### Pattern 5: document provider readiness honestly

Not every recognized provider is equally complete. That matters when other developers depend on your docs.

---

## Key takeaways

- `host` is the top-level runtime configuration contract for BasisCore Client.
- It controls startup behavior, defaults, connections, startup sources, repositories, service worker activation, and push settings.
- `host.settings` is where connection definitions live using the `connection.{provider}.{name}` pattern.
- `host.sources` prepublishes in-memory sources during root-context initialization.
- In the inspected source, `host.sources` and `connection.local.*` are different mechanisms and should not be documented as the same thing.
- `dbLibPath` matters whenever AlaSQL must be loaded dynamically.
- `serviceWorker` can be `false`, `true`, or a custom file path string.
- `push` configuration is only meaningful when service-worker registration succeeds and push options are present.
- `rest` is part of the recognized provider vocabulary, but it is not fully implemented in the inspected v2.39.6 source.
- For complex pages, per-instance `.setOptions()` is often cleaner than relying entirely on a global `host` object.

---

## Related reading

- [`01-library-entry-point.md`](./01-library-entry-point.md)
- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-13-call.md`](./02-13-call.md)
- [`02-21-component.md`](./02-21-component.md)
- [`07-builtin-sources.md`](./07-builtin-sources.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`15-api-command.md`](./15-api-command.md)

---

*This chapter was expanded from the original stub using the reverse-engineered v2.39.6 reference together with the inspected client source, especially `HostOptions`, `BCWrapper`, `RootContext`, and the connection option classes. Where provider behavior is incomplete or differs from earlier shorthand summaries, the chapter documents the inspected implementation conservatively and explicitly.*
