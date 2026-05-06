# §22 — Component Classes

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §22 Component Classes (minified → role)](./BasisCore-Complete-Reference-v2.39.6.md#22-component-classes-minified--role)

This chapter explains **which classes matter in BasisCore Client, how the runtime class hierarchy is organized, how command tokens map to concrete implementations, which classes are exported publicly, which ones are internal but still useful to understand, and how JavaScript developers should reason about these classes when debugging, extending, or reverse-engineering BasisCore behavior**.

A very common mistake when studying BasisCore is to think of it only as a set of markup commands.
That is a useful authoring view, but it is not the full runtime picture.
Inside the client library, every command, every `bc-*` HTML binding, every rendered subtree, every local scope, every source connection, and every custom `component.*` extension is represented by one or more classes.

So a good mental model is:

> **BasisCore markup is the declarative surface. Component classes are the executable runtime behind that surface.**

This chapter connects closely to:

- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`02-06-schema.md`](./02-06-schema.md)
- [`02-21-component.md`](./02-21-component.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`11-component-priority.md`](./11-component-priority.md)
- [`12-chart-component.md`](./12-chart-component.md)
- [`13-schema-component.md`](./13-schema-component.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`18-ioc-container.md`](./18-ioc-container.md)
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)
- [`23-gaps-unverified.md`](./23-gaps-unverified.md)

---

## Why this chapter matters

If you only write BasisCore pages, you can usually ignore most class names.
But once you do any of the following, class awareness becomes valuable:

- inspect the uploaded TypeScript source,
- debug a broken command pipeline,
- compare the docs with the minified bundle,
- build a custom `component.*` module,
- reason about priority and lifecycle,
- trace how a `<basis core="...">` element becomes real DOM output,
- or understand how `schema` expands into many specialized sub-controls.

In practice, class knowledge helps answer questions like these:

- “Which class actually handles `view`?”
- “Why do `print`, `list`, `tree`, and `view` feel related?”
- “What is the real difference between `CommandComponent`, `SourceComponent`, and `SourceBaseComponent`?”
- “Why do HTML elements with `bc-triggers` behave differently from `<basis core="api">`?”
- “Where does `component.bc.timepicker` fit in the class model?”
- “Which class is safe to think of as public, and which one is just an implementation detail?”

That is why this chapter is not just a name list.
It is a runtime map.

---

## The implementation evidence used for this chapter

The most relevant uploaded files for this chapter are:

```text
src/index.ts
src/tsyringe.config.ts
src/ComponentCollection.ts
src/component/Component.ts
src/component/ElementBaseComponent.ts
src/component/CommandComponent.ts
src/component/SourceBaseComponent.ts
src/component/renderable/base/RenderableComponent.ts
src/component/html-element/HTMLComponent.ts
src/component/source/SourceComponent.ts
src/component/source/MemberBaseSourceComponent.ts
src/component/user-define-component/UserDefineComponent.ts
src/component/user-define-component/component/ExposerComponent.ts
src/component/renderable/schema/part-control/QuestionPartFactory.ts
```

These files are more useful than the reverse-engineered minified summary alone because they give us:

- real class names,
- real inheritance relationships,
- real registration tokens,
- and real runtime responsibilities.

### Important note about version labels

The documentation set targets **v2.39.6**, and the reverse-engineered master reference is also framed as v2.39.6.
However, the uploaded TypeScript source package prints **`version:2.39.7`** in `src/index.ts`.

That does **not** make the source unusable.
It simply means we should be precise:

- most architectural relationships clearly match the v2.39.6 reference,
- but where there is any possibility of drift, this chapter prefers the uploaded TypeScript source as the stronger implementation-level evidence,
- and avoids overstating details that are only weakly implied by the minified bundle summary.

---

# Part 1 — The big picture

## The class model in one sentence

A practical way to understand BasisCore classes is this:

> **The runtime starts from generic component infrastructure, adds element-aware behavior, then specializes into commands, sources, renderables, HTML bindings, and custom extensibility points.**

That sounds abstract, so let us turn it into a concrete shape.

## The main class layers

```text
Component
└── ElementBaseComponent
    └── CommandComponent
        ├── SourceComponent
        │   ├── APIComponent
        │   └── MemberBaseSourceComponent
        │       ├── DbSourceComponent
        │       └── InlineSourceComponent
        ├── SourceBaseComponent
        │   ├── RenderableComponent
        │   │   ├── PrintComponent
        │   │   ├── ListComponent
        │   │   ├── TreeComponent
        │   │   └── ViewComponent
        │   ├── ChartComponent
        │   ├── SchemaComponent
        │   ├── SchemaListComponent
        │   ├── SchemaUploader
        │   └── RepeaterComponent
        ├── CallComponent
        ├── GroupComponent
        ├── CallbackComponent
        ├── CookieComponent
        ├── HTMLComponent
        │   ├── HTMLInputComponent
        │   ├── HTMLSelectComponent
        │   ├── HTMLFormComponent
        │   └── HTMLIUnknownComponent
        └── ComponentContainer
            └── UserDefineComponent
```

That tree is not every class in the codebase.
It is the most important runtime path for authors and advanced JS developers.

---

# Part 2 — The most important base classes

## `Component<TNode>` — the fundamental runtime unit

`src/component/Component.ts` is the true base layer.
This class gives the runtime its common execution behavior:

- `node`
- `context`
- `priority`
- trigger registration through `addTrigger(...)`
- `processAsync()`
- lifecycle dispatch to `renderAsync(...)`
- busy/disposed state management

This tells us something important:

> **At the lowest common level, a BasisCore runtime unit is “something bound to a node that can react to sources and render itself.”**

That definition is broader than a command.
It also includes text token processors and attribute token processors.

### Why developers should care

If you are tracing “why did this thing rerender?”, `Component` is where the fundamental trigger model starts.
It is also why `GetComponentList()` returns more than just user-visible command objects.

---

## `ElementBaseComponent<TElement>` — adds attribute-driven lifecycle behavior

`ElementBaseComponent` is where the runtime becomes much more recognizably “BasisCore-like.”
It adds support for:

- `if`
- `ignoreNullSource`
- `OnProcessing`
- `OnProcessed`
- `OnRendering`
- `OnRendered`
- `triggers`
- `events`
- attribute token resolution helpers

This class is extremely important because many high-level command behaviors are actually inherited from here.

For example, when you write a command with:

```html
<basis core="print" datamembername="products.list" if="[##cms.query.enabled##]"></basis>
```

it is `ElementBaseComponent` that gives that command its `if`-driven gate, not `PrintComponent` specifically.

### Why developers should care

If you ever think a feature is “a property of one command,” it is worth checking whether it is actually inherited from `ElementBaseComponent`.
Many lifecycle behaviors are shared much more widely than they first appear.

---

## `CommandComponent` — the base for real command instances

`CommandComponent` introduces the command identity itself:

- it reads `core`,
- it creates a `RangeObject` around the node,
- it stores the initial content,
- and it exposes `setContent(...)` to replace or append generated DOM.

This is the class that turns a plain element into something the runtime can treat as a **command host**.

A helpful mental model is:

> **`CommandComponent` is the first layer where BasisCore stops being generic “node processing” and becomes a command runtime.**

---

## `SourceBaseComponent` — for commands that consume an existing source

`SourceBaseComponent` is used by commands that read from a source named by `dataMemberName` and react when that source changes.
Its key responsibilities include:

- reading `dataMemberName`,
- registering that source as a trigger,
- fetching the source from the current context,
- running optional `OnProcessing` logic,
- and calling `renderSourceAsync(source)`.

This class is the backbone for commands such as:

- `print`
- `list`
- `view`
- `tree`
- `chart`
- `schema`
- `schemalist`
- `schemauploader`
- `repeater`

That tells us something very useful:

> **Although these commands look very different on the surface, they share the same basic pattern: watch one source id and transform that source into behavior or DOM output.**

---

## `SourceComponent` — for commands that produce sources

`SourceComponent` is the opposite side of the data flow.
It extends `CommandComponent`, sets `priority` to `normal`, and acts as the base for source-producing commands.

The clearest examples are:

- `APIComponent`
- `MemberBaseSourceComponent` and its descendants (`DbSourceComponent`, `InlineSourceComponent`)

This is an important design distinction:

- **`SourceBaseComponent` consumes sources**
- **`SourceComponent` creates or loads sources**

That difference becomes very useful when debugging startup order and priority.
See also [`11-component-priority.md`](./11-component-priority.md).

---

## `RenderableComponent<TRenderResult>` — for face/layout-driven DOM rendering

`RenderableComponent` is the common rendering engine for the classical face-based commands.
It adds the logic for:

- reading `<face>` templates,
- producing render result objects,
- applying `<layout>` and `<else-layout>`,
- replacing `@child` in layout templates,
- and optionally re-processing the generated output as fresh BasisCore content.

This class is what gives the family resemblance between:

- `PrintComponent`
- `ListComponent`
- `TreeComponent`
- `ViewComponent`

It is one of the most useful classes to understand because it explains why those commands feel like variations of one rendering system rather than unrelated features.

---

## `HTMLComponent<TElement>` — for `bc-*` behavior on ordinary HTML elements

`HTMLComponent` powers the runtime behavior of ordinary HTML elements such as:

- `<input>`
- `<select>`
- `<form>`
- other HTML elements routed to `unknown-html`

Its design is notably different from renderable/source commands:

- `priority` is `none`,
- it listens to event names from `bc-triggers`,
- it gathers source ids and values from `bc-name`, `bc-value`, `bc-off-value`, and related attributes,
- and it pushes new values into the context with `context.setSource(...)`.

This is why author-facing `bc-*` usage should be thought of as **runtime HTML bindings**, not just decorative attributes.

---

## `UserDefineComponent` and `ExposerComponent` — custom extension runtime

`UserDefineComponent` is the main runtime class behind `core="component.*"` commands.
It does several important things:

- resolves the library or manager behind the requested component,
- constructs the manager,
- delegates `initializeAsync()` and `runAsync()` to that manager,
- allows nested processing through `processNodesAsync(...)`,
- and disposes nested collections when the component is torn down.

`ExposerComponent` is a smaller helper that supports the `Component` and `Method` attribute pattern described in [`16-group-callback-exposer.md`](./16-group-callback-exposer.md).

Together, these classes form the key custom extensibility bridge of the client runtime.

---

# Part 3 — The classes exported from `src/index.ts`

The upload exposes a number of classes and types publicly from `src/index.ts`.
These are the most important names a JavaScript developer can actually treat as public or semi-public reference points.

## Publicly exported runtime classes and objects

| Export | What it represents | Why it matters |
|---|---|---|
| `$bc` | the global wrapper factory instance | entry point for runtime control and utilities |
| `BasisCore` | the main core runtime class | useful for understanding the central engine |
| `BCWrapperFactory` | creates/manages wrapper instances | important for bootstrapping and multi-instance behavior |
| `APIComponent` | `api` command class | network/data loading command |
| `CallbackComponent` | `callback` command class | JS bridge command |
| `CallComponent` | `call` command class | fragment/page inclusion command |
| `ChartComponent` | `chart` command class | chart rendering runtime |
| `CookieComponent` | `cookie` command class | cookie-backed source command |
| `DbSourceComponent` | `dbsource` command class | query/data source command |
| `GroupComponent` | `group` command class | scoped context boundary |
| `HTMLFormComponent` | HTML form binding runtime | author-facing `form` behavior |
| `HTMLInputComponent` | HTML input binding runtime | author-facing `input` behavior |
| `HTMLIUnknownComponent` | fallback HTML binding runtime | unknown HTML command binding path |
| `HTMLSelectComponent` | HTML select binding runtime | author-facing `select` behavior |
| `ListComponent` | `list` command class | face-based renderable command |
| `PrintComponent` | `print` command class | face-based renderable command |
| `RepeaterComponent` | `repeater` command class | source-driven repetition command |
| `SchemaComponent` | `schema` command class | form-builder subsystem root |
| `TreeComponent` | `tree` command class | recursive hierarchical renderer |
| `UserDefineComponent` | `component.*` runtime | extensibility entry point |
| `ViewComponent` | `view` command class | grouped/leveled renderable command |
| `LocalContext` | local context implementation | useful for scope reasoning |
| `LocalDataBase` | local storage/data helper | useful in client-side data scenarios |
| `EventManager` | event helper/runtime utility | internal but visible runtime primitive |
| `HostOptions` | host-level configuration object | important for bootstrapping |
| `MergeType` | merge enum | source merge semantics |
| `IDependencyContainer` | container interface | useful when studying IoC structure |
| `IQuestionSchema`, `IUserActionResult` | schema-related contracts | useful when building around `schema` |
| `exposer` | exported alias for `ExposerComponent` | custom component/global exposure helper |

### Practical takeaway

If a class is exported from `src/index.ts`, it is usually safer to treat it as a documentation-worthy class than a purely private helper.
That does **not** mean every exported class is intended as a stable customization API.
But it does mean the project itself considers the name important enough to surface.

---

# Part 4 — Command token to class mapping

The cleanest way to understand the command-class relationship is through `src/tsyringe.config.ts`.
This file shows how IoC tokens map to concrete classes.

## Verified command registrations

| Core token | Class |
|---|---|
| `print` | `PrintComponent` |
| `tree` | `TreeComponent` |
| `view` | `ViewComponent` |
| `list` | `ListComponent` |
| `chart` | `ChartComponent` |
| `schema` | `SchemaComponent` |
| `schemalist` | `SchemaListComponent` |
| `schemauploader` | `SchemaUploader` |
| `cookie` | `CookieComponent` |
| `call` | `CallComponent` |
| `group` | `GroupComponent` |
| `repeater` | `RepeaterComponent` |
| `callback` | `CallbackComponent` |
| `dbsource` | `DbSourceComponent` |
| `inlinesource` | `InlineSourceComponent` |
| `input` | `HTMLInputComponent` |
| `select` | `HTMLSelectComponent` |
| `form` | `HTMLFormComponent` |
| `unknown-html` | `HTMLIUnknownComponent` |
| `api` | `APIComponent` |
| `component` | `UserDefineComponent` |

### What this means in practice

When `ComponentCollection` finds a `<basis core="print">` element, it does not hardcode `new PrintComponent(...)` directly.
Instead, it resolves the token from the current child container.

That is one reason the runtime is flexible:

- command parsing,
- dependency injection,
- and scoping

all work together through the container.

See [`18-ioc-container.md`](./18-ioc-container.md) for the deeper container explanation.

---

# Part 5 — The most important command-class families

## 1. The renderable family

These classes are most relevant when your output is based on `<face>` and optional layout templates.

| Class | Primary role |
|---|---|
| `PrintComponent` | renders repeated rows with face templates |
| `ListComponent` | list-oriented face rendering |
| `ViewComponent` | grouped/leveled rendering |
| `TreeComponent` | hierarchical recursive rendering |
| `RenderableComponent` | shared face/layout rendering engine |
| `Face`, `FaceCollection`, `RawFace`, `RawFaceCollection` | parsed face/template structures |
| `FaceRenderResult`, `TreeFaceRenderResult` | render result objects |
| `FaceRenderResultRepository` | render result reuse/tracking |
| `RenderParam` | rendering context object |

### Why this family matters

This family explains why the classic display commands feel related.
Even when command behavior differs, the template-processing model is shared.

---

## 2. The source-producing family

These classes are most relevant when a command loads or constructs a source.

| Class | Primary role |
|---|---|
| `APIComponent` | HTTP/REST source loading |
| `DbSourceComponent` | dbsource data assembly |
| `InlineSourceComponent` | in-memory source creation from `<member>` definitions |
| `SourceComponent` | common base for source-producing commands |
| `MemberBaseSourceComponent` | base for member-driven source commands |
| `DbSourceMember` | dbsource member abstraction |
| `JoinMember` | join-format inline member |
| `SqlMember` | sql-format inline member |
| `SourceUtil` | helper logic for source handling |

### Why this family matters

This family is the best place to look when the question is:

- “Why was this source created?”
- “Why did it publish these rows?”
- “Why is my command waiting for data?”

---

## 3. The HTML binding family

These classes are most relevant when plain HTML elements become reactive through `bc-*` attributes.

| Class | Primary role |
|---|---|
| `HTMLInputComponent` | `<input>` binding runtime |
| `HTMLSelectComponent` | `<select>` binding runtime |
| `HTMLFormComponent` | `<form>` serialization runtime |
| `HTMLIUnknownComponent` | fallback binding for other HTML tags |
| `HTMLComponent` | shared event-to-source binding logic |

### Why this family matters

This family is the reason BasisCore can treat ordinary HTML markup as runtime-aware, source-publishing UI elements.

---

## 4. The collection/scope family

These classes are most relevant when the runtime changes scope boundaries or creates nested execution islands.

| Class | Primary role |
|---|---|
| `CallComponent` | loads remote/local content then processes it as BasisCore |
| `GroupComponent` | creates a scoped child context/container |
| `RepeaterComponent` | repeats child processing per source row |
| `ComponentCollection` | extracts, initializes, orders, and runs components |

### Why this family matters

This family explains how BasisCore is able to create nested runtime regions instead of treating the page as one flat execution pass.

---

## 5. The schema family

The `schema` subsystem has by far the richest internal class structure in the uploaded source.

### Top-level schema classes

| Class | Primary role |
|---|---|
| `SchemaComponent` | main schema runtime |
| `SchemaListComponent` | list-style schema renderer |
| `SchemaUploader` | schema-aware upload pipeline |
| `Question`, `QuestionContainer` | question-level rendering model |
| `QuestionPartFactory` | dispatches `viewType` to the correct control class |
| `QuestionCellManager`, `QuestionGridManager` | layout helpers |
| `Section`, `SectionDefault`, `SectionTemplate2` | section rendering helpers |

### Important editable/view controls visible in `QuestionPartFactory`

| View type / purpose | Class examples |
|---|---|
| text-like | `TextType`, `PasswordType`, `ColorType`, `TimeType`, `TextAriaType` |
| select-like | `SelectType`, `CheckListType`, `RadioListTypeDefault`, `RadioListTypeTemplate2` |
| readonly variants | `ReadOnlyText`, `ReadOnlyTextAriaType`, `ReadOnlySelectType`, `ReadonlyCheckListType`, `ReadonlyRadioType`, `ReadonlyColorType`, `ReadOnlyTime`, `ReadOnlyDate` |
| autocomplete/reference | `AutoCompleteMultiType`, `AutoCompleteSingleType`, `AutoCompleteSimpleType`, `ReferenceMultiType`, `ReferenceSingleType`, `ReferenceSimpleType` |
| lookup/html/upload | `Lookup`, `HTMLFieldType`, `UploadType`, `BlobType`, `ReadOnlyUploadType` |
| dynamic/fallback | `ComponentContainer`, `UnknownType` |

### Why this family matters

Understanding the schema family is useful because `schema` is not one class doing everything by itself.
It is a root coordinator that delegates to many specialized control classes.

So if a schema page behaves strangely, the correct question is often not:

> “What is wrong with `SchemaComponent`?”

but rather:

> “Which sub-control class did `QuestionPartFactory` actually select for this part?”

For a deeper conceptual explanation, see [`13-schema-component.md`](./13-schema-component.md).

---

## 6. The custom component family

| Class | Primary role |
|---|---|
| `UserDefineComponent` | runtime host for `component.*` |
| `ComponentContainer` | shared custom-component container behavior |
| `ExposerComponent` | global exposure and callback bridge |

### Why this family matters

This family is the extension point for developers who want to integrate custom JavaScript behavior into the BasisCore command system instead of staying entirely inside built-in commands.

---

# Part 6 — Important non-command classes developers should know

## `BasisCore`

`BasisCore` is the core runtime object behind wrapper operations.
It delegates command discovery and execution through `ComponentCollection` and exposes:

- `GetCommandListByCore(...)`
- `GetCommandList()`
- `GetComponentList()`

This is an important class when you are thinking about the runtime as a system rather than only as markup.

---

## `ComponentCollection`

`ComponentCollection` is one of the most important orchestration classes in the whole client library.
It is responsible for:

- scanning nodes,
- extracting text components,
- extracting attribute components,
- extracting BasisCore command components,
- creating child containers for each command,
- initializing components,
- and running them in priority order.

If `BasisCore` is the runtime engine, `ComponentCollection` is one of its most important execution coordinators.

---

## `LocalContext`, `BasisCoreRootContext`, `LocalRootContext`

These classes matter because component behavior always depends on a context.
The context controls:

- source lookup,
- source publication,
- options resolution,
- connection management,
- and scoping boundaries.

So even if you never instantiate these classes yourself, they matter for understanding why two identical-looking commands can behave differently inside different scopes.

---

## Connection option classes

The uploaded source also includes important connection-related classes such as:

- `ConnectionOptionsManager`
- `WebConnectionOptions`
- `RESTConnectionOptions`
- `ChunkBasedConnectionOptions`
- `WebSocketConnectionOptions`
- `PushConnectionOptions`
- `LocalStorageConnectionOptions`

These are not command classes, but they are highly relevant because many commands depend on them indirectly through the context.

See also [`06-host-configuration.md`](./06-host-configuration.md), [`14-call-command.md`](./14-call-command.md), and [`15-api-command.md`](./15-api-command.md).

---

## Token classes

The token system is another group of classes worth knowing at least conceptually:

- `ArrayToken`
- `ObjectToken`
- `ValueToken`
- `StringArray`, `StringObject`, `StringValue`
- `IntegerArray`, `IntegerObject`, `IntegerValue`
- `BooleanArray`, `BooleanObject`, `BooleanValue`
- `ObjectArray`, `ObjectObject`, `ObjectValue`
- `TokenUtil`
- `CodeBlockToken`

These classes implement the binding system described in [`03-binding-syntax.md`](./03-binding-syntax.md).
They are usually not classes you manipulate directly, but they are central to how attributes and templates resolve runtime values.

---

# Part 7 — The minified-name question

## What the original stub tried to do

The original stub for this chapter mixed together:

- named classes from the codebase,
- base classes,
- and some guessed mappings from minified symbols.

That was a reasonable starting point for reverse engineering, but now that we have the uploaded TypeScript source, we can be more precise.

## The safest rule

For real documentation, use this rule:

> **Prefer named TypeScript classes over guessed minified identifiers whenever the TypeScript source is available.**

That means names like these are strong documentation anchors:

- `ChartComponent`
- `SchemaComponent`
- `CallbackComponent`
- `UserDefineComponent`
- `ComponentCollection`

while guessed minified labels should be treated as secondary reverse-engineering notes, not primary teaching material.

## Where minified-name mapping is still useful

Minified-name mapping is still useful when:

- comparing the bundle with the source,
- tracing reverse-engineered notes back to runtime code,
- or validating whether a bundled symbol likely corresponds to a known TypeScript class.

But for ordinary developers, the named source classes are far more useful.

---

# Part 8 — Practical debugging and exploration

## How to inspect command instances at runtime

The public wrapper API gives you a simple way to inspect the current runtime collection.

```javascript
// All command instances currently detected in the page or fragment
$bc.GetCommandList();

// Only commands for one core token
$bc.GetCommandListByCore('print');
$bc.GetCommandListByCore('schema');
$bc.GetCommandListByCore('api');

// All runtime components, including text/attribute processors
$bc.GetComponentList();
```

### What to expect

- `GetCommandList()` returns command instances derived from `CommandComponent`.
- `GetComponentList()` is broader and can include non-command components.
- if you render nested content, custom components, or `call`-loaded fragments, the resulting runtime graph may be larger than expected.

---

## How to reason about a class when debugging

A good debugging workflow is:

1. identify the author-facing feature,
2. map it to the command token or HTML behavior,
3. map that token to the concrete class,
4. then move one level up to the nearest useful base class.

### Example 1 — `print`

- feature: `print`
- concrete class: `PrintComponent`
- relevant base class: `RenderableComponent`
- deeper shared logic: `SourceBaseComponent`, `ElementBaseComponent`

### Example 2 — `api`

- feature: `api`
- concrete class: `APIComponent`
- relevant base class: `SourceComponent`
- deeper shared logic: `CommandComponent`, `ElementBaseComponent`

### Example 3 — `bc-triggers` on an `<input>`

- feature: runtime HTML input binding
- concrete class: `HTMLInputComponent`
- relevant base class: `HTMLComponent`
- deeper shared logic: `ElementBaseComponent`

### Example 4 — `component.mywidget`

- feature: custom component
- concrete class: `UserDefineComponent`
- supporting helper: `ExposerComponent`
- related docs: [`02-21-component.md`](./02-21-component.md)

This approach is usually much faster than reading source files in a flat order.

---

# Part 9 — What developers should remember

## The most important takeaways

### 1. Not all BasisCore runtime classes are commands

Some classes are commands.
Some are infrastructure.
Some are token processors.
Some are context/connection helpers.
So do not treat “class” and “command” as synonyms.

### 2. Base classes matter more than many leaf classes

For understanding behavior, these classes are disproportionately important:

- `Component`
- `ElementBaseComponent`
- `CommandComponent`
- `SourceBaseComponent`
- `SourceComponent`
- `RenderableComponent`
- `HTMLComponent`
- `ComponentCollection`

If you understand these, most command behavior becomes much easier to predict.

### 3. The schema subsystem is a whole class ecosystem

`SchemaComponent` is only the root.
Most real schema behavior is delegated into many specialized classes selected by `QuestionPartFactory`.

### 4. The uploaded TypeScript source is stronger than guessed minified labels

Use the named source classes as the main reference.
Treat minified mappings as supplementary reverse-engineering aids.

### 5. Class knowledge is mainly a debugging and extension tool

Most page authors do not need to memorize class names.
But advanced JS developers absolutely benefit from understanding which class family they are dealing with.

---

# Closing perspective

A page written in BasisCore can look highly declarative:

- commands in markup,
- data bindings in attributes,
- templates in `<face>`,
- events flowing through sources.

But underneath that declarative surface is a runtime built from a fairly disciplined class model.
That model is one of the reasons BasisCore can support:

- source-driven rendering,
- scoped execution,
- HTML-level bindings,
- dynamic custom components,
- and complex subsystems like `schema`.

So the main point of this chapter is not to turn BasisCore into a class-memorization exercise.
It is to give you a reliable map.

When something in BasisCore feels mysterious, the fastest way forward is often to ask:

> **Which class family is responsible for this behavior?**

Once you answer that, the rest of the system becomes much easier to navigate.
