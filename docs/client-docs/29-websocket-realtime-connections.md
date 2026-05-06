# §29 — WebSocket Realtime Connections

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §6 Connection settings](./BasisCore-Complete-Reference-v2.39.6.md#6-host-configuration)
>
> Related chapters in this documentation pack:
> [`02-10-dbsource.md`](./02-10-dbsource.md),
> [`06-host-configuration.md`](./06-host-configuration.md),
> [`10-merge-strategies.md`](./10-merge-strategies.md),
> [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md),
> [`23-gaps-unverified.md`](./23-gaps-unverified.md)

This chapter explains **how the `connection.websocket.*` provider actually works in BasisCore Client v2.39.6, what the full lifecycle of a WebSocket connection looks like, what the wire-level message format is, how reconnect logic is implemented, what the recognizable runtime log patterns mean, why heartbeats are *not* part of the WebSocket provider, and what authoring patterns are safe in production**.

[`06-host-configuration.md`](./06-host-configuration.md) introduces the `connection.websocket.*` provider as one of six connection families. This chapter goes deeper: the verified class body, the handshake sequence, the message envelope, the reconnect counter, the four kinds of disconnect, and the component-side `StreamPromise` interface that lets a `dbsource` keep the socket alive across multiple parameter changes.

---

## Why this chapter matters

WebSocket is the most stateful and most operationally subtle of all BasisCore connection providers. Unlike `web` (HTTP request/response) or `local` (in-browser data), a WebSocket connection has:

- a **lifetime** that spans many source updates,
- a **reconnect policy** with a fixed maximum,
- a **wire envelope** that the server must produce in a specific shape,
- and **four distinct disconnect causes** that look identical from the outside but mean different things.

Teams that adopt WebSocket without understanding these details usually run into one of three issues:

1. the connection opens, but no rows ever appear (envelope shape mismatch),
2. the connection drops after five retries and never recovers (`maxRetry` is not configurable),
3. the component re-creates the socket on every parameter change instead of reusing it (missing the `connection` field on the component).

This chapter explains all three.

---

## Verified implementation evidence in v2.39.6

The bundle exposes WebSocket as one branch of the connection-provider switch:

```javascript
switch (provider) {
  case "web":         conn = new WebConnectionOptions(name, value);        break;
  case "chunkbased":  conn = new ChunkBasedConnectionOptions(name, value); break;
  case "websocket":   conn = new WebSocketConnectionOptions(name, value);  break;
  case "local":       conn = new LocalConnectionOptions(name, value, ctx); break;
  case "rest":        conn = new RestConnectionOptions(name, value);       break;
  case "push":        conn = new PushConnectionOptions(name, value);       break;
}
```

The verified WebSocket class extends a generic `ConnectionOptions` base and provides three methods:

- `loadDataAsync(context, sourceId, params, onDataReceived)` — opens the socket and returns a `StreamPromise`,
- `TestConnectionAsync(...)` — currently a no-op that resolves to `true`,
- `loadPageAsync(...)` — throws `"WebSocket call not implemented."` (WebSocket is data-only, not page-loading).

Configuration:

- `maxRetry` is hard-coded to `5` in the constructor and not configurable through host options.
- `url` is read from either the string form or from the `Connection` field of an object form.

The verified `StreamPromise` class is a small `Promise` subclass with three additional members:

- `connectionName` — the provider name as registered in `host.settings`,
- `send(payload)` — JSON-stringifies and sends to the underlying socket,
- `isOpen` — boolean true if a socket is currently bound.

These six facts are the core of everything else in this chapter.

---

## The WebSocket provider in one sentence

In BasisCore Client v2.39.6, the WebSocket provider is **a long-lived, server-push-driven connection that opens once per source id, sends a JSON handshake immediately on `onopen`, listens for source-shaped JSON messages on `onmessage`, and reconnects up to five times automatically when the connection drops mid-flight**.

That single sentence accounts for everything else in the chapter.

---

## Configuration shape

Two configuration shapes are accepted.

### String form

```javascript
const host = {
  settings: {
    "connection.websocket.live": "wss://stream.example.com/v2/feed"
  }
};
```

This is the most common form. The string is used directly as the WebSocket URL.

### Object form

```javascript
const host = {
  settings: {
    "connection.websocket.live": {
      Connection: "wss://stream.example.com/v2/feed"
    }
  }
};
```

The object form reads the URL from the `Connection` property. In the verified bundle, no other fields are consumed by the WebSocket provider's constructor, so the object form is currently equivalent to the string form. It exists for symmetry with other providers and may be extended in future versions.

For the broader configuration model, see [`06-host-configuration.md`](./06-host-configuration.md).

---

## The full lifecycle

The verified `loadDataAsync(context, sourceId, params, onDataReceived)` body implements this sequence:

```
1. Existing-socket check
   - If activeSockets.get(sourceId) returns a socket, close it and log:
     "Disconnect from <url> by client request"
   - Then drop the entry from activeSockets.

2. Construct a StreamPromise with name = this.Name and a getter
   for activeSockets.get(sourceId).

3. Inside the StreamPromise constructor, define a recursive "u(reconnect)"
   function that:

   a. Increments the retry counter d.
   b. Creates a new WebSocket(url).
   c. Initializes lastError = null.
   d. Wires four event handlers:

      onopen:
        - activeSockets.set(sourceId, socket)
        - Logs "<url> Connected" (or "Reconnected" if reconnect is true)
        - Sends JSON.stringify(params) as the handshake.

      onclose:
        - Removes the socket from activeSockets.
        - If lastError is non-null AND d < maxRetry (5):
            Logs "Try reconnect To <url>"
            Calls u(true) to reconnect, resets lastError to null.
          Else if lastError is null (clean close):
            Resolves the StreamPromise.
            Logs "<url> Disconnected"
          Else:
            Rejects the StreamPromise with lastError.

      onerror:
        - Logs "Error On '<url>'"
        - Stores the error in lastError.

      onmessage:
        - Tries to parse event.data as JSON.
        - If parsed has setting.keepalive === false:
            Logs "Disconnect from <url> by server request"
            Closes the socket.
        - If parsed.sources is non-empty:
            Maps each entry to a Data(tableName, data, options).
            Calls onDataReceived(dataArray).
            If onDataReceived returns falsy:
              Logs "Disconnect from <url> by receiver request..."
              Closes the socket.
        - Catches and logs JSON-parse errors as
          "Error in process WebSocket received message".

   e. Calls u(false) once to start the first connection.

4. Returns the StreamPromise.
```

Three things from this flow are worth highlighting.

### 1. The handshake is `JSON.stringify(params)`, not an empty open

The same params that a `dbsource` would send in an HTTP body — typically `{ command, dmnid }` — are sent as the very first WebSocket frame after `onopen`. That means the **server must read the first frame** to know what data to start streaming. A WebSocket server that just streams unsolicited will not work; it has to consume the handshake frame first.

### 2. Reconnect is gated by `lastError`, not by close code

The bundle decides whether to reconnect based on whether `onerror` ran during the socket's life:

- if an error happened → treat the close as unexpected → reconnect (up to 5 times),
- if no error happened → treat the close as clean → resolve the StreamPromise and stop.

This means a normal, server-side `socket.close()` with no preceding error will not trigger a reconnect. That is good for clean shutdown, but it means a server that wants the client to reconnect must close abruptly after sending an error, or use the `setting.keepalive=false` mechanism described below.

### 3. `maxRetry = 5` is fixed

There is no host option to tune this. After five consecutive reconnect attempts that all error out, the StreamPromise rejects and the source becomes permanently unavailable until the page is reloaded or the component is re-initialized.

---

## The message envelope

The verified `onmessage` handler expects messages of this shape:

```json
{
  "sources": [
    {
      "options": {
        "tableName": "products.live",
        "keyFieldName": "id",
        "statusFieldName": "status",
        "mergeType": "append"
      },
      "data": [
        { "id": 1, "name": "Laptop", "price": 1200, "status": "added" },
        { "id": 2, "name": "Phone", "price": 600,  "status": "added" }
      ]
    }
  ],
  "setting": {
    "keepalive": true
  }
}
```

Three rules.

### 1. `sources` is an array — multiple sources can arrive in one frame

Each entry has its own `tableName` and its own `options`. That makes the envelope efficient for "burst" updates: a server can publish several related sources in a single WebSocket frame.

### 2. `options.tableName` is the published source id

Whatever string the server puts here becomes the BasisCore source name. There is no implicit mapping based on the connection name. So a connection named `live` can deliver sources called `products.live`, `orders.alerts`, `system.status`, etc.

### 3. `setting.keepalive === false` is the soft-disconnect signal

If a frame contains `setting.keepalive: false`, the client will close the socket after processing whatever else is in the frame. This is the verified, idiomatic way for the server to say "you can stop now" without forcing the client into the reconnect loop.

The recognizable log line for this case is:

```
Disconnect from <url> by server request
```

For the broader log-pattern catalog, see [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md).

### Honoring `keyFieldName`, `statusFieldName`, and `mergeType`

Each `Data` object built from the envelope passes its options to `setSource(...)`, which honors the merge model documented in [`10-merge-strategies.md`](./10-merge-strategies.md). That is how a WebSocket can emit "patch updates" rather than full snapshots:

- `mergeType: "replace"` — replace the whole source (snapshot semantics)
- `mergeType: "append"` with `keyFieldName` and `statusFieldName` — incremental upsert/delete
- `mergeType: "append"` without keys — pure append-only feed

For most live-data scenarios, `append` with keys is the right choice. It lets a single open socket carry hours of incremental updates without ever resending the whole dataset.

---

## The four kinds of disconnect

This is one of the most useful sections in the chapter, because the four causes look almost identical from the page's perspective but mean very different things operationally.

| log line | cause | behavior |
|---|---|---|
| `Disconnect from <url> by client request` | the page itself called `loadDataAsync(...)` again with new params | the previous socket is explicitly closed before the new one opens |
| `Disconnect from <url> by server request` | the server sent `setting.keepalive: false` | clean shutdown, no reconnect, StreamPromise resolves |
| `Disconnect from <url> by receiver request. maybe disposed!` | the `onDataReceived` callback returned falsy | the consuming component is gone or rejected the data; the socket is closed |
| `<url> Disconnected` | a normal `onclose` with no preceding error | clean shutdown, no reconnect, StreamPromise resolves |
| `Try reconnect To <url>` | a normal `onclose` after an `onerror` event | reconnect attempt; up to 5 total |

Reading these in order tells you exactly what happened. For example:

```
wss://stream.example.com Connected
Error On 'wss://stream.example.com'
Try reconnect To wss://stream.example.com
wss://stream.example.com Reconnected
```

means: the original connection failed with an error, the runtime reconnected, and the reconnect succeeded. No action is needed.

But:

```
wss://stream.example.com Connected
Error On 'wss://stream.example.com'
Try reconnect To wss://stream.example.com
Error On 'wss://stream.example.com'
Try reconnect To wss://stream.example.com
... (×3 more)
```

ending without a `Reconnected` line means the runtime exhausted its 5 retries. The source will not update again on this page.

---

## The component-side StreamPromise pattern

When a `dbsource` (or another command) connects through WebSocket, it stores the returned `StreamPromise` on `this.connection` and uses it for subsequent updates instead of opening a new socket each time.

The verified pattern is:

```javascript
async loadDataAsync() {
  const sourceProvider = await this.getAttributeValueAsync("source");
  const params = {
    command: this.node.outerHTML,
    dmnid:   this.context.options.getDefault("dmnid")
  };

  if (this.connection?.isOpen) {
    if (this.connection.connectionName !== sourceProvider) {
      throw new ClientException(
        `Source attribute can't change when socket is open. ` +
        `Valid connection is '${this.connection.connectionName}'`
      );
    }
    this.connection.send(params);
  } else {
    const promise = this.context.loadDataAsync(
      this.id, sourceProvider, params, this.processLoadedDataSet.bind(this)
    );
    if (promise instanceof StreamPromise) {
      this.connection = promise;
    } else {
      await promise;
    }
  }
}
```

Three rules follow.

### 1. The first call opens the socket

If `this.connection` is missing or closed, the runtime calls `context.loadDataAsync(...)`, which dispatches to the WebSocket provider, which returns a `StreamPromise`. The component stores that promise as `this.connection` so it can be reused.

### 2. Subsequent calls reuse the open socket via `send`

When parameters change (for example because a watched source updated and triggered a re-run), the component calls `this.connection.send(newParams)` instead of opening a new socket. The server is expected to handle this as "the client wants new data" — typically by replying with a fresh source frame.

### 3. The connection name cannot change mid-life

If the `source` attribute changes from `"live"` to `"snapshot"` while the socket is open, the runtime throws:

```
Source attribute can't change when socket is open. Valid connection is 'live'
```

This is by design. WebSocket connections are coupled to a single transport definition, so changing the underlying connection requires explicitly closing the socket first.

The way to "switch connections" is to close and reopen — typically by destroying the component and re-creating it through a `group` re-render or a re-bound `bc-triggers` cycle.

---

## Why heartbeats are not part of WebSocket

This is a common point of confusion, because the host settings include `default.source.heartbeatverb: "GET"` and the master reference mentions heartbeats. Both apply to the **`web` provider only**, not WebSocket.

The verified bundle confirms:

- the `web` connection's `loadDataAsync` calls `context.checkSourceHeartbeatAsync(...)` which uses `Heartbeat`, `HeartbeatVerb`, and `default.source.heartbeatverb` to make a periodic HTTP request,
- the `websocket` connection's `loadDataAsync` does **not** reference any of these.

WebSocket has its own keep-alive mechanism in the protocol itself (browser-level ping/pong frames), and BasisCore relies on that. Application-level keep-alive is the server's job, typically implemented as periodic empty `sources: []` frames or as a longer-lived idle-timeout policy.

So:

- on the `web` provider, you configure `Heartbeat` and `HeartbeatVerb` to keep the source liveness check ticking,
- on the `websocket` provider, you do not configure heartbeats; the protocol handles low-level keep-alive and your server decides what application-level signals to send.

For more on the `web` provider, see [`06-host-configuration.md`](./06-host-configuration.md) → `connection.web.*`.

---

## Authoring example — a live ticker

```html
<basis core="dbsource" name="ticker" run="atclient">
  <member name="prices">
    SELECT symbol, price, ts FROM live_prices WHERE category = 'tech'
  </member>
</basis>

<script>
  const host = {
    autoRender: false,
    settings: {
      "connection.websocket.live": "wss://stream.example.com/feed"
    }
  };
</script>
```

When the BasisCore runtime processes the `dbsource`:

1. It reads `source="..."` (omitted here — defaults vary by deployment) and resolves it against the connection registry.
2. It calls `context.loadDataAsync("ticker", connectionName, params, onDataReceived)`.
3. The connection registry returns the `WebSocketConnectionOptions` for `live`.
4. A new WebSocket opens to `wss://stream.example.com/feed`.
5. On `onopen`, the page sends `JSON.stringify(params)`.
6. The server reads the handshake and starts streaming source frames.
7. Each frame becomes a `setSource(...)` call, which triggers any commands bound to `ticker.prices` to re-render.

What the server should do, on the wire:

```json
{ "sources": [{ "options": { "tableName": "ticker.prices", "keyFieldName": "symbol", "statusFieldName": "status", "mergeType": "append" }, "data": [
  { "symbol": "AAPL", "price": 175.20, "ts": "...", "status": "added" }
]}], "setting": { "keepalive": true } }
```

Then incremental updates:

```json
{ "sources": [{ "options": { "tableName": "ticker.prices", "keyFieldName": "symbol", "statusFieldName": "status", "mergeType": "append" }, "data": [
  { "symbol": "AAPL", "price": 175.45, "ts": "...", "status": "edited" }
]}] }
```

The runtime applies these as upsert operations on the `ticker.prices` source, and any rendered `<basis core="print" datamembername="ticker.prices">` reflects the new prices automatically.

For the merge-strategy details, see [`10-merge-strategies.md`](./10-merge-strategies.md).

---

## Authoring example — multi-source streaming dashboard

```html
<basis core="dbsource" name="ops" run="atclient">
  <member name="alerts">SELECT * FROM ops_alerts</member>
  <member name="metrics">SELECT * FROM ops_metrics</member>
</basis>
```

Although this is one `dbsource` element with two members, only **one socket** is opened — because the `loadDataAsync` call uses the source id of the parent element. The server sees one handshake and is expected to respond with frames whose `sources[].options.tableName` discriminates between `ops.alerts` and `ops.metrics`:

```json
{ "sources": [
  { "options": { "tableName": "ops.alerts",  ... }, "data": [...] },
  { "options": { "tableName": "ops.metrics", ... }, "data": [...] }
]}
```

This is why the message envelope has a `sources` *array*: a single socket can multiplex multiple BasisCore source ids.

---

## Verified pitfalls and implementation nuances

### 1. The handshake frame is required

The very first thing a WebSocket sends after `onopen` is `JSON.stringify(params)`. If your server is not reading or expecting this frame, the data flow will not start. Confirm that your server consumes the handshake before responding.

### 2. `maxRetry = 5` is final

There is no way to extend retries beyond five through host configuration. If you need long-running resilience across major outages, you should detect the failure at the application layer and re-create the BasisCore component (for example, by destroying and recreating the surrounding `group`).

### 3. The reconnect counter does not reset on success

The verified counter `d` increments on every connection attempt and is not reset when an attempt succeeds. So a session that has had 3 failed reconnects has only 2 retries remaining, even after a successful reconnect. This is an implementation detail with practical consequences: a long-running session that occasionally reconnects can eventually exhaust its retries and stop. Page reload is the only recovery.

> See [`23-gaps-unverified.md`](./23-gaps-unverified.md) §4.5 for the broader confidence boundary on connection protocol details.

### 4. JSON parse errors are logged but not fatal

If the server sends malformed JSON, the runtime logs `Error in process WebSocket received message` and continues listening. That is robust, but it means a malformed frame is silently lost. Validate your server output during integration testing.

### 5. Receiver-reject does close the socket

If `onDataReceived` returns falsy (typically because the consuming component has been disposed), the socket is closed. This is correct: a closed component should not keep a socket alive. But it means that **disposing a `dbsource` does close the socket** — re-rendering it requires opening a fresh connection.

### 6. Connection name is immutable while open

Changing the `source` attribute on an open `dbsource` throws a `ClientException`. Always close before switching. The simplest way is to put the dbsource inside a `group` and trigger group disposal.

### 7. WebSocket has no `loadPageAsync`

A `<basis core="call">` cannot use a WebSocket connection. Calling it through `connection.websocket.*` throws `WebSocket call not implemented.` because page loading is HTTP/streaming-oriented.

### 8. `wss://` is required for HTTPS pages

Modern browsers refuse mixed-content WebSocket connections. If your page is on HTTPS, your connection URL must be `wss://`, not `ws://`. The runtime does not detect this for you; it just gets a browser-level connection error and triggers the reconnect loop.

### 9. No built-in authentication

The bundle does not add headers, cookies, or auth payloads to the WebSocket handshake. Authentication has to ride on:

- query-string tokens in the URL (e.g., `wss://stream.example.com/feed?token=<jwt>`),
- cookies that the browser will attach automatically (subject to Same-Site policy),
- or the first JSON frame containing credentials (if the server accepts that).

### 10. Multiple BasisCore instances open multiple sockets

If two `<basis core="dbsource">` elements use the same `connection.websocket.live`, two separate WebSocket connections are opened — one per element, each keyed by its own source id. There is no socket pooling. This is normal for low-volume cases but can be surprising at scale.

---

## Recognizable runtime log patterns for WebSocket

For quick reference, these are the verified log lines you will see for a healthy and unhealthy WebSocket session.

| line | meaning |
|---|---|
| `<url> Connected` | initial open succeeded |
| `<url> Reconnected` | retry succeeded |
| `Try reconnect To <url>` | onclose after onerror; a retry is starting |
| `Error On '<url>'` | onerror fired with `<error object>` |
| `Disconnect from <url> by client request` | the page closed the socket explicitly |
| `Disconnect from <url> by server request` | server sent `keepalive: false` |
| `Disconnect from <url> by receiver request. maybe disposed!` | the consuming component returned false from onDataReceived |
| `<url> Disconnected` | clean close, no error, StreamPromise resolves |
| `Error in process WebSocket received message` | onmessage threw; usually JSON parse error |

For the full log-pattern catalog including `cms.*`, source publication, and chunk-based streams, see [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md).

---

## Debugging guide

### 1. Confirm the connection registry has the entry

```javascript
console.log(host.settings["connection.websocket.live"]);
```

If this is undefined, the configuration is wrong. The lookup key is `connection.{provider}.{name}` and the lookup is case-insensitive.

### 2. Confirm the URL is reachable

Open DevTools → Network → WS, reload the page, and check whether a connection attempt is made and whether it succeeds. Browser-level errors (CORS, certificate, blocked port) appear here, not in the BasisCore logs.

### 3. Confirm the handshake is sent

In DevTools → Network → WS → Messages, the very first outgoing frame should be the JSON-stringified params. If the server is silent, it might be waiting for this frame.

### 4. Confirm the envelope shape

If the connection opens but no source is published, log the raw frame:

```javascript
// temporarily, in your server's test environment
ws.send(JSON.stringify({ sources: [/* ... */] }));
```

Compare against the documented envelope. The most common shape mismatches are:

- missing `options.tableName`,
- `data` not being an array,
- nesting `sources` inside another wrapper.

### 5. Confirm the merge strategy

If updates arrive but appear to overwrite each other instead of accumulating, you may need `mergeType: "append"` plus `keyFieldName` plus `statusFieldName` in `options`. See [`10-merge-strategies.md`](./10-merge-strategies.md).

### 6. Confirm the reconnect counter

If the source goes silent after several minutes and never recovers, you have likely exhausted the 5 retries. There is no client-side recovery beyond reload; address the underlying network or server issue first.

---

## When to use WebSocket versus alternatives

Use WebSocket when:

- the data is genuinely realtime (sub-second updates expected),
- the server already has a WebSocket-capable infrastructure,
- you want bidirectional communication after the handshake,
- and your hosting environment supports long-lived `wss://` connections through any reverse proxies.

Use **chunked streaming** ([`30-chunkbased-streaming.md`](./30-chunkbased-streaming.md), upcoming) when:

- you want one-way server-push semantics over plain HTTP,
- your infrastructure does not support WebSocket through its proxies,
- or you prefer a request/response shape that maps naturally to existing HTTP middleware.

Use **plain `web` connection with heartbeat** when:

- updates are infrequent (multiple seconds or longer between updates),
- the data fits a simple request/response model,
- and adding stateful infrastructure is not worth the complexity.

For low-frequency dashboards, `web` with heartbeat is often a better choice than WebSocket. WebSocket pays its weight only for genuinely live streams.

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, a WebSocket connection is **a long-lived multiplexed channel keyed by source id, fed by a JSON-envelope contract, reconnect-protected for up to 5 attempts, and steered by both the page (via `send`) and the server (via `keepalive: false`)**.

Internalizing that single picture explains every authoring choice and every debugging step in the rest of the chapter.

---

## Suggested progression

After this chapter, the most useful next readings are:

- [`30-chunkbased-streaming.md`](./30-chunkbased-streaming.md) for the streaming-HTTP alternative
- [`02-10-dbsource.md`](./02-10-dbsource.md) for the typical authoring entry point
- [`10-merge-strategies.md`](./10-merge-strategies.md) for the source-update model
- [`06-host-configuration.md`](./06-host-configuration.md) for connection registration
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md) for detailed log interpretation

---

## Summary

The WebSocket connection provider in BasisCore Client v2.39.6 is implemented as:

- a `WebSocketConnectionOptions` class with a hard-coded `maxRetry = 5`,
- a lifecycle that includes handshake-on-open (sending `JSON.stringify(params)`), JSON-envelope decoding on each message, a reconnect loop gated by an error flag, and clean termination on `keepalive: false` or receiver rejection,
- a `StreamPromise` returned to the calling component, exposing `send(...)`, `isOpen`, and `connectionName` for ongoing interaction,
- a strict envelope contract: `{ sources: [{ options: { tableName, keyFieldName, statusFieldName, mergeType }, data: [...] }], setting?: { keepalive } }`,
- four distinguishable disconnect causes that map to different log lines,
- and intentionally no application-level heartbeat — the protocol's own keep-alive plus optional server-driven empty frames are the supported model.

Treating those six facts as the working model is the version-accurate way to design, deploy, and debug realtime WebSocket integration on a BasisCore page.
