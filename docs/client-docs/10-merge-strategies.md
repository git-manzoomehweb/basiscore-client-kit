# §10 — Merge Strategies

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §10 Merge Strategies](./BasisCore-Complete-Reference-v2.39.6.md#10-merge-strategies-for-bc-merge--source-options)

This chapter explains **how source merging actually works in BasisCore Client v2.39.6, where merge rules are applied, which merge behaviors are clearly verified in the inspected source, how `bc-merge`, `keyFieldName`, and `statusFieldName` change runtime updates, why `replace` and `append` are the two verified repository-level strategies, and how to reason correctly about related concepts such as inline-source joins and row-status-driven updates**.

For medium-to-advanced JavaScript developers, merge behavior is one of the most practical parts of the runtime.
It determines whether a new source publication:

- replaces an entire source,
- appends new rows,
- updates existing rows,
- removes rows,
- or simply behaves like a fresh data snapshot.

This chapter connects closely to:

- [`02-09-inlinesource.md`](./02-09-inlinesource.md)
- [`02-10-dbsource.md`](./02-10-dbsource.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-12-cookie.md`](./02-12-cookie.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`02-17-input.md`](./02-17-input.md)
- [`02-18-select.md`](./02-18-select.md)
- [`02-19-form.md`](./02-19-form.md)
- [`05-bc-attributes.md`](./05-bc-attributes.md)
- [`07-builtin-sources.md`](./07-builtin-sources.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)

---

## The most important clarification first

The reverse-engineered master reference lists four values in the broader conceptual area around merging:

- `replace`
- `append`
- `push`
- `join`

However, the **uploaded v2.39.6 client source code** clearly verifies only the following **repository-level source merge enum**:

```typescript
export enum MergeType {
  replace,
  append,
}
```

That distinction matters.

In the inspected client code:

- **`replace`** is a verified source merge strategy.
- **`append`** is a verified source merge strategy.
- **`join`** is a verified **inline-source member format**, not a repository merge enum.
- **`push`** is mentioned in the reverse-engineered reference, but it is **not verified in the uploaded TypeScript source for v2.39.6** as a repository merge mode.

So for this documentation pack, the safest and most accurate conclusion is:

> **BasisCore Client v2.39.6, as verified from the uploaded client source, supports `replace` and `append` as the concrete runtime merge strategies for sources.**

Everything else should be documented under its own subsystem, not mixed into repository merge semantics.

---

## Where merge behavior is defined

Three places matter most:

1. **`Source.ts`** — stores merge-related metadata on each source.
2. **`Repository.ts`** — applies the actual merge behavior when a source is set.
3. **HTML / command publishers** — provide merge-related options such as `bc-merge`, `bc-keyField`, and `bc-statusField`.

In practical terms:

- publishers describe **how** the new data should be merged,
- the repository decides **what to do** with the current source,
- and renderable components react to the resulting updated source.

---

## Where merge options come from

A source can carry these merge-related options:

```typescript
{
  mergeType?: MergeType;
  keyFieldName?: string;
  statusFieldName?: string;
  extra?: any;
}
```

You typically provide them through one of these paths:

### 1. JavaScript publication

```javascript
context.setAsSource("products.list", rows, {
  mergeType: basiscore.MergeType.append,
  keyFieldName: "id",
  statusFieldName: "status"
});
```

or:

```javascript
$bc.setSource("products.list", rows, {
  mergeType: basiscore.MergeType.replace
});
```

### 2. HTML `bc-*` attributes

```html
<input
  bc-triggers="change"
  bc-name="products.list"
  bc-merge="append"
  bc-keyField="id"
  bc-statusField="status" />
```

### 3. Indirectly through components that publish sources

Some commands or HTML-backed components construct a `Source` internally and pass merge options with it.
The `form`, `input`, and `select` families are especially relevant here.

---

## The verified merge strategies

## `replace`

`replace` is the default merge behavior.
If no merge type is supplied, the `Source` constructor falls back to `MergeType.replace`.

### Mental model

Treat the new source as the new truth.
Any previous rows of the same source id are replaced as a full snapshot.

### Typical use cases

Use `replace` when:

- you fetched a fresh API result,
- you want to overwrite stale UI state,
- you are publishing a full filter result,
- or your source represents the entire current state of a dataset.

### Example

```javascript
$bc.setSource("products.list", [
  { id: 1, title: "Keyboard" },
  { id: 2, title: "Mouse" }
], {
  mergeType: basiscore.MergeType.replace
});
```

If `products.list` already existed with 20 rows, those rows are replaced by these 2 rows.

---

## `append`

`append` is the second verified merge strategy.
Its behavior depends on whether key metadata is available.

### Mental model

`append` means:

- **concatenate rows** when no reliable key/update metadata is available,
- or **perform row-level add/edit/delete behavior** when both key and status metadata are present.

That means `append` is more powerful than its name suggests.
In the inspected repository code, it is not just “push new rows to the end.”
It can also act like an incremental synchronization mechanism.

---

## How `replace` works internally

When a new source arrives with `mergeType == replace`, the repository does this:

- if the source does not exist yet → store it,
- if it already exists → call `oldSource.replace(newSource)`.

This is a whole-source replacement.

The replacement implementation updates:

- rows,
- row versions,
- merge type,
- key field name,
- status field name,
- and extra metadata.

### Practical implication

A renderable component bound to the source will see the source as updated in place, but its row collection may be fully replaced.
So if you hold references to old row objects in your own custom JavaScript, do not assume those references remain valid after a replace operation.

---

## How `append` works internally

In the inspected repository implementation, `append` has two paths.

### Path A — append without key-based upsert

If the old source exists but **either side lacks a key field**, the repository simply adds the incoming rows:

```typescript
oldSource.addRows(newSource.rows);
```

### What this means

- no duplicate checking,
- no update matching,
- no delete semantics,
- just row concatenation.

### Example

```javascript
$bc.setSource("logs.events", [
  { message: "connected" },
  { message: "subscribed" }
], {
  mergeType: basiscore.MergeType.append
});
```

Later:

```javascript
$bc.setSource("logs.events", [
  { message: "heartbeat" }
], {
  mergeType: basiscore.MergeType.append
});
```

The resulting source becomes three rows.

This is ideal for:

- event logs,
- audit trails,
- live feeds,
- chat-like accumulation,
- and any case where duplicates are acceptable or expected.

---

## Path B — append with key-based row processing

If both the new source and the existing source have a `keyFieldName`, the repository switches to row-level behavior.

For each incoming row it computes:

- the row key from `keyFieldName`,
- the row status from `statusFieldName`,
- or `added` if no status field is provided.

Then it applies one of three actions.

### 1. Added

If row status is `added`, the row is appended.

### 2. Edited

If row status is `edited`, the repository finds the matching old row by key and replaces that row.

### 3. Deleted

If row status is `deleted`, the repository finds the matching old row by key and removes it.

This makes `append` behave like an incremental patch stream.

---

## The verified status values

The inspected enum is:

```typescript
export enum DataStatus {
  added = 0,
  edited = 1,
  deleted = 2,
}
```

So if you publish row patches, your status field should carry values compatible with those meanings.

### Example

```javascript
$bc.setSource("users.list", [
  { id: 1, name: "Sara" },
  { id: 2, name: "Omid" }
], {
  mergeType: basiscore.MergeType.replace,
  keyFieldName: "id",
  statusFieldName: "status"
});
```

Now apply an incremental update:

```javascript
$bc.setSource("users.list", [
  { id: 2, name: "Omid A.", status: basiscore.DataStatus.edited },
  { id: 3, name: "Nina", status: basiscore.DataStatus.added },
  { id: 1, status: basiscore.DataStatus.deleted }
], {
  mergeType: basiscore.MergeType.append,
  keyFieldName: "id",
  statusFieldName: "status"
});
```

Expected result:

```javascript
[
  { id: 2, name: "Omid A.", status: 1 },
  { id: 3, name: "Nina", status: 0 }
]
```

The row with `id: 1` is removed.
The row with `id: 2` is replaced.
The row with `id: 3` is added.

---

## Important edge case: edits and deletes only work when the key matches

The repository finds an existing row like this conceptually:

```javascript
oldSource.rows.findIndex(x => x[oldSource.keyFieldName] == newRowKey)
```

If no match is found:

- an `edited` row does nothing,
- a `deleted` row does nothing.

That means append-based patching is tolerant, but also silent.
It does not throw an error when a row cannot be matched.

### Practical implication

If you expected an edit or delete to happen and nothing changed, check these first:

- source id,
- key field name,
- key value type consistency,
- and status field values.

---

## Another important edge case: key-based merging requires keys on both sides

The repository checks:

- `newSource.keyFieldName`
- `oldSource.keyFieldName`

If one side has a key and the other does not, it falls back to raw `addRows(...)` behavior.

So this is not enough:

```javascript
$bc.setSource("orders", patchRows, {
  mergeType: basiscore.MergeType.append,
  keyFieldName: "id",
  statusFieldName: "status"
});
```

if the source was originally created without key metadata.

### Safe pattern

When you want a source to support patch-style append behavior, define its key metadata consistently from the beginning.

---

## `replace` versus `append`: the practical decision rule

Use this quick rule:

### Choose `replace` when

- you are publishing the full current state,
- your backend returns complete snapshots,
- you want to remove stale rows automatically,
- or your UI should exactly mirror the latest payload.

### Choose `append` when

- you are collecting rows over time,
- you are streaming updates,
- you want to preserve previous rows,
- or your backend sends row-level changes rather than full snapshots.

### Summary table

| strategy | best mental model | removes old rows automatically | supports row-level patching | requires keys |
|---|---|---:|---:|---:|
| `replace` | full snapshot | yes | no | no |
| `append` | accumulate or patch | no | yes, when key + status metadata are present | only for patch behavior |

---

## Using `bc-merge` in HTML-driven publishing

For HTML-backed components, merge behavior can be declared directly in markup.

### Example: append from a form-like input flow

```html
<input
  bc-triggers="change"
  bc-name="inventory.items"
  bc-value="[##cms.query.id##]"
  bc-merge="append"
  bc-keyField="id"
  bc-statusField="status" />
```

In the inspected HTML component base class:

- `bc-merge` is read,
- converted from string to enum by lowercasing the value,
- and stored in the `Source` options.

So values such as these are the meaningful ones for the verified client source:

- `replace`
- `append`

### Good practice

Keep `bc-merge` lowercase in your markup:

```html
bc-merge="append"
```

That matches the implementation and keeps examples readable.

---

## Interaction with `form`

The `form` component is especially important here.
It serializes fields into a source, and those rows can then participate in merge logic.

A common advanced pattern is:

1. serialize a form into a source,
2. include `keyFieldName` and `statusFieldName`,
3. publish with `append`,
4. let downstream renderables update incrementally.

This is particularly useful for:

- editable tables,
- in-place record updates,
- master-detail editors,
- and offline/queued client-side edits.

For the full serialization model, see [`02-19-form.md`](./02-19-form.md).

---

## Interaction with renderable components

Renderable components such as:

- `print`,
- `list`,
- `view`,
- and `tree`

consume the final source state after merge.
They do not define merge logic themselves.

That means if a UI behaves unexpectedly, the problem is often upstream:

- wrong merge type,
- wrong key field,
- wrong status field,
- or publishing to the wrong source id.

So when debugging a renderable, always inspect the source update path first.

---

## What `join` really is in this documentation set

Because the reverse-engineered master reference mentions `join`, it is worth stating clearly:

`join` belongs to the **inline-source member system**, not to the verified `MergeType` enum.

### Example of verified join usage

```html
<basis core="inlinesource" name="db" run="atclient">
  <member name="data1">[{"id":1,"name":"Sara"}]</member>
  <member name="data2">[{"studentid":1,"score":18}]</member>
  <member
    name="result"
    format="join"
    lefttblcol="db.data1.id"
    righttblcol="db.data2.studentid"
    jointype="innerjoin" />
</basis>
```

This is documented in the inline-source chapter because it is a data-composition feature, not a repository merge mode.

See [`02-09-inlinesource.md`](./02-09-inlinesource.md).

---

## What about `push`?

The master reference includes `push` in the broader merge vocabulary, but the uploaded v2.39.6 client TypeScript source does **not** verify it as a repository `MergeType` value.

So the responsible documentation position is:

- do **not** present `push` as a confirmed source merge enum for this inspected build,
- do **not** rely on it in new examples for this docs pack,
- and prefer `append` when you want accumulation behavior.

If you encounter older examples or other runtime builds mentioning `push`, treat that as version-specific or bundle-specific until verified against the exact source you are shipping.

---

## Debugging merge behavior

When a source does not update the way you expect, check in this order.

## 1. Confirm the source id

Source ids are normalized to lowercase in the runtime.
Make sure all publishers and consumers refer to the same logical source.

## 2. Confirm the merge type actually being sent

If you omit merge type, it becomes `replace`.
Many “append is not working” problems are actually “append was never set.”

## 3. Confirm key metadata on both the existing source and the incoming source

Patch-style append logic requires key metadata on both sides.
If only the new source has a key field, the runtime may simply append rows instead of updating them.

## 4. Confirm the status field values

If your row carries a custom string such as `"update"` but the runtime expects `edited`, the intended row action may not happen.
In the inspected source, the meaningful enum semantics are `added`, `edited`, and `deleted`.

## 5. Confirm that the existing row can actually be found by key

If the key type changes between payloads, matching may fail silently.
Typical examples:

- old row id is `1` as a number,
- new row id is `"01"` as a string,
- or the wrong key field name is used.

## 6. Use logging patterns

The runtime log output described in [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md) helps confirm whether a source was added or updated and how many rows exist after the operation.

---

## Practical patterns

## Pattern 1 — Full API refresh

```javascript
async function loadProducts() {
  const rows = await fetchProducts();
  $bc.setSource("products.list", rows, {
    mergeType: basiscore.MergeType.replace,
    keyFieldName: "id"
  });
}
```

Use this when your backend gives you the whole list every time.

---

## Pattern 2 — Incremental row updates from WebSocket or callback

```javascript
function onProductPatch(patchRows) {
  $bc.setSource("products.list", patchRows, {
    mergeType: basiscore.MergeType.append,
    keyFieldName: "id",
    statusFieldName: "status"
  });
}
```

Use this when your backend sends small patches instead of snapshots.

---

## Pattern 3 — Audit/event log accumulation

```javascript
function writeLog(message) {
  $bc.setSource("ui.logs", { message, createdAt: new Date().toISOString() }, {
    mergeType: basiscore.MergeType.append
  });
}
```

Use this when you never want previous rows removed automatically.

---

## Pattern 4 — Editable grid backed by row status

```javascript
function saveEditedRow(row) {
  $bc.setSource("customers.grid", {
    ...row,
    status: basiscore.DataStatus.edited
  }, {
    mergeType: basiscore.MergeType.append,
    keyFieldName: "id",
    statusFieldName: "status"
  });
}
```

This is one of the most useful advanced client-side patterns in BasisCore.

---

## Common mistakes

### Mistake 1 — expecting append to overwrite rows without key metadata

Without key metadata on both sides, append just adds rows.
It does not magically detect duplicates.

### Mistake 2 — using replace for live patch streams

If you publish one edited row with `replace`, you may wipe out the whole existing collection.

### Mistake 3 — treating `join` as a source merge type

`join` belongs to inline-source member composition, not repository merge strategy.

### Mistake 4 — relying on `push` without verifying the shipped runtime

For this documentation pack and inspected source, use verified behavior only.

### Mistake 5 — setting `bc-merge="append"` but forgetting `bc-keyField` / `bc-statusField`

This does not break append.
It simply changes it into plain row accumulation instead of patch-style updates.

---

## Recommended guidance for production work

For stable projects, use these conventions.

### For snapshot sources

- default to `replace`
- keep source names stable
- republish the whole dataset when refreshing

### For patch sources

- use `append`
- define `keyFieldName` from the first publication onward
- define `statusFieldName` consistently
- normalize row ids and statuses before publication

### For combined workflows

A very good pattern is:

1. initial load with `replace`
2. subsequent incremental updates with `append`

That gives you a clean baseline plus efficient live updates.

---

## Final takeaway

In verified BasisCore Client v2.39.6 source behavior, merge strategy is simpler and more precise than broad conceptual summaries sometimes suggest.

At the repository level, the practical story is:

- **`replace`** = overwrite the full source snapshot
- **`append`** = either accumulate rows or apply row-level add/edit/delete logic depending on metadata

And the two critical metadata fields are:

- `keyFieldName`
- `statusFieldName`

If you understand those three concepts together, you understand most real-world source update behavior in BasisCore Client.

---

## Suggested next reading

- [`11-component-priority.md`](./11-component-priority.md)
- [`14-call-command.md`](./14-call-command.md)
- [`15-api-command.md`](./15-api-command.md)
- [`16-group-callback-exposer.md`](./16-group-callback-exposer.md)
- [`21-runtime-log-patterns.md`](./21-runtime-log-patterns.md)

