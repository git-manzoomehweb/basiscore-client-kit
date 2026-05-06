# §19 — DOM Events

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §19 DOM Events the Library Listens To](./BasisCore-Complete-Reference-v2.39.6.md#19-dom-events-the-library-listens-to)

This chapter explains **which browser-side DOM events are clearly used by BasisCore Client v2.39.6, where those listeners appear in the uploaded TypeScript source, how those events participate in rendering, source updates, schema interaction, dynamic loading, and iframe-style communication, and what JavaScript developers should keep in mind when debugging or extending an event-driven BasisCore page**.

At first glance, the event surface looks small.
The reverse-engineered reference lists only these event names:

- `change`
- `click`
- `dblclick`
- `error`
- `focus`
- `keyup`
- `load`
- `message`

That compact list is accurate as a **high-level event inventory**.
However, for practical development, the important question is not only *which event names exist*, but also:

- **where** they are attached,
- **what** they trigger,
- **which layer** of BasisCore consumes them,
- and **how** they affect sources, rendering, dialogs, forms, and custom callbacks.

This chapter expands that event inventory into a real working model.

It connects closely to:

- [`01-library-entry-point.md`](./01-library-entry-point.md)
- [`02-06-schema.md`](./02-06-schema.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`02-17-input.md`](./02-17-input.md)
- [`02-18-select.md`](./02-18-select.md)
- [`02-19-form.md`](./02-19-form.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`13-schema-component.md`](./13-schema-component.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`20-dom-elements.md`](./20-dom-elements.md)

---

## Why this chapter matters

BasisCore is not a “DOM-heavy framework” in the same way as a virtual-DOM UI library.
It does not try to wrap every browser interaction in a giant event abstraction.

Instead, BasisCore uses DOM events very selectively in a few strategic places:

1. **bootstrapping the runtime**,
2. **pushing user interaction into sources**,
3. **driving schema widgets**,
4. **supporting iframe and service-worker messaging**,
5. **loading dynamic libraries and components**,
6. **and giving advanced commands an event-driven trigger mechanism**.

So if you understand the event model, you understand a large part of how BasisCore moves from:

- static markup,
- to interactive runtime,
- to source publication,
- to re-rendering or callback execution.

A good mental model is:

> **In BasisCore, DOM events are small bridges between browser interaction and the source/context system.**

That means an event usually does not matter for its own sake.
It matters because it eventually causes one of these things to happen:

- a source is published or merged,
- a component re-runs,
- a dialog closes or updates,
- a result list changes,
- a callback fires,
- or a new runtime dependency loads.

---

## Verified implementation sources in the uploaded project

The most relevant uploaded files for this chapter are:

```text
src/index.ts
src/component/ElementBaseComponent.ts
src/component/html-element/HTMLComponent.ts
src/component/html-element/HTMLInputComponent.ts
src/component/html-element/HTMLSelectComponent.ts
src/component/html-element/HTMLFormComponent.ts
src/component/renderable/schema/SchemaComponent.ts
src/component/renderable/schema/question/Question.ts
src/component/renderable/schema/part-control/auto-fill/AutoFillSimpleType.ts
src/component/renderable/schema/part-control/auto-fill/AutoFillSingleType.ts
src/component/renderable/schema/part-control/auto-fill/SearchPopup.ts
src/component/renderable/schema/part-control/html/HTMLFieldType.ts
src/component/renderable/schema/part-control/lookup/Lookup.ts
src/component/renderable/schema/part-control/select/SelectType.ts
src/component/renderable/schema/part-control/select-list/SelectListType.ts
src/component/renderable/schema/part-control/select-list/radio/RadioListTypeTemplate2.ts
src/component/renderable/schema/part-control/upload/UploadType.ts
src/wrapper/UtilWrapper.ts
```

These files are enough to document the event surface with a good level of confidence.
They show three important things:

1. **global runtime listeners**,
2. **command-level event trigger behavior**,
3. **widget-specific interaction listeners inside the schema subsystem**.

This chapter prefers those uploaded TypeScript files as the primary implementation evidence.
When the reverse-engineered reference gives a shorter summary, that summary is treated as the top-level event inventory and the uploaded source is used to explain the actual behavior behind it.

---

# Part 1 — The verified event inventory

## The core DOM event names

The verified high-level event set for BasisCore Client v2.39.6 is:

| Event | Typical role inside BasisCore |
|---|---|
| `change` | form controls, select controls, file inputs, HTML-bound elements |
| `click` | buttons, open/close behavior, choice selection, UI actions |
| `dblclick` | lookup/autocomplete item confirmation |
| `error` | dynamic script loading failures |
| `focus` | autocomplete activation and focus-driven UI behavior |
| `keyup` | live search/autocomplete filtering |
| `load` | runtime bootstrap, dynamic script loading |
| `message` | iframe/service-worker communication |

This is the right list to remember.
But BasisCore does **not** attach all of these events in one place.
They are spread across different runtime layers.

---

## The three event layers in BasisCore

A practical way to read the event system is to separate it into three layers.

### Layer 1 — Global runtime listeners

These are listeners attached to `window`, `document`, or dynamically created elements in order to start or support the framework itself.

Examples:

- `window.load` for auto-render bootstrapping,
- `navigator.serviceWorker.message` wiring inside `$bc.util`,
- `script.load` and `script.error` in dynamic library loading,
- `window.message` in schema HTML/iframe controls.

### Layer 2 — HTML-backed command listeners

These are listeners used by the HTML command family such as:

- `input`,
- `select`,
- `form`,
- and related `bc-*` attribute-driven elements.

These listeners are important because they translate **browser events into BasisCore sources**.

### Layer 3 — Schema widget listeners

These are listeners added by the schema subsystem for interactive UI controls such as:

- autocomplete,
- lookup,
- upload,
- password visibility,
- modal HTML controls,
- and question add/remove actions.

This is where most of the fine-grained event behavior lives.

---

# Part 2 — Global runtime listeners

## `load` — the runtime bootstrap event

The first important event in BasisCore is `window.load`.

The uploaded `src/index.ts` shows the client bootstrapping logic:

```ts
const loadListener = (_) => {
  window.removeEventListener("load", loadListener);
  if ($bc.all.length == 0 && HostOptions.defaultSettings.autoRender) {
    $bc.run();
  }
};
window.addEventListener("load", loadListener);
```

This tells us several things.

### What `load` does here

- It delays automatic rendering until the page is fully loaded.
- It only auto-runs when no instance has already been run manually.
- It respects `autoRender` settings.
- It removes its own listener after the first call.

### Why `load` matters

This is the bridge between a static page and a live BasisCore runtime.
Without this listener, the default “include the script and let it start” behavior would not exist.

### Practical consequence

When a BasisCore page appears not to start automatically, one of the first things to check is:

- whether `autoRender` was disabled,
- whether `$bc.run()` was already used manually,
- whether the global `host` object was defined in time,
- or whether script loading failed before the `load` callback ran.

---

## `load` and dynamic script loading

`load` appears again inside `src/wrapper/UtilWrapper.ts`, where BasisCore dynamically loads external JavaScript libraries:

```ts
script.addEventListener("load", loadListener);
script.addEventListener("error", errorListener);
```

This is used by utilities such as `$bc.util.getLibAsync(...)`.

### Why this matters

BasisCore can defer some runtime dependencies until they are actually needed.
For example, a component or helper may request a library on demand instead of bundling everything into one initial payload.

### What happens on success

When the script fires `load`, BasisCore:

- removes the temporary listeners,
- resolves the pending promise,
- and returns the requested global object.

### What happens on failure

When the script fires `error`, BasisCore rejects the promise.
That means `error` is part of the public utility behavior even though it is not usually authored directly in markup.

### Practical debugging insight

If a dynamic component does not initialize, and you suspect a library dependency problem, the relevant events are often:

- `script.load`,
- `script.error`.

So this event pair is part of BasisCore’s extensibility story, not just its startup path.

---

## `message` — communication from outside the current DOM tree

The `message` event is another strategically important runtime event.
It appears in two distinct places.

### Case 1 — service worker messaging

The uploaded `UtilWrapper.ts` shows this pattern:

```ts
window.addEventListener("load", () => {
  navigator.serviceWorker.addEventListener("message", (event) => {
    const type = event.data.type;
    const message = event.data.message;
    ...
  });
});
```

This is how `$bc.util.addMessageHandler(...)` is ultimately supported.

In other words, BasisCore can maintain a small message-dispatch layer for service-worker messages.
That is especially useful for push-notification or background workflow integration.

### Case 2 — iframe-driven schema HTML fields

The uploaded `HTMLFieldType.ts` also attaches a `message` listener to `window`:

```ts
window.addEventListener("message", onEventReceived);
```

That makes sense because schema HTML fields can embed iframe-like content and need a communication path back into the main page.

### Why `message` matters

This event is how BasisCore crosses a boundary that normal form-control events cannot cross.
It is used when interaction is coming from:

- an iframe,
- a service worker,
- or another browser execution context.

### Practical consequence

If a custom HTML field or iframe-based schema control seems disconnected from the main page, the most relevant event surface to inspect is often `window.message`.

---

# Part 3 — Generic event-triggered rendering in commands

## The `events` attribute on command components

One of the most important event features in the uploaded source appears in `src/component/ElementBaseComponent.ts`.

This file shows that many command components can accept an `events` attribute.
The runtime parses it like this:

```ts
const events = await this.getAttributeValueAsync("events");
if (events) {
  events.split(" ").forEach((item) => {
    const [type, event] = item.split(".", 2);
    const callback = (x: Event) => {
      ...
      const source = new Source(item, x);
      this.renderAsync(source);
    };

    switch (type.toLowerCase()) {
      case "document":
        document.addEventListener(event, callback);
        break;
      case "window":
        window.addEventListener(event, callback);
        break;
      case "timer":
        setInterval(...)
        break;
      default:
        document
          .querySelectorAll(type)
          .forEach((element) => element.addEventListener(event, callback));
        break;
    }
  });
}
```

This is extremely useful for advanced authors.
It means a BasisCore command can re-run when an event occurs, even if the trigger is not a normal source publication.

---

## Supported event target formats

The verified event-target syntax is:

| Pattern | Meaning |
|---|---|
| `document.click` | listen on `document` |
| `window.load` | listen on `window` |
| `timer.5000` | fire periodically every 5000 ms |
| `.selector.click` | listen on every matched DOM element |

The `timer.*` case is not a DOM event, but it is processed by the same `events` attribute mechanism and is therefore worth documenting here.

### Important note

The `events` attribute does **not** publish a normal business source.
Instead, BasisCore wraps the native event object into a temporary `Source` whose id is the raw event descriptor string.
Then it calls `renderAsync(source)`.

That means this mechanism is best thought of as:

> **“re-run this command when this browser event happens.”**

not as:

> **“keep a durable application source in sync with this DOM event.”**

---

## `preventDefault` and `stopPropagation`

The same implementation shows two important companion attributes:

- `preventDefault`
- `stopPropagation`

When set, BasisCore will call the corresponding browser event APIs before re-rendering.

That means an event-driven command can intentionally behave more like a controlled handler.

### Example

```html
<basis core="callback"
       method="handleBodyClick"
       events="document.click"
       preventDefault="false"
       stopPropagation="false">
</basis>
```

### Better mental model

With `events`, a command becomes something like a declarative event subscriber.
It is not a replacement for all JavaScript event handling, but it is a powerful tool when the desired result is:

- run a command,
- refresh a view,
- or invoke a callback,

in response to browser interaction.

---

# Part 4 — HTML-backed event handling

## The HTML command family listens directly to element events

The uploaded `src/component/html-element/HTMLComponent.ts` shows a separate event mechanism for HTML-backed BasisCore components.

During initialization, it reads `bc-triggers` and attaches listeners directly to the current node:

```ts
const value = await this.getAttributeValueAsync("bc-triggers");
if (value && !init) {
  this.eventTriggers = value.split(" ");
  this.eventTriggers?.forEach((eventName) =>
    this.node.addEventListener(eventName, this.eventHandler)
  );
}
```

This is one of the most important verified implementation details in the uploaded client source.

### What this means in practice

For HTML-backed components such as `input`, `select`, and `form`, the inspected source treats `bc-triggers` as a **space-separated list of DOM event names** attached to the element itself.

Examples might include:

- `change`
- `keyup`
- `click`
- or another event appropriate to the element

The resulting event handler then gathers a source id and value and publishes a BasisCore source into the current context.

### Why this matters

This is the bridge between ordinary browser controls and BasisCore’s source system.
The sequence is:

1. a browser event happens,
2. BasisCore reads `bc-name` / `name`,
3. it computes a value,
4. it creates a `Source`,
5. it publishes that source into the current context.

So this is not just event listening.
It is **event-to-source conversion**.

---

## `change` in HTML controls

For ordinary HTML-backed controls, `change` is one of the most important events.

It is especially natural for:

- `<input>`
- `<select>`
- `<input type="file">`
- `<form>`

In the uploaded code, once the element event fires, the runtime computes the outgoing value according to control type.

### Example behavior from the source

`HTMLInputComponent.ts` shows:

- checkbox values can come from checked state,
- file inputs return a files object,
- regular inputs return `.value`.

`HTMLSelectComponent.ts` returns `this.node.value`.

`HTMLFormComponent.ts` serializes the form into an object.

### Practical consequence

When authoring HTML-backed BasisCore elements, `change` is usually the safest event for durable value publication.
If you want live typing behavior, you may use `keyup`, but if you want form-style value commitment, `change` is the cleaner trigger.

---

## Example — source publication from an HTML input

```html
<input type="text"
       bc-name="profile.fullName"
       bc-triggers="change"
       placeholder="Enter full name" />
```

What happens conceptually:

1. the user changes the field,
2. the `change` event fires,
3. BasisCore captures the current input value,
4. it publishes a source named `profile.fullName`.

If other components are waiting on or reacting to that source, they can re-run immediately.

---

## Example — live updates with `keyup`

```html
<input type="text"
       bc-name="search.keyword"
       bc-triggers="keyup"
       placeholder="Type to search" />
```

This produces a more reactive experience.
But it also means the source may update **on every key press**.

So the choice between `change` and `keyup` is not just about event preference.
It affects:

- source churn,
- callback frequency,
- and UI responsiveness.

---

# Part 5 — Schema interaction events

The schema subsystem is where most event diversity appears.
The uploaded source shows many small event listeners distributed across specialized field types.

That is normal.
Schema controls are interactive mini-components.
They need more than one generic form event.

---

## `click` — the most common schema interaction event

`click` appears across multiple schema files.
It is used for things like:

- opening popups,
- closing popups,
- selecting options,
- add/remove buttons,
- modal dismissal,
- radio-tab activation,
- file removal,
- question-level actions.

### Examples from the uploaded source

- `SchemaComponent.ts` attaches `click` handlers to buttons.
- `Question.ts` uses `click` for add/remove and question actions.
- `AutoFillSingleType.ts` uses `click` to open the popup selector.
- `SearchPopup.ts` uses `click` for close behavior.
- `HTMLFieldType.ts` uses `click` to close/open modal behavior.
- `UploadType.ts` uses `click` for upload-item interactions.
- `RadioListTypeTemplate2.ts` uses `click` to switch radio-tab style selections.

### Why `click` matters so much

Most schema widgets are not plain inputs.
They are composed controls.
That means `click` often controls the widget shell, while another event like `keyup` controls the search/filter input inside the widget.

---

## `keyup` — live querying and filtering

`keyup` appears especially in autocomplete and search-style controls.

The uploaded source shows it in:

- `AutoFillSimpleType.ts`
- `SearchPopup.ts`

### Why `keyup` is important here

Autocomplete requires the UI to react while the user is typing.
`change` is too late for that use case.
`keyup` provides a simple live-input trigger.

### Typical responsibilities of `keyup` in schema widgets

- update search criteria,
- fetch or filter result candidates,
- refresh result lists,
- support immediate user feedback.

### Practical consequence

If a schema autocomplete feels unresponsive, the relevant path is not usually a general form bug.
It is often the `keyup`-driven interaction path inside the widget.

---

## `focus` — activating a lookup/autocomplete state

`focus` appears in `AutoFillSimpleType.ts`.
This is a good example of an event that is not about final value publication but about **entering an interaction state**.

When a user focuses the input:

- the component can prepare the result area,
- open a temporary interaction layer,
- and often attach an outside-click listener to close it later.

That is exactly the kind of event that matters for user experience but does not necessarily map to a permanent application value.

### Good mental model

- `focus` prepares interaction,
- `keyup` updates interaction,
- `click` or `dblclick` often finalizes interaction.

---

## `dblclick` — explicit selection confirmation

`dblclick` appears in at least two places in the uploaded schema-related source:

- `SearchPopup.ts`
- `Lookup.ts`

This is important because it shows BasisCore distinguishes between:

- highlighting or browsing candidates,
- and explicitly confirming a candidate.

### Why `dblclick` exists here

In picker-style UIs, a single click may only move selection focus or preview an item.
A double-click provides a stronger “accept this item” signal.

### Practical consequence

If you are customizing a lookup-like component and you wonder why a single click does not fully apply a result, check whether the widget’s intended confirmation event is actually `dblclick`.

---

## `change` inside schema field types

Even within schema, `change` still matters.
It appears in files such as:

- `SelectListType.ts`
- `SelectType.ts`
- `UploadType.ts`

### Typical responsibilities

- value commitment in select-like controls,
- upload input file selection,
- propagating stable control values into the schema answer model.

This reminds us that schema controls are not a separate world from the browser.
They still rely on ordinary HTML form semantics where appropriate.

---

## `message` inside HTML field types

Schema HTML fields can embed external or isolated content.
That is why `HTMLFieldType.ts` listens for `window.message`.

### Why this is important

A schema HTML field may need to:

- receive data from an iframe,
- receive a completion signal,
- or receive user-produced content from another execution context.

This is one of the few places where a schema control relies on browser cross-context messaging rather than local DOM-only interaction.

---

# Part 6 — Event behavior by event name

## `change`

### Verified roles

- HTML-backed input/select/form publication
- schema select and upload controls
- stable form value commitment

### Best use in authoring

Use `change` when you want BasisCore to react after a value is considered meaningfully changed rather than on every keystroke.

### Typical examples

- text field commit,
- select choice commit,
- file selection,
- checkbox state change.

---

## `click`

### Verified roles

- open/close UI shells,
- add/remove row actions,
- radio and option selection,
- modal interactions,
- general button actions.

### Best use in authoring

Use `click` for explicit UI actions rather than for text-driven live updates.

### Typical examples

- opening a popup,
- pressing a schema question button,
- removing an uploaded file,
- toggling visibility.

---

## `dblclick`

### Verified roles

- confirming lookup/search result selection

### Best use in authoring

Reserve `dblclick` for interfaces where single-click browsing and double-click confirmation are intentionally different actions.

---

## `focus`

### Verified roles

- enabling autocomplete interaction state
- preparing suggestion UI

### Best use in authoring

Use it when entering the field should immediately alter the surrounding UI, such as showing suggestions or attaching a temporary outside-click handler.

---

## `keyup`

### Verified roles

- live filtering,
- autocomplete search,
- fast reactive typing workflows.

### Best use in authoring

Use `keyup` when the UI needs to respond while the user is typing, not after they leave the field.

### Important tradeoff

It generates more updates than `change`, so it should be used deliberately.

---

## `load`

### Verified roles

- global auto-render startup,
- dynamic script loading success handling.

### Best use in authoring

Most authors do not attach this directly.
But understanding it is essential when debugging startup and lazy-loading behavior.

---

## `error`

### Verified roles

- dynamic script loading failure path in utility loading.

### Best use in authoring

Usually indirect.
It matters most when troubleshooting `getLibAsync(...)` or dynamic component/resource loading.

---

## `message`

### Verified roles

- iframe/custom HTML field communication,
- service-worker message handling.

### Best use in authoring

Use it when communication crosses a window/frame/worker boundary.
It is not a replacement for normal DOM interaction.

---

# Part 7 — `events` attribute vs `bc-triggers`

This distinction is easy to blur, so it deserves a dedicated section.

## `events`

The `events` attribute belongs to command-style components derived from `ElementBaseComponent`.
It is a way to say:

> “Re-run this component when this browser event occurs.”

Examples:

- `document.click`
- `window.load`
- `.search-button.click`
- `timer.1000`

## `bc-triggers`

In the uploaded HTML component implementation, `bc-triggers` is consumed as a **space-separated list of event names on the current HTML element**.
It is a way to say:

> “Publish a source when this element receives these events.”

So the two mechanisms are related but not identical.

### Good rule of thumb

- Use **`events`** when a command should react to an external event.
- Use **`bc-triggers`** when an HTML element should publish its own state in response to its own DOM events.

---

# Part 8 — Practical examples

## Example 1 — re-render a callback on a document click

```html
<basis core="callback"
       method="handleDocumentClick"
       events="document.click">
</basis>

<script>
  function handleDocumentClick(args) {
    console.log("Document click observed by BasisCore callback", args.source);
  }
</script>
```

### What happens

- BasisCore subscribes to `document.click`.
- Each click creates a temporary event-backed source.
- The callback command re-runs and invokes the configured method.

---

## Example 2 — publish a source from an input on `change`

```html
<input type="text"
       bc-name="filters.customer"
       bc-triggers="change"
       placeholder="Customer name" />
```

### What happens

- the user changes the field,
- the input event handler runs,
- BasisCore extracts the value,
- a source named `filters.customer` is published.

---

## Example 3 — live search via `keyup`

```html
<input type="text"
       bc-name="search.keyword"
       bc-triggers="keyup"
       placeholder="Type to search" />

<basis core="callback"
       method="performSearch"
       triggers="search.keyword">
</basis>

<script>
  function performSearch(args) {
    console.log("Search source changed", args.source);
  }
</script>
```

### Why this is useful

This pattern creates a small event-to-source-to-callback pipeline:

- `keyup` updates the source,
- the source triggers the callback,
- the callback executes search logic.

---

## Example 4 — external communication through `message`

```javascript
$bc.util.addMessageHandler("uploadComplete", (payload) => {
  console.log("Background or worker message received:", payload);
});
```

This is not a normal DOM event bound to a visible element.
But it is still a crucial part of the BasisCore event surface because it supports out-of-band runtime communication.

---

# Part 9 — Debugging event-related problems

## Problem: the page does not auto-render

### Check these first

- Was `autoRender` disabled?
- Was `$bc.run()` already called manually?
- Did the main script load successfully before `window.load`?
- Was the global `host` object present before BasisCore initialized?

Relevant event: **`load`**.

---

## Problem: an HTML input does not publish a source

### Check these first

- Does the element have `bc-name`?
- Does it have a valid `bc-triggers` value?
- Is the chosen event appropriate for the control?
- Is another handler preventing the interaction?

Relevant events: **`change`**, **`keyup`**, **`click`**.

---

## Problem: autocomplete opens but does not update

### Check these first

- Is the input receiving `focus`?
- Is `keyup` firing correctly?
- Is the popup result UI being refreshed?
- Is a click-outside handler immediately closing the UI?

Relevant events: **`focus`**, **`keyup`**, **`click`**.

---

## Problem: lookup selection does not finalize

### Check these first

- Does the widget expect single click or double click?
- Is `dblclick` required for final confirmation?
- Is the item list built correctly?

Relevant events: **`click`**, **`dblclick`**.

---

## Problem: a custom HTML/iframe field does not communicate back

### Check these first

- Is `window.message` being received?
- Is the iframe sending the expected payload format?
- Is the receiver attached before the message is sent?

Relevant event: **`message`**.

---

## Problem: a dynamic dependency never loads

### Check these first

- Was the script element created?
- Did the browser fire `load` or `error`?
- Is the requested global object name correct?

Relevant events: **`load`**, **`error`**.

---

# Part 10 — Design guidance for JavaScript developers

## Keep event intent clear

Do not treat all events as interchangeable.
In BasisCore, the difference between `change` and `keyup` has architectural consequences.
It changes how often sources update and how reactive the UI becomes.

## Separate value events from UI-shell events

A good pattern is:

- use `change` or `keyup` for values,
- use `click` for actions,
- use `focus` for entering an interaction state,
- use `dblclick` only when explicit confirmation is truly needed.

## Prefer simple event paths first

If a requirement can be solved with:

- `bc-triggers` on an element,
- or `events="document.click"` on a command,

that is usually cleaner than building a large custom event wiring layer.

## Remember that events are usually just the first step

In BasisCore, the event itself is rarely the final goal.
The real goal is usually:

- publish a source,
- refresh a component,
- or trigger a callback.

So when designing event behavior, think in full pipelines rather than isolated listeners.

---

# Final summary

The DOM event model of BasisCore Client v2.39.6 is intentionally compact but highly practical.
The framework clearly relies on these key browser events:

- `change`
- `click`
- `dblclick`
- `error`
- `focus`
- `keyup`
- `load`
- `message`

Those events appear across three main layers:

1. **global runtime bootstrapping and infrastructure**,
2. **HTML-backed source publication**,
3. **schema widget interaction**.

The most important mental model is this:

> **A DOM event in BasisCore is usually not an isolated browser concern. It is the trigger that moves control into the source/context/render pipeline.**

If you keep that model in mind, the event system becomes much easier to reason about.
It stops looking like a random collection of listeners and starts looking like a well-defined bridge between:

- browser interaction,
- BasisCore sources,
- and runtime component execution.
