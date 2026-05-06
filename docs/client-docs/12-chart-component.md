# §12 — Chart Component

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §12 Chart Component](./BasisCore-Complete-Reference-v2.39.6.md#12-chart-component)

This chapter explains **how the `ChartComponent` subsystem actually works in BasisCore Client v2.39.6, how the command-level `chart` markup is translated into chart-manager classes, how styling and feature flags are resolved, what data shape each renderer expects, where the shipped implementation is stronger than a generic “chart wrapper” description, and which practical limitations you should understand before using charts in production dashboards**.

This chapter is intentionally deeper than the earlier [`02-05-chart.md`](./02-05-chart.md) command chapter.
The earlier chapter focuses on **authoring the `chart` command**.
This chapter focuses on the **implementation model, renderer architecture, verified style surface, per-chart behavior, and operational caveats**.

It is especially relevant when you need to:

- choose the right chart type for a real data shape,
- understand why a chart renders incorrectly even when the source exists,
- customize styling beyond the default palette,
- debug legends, labels, hover behavior, or line-chart interaction,
- or decide whether BasisCore charts are sufficient for a specific dashboard requirement.

This chapter connects closely to:

- [`02-05-chart.md`](./02-05-chart.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`10-merge-strategies.md`](./10-merge-strategies.md)
- [`11-component-priority.md`](./11-component-priority.md)

---

## What the chart subsystem really is

At the markup level, BasisCore exposes charts through the `chart` command.
Under the hood, the validated v2.39.6 client source implements that command through **`ChartComponent`**, a source-backed component that:

1. reads rows from a source member,
2. resolves chart attributes from the element,
3. constructs a normalized chart-settings object,
4. merges default style values with optional runtime overrides,
5. creates an SVG root with D3,
6. selects a chart-manager class based on `chartType`,
7. calls `renderChart()`,
8. then calls `applyFeatures()`,
9. and finally injects the generated SVG into the component output.

So the correct mental model is not:

> “BasisCore chart is a single monolithic renderer.”

The better model is:

> **`ChartComponent` is a coordinator that delegates rendering to specialized chart managers.**

That distinction is important because many chart behaviors are **type-specific**, not global.
For example:

- line charts implement label click behavior differently from bar charts,
- donut charts use `chartContent` in a way that bar charts do not,
- stacked charts transform the incoming rows before rendering,
- funnel charts sort the data first,
- and some visual options only make sense for specific managers.

---

## Verified architecture in v2.39.6

The uploaded client source shows this chart family under `src/component/chart/`:

- `ChartComponent.ts`
- `BarChart.ts`
- `StackedChart.ts`
- `LineChart.ts`
- `FunnelChart.ts`
- `DonutChart.ts`
- `HalfDonutChart.ts`
- `assets/style.css`

That is the practical rendering architecture.

### Role of `ChartComponent`

`ChartComponent` is responsible for:

- reading command attributes,
- creating the normalized `chartSetting` object,
- merging the style layers,
- creating the SVG container,
- selecting the proper manager,
- and placing the rendered result back into the page.

### Role of each chart manager

Each chart manager is responsible for:

- translating the rows into D3 scales and shapes,
- creating the chart geometry,
- and applying chart-type-specific features such as axes, legends, labels, or tooltips.

This separation is useful because it explains why the public `chart` command feels consistent while the renderers still differ internally.

---

## Supported chart types

The validated v2.39.6 client source supports exactly these six chart types:

| `chartType` | Manager class | Primary use |
|---|---|---|
| `bar` | `BarChart` | single-series or grouped comparisons |
| `stacked` | `StackedChart` | cumulative composition of a total |
| `line` | `LineChart` | numeric or string-sequence trends |
| `funnel` | `FunnelChart` | stage-based decreasing flow |
| `donut` | `DonutChart` | proportional share in a full ring |
| `halfdonut` | `HalfDonutChart` | proportional share in a half ring |

Any other `chartType` throws an explicit runtime error.

That means authors should treat chart type selection as **strict**, not best-effort.
If the value is wrong, the component does not silently fall back.

---

## The default style model

One of the most useful verified details in the source is that charts start from a built-in style object.
The default values in v2.39.6 are:

- `width: 800`
- `height: 400`
- `marginX: 40`
- `marginY: 40`
- `backgroundColor: "#fff"`
- `textColor: "#000"`
- `opacity: 1`
- `color: ["#004B85", "#FF7A00", "#00A693", "#B40020"]`

This means a chart can render with very little configuration, provided the data shape matches the selected chart type.

### Why this matters

The style system is not “all or nothing.”
You do not need to fully specify every visual option.
You can override only what you need.

For example, if you want a different palette and a smaller chart, you only need to override those keys.
Everything else continues to use the default chart style.

---

## The three style layers

The validated source shows that chart styling is resolved in three layers.

### Layer 1 — internal defaults

The component starts from the built-in style object listed above.

### Layer 2 — `chartStyle`

If the element has a `chartStyle` attribute, the component evaluates it as JavaScript and merges the returned object over the defaults.

Example:

```html
<script>
  const salesChartStyle = {
    width: 640,
    height: 320,
    backgroundColor: "#f8fafc",
    color: ["#0f172a", "#2563eb", "#14b8a6"],
    opacity: 0.85,
  };
</script>

<basis core="chart"
       run="atclient"
       datamembername="dashboard.sales"
       chartType="bar"
       group="month"
       y="amount"
       chartStyle="salesChartStyle">
</basis>
```

### Layer 3 — `style_*` attributes

After the `chartStyle` object is merged, the component scans the element for attributes whose names start with `style_`.
Each one overrides a single style key.

Example:

```html
<basis core="chart"
       run="atclient"
       datamembername="dashboard.sales"
       chartType="bar"
       group="month"
       y="amount"
       chartStyle="salesChartStyle"
       style_width="720"
       style_height="360"
       style_opacity="0.6">
</basis>
```

This is the effective precedence order:

1. internal defaults,
2. `chartStyle`,
3. `style_*` attributes.

That makes `style_*` especially useful when you want a shared style object but need one local override for a single chart instance.

---

## Important authoring correction: direct `width`, `height`, `marginX`, `marginY` attributes are not clearly supported by the validated implementation

The uploaded example files include patterns such as:

```html
<basis core="chart" width="800" height="400" marginX="40" marginY="40" ...>
```

However, the inspected v2.39.6 `ChartComponent` source does **not** read plain `width`, `height`, `marginX`, or `marginY` attributes directly.
It reads style values through:

- the default style object,
- `chartStyle`,
- and `style_*` attributes.

So for production work, the safer patterns are:

- `chartStyle="myStyleObject"`
- or `style_width="800"`, `style_height="400"`, `style_marginX="40"`, `style_marginY="40"`

This is one of the cases where the shipped examples and the current source are not perfectly aligned.
When in doubt, follow the actual component logic, not the older example markup.

---

## How attribute evaluation works

The chart subsystem evaluates some attributes in a more dynamic way than many other BasisCore commands.

### `chartStyle`

`chartStyle` is evaluated as JavaScript using a generated function.
In practice, the most reliable input is the name of a global variable or expression that returns a plain object.

### `chartContent`

`chartContent` is also evaluated as JavaScript.
In practice, it is usually a variable holding an HTML string.
This is mainly useful for donut and halfdonut center content.

### `onLabelClick`

`onLabelClick` is resolved with `eval(...)`.
That means the value should resolve to a function available in global scope.

### Practical implication

These three attributes are powerful, but they are not sandboxed.
Treat them as **runtime JavaScript hooks**, not as inert JSON configuration.

This has three consequences:

- syntax errors in those values can break chart initialization,
- scope matters,
- and you should be disciplined about naming and script load order.

---

## The common chart-setting surface

The normalized chart setting object in v2.39.6 contains these common keys:

| Key | Purpose |
|---|---|
| `chartType` | selects the renderer |
| `group` | primary category/grouping field |
| `y` | numeric value field |
| `x` | X dimension where needed |
| `chartTitle` | title text |
| `legend` | enables legend rendering |
| `hover` | enables tooltip behavior |
| `style` | final merged style object |
| `axisLabel` | enables axis or in-shape labels |
| `chartContent` | central HTML content for donut-style charts |
| `grid` | enables grid lines where supported |
| `onLabelClick` | callback used mainly by line chart label interactions |
| `isStringLineChart` | switches line-chart X scale to `scalePoint()` |

In addition, bar and stacked charts receive `horizontal`.

---

## Per-chart data expectations

The most common source of chart bugs is not a missing source.
It is a **mismatch between the incoming row shape and the selected chart manager**.

### `bar`

`BarChart` supports two broad shapes.

#### Simple bar mode

Use `group` + `y`.
If `x` is absent, the chart treats `group` as the category key.

Example:

```javascript
[
  { month: "January", amount: 210 },
  { month: "February", amount: 185 },
  { month: "March", amount: 260 }
]
```

Markup:

```html
<basis core="chart"
       run="atclient"
       datamembername="sales.monthly"
       chartType="bar"
       group="month"
       y="amount"
       axisLabel="true"
       hover="true">
</basis>
```

#### Grouped bar mode

Use `group` + `x` + `y`.
Here:

- `group` defines the outer series grouping,
- `x` defines the inner category within each group,
- `y` defines the value.

Example:

```javascript
[
  { day: "2024-07-06", browser: "Chrome", visits: 250 },
  { day: "2024-07-06", browser: "Firefox", visits: 195 },
  { day: "2024-07-07", browser: "Chrome", visits: 377 },
  { day: "2024-07-07", browser: "Firefox", visits: 352 }
]
```

Markup:

```html
<basis core="chart"
       run="atclient"
       datamembername="analytics.browserDaily"
       chartType="bar"
       group="day"
       x="browser"
       y="visits"
       legend="true"
       axisLabel="true"
       hover="true">
</basis>
```

### `stacked`

`StackedChart` is not a traditional multi-column stacked dataset renderer.
The validated v2.39.6 implementation **first converts the incoming rows into cumulative segments**.

Each segment becomes an object like:

- `value`
- `cumulative`
- `label`
- `percent`

So the input is best understood as a **single ordered sequence of categories whose values add up to a total**.

Example:

```javascript
[
  { stage: "Booked", count: 120 },
  { stage: "Checked In", count: 96 },
  { stage: "Boarded", count: 89 }
]
```

Markup:

```html
<basis core="chart"
       run="atclient"
       datamembername="ops.sessionProgress"
       chartType="stacked"
       group="stage"
       y="count"
       horizontal="true"
       axisLabel="true"
       legend="true">
</basis>
```

A useful insight here is that `stacked` behaves more like a **segmented total composition chart** than a spreadsheet-style multi-series stack definition.

### `line`

`LineChart` supports two X modes.

#### Numeric X mode

When `isStringLineChart` is false or absent, the chart uses a numeric linear scale from the extent of `x`.

Example:

```javascript
[
  { x: 0, y: 3 },
  { x: 1, y: 1 },
  { x: 2, y: 8 },
  { x: 3, y: 6 }
]
```

#### String X mode

When `isStringLineChart="true"`, the chart uses a point scale over the string values in `x`.

Example:

```javascript
[
  { day: "Mon", value: 14 },
  { day: "Tue", value: 18 },
  { day: "Wed", value: 11 }
]
```

Markup:

```html
<basis core="chart"
       run="atclient"
       datamembername="traffic.weekly"
       chartType="line"
       x="day"
       y="value"
       isStringLineChart="true"
       grid="true"
       axisLabel="true">
</basis>
```

`LineChart` also supports grouped multi-line data if `group` is present.
In that case it groups rows by `group` and draws one line per group.

### `funnel`

`FunnelChart` sorts the incoming rows by descending `y` before rendering.
That means the visual order is determined by value, not necessarily by input order.

This is ideal for many funnel-style datasets, but it is important to know if your stage order is semantically meaningful.

Example:

```javascript
[
  { stage: "Lead", count: 1200 },
  { stage: "Qualified", count: 430 },
  { stage: "Proposal", count: 160 },
  { stage: "Won", count: 42 }
]
```

Markup:

```html
<basis core="chart"
       run="atclient"
       datamembername="crm.pipeline"
       chartType="funnel"
       group="stage"
       y="count"
       axisLabel="true"
       hover="true"
       legend="true">
</basis>
```

### `donut`

`DonutChart` expects a category field in `group` and a numeric value field in `y`.
It builds a D3 pie layout, then renders arcs with configurable inner and outer radius distances.

Example:

```javascript
[
  { category: "Hotels", total: 46 },
  { category: "Transport", total: 21 },
  { category: "Meals", total: 13 }
]
```

Markup:

```html
<script>
  const costDonutStyle = {
    width: 420,
    height: 420,
    innerRadiusDistance: 78,
    outerRadiusDistance: 10,
    cornerRadius: 8,
    color: ["#0f766e", "#2563eb", "#f97316"],
  };

  const costDonutContent = `
    <div style="display:flex;align-items:center;justify-content:center;width:100%;height:100%;flex-direction:column;">
      <div style="font-size:12px;opacity:.7;">Total Cost</div>
      <div style="font-size:28px;font-weight:700;">80</div>
    </div>`;
</script>

<basis core="chart"
       run="atclient"
       datamembername="finance.costBreakdown"
       chartType="donut"
       group="category"
       y="total"
       chartStyle="costDonutStyle"
       chartContent="costDonutContent"
       legend="true"
       hover="true">
</basis>
```

### `halfdonut`

`HalfDonutChart` is similar to `donut`, but its pie layout is limited to half a circle.
It is often more compact for dashboard cards.

Example:

```html
<basis core="chart"
       run="atclient"
       datamembername="service.mix"
       chartType="halfdonut"
       group="service"
       y="count"
       legend="true"
       axisLabel="true"
       hover="true">
</basis>
```

---

## Feature behavior by renderer

One of the main reasons to understand the manager classes is that `axisLabel`, `legend`, `hover`, and related features are **not implemented identically everywhere**.

### Titles

All chart managers support `chartTitle`.
The title is rendered as SVG text above the chart area.

### Legends

Legends are implemented across several managers using SVG `foreignObject` containers plus embedded HTML.
This is flexible, but it also means legend layout is somewhat simple and can become cramped with many series.

### Hover tooltips

Hover tooltips are implemented by creating a plain HTML `<div id="tooltip" class="tooltip">` on `document.body`.
The tooltip content is assembled from element attributes such as `title` and `stroke`.

This works well for a small number of charts, but there are two operational caveats:

1. multiple chart instances can create multiple tooltip elements,
2. tooltip behavior is global DOM behavior, not isolated per chart container.

### Axis labels

`axisLabel` means different things depending on the manager:

- for bar and line charts it mainly means axes or value/category labels,
- for donut and halfdonut it means text labels positioned relative to arcs,
- for stacked charts it means percentage or segment text,
- for funnel charts it means stage labels and values inside the funnel.

So authors should read `axisLabel` as:

> “turn on the renderer’s supported labeling mode,”

not as a single universal feature with identical behavior everywhere.

### Grid

Grid support is meaningful mainly for renderers with axes, especially line charts and some bar-oriented layouts.
It is not a universal feature across all visual types.

### `onLabelClick`

The validated source shows `onLabelClick` being used explicitly in line-chart axis tick interactions.
That makes it most relevant when the X labels should act like drill-down points.

---

## The SVG lifecycle

A subtle but useful implementation detail is that `ChartComponent` creates the SVG root with D3 and temporarily appends the SVG element to `document.body` before ultimately passing it into the component content pipeline.

In practice, that means:

- the chart is created as a real detached/generated SVG node,
- D3 works directly against that SVG,
- and then BasisCore injects the final result into the output area.

For ordinary usage this is fine.
But it is good to know when debugging DOM timing, CSS inheritance, or external mutation code.

---

## Practical styling surface by chart family

The validated source and type declarations confirm these style keys.

### Common style keys

| Style key | Used for |
|---|---|
| `width` | chart width |
| `height` | chart height |
| `marginX` | horizontal outer margin |
| `marginY` | vertical outer margin |
| `backgroundColor` | SVG background |
| `textColor` | text color override |
| `opacity` | fill opacity |
| `color` | palette array |

### Donut / halfdonut style keys

| Style key | Used for |
|---|---|
| `innerRadiusDistance` | ring thickness control |
| `outerRadiusDistance` | outer inset |
| `cornerRadius` | rounded arc corners |
| `padAngel` | arc spacing |

Note the property name is spelled **`padAngel`** in the validated source.
That spelling should be preserved when authoring style objects.

### Funnel style keys

| Style key | Used for |
|---|---|
| `innerPadding` | spacing between funnel segments |

### Line style keys

| Style key | Used for |
|---|---|
| `curveTension` | D3 cardinal-curve tension |
| `thickness` | line stroke width |

### Stacked style keys

| Style key | Used for |
|---|---|
| `thickness` | thickness of the stacked bar |

---

## Verified implementation caveats you should know

This section is especially important for production work.

### 1. `chartStyle`, `chartContent`, and `onLabelClick` are runtime JavaScript entry points

These values are not passive JSON.
They are evaluated or resolved dynamically.
Treat them like executable configuration.

### 2. Some bundled examples are looser than the actual source contract

As noted earlier, direct `width`, `height`, `marginX`, and `marginY` attributes appear in the example set, but the validated component logic clearly favors `chartStyle` and `style_*`.

### 3. Tooltips are global DOM elements

The tooltip implementation uses a body-level element.
That is simple and effective, but not isolated.
In dense dashboards, test hover behavior carefully.

### 4. Funnel chart sorts by value

If your business meaning depends on original row order, the funnel result may not match your expectation unless the values already enforce the same sequence.

### 5. Stacked chart transforms the data

The stacked renderer is not a direct series-to-stack mapping.
It first converts the rows into cumulative percentage-aware segments.
That is useful, but conceptually different from many chart libraries.

### 6. String line charts must opt in explicitly

If the X values are strings, use `isStringLineChart="true"`.
Otherwise the component tries to treat `x` as a numeric extent.

### 7. Legend layout is simple

Legends are easy to use, but they are not a full responsive legend system.
For many categories, long labels, or compact cards, test the result visually.

---

## Recommended authoring patterns

For medium-to-advanced JavaScript developers, these patterns are the safest.

### Pattern 1 — keep source preparation separate from chart rendering

Let the chart consume a clean source.
Do not try to force the renderer to repair a messy source shape.
Prepare the data first using:

- `host.sources`,
- [`inlinesource`](./02-09-inlinesource.md),
- [`dbsource`](./02-10-dbsource.md),
- [`api`](./02-11-api.md),
- or explicit JS preprocessing.

### Pattern 2 — use `chartStyle` for reusable design language

Put palette, dimensions, radius, and opacity into reusable JS objects.
Use `style_*` only for one-off local changes.

### Pattern 3 — use `line` only when sequence actually matters

Many dashboards misuse line charts for unordered categories.
If order is not the core message, a bar chart is often clearer.

### Pattern 4 — use donut charts sparingly for exact comparison

Donuts are good for composition summaries.
Bars are usually better when users need precise category comparison.

### Pattern 5 — treat hover as enhancement, not primary information delivery

Tooltips are helpful, but important business values should not exist only in hover state.

---

## Debug checklist

When a BasisCore chart does not render correctly, check these items in order.

### 1. Is the source actually populated?

Confirm that `datamembername` resolves to rows at the time the chart runs.

### 2. Does the selected `chartType` match the row shape?

Examples:

- grouped bar needs `group + x + y`,
- simple bar often uses `group + y`,
- line needs `x + y`,
- donut needs `group + y`.

### 3. Are the field names exact?

A typo in `x`, `y`, or `group` is enough to break rendering or create an empty chart.

### 4. Are you using string X values without `isStringLineChart="true"`?

This is a common line-chart issue.

### 5. Is the `chartStyle` value a real JavaScript object or variable?

Do not treat it like a JSON string unless you know the expression will evaluate correctly.

### 6. Is `onLabelClick` actually defined in scope?

Because it is resolved dynamically, load order matters.

### 7. Are you relying on example-era width/height attributes?

Prefer `chartStyle` or `style_*`.

### 8. Are too many legends or labels making the chart look broken?

Sometimes the geometry is correct, but the layout is visually overcrowded.

---

## When BasisCore charts are a good fit

The chart subsystem is a strong fit when:

- the data already lives in BasisCore sources,
- the chart is part of a dashboard or operational UI,
- the needed chart types are among the six built-in managers,
- configuration can stay declarative,
- and the team wants fast delivery without integrating a larger chart library.

It is less ideal when you need:

- highly advanced responsive legends,
- complex interaction models,
- annotation layers,
- very custom axis logic,
- or exotic chart types outside the built-in six.

In those cases, BasisCore charts may still work for a first version, but a dedicated visualization layer could be the better long-term choice.

---

## A realistic production example

The following example shows a robust pattern: clean source, reusable style object, explicit field mapping, and hover/legend enabled only when useful.

```html
<script>
  const revenueStyle = {
    width: 680,
    height: 320,
    marginX: 40,
    marginY: 40,
    backgroundColor: "#ffffff",
    color: ["#004B85", "#0EA5E9", "#14B8A6"],
    opacity: 0.9,
  };

  const host = {
    sources: {
      "dashboard.revenue": [
        { month: "Jan", value: 120 },
        { month: "Feb", value: 168 },
        { month: "Mar", value: 142 },
        { month: "Apr", value: 191 }
      ]
    }
  };
</script>

<basis core="chart"
       run="atclient"
       datamembername="dashboard.revenue"
       chartType="bar"
       group="month"
       y="value"
       chartTitle="Monthly Revenue"
       chartStyle="revenueStyle"
       axisLabel="true"
       hover="true">
</basis>
```

Why this is a good pattern:

- the data shape is simple and explicit,
- the style is reusable,
- the field mapping is obvious,
- the chart type fits the business question,
- and the markup stays readable.

---

## Final mental model

If you remember only one thing from this chapter, remember this:

> **BasisCore charts are not just a single declarative chart tag. They are a coordinated D3-based chart subsystem with six specialized managers, layered style resolution, source-driven rendering, and a small but important set of runtime JavaScript hooks.**

That is why they are productive for many operational interfaces.
It is also why they reward accurate data shaping and disciplined authoring.

Once you understand that architecture, the chart command becomes much easier to use correctly and much easier to debug.
