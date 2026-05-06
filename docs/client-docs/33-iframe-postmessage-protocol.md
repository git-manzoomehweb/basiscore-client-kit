# §33 — Iframe Embedding and `postMessage` Protocol

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §13 Schema component / §17 Iframe handling](./BasisCore-Complete-Reference-v2.39.6.md#13-schema-component)
>
> Related chapters in this documentation pack:
> [`13-schema-component.md`](./13-schema-component.md),
> [`14-call-command.md`](./14-call-command.md),
> [`27-component-lifecycle-hooks.md`](./27-component-lifecycle-hooks.md),
> `34-dialog-and-popup-system.md` (next),
> `36-schema-lookup-autocomplete-reference.md` (upcoming)

This chapter explains **how BasisCore Client v2.39.6 embeds external HTML pages inside iframes for complex value editing, what the verified `postMessage` protocol contract is between the host page and the embedded iframe, what messages each side must send and accept, how iframe sizing is computed, and what an embedded HTML page has to do to integrate cleanly with a BasisCore-hosted modal**.

The bundle contains a self-contained iframe protocol used primarily by the schema component for "complex value editing" — picking values from a custom UI that lives in an external page, while keeping the BasisCore host page in control of layout, lifecycle, and value commitment. This protocol is small but precise. Anyone authoring an embedded editor needs to know it exactly.

---

## Why this chapter matters

Iframes in BasisCore are not arbitrary embedded content — they are part of a documented protocol that the host expects the embedded page to follow. Specifically:

- the host posts an initial `{mode}` message,
- the embedded page must reply with `{isLoaded: true}` before the host shows the frame,
- the embedded page must post `{isSubmited: true, ...values}` to commit a value,
- and the host listens for `{isLoaded: false}` as a soft cancel.

If your embedded page does not follow this protocol, the host either never shows the iframe (you get stuck on `loading...`) or never receives the user's value. Both failure modes look identical from the outside ("nothing happens") but have completely different fixes.

This chapter documents the verified protocol message-by-message so you can build a compliant embedded editor.

---

## Verified implementation evidence in v2.39.6

The verified iframe creation and `postMessage` handling lives inside the schema component's complex-value editor. The relevant snippet, simplified for readability while preserving the verified semantics:

```javascript
const iframe = document.createElement("iframe");
iframe.setAttribute("data-bc-iframe", "");

const loadingDiv = document.createElement("div");
loadingDiv.innerText = "loading ...";

const messageHandler = (event) => {
  let data;
  try { data = JSON.parse(event.data); } catch {}
  if (!data) return;

  // -- Phase 1: Loaded acknowledgement
  if (Object.keys(data).find(k => k === "isLoaded")) {
    if (data.isLoaded) {
      iframe.style.display = "block";
      loadingDiv.style.display = "none";
      const doc = iframe.contentDocument || iframe.contentWindow.document;
      const h = doc.documentElement.scrollHeight || doc.body.offsetHeight;
      const w = doc.documentElement.scrollWidth  || doc.body.offsetWidth;
      iframe.style.height = `${Math.min(maxHeight || 300, Math.max(minHeight || 300, h))}px`;
      iframe.style.width  = `${Math.min(maxWidth  || 450, Math.max(minWidth  || 450, w))}px`;
    } else {
      this.onClose();
      window.removeEventListener("message", messageHandler);
    }
  }

  // -- Phase 2: Value submission
  if (Object.keys(data).find(k => k === "isSubmited")) {
    delete data.isSubmited;
    if (Object.keys(data).length > 0) {
      this.value = data;
      this.owner.owner.updateButtonsState();
    }
    this.onClose();
    window.removeEventListener("message", messageHandler);
  }
};

window.addEventListener("message", messageHandler);
iframe.src = this.part.link;
iframe.style.display = "none";

iframe.onload = () => {
  if (this.value) {
    iframe.contentWindow.postMessage(JSON.stringify({ ...this.value, mode: "edit" }));
  } else {
    iframe.contentWindow.postMessage(JSON.stringify({ mode: "new" }));
  }
};

container.append(iframe);
container.append(loadingDiv);
```

Five things are worth noting from this verified body.

1. **All messages are JSON strings.** Both inbound and outbound traffic is JSON-encoded; non-JSON `event.data` is silently ignored.
2. **The host posts first.** As soon as the iframe fires its native `onload` event, the host posts a `{mode}` message — before the embedded page has had a chance to send `isLoaded`.
3. **The host hides the iframe until `isLoaded`.** The `display: none` style is applied before navigation and only flipped to `block` when the embedded page acknowledges.
4. **Sizing is computed from the embedded document's scroll dimensions.** The host queries `scrollHeight`/`scrollWidth` of the embedded `documentElement` and clamps the result between configured min/max bounds.
5. **The handler removes itself.** After a final message (either `isLoaded: false` or `isSubmited`), the listener is removed and the modal closes. There is no idle GC.

These five facts are the core of everything else in the chapter.

---

## The protocol in one sentence

In BasisCore Client v2.39.6, the iframe protocol is **a four-message JSON-stringified `postMessage` contract: the host opens with `{mode}`, the embedded page replies with `{isLoaded: true}` to be revealed, the embedded page submits `{isSubmited: true, ...values}` to commit, and the embedded page may send `{isLoaded: false}` to cancel without committing**.

That single sentence accounts for everything else in the chapter.

---

## The four messages

### Message 1 — host → embedded: `{mode}` payload

The host posts this message immediately after the iframe's native `onload` event fires. It carries one mandatory field and any number of pre-existing value fields.

#### When the host has no current value (create flow)

```javascript
{
  "mode": "new"
}
```

#### When the host has a current value (edit flow)

```javascript
{
  "field1": "...",
  "field2": "...",
  "mode": "edit"
}
```

The `mode` field is appended *after* spreading the current value, so a value field literally named `mode` would be overwritten. In practice this is an acceptable constraint because the field name is reserved for the protocol.

#### What the embedded page should do with this

- Read `mode`. If `"new"`, render the create form. If `"edit"`, populate the form fields from the other keys.
- After the page is ready and visually stable, post back `{isLoaded: true}` so the host shows the iframe.

### Message 2 — embedded → host: `{isLoaded: true}` (reveal)

This is the embedded page's "I'm ready" handshake. The host is sitting at `display: none` until this arrives.

```javascript
window.parent.postMessage(JSON.stringify({ isLoaded: true }));
```

When the host receives this message, it:

1. shows the iframe (`display: block`),
2. hides the loading placeholder,
3. measures the embedded document's `scrollHeight`/`scrollWidth`,
4. and clamps the iframe size to the configured min/max bounds (default 300×450).

The embedded page should send `isLoaded: true` only after its own DOM is laid out — typically inside `window.addEventListener("load", ...)` plus a microtask, or after fonts and images settle. Sending it too early gives the host stale dimensions.

### Message 3 — embedded → host: `{isSubmited: true, ...values}` (commit)

This is how the embedded page returns the user's chosen values to the host. The shape is:

```javascript
window.parent.postMessage(JSON.stringify({
  isSubmited: true,
  field1: "...",
  field2: "...",
  // ...whatever the host should treat as the new value
}));
```

Verified host behavior:

```javascript
if (data.isSubmited) {
  delete data.isSubmited;
  if (Object.keys(data).length > 0) {
    this.value = data;
    this.owner.owner.updateButtonsState();
  }
  this.onClose();
  window.removeEventListener("message", messageHandler);
}
```

Three rules follow.

#### `isSubmited` is stripped before storage

The marker is a protocol field, not a value field. After delete, only the actual data remains.

#### A submission with no extra fields counts as cancel

If the embedded page posts `{isSubmited: true}` with no other keys, the host calls `onClose` and updates buttons but **does not change `this.value`**. This is occasionally useful to distinguish "user closed cleanly" from "user submitted blank values" — they look the same from the host's perspective.

#### Submission ends the modal session

After processing the submission, the host removes the message listener and closes the modal. The embedded page can no longer communicate with the host. If the embedded page sends another message after submission, it is silently ignored.

### Message 4 — embedded → host: `{isLoaded: false}` (cancel)

This is the embedded page's way to cancel without committing.

```javascript
window.parent.postMessage(JSON.stringify({ isLoaded: false }));
```

Verified host behavior:

```javascript
if (!data.isLoaded) {
  this.onClose();
  window.removeEventListener("message", messageHandler);
}
```

The host simply closes the modal and removes the listener. `this.value` is left unchanged. This is the right channel for a "Close" or "Cancel" button inside the embedded page.

---

## Recognizing the messages reliably

The verified host uses `Object.keys(data).find(k => k === "isLoaded")` and `Object.keys(data).find(k => k === "isSubmited")` to identify message kind. Three implications follow.

### Marker keys are checked by exact name

`isLoaded` and `isSubmited` (note the unusual spelling — single `t`) are case-sensitive. `isSubmitted` with double-`t` is silently ignored. The verified spelling is exactly:

```
isSubmited
```

This is not a typo in the documentation. It is the canonical spelling in the bundle.

### The same message cannot mix `isLoaded` and `isSubmited`

Both branches of the handler run sequentially on the same parsed data. So a message like `{isLoaded: true, isSubmited: true, value: 1}` would first reveal the iframe (with whatever stale dimensions the embedded document has), then immediately submit and close. That is rarely what anyone wants. Keep messages single-purpose.

### Marker values can be anything truthy/falsy

The host checks the *presence* of the keys via `Object.keys(...)`, then tests their value. So `{isLoaded: 1}` is treated as `true`, and `{isLoaded: 0}` as `false`. Use proper booleans for clarity.

---

## Iframe sizing semantics

The verified sizing formula is:

```javascript
iframe.style.height = `${Math.min(
  maxHeight || 300,
  Math.max(minHeight || 300, scrollHeight)
)}px`;
iframe.style.width = `${Math.min(
  maxWidth || 450,
  Math.max(minWidth || 450, scrollWidth)
)}px`;
```

So the runtime:

1. measures the embedded `documentElement.scrollHeight` (falling back to `body.offsetHeight`),
2. clamps it to at least `minHeight`,
3. clamps it to at most `maxHeight`,
4. and writes the result into the iframe's inline style.

Defaults are 300 for both height bounds and 450 for both width bounds. The schema part owner configuration may override these via `minHeight`, `maxHeight`, `minWidth`, `maxWidth` properties on the part's `options` object.

Three practical rules follow.

### 1. Sizing is one-shot

The clamp runs once, at the moment `isLoaded: true` arrives. If the embedded page later resizes itself (e.g., expanding a section), the host does not reflow. To trigger a re-measurement, the embedded page would have to send another `isLoaded: true` — which is not part of the documented protocol but is tolerated by the verified handler since the listener is not removed until submission or cancel.

### 2. The embedded page should size itself before sending `isLoaded: true`

If the embedded body has not laid out yet (fonts, images, or async content still loading), `scrollHeight` may be smaller than the final layout. The host will clamp to `minHeight`, but content beyond the iframe height becomes scrollable inside the iframe.

### 3. Default bounds are conservative

300×450 is small for many editing UIs. Set explicit `minHeight`/`maxHeight`/`minWidth`/`maxWidth` on the schema part if you need a larger window. The maximums are intentional caps — even content that would prefer to be larger gets clamped.

---

## The host-side modal scaffolding

The iframe lives inside a fixed modal scaffold whose markup is:

```html
<div data-bc-html-container>
  <div data-bc-html data-sys-html>
    <div data-bc-title data-sys-html-header>
      <button data-bc-btn-close data-sys-text>X</button>
    </div>
    <div data-bc-body data-sys-html-body>
      <!-- iframe goes here -->
    </div>
    <div data-sys-html-footer></div>
  </div>
</div>
```

Three behaviors are wired by default.

- Clicking the `data-bc-html-container` (the dimmed background) calls `onClose()` — same as receiving `{isLoaded: false}` from the embedded page.
- Clicking `data-bc-btn-close` (the "X" button) also calls `onClose()`.
- The CSS positions the modal in the center of the viewport with a darkened backdrop.

The full modal system (independent of iframes) is documented in chapter 34 (upcoming). For this chapter the relevant fact is that the iframe is hosted inside this modal, so its visibility, position, and dismiss handlers are governed by the modal's CSS and click handlers.

---

## What the embedded page must do — the integration checklist

### 1. Listen for the host's first message

```javascript
let initialMode = null;
let initialValues = null;

window.addEventListener("message", (event) => {
  let data;
  try { data = JSON.parse(event.data); } catch { return; }
  if (!data) return;

  if (data.mode === "new") {
    initialMode = "new";
    renderEmptyForm();
  } else if (data.mode === "edit") {
    initialMode = "edit";
    initialValues = { ...data };
    delete initialValues.mode;
    renderFormPrefilled(initialValues);
  }
});
```

The host posts the initial message on iframe `onload`, which is before your scripts may have finished initializing. Either set up the listener as the very first thing in `<head>` (so it is in place when the host posts), or buffer the host's message and process it on `DOMContentLoaded`.

### 2. Send `isLoaded: true` once your UI is ready

```javascript
window.addEventListener("load", () => {
  // Make sure layout has settled
  requestAnimationFrame(() => {
    window.parent.postMessage(JSON.stringify({ isLoaded: true }));
  });
});
```

Sending this *after* fonts and images settle gives the host the most accurate `scrollHeight` to clamp against.

### 3. Wire the submit button to send `{isSubmited: true, ...values}`

```javascript
function handleSubmit() {
  const values = collectFormValues();
  window.parent.postMessage(JSON.stringify({
    isSubmited: true,
    ...values
  }));
}
```

Note the spelling: `isSubmited` (single `t`).

### 4. Wire any cancel control to send `{isLoaded: false}`

```javascript
function handleCancel() {
  window.parent.postMessage(JSON.stringify({ isLoaded: false }));
}
```

This is also what should run if the user presses Escape inside the iframe.

### 5. Do not send messages after the modal closes

Once you have submitted or cancelled, the host has removed its listener. Subsequent messages are ignored. Make sure your form does not auto-resubmit or fire periodic updates after the user has closed the modal.

---

## Worked example — a date-range picker as an embedded iframe

```html
<!-- /pickers/daterange.html — the embedded page -->
<!doctype html>
<html>
<head>
  <script>
    let mode = null;
    let initial = null;

    window.addEventListener("message", (event) => {
      let data;
      try { data = JSON.parse(event.data); } catch { return; }
      if (!data) return;
      mode = data.mode;
      if (mode === "edit") {
        initial = { ...data };
        delete initial.mode;
      }
    });
  </script>
</head>
<body>
  <h2 id="title">Pick a date range</h2>
  <input id="from" type="date" />
  <input id="to"   type="date" />
  <button id="ok"     >OK</button>
  <button id="cancel" >Cancel</button>

  <script>
    document.addEventListener("DOMContentLoaded", () => {
      if (mode === "edit" && initial) {
        document.getElementById("from").value = initial.from || "";
        document.getElementById("to").value   = initial.to   || "";
        document.getElementById("title").innerText = "Edit date range";
      }

      document.getElementById("ok").addEventListener("click", () => {
        const from = document.getElementById("from").value;
        const to   = document.getElementById("to").value;
        if (!from || !to) return;
        window.parent.postMessage(JSON.stringify({
          isSubmited: true,
          from, to
        }));
      });

      document.getElementById("cancel").addEventListener("click", () => {
        window.parent.postMessage(JSON.stringify({ isLoaded: false }));
      });

      // Tell the host we are ready and let it size us.
      requestAnimationFrame(() => {
        window.parent.postMessage(JSON.stringify({ isLoaded: true }));
      });
    });
  </script>
</body>
</html>
```

A schema part configured with `link: "/pickers/daterange.html"`, `minHeight: 220`, `maxHeight: 320`, `minWidth: 360`, `maxWidth: 480` will:

1. Open a modal containing the iframe at `display: none`.
2. Post `{mode: "new"}` (or `{from, to, mode: "edit"}` with current values).
3. Wait for `{isLoaded: true}`, then reveal the iframe and clamp it inside the configured bounds.
4. On OK, receive `{isSubmited: true, from, to}` and store the value.
5. On Cancel (button or backdrop click), close the modal without committing.

This is the canonical shape of an embedded BasisCore editor.

---

## Verified pitfalls and implementation nuances

### 1. The verified spelling is `isSubmited`, not `isSubmitted`

Single `t`. Use the wrong spelling and the host silently ignores the submission.

### 2. The host posts before the embedded page may be ready

The host posts `{mode}` on iframe `onload`, which is the iframe's HTML `load` event — that fires before scripts in the iframe finish initializing. Either set up the listener at the top of `<head>` or buffer the message inside a global variable.

### 3. There is no message origin check in the verified host code

The host's listener is `window.addEventListener("message", handler)` with no `event.origin` filter. Any window that can post to this window can deliver these messages. In practice that means cross-origin iframes (loaded from a different domain) are accepted, but it also means the host cannot distinguish messages from the legitimate iframe versus from any opener or popup. Embedded pages should still consider whether they want to validate `event.source` on their side.

### 4. JSON parse errors are silently dropped

A malformed JSON string in `event.data` causes the inner `try/catch` to swallow the exception and `data` stays undefined. The handler returns immediately. There is no log line for malformed messages — your debugger will not show anything.

### 5. The default size bounds are 300 × 450

That is a small window for most editing UIs. Configure explicit bounds on the schema part's `options` for anything more substantive.

### 6. Sizing is from `documentElement.scrollHeight` first, then `body.offsetHeight`

If your embedded body uses `position: absolute` for everything and the body itself is 0 high, `scrollHeight` may also be 0. The host falls back to `body.offsetHeight`, which is also typically 0 in that case. Result: the iframe clamps to `minHeight`. Use a normal flow root for the embedded page's outer container.

### 7. Mixed `isLoaded` and `isSubmited` in one message double-fires

Because both branches run on the same parsed data, a message like `{isLoaded: true, isSubmited: true, x: 1}` reveals the iframe and then immediately submits and closes. Keep marker messages single-purpose.

### 8. The listener is removed on submit/cancel only

The handler removes itself only after `isLoaded: false` or `isSubmited`. If neither ever arrives — for instance, because the embedded page never sends them — the listener stays on `window` for the lifetime of the host page. That is rarely a real problem in practice but worth knowing.

### 9. Backdrop click and X-button click both call `onClose`

Both close the modal without sending any message to the embedded page. The embedded page does not know whether the user closed it via the backdrop, the X button, or its own internal cancel. If the embedded page needs that distinction, it has to track its own internal cancel intent.

### 10. The protocol does not support partial commits

Either you send `isSubmited: true` once and the modal closes, or you do not send it. There is no streaming, no "save draft," no "send and stay open." For multi-step interactions, encode the steps inside the embedded page and submit once at the end.

---

## Debugging guide

### 1. Confirm the iframe is being created

In DevTools → Elements, look for `<iframe data-bc-iframe>`. If it is not there, the schema part is not opening the iframe at all — the issue is upstream of the protocol.

### 2. Confirm the iframe is loading the right URL

Inspect the iframe's `src` attribute. If it is wrong, fix the schema part's `link` configuration.

### 3. Confirm the host posts `{mode}`

In the embedded page, log every received message:

```javascript
window.addEventListener("message", e => console.log("recv:", e.data));
```

If you see no messages, the iframe is cross-origin and the embedded page cannot read the data. Check `event.origin`. If you see the message but cannot parse it, your `JSON.parse` is failing — the host always sends JSON strings.

### 4. Confirm `isLoaded: true` reaches the host

In the host page (the BasisCore-hosted page), break or log inside the message handler. The simplest check is:

```javascript
window.addEventListener("message", e => console.log("host recv:", e.data));
```

If the host sees the message but the iframe stays hidden, check the spelling — `isLoaded` is exact.

### 5. Confirm the size is what you expect

After `isLoaded: true`, inspect `iframe.style.height` and `iframe.style.width` in DevTools. If they are at the minimum (300×450), the embedded page sent `isLoaded: true` before its DOM had laid out — delay the message until after `DOMContentLoaded` and `requestAnimationFrame`.

### 6. Confirm `isSubmited` reaches the host

If submissions disappear, check:

- the spelling (`isSubmited`, single `t`),
- that your form is calling `window.parent.postMessage(...)` and not `window.postMessage(...)`,
- that the submission happens before the user closes the modal via the backdrop.

---

## When to use iframe-based editing

Use this protocol when:

- the editor is non-trivial and benefits from being its own self-contained page,
- the editor has its own dependencies (heavy date-range library, map picker, rich text, etc.) that you do not want in the host page,
- the editor is shared across multiple BasisCore deployments and lives in a separate codebase,
- or the editor needs sandboxing for security reasons.

Avoid it when:

- the editor is a few input fields — use plain HTML inputs with `bc-triggers` (see [`05-bc-attributes.md`](./05-bc-attributes.md)) or a schema part with `viewType="input"`,
- the editor needs to read from BasisCore sources — iframes do not have access to the host's source repository,
- you need real-time bidirectional updates — the protocol is one-shot, not streaming.

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, embedding a custom editor through an iframe is **a four-message JSON protocol**: host posts `{mode}` first, embedded page replies `{isLoaded: true}` to be revealed, embedded page submits `{isSubmited: true, ...values}` to commit, and embedded page sends `{isLoaded: false}` to cancel. The host clamps the iframe size on reveal between configured min/max bounds and uses a fixed modal scaffold for layout.

Internalizing that single picture explains every authoring choice and every debugging step in the rest of the chapter.

---

## Suggested progression

After this chapter, the most useful next readings are:

- `34-dialog-and-popup-system.md` (next in this pack) for the modal scaffold the iframe lives inside
- [`13-schema-component.md`](./13-schema-component.md) for the schema part configuration that drives `link`, `minHeight`, etc.
- `36-schema-lookup-autocomplete-reference.md` (upcoming) for related "complex value" viewTypes
- [`27-component-lifecycle-hooks.md`](./27-component-lifecycle-hooks.md) for hook patterns around embedded UIs

---

## Summary

The iframe + `postMessage` protocol in BasisCore Client v2.39.6 is implemented as:

- a self-contained four-message JSON contract (`{mode}`, `{isLoaded}`, `{isSubmited, ...}`, `{isLoaded: false}`),
- with host-side scaffolding consisting of a fixed modal whose backdrop and X-button trigger soft cancel,
- iframe sizing computed once at `isLoaded: true` time, clamped between configured min/max bounds (default 300×450),
- a verified host listener that checks marker key presence by exact name (case-sensitive, single-`t` `isSubmited`),
- and no built-in origin filtering or message authentication — embedded pages live in the same trust boundary as the host page.

Treating those five facts as the working model is the version-accurate way to design, deploy, and debug iframe-based complex value editors on a BasisCore page.
