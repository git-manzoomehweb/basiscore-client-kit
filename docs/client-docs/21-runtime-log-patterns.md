# §21 — Runtime Log Patterns

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §21 Runtime Log Patterns (for Debugging)](./BasisCore-Complete-Reference-v2.39.6.md#21-runtime-log-patterns-for-debugging)

This chapter explains **the recurring console log patterns that appear in BasisCore Client, where those messages come from in the uploaded source, what each pattern usually means at runtime, how to interpret them during troubleshooting, and which patterns are implementation-level facts versus higher-level debugging conventions**.

BasisCore does not expose a giant formal logging framework with named log codes.
Instead, it produces a fairly small set of repeated message shapes through:

- the startup banner,
- the repository/source system,
- connection providers,
- callback and renderable error paths,
- and the default console logger.

That may look simple, but in practice these repeated messages are extremely useful.
A developer who can read the log stream correctly can usually answer questions like these very quickly:

- Did the client runtime actually start?
- Were the built-in sources created?
- Did my source publish succeed?
- Is a component listening to the source I think it is listening to?
- Did a stream connect and disconnect normally, or because of an error?
- Did a WebSocket reconnect?
- Is the receiver disposing a stream on purpose?
- Is chunked JSON parsing failing because the server emitted invalid trailing data?

This chapter turns those repeated console messages into a practical debugging guide.

It connects closely to:

- [`01-library-entry-point.md`](./01-library-entry-point.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`07-builtin-sources.md`](./07-builtin-sources.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`11-component-priority.md`](./11-component-priority.md)
- [`14-call-command.md`](./14-call-command.md)
- [`15-api-command.md`](./15-api-command.md)
- [`19-dom-events.md`](./19-dom-events.md)
- [`22-component-classes.md`](./22-component-classes.md)

---

## Why this chapter matters

Many JavaScript developers look at BasisCore logs only when something is already broken.
That is understandable, but it misses the biggest advantage of the runtime log stream:

> **The logs form a chronological map of the client lifecycle.**

In a healthy page, the flow usually looks like this:

1. the runtime banner appears,
2. built-in sources are published,
3. command handlers register against source ids,
4. explicit sources are added or updated,
5. network-backed providers connect,
6. consumers receive data and re-render,
7. and connections disconnect for a recognizable reason.

When a page is unhealthy, the log stream usually breaks at one of those transitions.
So the most useful way to read BasisCore logs is not line-by-line in isolation, but as a pipeline.

A good working model is:

> **Most BasisCore log messages describe one of four things: startup, source publication, handler wiring, or connection state.**

Once you internalize that model, the console becomes much easier to read.

---

## The relevant implementation files in the uploaded source

The most useful uploaded files for this chapter are:

```text
src/index.ts
src/logger/ConsoleLogger.ts
src/repository/Repository.ts
src/options/connection-options/ChunkBasedConnectionOptions.ts
src/options/connection-options/WebSocketConnectionOptions.ts
src/component/source/CallbackComponent.ts
src/component/renderable/base/RenderableComponent.ts
basiscore-2.39.6.min.js
BasisCore-Complete-Reference-v2.39.6.md
```

These files show the main log-producing paths.
They also reveal an important fact:

- some messages are emitted through the injected `ILogger`,
- some are emitted directly with `console.log(...)` or `console.error(...)`,
- and some are higher-level patterns inferred from observed runtime output.

That distinction matters because not every log line is configurable in the same way.

---

# Part 1 — The logging model in BasisCore

## The default logger is intentionally thin

The uploaded `ConsoleLogger.ts` is very small:

```ts
export default class ConsoleLogger implements ILogger {
  public logSource(source: ISource): void {
    console.log(source);
    console.log(JSON.stringify(source?.rows, null, " "));
    console.table(source?.rows);
  }

  public logError(message: string, exception: Error): void {
    console.error(message, exception);
  }

  public logInformation(message?: any, ...optionalParams: any[]): void {
    if (optionalParams && optionalParams.length > 0) {
      console.info(message, optionalParams);
    } else {
      console.info(message);
    }
  }

  public logWarning(message: string): void {
    console.warn(message);
  }
}
```

This tells us that BasisCore logging is not a structured telemetry subsystem.
It is a console-oriented diagnostics layer.

That has several consequences:

- log messages are human-readable rather than machine-coded,
- most message patterns are string-based,
- logs are easy to inspect in browser devtools,
- and if you replace the logger in a customized build, the visible output can change.

So the patterns in this chapter should be read as **verified default runtime patterns**, not as immutable protocol guarantees.

---

## Two different kinds of runtime messages

The BasisCore console stream normally contains two kinds of messages.

### 1. Framework lifecycle messages

These are messages such as:

- startup banner,
- source added/updated,
- handler added/removed,
- wait-for-source,
- connected/disconnected,
- reconnect attempt,
- chunk parsing issues.

These are the most useful messages for debugging framework behavior.

### 2. Source preview messages

These appear when the runtime explicitly logs a whole source object and its rows.
That is a different class of output:

- object dump,
- JSON dump,
- console table.

These are less about lifecycle and more about data inspection.

That distinction helps because a crowded console is often a mix of both.

---

# Part 2 — The startup banner

## The recognizable banner

One of the first visible runtime signals is the startup banner emitted in `src/index.ts`:

```ts
console.log(
  `
______           _                               _ _            _
...
%cWelcome To BasisCore Ecosystem%c
...
version:2.39.7`,
  ...
);
```

The exact ASCII art is not operationally important.
What matters is that the page emits a recognizable startup banner with a version string.

### What this log means

If you see the banner, you know at least these things are true:

- the library file loaded,
- the script executed,
- the wrapper factory was constructed,
- and the bootstrapping code reached its top-level initialization path.

### What this log does **not** guarantee

The banner alone does **not** prove that:

- `$bc.run()` has already rendered your page,
- all commands were parsed successfully,
- a specific source exists,
- or every downstream connection is healthy.

It only proves that the client runtime started.

---

## Version-string caution

The uploaded reverse-engineered reference is centered on **v2.39.6**, but the uploaded TypeScript source used for implementation inspection prints **`version:2.39.7`** in `src/index.ts`.

That does not invalidate the chapter.
It only means you should treat the banner as a **family-level runtime signal**, while paying attention to the concrete build actually loaded in your page.

In practice, the log patterns described below remain highly consistent across these adjacent builds.

---

# Part 3 — Source publication logs

## The most important pattern: `X Added... N Row(s)` / `X Updated... N Row(s)`

The repository emits the core source publication message in `Repository.ts`:

```ts
this.logger.logInformation(
  `${resultSource.id} ${source === resultSource ? "Added" : "Updated"}... ${
    resultSource?.rows?.length ?? 0
  } Row(s)`
);
```

This is the single most important recurring BasisCore log pattern.

Typical examples look like this:

```text
cms.query Added... 1 Row(s)
cms.cookie Added... 1 Row(s)
product.list Added... 20 Row(s)
flight.search Updated... 5 Row(s)
```

### What this pattern means

It means the repository has accepted a source publication and now holds a source instance under that id.

The message tells you:

- **which source id** was affected,
- **whether it was added or updated**, and
- **how many rows** the resulting source now contains.

### Why `Added` and `Updated` matter

- **Added** usually means this source id did not previously exist in that repository context, or the result object itself is the current stored source.
- **Updated** usually means an existing source instance was modified in place through merge or replacement logic.

This distinction is useful when debugging repeated publications or unexpected merge results.

---

## Built-in startup sources

The master reference highlights these repeated startup messages:

```text
cms.query Added... 1 Row(s)
cms.cookie Added... 1 Row(s)
cms.request Added... 1 Row(s)
cms.cms Added... 1 Row(s)
```

These logs are important because they confirm that the default runtime sources were created successfully.

They map directly to the built-in source model described in [`07-builtin-sources.md`](./07-builtin-sources.md).

### Why these startup logs matter so much

If these built-in sources do **not** appear when expected, it strongly suggests one of these problems:

- startup did not complete,
- the runtime never reached full initialization,
- the page context differs from your assumptions,
- or the build/runtime path is not the one you think it is.

When they do appear, they give you a reliable baseline for later troubleshooting.

---

## Owner-context source transfer

`Repository.ts` also logs this message when a source is passed from an owner context:

```ts
this.logger.logInformation(`${source.id} Added from owner context...`);
```

Typical runtime shape:

```text
orders.current Added from owner context...
```

### What this means

This is different from the standard `Added... N Row(s)` pattern.
It usually indicates that a child/local context received an already-existing source from an owner context rather than creating a fresh repository entry through the standard set path.

### Why it matters

If a component seems to “see” a source even though you do not observe the usual add/update flow, this log may explain why.

---

# Part 4 — Handler registration logs

## `handler Added for X...`

The repository emits handler-registration messages here:

```ts
if (addedHandler) {
  this.logger.logInformation(`handler Added for ${key}...`);
}
```

Typical examples:

```text
handler Added for cms.airline...
handler Added for api.session...
handler Added for flight.list...
```

### What this pattern means

It means some component or runtime consumer has subscribed to source updates for the specified source id.

This is incredibly useful because it lets you verify a full dependency chain:

1. source exists,
2. source consumer registered,
3. publication happens,
4. handler should fire.

If step 2 never appears, it often means the component did not initialize the way you expected.

---

## `handler removed for X...`

The paired removal pattern is:

```ts
this.logger.logInformation(`handler removed for ${key}...`);
```

Typical example:

```text
handler removed for flight.list...
```

### What this means

A previously registered listener was successfully removed.
This usually happens when:

- a component is disposed,
- a view is torn down,
- a temporary consumer is cleaned up,
- or a reconnection/reconfiguration path rebinds listeners.

### Why it matters

If a source continues to publish but nothing reacts anymore, a handler-removal log can explain the silence.

---

## `wait for X`

The repository also logs pending source waits:

```ts
this.logger.logInformation(`wait for ${sourceId}`);
```

Typical example:

```text
wait for cms.session
```

### What this means

Some code called `waitToGetAsync(...)` for a source that is not yet available.

### Why it matters

This is a key “pipeline gap” log.
It tells you the runtime is not necessarily broken.
It may simply be waiting for a source that has not been published yet.

When you see:

```text
wait for product.list
```

and later:

```text
product.list Added... 15 Row(s)
```

that is usually a healthy sequence.

When you see the wait message repeatedly and never see the corresponding source publication, you have a source-production problem rather than a rendering problem.

---

# Part 5 — Source preview logs

## Full source dumps

When `Repository.setSource(...)` is called with `preview = true`, the logger emits a full source preview through `logSource(...)`:

```ts
if (preview) {
  this.logger.logSource(source);
}
```

That produces three different outputs:

1. the source object itself,
2. a JSON-formatted dump of rows,
3. and a `console.table(...)` view.

### What this means in practice

If you suddenly see a large object dump followed by a formatted row table, that usually means the runtime intentionally previewed the source contents rather than just logging the publication lifecycle.

### Why it matters

This is often the fastest way to inspect actual rows during debugging, especially when a source appears to exist but templates render unexpectedly.

---

# Part 6 — Connection lifecycle logs

Connection logs are some of the most practical runtime messages in BasisCore because they clearly show whether a live source is online, reconnecting, or terminating.

---

## `Connected` / `Reconnected`

Both `ChunkBasedConnectionOptions.ts` and `WebSocketConnectionOptions.ts` emit direct console messages like this:

```ts
console.log("%s %s", url, reconnect ? "Reconnected" : "Connected");
```

Typical runtime examples:

```text
https://ota.example.com/v2/feed Connected
https://ota.example.com/v2/feed Reconnected
wss://stream.example.com/socket Connected
```

### What this means

- **Connected** means an initial connection was successfully opened.
- **Reconnected** means the runtime lost the previous connection, retried, and reopened it.

### Why it matters

If a data-driven widget only updates when this message appears, then the issue may be connection-related rather than source-related.

---

## `Try reconnect To %s`

The WebSocket provider logs reconnect attempts with:

```ts
context.logger.logInformation("Try reconnect To %s", url);
```

Typical shape:

```text
Try reconnect To wss://stream.example.com/socket
```

### What this means

The socket closed after an error path and the runtime is attempting automatic recovery.

### Why it matters

This helps distinguish:

- a one-time disconnect,
- from a retry cycle,
- from a final unrecoverable failure.

If you see repeated reconnect attempts with no stable `Connected`, the root problem is usually network or server-side.

---

## `Disconnected`

Both streaming providers eventually log disconnection:

```ts
context.logger.logInformation(`${url} Disconnected`);
```

Typical example:

```text
https://ota.example.com/v2/feed Disconnected
```

### Important nuance

A disconnect is not automatically an error.
It can happen for several valid reasons.

---

## Recognized disconnect reasons

The connection code reveals three especially important cause patterns.

### 1. Client-requested disconnect

WebSocket path:

```ts
context.logger.logInformation(
  "Disconnect from %s by client request",
  url
);
```

This means the runtime itself deliberately closed a previous socket before opening another one.
This is often normal during re-binding or reloading.

### 2. Server-requested disconnect

Both streaming providers may log:

```ts
"Disconnect from %s by server request"
```

This usually means the server returned a message instructing the client not to keep the connection alive.

### 3. Receiver-requested disconnect

Both providers may log:

```ts
"Disconnect from %s by receiver request. maybe disposed!"
```

This is especially important.
It means the network itself may be fine, but the consumer side signaled that it no longer wants data.

### Why these distinctions matter

Without them, all disconnects look identical.
With them, you can quickly separate:

- intentional lifecycle cleanup,
- server policy behavior,
- consumer disposal,
- and genuine transport failure.

---

# Part 7 — Chunk parsing logs

## `Invalid remain part of json`

One of the most recognizable BasisCore streaming diagnostics comes from the chunk-based provider:

```ts
console.error("Invalid remain part of json", remain);
```

Typical runtime example:

```text
Invalid remain part of json [null]
```

### What this means

The chunk-based parser finished reading the stream but the remaining unparsed tail did not match the accepted end conditions.

The code explicitly treats leftover content as invalid unless it is empty or exactly `,null]`.

### Why this log matters

This usually points to one of these problems:

- malformed chunked JSON framing,
- unexpected trailing characters,
- server-side stream formatting bugs,
- or data truncation.

This is one of the clearest “the transport succeeded but the payload framing is wrong” indicators in the runtime.

---

## `End of chunked data...`

The same provider may also emit:

```ts
console.log("End of chunked data...");
```

### What this means

The chunk stream ended without leftover invalid content.
This is generally a normal completion signal.

### Why it matters

If you see `Connected`, normal source publications, and then `End of chunked data...`, the stream likely ended cleanly.
If instead you see `Invalid remain part of json`, you should inspect the server-side chunk format.

---

# Part 8 — Error logs

## Generic logger-based errors

The default logger exposes a simple error path:

```ts
console.error(message, exception);
```

So any component calling `context.logger.logError(...)` will emit a standard console error pair.

Examples from the uploaded source include:

- callback execution errors,
- WebSocket message processing errors,
- transport-level socket errors,
- render-time issues in some components.

---

## `Error On 'url'`

The WebSocket provider explicitly logs transport errors like this:

```ts
context.logger.logError(`Error On '${url}'`, <any>e);
```

Typical example:

```text
Error On 'wss://stream.example.com/socket' Event {...}
```

### What this means

The socket itself encountered an error event.
This is usually transport-level rather than data-level.

---

## `Error in process WebSocket received message`

The WebSocket provider also logs parsing or processing failures inside `onmessage`:

```ts
context.logger.logError(
  "Error in process WebSocket received message",
  ex
);
```

### What this means

The socket connection may be alive, but a particular inbound message could not be processed correctly.

### Why it matters

This helps you separate:

- connection failure,
- from payload-processing failure.

That distinction saves a lot of time.

---

## Callback and render warnings/errors

Other parts of the uploaded source also log problems through the logger, especially:

- `CallbackComponent.ts`
- `RenderableComponent.ts`

This means not every useful BasisCore diagnostic message belongs to the repository or connection layer.
Some logs represent local command execution problems.

So when debugging a page, do not filter mentally only for `Added`, `Updated`, and `Connected`.
Also watch for nearby warnings and errors emitted by individual components.

---

# Part 9 — Pattern catalog you can memorize

## The shortest useful cheat sheet

Here is the compact pattern inventory that is most worth memorizing.

| Pattern | Typical meaning |
|---|---|
| startup banner | library loaded and executed |
| `X Added... N Row(s)` | source published for the first time / current result treated as add |
| `X Updated... N Row(s)` | existing source changed |
| `X Added from owner context...` | source surfaced through owner/local context transfer |
| `handler Added for X...` | a consumer subscribed to source `X` |
| `handler removed for X...` | a consumer unsubscribed from source `X` |
| `wait for X` | code is awaiting first publication of `X` |
| `url Connected` | initial network connection opened |
| `url Reconnected` | connection reopened after failure |
| `Try reconnect To url` | retry cycle started |
| `url Disconnected` | connection closed |
| `Disconnect from url by client request` | client intentionally closed stream/socket |
| `Disconnect from url by server request` | server instructed closure |
| `Disconnect from url by receiver request. maybe disposed!` | consumer asked to stop receiving |
| `Invalid remain part of json ...` | chunked stream framing/parsing problem |
| `End of chunked data...` | chunked stream ended cleanly |
| `Error On 'url'` | transport/socket error |
| `Error in process WebSocket received message` | payload processing failed after receipt |

That small set covers a surprisingly large percentage of practical BasisCore debugging.

---

# Part 10 — How to read the log stream as a timeline

## A healthy startup sequence

A typical healthy flow may resemble this:

```text
[Banner]
cms.query Added... 1 Row(s)
cms.cookie Added... 1 Row(s)
cms.request Added... 1 Row(s)
cms.cms Added... 1 Row(s)
handler Added for cms.query...
handler Added for flight.search...
https://ota.example.com/v2/feed Connected
flight.search Added... 10 Row(s)
```

### Interpretation

- runtime started,
- built-in sources were created,
- components subscribed,
- connection opened,
- data arrived,
- repository published the live source.

That is a healthy chain.

---

## A “waiting forever” sequence

```text
handler Added for cms.session...
wait for cms.session
```

and then nothing else.

### Interpretation

The consumer is ready, but the producer never published the source.
This is usually a source-production problem, not a UI rendering problem.

---

## A connection-framing failure sequence

```text
https://ota.example.com/v2/feed Connected
flight.stream Added... 3 Row(s)
Invalid remain part of json [null]
https://ota.example.com/v2/feed Disconnected
```

### Interpretation

The stream connected and delivered at least some data, but its final chunk framing was not acceptable to the parser.
Focus on stream formatting, not on handler wiring.

---

## A consumer-disposal sequence

```text
wss://stream.example.com/socket Connected
handler Added for realtime.feed...
Disconnect from wss://stream.example.com/socket by receiver request. maybe disposed!
wss://stream.example.com/socket Disconnected
```

### Interpretation

The transport may have been perfectly healthy.
The receiving component likely disposed itself or no longer wanted updates.

---

# Part 11 — Practical debugging workflow

## Workflow 1 — “My page did not render”

Check for this order:

1. startup banner,
2. built-in source logs,
3. handler registration logs,
4. source publication logs.

If the banner is missing, the script probably did not start.
If built-in sources are missing, startup likely broke early.
If handlers are missing, the relevant command may not have initialized.
If handlers exist but sources never publish, the producer side is failing.

---

## Workflow 2 — “My live source stops updating”

Look for:

- `Connected` / `Reconnected`,
- reconnect attempts,
- disconnect reason messages,
- receiver-requested closure,
- message-processing errors.

This tells you whether the problem is:

- transport,
- reconnect logic,
- server instruction,
- consumer disposal,
- or payload processing.

---

## Workflow 3 — “My data exists but the template is wrong”

Look for:

- `Added... N Row(s)` / `Updated... N Row(s)`,
- source preview output,
- unexpected row counts,
- owner-context transfer logs,
- and nearby component warnings.

If the row count is wrong, the issue is upstream data shape.
If the row count is correct but the output is wrong, inspect bindings, face logic, grouping, and component behavior.

---

# Part 12 — A note about `debug`

The original docs-pack stub suggested this pattern:

```js
host.debug = true;
```

That is a reasonable configuration idea at the conceptual level, and the host options model does define a `debug` field.
However, in the uploaded TypeScript source inspected for this chapter, there is **no clearly verified central switch that gates all of the runtime log patterns described above**.

In other words:

- the `debug` option exists in host options,
- but the visible log lines documented here are largely emitted directly by logger and connection code,
- so you should not assume that `host.debug = true` is the sole on/off switch for every message in this chapter.

That is the most honest description based on the uploaded implementation.

---

# Part 13 — Best practices for reading BasisCore logs

## 1. Read sequences, not isolated lines

A single log line is useful.
A sequence is much more useful.
Always ask:

- what happened just before this,
- and what failed to happen afterward?

---

## 2. Treat row counts as highly informative

`Added... 0 Row(s)` and `Added... 100 Row(s)` are very different situations.
Do not ignore the row count.

---

## 3. Distinguish connection state from payload state

A successful `Connected` does not prove that the payload is valid.
A payload-processing error does not necessarily mean the socket itself is broken.

---

## 4. Distinguish producer problems from consumer problems

- `wait for X` usually points to a producer-side absence.
- `handler Added for X...` proves a consumer subscription exists.
- receiver-requested disconnect often points to a consumer lifecycle event.

---

## 5. Watch for implementation-specific phrasing

Messages such as:

- `maybe disposed!`
- `Added from owner context...`
- `Invalid remain part of json`

are implementation-flavored messages.
They are often more informative than generic logs because they encode the framework author’s intended diagnosis.

---

# Summary

BasisCore runtime logs are simple in form but rich in diagnostic value.
The most important repeated patterns come from:

- the startup banner,
- repository source publication,
- handler registration and waiting,
- connection lifecycle,
- chunk-stream parsing,
- and component-level error paths.

If you learn to recognize these patterns, you can usually classify a runtime problem very quickly as one of these categories:

- startup failure,
- missing source publication,
- missing consumer subscription,
- expected waiting state,
- transport instability,
- consumer disposal,
- payload parsing issue,
- or component execution error.

That is why the log stream is not just noise.
It is one of the clearest windows into how BasisCore is behaving internally.
