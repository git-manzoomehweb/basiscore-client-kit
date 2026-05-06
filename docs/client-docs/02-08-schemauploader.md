# §2.8 — `schemauploader` Command

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §2 The 18 Core Commands / Schema & forms](./BasisCore-Complete-Reference-v2.39.6.md#2-the-18-core-commands-ioc-registered)

This chapter explains **what `schemauploader` really does in BasisCore Client v2.39.6, what shape of source it expects, how it turns schema answers containing files into a two-step upload pipeline, which attributes are actually used by the inspected source, and which details should be treated with caution because the public examples are slightly ahead of the small component body**.

At first glance, `schemauploader` sounds like “a file uploader related to `schema`.”
That is true, but not precise enough for real implementation work.

The validated client source shows that `schemauploader` is best understood as a **post-processing uploader for schema answers that contain file/blob values**.

Its job is not to render the upload input itself.
The upload UI is created by the [`schema`](./02-06-schema.md) engine and its upload-oriented part controls.

`schemauploader` takes the **answer payload produced by `schema`**, extracts any `File` objects embedded in that payload, posts the answer JSON first, then uploads the binary files in a second step after the server returns a `usedforid`.

That makes the correct mental model this:

> `schemauploader` is a **two-phase answer persistence helper** for schema answers that include file content.

If you need a form, use [`02-06-schema.md`](./02-06-schema.md).
If you need to submit a schema answer with file parts, `schemauploader` is the relevant command.

Related chapters:

- [`02-06-schema.md`](./02-06-schema.md)
- [`02-07-schemalist.md`](./02-07-schemalist.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`13-schema-component.md`](./13-schema-component.md)

---

## What `schemauploader` is for

Use `schemauploader` when a schema-driven form contains one or more upload/blob parts and the final answer must be saved in two phases:

1. **post the answer JSON**,
2. **receive a server-side `usedforid`**,
3. **upload the physical files** associated with that answer.

Typical scenarios:

- a CMS-style form with image upload fields,
- a profile or catalog form with attachments,
- a questionnaire that includes documents or media,
- a schema answer that must be saved as structured JSON first and associated file blobs second,
- or any server contract where file metadata and answer metadata are stored separately.

This command is not intended to replace a generic upload endpoint.
It is specifically designed for **schema answer payloads**.

---

## The validated mental model from the inspected source

The inspected `SchemaUploader.ts` in BasisCore Client v2.39.6 does the following:

1. waits for the source defined by `datamembername`,
2. reads only the **first row** of that source,
3. treats that row either as the answer itself or as a wrapper object whose real answer is in `.data`,
4. scans the answer for values whose `value.content` is a real browser `File`,
5. generates a random `blobid` for each such file,
6. replaces the original `File` object in the JSON answer with that `blobid`,
7. posts the modified JSON answer to `url`,
8. expects the JSON response to contain `usedforid`,
9. uploads each file to `blob` (or falls back to `url` if `blob` is missing),
10. publishes progress/result state into named sources derived from the `name` attribute.

So the most important truth about this command is:

- it is **source-driven**,
- it expects **schema answer objects**,
- it performs **JSON first, files second**,
- and it becomes most useful when paired with `schema`.

---

## The most important practical distinction from `schema`

`schema` builds and collects the form.

`schemauploader` persists the collected answer when that answer contains files.

A simple comparison:

| Command | Best mental model | Typical use |
|---|---|---|
| `schema` | metadata-driven form engine | render, validate, and collect one answer payload |
| `schemauploader` | answer persistence pipeline for file-bearing schema results | post JSON answer and then upload associated files |

This distinction matters because a common mistake is to expect `schemauploader` to create UI, validation, or field logic.
It does not.
It assumes that work has already been done.

---

## The most important source-level behaviors

These are the behaviors that matter most in production and are directly visible in the inspected v2.39.6 client source.

### 1) Only the first row is processed

The implementation uses:

```ts
const complexObject = dataSource.rows[0];
```

That means `schemauploader` is not a batch uploader for multiple rows.
If your source contains more than one row, only the first one is used.

So in real projects, the source bound to `datamembername` should represent **one answer payload**, not a list.

### 2) The command accepts either a direct answer object or a wrapper object

The implementation uses:

```ts
const complexObject = dataSource.rows[0];
const source = complexObject.data ?? complexObject;
```

So both of these shapes are valid:

```json
{ "lid": 1, "properties": [ ... ] }
```

and:

```json
{ "data": { "lid": 1, "properties": [ ... ] }, "extraData": "..." }
```

This is very useful when you need to send extra metadata along with the answer.
The command keeps the **full wrapper object** as the JSON body, but uses `.data` as the logical answer when scanning for files and publishing internal status.

### 3) Only `File`-backed upload values are extracted

A part value is treated as an upload candidate only when this check succeeds:

```ts
partValue?.value?.content instanceof File
```

So `schemauploader` is not scanning for arbitrary strings, URLs, or binary IDs.
It is specifically looking for **actual browser `File` objects** stored inside schema part values.

### 4) `deleted` values are not uploaded

The source extracts file values only from:

- `property.added`
- `property.edited`

It does not scan `deleted` answers for upload tasks.

That makes sense operationally, because deleted items should not require new blob upload.

### 5) The JSON answer is mutated before it is posted

For each file value, the code generates a random `blobid` and then replaces the original file object with that ID:

```ts
partValue.value.content = data.blobid;
```

This is a key architectural detail.

It means the answer JSON sent to `url` does **not** contain the raw `File` object.
Instead, it contains a reference ID that the later blob upload step uses to associate the real file with the answer.

### 6) The second step depends on `usedforid`

After the JSON post, the response is expected to contain:

```json
{ "usedforid": 12345 }
```

If `usedforid` is missing, the command logs an error and cannot complete the file-upload phase.

So from a server-contract point of view, `usedforid` is not optional in any meaningful workflow that includes files.

### 7) `blob` is optional, but only because it falls back to `url`

The upload base URL is resolved like this conceptually:

```ts
const baseUrl = blob ?? url;
```

So if `blob` is omitted, file uploads go to the same endpoint as the JSON answer post.
That may be acceptable in some backends, but many systems keep them separate.

### 8) A scheduler may intercept the upload phase

If a dependency named `scheduler` is registered in the container, the command uses that scheduler’s `startPost(...)` instead of calling `fetch(...)` directly.

This suggests the runtime can support:

- upload progress integration,
- cancelable upload jobs,
- or centralized task handling.

If no scheduler is registered, it simply uploads with plain `fetch`.

---

## Expected input source shape

The answer object is expected to follow the schema result structure used by the `schema` subsystem.
A simplified shape looks like this:

```json
{
  "lid": 1,
  "usedForId": 1423330,
  "properties": [
    {
      "propId": 1201,
      "multi": false,
      "added": [
        {
          "parts": [
            {
              "part": 1,
              "values": [
                {
                  "value": {
                    "name": "avatar.png",
                    "type": "image/png",
                    "size": 18244,
                    "uploadToken": "ABC123",
                    "content": "<File object>"
                  }
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

The important nested path is:

```text
properties[] -> added/edited[] -> parts[] -> values[] -> value.content
```

When `value.content` is a real browser `File`, `schemauploader` extracts it for upload.

---

## How the upload pipeline really works

The implementation is easier to understand when broken into two explicit phases.

### Phase 1 — answer JSON post

`schemauploader` first sends the answer payload to `url` as JSON:

```ts
fetch(url, {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify(complexObject)
})
```

A very important detail:

- the body is `JSON.stringify(complexObject)`,
- not `JSON.stringify(source)`.

So if your source row is a wrapper object such as:

```json
{ "data": { ...answer... }, "extraData": "x" }
```

then the **wrapper** is what gets posted, not just the inner answer.

That can be very useful when the server expects additional metadata.

### Phase 2 — blob upload(s)

After the server returns `usedforid`, each file is uploaded separately using `FormData`.

The upload URL is built conceptually like this:

```text
<blobBaseUrl>
  ?uploadtoken=<uploadToken>
  &blobid=<blobid>
  &prpid=<propId>
  &part=<part>
  &usedforid=<usedforid>
  &lid=<lid>
```

The same values are also appended into the `FormData` body.

So the upload phase carries metadata in **both** places:

- query string,
- and multipart form fields.

That design often makes backend parsing easier and also works with upload schedulers.

---

## The verified attributes and what they actually do

The component reads these attributes from the inspected source.

| Attribute | Real behavior in v2.39.6 |
|---|---|
| `datamembername` | source to watch; only the first row is processed |
| `name` | base name for status sources such as `<name>.uploading` and `<name>.uploaded` |
| `url` | JSON answer POST endpoint |
| `blob` | file-upload endpoint; if missing, falls back to `url` |
| `noCache` | when `true`, adds `pragma: no-cache` and `cache-control: no-cache` to the JSON request |
| `OnProcessing` | can intercept or replace the JSON request/response flow before fetch |
| `OnProcessed` | present as a generic hook in the base class model, but **not explicitly invoked by the inspected `SchemaUploader.ts` implementation** |
| `Content-Type` | token exists in the class, but the inspected implementation still hardcodes JSON post headers as `application/json` |

Two caveats are especially important.

### `Content-Type` caveat

The class reads a `Content-Type` token in the constructor, but the shown implementation does not use that token when sending the JSON request.
Instead, it sends:

```ts
headers: {
  "Content-Type": "application/json"
}
```

So for the inspected v2.39.6 source, you should treat `Content-Type` as **not functionally effective here unless another layer modifies the request**.

### `OnProcessed` caveat

Examples use `OnProcessed="OnProcessed"`, but the inspected `SchemaUploader.ts` does not visibly call `this.onProcessedAsync(...)` after completion.

That means one of these is true:

- the examples were written with a broader convention in mind,
- another layer triggers equivalent behavior,
- or this command simply never wired `OnProcessed` completely in this source snapshot.

So for production work, do not rely on `OnProcessed` here without testing your exact build.
Use the published status sources instead.

---

## The status sources published by `name`

If `name="uploader"`, the command publishes two very useful sources:

### `uploader.uploading`

Published after the JSON answer post succeeds.
Its shape is:

```json
{
  "answer": { ... },
  "postAnswerResult": { ... },
  "fileList": [ ... ]
}
```

This is the point where the answer is accepted and the file phase is about to begin.

### `uploader.uploaded`

Published after all file uploads finish.
Its shape is:

```json
{
  "answer": { ... },
  "postAnswerResult": { ... },
  "fileList": [ ... ],
  "uploadFileResult": [ ... ]
}
```

This is the best state source for completion handling.

If you want to observe upload progress at the application level, these status sources are more reliable than assuming `OnProcessed` will fire.

---

## Minimal working example

This is the safest baseline pattern.
A `schema` command collects the answer, and `schemauploader` submits it.

```html
<button data-btn-add>Save</button>

<basis core="schema"
       run="atclient"
       schemaUrl="/schema/questions/1166"
       displayMode="new"
       button="[data-btn-add]"
       resultSourceId="demo.data">
</basis>

<basis core="schemauploader"
       run="atclient"
       datamembername="demo.data"
       name="uploader"
       url="/blob/answer-json"
       blob="/blob/answer-blob">
</basis>

<basis core="callback"
       run="atclient"
       triggers="demo.data uploader.uploading uploader.uploaded"
       method="onUploaderState">
</basis>

<script>
  function onUploaderState(args) {
    console.log(args.source.id, args.source.rows);
  }
</script>
```

What happens conceptually:

1. the user submits the schema form,
2. `schema` publishes a source named `demo.data`,
3. `schemauploader` reacts to that source,
4. the answer JSON is posted to `/blob/answer-json`,
5. the files are uploaded to `/blob/answer-blob`,
6. `uploader.uploading` and `uploader.uploaded` are published along the way.

---

## Example with a wrapper object

This pattern is directly supported by the inspected source because it uses `complexObject.data ?? complexObject`.

```html
<button data-btn-add>Save</button>

<basis core="schema"
       run="atclient"
       schemaUrl="/schema/questions/1166"
       displayMode="new"
       button="[data-btn-add]"
       resultSourceId="demo.data">
</basis>

<basis core="callback"
       run="atclient"
       triggers="demo.data"
       method="wrapAnswer">
</basis>

<basis core="schemauploader"
       run="atclient"
       datamembername="demo.data-ex"
       name="uploader"
       url="/blob/answer-json"
       blob="/blob/answer-blob">
</basis>

<script>
  function wrapAnswer(args) {
    args.context.setAsSource("demo.data-ex", {
      data: args.source.rows[0],
      extraData: "extra value",
      tenantId: 42
    });
  }
</script>
```

This is useful when the server needs both:

- the schema answer itself,
- and extra metadata that does not belong inside the answer structure.

---

## Example with query-string parameters on the blob endpoint

The official examples included with the uploaded client source show that `blob` may already contain query-string parameters.

```html
<basis core="schemauploader"
       run="atclient"
       datamembername="demo.data"
       name="uploader"
       url="/blob/answer-json"
       blob="/blob/answer-blob?key1=hi&key2=12">
</basis>
```

The implementation correctly appends more parameters using either `?` or `&` depending on whether a query string already exists.

That means preconfigured upload routes like this are supported cleanly.

---

## Server contract expectations

For `schemauploader` to work well, the backend should respect the two-phase contract.

### JSON answer endpoint (`url`)

Expected behavior:

- accepts a JSON body representing the answer or wrapper object,
- stores the answer metadata,
- returns JSON containing at least:

```json
{
  "usedforid": 12345
}
```

Optional fields such as `errorid` and `message` may also be present.

### Blob upload endpoint (`blob`)

Expected behavior:

- accepts `multipart/form-data`,
- accepts metadata such as `blobid`, `uploadtoken`, `usedforid`, `lid`, `prpid`, and `part`,
- receives the actual file as a multipart part named by `file.name`,
- associates that binary file with the already-created answer record.

A simplified pseudo-contract for the file upload looks like this:

```text
POST /blob/answer-blob?uploadtoken=...&blobid=...&prpid=...&part=...&usedforid=...&lid=...
Content-Type: multipart/form-data

form fields:
- blobid
- uploadtoken
- usedforid
- lid
- prpid
- part
- <original file name> = <binary file>
```

---

## How to observe and debug the process

The easiest way to debug `schemauploader` is to watch the three relevant sources:

- the original answer source from `schema`,
- `<name>.uploading`,
- `<name>.uploaded`.

Example:

```html
<basis core="callback"
       run="atclient"
       triggers="demo.data uploader.uploading uploader.uploaded"
       method="debugUpload">
</basis>

<script>
  function debugUpload(args) {
    console.log("trigger:", args.source.id);
    console.log("rows:", args.source.rows);
  }
</script>
```

When debugging, check these questions in order:

1. Was the source in `datamembername` actually published?
2. Does that source contain a first row?
3. Does that row contain a valid answer or a `.data` answer?
4. Are file-bearing values stored as real `File` objects in `value.content`?
5. Did the JSON endpoint return `usedforid`?
6. Did the file endpoint receive multipart form data correctly?
7. Was `name` set so status sources were published?

---

## Common mistakes and how to avoid them

### Mistake 1 — binding `schemauploader` to a list source

Because the command only processes `rows[0]`, this is wrong in practice:

```html
<basis core="schemauploader" datamembername="answers.data"></basis>
```

when `answers.data` is a list of records.

Use a source that represents one answer payload.

### Mistake 2 — assuming the command renders upload UI

The upload input UI belongs to `schema` and its part controls, not to `schemauploader`.

### Mistake 3 — expecting uploads to work without `usedforid`

If the JSON endpoint does not return `usedforid`, the file-upload phase cannot be completed.

### Mistake 4 — omitting `name` and then wondering where the status went

Without `name`, no `<name>.uploading` and `<name>.uploaded` sources are created.

### Mistake 5 — relying on `OnProcessed` without verifying the build

The examples use it, but the inspected `SchemaUploader.ts` does not clearly invoke it.
Prefer status-source observation unless you have tested otherwise.

### Mistake 6 — assuming `Content-Type` changes the JSON request

The token exists, but the shown implementation hardcodes `application/json` for the first request.

### Mistake 7 — expecting non-`File` values to upload

The source checks `instanceof File`.
If your upload value already contains a string ID or a URL, `schemauploader` will not treat it as a new file to upload.

---

## Recommended production pattern

A robust pattern for medium-to-large projects is:

1. use `schema` to collect the answer into `resultSourceId`,
2. use `schemauploader` bound to that source,
3. always set `name`,
4. observe `<name>.uploading` and `<name>.uploaded`,
5. treat `usedforid` as mandatory server output,
6. keep `url` and `blob` separate unless your backend intentionally merges them,
7. use a wrapper object if the server needs extra metadata,
8. test `OnProcessing` and `OnProcessed` behavior in your exact runtime rather than assuming all generic hooks behave the same across commands.

---

## A practical interpretation of `OnProcessing`

`OnProcessing` is the one hook that is clearly wired in the inspected implementation.
It receives a callback argument containing the outgoing `Request`.
The code then allows the hook to provide a custom response.

Conceptually:

```html
<basis core="schemauploader"
       run="atclient"
       datamembername="demo.data"
       name="uploader"
       url="/blob/answer-json"
       blob="/blob/answer-blob"
       OnProcessing="beforeUpload">
</basis>

<script>
  async function beforeUpload(args) {
    console.log("About to post request", args.request);
    // You may inspect or replace behavior depending on your runtime conventions.
  }
</script>
```

Use this carefully.
It is a powerful hook because it touches the first network phase.

---

## Summary

`schemauploader` is a small but very important command in the schema subsystem.

Its real role is not “generic upload.”
Its role is:

- take one schema answer source,
- find embedded `File` objects,
- replace them with generated blob IDs,
- post the JSON answer,
- receive `usedforid`,
- upload the actual binaries,
- and publish status sources that the rest of the page can observe.

If you keep that pipeline in mind, the command is straightforward and useful.
If you treat it like a UI renderer or a generic batch uploader, it becomes confusing very quickly.

---

## See also

- [`02-06-schema.md`](./02-06-schema.md)
- [`02-07-schemalist.md`](./02-07-schemalist.md)
- [`02-11-api.md`](./02-11-api.md)
- [`02-16-callback.md`](./02-16-callback.md)
- [`03-binding-syntax.md`](./03-binding-syntax.md)
- [`09-context-source-api.md`](./09-context-source-api.md)
- [`13-schema-component.md`](./13-schema-component.md)
