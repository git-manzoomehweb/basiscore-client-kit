# §2.7 — `schemalist` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §2 The 18 Core Commands / Schema & forms](./BasisCore-Complete-Reference-v2.39.6.md#2-the-18-core-commands-ioc-registered)

This chapter explains **what `schemalist` is intended to do, what the inspected v2.39.6 client source actually does, how it differs from `schema`, how `schemaUrl` is used for each answer row, how `<face schemaIds="...">` fits into the design, and where you should be careful because the current source snapshot looks thinner and less mature than the main `schema` engine**.

`schemalist` exists in the client source and is registered as a real command, but it is much smaller than `schema` and appears to be a specialized renderer rather than a full form engine.

That matters, because the correct mental model is not:

> “`schemalist` is just `schema`, but repeated.”

The better mental model is:

> `schemalist` is a **schema-aware answer-list renderer** that takes an array of saved answer objects, resolves the matching question schema for each one, and produces summary-style output for each answer record.

If you need full editable form rendering, use [`02-06-schema.md`](./02-06-schema.md).
If you need to render **multiple answer records as a list**, `schemalist` is the more relevant command.

Related chapters:

- [`02-06-schema.md`](./02-06-schema.md)
- [`02-08-schemauploader.md`](./02-08-schemauploader.md)
- [`02-11-api.md`](./02-11-api.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`13-schema-component.md`](./13-schema-component.md)

---

## What `schemalist` is for

Use `schemalist` when you already have a collection of stored schema answers and want to show them as a **human-readable list**.

Typical scenarios:

- a page that shows previously submitted forms,
- a dashboard of answer records,
- a search result list of schema-based records,
- an archive of completed questionnaires,
- a read-only summary page where each item comes from a different schema version,
- or a list where rendering depends on `schemaId`.

In other words, `schemalist` is about **displaying multiple saved schema objects**, not about collecting or editing data.

---

## The validated mental model from the inspected source

The inspected `SchemaListComponent.ts` for BasisCore Client v2.39.6 does the following:

1. reads `schemaUrl`,
2. waits for the source defined by `datamembername`,
3. treats each row as an `IAnswerSchema` object,
4. calls `SourceMaker.makeAsync(answer, schemaUrl)` for each row,
5. loads the matching schema definition using the current answer’s `schemaId`, `schemaVersion`, and `lid`,
6. iterates the questions of that schema,
7. matches each question to its saved answer property,
8. builds a simplified schema-aware data structure,
9. and renders output for that record.

So the key idea is:

- the source provides **saved answers**,
- `schemaUrl` provides the **question definition**,
- and `schemalist` combines the two to produce readable output.

That is why `schemalist` belongs near `schema`, but it should not be confused with it.

---

## The biggest practical difference from `schema`

`schema` is a **UI compiler for one form instance**.

`schemalist` is a **renderer for many already-saved schema answers**.

A useful comparison:

| Command | Best mental model | Typical use |
|---|---|---|
| `schema` | build a full form from metadata | create, edit, or view one schema-driven record |
| `schemalist` | render many stored schema answers as a list | archives, result lists, summaries, history |

If your page needs a full interactive form with validation and submission, `schema` is the correct tool.
If your page needs a collection of answer records rendered as list items, `schemalist` is the right direction.

---

## Important implementation note: this command looks lightweight and partially mature

The inspected source shows a smaller implementation than many developers would expect.

Two observations are important:

### 1) The source definitely registers a real `schemalist` command

So this is not a fake or placeholder command name.

### 2) The current source snapshot is thinner than the public example suggests

The inspected component creates a `SchemaFaceCollection`, but the shown `renderAnswerAsync()` implementation currently renders `item.title` into a `<div>` and does not visibly call the face collection in the displayed code path.

That means one of the following is true:

- the command is still evolving,
- the inspected source snapshot is incomplete,
- another layer influences rendering in the built runtime,
- or the example contract is ahead of the minimal component body.

So the safest documentation stance is:

- treat `schemalist` as **real and usable**,
- treat `schemaUrl + answer source` as the **core verified behavior**,
- treat `<face schemaIds="...">` as the **intended templating contract**,
- and validate advanced template behavior against your exact build if you rely on it heavily.

This is the honest production-grade conclusion from the inspected source.

---

## Expected input data

The source treats each row of `datamembername` as an `IAnswerSchema`-style object.

A simplified mental model looks like this:

```json
[
  {
    "schemaId": 1161,
    "schemaVersion": 4,
    "lid": 1,
    "usedForId": 1423330,
    "lastUpdate": "2026-04-16T10:15:00",
    "properties": [
      {
        "prpId": 12,
        "answers": [
          {
            "parts": [
              {
                "part": 1,
                "values": [
                  { "value": "John" }
                ]
              }
            ]
          }
        ]
      }
    ]
  }
]
```

From that answer object, `schemalist` loads the matching schema definition and aligns the answer values with the schema’s questions.

---

## How `schemaUrl` is actually used

The inspected `SourceMaker.makeAsync(...)` code builds the schema URL like this conceptually:

```ts
schemaUrl + ?id=<schemaId>&ver=<schemaVersion>&lid=<lid>
```

So `schemaUrl` is not just a static endpoint string.
It becomes the base endpoint used to retrieve the correct question schema for each answer row.

That means your backend endpoint should be ready to return the correct schema when these identifiers are supplied.

A practical example:

```html
<basis core="schemalist"
       run="atclient"
       datamembername="answer.data"
       schemaUrl="/schema/questions">
</basis>
```

For a row with:

- `schemaId = 1161`
- `schemaVersion = 4`
- `lid = 1`

The generated request conceptually becomes:

```text
/schema/questions?id=1161&ver=4&lid=1
```

This is one of the most important real implementation details of the command.

---

## What data is produced internally for each question

The inspected `SourceMaker` creates a per-question data item similar to this shape:

```ts
{
  schemaId: null,
  prpId: question.prpId,
  typeId: question.typeId,
  title: question.title,
  answers: answer.answers.map(
    x => x.parts.map(
      x => x.values.map(
        x => x.value
      )
    )
  )
}
```

So the minimal guaranteed fields exposed by the inspected source are:

- `schemaId`
- `prpId`
- `typeId`
- `title`
- `answers`

And `answers` is a nested array because the original answer structure supports:

- multiple answers,
- multiple parts,
- multiple values per part.

That is why `schemalist` is more than a flat string join.
It is working with structured answer data.

---

## Minimal practical example

This is the safest baseline example based on the real inspected component shape.

```html
<basis core="api"
       url="/schema/answers?id=[##inline.object.id##]"
       method="get"
       run="atclient">
</basis>

<basis core="schemalist"
       datamembername="answer.data"
       run="atclient"
       schemaUrl="/schema/questions">
</basis>

<script>
  const host = {
    sources: {
      "inline.object": [{ id: 1423330 }]
    }
  };
</script>
```

What this does conceptually:

1. load answer rows from `/schema/answers`,
2. pass them into `schemalist`,
3. fetch the matching question schema for each answer row,
4. render list-oriented output.

Use this as the starting point when you want to prove the data flow first.

---

## Face-based example

The client example inside the uploaded source pack uses a `face` block with `schemaIds`:

```html
<basis core="schemalist"
       datamembername="answer.data"
       run="atclient"
       schemaUrl="/schema/questions">
  <face schemaIds="e">
    <div>
      @prp[12].title @type[151].title @prp[40].value() @type[34].value(",")
    </div>
  </face>
</basis>
```

This example is very useful conceptually because it shows the intended design:

- different schema IDs may use different templates,
- and a face can summarize selected properties into one list row.

However, there is an important caution:

> The inspected TypeScript source guarantees the command and its schema-aware loading pipeline, but the richer helper style shown above is not fully obvious from the minimal `SchemaListComponent.ts` body alone.

So use face templates, but validate advanced helper expressions against your exact runtime build.

---

## Safer face example for production exploration

If you want to introduce templating gradually, start with a simpler face that relies only on obvious fields.

```html
<basis core="schemalist"
       datamembername="answer.data"
       run="atclient"
       schemaUrl="/schema/questions">
  <face>
    <div class="schema-list-item">
      <strong>@title</strong>
      <pre>@answers</pre>
    </div>
  </face>
</basis>
```

Then expand only after you confirm the actual template object shape in your runtime.

This is a better production workflow than jumping directly into advanced helper expressions.

---

## Attributes that matter most

The inspected source clearly validates some attributes more strongly than others.

| Attribute | Status | Notes |
|---|---|---|
| `datamembername` | essential | source containing answer rows |
| `schemaUrl` | essential | base URL for loading question schema per answer |
| `run="atclient"` | typical | needed for client-side behavior in most examples |
| `<face schemaIds="...">` | intended templating feature | used by `SchemaFaceCollection` |
| `viewMode` | uncertain / likely legacy in this snapshot | appears in the example, but is not visibly consumed in the inspected `SchemaListComponent.ts` |

So in practical terms, the core reliable contract is:

- `datamembername`
- `schemaUrl`
- optional face templates

Anything beyond that should be tested against the exact runtime you deploy.

---

## What `schemaIds` on `<face>` means

The supporting `SchemaFace.ts` shows that each `<face>` may declare:

```html
<face schemaIds="id1 id2 id3">
  ...template...
</face>
```

The idea is simple:

- if the current data item belongs to one of those schema IDs, that face is used,
- otherwise BasisCore tries the next face,
- and a face without `schemaIds` can act as a fallback template.

This is a strong pattern for multi-schema archives.

For example:

```html
<basis core="schemalist"
       datamembername="answer.data"
       run="atclient"
       schemaUrl="/schema/questions">

  <face schemaIds="invoice purchase-order">
    <div class="doc-row">Business document: @title</div>
  </face>

  <face schemaIds="support-ticket complaint">
    <div class="doc-row">Support item: @title</div>
  </face>

  <face>
    <div class="doc-row">Generic item: @title</div>
  </face>
</basis>
```

That is exactly the kind of usage `schemalist` is meant to support.

---

## When to choose `schemalist` instead of `print`

You might ask:

> Why not just use `print` on the answer source?

The answer is that `print` does not automatically understand the answer-schema relationship.

`schemalist` adds value because it:

- knows the row is an `IAnswerSchema` object,
- knows it must load schema metadata,
- and knows that human-readable output depends on joining answer data with question definitions.

Use `print` when your source is already presentation-ready.
Use `schemalist` when the source is still a **schema answer object** and needs schema-aware interpretation first.

---

## Debugging strategy

Because this command sits between answer data and schema metadata, debugging should happen in layers.

### 1) Verify the answer source first

Check whether `datamembername` really contains rows with:

- `schemaId`
- `schemaVersion`
- `lid`
- `properties`

If these are missing, the schema resolution step will fail or become meaningless.

### 2) Verify the schema endpoint independently

Take one answer row and manually test the generated schema URL.

Example:

```text
/schema/questions?id=1161&ver=4&lid=1
```

If that endpoint does not return the expected schema format, `schemalist` cannot build the question-aware list item.

### 3) Start without complex faces

First make sure the list renders at all.
Then add templating.
Then add schema-specific faces.

### 4) Be careful with undocumented helper syntax

If your face template uses helper expressions like:

```html
@prp[12].value()
```

confirm that behavior against your runtime build instead of assuming it from the example alone.

---

## Practical limitations and honest cautions

Based on the uploaded source pack, these are the safest conclusions:

- `schemalist` is a real command in v2.39.6.
- Its central role is schema-aware list rendering for answer collections.
- `schemaUrl` is resolved per answer row using `schemaId`, `schemaVersion`, and `lid`.
- `<face schemaIds="...">` is clearly part of the intended design.
- The current inspected implementation is lighter and less explicit than `schema`.
- Some advanced template behavior looks implied by examples more than by the minimal component body.

This means `schemalist` is best documented and used as a **specialized read-only renderer**, not as a mature replacement for the full `schema` engine.

---

## Recommended usage pattern

In production projects, the safest approach is:

1. fetch answer rows with `api`,
2. pass them into `schemalist`,
3. keep the first template simple,
4. confirm the actual runtime data shape,
5. then add richer face templates for business-specific summaries.

That workflow keeps your implementation stable even if the command surface is smaller than expected.

---

## Final takeaway

`schemalist` should be understood as a **schema-aware list renderer for saved answer records**.

Its strength is not form editing.
Its strength is that it can take raw schema answer objects, resolve the correct question schema for each one, and turn them into readable list output.

That makes it useful for archives, dashboards, result listings, and history views.

At the same time, the inspected v2.39.6 client source suggests that this command is thinner and less fully exposed than `schema`, so advanced template helpers should be validated against your actual runtime before you depend on them heavily.

That is the most accurate and useful implementation-level understanding of `schemalist` in this version.
