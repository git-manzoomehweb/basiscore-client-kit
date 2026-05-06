# §25 — Service Worker and Web Push

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §6 Service Worker & Push Notifications](./BasisCore-Complete-Reference-v2.39.6.md#6-host-configuration)
>
> Related chapters in this documentation pack:
> [`06-host-configuration.md`](./06-host-configuration.md),
> [`08-bc-util-namespace.md`](./08-bc-util-namespace.md),
> [`19-dom-events.md`](./19-dom-events.md),
> [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md),
> [`23-gaps-unverified.md`](./23-gaps-unverified.md)

This chapter explains **how the Service Worker and Web Push subsystem actually works in BasisCore Client v2.39.6, which internal verbs the runtime exposes (`tryAddServiceWorkerAsync`, `tryActivePushAPI`, `tryActiveNotification`), how the activation sequence is wired together, what the subscription request really looks like on the wire, and what practical rules you should follow when adopting Push Notifications in a real BasisCore project**.

The Service Worker / Push area is an unusually concrete subsystem: most of its behavior is recoverable directly from the shipped bundle, including the exact filename it falls back to, the FormData fields it posts, and the order in which it asks the user for permission.

That is why this chapter can describe it with much higher confidence than, for example, the `repeater` or `schemauploader` server contracts.

---

## Why this chapter matters

Push notifications and service workers are one of the few BasisCore features where:

- the **client side is real, observable, and bundled**,
- the **server side is application-specific** and deployment-dependent,
- and the **deployment contract** for these two halves is the part most often misunderstood.

A team that just enables `host.serviceWorker = true` and adds a `host.push` object without understanding the underlying activation flow will usually run into one of three issues:

- the service worker file is not found,
- the notification permission dialog never appears,
- or the subscription is created but never reaches the backend in the format the backend expects.

This chapter explains the verified flow well enough that you can debug all three.

---

## Verified implementation evidence in v2.39.6

The behavior in this chapter is recovered directly from the shipped `basiscore-2.39.6.min.js` bundle. The runtime exposes three distinct internal verbs, all visible in the minified output:

- `tryAddServiceWorkerAsync()` — registers the service worker file
- `tryActivePushAPI(registration)` — wires the Push API on top of an active registration
- `tryActiveNotification(onGranted)` — drives the user-permission dialog before subscription

The bundle also confirms a static guard:

```javascript
_serviceWorkerAdded = false;
```

That guard prevents repeated registrations across multiple `$bc.new()` instances on the same page.

For the related message-receiving side, the verified surface is `$bc.util.addMessageHandler(...)`, which is documented in detail in [`08-bc-util-namespace.md`](./08-bc-util-namespace.md). This chapter focuses on the activation and subscription side; the message-handling side is summarized at the end.

---

## The subsystem in one sentence

In BasisCore Client v2.39.6, the Service Worker / Push feature is **a thin orchestration layer that registers a worker file, asks for browser notification permission through a host-configured UI, subscribes to the Push API using a VAPID public key, and posts the resulting subscription to a host-configured endpoint as `multipart/form-data`**.

Everything else in this chapter is consequences of that one sentence.

---

## High-level activation sequence

The verified activation flow at startup is:

1. A BasisCore instance is created and runs.
2. The runtime checks `options.serviceWorker`.
3. If truthy and not already registered for this page, the runtime calls `tryAddServiceWorkerAsync()`.
4. If the service worker registration succeeds, the runtime immediately calls `tryActivePushAPI(registration)`.
5. `tryActivePushAPI` reads `options.push`. If present, it calls `tryActiveNotification(...)` to drive the permission UI.
6. After permission is granted, the runtime fetches or creates a Push subscription using `applicationServerKey`.
7. The subscription is posted as a `FormData` payload to `push.url`.

If any step fails, BasisCore logs and alerts a descriptive error.

---

## Configuration surface — what you actually set

There are exactly two host-level fields involved:

```javascript
const host = {
  serviceWorker: "/sw.js",      // boolean OR string path
  push: {
    url: "/api/subscribe",
    applicationServerKey: "BPublicVapidKey...",
    params: { userId: 42 },
    permissionDlg: ".permission-dialog",
    permissionSubmit: "#allow-notification"
  }
};
```

That is the full author-facing configuration surface. Everything else in this chapter explains how those fields are consumed.

For the broader host configuration model, see [`06-host-configuration.md`](./06-host-configuration.md).

---

## `serviceWorker` — the registration switch

`serviceWorker` accepts three verified shapes:

- `false` — registration is skipped entirely
- `true` — registration uses the default filename
- a string — registration uses that exact path

### The default filename

When `serviceWorker: true`, the bundle uses:

```
basiscore-serviceWorker.js
```

That string is hard-coded in `tryAddServiceWorkerAsync()` and is resolved relative to the page that loads BasisCore. If the file is not actually present at that resolved URL, registration will fail and the runtime will log:

```
Error in register service worker.(<reason>)
```

For most production deployments, you should use the explicit string form:

```javascript
const host = {
  serviceWorker: "/sw.js"
};
```

This makes the deployment surface obvious and removes any ambiguity about where the file should be.

### Why a default filename exists at all

The default filename is a convenience for prototypes. It is not intended as a long-term naming convention. Treat it as an implementation detail and override it explicitly in real applications.

---

## The `_serviceWorkerAdded` guard

The runtime tracks whether the service worker has already been registered using a static flag inside the wrapper class:

```javascript
_serviceWorkerAdded = false;
```

When a second `$bc.new()` instance also has `serviceWorker` enabled, the runtime refuses to register the worker again and logs a warning instead:

```
Try add service worker more than one.
```

That guard is intentional. Browsers handle repeated `navigator.serviceWorker.register(...)` calls gracefully, but registering the same worker from multiple BasisCore instances would be both noisy and confusing during debugging.

### Practical implication

In multi-instance pages — for example, pages with both a main BasisCore runtime and an embedded second instance for a side panel — only the **first instance to run** will actually register the worker. All subsequent instances will see the warning. That is correct behavior, not a bug.

If your architecture genuinely needs different workers for different parts of the page, you should not enable `serviceWorker` on more than one BasisCore instance.

---

## `host.push` — the activation contract

The verified push configuration fields are:

| field | purpose |
|---|---|
| `url` | endpoint that receives the subscription POST |
| `applicationServerKey` | VAPID public key (base64url-encoded) |
| `params` | extra fields appended to the subscription POST body |
| `permissionDlg` | selector string OR callback for showing the permission UI |
| `permissionSubmit` | selector for the element whose `click` triggers `Notification.requestPermission()` |

These five fields are read by `tryActivePushAPI(registration)`, which is called automatically after a successful service worker registration.

### The relationship between `host.push` and `connection.push.*`

These two are different mechanisms in the same general feature family.

- `host.push` configures the **subscription handshake** — it tells the runtime which endpoint to send the subscription data to and how to ask the user for permission.
- `connection.push.*` is a **named connection provider** used by source-side commands that want to receive push-driven data over the page lifetime.

It is possible to use one without the other:

- a project can configure `host.push` for subscription only, and never define `connection.push.*`,
- or it can define `connection.push.*` to consume push messages without changing how subscriptions are obtained.

For the connection-provider side, see the corresponding section in [`06-host-configuration.md`](./06-host-configuration.md).

---

## `applicationServerKey` — the VAPID public key

The bundle confirms how the public key is used:

- it is read from `host.push.applicationServerKey`,
- it is decoded byte-by-byte into a `Uint8Array`,
- and it is passed to `pushManager.subscribe({ userVisibleOnly: true, applicationServerKey })`.

### The expected encoding

The bundle treats the value as a base64-style string and converts each character to a byte. In practice, you should provide the **VAPID public key in base64url form**, which is the standard format for Web Push.

### What the runtime does not do

The runtime does **not**:

- generate VAPID keys on the client side,
- validate the key format beyond decoding it as bytes,
- or provide a fallback when the key is missing or malformed.

If `applicationServerKey` is missing or malformed, the eventual `pushManager.subscribe(...)` call will fail in the browser, and you will see:

```
Unable to subscribe push api. Unable to activate Push Notification!
```

That message comes directly from the bundle.

### Operational note

Generating, rotating, and storing VAPID keys is a **server-side operational concern**. BasisCore only consumes the public key. Treat key management as an infrastructure topic, not a client one.

For acknowledgment of this boundary, see [`23-gaps-unverified.md`](./23-gaps-unverified.md) §4.6.

---

## `permissionDlg` and `permissionSubmit` — the permission UI contract

This is the part most teams misunderstand on first read. The runtime does not pop up a generic permission dialog — it expects **you** to provide one and tells it how to show or hide it.

### What `permissionDlg` accepts

The bundle confirms two accepted shapes:

- a **selector string** — the runtime toggles the target element's `display` style:
  - sets `display = "block"` when the dialog should appear,
  - sets `display = "none"` when the user has acted and the dialog should disappear.
- a **callback function** — the runtime calls it with `true` to show the dialog and `false` to hide it.

### What `permissionSubmit` does

`permissionSubmit` must be a **selector string** for the element that the user clicks to confirm they want to be asked for browser-level permission.

When that element is clicked, the runtime:

1. calls `event.preventDefault()`,
2. hides the permission dialog (`display: none` or `permissionDlg(false)`),
3. and then calls `Notification.requestPermission()`.

If the browser returns `"granted"`, the runtime continues to subscription. Otherwise the flow stops.

### Why this design exists

The browser's own permission prompt is gated by a user gesture. By requiring a custom dialog with a real button, BasisCore preserves the user-gesture chain while allowing each application to design the messaging that explains **why** notifications are useful.

That is a much better pattern than triggering `Notification.requestPermission()` immediately on page load, which is widely considered hostile UX.

### Minimal authoring pattern

```html
<div class="permission-dialog" style="display:none">
  <p>Want to receive flight-status updates? You can turn this off later.</p>
  <button id="allow-notification">Yes, enable notifications</button>
</div>

<script>
  const host = {
    serviceWorker: "/sw.js",
    push: {
      url: "/api/subscribe",
      applicationServerKey: "BPublicVapidKey...",
      permissionDlg: ".permission-dialog",
      permissionSubmit: "#allow-notification"
    }
  };
</script>
```

When the page loads:

- BasisCore registers `/sw.js`,
- it sees `host.push`,
- it shows `.permission-dialog`,
- the user clicks `#allow-notification`,
- BasisCore hides the dialog and calls `Notification.requestPermission()`,
- if granted, BasisCore subscribes and posts to `/api/subscribe`.

If the user has already granted permission earlier, the dialog is **not** shown again. The runtime checks `Notification.permission !== "granted"` before deciding whether to display the UI.

---

## What gets posted to `push.url`

This is the single most important detail in the chapter and is fully recoverable from the bundle.

After the subscription object is obtained, the runtime builds a `FormData` payload with the following fields:

| field | source |
|---|---|
| each key in `host.push.params` | appended directly with its value |
| `endpoint` | `subscription.endpoint` |
| `p256dh` | base64-encoded `subscription.getKey("p256dh")` |
| `auth` | base64-encoded `subscription.getKey("auth")` |

The request is then sent as:

```javascript
fetch(host.push.url, {
  method: "POST",
  mode:   "cors",
  cache:  "no-cache",
  body:   formData
});
```

There is no `Content-Type` override and no JSON serialization; the request goes out as `multipart/form-data` because that is the default when a `FormData` body is used.

### What this means for your backend

Your backend **must** accept `multipart/form-data` and read these fields by name:

- `endpoint`
- `p256dh`
- `auth`
- plus any extra keys defined in `host.push.params`

If your backend is configured for `application/json` only, the integration will silently fail at the parsing layer, even though the network call itself looks fine in DevTools.

This is one of the most common deployment mistakes for BasisCore push integration. Always confirm both sides agree on the body format.

### Why `params` is useful

The verified behavior is:

```javascript
e.params && Object.getOwnPropertyNames(e.params)
  .forEach(t => formData.append(t, e.params[t]));
```

So `params` is a plain object whose keys become additional form fields. Typical uses are:

```javascript
push: {
  url: "/api/subscribe",
  applicationServerKey: "BPublicVapidKey...",
  params: {
    userId: currentUser.id,
    deviceLabel: navigator.userAgent
  }
}
```

That lets the backend correlate a subscription with a user, a device, an organization, or any other contextual identity that exists at page-render time.

### Success and error logging

On success:

```
Push api is activated. Subscription data send for server successfully.
```

On a failed POST:

```
Error in send Push api subscription data send for server (<reason>). Unable to activate Push Notification!
```

Both messages come directly from the bundle. They are useful when scanning console output during integration testing.

---

## The internal verbs in detail

Although these are not part of the public author-facing API, knowing their names makes runtime debugging much easier.

### `tryAddServiceWorkerAsync()`

Triggered automatically when `options.serviceWorker` is truthy and `_serviceWorkerAdded` is `false`. It:

- chooses the SW path (`options.serviceWorker` if string, else `"basiscore-serviceWorker.js"`),
- checks `"serviceWorker" in navigator`,
- calls `navigator.serviceWorker.register(path)`,
- on success: logs `Service worker from '<path>' register successfully!` and calls `tryActivePushAPI(registration)`,
- on failure: logs and alerts `Error in register service worker.(<reason>)`.

If the browser does not support service workers, the runtime falls back to the equivalent of: `Service worker not support in browser!` and stops.

### `tryActivePushAPI(registration)`

Reads `this._basiscore.context.options.push`. If it is missing, the verb returns silently — meaning service workers can be enabled without push, which is a legitimate configuration.

If push options exist, the verb sets up an internal helper that:

1. calls `registration.pushManager.getSubscription()`,
2. if a subscription exists, posts it,
3. if not, calls `pushManager.subscribe({...})` first, then posts.

The subscription itself is gated by `tryActiveNotification(...)`, which is called next.

### `tryActiveNotification(onGranted)`

Reads `Notification.permission`:

- if `"granted"`, calls `onGranted()` immediately,
- otherwise drives the dialog flow described above.

If the browser does not expose a `Notification` global at all, the runtime logs and alerts `Your browser does not support Push Notifications!` and stops.

---

## Receiving messages from the service worker — `$bc.util.addMessageHandler`

Push registration is one half of the story. The other half is **receiving messages** that the service worker dispatches into the page.

The verified mechanism is `$bc.util.addMessageHandler(type, callback)`, which is documented in detail in [`08-bc-util-namespace.md`](./08-bc-util-namespace.md). Its key behaviors are:

- it only initializes when `"serviceWorker" in navigator`,
- it attaches to `navigator.serviceWorker.addEventListener("message", ...)` after `window.load`,
- it expects message payloads of shape `{ type, message }`,
- and it returns a boolean: `true` if registered, `false` if not supported in this environment.

### Minimal example

```javascript
const ok = $bc.util.addMessageHandler("flight-update", (message) => {
  // message is event.data.message from the service worker
  $bc.setSource("flight.list", message.rows);
});

if (!ok) {
  console.warn("Service-worker messaging is not available in this browser.");
}
```

### How this fits with Push

A typical end-to-end flow is:

1. The backend sends a Web Push message to the endpoint stored from the FormData POST.
2. The service worker (`/sw.js`) receives the push event and forwards relevant data to all open clients via `client.postMessage({ type: "flight-update", message: { rows: [...] } })`.
3. The page's BasisCore runtime, which has registered a handler for `"flight-update"`, receives that message and updates a source.

In other words, BasisCore handles the **subscription** and **message routing** sides; the service worker file itself is your code, and it is responsible for turning incoming push events into well-shaped client messages.

For more on the underlying `message` event, see the **Case 1 — service worker messaging** section in [`19-dom-events.md`](./19-dom-events.md).

---

## Recognizable runtime log patterns

These are the messages you should learn to recognize in the console when working with this subsystem:

| pattern | meaning |
|---|---|
| `Service worker from '<path>' register successfully!` | SW registration succeeded |
| `Error in register service worker.(<reason>)` | SW registration failed |
| `Try add service worker more than one.` | a second instance tried to register the same worker |
| `Service worker not support in browser!` | no `navigator.serviceWorker` in this environment |
| `Your browser does not support Push Notifications!` | no `Notification` global available |
| `Unable to subscribe push api. Unable to activate Push Notification!` | `pushManager.subscribe(...)` failed |
| `Error in get Subscription for push api (<reason>). Unable to activate Push Notification!` | `getSubscription()` failed |
| `Push api is activated. Subscription data send for server successfully.` | subscription POST succeeded |
| `Error in send Push api subscription data send for server (<reason>). Unable to activate Push Notification!` | the POST itself failed |
| `Error in generate client push data for send to server. <reason>` | building the FormData payload failed |

For the broader log-pattern model, see [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md).

---

## A realistic complete example

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Flight notifications</title>
</head>
<body>

  <div class="permission-dialog" style="display:none">
    <p>Want to receive real-time flight-status alerts on this device?</p>
    <button id="allow-notification">Enable notifications</button>
    <button id="deny-notification" type="button">Not now</button>
  </div>

  <script>
    const host = {
      autoRender: false,
      serviceWorker: "/sw.js",
      push: {
        url: "/api/push/subscribe",
        applicationServerKey: "BPublicVapidKeyFromYourBackend...",
        params: {
          userId: window.__USER_ID__,
          locale: "fa-IR"
        },
        permissionDlg: ".permission-dialog",
        permissionSubmit: "#allow-notification"
      }
    };

    document.getElementById("deny-notification")
      .addEventListener("click", () => {
        document.querySelector(".permission-dialog").style.display = "none";
      });
  </script>
  <script src="/basiscore-2.39.6.min.js"></script>
  <script>
    $bc.run();

    $bc.util.addMessageHandler("flight-update", (message) => {
      $bc.setSource("flight.list", message.rows);
    });
  </script>
</body>
</html>
```

This example is intentionally close to a real production setup. It shows:

- explicit SW path,
- realistic VAPID placeholder,
- meaningful `params`,
- a custom-styled permission dialog,
- a separate dismiss button you wire yourself,
- and a downstream message handler that publishes a source.

The runtime takes care of the registration, permission flow, and subscription POST. The application takes care of UI design, message dispatch from the worker, and source updates after messages arrive.

---

## Verified pitfalls and implementation nuances

### 1. The default SW filename is rarely the right choice

`basiscore-serviceWorker.js` is a fallback, not a recommendation. Use an explicit string path in production.

### 2. The POST body is `multipart/form-data`, not JSON

This is the most common backend mismatch. Many push backends are written assuming JSON bodies; BasisCore sends `FormData`. Confirm both sides agree.

### 3. `permissionDlg` is required in practice

If `host.push` is set but `permissionDlg` does not exist on the page (or the selector returns nothing), the runtime will throw a DOM error inside the permission flow. Always wire both `permissionDlg` and `permissionSubmit` to real elements.

### 4. The runtime alerts on errors

Several error paths use `alert(...)` in addition to `console.error(...)`. That is by design for surfacing operational failures during integration, but it can be intrusive during heavy debugging sessions. Plan to silence those at a higher operational layer if your QA workflow demands quieter failure modes.

### 5. The subscription is not retried automatically

If `fetch(host.push.url, ...)` fails, the runtime logs and alerts but does not retry. Your backend should treat the absence of subscription data as a recoverable state and your application should provide a manual retry path if it matters.

### 6. Multi-instance pages register only once

This is correct behavior, not a bug. See the `_serviceWorkerAdded` discussion above.

### 7. Push permission is sticky

Once a user has granted permission, the dialog never re-appears. This is browser behavior, not BasisCore behavior, but it surprises teams during testing. Use the browser's site-permission UI to reset state during integration.

---

## Debugging checklist

When push notifications appear broken, work through these in order.

### 1. Is the service worker actually loaded?

Look for `Service worker from '<path>' register successfully!` in the console. If you see the error variant instead, the file does not exist at the resolved path or is being served with the wrong MIME type.

### 2. Does the user have notification permission?

Open DevTools → Application → Service Workers, and check `Notification.permission` in the console. If it is `"default"`, the permission dialog should appear; if it is `"denied"`, you must reset site permissions to test again.

### 3. Did `pushManager.subscribe(...)` succeed?

In DevTools → Application → Service Workers → Push, you should see an active subscription with an endpoint. If not, the most likely cause is a malformed `applicationServerKey`.

### 4. Did the POST to `push.url` actually go out?

Inspect the Network tab. The request should be `POST`, `multipart/form-data`, and contain `endpoint`, `p256dh`, `auth`, plus your `params` keys.

### 5. Did the backend accept the body?

If the request reaches the server but the server returns a non-2xx response, BasisCore logs and alerts `Error in send Push api subscription data send for server`. Check the backend's content-type expectations.

### 6. Is the service worker file actually a Push handler?

The BasisCore client is responsible for **registering** the worker and **posting** the subscription. It is not responsible for what the worker does when a push event arrives. If subscriptions exist but no UI updates appear, the gap is in your `/sw.js`, not in BasisCore.

### 7. Is the `addMessageHandler` correctly wired?

If your worker calls `client.postMessage({ type, message })` but no UI updates happen, confirm that `$bc.util.addMessageHandler(...)` returned `true` and that the `type` matches exactly between worker and page.

---

## When to use this subsystem

Use BasisCore's Service Worker / Push integration when:

- you genuinely need browser-level notifications,
- you control both the page and the backend that receives subscriptions,
- you are willing to maintain a real `/sw.js` and a working VAPID key infrastructure,
- and you can accept `multipart/form-data` on the subscription endpoint.

Avoid this subsystem when:

- you only need in-page real-time updates — use `connection.websocket.*` or `connection.chunkbased.*` instead (see [`06-host-configuration.md`](./06-host-configuration.md)),
- you do not own the backend or cannot adjust it to accept the FormData payload,
- or your application cannot meaningfully use push notifications when the browser is closed.

A WebSocket source is much simpler and almost always sufficient for live data while a tab is open. Push notifications are specifically for **background reach** — for telling the user something while they are not actively looking at your tab.

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, the push subsystem is a thin orchestrator around the standard Web Push API. It does the registration, the permission dialog, the subscription, and the FormData POST. Everything else — the worker file, the VAPID infrastructure, and the backend that consumes subscriptions — is your responsibility.

That framing is more useful in real projects than treating push as a single configuration option.

---

## Suggested progression

After this chapter, the most useful next readings are:

- [`06-host-configuration.md`](./06-host-configuration.md) for the broader host model and `connection.push.*` distinction
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md) for `$bc.util.addMessageHandler` in detail
- [`19-dom-events.md`](./19-dom-events.md) for the underlying `message` event mechanics
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md) for runtime log interpretation
- [`23-gaps-unverified.md`](./23-gaps-unverified.md) §4.6 for the current confidence boundary on deployment-side details

---

## Summary

Service Worker and Web Push in BasisCore Client v2.39.6 are implemented as a small but coherent activation pipeline:

- `tryAddServiceWorkerAsync()` registers a worker file (defaulting to `basiscore-serviceWorker.js`) and is guarded by `_serviceWorkerAdded`,
- `tryActivePushAPI(registration)` consumes `host.push` and orchestrates subscription,
- `tryActiveNotification(...)` drives a host-styled permission dialog through `permissionDlg` and `permissionSubmit`,
- the resulting subscription is posted to `host.push.url` as `multipart/form-data` containing `endpoint`, `p256dh`, `auth`, and any `params`,
- and `$bc.util.addMessageHandler(type, fn)` lets the running page receive structured messages from the worker after activation.

Treating those five facts as the working model is the version-accurate way to design, deploy, and debug Push Notifications on BasisCore-powered pages.
