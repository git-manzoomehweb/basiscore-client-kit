# §24 — Webpack Bundle Stats

> **Reference chapter in the master reference**: [`BasisCore-Complete-Reference-v2.39.6.md` → §24 Webpack Bundle Stats](./BasisCore-Complete-Reference-v2.39.6.md#24-webpack-bundle-stats)
>
> Related chapters in this documentation pack:
> [`01-library-entry-point.md`](./01-library-entry-point.md),
> [`02-21-component.md`](./02-21-component.md),
> [`06-host-configuration.md`](./06-host-configuration.md),
> [`08-bc-util-namespace.md`](./08-bc-util-namespace.md),
> [`11-component-priority.md`](./11-component-priority.md),
> [`12-chart-component.md`](./12-chart-component.md),
> [`13-schema-component.md`](./13-schema-component.md),
> [`18-ioc-container.md`](./18-ioc-container.md),
> [`22-component-classes.md`](./22-component-classes.md),
> [`23-gaps-unverified.md`](./23-gaps-unverified.md)

---

## 1. Why this chapter matters

Bundle statistics look like a minor appendix until you need to answer questions such as:

- “How large is the shipped client runtime?”
- “Which parts are clearly bundled and which ones are loaded later?”
- “How much of the original source tree can be reconstructed from the distributed file?”
- “Why do some capabilities feel easy to verify from the bundle while others remain partially uncertain?”
- “What should I inspect first when reverse-engineering a new BasisCore version?”

That is what this chapter is for.

It explains **what the shipped `basiscore-2.39.6.min.js` bundle tells us, what it does not tell us, how the reverse-engineered structure relates to the uploaded TypeScript source tree, which dependencies are visible in the distribution, and how JavaScript developers can use bundle-level evidence when debugging or validating runtime behavior**.

This chapter is not just a number list.
It is the closing technical summary of the whole documentation pack.

---

## 2. The verified bundle snapshot

For the inspected **BasisCore Client v2.39.6** distribution, the reverse-engineered master reference identifies the following high-level facts:

- **Distributed file**: `basiscore-2.39.6.min.js`
- **Approximate minified size**: **481 KB**
- **Total webpack modules**: **54**
- **CSS modules**: **10**
- **Runtime / logic modules**: **44**

These numbers are useful because they tell us something important about the architecture.

BasisCore Client v2.39.6 is **not** a tiny “single-purpose helper script.”
It is a compact but substantial runtime that includes:

- command parsing,
- rendering components,
- schema/form infrastructure,
- source management,
- token evaluation,
- connection handling,
- chart rendering support,
- IoC wiring,
- and several HTML-element integration paths.

At the same time, it is also **not** an enormous front-end application framework bundle.
Compared with many modern SPA bundles, 481 KB minified is still relatively compact for the amount of runtime behavior it contains.

So the right mental model is:

> **BasisCore Client is a medium-sized, capability-dense runtime with a surprisingly broad feature surface for its shipped bundle size.**

---

## 3. What these numbers do and do not mean

### 3.1 What they do mean

The module count helps you understand the product’s packaging strategy.
A bundle with only a handful of modules would suggest a narrow and highly specialized library.
A bundle with dozens of modules, several CSS assets, multiple component layers, and clearly separated runtime subsystems suggests a broader internal architecture.

That is exactly what we see here.

Even in minified form, the bundle reveals a product with real subsystem boundaries:

- chart rendering,
- renderable display commands,
- collection commands,
- HTML element adapters,
- schema controls,
- token and wrapper utilities,
- source/repository/context infrastructure,
- service worker / push-related support,
- and dependency-injection plumbing.

### 3.2 What they do **not** mean

Bundle statistics are not a complete measure of public API complexity.
A small module may represent an important public feature, while a large subsystem may remain mostly internal.

They also do not tell you:

- how stable a feature contract is across versions,
- how well documented a feature is,
- how often it is used in production markup,
- or whether a visible internal subsystem is meant to be authored directly by end users.

So bundle stats are best treated as:

> **an architectural clue, not a substitute for component-level documentation.**

---

## 4. Bundled dependencies visible in v2.39.6

The reverse-engineered reference and the inspected source tree make several dependencies visible at a practical level.

### 4.1 D3.js

D3 is clearly used by the chart subsystem.
That is why the chart feature set is richer than a minimal “draw a bar chart from JSON” implementation.
It also explains why chart behavior feels like a separate rendering world inside BasisCore rather than a thin wrapper around plain HTML.

You can see the practical effect of this in:

- [`02-05-chart.md`](./02-05-chart.md)
- [`12-chart-component.md`](./12-chart-component.md)

### 4.2 lodash

The runtime uses lodash-style deep merge behavior, most notably around option scoping and configuration inheritance.
That matters when understanding `group`, host option overrides, and configuration merging.

Relevant chapters:

- [`06-host-configuration.md`](./06-host-configuration.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)

### 4.3 tsyringe

BasisCore uses an IoC / DI model built on top of **tsyringe**.
This is one reason the runtime feels more like an organized application kernel than a simple DOM utility.

Relevant chapters:

- [`18-ioc-container.md`](./18-ioc-container.md)
- [`22-component-classes.md`](./22-component-classes.md)

### 4.4 AlaSQL

AlaSQL is associated with `dbsource` behavior and is important for understanding client-side querying.
However, the runtime configuration makes it clear that database support is not simply “always fully in memory and always eagerly bundled the same way.”
The docs and runtime behavior suggest a more selective loading model.

Relevant chapters:

- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`23-gaps-unverified.md`](./23-gaps-unverified.md)

---

## 5. The reconstructed tree from the distributed bundle

One of the most useful outputs of reverse-engineering the bundle is the partial reconstruction of the source tree from webpack path metadata.

The master reference gives the following compact reconstructed structure:

```text
src/
├── component/
│   ├── chart/
│   │   └── assets/style.css
│   └── renderable/
│       └── schema/
│           ├── part-control/
│           │   ├── auto-fill/
│           │   │   └── assets/style.css
│           │   ├── html/
│           │   │   └── assets/style.css
│           │   ├── lookup/
│           │   │   └── assets/style.css
│           │   ├── unknown/
│           │   │   └── assets/style.css
│           │   └── upload/
│           │       └── assets/style.css
│           ├── question-container/
│           │   └── assets/style.css
│           ├── question-part/
│           │   └── assets/style.css
│           ├── question/
│           │   └── assets/style.css
│           └── section/
│               └── assets/style.css
```

This reconstructed tree is valuable for two reasons.

### 5.1 It proves subsystem boundaries

Even when minified JavaScript is hard to read, webpack source paths preserve clues about how the project was organized.
The chart subsystem is clearly its own feature area.
The schema subsystem is clearly much larger and internally partitioned into multiple specialized control families.

### 5.2 It exposes what the bundle emphasizes

Notice how much of the reconstructed tree is related to **schema rendering CSS**.
That tells you something operationally important:

> **Schema rendering is not a side feature in BasisCore Client. It is one of the major internal product surfaces.**

That observation matches what we already saw in:

- [`02-06-schema.md`](./02-06-schema.md)
- [`12-chart-component.md`](./12-chart-component.md)
- [`13-schema-component.md`](./13-schema-component.md)
- [`17-data-bc-inventory.md`](./17-data-bc-inventory.md)

---

## 6. The bundle tree is real, but partial

A very important caution:

The reconstructed webpack tree is **not** the whole source tree.
It is only the part that remains meaningfully visible through the bundled output.

That distinction matters.

If you only looked at the bundle-derived tree above, you might incorrectly conclude that the client runtime is mostly:

- chart CSS,
- schema CSS,
- and a small amount of surrounding JavaScript.

But the uploaded source package shows a much broader project structure.

The real source tree includes many areas that are only partially visible from webpack path fragments, such as:

- command base classes,
- collection components,
- HTML element adapters,
- token infrastructure,
- wrapper utilities,
- context and repository layers,
- option management,
- event infrastructure,
- service worker support,
- and many example pages.

So the right conclusion is:

> **The webpack reconstruction is highly useful, but it is a visibility slice—not a complete map of the repository.**

---

## 7. How the uploaded source tree expands the picture

The uploaded `BasisCore.Client-v2` source package confirms that the real project is considerably richer than the compact bundle-derived tree suggests.

At a high level, the real `src/` layout includes areas such as:

- `src/component/` — the largest runtime area,
- `src/token/` — token parsing and binding infrastructure,
- `src/options/` — configuration and option handling,
- `src/context/` — scope and source context behavior,
- `src/wrapper/` — wrapper-level public surfaces such as utilities,
- `src/repository/` — repositories and runtime storage patterns,
- `src/event/` — event abstractions,
- `src/data/` — data-related helpers,
- `src/ServiceWorker/` — service worker support,
- and root runtime files such as `BasisCore.ts`, `Util.ts`, and `index.ts`.

That is important because it clarifies a common misconception:

> **The distributed bundle looks compact, but the underlying project is a real multi-layer client runtime—not just a set of DOM-rendering helpers.**

This fuller source view also explains why some chapters in this pack could be documented with higher confidence than a bundle-only reverse-engineering effort would normally allow.

---

## 8. Why CSS module count matters more than it first appears

The **10 CSS modules** are not just a trivial style footnote.
They tell us which parts of the runtime have strong built-in presentation expectations.

In BasisCore Client v2.39.6, CSS visibility is especially strong around:

- charts,
- schema question layout,
- schema parts and controls,
- autocomplete,
- lookup,
- upload,
- embedded HTML dialogs,
- and unknown-control fallback behavior.

That matters for developers because it means some features are not just data-driven runtime abstractions.
They also come with a built-in DOM structure plus styling assumptions.

In practice, that means:

- custom CSS can affect behavior indirectly by breaking expected layout assumptions,
- schema-related controls should be inspected with browser devtools when behavior seems “logical but visually wrong,”
- and certain internal runtime elements are easier to identify because they come with stable `data-bc-*` structure and accompanying CSS.

Relevant chapters:

- [`13-schema-component.md`](./13-schema-component.md)
- [`17-data-bc-inventory.md`](./17-data-bc-inventory.md)
- [`20-dom-elements.md`](./20-dom-elements.md)

---

## 9. What the bundle stats say about product priorities

Looking at the shipped bundle and the real source tree together, several priorities become clear.

### 9.1 Rendering and forms are central

The balance of visible modules strongly suggests that BasisCore Client is built around:

- rendering data into DOM,
- creating structured data-entry experiences,
- managing sources and source-triggered updates,
- and coordinating multiple command families under one runtime.

This is not an “API SDK first” client library.
It is a **rendering-and-interaction runtime first**.

### 9.2 Schema is one of the heaviest product surfaces

The density of schema-related code and assets confirms that `schema` is not just a convenience feature.
It is one of the major product investments in the client runtime.

### 9.3 Charts are important, but still a bounded subsystem

Charts are clearly integrated and meaningful, but they do not dominate the whole client library.
That fits the product well: charts are part of the system, not the entire system.

### 9.4 The architecture favors extensibility through runtime composition

The presence of IoC, wrappers, components, source repositories, and `component.*` extensibility shows a runtime designed for composition rather than one-off hardcoded markup handling.

---

## 10. Practical reverse-engineering workflow for developers

If you need to analyze a future BasisCore bundle, the following workflow is effective.

### 10.1 Start with the shipped minified file

First identify the distributed runtime file and preserve a copy.
For this documentation pack, that file is:

```html
<script src="./basiscore-2.39.6.min.js"></script>
```

or, in deployment form:

```html
<script src="https://cdn.basiscore.net/_js/basiscore-2.39.6.min.js"></script>
```

### 10.2 Beautify before reading

A beautified copy is much easier to inspect than the raw minified output.

Example workflow:

```bash
npx js-beautify basiscore-2.39.6.min.js > basiscore-2.39.6.beautified.js
```

This is not enough to recover names perfectly, but it makes structure, control flow, and registration patterns much easier to trace.

### 10.3 Look for registration boundaries

In a runtime like BasisCore, one of the fastest ways to orient yourself is to find:

- command registration,
- exported wrapper surfaces,
- source repository setup,
- major constructor paths,
- event registration,
- and feature-specific managers.

This approach is what makes chapters like these possible:

- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`18-ioc-container.md`](./18-ioc-container.md)
- [`22-component-classes.md`](./22-component-classes.md)

### 10.4 Use the bundle tree only as the first clue

Webpack paths are helpful, but they are not sufficient.
They should guide where you look next, not define the entire truth.

### 10.5 Cross-check against real source when available

Once actual source files are available, use them to validate or correct the bundle-only assumptions.
That is especially important for:

- priorities,
- internal base classes,
- lifecycle behavior,
- configuration paths,
- and command-level limitations.

### 10.6 Keep a certainty boundary

Do not silently turn inference into fact.
That is why this pack includes [`23-gaps-unverified.md`](./23-gaps-unverified.md).

---

## 11. Practical debugging value of bundle awareness

Bundle stats are also useful in day-to-day debugging.

### 11.1 When the runtime feels “too large to understand”

The module count reminds you that BasisCore is organized into subsystems.
So when debugging, avoid trying to “read the whole runtime.”
Instead, narrow the problem to one area:

- renderable command,
- source publication,
- token resolution,
- schema control,
- chart rendering,
- or HTML-element adapter behavior.

### 11.2 When a feature seems undocumented

The bundle may still reveal:

- class names,
- registration tokens,
- embedded assets,
- hidden DOM vocabulary,
- or dependency usage.

That often gives enough evidence to build a safe working model.

### 11.3 When comparing versions

If a future version changes:

- total size,
- module count,
- visible subsystem layout,
- or dependency footprint,

that can be an early signal that a major runtime behavior shift has occurred—even before you finish reading the new source.

---

## 12. License note

The shipped file includes a license header comment indicating that license information is provided separately.

Typical visible header form:

```text
/*! For license information please see basiscore.min.js.LICENSE.txt */
```

This matters for two reasons:

1. it tells you the distributed bundle was produced through a standard bundling pipeline that emits separate license metadata,
2. and it reminds you not to assume that all dependency/license detail is preserved inline in the minified file itself.

---

## 13. Limitations of this chapter

This chapter is intentionally focused on **architectural interpretation of the bundle**, not on proving every webpack-internal implementation detail.

So it does **not** attempt to:

- reconstruct every hidden module boundary perfectly,
- provide exact per-module byte sizes,
- reproduce full bundler configuration,
- or claim that every visible path in the distributed build maps one-to-one to the original repository structure.

For the current documentation purpose, that level of detail would add much more noise than value.

What matters here is that the bundle gives us a reliable architectural outline, and that outline matches the broader runtime model documented throughout this pack.

---

## 14. Final interpretation

The webpack bundle statistics for BasisCore Client v2.39.6 support a clear overall conclusion:

- the shipped client is compact enough to distribute easily,
- but rich enough to contain a serious runtime architecture,
- with schema and rendering as major product surfaces,
- charts as a meaningful but bounded subsystem,
- IoC and wrapper layers supporting extensibility,
- and enough preserved structure to make disciplined reverse-engineering practical.

That is why the bundle matters.
It is not just the file you deploy.
It is also one of the strongest sources of truth about how BasisCore Client is really built.

---

## 15. Recommended follow-up reading

To continue from this closing chapter, the most useful follow-up sequence is:

1. [`22-component-classes.md`](./22-component-classes.md) — to connect the bundle view to real runtime classes
2. [`18-ioc-container.md`](./18-ioc-container.md) — to understand how runtime pieces are wired together
3. [`13-schema-component.md`](./13-schema-component.md) — to study the largest subsystem in practical detail
4. [`12-chart-component.md`](./12-chart-component.md) — to see how a bounded subsystem is implemented inside the same runtime
5. [`23-gaps-unverified.md`](./23-gaps-unverified.md) — to keep certainty boundaries explicit when extending the reference

---

## 16. Summary

If you only need one short takeaway from this chapter, use this one:

> **`basiscore-2.39.6.min.js` is a moderately sized but architecturally rich client runtime whose bundle statistics reinforce everything the rest of this documentation pack has shown: BasisCore Client is organized, extensible, rendering-heavy, and far more systematic than a simple markup helper library.**
