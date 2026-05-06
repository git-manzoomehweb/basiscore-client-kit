# §30 — ChunkBased Streaming

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §6 Connection settings](./BasisCore-Complete-Reference-v2.39.6.md#6-host-configuration)
>
> Related chapters in this documentation pack:
> [`02-10-dbsource.md`](./02-10-dbsource.md),
> [`06-host-configuration.md`](./06-host-configuration.md),
> [`10-merge-strategies.md`](./10-merge-strategies.md),
> [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md),
> [`29-websocket-realtime-connections.md`](./29-websocket-realtime-connections.md),
> [`23-gaps-unverified.md`](./23-gaps-unverified.md)

This chapter explains **how the `connection.chunkbased.*` provider actually works in BasisCore Client v2.39.6, what the streaming-fetch lifecycle looks like, how the chunk parser greedily extracts JSON fragments, what the wire framing convention really is, why this provider does *not* auto-reconnect (unlike WebSocket), and what authoring patterns are safe in production**.

[`06-host-configuration.md`](./06-host-configuration.md) introduces ChunkBased as one of six connection providers. [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md) explains its two distinctive log lines. This chapter consolidates both views and goes deeper into the verified class body: the configuration shape, the parsing algorithm, the lifecycle, the optional `bodyFactory` and `onClose` callbacks, and the comparison with WebSocket that explains when each is the right tool.

---

## Why this chapter matters

ChunkBased is the most underestimated connection provider in BasisCore, because at first glance it looks like a slightly fancier `web` provider. In reality it is a fully streaming transport with its own framing convention, its own JSON-fragment extractor, and its own lifetime semantics.

Teams that adopt ChunkBased without understanding these details usually run into one of three issues:

1. The server sends a single complete JSON object instead of chunked fragments, and the runtime appears to "freeze" while waiting for more data.
2. The stream ends with `Invalid remain part of json` because the server forgot the trailing `,null]` framing marker.
3. The connection drops mid-flight and stays dropped — because ChunkBased, unlike WebSocket, does not automatically reconnect.

This chapter explains all three.

---

## Verified implementation evidence in v2.39.6

The `ChunkBasedConnectionOptions` class is one of the six connection providers selected through the `connection.{provider}.{name}` switch:

```javascript
case "chunkbased":
  conn = new ChunkBasedConnectionOptions(name, value);
  break;
```

Its verified constructor accepts both string and object forms:

```javascript
constructor(t, e) {
  super(t);
  this.maxRetry = 5;
  this.activeFetch = new Map();
  if (typeof e === "string") {
    this.url = e;
    this.method = HttpMethod.GET;
  } else {
    this.url = e.Connection;
    this.method = e.method ?? HttpMethod.GET;
    this.body = e.body;
    this.bodyFactory = e.bodyFactory;
    this.onClose = e.onClose;
  }
}
```

Five configurable fields are exposed through the object form: `Connection`, `method`, `body`, `bodyFactory`, and `onClose`. The verified `HttpMethod` enum supports `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `OPTIONS`, and `HEAD`.

The `loadDataAsync(...)` body implements the streaming pipeline using the `fetch(...)` API plus `ReadableStreamDefaultReader`, with a custom JSON-fragment extractor that we describe in detail below.

The `loadPageAsync(...)` method throws — chunk-based is data-only, just like WebSocket.

These four facts are the core of everything else in this chapter.

---

## The ChunkBased provider in one sentence

In BasisCore Client v2.39.6, the ChunkBased provider is **a one-shot streaming HTTP connection that opens a single `fetch` request, reads the response body chunk by chunk, greedily extracts JSON fragments separated by commas, terminates cleanly when the server closes the stream, and runs an optional `onClose` callback at termination — without any built-in retry**.

That single sentence accounts for everything else in the chapter.

---

## Configuration shapes

Two configuration shapes are accepted.

### String form

```javascript
const host = {
  settings: {
    "connection.chunkbased.feed": "https://stream.example.com/v2/orders"
  }
};
```

This is the simplest form. The string is used as the URL, and the method defaults to `GET`. No body, no body factory, no onClose.

### Object form

```javascript
const host = {
  settings: {
    "connection.chunkbased.feed": {
      Connection:  "https://stream.example.com/v2/orders",
      method:      "POST",
      body:        { tenant: "acme", verbose: true },
      bodyFactory: (context, sourceId, parameters) => ({
        tenant:  context.tryToGetSource("cms.session").rows[0].tenant,
        sourceId,
        parameters
      }),
      onClose: ({ withError, context }) => {
        if (withError) {
          context.logger.logError("ChunkBased ended with error");
        }
      }
    }
  }
};
```

All five fields are independently optional. The verified rules are:

- `Connection` — the URL. Required.
- `method` — any verified `HttpMethod` value. Defaults to `GET`.
- `body` — a static body object. Used directly when `bodyFactory` is absent.
- `bodyFactory` — a function or a string-eval'd expression. Wins over `body` when present.
- `onClose` — a function or a string-eval'd expression. Called once when the stream ends.

`bodyFactory` and `onClose` may be either real functions or strings that are passed through `eval(...)` at runtime. The string form exists so that authoring through declarative config files is possible, but it should be used with care — `eval` runs whatever you provide.

For the broader configuration model, see [`06-host-configuration.md`](./06-host-configuration.md).

---

## The full lifecycle

The verified `loadDataAsync(context, sourceId, parameters, onDataReceived)` body implements this sequence:

```
1. Local closure setup
   - Capture url, method, body, bodyFactory, activeFetch from `this`.
   - Define an inner function extractNextJSON(buffer, lookbackOffset).

2. Build a StreamPromise with name = this.Name and a getter that
   exposes activeFetch.get(sourceId) so the component side can
   abort the reader if needed.

3. Inside the StreamPromise constructor, define an async
   initAndConnect(reconnect) function that:

   a. Increments the retry counter (declared but never compared
      against maxRetry — see "No auto-reconnect" below).

   b. Builds the request init object:
      - method
      - if not GET:
          - resolve body (bodyFactory wins over body)
          - JSON.stringify(body) → init.body
          - init.headers["Content-Type"] = "application/json"

   c. Creates const request = new Request(url, init)
      and calls const response = await fetch(request).

   d. Logs "<url> Connected" (or "Reconnected" if reconnect=true).

   e. Acquires reader = response.body.getReader()
      and stores it in activeFetch.set(sourceId, reader).

   f. Enters the chunk-read loop:
      - Loop while !done:
        - {value, done: e} = await reader.read()
        - Decode value and append to remain buffer
        - Call extractNextJSON(remain, lookbackOffset)
        - For each parsed top-level object:
          - If setting.keepalive === false → close stream
          - If sources is non-empty → build Data[] and call
            onDataReceived(...). If it returns falsy → close.
        - Trim the consumed portion from remain
      - On exception inside the loop: console.error and continue.

   g. After the loop ends:
      - If remain.length > 0 AND remain !== ",null]":
          console.error("Invalid remain part of json", remain)
          hasError = true
        Else:
          console.log("End of chunked data...")
      - Delete the entry from activeFetch.
      - Call resolve() on the StreamPromise.
      - Log "<url> Disconnected".
      - If onClose is present:
          Resolve onClose function (eval if string).
          Call onClose({withError: hasError, context}).

4. Call initAndConnect(false) once.
```

This is similar in shape to the WebSocket lifecycle, but with two important structural differences described below.

---

## The `extractNextJSON` parsing algorithm

This is the most distinctive part of the ChunkBased implementation. The verified body is:

```javascript
const extractNextJSON = (buffer, lookbackOffset) => {
  let firstOpen = buffer.indexOf("{");
  let lastClose = buffer.lastIndexOf("}");

  while (lastClose > firstOpen && lastClose >= lookbackOffset) {
    const candidate = buffer.substring(firstOpen, lastClose + 1);
    try {
      return [JSON.parse("[" + candidate + "]"), lastClose + 1];
    } catch (e) {
      if (!(e instanceof SyntaxError)) console.error(e);
    }
    lastClose = buffer.substring(0, lastClose).lastIndexOf("}");
  }
  return null;
};
```

The algorithm has three properties worth understanding.

### 1. It wraps fragments in `[` and `]` to parse them as an array

The verified parse call is:

```javascript
JSON.parse("[" + candidate + "]")
```

So the server sends a comma-separated stream of objects:

```
{...frame1...},{...frame2...},{...frame3...}
```

and the parser turns that into:

```
[{...frame1...},{...frame2...},{...frame3...}]
```

This is why **the trailing `,null]` is the canonical end marker**: it is what the server should emit to complete the implicit JSON array. The parser specifically tolerates `,null]` as a clean terminator and does not log it as `Invalid remain part of json`.

### 2. It greedily looks for the largest possible chunk

The algorithm starts with the **last** closing brace in the buffer, tries to parse, and walks backward to earlier closing braces if parsing fails. This means a single `extractNextJSON` call can return multiple frames at once when several arrived in the same TCP buffer.

It also means partial frames at the end of the buffer are never consumed — they wait for the next chunk to arrive. This is the verified mechanism that handles network fragmentation.

### 3. Errors that are not `SyntaxError` are propagated

Most parse failures are `SyntaxError` — those are silently absorbed because the parser knows the candidate is incomplete. Any non-syntax error (out-of-memory, custom error from a transformed JSON.parse, etc.) is logged via `console.error`. In practice you will rarely see these.

---

## The wire envelope

After the parser extracts a top-level object, the runtime expects this shape:

```json
{
  "sources": [
    {
      "options": {
        "tableName": "orders.live",
        "keyFieldName": "orderId",
        "statusFieldName": "status",
        "mergeType": "append"
      },
      "data": [
        { "orderId": 12001, "amount": 49.99, "status": "added" }
      ]
    }
  ],
  "setting": {
    "keepalive": true
  }
}
```

This is **the same envelope as WebSocket**. The transport differs; the contract does not. Three rules.

### 1. The frame is published verbatim

Each entry in `sources[]` becomes a `Data(tableName, data, options)` object and is pushed through `onDataReceived(...)`. That means a chunk-based response can multiplex multiple BasisCore source ids into a single stream — exactly like WebSocket can.

### 2. `setting.keepalive: false` ends the stream cleanly

If a frame contains this flag, the runtime sets `done = true` and exits the read loop. The recognizable log line is:

```
Disconnect from <url> by server request
```

This is the verified, idiomatic way for the server to say "you can stop now" without forcing an abrupt close.

### 3. The stream end marker is `,null]` — *not* a literal source frame

After all real frames, the server should emit `,null]` (literally those four bytes). When the stream ends and `remain === ",null]"`, the runtime treats it as a clean end and logs:

```
End of chunked data...
```

If `remain` is any other non-empty content, the runtime logs:

```
Invalid remain part of json [<the leftover content>]
```

These two log lines — fully covered in [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md) — are the most reliable diagnostic for chunk-based stream health.

---

## No auto-reconnect

This is the single most important difference between ChunkBased and WebSocket, and it is easy to miss because the `maxRetry = 5` field exists in the constructor.

The verified `loadDataAsync` body increments a `retry` counter on each call to `initAndConnect`, but **`initAndConnect` is only called once** (with `false` as the argument) and the body never compares `retry` against `maxRetry` or schedules a reconnect.

In other words:

- the ChunkBased class declares `maxRetry = 5` in the constructor,
- but the actual stream loop has no recovery path when the underlying `fetch` or `reader.read()` throws,
- so a network drop mid-stream ends the StreamPromise without reconnecting.

This is the verified behavior in v2.39.6. It is intentional in the sense that ChunkBased is built around HTTP, where a dropped connection is normally surfaced through a non-2xx status or an explicit reader error, and the application is expected to decide whether to re-issue the request.

What this means in practice:

- if the server cleanly closes the stream → `End of chunked data...` → application is done,
- if the server emits `keepalive: false` → `Disconnect from <url> by server request` → application is done,
- if the network drops or the server crashes mid-stream → the read loop exits, `remain` is logged as `Invalid remain part of json`, and the StreamPromise resolves. **No reconnect happens.**

For applications that need resilience, this is something to handle at a higher layer — typically by destroying and recreating the consuming `<basis core="dbsource">` element through a `group` re-render, or by polling status from a `web` connection and conditionally restarting the chunk stream.

> See [`23-gaps-unverified.md`](./23-gaps-unverified.md) §4.5 for the broader confidence boundary on connection protocol details.

---

## The `onClose` callback contract

ChunkBased is the only connection provider with a verified `onClose` hook. It runs after the stream terminates, regardless of cause.

### Resolution

```javascript
const onCloseFn = typeof thisOnClose === "string" ? eval(thisOnClose) : thisOnClose;
onCloseFn({ withError: hasError, context });
```

So `onClose` accepts:

- a real function, or
- a string that is `eval`'d at termination time.

### Payload

The single argument is an object:

| field | meaning |
|---|---|
| `withError: true` | the stream ended with leftover non-`,null]` content (transport or framing failure) |
| `withError: false` | the stream ended cleanly (`End of chunked data...` or `keepalive: false`) |
| `context` | the BasisCore runtime context, useful for `setSource` / `tryToGetSource` |

### Authoring example

```javascript
const host = {
  settings: {
    "connection.chunkbased.feed": {
      Connection: "/api/stream",
      onClose: ({ withError, context }) => {
        if (withError) {
          // mark the data as stale
          context.setAsSource("ui.streamStatus", [{ status: "stale" }]);
        } else {
          context.setAsSource("ui.streamStatus", [{ status: "complete" }]);
        }
      }
    }
  }
};
```

This is the verified way to publish a "stream is over, here is why" signal from inside the connection provider, without involving the consuming command.

---

## The component-side StreamPromise pattern

ChunkBased returns the same `StreamPromise` shape as WebSocket. The consuming component (typically `<basis core="dbsource">`) holds the promise on `this.connection` and uses it for ongoing interaction.

The verified pattern is the same as for WebSocket:

```javascript
if (this.connection?.isOpen) {
  if (this.connection.connectionName !== sourceProvider) {
    throw new ClientException(...);
  }
  this.connection.send(params);     // sends through the underlying transport
} else {
  // open a new StreamPromise
}
```

But there is one important difference. **`StreamPromise.send(...)` for ChunkBased is effectively a no-op** because HTTP fetch streams are unidirectional. The bundle does not throw if you call `send` on a chunk-based connection, but the data is never delivered anywhere — there is no peer to receive it.

So in practice:

- WebSocket dbsources can update their parameters on the fly via `send`,
- ChunkBased dbsources cannot. To re-issue a stream with new parameters, the existing StreamPromise must complete or be aborted, and a fresh stream opened.

This is one of the practical reasons to choose between the two transports for a given workload.

For more on the StreamPromise interface itself, see [`29-websocket-realtime-connections.md`](./29-websocket-realtime-connections.md).

---

## Authoring example — incremental order feed

```html
<basis core="dbsource" name="orders" run="atclient">
  <member name="live">
    SELECT * FROM live_orders WHERE status IN ('placed', 'processing')
  </member>
</basis>

<script>
  const host = {
    autoRender: false,
    settings: {
      "connection.chunkbased.feed": {
        Connection: "/api/orders/stream",
        method: "POST",
        body: { tenant: "acme" }
      }
    }
  };
</script>
```

When the BasisCore runtime processes the `dbsource`:

1. It resolves the connection name to `feed` and finds the `ChunkBasedConnectionOptions` for it.
2. It calls `loadDataAsync("orders", "feed", params, onDataReceived)`.
3. The provider builds a `POST` request with the configured body and the BasisCore handshake params merged into a JSON body.
4. `fetch(request)` is awaited; the response stream is read chunk by chunk.
5. Each parsed frame becomes one or more `setSource(...)` calls.
6. When the server emits `,null]`, the stream ends cleanly.

What the server sends, conceptually, on the wire:

```
{"sources":[{"options":{"tableName":"orders.live","keyFieldName":"orderId","statusFieldName":"status","mergeType":"append"},"data":[{"orderId":12001,"amount":49.99,"status":"added"}]}]},
{"sources":[{"options":{"tableName":"orders.live","keyFieldName":"orderId","statusFieldName":"status","mergeType":"append"},"data":[{"orderId":12002,"amount":199.50,"status":"added"}]}]},
{"sources":[{"options":{"tableName":"orders.live","keyFieldName":"orderId","statusFieldName":"status","mergeType":"append"},"data":[{"orderId":12001,"amount":49.99,"status":"edited","shippedAt":"..."}]}]},
,null]
```

The `,null]` at the end is the framing terminator. Without it, the runtime logs `Invalid remain part of json` and the `onClose` payload reports `withError: true`.

For the merge-strategy details that make the `keyFieldName`/`statusFieldName`/`mergeType` work as upserts, see [`10-merge-strategies.md`](./10-merge-strategies.md).

---

## Recognizable runtime log patterns for ChunkBased

For quick reference, these are the verified log lines you will see for a healthy and unhealthy ChunkBased session.

| line | meaning |
|---|---|
| `<url> Connected` | initial fetch succeeded, response stream is open |
| `<url> Reconnected` | exists in the code path but **not actually triggered** in v2.39.6 (vestigial) |
| `Disconnect from <url> by server request` | server sent `keepalive: false` in a frame |
| `Disconnect from <url> by receiver request. maybe disposed!` | the consuming component returned false from onDataReceived |
| `End of chunked data...` | clean stream end with proper `,null]` terminator |
| `Invalid remain part of json [<content>]` | stream ended but framing was wrong |
| `<url> Disconnected` | StreamPromise resolves; logged after the end-of-stream message |

For the broader log-pattern catalog, see [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md).

---

## Verified pitfalls and implementation nuances

### 1. The trailing `,null]` is part of the contract

The runtime treats `,null]` as the only "clean leftover" at end-of-stream. If your server omits this terminator, every successful stream will log `Invalid remain part of json` even though the data itself was fine. Configure your server to emit the terminator after the last real frame.

### 2. There is no auto-reconnect

Unlike WebSocket, ChunkBased does not retry on transport failure. The `maxRetry = 5` field is declared but unused in the verified code path. Plan recovery at the application layer.

### 3. Frames must be top-level JSON objects separated by commas

The parser expects a stream of `{...},{...},{...}` and explicitly wraps with `[...]` before `JSON.parse`. So:

- a single complete JSON object that arrives in one chunk works,
- multiple objects separated by commas work,
- but a single JSON array `[{...},{...}]` does *not* — the parser would re-wrap it as `[[{...},{...}]]` and the inner array would be treated as one source frame.

Always emit objects, not arrays, at the top level.

### 4. `bodyFactory` runs once per `loadDataAsync` call

The body is computed exactly once when the stream is opened. Long-running streams keep using the same body. There is no way to mutate the body partway through; you must close and reopen.

### 5. `onClose` runs even on success

`onClose` is called regardless of whether the stream ended cleanly or with an error. Your callback should branch on `withError` to distinguish the two cases.

### 6. `eval` is used for string-form `bodyFactory` and `onClose`

Both fields support a string form that is `eval`'d at runtime. This is convenient for declarative config but is a code-execution surface. Never accept user-controlled content for these fields.

### 7. The fetch reader is stored in `activeFetch`

The same Map that WebSocket uses for `activeSockets` is used here. The `getSocket` getter on the StreamPromise returns the reader, so `connection.isOpen` reflects whether the reader is still active. Calling `reader.cancel()` from outside is one way to abort the stream, though the bundle does not expose a public API for this.

### 8. `loadPageAsync` throws

A `<basis core="call">` cannot use a ChunkBased connection. The verified body throws.

### 9. `Content-Type: application/json` is forced for non-GET methods

If the method is anything other than GET, the runtime adds `Content-Type: application/json` to the headers. There is no way to override this from configuration. Servers expecting `application/x-www-form-urlencoded` or other content types are not directly supported through ChunkBased.

### 10. Streams with `keepalive: false` resolve cleanly even mid-frame

If a frame contains both source data and `setting.keepalive: false`, the data is processed first, then the loop exits. Servers that want to send a final batch and close should do exactly this.

---

## Comparison with WebSocket

The two streaming providers in BasisCore overlap substantially. The verified differences are:

| aspect | WebSocket | ChunkBased |
|---|---|---|
| transport | WebSocket protocol | HTTP fetch + ReadableStream |
| URL scheme | `ws://` or `wss://` | `http://` or `https://` |
| handshake | `JSON.stringify(params)` first frame | request body (JSON-stringified) |
| HTTP methods | n/a | GET (default), POST, PUT, etc. |
| envelope | same `{sources, setting}` | same `{sources, setting}` |
| frame separation | one JSON per WebSocket message | comma-separated, terminated by `,null]` |
| auto-reconnect | yes, up to 5 attempts | **no** |
| client→server send | yes (`StreamPromise.send`) | no (HTTP is one-way after request) |
| `onClose` hook | no | yes |
| `bodyFactory` | no | yes |
| heartbeat | no (uses protocol-level keepalive) | no |
| typical use | sub-second realtime | progressive HTTP responses |
| infrastructure friendliness | requires WebSocket through proxies | works through any HTTP-capable proxy |

The biggest practical differences for choosing between them:

- **infrastructure**: ChunkBased works through every reverse proxy and CDN that supports HTTP. WebSocket may be blocked by older or stricter middleware.
- **resilience**: WebSocket auto-reconnects up to 5 times. ChunkBased does not. If short-lived network blips matter, prefer WebSocket.
- **bidirectionality**: WebSocket allows client-to-server messages after the handshake. ChunkBased does not.
- **simplicity**: ChunkBased is just an HTTP endpoint. Easier to develop, test, and instrument.

For applications where one-way server-push is sufficient and HTTP middleware compatibility matters, ChunkBased is often the right choice. For genuinely bidirectional or resilience-critical streams, WebSocket is the right choice.

For the WebSocket side, see [`29-websocket-realtime-connections.md`](./29-websocket-realtime-connections.md).

---

## Debugging guide

### 1. Confirm the configuration entry exists

```javascript
console.log(host.settings["connection.chunkbased.feed"]);
```

If it is `undefined`, the lookup key is wrong. The format is `connection.{provider}.{name}`.

### 2. Confirm the fetch actually opens

Open DevTools → Network and reload the page. The request should appear with status `200` (or another success code) and the body should be marked as streaming. If the request is shown as completed with a normal Content-Length header, your server is buffering the response and not actually streaming.

### 3. Confirm the chunk format

In DevTools → Network → click the request → Response. The visible body should show your stream of JSON objects separated by commas, ending with `,null]`. If you see a bare `{...}` or a complete JSON array `[{...}]`, the framing is wrong.

### 4. Confirm framing termination

If you see `Invalid remain part of json [...]` in the console, copy the leftover content and inspect it. The most common causes are:

- the server forgot the trailing `,null]`,
- the server sent extra whitespace or newlines that broke the parser's last-`}` heuristic,
- or the connection dropped mid-frame and the partial frame was left in the buffer.

### 5. Confirm the merge strategy

If updates arrive but appear to overwrite each other, you may need `mergeType: "append"` plus `keyFieldName` and `statusFieldName` in `options`. See [`10-merge-strategies.md`](./10-merge-strategies.md).

### 6. Confirm `onClose` ran

If you defined an `onClose` callback but it never runs, the stream may not have terminated yet — the callback runs only on stream end, not on each frame. Force a clean end during testing by emitting `setting.keepalive: false`.

### 7. Confirm there is no expectation of reconnect

If your server occasionally drops the stream and you expected the client to reconnect, that expectation is incorrect for ChunkBased. Either switch to WebSocket or implement reconnect at the consuming-component layer.

---

## When to use ChunkBased versus alternatives

Use ChunkBased when:

- the server emits a continuous or incremental HTTP response,
- you want to stay within HTTP infrastructure (proxies, load balancers, observability tooling),
- the stream is cleanly bounded (the server knows when to terminate),
- bidirectional communication is not needed,
- you can accept manual reconnect logic at the application layer.

Use **WebSocket** ([`29-websocket-realtime-connections.md`](./29-websocket-realtime-connections.md)) when:

- you need automatic reconnect,
- you need to send messages from client to server after the initial connection,
- updates are very frequent and message overhead matters,
- and your infrastructure supports `wss://` reliably.

Use **plain `web` with heartbeat** when:

- updates are infrequent (multiple seconds or longer between updates),
- a single complete response per poll is sufficient,
- and the server cannot easily produce a streaming endpoint.

For most "fire a query, stream incremental results, close cleanly" workloads, ChunkBased is the simplest fit.

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, a ChunkBased connection is **a one-shot HTTP fetch whose response body is parsed greedily as a comma-separated stream of JSON objects, terminated by `,null]`, with an optional `onClose` callback at the end and no automatic recovery from transport failures**.

Internalizing that single picture explains every authoring choice and every debugging step in the rest of the chapter.

---

## Suggested progression

After this chapter, the most useful next readings are:

- [`29-websocket-realtime-connections.md`](./29-websocket-realtime-connections.md) for the realtime alternative
- [`02-10-dbsource.md`](./02-10-dbsource.md) for the typical authoring entry point
- [`10-merge-strategies.md`](./10-merge-strategies.md) for incremental update semantics
- [`06-host-configuration.md`](./06-host-configuration.md) for connection registration
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md) for the `Invalid remain part of json` and `End of chunked data...` patterns

---

## Summary

The ChunkBased connection provider in BasisCore Client v2.39.6 is implemented as:

- a `ChunkBasedConnectionOptions` class with five configurable fields (`Connection`, `method`, `body`, `bodyFactory`, `onClose`),
- a one-shot `fetch(...)` request whose body is consumed by a `ReadableStreamDefaultReader`,
- a greedy JSON-fragment extractor that wraps comma-separated objects in `[...]` before parsing,
- a wire envelope identical to WebSocket: `{ sources: [...], setting?: { keepalive } }`,
- a clean-end terminator of `,null]`, with `Invalid remain part of json [...]` for any other leftover,
- an optional `onClose({withError, context})` callback,
- and no automatic reconnect, despite the vestigial `maxRetry = 5` field on the class.

Treating those seven facts as the working model is the version-accurate way to design, deploy, and debug streaming-HTTP integration on a BasisCore page.
