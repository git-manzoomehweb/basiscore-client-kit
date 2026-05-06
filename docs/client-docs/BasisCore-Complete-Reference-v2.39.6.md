# BasisCore Client v2.39.6 — Complete Reverse-Engineered Reference

**Source of truth**: `basiscore-2.39.6.min.js` (481 KB, 54 webpack modules)
**Method**: static analysis of the bundled, beautified library + runtime log from lachinseir.com
**Purpose**: definitive feature inventory for building the comprehensive instruction guide

---

## 1. Library Entry Point

### Global object

The library exposes a single global: `window.$bc` (also `globalThis.$bc`).

```javascript
$bc.run()                      // start rendering (auto-called on window.load unless autoRender=false)
$bc.new()                      // create an additional instance
$bc.addFragment(el | selector) // add an Element or CSS-selector string
$bc.setOptions(hostOptions)    // override settings before .run()
$bc.setSource(name, data, opts)
$bc.global                     // the default instance
$bc.all                        // array of all instances
$bc.util                       // utility namespace (see §8)
$bc.GetCommandList()
$bc.GetCommandListByCore(core)
$bc.GetComponentList()
```

### Bootstrap contract

```html
<script>
  const host = { /* settings + sources */ };
</script>
<script src=".../basiscore-2.39.6.min.js"></script>
```

The global `host` object MUST be defined before the library loads. On `window.load`, if no manual `$bc.run()` has been called and `autoRender !== false`, BasisCore auto-renders the entire `document.documentElement`.

---

## 2. The 18 Core Commands (IoC-registered)

Found at line 14234 in the beautified bundle via `t.kL.register(...)`. This is the **authoritative** list.

### Display layer (5)

| core | purpose | key attributes |
|---|---|---|
| `print` | render list/grid from data | `datamembername`, `run`, `if`, `ignoreNullSource` |
| `list` | paginated list | `datamembername`, `pagesize` |
| `view` | single-record display | `datamembername` |
| `tree` | hierarchical data | `datamembername`, `idcol`, `parentidcol` |
| `chart` | D3-powered chart | `chartType`, `x`, `y`, `group`, `chartTitle`, etc. |

### Schema & forms (3)

| core | purpose |
|---|---|
| `schema` | schema-driven form renderer |
| `schemalist` | list of schemas |
| `schemauploader` | schema-aware file uploader |

### Data sources (4)

| core | purpose |
|---|---|
| `inlinesource` | static XML data (server) / `host.sources` (client) |
| `dbsource` | AlaSQL / SQL source |
| `api` | REST/HTTP source |
| `cookie` | cookie-backed source **(not in docs)** |

### Control flow (4)

| core | purpose |
|---|---|
| `call` | include external content |
| `group` | scoped child context with optional option overrides **(not in docs)** |
| `repeater` | repeat children over a data source **(not in docs)** |
| `callback` | invoke JS function when source updates **(not in docs)** |

### Form / interactive (4 + 1)

| core | purpose |
|---|---|
| `input` | BasisCore-aware `<input>` wrapper |
| `select` | BasisCore-aware `<select>` wrapper |
| `form` | form container |
| `unknown-html` | fallback HTML renderer |
| `component` | dynamic component loader (e.g. `component.bc.timepicker`) |

### Infrastructure interfaces (not commands, but IoC tokens)

`IBasisCore`, `ILogger`, `IContextRepository`, `ILocalContext`

---

## 3. Binding Syntax (three kinds)

From `host.settings` defaults:

| regex key | pattern | used in |
|---|---|---|
| `default.binding.face-regex` | `@fieldName@` | `<face>` templates |
| `default.binding.regex` | `[##expression##]` | attribute values (`url`, `filter`, etc.) |
| `default.binding.codeblock-regex` | `{{javascript}}` | inline JS code blocks |

### Source member syntax

Inside any binding expression, references take the form:

```
sourceName.memberName           → returns whole member (all rows)
sourceName.memberName.column    → if 1 row: scalar; if >1 rows: array
```

The library auto-generates the extractor via `new Function("source", ...)` for each reference.

### Token conversion API (on String and Element prototypes)

```javascript
// On any string:
"url is [##api.data.url##]".ToStringToken(context)
"[##cms.query.id##]".ToIntegerToken(context)
"[##config.enabled##]".ToBooleanToken(context)
"{...}".ToObjectToken(context)

// On any element:
el.GetStringToken(attrName, context)
el.GetIntegerToken(attrName, context)
el.GetBooleanToken(attrName, context)
el.GetObjectToken(attrName, context)
el.GetTemplateToken(context)       // innerHTML, or <script type="text/template"> if present
el.GetXMLTemplateToken(context)
el.getTemplate()
el.isBasisCore()                   // true if <BASIS run="atclient">
el.isBasisTag()                    // true if has [bc-triggers]
el.isIgnoreTag()                   // true if has [bc-ignore]
```

---

## 4. Run Modes

Detected via `getAttribute("run") === "atclient"`:

- `atclient` — client-side rendering (required for client-side `host.sources` usage)
- absent — server-side rendering (default)

---

## 5. Special `bc-*` attributes (on any HTML element)

Turns any HTML element into a source-aware input (no `<basis>` wrapper needed):

| attribute | purpose |
|---|---|
| `bc-triggers` | space-separated source names to watch; element becomes a BasisTag |
| `bc-name` | source name to write back to when element changes |
| `bc-value` | value expression |
| `bc-key` | key for multi-row merges |
| `bc-keyField` | primary key field name |
| `bc-statusField` | status field name |
| `bc-merge` | merge strategy: `replace` \| `append` \| `push` \| `join` |
| `bc-off-value` | value when unchecked (checkboxes) |
| `bc-ignore` | skip this element during processing |

Example — a `<select>` that writes back to a source when changed:
```html
<select bc-triggers="cms.airports" bc-name="flight.origin">
  <option value="">...</option>
</select>
```

---

## 6. Host Configuration

### Default settings (from line 7050 of the bundle)

```javascript
{
  debug: false,
  autoRender: true,
  serviceWorker: false,
  dbLibPath: "/alasql.min.js",       // BC uses AlaSQL for client-side SQL
  settings: {
    "default.binding.regex": /\[##([^#]*)##\]/,
    "default.binding.codeblock-regex": /{{((?:[^{}][{}]?)*)}}/,
    "default.binding.face-regex": /([^@]|^)@(?:([^@\s]+)@|([^@\s]+))/,
    "default.call.verb": "POST",
    "default.dmnid": "",
    "default.source.verb": "POST",
    "default.viewcommand.groupcolumn": "prpid",
    "default.source.heartbeatverb": "GET"
  },
  repositories: {}
}
```

### Connection settings

Naming convention: `connection.{provider}.{name}` in `host.settings`.

| provider | purpose |
|---|---|
| `web` | HTTP/HTTPS |
| `chunkbased` | streaming responses |
| `websocket` | real-time bidirectional |
| `local` | same-origin, uses `host.sources` in-browser |
| `rest` | REST API (JSON-first) |
| `push` | Web Push Protocol |

Example:
```javascript
settings: {
  "connection.web.callcommand": "https://api.example.com",
  "connection.web.local": window.location.origin,
  "connection.websocket.realtime": "wss://stream.example.com/v2/feed"
}
```

### Service Worker & Push Notifications

```javascript
host = {
  serviceWorker: true,           // or a path string
  push: {
    url: "/subscribe",
    applicationServerKey: "...", // VAPID public key (base64url)
    params: { userId: 42 },
    permissionDlg: ".permission-dialog",    // selector or function
    permissionSubmit: ".permission-submit"
  }
}
```

---

## 7. Built-in Auto-Populated Sources

On startup, `DefaultSourceRepository` auto-populates these (visible in the lachinseir console log as `"cms.query Added... 1 Row(s)"`, etc.):

| source | shape |
|---|---|
| `cms.query` | `{...urlQueryParams}` |
| `cms.cookie` | `{...documentCookies}` |
| `cms.request` | `{requestId: -1, hostip, hostport}` |
| `cms.cms` | `{date, time, date2, time2, date3}` in 3 formats |

---

## 8. `$bc.util` Namespace

```javascript
$bc.util.toNode(htmlString)
$bc.util.toHTMLElement(htmlString)
$bc.util.toElement(htmlString)
$bc.util.format(template, ...args)            // C#-style formatter
$bc.util.getRandomName(prefix, length)
$bc.util.storeAsGlobal(obj, name, ...)
$bc.util.getLibAsync(libName, url)            // dynamic library loader
$bc.util.getComponentAsync(context, name)     // dynamic component loader
$bc.util.addMessageHandler(key, fn)           // postMessage handler
$bc.util.source.filterAsync(source, expr, context)
$bc.util.source.getVersion(sourceId)
```

---

## 9. Context / Source Repository API

Each component has `this.context`, which provides:

```javascript
context.setAsSource(name, data, options, scope)
context.setSource(source, scope)
context.tryToGetSource(name)                  // synchronous lookup, null if missing
context.waitToGetSourceAsync(name)            // async wait for first publication
context.addOnSourceSetHandler(name, fn)
context.removeOnSourceSetHandler(name, fn)
context.setSourceFromOwner(source)
context.options.getDefault(key)
context.options.getSetting(key, fallback)
```

Source options: `{ keyFieldName, statusFieldName, mergeType, extra }`.

---

## 10. Merge Strategies (for `bc-merge` / source options)

| value | behavior |
|---|---|
| `replace` | (default) full replacement |
| `append` | concat rows; if both sides have `keyFieldName`, upsert by key |
| `push` | pure append |
| `join` | used by `<member format="join">` in inlineSource (SQL-style join) |

---

## 11. Component Priority (execution order)

Enum `bx` values: `high`, `normal`, `low`, `none`.

Components with higher priority run first within a single render pass:

```
high  →  normal  →  low
```

- `call` is `high` (loads external fragments first)
- `print`, `list`, etc. are `normal`
- Source-backed attribute components are `none` (run on-trigger only)

---

## 12. Chart Component

Class: `ChartComponent` (line 2963), uses **D3.js v7** as the rendering engine.

### Chart types (6)

`bar`, `stacked`, `line`, `funnel`, `donut`, `halfdonut`

### Chart attributes

| attribute | purpose |
|---|---|
| `chartType` | required — one of the 6 types |
| `x` | X-axis field |
| `y` | Y-axis field |
| `group` | grouping field |
| `chartTitle` | title text |
| `axisLabel` | axis label config |
| `chartStyle` | JS expression returning style object |
| `chartContent` | content template |
| `grid` | show gridlines |
| `legend` | show legend |
| `horizontal` | `"true"`/`"false"` for bar orientation |
| `hover` | hover handler config |
| `onLabelClick` | label click callback |
| `isStringLineChart` | string-X line chart variant |

### Chart style object properties

`width`, `height`, `marginX`, `marginY`, `backgroundColor`, `opacity`, `color`, `cornerRadius`, `innerRadiusDistance`, `outerRadiusDistance`, `padAngel` [sic].

---

## 13. Schema Component — The Form Builder

Class: `SchemaComponent` (line 3696). The largest subsystem in the bundle.

### Schema command attributes

| attribute | purpose |
|---|---|
| `schemaUrl` | URL to fetch schema definition |
| `paramUrl` | URL to fetch schema parameters |
| `displayMode` | `edit` \| `view` |
| `button` | CSS selector for submit button |
| `resultSourceId` | source to publish form result to |
| `errorResultSourceId` | source for validation errors |
| `callback` | global JS callback name on submit |
| `schemaCallback` | callback on schema load |
| `cell` | cell layout config |
| `filesPath` | upload target directory |
| `direction` | `rtl` \| `ltr` |
| `skin` | `template1` \| `template2` |
| `min_width`, `max_width` | responsive bounds |
| `min_height`, `max_height` | responsive bounds |

### Schema form controls (via `Lt.generate` factory, line 5833)

Dispatched by `viewType` field:

**Basic inputs**: `text`, `textarea`, `password`, `color`, `time`

**Selection**: `select`, `checklist`, `radio`

**Rich**: `html`, `upload`, `blob`, `file`

**Search / reference**:
- `autocomplete` — full popup autocomplete
- `simpleautocomplete` — inline autocomplete
- `reference` — multi-value reference picker
- `simplereference` — single-value reference
- `lookup` — lookup dialog

**Dynamic**: anything starting with `component.` (e.g. `component.bc.timepicker`, `component.calendar.datepicker`) is loaded via `$bc.util.getComponentAsync()`.

### Schema `<face schemaIds="...">`

In schema contexts, `<face>` templates can specify `schemaIds="id1 id2"` to render only for matching schema types.

### Schema-related DOM attributes (85 `data-bc-*`)

Full vocabulary used internally — see §17.

---

## 14. Call Command Specifics

```html
<basis core="call" file="page.html" method="POST" url="/api" pagesize="10">
  <!-- inner content becomes `command` body on GET -->
</basis>
```

- Reserved attributes (not forwarded): `core`, `run`, `file`, `method`, `pagesize`
- **POST**: every non-reserved attribute → POST body param
- **GET**: sends `{fileNames, dmnid, siteSize, command}` where `command` = inner outerHTML

---

## 15. API Command Attributes

```html
<basis core="api" run="atclient"
       url="/api/endpoint"
       method="POST"
       name="products"
       body="..."
       Content-Type="application/json"
       noCache="true"
       max-age="300"
       onprocessed="handleResult">
  <member name="items" />
</basis>
```

---

## 16. Group & Callback & Exposer Commands

### `group` — scoped context

```html
<basis core="group" options="{ settings: { 'default.call.verb': 'GET' } }">
  <!-- children inherit scoped context & merged options -->
</basis>
```

Options are `eval()`-parsed, then deep-merged with parent options via lodash `defaultsdeep`.

### `callback` — JS function bridge

```html
<basis core="callback" method="myHandler" triggers="cms.query cms.session">
</basis>
```

When any listed source updates, `myHandler({source})` is called. Without `method`, sources are logged via the internal logger.

### Exposer pattern (attributes on any command)

```html
<basis core="..." Component="myGlobalName" Method="onReady">
```

- `Component` → `window.myGlobalName = <this component instance>`
- `Method` → `window[methodName]({exposer, source})` called on each run

### Lifecycle hook attributes (on any source-backed component)

- `OnProcessing` — before data processing
- `OnProcessed` — after data processing
- `OnRendering` — before DOM render
- `OnRendered` — after DOM render

Each accepts a global function name. Also supports `preventDefault` and `stopPropagation` as attribute-driven behaviors.

---

## 17. Full `data-bc-*` Attribute Inventory

**Answer system**: `data-bc-answer`, `data-bc-answer-container`, `data-bc-answer-collection`, `data-bc-answer-title`, `data-bc-answer-title-container`

**Questions & parts**: `data-bc-question`, `data-bc-question-title`, `data-bc-part`, `data-bc-part-container`, `data-bc-part-ctl`, `data-bc-part-checkbox`, `data-bc-part-radio`, `data-bc-part-radio-container`, `data-bc-part-radio-tab-active`, `data-bc-part-radio-tab-button`, `data-bc-part-radio-tab-container`, `data-bc-part-related-cell`, `data-bc-validation-part`

**Autocomplete**: `data-bc-auto-complete`, `data-bc-auto-complete-container`, `data-bc-auto-complete-single-type`, `data-bc-auto-complete-single-type-btn`, `data-bc-autocomplete-popup`, `data-bc-autocomplete-popup-container`, `data-bc-fm-simple-autocomplete`, `data-bc-result`, `data-bc-search`, `data-bc-show-search-popup-btn`, `data-bc-add-item`

**Lookup**: `data-bc-fm-lookup`, `data-bc-lookup-select-value`, `data-bc-lookup-set-value`

**Upload**: `data-bc-file-input`, `data-bc-upload-file-item`, `data-bc-upload-file-list`, `data-bc-upload-file-select`, `data-bc-item-btn-delete`, `data-bc-item-download`, `data-bc-item-icon`, `data-bc-item-icon-frame`, `data-bc-item-title`, `data-bc-items`, `data-bc-item`

**HTML dialog**: `data-bc-html`, `data-bc-html-container`, `data-bc-html-field-row`, `data-bc-iframe`, `data-bc-input-overlay`

**Sub-schema / nested**: `data-bc-sm-sub-schema-container`, `data-bc-schema-info-part`, `data-bc-schema-info-multi`, `data-bc-schema-info-prpid`, `data-bc-schema-info-type`, `data-bc-schema-info-word`

**Layout**: `data-bc-schema-main-container`, `data-bc-schema-grid-container`, `data-bc-schema-column`, `data-bc-section`, `data-bc-section-title`, `data-bc-schema-skin`, `data-bc-schema-direction`

**Misc**: `data-bc-btn`, `data-bc-btns`, `data-bc-btn-add`, `data-bc-btn-close`, `data-bc-btn-container`, `data-bc-btn-cross`, `data-bc-btn-remove`, `data-bc-caption-title`, `data-bc-footer`, `data-bc-help-btn`, `data-bc-help-tooltip`, `data-bc-invalid`, `data-bc-keyword-verification`, `data-bc-pair-btn-container`, `data-bc-title`, `data-bc-title-container`, `data-bc-text-input`, `data-bc-value`, `data-bc-view-pass`, `data-bc-view-pass-status`, `data-bc-init`, `data-bc-schema-unknown-control`, `data-bc-content`, `data-bc-body`

---

## 18. IoC Container

Three registration modes:

```javascript
container.registerInstance(token, instance)
container.registerSingleton(token, type)
container.registerType(token, type)

container.resolve(token)
container.resolveRegistration(registration)
container.construct(type, args)
container.createChildContainer()
container.clearInstances()
container.register(token, { useValue | useToken | useClass })
```

Uses **tsyringe** under the hood.

---

## 19. DOM Events the Library Listens To

`change`, `click`, `dblclick`, `error`, `focus`, `keyup`, `load`, `message` (postMessage for iframe communication)

## 20. DOM Elements the Library Creates

`div`, `iframe`, `li`, `option`, `script`, `span`, `style`

---

## 21. Runtime Log Patterns (for Debugging)

From the lachinseir console log, you can recognize these patterns at startup:

```
cms.query Added... 1 Row(s)           ← default source published
cms.cookie Added... 1 Row(s)
cms.request Added... 1 Row(s)
cms.cms Added... 1 Row(s)
handler Added for XYZ...              ← source-set handler registered by a widget
https://... Connected                 ← websocket/chunkbased connection opened
https://... Disconnected              ← connection closed
Invalid remain part of json [null]    ← chunk-based parser error on trailing null
```

---

## 22. Component Classes (minified → role)

From the bundle's named class exports:

| class | role |
|---|---|
| `ChartComponent` | `chart` command |
| `GroupComponent` | `group` command |
| `SchemaComponent` | `schema` command |
| `CallbackComponent` | `callback` command |
| `ExposerComponent` | `Component`/`Method` attribute exposer |
| `ChunkBasedConnectionOptions` | chunked-streaming connection |
| `ObjectArray` / `ObjectObject` | token types for JS-object binding |
| `Util` / `UtilWrapper` | utility namespace wrapper |

Base classes: `CommandComponent`, `SourceBaseComponent`, `ConnectionOptions`, `ArrayToken`, `ObjectToken`.

---

## 23. Notes on Gaps / Still-Unverified Items

- Exact wire format of `schemaUploader` beyond what CSS reveals
- The `repeater` command's exact attribute surface (class name not exported)
- Push notification VAPID key format details beyond base64url
- `input`/`select`/`form` command attribute specifics (minified class bodies not yet mapped)
- Full AlaSQL integration surface in `dbsource`

---

## 24. Webpack Bundle Stats

- Total modules: **54**
- CSS modules: **10** (all under `src/component/renderable/schema/*` and `src/component/chart/`)
- Runtime modules: **44**
- D3.js, lodash, tsyringe, alasql are bundled or lazy-loaded

Source tree reconstructed from `webpack://` paths:
```
src/
├── component/
│   ├── chart/
│   └── renderable/
│       └── schema/
│           ├── part-control/
│           │   ├── auto-fill/
│           │   ├── html/
│           │   ├── lookup/
│           │   ├── unknown/
│           │   └── upload/
│           ├── question-container/
│           ├── question-part/
│           ├── question/
│           └── section/
```

---

*Reference compiled by reverse-engineering basiscore-2.39.6.min.js against the project documentation and runtime log from lachinseir.com. Cross-referenced against BasisCoreInlineSourceIntroduction.md, BasisCore-InlineSource-ServerSide.md, and BasisCore-InlineSource-ServerVsClient.md in the project.*
