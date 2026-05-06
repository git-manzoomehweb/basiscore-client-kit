# §2.5 — `chart` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §2-the-18-core-commands-ioc-registered / Display layer](./BasisCore-Complete-Reference-v2.39.6.md#2-the-18-core-commands-ioc-registered)

This chapter explains **what the `chart` command really does in BasisCore v2.39.6, how its attributes are interpreted by the shipped client source, what each chart type expects, how style and content are evaluated, and how to build practical data visualizations without treating the command like a generic black box**.

At a glance, the short reference says that `chart` is a D3-powered chart command.

That is correct, but it is still too short for real implementation work.

The validated v2.39.6 client source shows that `chart` is not just “a chart tag.” It is a **source-backed SVG generator** that:

- reads rows from a source member,
- reads configuration from command attributes,
- constructs a chart-specific settings object,
- evaluates `chartStyle` and `chartContent` as JavaScript,
- creates an SVG element dynamically,
- delegates rendering to a chart-type-specific manager,
- applies shared features such as title, legend, hover, and labels,
- then injects the resulting SVG into the page.

So the best mental model is this:

> `chart` is a **declarative entry point that maps BasisCore data into a D3 rendering pipeline**.

That is why it is especially useful when you want:

- charts driven directly from BasisCore sources,
- charts that react to source updates,
- chart configuration in markup instead of handwritten D3 bootstrap code,
- simple dashboard visuals embedded into BasisCore pages,
- and a middle ground between raw SVG/D3 coding and fixed third-party chart widgets.

---

## What `chart` is for

Use `chart` when your data is already available as a BasisCore source and your goal is to visualize that data directly from markup.

Typical examples include:

- monthly sales,
- revenue by product line,
- category distribution,
- funnel conversion stages,
- grouped comparison datasets,
- trend lines over time,
- and compact summary charts inside dashboards.

A simple example:

```html
<basis core="chart"
       run="atclient"
       datamembername="dashboard.sales"
       chartType="bar"
       x="month"
       y="amount"
       chartTitle="Monthly Sales"
       grid="true"
       legend="false">
</basis>
```

In practical terms, this means:

- `datamembername` tells BasisCore where the rows come from,
- `chartType` selects the renderer,
- `x`, `y`, and sometimes `group` tell the renderer which columns to use,
- and extra attributes such as `legend`, `hover`, `grid`, and `chartStyle` modify the output.

---

## The most important correction: `chart` is not a generic “pass any config object” wrapper

A common first assumption is that BasisCore charts behave like a typical chart library wrapper where you pass one full JSON configuration object and the component takes care of the rest.

That is **not** how the validated v2.39.6 implementation works.

The actual command has a more opinionated structure:

- chart type is selected by `chartType`,
- axis/group fields are selected by dedicated attributes such as `x`, `y`, and `group`,
- style is assembled from a **default style object**, then optionally merged with `chartStyle`,
- then optionally overridden again by any `style_*` attributes on the element,
- and finally interpreted by the chart-type-specific rendering class.

That means `chart` is configurable, but not arbitrary.

You should think of it as:

1. **a fixed command contract**,
2. **plus typed options**,
3. **plus JavaScript-evaluated style/content extensions**.

This distinction matters because it affects how you debug problems.

If a chart does not behave correctly, the cause is usually one of these:

- wrong `chartType`,
- wrong field names for `x`, `y`, or `group`,
- unsuitable data shape for the selected chart type,
- invalid `chartStyle` expression,
- missing required values for the selected renderer,
- or assumptions carried over from another chart library.

---

## The practical mental model

Think of the display commands like this:

- [`print`](./02-01-print.md) renders tabular or repeated data as HTML.
- [`list`](./02-02-list.md) renders sequential records with list-oriented templates.
- [`view`](./02-03-view.md) renders grouped flat rows into master/detail output.
- [`tree`](./02-04-tree.md) renders parent-child hierarchies from flat rows.
- `chart` renders rows as **SVG-based visual output**.

So if your problem is:

- “show rows as cards or lines” → use `print` or `list`
- “show grouped detail sections” → use `view`
- “show a nested hierarchy” → use `tree`
- “show visual comparisons, trends, proportions, or stages” → use `chart`

This is important because charts should not replace good HTML rendering when the user actually needs exact textual detail.

Use charts when visual comparison helps more than raw rows.

---

## What the validated v2.39.6 source confirms

The shipped TypeScript client source shows the following about `chart`:

- `ChartComponent` extends `SourceBaseComponent`, so it is a real source-backed command.
- It uses **D3** internally.
- It supports exactly **six chart types**:
  - `bar`
  - `stacked`
  - `line`
  - `funnel`
  - `donut`
  - `halfdonut`
- It starts from a built-in default style object.
- It evaluates `chartStyle` and `chartContent` through runtime JavaScript evaluation.
- It supports direct `style_*` element attributes that override merged style values.
- It creates an SVG dynamically.
- It builds a chart manager object depending on `chartType`.
- It calls:
  - `renderChart()`
  - then `applyFeatures()`
- It injects the resulting SVG into the command output.

This sequence is useful to understand because many visual issues are not data-source issues.

Sometimes the data is fine, but:

- the chart renderer selected is wrong,
- the renderer expects a grouped structure and you are not providing `group`,
- the `chartStyle` expression fails,
- or a chart feature such as legend, hover, or axis labeling is incompatible with the chosen data shape.

---

## Supported chart types

The command supports these six renderers in v2.39.6:

| `chartType` | Purpose | Typical use case |
|---|---|---|
| `bar` | grouped or simple bar chart | comparisons across categories or periods |
| `stacked` | stacked bar-like total composition chart | part-of-total across multiple groups |
| `line` | line chart | trends over time or ordered sequences |
| `funnel` | funnel chart made from trapezoids | stages such as leads → qualified → won |
| `donut` | full donut chart | proportion and category share |
| `halfdonut` | semi-circle donut chart | compact dashboard KPI distribution |

A practical rule of thumb:

- Use `bar` when categories should be easy to compare visually.
- Use `line` when sequence and trend matter more than discrete comparison.
- Use `donut` or `halfdonut` when the main question is share or composition.
- Use `funnel` when the data represents ordered stages with decreasing progression.
- Use `stacked` when you want to show how a total is composed.

---

## The attributes that matter most

The short reference lists the main chart attributes, but the validated source gives a more complete practical picture.

| Attribute | Purpose |
|---|---|
| `datamembername` | selects the source member to visualize |
| `chartType` | selects one of the six renderers |
| `x` | X-axis or X-field |
| `y` | Y-axis or numeric value field |
| `group` | grouping/category field |
| `chartTitle` | chart title text |
| `axisLabel` | toggles axis labels or in-chart labels depending on chart type |
| `grid` | enables grid lines where supported |
| `legend` | enables legend output |
| `horizontal` | changes orientation for bar and stacked charts |
| `hover` | enables hover tooltip behavior |
| `chartContent` | HTML content for donut/halfdonut center area |
| `chartStyle` | JavaScript expression that returns a style object |
| `onLabelClick` | callback used by line chart axis label interaction |
| `isStringLineChart` | makes line chart X scale use string values instead of numeric extent |
| `run` | client/server execution mode |

In addition to the above, the validated source also supports a lesser-known pattern:

| Attribute pattern | Purpose |
|---|---|
| `style_width`, `style_height`, `style_marginX`, etc. | overrides an individual style key directly on the chart element |

This is important because there are effectively **three style layers**:

1. built-in defaults,
2. `chartStyle` object,
3. `style_*` element attributes.

The later layers override the earlier ones.

---

## Understanding `datamembername`

Like other display commands, `chart` starts with a source member.

```html
<basis core="chart"
       datamembername="analytics.sales"
       chartType="bar"
       x="month"
       y="amount"
       run="atclient">
</basis>
```

If `datamembername` is wrong, the chart has nothing to render.

When a chart does not appear, the first questions should usually be:

- does the source exist,
- is the member name correct,
- do the rows actually contain the columns referenced by `x`, `y`, and `group`,
- and are numeric fields really numeric enough for the selected D3 scales.

Related chapters:

- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`02-09-inlinesource.md`](./02-09-inlinesource.md)
- [`02-11-api.md`](./02-11-api.md)

---

## Understanding `chartType`

`chartType` is required in practice.

```html
<basis core="chart"
       datamembername="dashboard.sales"
       chartType="bar"
       x="month"
       y="amount"
       run="atclient">
</basis>
```

Internally, BasisCore switches on `chartType` and creates one of the chart manager classes.

If `chartType` is unsupported, the source code throws an error.

So use only the validated values:

- `bar`
- `stacked`
- `line`
- `funnel`
- `donut`
- `halfdonut`

This means `chartType="pie"` or `chartType="area"` or other guessed values will not work in v2.39.6.

---

## Understanding `x`, `y`, and `group`

These are not decorative attributes. They tell the renderer how to interpret your rows.

### `y`

`y` is the most important numeric value field across almost all chart types.

Examples:

```html
y="amount"
y="count"
y="revenue"
y="users"
```

### `x`

`x` is used where an X dimension exists clearly, especially:

- bar charts,
- line charts.

Examples:

```html
x="month"
x="day"
x="quarter"
```

### `group`

`group` represents the grouping/category series dimension.

Examples:

```html
group="region"
group="product"
group="stage"
group="category"
```

But the exact meaning changes slightly by chart type:

- in `bar`, `group` can define grouped bar clusters,
- in `line`, `group` defines multiple lines,
- in `donut` and `halfdonut`, `group` is the category label,
- in `funnel`, `group` is the stage title,
- in `stacked`, `group` becomes the segment label.

That means the same attribute name is reused conceptually, but not always identically.

---

## Data expectations by chart type

One of the easiest mistakes is reusing the same dataset for every chart without thinking about chart semantics.

### 1. `bar`

Best for rows that can be compared by category or group.

Simple shape:

```javascript
[
  { month: "Jan", amount: 120 },
  { month: "Feb", amount: 150 },
  { month: "Mar", amount: 90 }
]
```

Grouped shape:

```javascript
[
  { region: "East", month: "Jan", amount: 120 },
  { region: "East", month: "Feb", amount: 150 },
  { region: "West", month: "Jan", amount: 90 },
  { region: "West", month: "Feb", amount: 110 }
]
```

Typical markup:

```html
<basis core="chart"
       run="atclient"
       datamembername="sales.monthly"
       chartType="bar"
       x="month"
       y="amount"
       group="region"
       legend="true"
       grid="true">
</basis>
```

### 2. `stacked`

Best when the question is “how is the total composed?” rather than “which isolated bar is larger?”

Example shape:

```javascript
[
  { stage: "Qualified", count: 70 },
  { stage: "Proposal", count: 40 },
  { stage: "Won", count: 12 }
]
```

Typical markup:

```html
<basis core="chart"
       run="atclient"
       datamembername="crm.pipeline"
       chartType="stacked"
       group="stage"
       y="count"
       axisLabel="true"
       legend="true">
</basis>
```

### 3. `line`

Best when order matters and the series is inherently sequential.

Numeric X example:

```javascript
[
  { dayIndex: 1, users: 120 },
  { dayIndex: 2, users: 135 },
  { dayIndex: 3, users: 160 }
]
```

String X example:

```javascript
[
  { day: "Mon", users: 120 },
  { day: "Tue", users: 135 },
  { day: "Wed", users: 160 }
]
```

Typical markup:

```html
<basis core="chart"
       run="atclient"
       datamembername="traffic.weekly"
       chartType="line"
       x="day"
       y="users"
       isStringLineChart="true"
       axisLabel="true"
       grid="true">
</basis>
```

### 4. `funnel`

Best for stage-based narrowing processes.

Example shape:

```javascript
[
  { stage: "Visited", count: 1200 },
  { stage: "Signed Up", count: 350 },
  { stage: "Activated", count: 140 },
  { stage: "Paid", count: 45 }
]
```

Typical markup:

```html
<basis core="chart"
       run="atclient"
       datamembername="growth.funnel"
       chartType="funnel"
       group="stage"
       y="count"
       axisLabel="true"
       legend="true">
</basis>
```

### 5. `donut`

Best for proportion/distribution.

Example shape:

```javascript
[
  { category: "Support", count: 22 },
  { category: "Sales", count: 15 },
  { category: "Billing", count: 7 }
]
```

Typical markup:

```html
<basis core="chart"
       run="atclient"
       datamembername="tickets.byType"
       chartType="donut"
       group="category"
       y="count"
       legend="true">
</basis>
```

### 6. `halfdonut`

Best when dashboard space is limited or the visual is placed above KPI content.

Example shape:

```javascript
[
  { category: "Used", value: 68 },
  { category: "Free", value: 32 }
]
```

Typical markup:

```html
<basis core="chart"
       run="atclient"
       datamembername="license.usage"
       chartType="halfdonut"
       group="category"
       y="value"
       legend="true">
</basis>
```

---

## Built-in default style

The validated v2.39.6 client source starts with a default style object similar to this conceptual shape:

```javascript
{
  width: 800,
  height: 400,
  marginX: 40,
  marginY: 40,
  backgroundColor: "#fff",
  textColor: "#000",
  opacity: 1,
  color: ["#004B85", "#FF7A00", "#00A693", "#B40020"]
}
```

This matters because even if you do not set `chartStyle`, you are still not starting from “no style.”

You are starting from a real default.

That default affects:

- canvas size,
- inner drawing area,
- spacing,
- background,
- default text color,
- default series colors,
- and hover/legend visual appearance.

---

## Understanding `chartStyle`

`chartStyle` is one of the most powerful attributes in the command.

A practical example:

```html
<basis core="chart"
       run="atclient"
       datamembername="sales.byMonth"
       chartType="bar"
       x="month"
       y="amount"
       chartStyle="{ width: 640, height: 320, backgroundColor: '#fafafa' }">
</basis>
```

Conceptually, this looks like a JSON object, but in the validated source it is handled as a **JavaScript expression**, not as a strict JSON parser.

That means you should think about `chartStyle` as:

> “markup-provided JavaScript that returns a style object.”

This has two practical consequences:

1. syntax errors matter immediately,
2. you should keep the expression simple and predictable.

For maintainability, use plain object literals instead of clever expressions.

Good:

```html
chartStyle="{ width: 700, height: 320, opacity: 0.9 }"
```

Risky:

```html
chartStyle="window.someComplicatedFunctionReturningStyles()"
```

Possible, but harder to debug.

---

## Style fields you can realistically use

From the validated source and type definitions, the practical style surface includes the following base fields.

| Style field | Purpose |
|---|---|
| `width` | SVG inner drawing width |
| `height` | SVG inner drawing height |
| `marginX` | horizontal chart margin |
| `marginY` | vertical chart margin |
| `backgroundColor` | chart background color |
| `textColor` | text color |
| `opacity` | series opacity |
| `color` | array of series colors |

Additional style fields are chart-type-specific.

### For line charts

| Style field | Purpose |
|---|---|
| `curveTension` | cardinal curve tension |
| `thickness` | line width |

### For stacked charts

| Style field | Purpose |
|---|---|
| `thickness` | thickness of the stacked bar shape |

### For funnel charts

| Style field | Purpose |
|---|---|
| `innerPadding` | vertical gap/padding between funnel stages |

### For donut / halfdonut charts

| Style field | Purpose |
|---|---|
| `innerRadiusDistance` | donut inner radius offset |
| `outerRadiusDistance` | outer radius offset |
| `cornerRadius` | rounded arc corners |
| `padAngel` | arc gap/padding angle |

Note the spelling in the source is `padAngel`, not `padAngle`.

That spelling should be treated as part of the command contract in v2.39.6.

---

## Understanding `style_*` overrides

A lesser-known but very practical feature in the validated source is that the chart command scans element attributes whose names start with `style_`.

That means this kind of markup is valid conceptually in v2.39.6:

```html
<basis core="chart"
       run="atclient"
       datamembername="sales.byMonth"
       chartType="bar"
       x="month"
       y="amount"
       style_width="720"
       style_height="280"
       style_backgroundColor="#ffffff">
</basis>
```

This matters because it gives you two ways to style:

- one combined object via `chartStyle`,
- or isolated direct overrides via `style_*` attributes.

A practical convention is:

- use `chartStyle` when most style lives together,
- use `style_*` when one or two values must be overridden locally.

---

## Understanding `chartContent`

`chartContent` is primarily useful for chart types that have a center area, especially:

- `donut`
- `halfdonut`

Example:

```html
<basis core="chart"
       run="atclient"
       datamembername="license.usage"
       chartType="donut"
       group="category"
       y="value"
       chartContent="'<div style=\"display:flex;align-items:center;justify-content:center;height:100%;font-weight:bold\">68%</div>'">
</basis>
```

In the shipped implementation, `chartContent` is evaluated as JavaScript and then inserted into a `foreignObject` block in the donut center region.

That means it is powerful, but it also means you should be careful:

- keep the content simple,
- avoid depending on fragile global state,
- and remember that `foreignObject` is HTML embedded inside SVG.

Good uses:

- summary value,
- KPI label,
- short status,
- centered metric,
- compact HTML badge.

Poor uses:

- large layout trees,
- heavy interactive UI,
- complex nested app components.

---

## Understanding `legend`

`legend="true"` tells the command to generate a legend block when the selected chart type supports it meaningfully.

Example:

```html
legend="true"
```

In the validated source, legend output is generated using `foreignObject` blocks and small colored rectangles.

Practical implications:

- legend increases final chart height,
- legend layout depends on data length and chart width,
- long category names can become visually cramped,
- and charts with many categories may need a wider chart area or simplified labels.

A good rule:

- use legend when categories are few and meaningful,
- avoid legend overload for highly fragmented datasets.

---

## Understanding `hover`

`hover="true"` enables tooltip-like behavior.

Example:

```html
hover="true"
```

The validated source shows a tooltip `div` being created and appended to the page body.

The tooltip is populated from attributes such as:

- `title`,
- `stroke`,
- current pointer position.

This is useful, but also reveals an implementation detail:

- the hover layer is not a full chart analytics system,
- it is a lightweight visual tooltip behavior.

That means it works best when:

- your labels are meaningful,
- your `group` or `x` titles are readable,
- and the chart is used inside normal desktop-style page layouts.

If hover output is weak, the problem is often not the tooltip itself.

It is usually the fact that the chart elements do not have good semantic titles because the data fields are not chosen well.

---

## Understanding `grid`

`grid="true"` enables grid lines for supported cartesian charts such as:

- `bar`
- `line`

Example:

```html
grid="true"
```

This is useful when the user needs more precise visual reading of values.

Use grid when:

- values need comparison across the axis,
- the chart is analytical rather than decorative,
- or a dashboard user needs stronger positional reference.

Avoid grid when:

- the chart is small,
- the visual needs to stay minimal,
- or the dataset is already easy to read without it.

---

## Understanding `axisLabel`

`axisLabel` does not mean exactly the same thing for every renderer.

That is an important implementation detail.

### In cartesian charts

For charts like `bar` and `line`, `axisLabel` generally leads to visible axis labeling behavior.

### In donut / halfdonut

It places text labels inside or on the arc geometry.

### In funnel

It writes label/value text into the funnel stage area.

### In stacked

It can show percentages or value-oriented text depending on orientation.

So the right mental model is:

> `axisLabel` means “turn on the chart’s built-in textual annotation mode,” not necessarily literal axis-only text.

That is why you should always test `axisLabel` against the actual chart type you are using.

---

## Understanding `horizontal`

`horizontal="true"` matters for chart types that support orientation changes.

In practice, that means especially:

- `bar`
- `stacked`

Use horizontal orientation when:

- labels are long,
- categories are text-heavy,
- width is more available than height,
- or the visual should read like a ranked list.

Use vertical orientation when:

- the visual is time-oriented,
- category labels are short,
- or standard vertical comparison is more natural.

Example:

```html
<basis core="chart"
       run="atclient"
       datamembername="sales.byRegion"
       chartType="bar"
       group="region"
       x="month"
       y="amount"
       horizontal="true">
</basis>
```

---

## Understanding `isStringLineChart`

This is a very important v2.39.6-specific detail.

In the validated line chart source:

- when `isStringLineChart` is not true, the X scale is treated as numeric and built from `d3.extent(...)`,
- when `isStringLineChart="true"`, the X scale uses `scalePoint()` and treats X values as discrete labels.

That means this attribute is necessary when your line chart X field contains values such as:

- `Mon`, `Tue`, `Wed`
- `Q1`, `Q2`, `Q3`
- `Jan`, `Feb`, `Mar`
- or any other non-numeric sequence labels.

Example:

```html
<basis core="chart"
       run="atclient"
       datamembername="traffic.week"
       chartType="line"
       x="day"
       y="users"
       isStringLineChart="true">
</basis>
```

If you forget this and your X values are strings, the line chart can behave incorrectly because the numeric extent path is not the right interpretation.

---

## Understanding `onLabelClick`

`onLabelClick` is one of the more advanced chart hooks.

The validated source shows this being used in the line chart axis label behavior.

Practical example:

```html
<script>
  function handleLineLabelClick(eventArgs, matchedRow) {
    console.log("Clicked tick:", eventArgs);
    console.log("Matched row:", matchedRow);
  }
</script>

<basis core="chart"
       run="atclient"
       datamembername="traffic.week"
       chartType="line"
       x="day"
       y="users"
       group="series"
       axisLabel="true"
       onLabelClick="handleLineLabelClick">
</basis>
```

Use this only when you genuinely need chart-driven interaction, such as:

- drill-down,
- synchronized filtering,
- opening a detail panel,
- or routing to another UI section.

Do not add it by default if the chart is only informational.

---

## Minimal working examples

### Example 1 — simple bar chart

```html
<script>
  const host = {
    sources: {
      "dashboard.sales": [
        { month: "Jan", amount: 120 },
        { month: "Feb", amount: 180 },
        { month: "Mar", amount: 95 }
      ]
    }
  };
</script>

<basis core="chart"
       run="atclient"
       datamembername="dashboard.sales"
       chartType="bar"
       x="month"
       y="amount"
       chartTitle="Monthly Sales"
       axisLabel="true"
       grid="true">
</basis>
```

### Example 2 — grouped bar chart

```html
<script>
  const host = {
    sources: {
      "dashboard.regionSales": [
        { region: "East", month: "Jan", amount: 120 },
        { region: "East", month: "Feb", amount: 140 },
        { region: "West", month: "Jan", amount: 100 },
        { region: "West", month: "Feb", amount: 130 }
      ]
    }
  };
</script>

<basis core="chart"
       run="atclient"
       datamembername="dashboard.regionSales"
       chartType="bar"
       group="region"
       x="month"
       y="amount"
       legend="true"
       grid="true">
</basis>
```

### Example 3 — line chart with string X labels

```html
<script>
  const host = {
    sources: {
      "traffic.week": [
        { day: "Mon", users: 120 },
        { day: "Tue", users: 160 },
        { day: "Wed", users: 145 },
        { day: "Thu", users: 190 },
        { day: "Fri", users: 210 }
      ]
    }
  };
</script>

<basis core="chart"
       run="atclient"
       datamembername="traffic.week"
       chartType="line"
       x="day"
       y="users"
       isStringLineChart="true"
       axisLabel="true"
       grid="true"
       chartTitle="Weekly Active Users">
</basis>
```

### Example 4 — donut chart with center content

```html
<script>
  const host = {
    sources: {
      "tickets.byType": [
        { category: "Support", count: 22 },
        { category: "Sales", count: 15 },
        { category: "Billing", count: 7 }
      ]
    }
  };
</script>

<basis core="chart"
       run="atclient"
       datamembername="tickets.byType"
       chartType="donut"
       group="category"
       y="count"
       legend="true"
       chartStyle="{ width: 420, height: 320, innerRadiusDistance: 90 }"
       chartContent="'<div style=\"display:flex;align-items:center;justify-content:center;height:100%;font-size:24px;font-weight:700\">44</div>'">
</basis>
```

### Example 5 — funnel chart

```html
<script>
  const host = {
    sources: {
      "growth.funnel": [
        { stage: "Visited", count: 1200 },
        { stage: "Signed Up", count: 350 },
        { stage: "Activated", count: 140 },
        { stage: "Paid", count: 45 }
      ]
    }
  };
</script>

<basis core="chart"
       run="atclient"
       datamembername="growth.funnel"
       chartType="funnel"
       group="stage"
       y="count"
       axisLabel="true"
       legend="true"
       chartStyle="{ width: 500, height: 360, innerPadding: 0.08 }">
</basis>
```

---

## How the render flow works in practice

A useful debugging mental model is the actual high-level render sequence:

1. BasisCore resolves the source rows.
2. The command reads chart attributes.
3. It evaluates `chartStyle`.
4. It merges the result with built-in defaults.
5. It applies any `style_*` attribute overrides.
6. It evaluates `chartContent` if present.
7. It builds a chart settings object.
8. It creates the SVG container.
9. It selects the chart manager based on `chartType`.
10. It calls `renderChart()`.
11. It calls `applyFeatures()`.
12. It injects the final SVG into the command output.

This helps because when something fails, you can ask:

- Did the source resolve?
- Did attribute parsing succeed?
- Did style evaluation succeed?
- Did the chart manager chosen by `chartType` match the data shape?
- Did features such as legend, hover, or labels add clutter or errors?

---

## Debugging checklist

When a chart does not render or looks wrong, check these in order.

### 1. Verify the source exists

Make sure `datamembername` is correct and the source actually contains rows.

### 2. Verify field names

Check whether `x`, `y`, and `group` match the actual property names in the source rows.

### 3. Verify numeric fields

For chart types that rely on numeric scales, the `y` field should behave like numeric data.

### 4. Verify the chosen chart type

Some data shapes are appropriate for one chart type and awkward for another.

### 5. Simplify styling

Temporarily remove `chartStyle`, `chartContent`, and `style_*` overrides to confirm the base renderer works.

### 6. Turn features off one by one

Temporarily disable:

- `legend`
- `hover`
- `grid`
- `axisLabel`

This isolates whether the visual issue comes from rendering or from optional features.

### 7. For line charts, check `isStringLineChart`

If the X values are strings, forgetting this attribute is a common cause of broken interpretation.

### 8. Keep `chartStyle` simple

If the style expression is too clever, replace it with a plain object literal during debugging.

---

## Practical design advice

### Prefer readable labels over decorative complexity

A chart is only useful when a human can understand it quickly.

### Choose the chart type based on the question, not on aesthetics

Ask what the user needs to understand:

- comparison,
- trend,
- composition,
- sequence,
- stage drop-off.

Then choose the chart accordingly.

### Keep legends small and meaningful

If there are too many categories, the chart may need a different design rather than a bigger legend.

### Use `chartContent` sparingly

It works best as a concise summary, not as a mini-application inside SVG.

### Be careful with too many optional features at once

A chart with title, grid, labels, legend, hover, and center content can quickly become overloaded.

Start simple.

Then add only the features that improve comprehension.

---

## When not to use `chart`

Do not use `chart` just because the data is numeric.

Prefer normal HTML rendering when:

- exact values matter more than comparison,
- accessibility or text scanning is the priority,
- the dataset is small enough to read directly,
- or the user needs detailed per-row actions.

Charts are excellent at summarizing patterns.

They are not always the best tool for precise operational workflows.

---

## Relationship to the deeper chart chapter

This file explains the `chart` **command** as part of the command system.

For the lower-level chart component view, see:

- [`12-chart-component.md`](./12-chart-component.md)

That companion chapter is where the component-centric view belongs.

This chapter is intentionally focused on the developer-facing command contract and practical implementation usage.

---

## Cross-references

Related chapters:

- [`02-00-core-commands-overview.md`](./02-00-core-commands-overview.md)
- [`02-01-print.md`](./02-01-print.md)
- [`02-02-list.md`](./02-02-list.md)
- [`02-03-view.md`](./02-03-view.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`04-run-modes.md`](./04-run-modes.md)
- [`06-host-configuration.md`](./06-host-configuration.md)
- [`07-builtin-sources.md`](./07-builtin-sources.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`12-chart-component.md`](./12-chart-component.md)

---

## Final takeaway

The `chart` command in BasisCore v2.39.6 is best understood as a **data-to-visual bridge built on top of BasisCore sources and D3 renderers**.

It is not a fully open-ended chart engine, and it is not just a decorative widget.

It works best when you:

- choose the chart type deliberately,
- match the data shape to the renderer,
- keep style explicit and predictable,
- use optional features only when they improve understanding,
- and debug the command as a structured pipeline rather than as a mystery SVG generator.

When used that way, `chart` becomes a practical and maintainable tool for dashboard and analytics-oriented BasisCore pages.
