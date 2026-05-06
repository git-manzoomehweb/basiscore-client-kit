# §2.21 — `component` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §2 The 18 Core Commands / Form & interactive](./BasisCore-Complete-Reference-v2.39.6.md#2-the-18-core-commands-ioc-registered)

This chapter explains **what the `component` command really is in BasisCore Client v2.39.6, how the runtime resolves component names, how local and remote component libraries are loaded, what lifecycle contract a custom component manager must implement, and how to use the system safely in production work**.

At first glance, `component` looks like a normal command with one name.
In real usage, it is more accurate to think of it as a **command family**.
You usually do not write just `core="component"`.
You write a namespaced key such as:

```html
<basis core="component.local.DemoComponent" run="atclient"></basis>
```

or:

```html
<basis core="component.bc.watermark" run="atclient"></basis>
```

That distinction matters.
The runtime does not treat `component.local.DemoComponent` and `component.bc.watermark` as unrelated commands.
They are both routed through the same dynamic loader subsystem.

The single most important idea in this chapter is this:

> `component` is BasisCore’s **dynamic component loader and execution bridge**.
> It loads a JavaScript class, instantiates it with a BasisCore-aware owner object, and lets that class participate in rendering, source publishing, and optional schema workflows.

If you remember that sentence, the rest of the design becomes much easier to follow.

Related chapters:

- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`02-06-schema.md`](./02-06-schema.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`08-bc-util-namespace.md`](./08-bc-util-namespace.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`22-component-classes.md`](./22-component-classes.md)

---

## What `component` is for

Use `component` when built-in BasisCore commands are not enough and you need **custom JavaScript behavior that still lives inside the BasisCore runtime**.

Typical use cases include:

- rendering a specialized widget,
- integrating a third-party JavaScript library,
- building a custom picker or visual editor,
- creating a reusable internal company component,
- adding advanced interactions while still using BasisCore sources,
- exposing a component instance globally for debugging or integration,
- and creating schema controls whose behavior is too specialized for built-in form parts.

A useful mental model is this:

> `component` is not just “load some JS.”
> It is the **contract between BasisCore and your custom manager class**.

That contract gives the custom code access to:

- the current BasisCore context,
- source read/write operations,
- attribute tokens,
- host settings,
- DOM replacement,
- optional nested BasisCore processing,
- and, in schema scenarios, form-oriented methods such as validation and value extraction.

---

## What the validated implementation actually shows

The uploaded project files and reverse-engineered reference together reveal the real behavior very clearly.
The most relevant files include:

- `src/ComponentCollection.ts`
- `src/component/user-define-component/UserDefineComponent.ts`
- `src/component/user-define-component/ComponentContainer.ts`
- `src/component/user-define-component/IUserDefineComponent.ts`
- `src/component/user-define-component/IComponentManager.ts`
- `src/component/user-define-component/ISchemaBaseComponent.ts`
- `src/component/user-define-component/component/ExposerComponent.ts`
- `src/wrapper/UtilWrapper.ts`
- `example/component/user-component/simple/index.html`
- `example/component/user-component/options/index.html`
- `example/component/user-component/from-repository/watermark/index.html`
- `example/component/user-component/builtin-component/exposer/index.html`

These files are enough to document the command with high confidence.

### 1. Any `core` that starts with `component.` is routed to the same command token

In `ComponentCollection.ts`, BasisCore extracts the command token like this:

```ts
const core = item.getAttribute("core").split(".", 1)[0].toLowerCase();
```

That means all of the following resolve to the command token `component`:

```html
<basis core="component.local.DemoComponent"></basis>
<basis core="component.bc.watermark"></basis>
<basis core="component.basiscore.exposer"></basis>
```

This is one of the most important implementation details in the entire chapter.
It means `component` is not a fixed single command with a separate attribute for the component name.
The component name is embedded directly inside the `core` value.

So the runtime behavior is effectively:

- command token = `component`
- requested component key = everything after `component.`

### 2. The loader extracts the remainder of the key and resolves it dynamically

In `UserDefineComponent.initializeAsync()`, the loader does this:

```ts
const lib = this.core.slice(this.core.indexOf(".") + 1);
const manager = await $bc.util.getComponentAsync(this.context, lib);
this.manager = Reflect.construct(manager, [this]);
```

So when you write:

```html
<basis core="component.local.DemoComponent" run="atclient"></basis>
```

The resolved component key is:

```text
local.DemoComponent
```

And when you write:

```html
<basis core="component.bc.watermark" run="atclient"></basis>
```

The resolved key is:

```text
bc.watermark
```

That key is then passed to the runtime component resolver.

### 3. Resolution happens through three distinct strategies

`UtilWrapper.getComponentAsync(context, key)` reveals three practical loading modes.

#### A. `local.*`

If the key starts with `local.`, the runtime uses `eval()` on the remainder after the first dot.

Example:

```html
<basis core="component.local.DemoComponent" run="atclient"></basis>
```

This resolves by evaluating:

```js
DemoComponent
```

So a global class or constructor named `DemoComponent` must already exist when the component initializes.

#### B. `basiscore.*`

If the key starts with `basiscore.`, the runtime evaluates that path directly.

Example:

```html
<basis core="component.basiscore.exposer" run="atclient"></basis>
```

This is how built-in user-defined helpers such as the exposer component are reached.

#### C. Repository-backed components

If the key is neither `local.*` nor `basiscore.*`, the runtime searches `context.options.repositories`.

This is the remote or repository-driven component model.
It is the mode you use for reusable components shipped as external scripts.

---

## The `repositories` mechanism

The uploaded example `from-repository/watermark/index.html` shows the intended shape:

```html
<script>
  const host = {
    repositories: {
      "bc.watermark": "https://example.com/basiscore.watermark.component.js"
    }
  };
</script>
```

Then the component is used like this:

```html
<basis core="component.bc.watermark" run="atclient"></basis>
```

This is a very important architectural pattern in BasisCore:

- the page asks for a component key,
- the runtime finds the script URL in `host.repositories`,
- the script is injected into the page if needed,
- then the runtime evaluates the requested object path.

### Important detail: `repositories` are host options, not normal settings keys

Unlike many connection values that live under `host.settings`, custom component repositories live at the host-options level:

```js
const host = {
  repositories: {
    "bc.watermark": "..."
  }
};
```

That difference matters when you document or configure real projects.

### Important detail: lookup supports prefix fallback

The repository resolver does not only test the exact key.
It also trims the key from the right until it finds a match.

So for a requested key such as:

```text
bc.watermark.editor
```

the resolver checks in this order:

1. `bc.watermark.editor`
2. `bc.watermark`
3. `bc`

That is a very practical design because it lets you organize component libraries hierarchically.

However, one subtle point is easy to miss:

> the URL may be found through a shorter repository prefix, but the runtime still evaluates the **full requested object name**.

So if `bc.watermark` points to a script that should satisfy `component.bc.watermark.editor`, that script still needs to expose `bc.watermark.editor` as the final object path.

---

## How remote scripts are loaded

`UtilWrapper.getLibAsync(objectName, url)` shows the exact loading model.

### What it does

1. checks whether the requested global object already exists,
2. if not, injects a `<script src="..."></script>` into the page `<head>`,
3. waits for the script to load,
4. then resolves the requested object by evaluating its global name.

This means BasisCore custom component libraries are expected to behave like **script-delivered globals**, not like ES module imports.

That is important for production integration.
A remote component script must publish a global object path that matches the requested component key.

For example, if your page uses:

```html
<basis core="component.bc.chartEditor" run="atclient"></basis>
```

then the external script must eventually make `bc.chartEditor` available on the page.

---

## The runtime manager contract

Once the constructor is resolved, the runtime creates the component manager like this:

```ts
this.manager = Reflect.construct(manager, [this]);
```

So your custom manager class receives **one constructor argument**:

- the BasisCore owner object

That owner is the bridge into the runtime.
It is not just a DOM element.
It is a component-aware wrapper with useful methods.

### Minimal manager interface

The dedicated `IComponentManager.ts` file shows the core lifecycle shape:

```ts
initializeAsync(): Promise<void>
runAsync(source?: ISource): Promise<any>
disposeAsync(): Promise<void>
```

In practice:

- `initializeAsync()` is optional but highly useful,
- `runAsync()` is the main execution method,
- `disposeAsync()` is optional but strongly recommended for cleanup.

### What the runtime actually calls

The runtime behavior in `UserDefineComponent` is:

- if `initializeAsync` exists, call it once,
- when the component processes, call `runAsync(source)` if present,
- on disposal, call `disposeAsync()` if present.

This is straightforward, but it is enough to build substantial reusable components.

---

## The owner object available inside your manager

Your manager receives an owner object that exposes far more than a plain DOM reference.
The interface is documented by the source files `ComponentContainer.ts` and `IUserDefineComponent.ts`.

The most practical methods are:

- `setContent(newContent)`
- `toNode(rawHtml)`
- `toHTMLElement(rawXml)`
- `toElement(rawXml)`
- `getAttributeValueAsync(name, defaultValue?)`
- `getAttributeBooleanValueAsync(name, defaultValue?)`
- `getAttributeObjectValueAsync(name, defaultValue?)`
- `setSource(sourceId, data, options?, preview?)`
- `tryToGetSource(sourceId)`
- `waitToGetSourceAsync(sourceId)`
- `getDefault(key, defaultValue?)`
- `getSetting(key, defaultValue)`
- `processNodesAsync(nodes)`
- `storeAsGlobal(data, name?, prefix?, postfix?)`
- `getRandomName(prefix?, postfix?)`
- `getLibAsync(objectName, url)`

These methods make the component system genuinely useful.
Without them, it would only be a dynamic renderer.
With them, it becomes a full BasisCore extension mechanism.

---

## Minimal local component example

The uploaded example `example/component/user-component/simple/index.html` demonstrates the simplest local form.
A clean version looks like this:

```html
<button bc-value="0" bc-triggers="click" name="event.click">
  Click to refresh
</button>

<basis core="component.local.DemoComponent" run="atclient" triggers="event.click">
</basis>

<script>
  class DemoComponent {
    constructor(owner) {
      this.owner = owner;
    }

    async initializeAsync() {
      console.log("component initialized");
    }

    async runAsync(source) {
      const now = new Date();
      const node = this.owner.toNode(`
        <div>
          Current time: ${now.toLocaleTimeString()}
        </div>
      `);
      this.owner.setContent(node);
    }

    async disposeAsync() {
      console.log("component disposed");
    }
  }
</script>
```

### What this example teaches

- the component name comes from the `core` value,
- the manager class is plain JavaScript,
- the owner object is used to create and replace content,
- the component can react to source triggers like any other BasisCore command,
- and no external repository is needed for simple page-local work.

This is the fastest way to prototype a custom component.

---

## Passing options into a component

The uploaded example `example/component/user-component/options/index.html` shows a very useful pattern:

```html
<basis core="component.local.DemoWithSetting"
       run="atclient"
       options="@options@">
</basis>
```

Then inside the manager:

```js
const options = await this.owner.getAttributeObjectValueAsync("options");
```

This pattern is worth using in real projects because it avoids hard-coding component behavior into the class.
You can pass structured data from:

- global variables,
- bound source values,
- or face template values.

### Example

```html
<basis core="print" datamembername="app.widgets" run="atclient">
  <face>
    <basis core="component.local.WidgetCard"
           run="atclient"
           options="@config@">
    </basis>
  </face>
</basis>
```

```js
class WidgetCard {
  constructor(owner) {
    this.owner = owner;
  }

  async initializeAsync() {
    this.options = await this.owner.getAttributeObjectValueAsync("options", {});
  }

  async runAsync() {
    const node = this.owner.toNode(`
      <article>
        <h3>${this.options.title ?? "Untitled"}</h3>
        <p>${this.options.description ?? "No description"}</p>
      </article>
    `);
    this.owner.setContent(node);
  }
}
```

This is one of the cleanest ways to make components reusable.

---

## Using component triggers

`UserDefineComponent` inherits from the normal command base infrastructure.
That means it participates in the usual command lifecycle, including `triggers`, `if`, and the standard rendering callbacks.

So this is valid and useful:

```html
<basis core="component.local.LivePanel"
       run="atclient"
       triggers="app.filter app.selection">
</basis>
```

When one of those sources changes, the component is processed again.
The triggering source is passed into `runAsync(source)`.

That means the component can behave as:

- a passive renderer,
- a source-driven reactive widget,
- a command orchestrator,
- or a hybrid of all three.

### Good practice

Do not overload `initializeAsync()` with state that really depends on changing sources.

A useful split is:

- `initializeAsync()` for one-time setup,
- `runAsync(source)` for reactive work,
- `disposeAsync()` for teardown.

---

## Rendering content from inside a component

The most direct rendering pattern is:

1. create a node with `toNode()`
2. replace the component content with `setContent()`

Example:

```js
async runAsync() {
  const node = this.owner.toNode(`
    <section class="panel">
      <h2>Custom panel</h2>
      <p>Rendered by a BasisCore component.</p>
    </section>
  `);

  this.owner.setContent(node);
}
```

This is ideal when your component produces ordinary static DOM or DOM that you manage yourself.

### When to use `processNodesAsync()`

`UserDefineComponent` also exposes `processNodesAsync(nodes)`.
This is an advanced capability.
Use it when the markup you generate contains **new BasisCore commands or bindings that must themselves be processed by the runtime**.

That is an important distinction:

- `setContent()` replaces DOM content,
- `processNodesAsync()` lets the new subtree become an active BasisCore subtree.

In practical terms, if your component injects markup that includes nested `<basis>` commands, token bindings, or other BasisCore-aware constructs, this method is the correct bridge.

---

## Publishing and consuming sources inside a component

A custom component is often most valuable when it participates in the source system.

### Publish a source

```js
this.owner.setSource("app.selection", [{ id: 10, name: "Item 10" }]);
```

### Read a source synchronously if it already exists

```js
const source = this.owner.tryToGetSource("app.selection");
```

### Wait for a source asynchronously

```js
const source = await this.owner.waitToGetSourceAsync("app.config");
```

This makes components a very strong fit for:

- pickers,
- dashboards,
- wizard steps,
- client-side visual editors,
- and JS-heavy interactions that still need to cooperate with the BasisCore data flow.

---

## Built-in component example: `component.basiscore.exposer`

The uploaded example `example/component/user-component/builtin-component/exposer/index.html` demonstrates a built-in dynamic component:

```html
<Basis core="component.basiscore.exposer"
       run="atclient"
       component="global_variable_component"
       method="runInLoad">
</Basis>
```

The source file `ExposerComponent.ts` shows that it does two things:

1. during initialization, if `Component` exists, it stores itself globally,
2. during run, if `Method` exists, it evaluates the function name and calls it.

This is a very useful example because it proves that `component` is not limited to user-authored page-local classes.
It can also load built-in manager classes shipped as part of the BasisCore JavaScript library.

It also reinforces an important naming convention:

- `component.local.*` → page-local global constructor
- `component.basiscore.*` → built-in component path
- `component.some.namespace.*` → repository-resolved component path

---

## Schema integration with `component.*`

The component subsystem is not limited to top-level `<basis>` usage.
It also appears inside the schema engine.

The uploaded source file `QuestionPartFactory.ts` and the schema component container show that any schema `viewType` starting with `component.` is routed into the same user-defined component mechanism.

That means custom schema controls can be implemented with the same dynamic component model.

### Why this matters

This is one of the strongest extension points in the whole library.
It lets you build controls that are too specialized for the built-in schema part set, while still cooperating with the schema engine.

### Schema-specific optional methods

The file `ISchemaBaseComponent.ts` shows the optional methods that matter in schema scenarios:

- `setValues(values)`
- `validateAsync(options)`
- `getValuesForValidateAsync()`
- `getAddedValuesAsync()`
- `getEditedValuesAsync(baseValues)`
- `getDeletedValuesAsync(baseValues)`
- `getValuesAsync()`

You do not need these for ordinary top-level components.
But if the component is used as a schema control, these methods become important.

### Practical interpretation

A schema-bound custom component should usually think about three concerns:

- how existing values are loaded,
- how current values are validated,
- and how user changes are returned to the schema pipeline.

This makes `component` much more than a display tool.
It is also a form-control extension mechanism.

---

## Attribute access inside components

Components often need values from their own `<basis>` node.
The owner object supports token-aware attribute reads.

### String value

```js
const title = await this.owner.getAttributeValueAsync("title", "Untitled");
```

### Boolean value

```js
const compact = await this.owner.getAttributeBooleanValueAsync("compact", false);
```

### Object value

```js
const options = await this.owner.getAttributeObjectValueAsync("options", {});
```

This is much better than reading raw DOM attributes directly, because the owner methods work through BasisCore’s token system.
That means the attribute can contain:

- plain text,
- token bindings,
- or object references.

---

## A practical remote component pattern

Here is a realistic remote component setup:

```html
<script>
  const host = {
    repositories: {
      "acme.widgets": "/assets/acme.widgets.js"
    }
  };
</script>

<basis core="component.acme.widgets.TagEditor"
       run="atclient"
       triggers="app.tags"
       options="tagEditorOptions">
</basis>

<script>
  const tagEditorOptions = {
    maxItems: 10,
    allowDuplicates: false
  };
</script>
```

The remote script should eventually expose:

```js
acme.widgets.TagEditor
```

and that constructor should accept the BasisCore owner object.

This pattern is ideal when you want:

- shared internal components across many pages,
- versioned delivery through one script URL,
- and a clear separation between the page contract and the component implementation.

---

## What `component` is not

To document the command correctly, it is important not to overstate its role.
In the inspected implementation, `component` is **not**:

- a web-component standard by itself,
- an ES-module import system,
- a server-side component framework,
- a replacement for `print`, `view`, `schema`, or `api`,
- or an automatic sandbox that isolates component code from global scope.

The actual design is simpler and more explicit:

> BasisCore resolves a constructor-like object, instantiates it with an owner, and lets that object participate in the normal client-side command lifecycle.

That is powerful, but it is still a very JavaScript-centric model.

---

## Common mistakes

### 1. Using `core="component"` without a suffix

This is usually a mistake.
The system expects a meaningful key after `component.`.
A plain `component` value does not identify a manager class.

Prefer:

```html
<basis core="component.local.DemoComponent"></basis>
```

not:

```html
<basis core="component"></basis>
```

### 2. Forgetting to expose the global constructor for `local.*`

If you use `component.local.DemoComponent`, then `DemoComponent` must be reachable in the page scope when the component initializes.

### 3. Using a repository URL whose script does not expose the requested object name

A script may load successfully and still fail at runtime if it does not assign the correct global object path.

### 4. Doing all reactive logic in `initializeAsync()`

Initialization runs once.
Reactive source-driven work belongs mainly in `runAsync(source)`.

### 5. Replacing DOM content without processing new BasisCore nodes when needed

If your generated subtree contains nested BasisCore syntax, `setContent()` alone may not be enough.
Use `processNodesAsync()` for active BasisCore subtrees.

### 6. Forgetting cleanup in `disposeAsync()`

If your component attaches event listeners, timers, observers, or third-party widgets, release them in `disposeAsync()`.

---

## Debugging tips

The component loader gives a few useful clues.

### Console logs show where the component came from

The resolver logs messages such as:

- `DemoComponent loaded from local`
- `exposer loaded from basiscore`
- `<objectName> loaded from <url>`

These are useful when you need to confirm whether the runtime used:

- a local symbol,
- a built-in path,
- or a repository script.

### Missing repository setting throws a real error

If the resolver cannot find a repository entry, it throws a `ClientException` with a message equivalent to:

```text
'<key>' related repository setting not found
```

That usually means one of these:

- the `repositories` map is missing,
- the requested component key is misspelled,
- the component key hierarchy does not match the repository prefix,
- or the page ran before the host options were defined.

### Debugging checklist

When a component does not work, check these in order:

1. Is the `core` value correct?
2. Does the constructor path exist globally after load?
3. Is `run="atclient"` present when needed?
4. Is `host` defined before the BasisCore library script loads?
5. Is the repository script reachable and free of load errors?
6. Does the manager class implement the methods you expect?
7. If it is source-driven, are the triggers publishing the right source ids?

---

## Recommended design style

For maintainable projects, a good pattern is:

- use built-in BasisCore commands for normal declarative work,
- use `component` only where custom logic is genuinely necessary,
- keep the manager class small and focused,
- pass configuration through attributes instead of hard-coding,
- publish and consume BasisCore sources rather than inventing a separate event architecture,
- and treat remote component libraries as versioned shared assets.

A useful rule of thumb is this:

> If the problem can be expressed clearly with `print`, `view`, `schema`, `api`, `group`, or `callback`, prefer the built-in command.
> Use `component` when the page needs a true custom behavior boundary.

---

## Summary

The `component` command is BasisCore’s extensibility gateway.
It lets you write:

- page-local components,
- built-in dynamic helpers,
- repository-backed reusable widgets,
- and custom schema controls.

The validated implementation shows that the design is based on a simple but powerful model:

1. any `core` starting with `component.` is routed into the loader,
2. the remainder of the key is resolved from `local.*`, `basiscore.*`, or `repositories`,
3. the resolved constructor is instantiated with a BasisCore-aware owner object,
4. the manager participates in `initializeAsync`, `runAsync`, and `disposeAsync`,
5. and schema scenarios can extend the same mechanism with validation and value-extraction methods.

If you understand that structure, the command becomes predictable.
And once it becomes predictable, it becomes one of the most powerful parts of the BasisCore client runtime.
