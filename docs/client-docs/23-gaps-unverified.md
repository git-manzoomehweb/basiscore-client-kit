# §23 — Gaps / Unverified Areas

> Reference chapter in the master reference: [`BasisCore-Complete-Reference-v2.39.6.md` → §23 Notes on Gaps / Still-Unverified Items](./BasisCore-Complete-Reference-v2.39.6.md#23-notes-on-gaps--still-unverified-items)
>
> Related chapters in this documentation pack:
> [`02-08-schemauploader.md`](./02-08-schemauploader.md),
> [`02-10-dbsource.md`](./02-10-dbsource.md),
> [`02-12-cookie.md`](./02-12-cookie.md),
> [`02-15-repeater.md`](./02-15-repeater.md),
> [`06-host-configuration.md`](./06-host-configuration.md),
> [`16-group-callback-exposer.md`](./16-group-callback-exposer.md),
> [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md),
> [`24-webpack-bundle-stats.md`](./24-webpack-bundle-stats.md)

---

## 1. Why this chapter exists

A serious technical reference should not pretend that every detail is equally certain.

This documentation pack was produced from a combination of:

- the shipped **`basiscore-2.39.6.min.js`** bundle,
- a reverse-engineered master reference,
- the uploaded **BasisCore.Client-v2** source tree,
- and the stub files included in the docs pack.

That gives us a very strong working understanding of BasisCore Client v2.39.6. However, not every behavior is equally verified.

Some topics are backed directly by readable source code and repeated runtime patterns. Others are only partially visible through the bundle, surrounding code, naming conventions, or incomplete examples. A few topics are clearly present in the product, but their full public authoring contract is still not fully proven.

This chapter records those boundaries explicitly.

That is not a weakness. It is engineering discipline.

---

## 2. How to read certainty in this documentation set

Throughout this documentation pack, content should be interpreted with the following certainty model.

### 2.1 Verified

A statement is **verified** when at least one of the following is true:

- it is directly visible in the inspected TypeScript source,
- it is directly observable in the shipped v2.39.6 bundle,
- or it is confirmed by consistent runtime behavior.

Examples:

- the existence of major core commands,
- the general structure of `schema`, `api`, `call`, `group`, and `component`,
- the built-in sources such as `cms.query` and `cms.cookie`,
- the presence of lifecycle hooks like `OnProcessing` and `OnRendered`,
- the existence of connection providers such as `web`, `chunkbased`, `websocket`, `local`, `rest`, and `push`.

### 2.2 Strongly inferred

A statement is **strongly inferred** when the code strongly suggests it, but the full public surface is not described in one place.

Examples:

- a command clearly exists and has a real implementation, but its complete author-facing attribute contract is scattered across multiple files,
- a workflow is visible in component code, but the complete expected server contract is not fully documented,
- an internal DOM or event pattern is stable enough to describe, but not clearly intended as a formal public API.

### 2.3 Partially verified

A topic is **partially verified** when one portion is clear but another important portion is still uncertain.

Examples:

- a command exists and its runtime behavior is visible, but its full request/response contract is not,
- a feature is configured at host level, but the deployment-side requirements remain unclear,
- a connection type is implemented, but its protocol details are not fully recoverable from the available evidence.

### 2.4 Unverified

A topic is **unverified** when the current evidence is not strong enough to make precise claims.

In those cases, this documentation avoids pretending certainty.

---

## 3. What is already strong enough to rely on

Before listing the remaining gaps, it is important to state that a large part of the system is already well understood.

You can reasonably rely on the documentation in this pack for the following areas:

- the overall entry-point model and `$bc` wrapper,
- command categories and their general responsibilities,
- binding syntax and token evaluation patterns,
- host configuration concepts,
- built-in sources,
- context/source publishing and merge behavior,
- most of the renderable command model,
- schema structure and runtime direction,
- the general existence and purpose of internal `data-bc-*` DOM markers,
- chart rendering concepts,
- IoC/container architecture at a practical level,
- and the overall runtime lifecycle of source publication and component execution.

In other words, the remaining gaps are not foundational gaps. They are edge, depth, or contract-detail gaps.

---

## 4. Remaining gaps that still matter

The following sections describe the main areas where additional verification would still improve this documentation set.

## 4.1 `schemauploader` end-to-end contract

Related chapter: [`02-08-schemauploader.md`](./02-08-schemauploader.md)

### What is verified

The command exists and has a real implementation.

From the available code, the following are already clear:

- `schemauploader` reads from a `datamembername` source,
- it only processes the **first row** of that source in the observed implementation,
- it extracts file metadata and content from that row,
- and it performs a network request using JSON-oriented payload handling.

### What remains unclear

The full end-to-end server contract is still not completely proven:

- the canonical request payload shape for all upload modes,
- the exact supported answer field patterns,
- whether multiple file rows are officially supported through repeated invocations or only through pre-aggregation,
- whether all declared request headers are truly respected in the release bundle,
- and what the officially intended response payload must look like for success, partial success, or validation failure.

### Practical consequence

Use `schemauploader` when you control both client and server and can test the integration directly. Treat it as a feature that is real and usable, but still deserving of a small proof-of-contract test before adopting it widely across projects.

---

## 4.2 `repeater` public authoring surface

Related chapter: [`02-15-repeater.md`](./02-15-repeater.md)

### What is verified

`repeater` is a real registered command and has a real implementation class.

The inspected source shows enough to conclude that:

- it creates child contexts,
- it repeats child rendering over source data,
- and it belongs to the collection-oriented execution model.

### What remains unclear

What is still weaker than ideal is the **complete public authoring contract**:

- the full supported attribute list,
- whether any special repeater-only attributes exist beyond the obvious source-binding model,
- whether there are official authoring patterns distinct from `print`,
- and which behaviors are intended as public semantics versus implementation details.

### Practical consequence

Today, `repeater` should be treated as a real command but also as one that deserves closer project-level testing than more mature, better-understood commands such as `print`, `view`, or `schema`.

---

## 4.3 `cookie` command public usage depth

Related chapter: [`02-12-cookie.md`](./02-12-cookie.md)

### What is verified

A real `CookieComponent` exists.

The available source confirms that BasisCore has cookie-related functionality beyond merely exposing `cms.cookie` as a built-in source.

### What remains unclear

The following details are still weaker than ideal from a documentation standpoint:

- the complete supported attribute set for the `cookie` command,
- the intended author-facing syntax for common operations,
- expiry, path, domain, secure, and same-site handling in practical authoring examples,
- and whether all cookie-related use cases are intended to be solved through the command itself versus plain browser/JavaScript behavior plus `cms.cookie`.

### Practical consequence

If your project only needs to **read** cookie data, prefer the built-in `cms.cookie` source when possible.

If your project needs to **write** cookies declaratively through BasisCore, test the exact behavior in your target browsers before treating the command as a fully documented configuration surface.

---

## 4.4 `dbsource` and full AlaSQL operating envelope

Related chapters: [`02-10-dbsource.md`](./02-10-dbsource.md), [`10-merge-strategies.md`](./10-merge-strategies.md)

### What is verified

The library clearly integrates with AlaSQL and supports client-side data work.

The following are already well supported by the evidence:

- `dbsource` is real,
- AlaSQL loading is part of the client runtime model,
- in-memory data shaping is a legitimate feature area,
- and SQL-like operations are part of the intended product capability.

### What remains unclear

The exact **supported operational envelope** is still not fully established:

- what SQL subset should be treated as officially safe,
- whether multi-database scenarios are first-class or incidental,
- how query performance scales with large client datasets,
- how long client-side databases live across render cycles,
- and what boundaries exist around concurrent use, re-initialization, or schema evolution.

### Practical consequence

Use `dbsource` for local shaping, joining, filtering, and convenience transformations.
Do not assume it is a replacement for a fully designed client-side database layer until your own workload proves it.

---

## 4.5 Connection protocol details beyond the public host settings

Related chapter: [`06-host-configuration.md`](./06-host-configuration.md)

### What is verified

BasisCore clearly supports multiple connection families:

- `web`,
- `chunkbased`,
- `websocket`,
- `local`,
- `rest`,
- `push`.

The host configuration model for selecting and configuring these is visible and practical.

### What remains unclear

The full protocol-level contract is not equally well recovered for all providers.

Areas still deserving caution include:

- exact chunk frame format for `chunkbased`,
- heartbeat timing and payload conventions for different providers,
- reconnect expectations for websocket and chunk streams,
- full request/response shape for `rest` in less common cases,
- and the exact authoring contract for `local` connection libraries.

### Practical consequence

The **existence** of these providers is trustworthy.
The **fine details** of all protocol shapes are not equally documented.
If you are building infrastructure around non-standard providers, run an explicit contract test against the exact release you deploy.

---

## 4.6 Push notifications and service worker deployment contract

Related chapter: [`06-host-configuration.md`](./06-host-configuration.md)

### What is verified

The runtime clearly contains push-related code and service worker integration points.

The following are visible:

- host-level `push` configuration,
- use of `applicationServerKey`,
- service worker registration logic,
- and browser Push API subscription handling.

### What remains unclear

The remaining uncertainty is not about the **existence** of push support. It is about the **complete deployment contract**:

- exact backend subscription payload expectations,
- full server-side message format conventions,
- production-grade error/retry patterns,
- VAPID operational assumptions beyond the visible public key usage,
- and the intended project structure for service worker hosting across different deployment environments.

### Practical consequence

Treat push support as real but infrastructure-sensitive. It is suitable for controlled implementation work, but not something to roll out blindly without a full browser-to-server test path.

---

## 4.7 `component.*` repository loading conventions

Related chapters: [`02-21-component.md`](./02-21-component.md), [`18-ioc-container.md`](./18-ioc-container.md)

### What is verified

The `component` family is real and important.

The inspected source strongly supports that:

- `component.*` names are resolved dynamically,
- repository- and namespace-based loading is part of the design,
- and user-defined or external components are an intended extension point.

### What remains unclear

What is still less explicit than ideal:

- the exact shape a custom repository should expose,
- the preferred packaging pattern for reusable third-party components,
- versioning expectations across repositories,
- and which loading conventions are stable public extension points versus internal implementation conveniences.

### Practical consequence

You can extend BasisCore through dynamic components, but for reusable platform-level libraries you should create a small internal standard in your team rather than assuming every repository convention is stable across versions.

---

## 4.8 Lifecycle hook semantics across all components

Related chapter: [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)

### What is verified

Lifecycle-related attributes such as the following are clearly present:

- `OnProcessing`,
- `OnProcessed`,
- `OnRendering`,
- `OnRendered`,
- `preventDefault`,
- `stopPropagation`.

The general mechanism is clear: BasisCore resolves these at runtime and executes associated behavior around processing/rendering/event flow.

### What remains unclear

The remaining uncertainty is mainly about **consistency boundaries**:

- whether all source-backed components interpret lifecycle hooks identically,
- whether every hook is guaranteed in every render path,
- what the exact payload shape is in all cases,
- and which combinations of event-driven behavior and lifecycle attributes are officially supported.

### Practical consequence

Lifecycle hooks are suitable for controlled extension points.
However, if your project depends on very specific ordering across multiple commands and nested components, build small integration tests to confirm the exact order for your page structure.

---

## 4.9 Internal DOM vocabulary is not the same as public authoring API

Related chapter: [`17-data-bc-inventory.md`](./17-data-bc-inventory.md)

### What is verified

The runtime uses a broad internal `data-bc-*` vocabulary for generated DOM and component coordination.

### What remains unclear

The main uncertainty is not whether these markers exist. They do.
The real question is which of them should be treated as:

- stable enough for debugging,
- useful enough for CSS targeting,
- or public enough for long-term automation/integration.

In most cases, that line is not formally documented by the product itself.

### Practical consequence

Use `data-bc-*` for:

- debugging,
- DOM inspection,
- short-range styling when necessary,
- and understanding runtime structure.

Avoid building mission-critical automation that assumes every internal marker is a guaranteed permanent contract.

---

## 4.10 Bundle-to-source drift

Related chapters: [`22-component-classes.md`](./22-component-classes.md), [`24-webpack-bundle-stats.md`](./24-webpack-bundle-stats.md)

### What is verified

We have both a shipped minified bundle and an uploaded source tree that strongly corresponds to the same product family.

### What remains unclear

The last important uncertainty is whether **every inspected source file maps perfectly to the exact shipped build**.

This matters because:

- source trees can be ahead of a release bundle,
- internal branches can differ,
- comment-free minified builds can flatten nuance,
- and small implementation changes may not be reflected equally across all evidence sources.

### Practical consequence

When source and bundle agree, confidence is high.
When they differ, the **release bundle** should be treated as the practical source of truth for shipped runtime behavior.

---

## 5. Topics that are weaker only at the edge, not at the core

It is worth repeating that many of the remaining gaps are about **depth**, not **existence**.

For example:

- we know `schemauploader` exists,
- we know `repeater` exists,
- we know push support exists,
- we know `dbsource` exists,
- we know `cookie` exists,
- and we know dynamic component loading exists.

The remaining work is mainly about:

- complete authoring syntax,
- exact protocol shapes,
- stability guarantees,
- deployment conventions,
- and operational edge behavior.

That distinction is important when planning real projects.

---

## 6. Safe rules for developers working with partially verified areas

When a feature falls into a partially verified area, use the following rules.

## 6.1 Prefer thin proof-of-contract tests

Before rolling a partially verified feature into many pages, create one focused page that proves:

- the authoring syntax,
- the request/response shape,
- the event/lifecycle sequence,
- and failure behavior.

A one-page proof saves much more time than guessing from implementation hints.

## 6.2 Treat the release bundle as the final runtime authority

If the readable source suggests one thing but the shipped bundle behaves differently, prefer the bundle.

Projects run the bundle, not the comments in the repository.

## 6.3 Separate “supported” from “observed”

A behavior may be observed in code without being a good long-term contract.

For example:

- reading an internal `data-bc-*` marker is possible,
- but designing a whole automation framework around it may be fragile.

## 6.4 Avoid wide abstraction on narrow evidence

Do not build a general framework around a feature after a single successful experiment.

First verify:

- multiple inputs,
- multiple source sizes,
- failure cases,
- and at least one release upgrade path.

## 6.5 Document your project-level contract

If your team adopts a partially verified feature, document the exact subset you depend on.

That turns a weak external contract into a strong internal contract.

---

## 7. Recommended verification workflow for future maintainers

If you want to close the remaining gaps over time, this is the most effective order.

## 7.1 Start with the release bundle

Use the shipped `basiscore-2.39.6.min.js` as the baseline runtime truth.

Questions to answer first:

- does the feature clearly exist,
- which code path triggers it,
- what attributes or settings reach it,
- and what output/request does it produce.

## 7.2 Cross-check against the readable source tree

After locating the runtime path, inspect the uploaded source tree for:

- class names,
- helper functions,
- option types,
- event flow,
- and related example files.

## 7.3 Build a minimal live example

For anything still uncertain, build the smallest possible reproduction.

A good verification example contains:

- one page,
- one host configuration object,
- one controlled source,
- and one visible result or network trace.

## 7.4 Capture network and console evidence

For connection-heavy features such as:

- `api`,
- `call`,
- `schemauploader`,
- `chunkbased`,
- `websocket`,
- `push`,

capture:

- request payloads,
- response payloads,
- headers,
- console logs,
- error messages,
- and timing patterns.

## 7.5 Update the docs with explicit certainty labels

When adding new information, do not only add the conclusion. Add the certainty basis too.

For example:

- “verified in release bundle,”
- “verified in source tree,”
- “observed in runtime test,”
- “still inferred.”

That keeps the documentation honest and maintainable.

---

## 8. Suggested priority list for future deep verification

If only a few topics can be investigated further, this is a strong order of priority.

### Priority 1 — `schemauploader` request/response contract

Why first:

- upload workflows often fail at integration boundaries,
- the cost of misunderstanding is high,
- and a clear contract would immediately improve production use.

### Priority 2 — `repeater` public authoring patterns

Why second:

- it exists,
- it is useful,
- but its public usage surface is still less proven than neighboring commands.

### Priority 3 — `dbsource` operational boundaries

Why third:

- teams can overuse client-side SQL if the limits are not understood,
- and the performance/shape expectations matter in real applications.

### Priority 4 — push and service worker deployment contract

Why fourth:

- feature existence is clear,
- but production deployment quality depends on details.

### Priority 5 — `cookie` command authoring contract

Why fifth:

- often solvable through plain browser APIs,
- but still useful to document fully if the declarative command is intended for regular use.

---

## 9. A practical “do and do not” summary

### Do

- trust the major architecture described in this documentation pack,
- use the verified command model as your working foundation,
- test partially verified areas with small focused examples,
- use bundle behavior as final runtime authority,
- and preserve your own project-level conventions when using edge features.

### Do not

- assume every internal runtime marker is a public stable API,
- assume every repository/source-tree detail maps perfectly to the shipped bundle,
- treat partially verified features as plug-and-play across all scenarios,
- or replace targeted testing with documentation alone when a feature sits at an integration boundary.

---

## 10. Final perspective

This chapter should not be read as “BasisCore is unknown.”

It should be read as:

- most of BasisCore Client v2.39.6 is now understandable enough for serious engineering work,
- several advanced areas are clearly present and usable,
- and a smaller set of features still deserves direct verification before being treated as fully closed contracts.

That is normal for reverse-engineered platform documentation.

The correct engineering response is not hesitation. It is calibrated confidence.

Use the verified parts confidently.
Use the partially verified parts carefully.
And when your project depends on an edge contract, prove it once and document it well.

---

## 11. Checklist for maintainers

Use this list when updating future versions of the docs.

- [ ] Re-check `schemauploader` request/response behavior against the exact release bundle.
- [ ] Re-check the full public authoring surface of `repeater`.
- [ ] Re-check the `cookie` command syntax and practical examples.
- [ ] Re-check `dbsource` behavior under larger client-side datasets.
- [ ] Re-check `chunkbased`, `websocket`, and `push` protocol details with live tests.
- [ ] Re-check service worker registration and deployment assumptions.
- [ ] Re-check `component.*` repository-loading conventions.
- [ ] Re-check lifecycle hook ordering in nested real-world pages.
- [ ] Re-check any mismatch between the uploaded source tree and the exact shipped bundle.
- [ ] Update certainty labels when new runtime evidence is collected.

---

*This chapter intentionally documents the current verification boundary of the documentation set. It is not a warning against using BasisCore. It is a guide for using it responsibly and extending the docs without overstating certainty.*
