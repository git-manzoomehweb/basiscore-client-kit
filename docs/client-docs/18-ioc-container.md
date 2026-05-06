# §18 — IoC Container

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §18 IoC Container](./BasisCore-Complete-Reference-v2.39.6.md#18-ioc-container)

This chapter explains **how BasisCore Client v2.39.6 uses an inversion-of-control container internally, which tokens are registered by default, how child containers define scope boundaries, what parts of the container surface are clearly verified in the uploaded TypeScript source, and how JavaScript developers should think about the container when building advanced custom components or debugging runtime behavior**.

For most day-to-day BasisCore authoring, you do **not** need to work with the container directly.
You can build a great deal with:

- `<basis core="...">` commands,
- `bc-*` attributes,
- host configuration,
- sources,
- and JavaScript callbacks.

However, once you start asking questions like these:

- “How does BasisCore know which class implements `print` or `schema`?”
- “Why does a `group` create a local execution boundary?”
- “How are `element`, `context`, and `dc` injected into a component?”
- “What exactly is a child scope in BasisCore?”
- “How does a custom `component.*` implementation get access to runtime helpers?”

then the container becomes important.

A good mental model is:

> **The container is the runtime wiring layer of BasisCore.**
> It is how BasisCore decides *which class to build*, *which dependencies to inject*, and *which scope a component runs inside*.

This chapter connects closely to:

- [`01-library-entry-point.md`](./01-library-entry-point.md)
- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`02-14-group.md`](./02-14-group.md)
- [`02-15-repeater.md`](./02-15-repeater.md)
- [`02-21-component.md`](./02-21-component.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`11-component-priority.md`](./11-component-priority.md)
- [`13-schema-component.md`](./13-schema-component.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`22-component-classes.md`](./22-component-classes.md)

---

## Why this chapter matters

In many frameworks, dependency injection is mostly a backend concern.
In BasisCore Client, the container matters on the client side because the framework is highly component-driven.
Every command, every HTML-backed runtime component, and every nested local scope is assembled through container resolution.

That means the container influences:

- command dispatch,
- local-vs-root scope behavior,
- custom component extensibility,
- runtime isolation,
- and debugging strategy.

If you understand the container, you understand **why BasisCore is able to treat markup as executable runtime structure** instead of just static HTML.

---

## Verified implementation sources in the uploaded project

The most relevant uploaded files for this chapter are:

```text
src/tsyringe.config.ts
src/IDependencyContainer.ts
src/BasisCore.ts
src/wrapper/BCWrapper.ts
src/ComponentCollection.ts
src/context/BasisCoreRootContext.ts
src/context/LocalRootContext.ts
src/component/collection/GroupComponent.ts
src/component/collection/RepeaterComponent.ts
src/component/user-define-component/ComponentContainer.ts
src/component/user-define-component/UserDefineComponent.ts
```

Together, these files show:

1. **which tokens are globally registered**,
2. **how the first runtime container is created**,
3. **how child containers are created for commands and scopes**,
4. **which registrations are per-container rather than global**,
5. **and which parts of the API are stable enough to document as verified**.

This chapter prefers those uploaded TypeScript files as the primary implementation evidence.
Where the reverse-engineered bundle summary suggests a broader surface, that distinction is called out explicitly.

---

## The underlying library: tsyringe

The uploaded source shows that BasisCore uses **tsyringe** under the hood:

```ts
import { container } from "tsyringe";
```

and many classes are decorated with:

```ts
@injectable()
```

or receive dependencies through:

```ts
@inject("token")
```

So the BasisCore container model is not a fully custom DI framework.
It is a **BasisCore-specific registration and scoping design built on top of tsyringe**.

That distinction matters.
It means:

- the container behavior is familiar if you already know DI systems,
- but the **meaning of the tokens** is entirely BasisCore-specific,
- and the most important part for BasisCore developers is not tsyringe theory,
- it is understanding **which runtime objects BasisCore registers into each scope**.

---

## The two layers of the container model

A practical way to understand the container is to think in two layers.

### Layer 1 — global registrations

At startup, BasisCore registers the major command and infrastructure tokens in `src/tsyringe.config.ts`.
These registrations define the runtime vocabulary of the framework.

Examples include:

- `IBasisCore`
- `ILogger`
- `IContextRepository`
- `ILocalContext`
- `print`
- `view`
- `list`
- `tree`
- `chart`
- `schema`
- `api`
- `group`
- `component`

These are the registrations that let BasisCore say:

> “When I see `<basis core="print">`, resolve the `PrintComponent`.”

### Layer 2 — per-scope registrations

At runtime, BasisCore creates child containers and registers **scope-specific values** such as:

- `IHostOptions`
- `root.nodes`
- `dc`
- `context`
- `root.context`
- `element`
- `parent.dc`
- `parent.context`

These are not just abstract DI concepts.
They define the **actual execution environment** of a command.

A command does not only need its class.
It also needs to know:

- which element it belongs to,
- which context it should read from,
- which container is the current scope,
- and sometimes which parent scope it belongs to.

So the container does two jobs at once:

1. **maps tokens to implementations**,
2. **injects scope-specific runtime state**.

---

# Part 1 — The verified public-ish container surface

## What the uploaded source explicitly exposes

The uploaded `src/IDependencyContainer.ts` file provides the clearest verified interface surface.
It declares these methods:

```ts
register(...)
registerSingleton(...)
registerType(...)
registerInstance(...)
resolve(...)
resolveAll(...)
isRegistered(...)
reset()
clearInstances()
createChildContainer()
```

That is the most reliable starting point for this chapter.

### What this means in practice

For BasisCore developers, the practically important methods are:

| Method | Why it matters in BasisCore |
|---|---|
| `register(...)` | The main way BasisCore maps tokens to values, classes, or other tokens |
| `registerInstance(...)` | Useful for putting concrete runtime objects into scope |
| `resolve(...)` | Used constantly to build commands, contexts, and helpers |
| `createChildContainer()` | The key mechanism behind local scoping |
| `clearInstances()` | Used when a scoped container is being torn down |

The methods `registerSingleton`, `registerType`, and `resolveAll` belong to the declared surface too, but they are much less visible in the uploaded BasisCore client runtime than plain `register(...)`, `resolve(...)`, and `createChildContainer()`.

---

## A note about the reverse-engineered master reference

The master reference lists additional container methods such as:

```ts
resolveRegistration(registration)
construct(type, args)
```

Those may exist in the compiled container implementation inherited from tsyringe or bundle internals.
However, they do **not** appear in the uploaded `IDependencyContainer.ts` interface.

For documentation quality, the safest rule is:

> **Treat `register`, `resolve`, `createChildContainer`, and the other methods declared in `IDependencyContainer.ts` as the verified, source-backed surface.**
> Treat broader bundle-only methods as internal or non-primary unless you verify them directly in the uploaded source.

That distinction is especially important in a production-grade guide.
It is better to be slightly conservative than to encourage developers to rely on unstable internals.

---

# Part 2 — Global registrations in `tsyringe.config.ts`

## The registration file is the runtime command map

The file `src/tsyringe.config.ts` is one of the most revealing files in the whole project.
It shows how the framework’s conceptual command vocabulary is mapped into concrete classes.

A simplified version of the important registrations looks like this:

```ts
container.register("IBasisCore", { useToken: BasisCore });
container.register("ILogger", { useToken: ConsoleLogger });
container.register("IContextRepository", { useToken: Repository });
container.register("ILocalContext", { useToken: LocalContext });

container.register("print", { useToken: PrintComponent });
container.register("tree", { useToken: TreeComponent });
container.register("view", { useToken: ViewComponent });
container.register("list", { useToken: ListComponent });
container.register("chart", { useToken: ChartComponent });
container.register("schema", { useToken: SchemaComponent });
container.register("schemalist", { useToken: SchemaListComponent });
container.register("schemauploader", { useToken: SchemaUploader });

container.register("cookie", { useToken: CookieComponent });
container.register("call", { useToken: CallComponent });
container.register("group", { useToken: GroupComponent });
container.register("repeater", { useToken: RepeaterComponent });
container.register("callback", { useToken: CallbackComponent });
container.register("dbsource", { useToken: DbSourceComponent });
container.register("inlinesource", { useToken: InlineSourceComponent });

container.register("input", { useToken: HTMLInputComponent });
container.register("select", { useToken: HTMLSelectComponent });
container.register("form", { useToken: HTMLFormComponent });
container.register("unknown-html", { useToken: HTMLIUnknownComponent });

container.register("api", { useToken: APIComponent });
container.register("component", { useToken: UserDefineComponent });
```

This is the reason commands can be resolved dynamically from markup.

When BasisCore encounters a node and determines that the token should be `print`, `schema`, or `group`, it does not need a giant `switch` statement in every place.
It can simply ask the container to resolve the corresponding class.

---

## Important default infrastructure tokens

These registrations are especially important because they are **framework infrastructure**, not just UI commands.

### `IBasisCore`

```ts
container.register("IBasisCore", { useToken: BasisCore });
```

This defines the main runtime entry object.
When the wrapper bootstraps a new instance, it eventually resolves `IBasisCore`.

### `ILogger`

```ts
container.register("ILogger", { useToken: ConsoleLogger });
```

This is why logging is injectable across contexts and repositories.
It also explains why repository-level operations can call the logger without manually constructing it.

### `IContextRepository`

```ts
container.register("IContextRepository", { useToken: Repository });
```

The repository is the storage-and-eventing layer behind sources.
By resolving it through DI, BasisCore can hand contexts a consistent source repository without manually wiring each class.

### `ILocalContext`

```ts
container.register("ILocalContext", { useToken: LocalContext });
```

This token indicates that local context construction is a first-class concept in the architecture.
Even where the code resolves `LocalRootContext` directly instead of the string token, the DI model is clearly designed around local scope creation.

---

## Interesting source-level observations

A few small but useful observations from the registration file:

### 1. `list` is registered twice

The uploaded `tsyringe.config.ts` contains:

```ts
container.register("list", { useToken: ListComponent });
container.register("list", { useToken: ListComponent });
```

That appears redundant in the uploaded source.
It does not change the conceptual model, but it is worth noting as an implementation detail rather than silently cleaning it up in the documentation.

### 2. HTML-backed runtime components are registered like core commands

These lines are important:

```ts
container.register("input", { useToken: HTMLInputComponent });
container.register("select", { useToken: HTMLSelectComponent });
container.register("form", { useToken: HTMLFormComponent });
container.register("unknown-html", { useToken: HTMLIUnknownComponent });
```

They show that the framework treats certain plain HTML elements as **container-resolved components** too.
This helps explain why the system can support `bc-triggers` on plain HTML elements instead of only on `<basis>` tags.

### 3. `component` is the entry token for custom component loading

```ts
container.register("component", { useToken: UserDefineComponent });
```

This is the bridge between the generic token system and the prefix-based `component.*` architecture described in [`02-21-component.md`](./02-21-component.md).

---

# Part 3 — How the first runtime container is created

## Bootstrap starts from `BCWrapper.run()`

The uploaded `src/wrapper/BCWrapper.ts` shows that BasisCore does not instantiate everything directly from the global root container.
Instead, the wrapper creates a **child container for each BasisCore runtime instance**.

The important logic is:

```ts
const childContainer = container.createChildContainer();
childContainer.register("IHostOptions", {
  useValue: this.hostSetting ?? {},
});
childContainer.register("root.nodes", {
  useValue: this.elementList,
});
childContainer.register("dc", { useValue: childContainer });
this._basiscore = childContainer.resolve<IBasisCore>("IBasisCore");
```

This tells us several important things.

### 1. Each `$bc.new().run()` instance gets its own runtime container

That means multiple BasisCore instances can coexist without sharing every scope-local registration directly.

### 2. `IHostOptions` is supplied **per runtime instance**

This is why:

- `host` defaults,
- wrapper overrides from `setOptions(...)`,
- and runtime-specific settings

can be isolated at the instance level.

### 3. `root.nodes` is part of the container state

The container is not only about class lookup.
It also carries the actual DOM entry nodes the runtime should process.

### 4. `dc` is self-registered

The child container registers itself under the token `dc`.
That convention appears repeatedly throughout the codebase.
It is one of the most important runtime conventions to understand.

---

## Why `dc` matters so much

The token `dc` effectively means:

> **the current dependency container for this scope**

This gives resolved components access to the current runtime container without relying on global state.

You see this pattern across many classes:

```ts
constructor(@inject("dc") container: DependencyContainer)
```

Once you notice that, a lot of the architecture becomes easier to read.
BasisCore does not inject a magical global runtime object into everything.
Instead, it injects the **current scope container**, and that container gives access to the rest of the scoped environment.

---

# Part 4 — How `BasisCore` itself uses the container

The uploaded `src/BasisCore.ts` provides another foundational clue:

```ts
constructor(
  context: BasisCoreRootContext,
  @inject("dc") container: DependencyContainer,
  @inject("root.nodes") nodes: Array<Node>
) {
  this.context = context;
  container.register("root.context", { useValue: context });
  container.register("context", { useToken: "root.context" });
  this.content = container.resolve(ComponentCollection);
  this.content.processNodesAsync(nodes);
}
```

This is extremely important.
It shows that the first resolved `BasisCore` object does **not** only receive things from the container.
It also **extends the container registrations** for the rest of the runtime.

Specifically, it adds:

- `root.context`
- `context`

Then it resolves `ComponentCollection` and starts processing the DOM.

That means the container grows in layers as the runtime becomes more specific.

A useful way to think about it is:

1. **wrapper scope** registers instance-level boot data,
2. **BasisCore scope** registers root context data,
3. **component scopes** register element-level and local-scope data.

---

## Why both `root.context` and `context` exist

This is a subtle but useful pattern.

```ts
container.register("root.context", { useValue: context });
container.register("context", { useToken: "root.context" });
```

That means:

- the root context is stored explicitly under `root.context`,
- and the generic token `context` points to the same thing at the root level.

Later, nested scopes can override `context` without losing the meaning of the root registration pattern.

This is an elegant DI design choice because it preserves both:

- a **stable root concept**,
- and a **generic current-scope concept**.

---

# Part 5 — How command components are resolved

## `ComponentCollection` is where markup becomes container resolution

The uploaded `src/ComponentCollection.ts` is the key bridge between DOM parsing and DI.

Once it finds a command-bearing node, it creates a child container for that element:

```ts
const childContainer = this.container.createChildContainer();
childContainer.register("element", { useValue: element });
childContainer.register("context", { useValue: this.context });
childContainer.register("dc", { useValue: childContainer });
childContainer.register("parent.dc", { useValue: this.container });
return childContainer.resolve<CommandComponent>(token);
```

This is one of the most important container patterns in the whole project.

### What this means

Every command gets a **fresh child container**.
That child container receives:

- `element` → the actual DOM element for the command,
- `context` → the context visible to that command,
- `dc` → the current child container,
- `parent.dc` → the container of the parent scope.

Then the command is resolved from its token.

So a command is not just “new PrintComponent(element, context)” hardcoded manually.
It is:

1. a scope-specific child container,
2. with scope-specific registrations,
3. resolving the correct command class by token.

That is the core DI pattern of BasisCore.

---

## This is why scope boundaries are so flexible

Because each command gets its own child container, BasisCore can:

- inject command-local data cleanly,
- create nested scopes without mutating global state,
- override context where necessary,
- preserve parent references,
- and let custom or advanced components resolve more services later.

This design is especially powerful in commands like:

- `group`,
- `repeater`,
- `schema`,
- and `component.*`.

These commands often need to create additional sub-collections or nested contexts.
The container architecture makes that possible without turning the runtime into a giant mutable singleton.

---

# Part 6 — Child containers and local scope

## `createChildContainer()` is the real scope primitive

If there is one container method that defines the architecture more than any other, it is:

```ts
createChildContainer()
```

This method is what allows BasisCore to create:

- a runtime instance scope,
- a command scope,
- a `group` scope,
- a repeated-item scope,
- and helper scopes inside advanced/custom components.

In other words:

> **Local scope in BasisCore is implemented through child containers plus local context registrations.**

---

## `group` as a container case study

The uploaded `GroupComponent.ts` shows this clearly:

```ts
this.currentDC = this.container.createChildContainer();
this.currentDC.register("parent.context", { useValue: this.context });
this.currentDC.register("dc", { useValue: this.currentDC });
this.currentDC.register("parent.dc", { useValue: this.container });
```

Then, depending on whether the `options` attribute exists, the component resolves a local context and registers:

```ts
this.currentDC.register("context", {
  useValue: this.oldLocalContext,
});
```

Finally it resolves `ComponentCollection` inside that scoped container.

This is the real runtime meaning of a `group` scope.
It is not just a logical idea.
It is a **child container + local context + nested collection**.

That is why the `group` command is such a strong example of how DI and context architecture intersect in BasisCore.

---

## `repeater` as a second case study

The uploaded `RepeaterComponent.ts` also uses child containers for each repeated item.
The exact row-level context logic belongs more to the repeater chapter, but architecturally the important point is:

- each repeated execution branch gets its own child container,
- `parent.context` and `parent.dc` are preserved,
- and a new local context can be injected for that repeated item.

This is why repeated UI blocks can behave like independent local islands instead of accidental clones fighting over the same runtime state.

---

# Part 7 — The most important runtime tokens

The easiest way to make the container architecture feel concrete is to understand the meaning of the main runtime tokens.

## `dc`

**Meaning:** the current dependency container.

Used everywhere a component needs access to the current scope container.
This is the token that lets nested logic create more scoped objects later.

## `parent.dc`

**Meaning:** the parent container.

Useful when a child scope wants to understand or reference the container hierarchy.
It is especially important in command and group scoping.

## `context`

**Meaning:** the current visible context for this scope.

At the root level, this points to `root.context`.
Inside nested scopes like `group`, this can be replaced with a local context.

## `root.context`

**Meaning:** the root BasisCore context.

This is registered by `BasisCore` after the root runtime context is constructed.

## `parent.context`

**Meaning:** the parent context for nested scopes.

This is especially important in local-scope components such as `group` and repeated-item processing.
It allows fallback and inheritance patterns.

## `element`

**Meaning:** the DOM element associated with a specific command/component.

This is one of the reasons DI is so useful here.
A command can receive its own element without relying on global DOM lookups.

## `root.nodes`

**Meaning:** the root DOM nodes selected for the runtime instance.

Registered by the wrapper before resolving `IBasisCore`.

## `IHostOptions`

**Meaning:** the effective host options for the current scope.

This token is especially powerful because nested scopes can replace it with merged or customized values.
That is how local host overrides become possible.

## `host_options`

The uploaded `BasisCoreRootContext.ts` registers:

```ts
container.register("host_options", { useValue: options });
```

This is a useful reminder that the codebase contains both interface-like tokens and plain string helper tokens.
It also means you should not assume every important token follows one naming convention.

---

# Part 8 — Registration styles used by BasisCore

## 1. `useToken`

This is the most common registration style in `tsyringe.config.ts`.

```ts
container.register("ILogger", { useToken: ConsoleLogger });
container.register("print", { useToken: PrintComponent });
```

This means one token is resolved through another constructible target.
It is a clean way to map:

- interface-style names to implementations,
- or command names to component classes.

For BasisCore architecture, this is the most important registration style because it turns command strings into runtime classes.

---

## 2. `useValue`

This style appears constantly in per-scope registrations.

Examples from the uploaded source include:

```ts
childContainer.register("IHostOptions", { useValue: this.hostSetting ?? {} });
childContainer.register("root.nodes", { useValue: this.elementList });
childContainer.register("dc", { useValue: childContainer });
childContainer.register("element", { useValue: element });
childContainer.register("context", { useValue: this.context });
```

This is how BasisCore injects **live runtime objects** into the current scope.

This registration style is perfect when the value is already known and should not be constructed by the container.

---

## 3. `registerInstance(...)`

The uploaded interface declares `registerInstance(...)`, even though the main BasisCore client source uses `register(..., { useValue })` much more visibly.

Conceptually, the meaning is similar:

```ts
container.registerInstance("MyService", myService);
```

For a BasisCore developer, the practical takeaway is:

- BasisCore prefers `useValue` registrations in its own source,
- but the container abstraction supports explicit instance registration too.

When documenting BasisCore usage, it is better to describe `registerInstance(...)` as part of the container capability surface rather than as a commonly used internal BasisCore pattern.

---

## 4. `registerSingleton(...)` and `registerType(...)`

These methods are part of the declared interface too.
They are standard DI concepts, but they are not the dominant pattern in the uploaded runtime code.

The most visible singleton-style case in the project is actually the logger decorator:

```ts
@singleton()
export default class ConsoleLogger implements ILogger {
```

So the right documentation stance is:

- acknowledge these methods as available in the interface,
- but do not overstate them as the main BasisCore wiring style.

The heart of BasisCore’s container architecture is still:

- token registration,
- value injection,
- resolution,
- and child-container scope creation.

---

# Part 9 — Resolution patterns

## `resolve(...)` is everywhere

The uploaded source uses `resolve(...)` in several critical places:

### Resolve the main runtime

```ts
this._basiscore = childContainer.resolve<IBasisCore>("IBasisCore");
```

### Resolve the component collection

```ts
this.content = container.resolve(ComponentCollection);
```

### Resolve a command component

```ts
return childContainer.resolve<CommandComponent>(token);
```

### Resolve a local context

```ts
this.oldLocalContext = this.currentDC.resolve(LocalRootContext);
```

These examples reveal a consistent rule:

> **Resolution in BasisCore is always scope-dependent.**

The same class resolved from a different child container can behave differently because the available registrations are different.

That is a very important point for debugging.
If a command behaves differently in one scope than another, the difference may not be the command class itself.
It may be the **container registrations visible in that scope**.

---

## `resolveAll(...)`

The interface declares `resolveAll(...)`, which is a standard DI capability.
The uploaded BasisCore runtime does not heavily foreground it in the files inspected for this chapter.

So the safest framing is:

- it exists in the verified interface,
- but it is not one of the key patterns you need to understand the main BasisCore runtime flow.

---

# Part 10 — Container + context = full runtime behavior

One of the easiest mistakes when reading the source is to think the container alone defines scope.
It does not.

The full runtime behavior comes from the combination of:

- **container hierarchy**, and
- **context hierarchy**.

The container determines:

- what can be resolved,
- and which values are injected into each class.

The context determines:

- which sources are visible,
- how source fallback works,
- how host options are read,
- and how source events propagate.

These two ideas are tightly connected but not identical.

That is why commands like `group` do both of these things:

1. create a child container,
2. create/register a local context.

You need both for a true local BasisCore scope.

---

## The role of `LocalRootContext`

The uploaded `LocalRootContext.ts` shows this fallback pattern:

```ts
public tryToGetSource(sourceId: SourceId): ISource {
  return (
    super.tryToGetSource(sourceId) ?? this.owner.tryToGetSource(sourceId)
  );
}
```

That means a local scope is not absolute isolation.
It is **local-first, parent-fallback**.

The container hierarchy supports that by making both `context` and `parent.context` available to the relevant scope-building components.

So when you think about local scope in BasisCore, do not think:

- “hard sandbox”

Think:

- “child scope with local overrides and parent fallback.”

---

# Part 11 — What custom component authors should care about

If you are writing only markup, you can usually stop after understanding the general model.
If you are writing **custom `component.*` logic**, the container becomes much more relevant.

The uploaded `ComponentContainer.ts` and `UserDefineComponent.ts` show that custom components receive a `dc` property and can resolve nested runtime helpers from it.

That means a custom component author should understand at least these principles:

## 1. You are already inside a scoped container

Your custom component is not running in an abstract vacuum.
It already has:

- a current element,
- a current context,
- and a current dependency container.

## 2. Nested processing should reuse scoped resolution

`UserDefineComponent.ts` uses:

```ts
const newCollection = this.dc.resolve(ComponentCollection);
```

That means nested content is processed through the current scoped container model, not by manually creating ad hoc parser logic.

## 3. Scope matters more than raw class construction

A common anti-pattern for advanced frontend developers is to think:

> “I know the class; I’ll just instantiate it manually.”

That usually works against the architecture.
In BasisCore, the class is only part of the story.
The **container-provided scope registrations** are often just as important as the class itself.

So if you need a runtime helper, prefer the scoped container model over manual construction.

---

# Part 12 — Debugging the container model

## A practical debugging question

When something feels wrong, do not only ask:

- “Is the command correct?”

Also ask:

- “Was this command resolved in the scope I expected?”
- “Which `context` token is visible here?”
- “Did this branch create a child container?”
- “Did `group` or `repeater` replace `IHostOptions`?”
- “Am I debugging a root-scope command or a nested-scope command?”

These questions are often more useful than reading the markup again.

---

## Debugging checklist for container-related issues

When a component behaves unexpectedly, this checklist is useful:

### 1. Identify the scope boundary

Did the problematic component live inside:

- a root render,
- a `group`,
- a repeated branch,
- a custom `component.*`,
- or a nested schema/runtime structure?

### 2. Identify the current context source visibility

If the issue looks like “missing data,” the problem may not be command syntax.
It may be that the local context does not expose the source you expected.

### 3. Check option overrides

If the issue looks like “settings changed only in one subtree,” a local `group`-level `IHostOptions` override may be involved.

### 4. Check whether the child scope has been disposed and recreated

Some scoped components tear down and rebuild internal collections.
A stale assumption about runtime lifetime can produce confusing results.

### 5. Check token meaning, not just token name

For example, `context` at the root and `context` inside a nested group are not necessarily the same object.
The token name is the same, but the **resolved value** is different.

---

# Part 13 — What not to do

## Do not treat the container as a primary public API for ordinary page authoring

BasisCore documentation for normal users should still center on:

- commands,
- bindings,
- sources,
- and host options.

The container is architectural support.
It is not the first tool ordinary authors should reach for.

## Do not rely casually on bundle-only methods that are not source-backed here

If a method appears in a reverse-engineered summary but not in the uploaded interface, document it carefully as internal, inferred, or secondary.
That protects maintainability.

## Do not manually instantiate framework classes when scope matters

If you bypass container resolution, you may miss:

- `element`,
- `context`,
- `dc`,
- `parent.dc`,
- `IHostOptions`,
- or root/local context differences.

That can produce misleading bugs.

## Do not assume “same token name” means “same object instance” across scopes

This is one of the most important DI rules in BasisCore.
A token can exist in multiple containers with different values.

---

# Part 14 — Practical examples

## Example 1 — Understanding root bootstrap registration

```ts
const childContainer = container.createChildContainer();
childContainer.register("IHostOptions", { useValue: hostOptions });
childContainer.register("root.nodes", { useValue: selectedNodes });
childContainer.register("dc", { useValue: childContainer });
const bc = childContainer.resolve("IBasisCore");
```

What this example shows conceptually:

- a new BasisCore instance begins with a child container,
- the container receives the instance-specific host options,
- the container receives the root nodes to process,
- and then the runtime is resolved from that prepared scope.

This is why `$bc.new()` can support instance-level variation.

---

## Example 2 — Command-level child container

```ts
const childContainer = this.container.createChildContainer();
childContainer.register("element", { useValue: element });
childContainer.register("context", { useValue: this.context });
childContainer.register("dc", { useValue: childContainer });
childContainer.register("parent.dc", { useValue: this.container });
const component = childContainer.resolve(token);
```

This is the essence of command resolution in BasisCore.

The command does not need to discover its own environment later.
Its environment is injected when it is resolved.

---

## Example 3 — Local scope via `group`

```ts
const scopeDc = this.container.createChildContainer();
scopeDc.register("parent.context", { useValue: this.context });
scopeDc.register("dc", { useValue: scopeDc });
scopeDc.register("parent.dc", { useValue: this.container });
scopeDc.register("context", { useValue: localContext });
const collection = scopeDc.resolve(ComponentCollection);
await collection.processNodesAsync(this.childNodes);
```

This example shows the real implementation idea behind local scope.

A BasisCore local scope is not just a boolean state.
It is:

- a child container,
- a local context,
- and a nested component collection.

---

## Example 4 — What a custom component author should prefer

Prefer this idea:

```ts
const nestedCollection = this.dc.resolve(ComponentCollection);
await nestedCollection.processNodesAsync(nodes);
```

over this idea:

```ts
// Conceptually risky
const collection = new ComponentCollection(...manuallyBuiltArguments);
```

because the first version respects the active scope and DI configuration.
The second version risks bypassing key runtime registrations.

---

# Part 15 — Summary of verified tokens and roles

| Token | Role in BasisCore |
|---|---|
| `IBasisCore` | Main root runtime object |
| `ILogger` | Logging service |
| `IContextRepository` | Source repository / source event manager |
| `ILocalContext` | Local context infrastructure token |
| `IHostOptions` | Effective host options for the current scope |
| `host_options` | Concrete host options object stored in root context bootstrap |
| `root.nodes` | Root DOM nodes selected for processing |
| `root.context` | Root context object |
| `context` | Current visible context for this scope |
| `parent.context` | Parent context in nested scopes |
| `dc` | Current dependency container |
| `parent.dc` | Parent dependency container |
| `element` | DOM element bound to a resolved command/component |

---

# Part 16 — Final mental model

If you want one concise model to keep in your head, use this:

1. **The global registration file defines what BasisCore knows how to build.**
2. **The wrapper creates a child container for each runtime instance.**
3. **`BasisCore` registers the root context into that instance scope.**
4. **Each command is resolved from its own child container.**
5. **Local features such as `group` and `repeater` create deeper child containers.**
6. **Those deeper scopes often replace `context` and sometimes `IHostOptions`.**
7. **That is how BasisCore turns markup into a scoped, injectable runtime.**

That is the architectural meaning of the IoC container in BasisCore Client v2.39.6.

It is not merely a technical detail.
It is one of the framework’s main organizing principles.

---

## Where to go next

The most natural next chapters after this one are:

- [`19-dom-events.md`](./19-dom-events.md) — to understand the browser events the runtime reacts to,
- [`20-dom-elements.md`](./20-dom-elements.md) — to understand which DOM nodes BasisCore actually creates,
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md) — to connect the architecture to runtime debugging,
- [`22-component-classes.md`](./22-component-classes.md) — to map the container registrations to concrete class roles.
