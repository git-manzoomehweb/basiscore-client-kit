# BasisCore Client v2.39.6 — Documentation Index

This documentation pack is the chapter-based companion to the reverse-engineered master reference for **BasisCore Client v2.39.6**.

The goal of this pack is to make the client runtime understandable for **mid-level to advanced developers**, especially developers who are already comfortable with **JavaScript, HTML, runtime behavior, and browser debugging tools**.

The documentation is organized so that you can either:

- read the pack from top to bottom as a structured guide,
- jump directly to a specific command or subsystem,
- or use it as a reference while inspecting real BasisCore markup and runtime behavior.

---

## 1. Source of truth

The primary reverse-engineered reference is:

- [`BasisCore-Complete-Reference-v2.39.6.md`](./BasisCore-Complete-Reference-v2.39.6.md) — the compact master reference extracted from the inspected runtime and source materials

This chapter pack expands that reference into individual, readable documents with:

- clearer explanations,
- practical examples,
- implementation notes,
- developer-facing guidance,
- and cross-links between related topics.

---

## 2. Pack scope and verification approach

The pack covers BasisCore Client v2.39.6 in 38 chapters organized into three tiers:

- **Chapters 1–24** — the core documentation tier covering the library's entry point, the 18 core commands, the binding/runtime model, and the technical inventory.
- **Chapters 25–32** — subsystem deep dives covering browser platform integration, runtime mechanisms, client-side data engines, real-time and streaming connections, and local source providers.
- **Chapters 33–38** — schema component deep dives covering the iframe protocol, the dialog and popup system, the file upload subsystem, the lookup/autocomplete/reference patterns, the validation system, and the schema helper UIs.

Every chapter in the 25–38 range was authored from grep-verified bundle evidence with explicit citations, and reviewed against the established style template. Where a feature was visible in the bundle but its full behavior could not be reconstructed from the code (for example, the help button's click behavior in chapter 38), the chapter says so explicitly rather than inventing a behavior.

The relative file links in this documentation pack were checked against the current file set. **Status:** all chapter-to-chapter file links resolve correctly in the current directory structure. The pack can be moved as a folder and still preserve its internal chapter navigation, as long as the filenames remain unchanged.

---

## 3. Documentation map

### §1 — Entry point

- [`01-library-entry-point.md`](./01-library-entry-point.md)

### §2 — Core commands

#### Overview

- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)

#### Display commands

- [`02-01-print.md`](./02-01-print.md)
- [`02-02-list.md`](./02-02-list.md)
- [`02-03-view.md`](./02-03-view.md)
- [`02-04-tree.md`](./02-04-tree.md)
- [`02-05-chart.md`](./02-05-chart.md)

#### Schema and forms

- [`02-06-schema.md`](./02-06-schema.md)
- [`02-07-schemalist.md`](./02-07-schemalist.md)
- [`02-08-schemauploader.md`](./02-08-schemauploader.md)

For deep dives into schema-internal subsystems (file upload UI, lookup/autocomplete patterns, validation rules, helper UIs), see chapters 33–38.

#### Data-source commands

- [`02-09-inlinesource.md`](./02-09-inlinesource.md)
- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-12-cookie.md`](./02-12-cookie.md)

For local source providers (the `local` source kind that loads data from JS functions), see [`31-local-data-providers.md`](./31-local-data-providers.md).

#### Control-flow commands

- [`02-13-call.md`](./02-13-call.md)
- [`02-14-group.md`](./02-14-group.md)
- [`02-15-repeater.md`](./02-15-repeater.md)
- [`02-16-callback.md`](./02-16-callback.md)

#### Interactive/runtime commands

- [`02-17-input.md`](./02-17-input.md)
- [`02-18-select.md`](./02-18-select.md)
- [`02-19-form.md`](./02-19-form.md)
- [`02-20-unknown-html.md`](./02-20-unknown-html.md)
- [`02-21-component.md`](./02-21-component.md)

For component lifecycle hooks (`OnRendering`, `OnRendered`, `OnProcessing`, `OnProcessed`) that apply across all of these, see [`27-component-lifecycle-hooks.md`](./27-component-lifecycle-hooks.md).

### §3–11 — Syntax, runtime model, and configuration

- [`03-binding-syntax.md`](./03-binding-syntax.md) — see also [`26-token-and-prototype-extensions.md`](./26-token-and-prototype-extensions.md) for the verified token system and prototype-extension mechanics
- [`04-run-modes.md`](./04-run-modes.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`07-builtin-sources.md`](./07-builtin-sources.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`09-context-source-api.md`](./09-context-source-api.md) — see also [`32-source-propagation-and-triggers.md`](./32-source-propagation-and-triggers.md) for the four trigger mechanisms and source propagation rules
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`11-component-priority.md`](./11-component-priority.md)

### §12–16 — Larger subsystems

- [`12-chart-component.md`](./12-chart-component.md)
- [`13-schema-component.md`](./13-schema-component.md) — see also chapters 33–38 for deep dives into schema-internal subsystems
- [`14-call-command.md`](./14-call-command.md)
- [`15-api-command.md`](./15-api-command.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)

### §17–24 — Technical inventory and runtime internals

- [`17-data-bc-inventory.md`](./17-data-bc-inventory.md)
- [`18-ioc-container.md`](./18-ioc-container.md)
- [`19-dom-events.md`](./19-dom-events.md)
- [`20-dom-elements.md`](./20-dom-elements.md)
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)
- [`22-component-classes.md`](./22-component-classes.md)
- [`23-gaps-unverified.md`](./23-gaps-unverified.md)
- [`24-webpack-bundle-stats.md`](./24-webpack-bundle-stats.md)

---

### §25–32 — Subsystem deep dives

These chapters cover subsystems that complement the core command and runtime documentation in §1–24. Each is grounded in grep-verified bundle evidence.

#### Browser platform integration

- [`25-service-worker-and-web-push.md`](./25-service-worker-and-web-push.md) — service worker registration, Web Push API activation, VAPID handling, notification permission UI

#### Runtime mechanisms (extending §3–11)

- [`26-token-and-prototype-extensions.md`](./26-token-and-prototype-extensions.md) — `String.prototype` and `Element.prototype` extensions, the four token target types, the three binding syntaxes, and the CodeBlockToken AsyncFunction wrapping
- [`27-component-lifecycle-hooks.md`](./27-component-lifecycle-hooks.md) — three invocation patterns for `OnRendering`, `OnRendered`, `OnProcessing`, `OnProcessed` across renderable, HTML control, and API command components
- [`32-source-propagation-and-triggers.md`](./32-source-propagation-and-triggers.md) — the four trigger mechanisms (implicit subscription, `triggers="..."`, `bc-triggers="..."`, `events="..."`), the `_busy` guard, and the `data-bc-init` double-bind protection

#### Client-side data engines

- [`28-alasql-client-side-sql.md`](./28-alasql-client-side-sql.md) — AlaSQL integration, `dbLibPath` lazy loading, the `runSqlAsync` / `sortAsync` / `filterAsync` helpers, `format="sql"` and `format="join"` source post-processing, and `LocalDataBase` localStorage class

#### Real-time and streaming connections

- [`29-websocket-realtime-connections.md`](./29-websocket-realtime-connections.md) — the WebSocket connection class, handshake protocol, reconnection rules, four disconnect kinds, and message envelope shape
- [`30-chunkbased-streaming.md`](./30-chunkbased-streaming.md) — the chunked streaming protocol, `extractNextJSON` algorithm, the `,null]` end-marker convention, and why there is no auto-reconnect despite a vestigial `maxRetry` field

#### Local source providers

- [`31-local-data-providers.md`](./31-local-data-providers.md) — the `local` source kind, the strict `URL|FunctionName` config split, the column-array JSON shape requirement, and shared `ConvertObject` parsing with the `web` provider

---

### §33–38 — Schema component deep dives

These chapters cover subsystems that live inside the schema component and that the existing [`02-06-schema.md`](./02-06-schema.md) and [`13-schema-component.md`](./13-schema-component.md) reference but do not exhaustively document.

#### Shared UI scaffolding

- [`33-iframe-postmessage-protocol.md`](./33-iframe-postmessage-protocol.md) — the four-message JSON protocol for the schema's iframe-based modal, host clamping behavior, and security caveats around origin checking
- [`34-dialog-and-popup-system.md`](./34-dialog-and-popup-system.md) — the canonical `data-bc-html-container` modal template, the parallel `data-bc-*` and `data-sys-*` attribute families, and three popup kinds with two lifecycle patterns

#### Schema part subsystems

- [`35-file-upload-subsystem.md`](./35-file-upload-subsystem.md) — the upload viewType DOM, the four observable file phases, the FileReader-based data URL conversion, and the three `getAddedAsync` / `getEditedAsync` / `getDeletedAsync` serialization methods
- [`36-schema-lookup-autocomplete-reference.md`](./36-schema-lookup-autocomplete-reference.md) — the five search-and-reference viewTypes, the three-step query mechanism, the `qs_*` attribute prefix, the `part.dependency` cascading mechanism, and sub-schema linkage
- [`37-schema-validation.md`](./37-schema-validation.md) — the nine verified validation rules, the skip-on-empty pattern, the 16-culture i18n catalog, the `messagesApi` override mechanism, and the `errorResultSourceId` source publication
- [`38-schema-helper-uis.md`](./38-schema-helper-uis.md) — the password visibility toggle, the help button overlay, the search popup trigger, the keyword verification color cue, and other small but consequential schema helper controls

---

## 4. Recommended reading paths

### 4.1 If you are new to BasisCore Client

Read in this order:

1. [`01-library-entry-point.md`](./01-library-entry-point.md)
2. [`03-binding-syntax.md`](./03-binding-syntax.md)
3. [`04-run-modes.md`](./04-run-modes.md)
4. [`05-bc-attributes.md`](./05-bc-attributes.md)
5. [`06-host-configuration.md`](./06-host-configuration.md)
6. [`07-builtin-sources.md`](./07-builtin-sources.md)
7. [`09-context-source-api.md`](./09-context-source-api.md)

This path gives you the minimum conceptual model required to read most BasisCore markup correctly. After this, [`26-token-and-prototype-extensions.md`](./26-token-and-prototype-extensions.md) and [`32-source-propagation-and-triggers.md`](./32-source-propagation-and-triggers.md) deepen the runtime model significantly.

### 4.2 If you mainly work with markup and UI rendering

Start here:

1. [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
2. [`02-01-print.md`](./02-01-print.md)
3. [`02-02-list.md`](./02-02-list.md)
4. [`02-03-view.md`](./02-03-view.md)
5. [`02-04-tree.md`](./02-04-tree.md)
6. [`02-05-chart.md`](./02-05-chart.md)
7. [`12-chart-component.md`](./12-chart-component.md)
8. [`27-component-lifecycle-hooks.md`](./27-component-lifecycle-hooks.md)

### 4.3 If you mainly work with schema-driven forms

Start here:

1. [`02-06-schema.md`](./02-06-schema.md)
2. [`02-07-schemalist.md`](./02-07-schemalist.md)
3. [`02-08-schemauploader.md`](./02-08-schemauploader.md)
4. [`13-schema-component.md`](./13-schema-component.md)
5. [`17-data-bc-inventory.md`](./17-data-bc-inventory.md)
6. [`20-dom-elements.md`](./20-dom-elements.md)

Then for the schema-internal deep dives, read in this order:

7. [`33-iframe-postmessage-protocol.md`](./33-iframe-postmessage-protocol.md)
8. [`34-dialog-and-popup-system.md`](./34-dialog-and-popup-system.md)
9. [`35-file-upload-subsystem.md`](./35-file-upload-subsystem.md)
10. [`36-schema-lookup-autocomplete-reference.md`](./36-schema-lookup-autocomplete-reference.md)
11. [`37-schema-validation.md`](./37-schema-validation.md)
12. [`38-schema-helper-uis.md`](./38-schema-helper-uis.md)

This combined path gives you both the configuration model and the implementation-level view of every UI primitive and subsystem inside a schema-driven form.

### 4.4 If you mainly work with data flow and runtime integration

Start here:

1. [`02-09-inlinesource.md`](./02-09-inlinesource.md)
2. [`02-10-dbsource.md`](./02-10-dbsource.md)
3. [`02-11-api.md`](./02-11-api.md)
4. [`02-12-cookie.md`](./02-12-cookie.md)
5. [`06-host-configuration.md`](./06-host-configuration.md)
6. [`09-context-source-api.md`](./09-context-source-api.md)
7. [`10-merge-strategies.md`](./10-merge-strategies.md)
8. [`31-local-data-providers.md`](./31-local-data-providers.md)
9. [`32-source-propagation-and-triggers.md`](./32-source-propagation-and-triggers.md)

The final two chapters (31, 32) are essential for understanding the full source-flow picture beyond the bundled command set.

### 4.5 If you work with real-time data and streaming

Start here:

1. [`09-context-source-api.md`](./09-context-source-api.md)
2. [`02-09-inlinesource.md`](./02-09-inlinesource.md)
3. [`32-source-propagation-and-triggers.md`](./32-source-propagation-and-triggers.md)
4. [`29-websocket-realtime-connections.md`](./29-websocket-realtime-connections.md)
5. [`30-chunkbased-streaming.md`](./30-chunkbased-streaming.md)

This path covers the full live-data spectrum, from one-shot fetches through subscription-driven sources to chunked streams.

### 4.6 If you work with client-side query and analysis

Start here:

1. [`02-09-inlinesource.md`](./02-09-inlinesource.md)
2. [`02-10-dbsource.md`](./02-10-dbsource.md)
3. [`28-alasql-client-side-sql.md`](./28-alasql-client-side-sql.md)
4. [`32-source-propagation-and-triggers.md`](./32-source-propagation-and-triggers.md)

The AlaSQL chapter is the right place to learn how to compose multi-source queries entirely on the client.

### 4.7 If you work with offline, push, or PWA features

Start here:

1. [`01-library-entry-point.md`](./01-library-entry-point.md)
2. [`06-host-configuration.md`](./06-host-configuration.md)
3. [`25-service-worker-and-web-push.md`](./25-service-worker-and-web-push.md)

This is the dedicated path for service worker and Web Push integration.

### 4.8 If you are reverse-engineering or debugging the client runtime

Start here:

1. [`18-ioc-container.md`](./18-ioc-container.md)
2. [`19-dom-events.md`](./19-dom-events.md)
3. [`20-dom-elements.md`](./20-dom-elements.md)
4. [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)
5. [`22-component-classes.md`](./22-component-classes.md)
6. [`23-gaps-unverified.md`](./23-gaps-unverified.md)
7. [`24-webpack-bundle-stats.md`](./24-webpack-bundle-stats.md)

Then for verified deep-dive evidence on specific subsystems, jump to whichever 25–38 chapter is relevant.

---

## 5. How to use this pack effectively

A practical way to use this documentation during real development is:

1. identify the command, attribute, or subsystem you are using,
2. read the corresponding focused chapter,
3. use the related-chapter links at the top of that chapter,
4. compare your markup against the examples,
5. and only then move to the master reference if you need a denser summary.

In other words:

> **Use the chapter files for learning and implementation. Use the master reference for compact cross-checking.**

For chapters 25–38 specifically, every section that documents a behavior cites the verified bundle code or CSS that backs it. When debugging, you can use those citations as an anchor for your own grep verification against `basiscore-2.39.6.min.js`.

---

## 6. Notes about file naming

The filenames in this pack are intentionally stable and numbered.

That design supports:

- predictable reading order,
- reliable relative linking,
- easier archive/export workflows,
- and future conversion into wiki pages, static documentation sites, or printed technical documentation.

If you rename files, update all relative references accordingly.

---

## 7. Current documentation status

This pack covers the BasisCore Client v2.39.6 in 38 chapters across three tiers:

- **§1–24** — core documentation (entry point, 18 commands, runtime model, technical inventory)
- **§25–32** — subsystem deep dives (browser integration, runtime mechanisms, data engines, real-time, local sources)
- **§33–38** — schema component deep dives (iframe protocol, dialog system, file upload, lookup/autocomplete, validation, helper UIs)

Chapters in the 25–38 range were authored from grep-verified bundle evidence with line-number citations. They follow a consistent structure: master-reference link, related-chapters block, opening overview, "why this chapter matters" section, verified implementation evidence section, mental-model summary, detailed sections, worked example, verified pitfalls (typically 7–10), debugging guide (typically 5–7 steps), when-to-use guidance, mental model recap, suggested progression, and summary.

What remains important is ongoing refinement as additional runtime evidence becomes available. The pack explicitly preserves a certainty boundary in:

- [`23-gaps-unverified.md`](./23-gaps-unverified.md)

Where chapters 25–38 found bundle features that could not be fully reconstructed from code (for example, the `data-bc-help-btn` click behavior in chapter 38), each chapter says so explicitly rather than inventing a behavior. Honest disclosure of evidence boundaries is a deliberate quality gate of the pack.

---

## 8. Suggested next steps

After reading this index, useful next directions are:

- a **consistency pass** across all chapters for naming uniformity,
- a **terminology pass** to align Persian and English technical vocabulary,
- an **example-quality pass** that adds more realistic multi-source markup,
- expansion into specific subsystems where evidence is currently thin (search Schema's `getValuesAsync` flow, the IoC container's tsyringe-based decorator chain, D3-backed chart configurations beyond the basics),
- and integration of the pack into a static documentation site for searchable browsing.

---

*Prepared for the BasisCore Client v2.39.6 documentation pack.*
*This index reflects the complete 38-chapter pack as of the most recent extension series (chapters 25–38).*
