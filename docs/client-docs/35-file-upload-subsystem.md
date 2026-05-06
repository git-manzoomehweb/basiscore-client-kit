# §35 — File Upload Subsystem

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §13 Schema component / §2.8 schemauploader command](./BasisCore-Complete-Reference-v2.39.6.md#13-schema-component)
>
> Related chapters in this documentation pack:
> [`02-06-schema.md`](./02-06-schema.md),
> [`02-08-schemauploader.md`](./02-08-schemauploader.md),
> [`13-schema-component.md`](./13-schema-component.md),
> [`33-iframe-postmessage-protocol.md`](./33-iframe-postmessage-protocol.md),
> [`34-dialog-and-popup-system.md`](./34-dialog-and-popup-system.md),
> `36-schema-lookup-autocomplete-reference.md` (upcoming),
> `37-schema-validation.md` (upcoming)

This chapter explains **how the file upload UI inside a schema actually works in BasisCore Client v2.39.6 — what the `upload` viewType renders, what DOM structure it builds, how the in-memory file state machine tracks added / edited / deleted files, what the answer payload looks like when it is finally serialized, how `mime` and `mime-size` validation enforce server-side limits, and how the entire pipeline cooperates with the `schemauploader` command for two-phase persistence**.

[`02-08-schemauploader.md`](./02-08-schemauploader.md) covers the `schemauploader` command itself — the two-phase answer-then-files post pipeline. This chapter covers the complementary side: the **upload UI** rendered inside the schema, including the file picker, the file list, the delete button, the download link, validation, and the precise JSON shape that ends up in the answer payload.

---

## Why this chapter matters

The upload subsystem is split across two completely separate concerns:

- the **upload UI** inside a schema (rendered by the schema's `upload` viewType — the picker, the file tiles, the delete buttons, the validation),
- and the **upload command** (`schemauploader`) that takes the answer payload after the user submits and posts the binaries to the server.

Both concerns live in the same conceptual workflow but are implemented in separate files in the bundle. Many teams confuse them: they read the `schemauploader` chapter and assume it builds the picker UI, or they read the schema chapter and assume `upload` includes the post pipeline. Neither assumption is correct.

This chapter covers the UI side. It is the right place to learn:

- what HTML the `upload` viewType produces,
- what the file state object looks like in memory,
- when a file is "added" versus "edited" versus "deleted",
- how the file content reaches the answer payload (FileReader → data URL),
- and what server-side limits the validation rules can enforce.

For the post pipeline that consumes this UI's output, see [`02-08-schemauploader.md`](./02-08-schemauploader.md).

---

## Verified implementation evidence in v2.39.6

The bundle's upload UI is part of the schema part-control family. It is selected when a schema part has `viewType: "upload"` (or `"blob"` for read-only display).

The verified file-state object shape, from the bundle's `addFilesFromClient` body:

```javascript
{
  mustDelete: false,   // marker for deletion on next submit
  name:       "...",   // file name from the File API
  url:        null,    // server-assigned URL (null for new uploads)
  type:       "...",   // MIME type
  size:       0,       // bytes
  data:       File     // the File object itself, or null after upload
}
```

The verified click-to-add handler:

```javascript
input.addEventListener("change", (event) => {
  event.preventDefault();
  this.addFilesFromClient(this.input);
});
```

And `addFilesFromClient`:

```javascript
addFilesFromClient(inputElement) {
  Array.from(inputElement.files).forEach(file => {
    const entry = {
      mustDelete: false,
      name:       file.name,
      url:        null,
      type:       file.type,
      size:       file.size,
      data:       file
    };
    this.addFileToUI(entry);
  });
  inputElement.value = "";   // clear the picker so the same file can be re-picked
}
```

And the file-to-DataURL conversion that prepares files for serialization:

```javascript
new Promise((resolve, reject) => {
  const reader = new FileReader();
  reader.readAsDataURL(file.data);
  reader.onload = () => resolve({
    content: reader.result,   // "data:<mime>;base64,..."
    name:    file.name,
    size:    file.size,
    type:    file.type
  });
  reader.onerror = (err) => reject(err);
});
```

These three pieces — the file-state shape, the change handler, and the FileReader conversion — are the heart of the upload UI's implementation.

---

## The upload subsystem in one sentence

In BasisCore Client v2.39.6, the upload UI is **a per-part state machine that tracks added / edited / deleted files in memory, renders them as tiles inside `[data-bc-upload-file-list]`, validates them against `mime` and `mime-size` rules, and serializes their content as data URLs only at submit time — leaving the actual transport to the `schemauploader` command**.

That single sentence accounts for everything else in the chapter.

---

## The DOM structure produced by `viewType: "upload"`

The verified rendered HTML for an upload field is:

```html
<div data-bc-upload-file-select>
  <input type="file" data-bc-file-input multiple />
  <ul data-bc-upload-file-list>
    <!-- one <li> per file -->
    <div data-bc-upload-file-item>
      <span data-bc-item-btn-delete>
        <svg>...</svg>
      </span>
      <a data-bc-item-download href="${filesPath}${file.url}">
        <div data-bc-item-icon-frame>
          <img data-bc-item-icon src="..." />
        </div>
        <span data-bc-item-title>${file.name}</span>
      </a>
    </div>
  </ul>
</div>
```

Each visible attribute is purposeful.

### `data-bc-upload-file-select`

The container for the entire upload control. The CSS sets `width: 100%` and adds an icon overlay in the alternative skin (`data-bc-schema-skin="template2"`).

### `data-bc-file-input`

The actual `<input type="file">`. The CSS for `template2` hides the native browser button (`::file-selector-button`, `::-webkit-file-upload-button`, `::-ms-browse`) so a custom icon can be drawn on top by the parent's `::after`. Native styling is restored when the alternative skin is not in use.

### `data-bc-upload-file-list`

The list container. Verified CSS:

```css
[data-bc-upload-file-list] {
  padding: 5px 0 0px;
  margin: 0;
  list-style: none;
}
```

Files are added as descendants when the user picks them, and removed (or marked deleted) on user action.

### `data-bc-upload-file-item`

One per file. Each item is `position: relative` so the delete button can be positioned absolutely at the top.

### `data-bc-item-btn-delete`

A clickable span with an embedded SVG (a red circle with an X). Click marks the file with `mustDelete: true` for already-uploaded files, or removes it from the in-memory state entirely for newly-added files. We return to this distinction below.

### `data-bc-item-download`

An `<a>` tag whose `href` is `${filesPath}${file.url}`. For newly-added files (where `url` is null), the link is generated locally if at all. For existing already-uploaded files, the link points to the server-served URL.

### `data-bc-item-icon-frame` and `data-bc-item-icon`

The 52×52 thumbnail frame and the image (or generic icon) inside. The frame has `border-radius: 5px` (or 4px in `template2`).

### `data-bc-item-title`

The truncated filename. Verified styling:

```css
[data-bc-upload-file-list] [data-bc-item-title] {
  width: 100%;
  height: 20px;
  display: -webkit-box;
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  text-overflow: ellipsis;
  overflow: hidden;
  text-align: center;
  direction: ltr;
}
```

So the filename always renders LTR (file paths are inherently LTR-oriented), is single-line, and ellipses out if too long.

For the broader schema part anatomy and `filesPath` configuration, see [`02-06-schema.md`](./02-06-schema.md) and [`13-schema-component.md`](./13-schema-component.md).

---

## The four file states

The verified file-state object has four distinguishable phases.

### State 1 — newly added

The user just picked the file from disk. Verified shape:

```javascript
{
  mustDelete: false,
  name:       "report.pdf",
  url:        null,        // no server URL yet
  type:       "application/pdf",
  size:       248932,
  data:       File         // the actual File reference
}
```

`url` is null and `data` holds the live File reference. This file has not been uploaded yet; it lives entirely in browser memory.

### State 2 — already uploaded (existing answer)

The schema was loaded with an existing answer, and the answer included this file. Verified shape after hydration:

```javascript
{
  id:         12345,       // server id of the existing file
  mustDelete: false,
  name:       "old.pdf",
  url:        "/files/...", // server-assigned path
  type:       "application/pdf",
  size:       102934,
  data:       null         // we don't have the binary, just the metadata
}
```

`url` is set and `data` is null. The file has been uploaded previously; we know it exists on the server but we do not have the binary loaded into the browser.

### State 3 — marked for deletion

The user clicked the delete button on an existing (uploaded) file. The file stays in the state map but is flagged:

```javascript
{
  id:         12345,
  mustDelete: true,        // the only difference from state 2
  name:       "old.pdf",
  url:        "/files/...",
  type:       "application/pdf",
  size:       102934,
  data:       null
}
```

The UI hides this file (or shows it with a strikethrough). On submit, the schemauploader pipeline includes its `id` in the deletion list.

### State 4 — newly added file deleted before submit

If the user added a file (state 1) and then clicked delete before submitting, the entry is **removed from the map entirely** rather than marked. There is no server id to delete on the server side, so there is nothing to track.

This four-way distinction is what `getAddedAsync`, `getEditedAsync`, and `getDeletedAsync` in the verified bundle inspect when building the answer payload.

---

## The submission payload — three operation kinds

The verified schema submission flow asks each part for three things:

### `getAddedAsync()` — new files when no prior answer existed

```javascript
async getAddedAsync() {
  let result = null;
  if (!this.answer) {
    result = await this.getChangedAsync();
  }
  return result;
}
```

If the schema has no prior answer (this is a fresh fill-in), this returns the list of newly-picked files in their data-URL form.

### `getEditedAsync()` — new or changed files when a prior answer existed

```javascript
async getEditedAsync() {
  let result = null;
  if (this.answer) {
    result = await this.getChangedAsync();
  }
  return result;
}
```

If the schema is editing an existing answer, this returns whatever new files were picked during the edit. Existing unchanged files are not returned here — only the new additions.

### `getDeletedAsync()` — files marked for removal

```javascript
async getDeletedAsync() {
  let result = null;
  if (this.answer) {
    const deleted = Object.getOwnPropertyNames(this.files)
      .map(k => this.files[k])
      .filter(f => f.mustDelete)
      .map(f => ({ id: f.id, value: { name: f.name, type: f.type } }));

    if (deleted.length > 0) {
      result = { part: this.part.part, values: deleted };
    }
  }
  return result;
}
```

Returns the files that were explicitly marked for deletion. Each entry includes the server id and a minimal value record.

These three methods together let the schemauploader pipeline compose the final answer JSON with separate "added" / "edited" / "deleted" sections.

---

## The data-URL conversion

The most important transformation in the upload UI is the FileReader-based conversion that turns a binary file into a data URL the answer can carry as JSON.

The verified `CreateFileValueAsync(file)` body:

```javascript
CreateFileValueAsync(file) {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.readAsDataURL(file.data);
    reader.onload = () => resolve({
      content: reader.result,   // "data:application/pdf;base64,JVBERi0xLjQK..."
      name:    file.name,
      size:    file.size,
      type:    file.type
    });
    reader.onerror = (err) => reject(err);
  });
}
```

Three rules follow.

### 1. Files are loaded into memory at submit time, not at pick time

When the user picks a file, only the metadata (name, size, type) and the `File` reference are stored. The actual bytes are not read until `getChangedAsync()` runs at submit time. This keeps memory usage low for "picked but not yet submitted" files.

### 2. The conversion produces base64-encoded data URLs

`readAsDataURL` produces a string like `data:application/pdf;base64,JVBE...`. That is approximately **1.37×** the original file size in characters. A 1MB binary becomes ~1.37MB of JSON.

### 3. The conversion is per-file and parallel

The verified body uses `Promise.all(files.map(file => CreateFileValueAsync(file)))` — files convert in parallel, not sequentially. For many small files this is fast; for a few large files the speed is bound by FileReader's per-file latency, not the number of files.

For very large files (say, hundreds of MB), this approach is wrong — both because of memory pressure and because the answer payload becomes unwieldy. For those cases, design a different pipeline: pick files, upload them through a separate chunked pipeline, and store only references in the schema answer.

---

## Validation — `mime` and `mime-size` rules

The bundle includes two verified validation rules that operate specifically on file fields.

### `mime` — restrict allowed MIME types

The verified error message templates:

```javascript
mime: {
  fa: "نوع فایل در بین انواع مجاز (${mimesArray}) نیست",
  en: "the file mime is not in valid mimes (${mimesArray})"
}
```

The validation collects allowed MIME types from the part's configuration and compares each file's `type` field. If any file's type is not in the allowed list, the validation fails and the error message lists the allowed types.

### `mime-size` — restrict allowed sizes per MIME type

The verified error message templates:

```javascript
"mime-size": {
  fa: "سایز فایل در بین سایزهای فایل مجاز (${mimeSizeArray}) نیست",
  en: "the file size are not in valid mime size array (${mimeSizeArray})"
}
```

This is a more nuanced rule: each allowed MIME type can have its own size limit. So you might allow PDFs up to 10MB but images only up to 2MB. The validation iterates the file list and checks each file against its corresponding limit.

The rules are configured on the part, alongside other validation rules. For the broader validation system, see chapter 37 (upcoming).

---

## The `filesPath` configuration prefix

Existing already-uploaded files render their download links as:

```javascript
const href = `${this.filesPath}${file.url}`;
```

So if `filesPath` is `https://cdn.example.com` and `file.url` is `/uploads/2024/report.pdf`, the rendered link points to `https://cdn.example.com/uploads/2024/report.pdf`.

This separation lets your schema configuration reference files by relative path while the runtime composes absolute URLs. It is configured on the schema's host options or per-schema part. See [`02-06-schema.md`](./02-06-schema.md) and [`13-schema-component.md`](./13-schema-component.md) for configuration details.

---

## The lifecycle from pick to submit to upload

For reference, the full lifecycle is:

```
1. User picks a file in the <input type="file" data-bc-file-input>.
2. The change handler fires: addFilesFromClient(input) is called.
3. Each picked file becomes a state entry with mustDelete=false, url=null, data=File.
4. addFileToUI(entry) renders a tile inside [data-bc-upload-file-list].
5. The user can click the delete button:
   - if url is null (newly added), the entry is removed from the map.
   - if url is set (already uploaded), mustDelete=true is set.
6. (optional) The user adds more files; steps 2-4 repeat.
7. The user clicks Submit on the schema.
8. The schema calls getAddedAsync / getEditedAsync / getDeletedAsync on each part.
9. For files with data, FileReader.readAsDataURL converts the binary to data URL.
10. The answer JSON is built and sent.
11. (handed off to schemauploader command) The first phase posts the answer.
12. The server returns a usedforid.
13. (still schemauploader) The second phase uploads the binaries with usedforid.
```

Steps 1–10 are the upload UI's responsibility. Steps 11–13 are the schemauploader command's responsibility (covered in [`02-08-schemauploader.md`](./02-08-schemauploader.md)).

---

## Worked example — schema with file upload

```html
<basis core="schema" run="atclient" schemaId="123">
  <!-- schema renders parts including an upload field -->
</basis>

<basis core="schemauploader"
       run="atclient"
       triggers="schema.123.answer"
       url="/api/answers"
       fileUrl="/api/files">
</basis>
```

The schema renders an upload UI for any part with `viewType: "upload"`. When the user picks files and clicks Submit:

1. The schema's submit handler calls `getAddedAsync` / `getEditedAsync` / `getDeletedAsync` on each part, including the upload part.
2. The upload part returns an array of `{ value: { content, name, size, type } }` objects for new files.
3. The schema bundles these into the answer JSON.
4. The answer is published as the source `schema.123.answer`.
5. The `schemauploader` triggers on this source name, posts the answer, receives a `usedforid`, then uploads the binaries.

For the actual server contract that `schemauploader` follows, see [`02-08-schemauploader.md`](./02-08-schemauploader.md).

---

## Verified pitfalls and implementation nuances

### 1. The picker is cleared after each pick

`inputElement.value = ""` runs after `addFilesFromClient`. This is intentional: native file inputs do not fire `change` again if the user picks the same file twice without clearing. Without this line, picking the same file after deleting it would silently fail.

### 2. Files are not uploaded at pick time

Picking a file only stores metadata in memory. The actual upload happens at submit time, mediated by `schemauploader`. If the user closes the page before submitting, the picked files are lost.

### 3. Data URLs are 1.37× larger than the original binary

Base64 encoding adds overhead. A 10MB file becomes ~13.7MB of JSON. For larger files (say, video), the answer payload can become hundreds of MB, which will fail at the network layer or at the server's request size limit.

### 4. Newly-deleted files leave no trace

If the user picks a file and then deletes it before submit, the entry is removed from the in-memory map and the schemauploader never sees it. There is no log or trail.

### 5. The delete button on existing files only marks for deletion

Clicking delete on an existing (already-uploaded) file does not remove it from the server immediately. The deletion is a flag (`mustDelete=true`) that is included in the deleted list at submit time. The actual server-side deletion happens when `schemauploader` processes the answer.

### 6. The thumbnail icon is not auto-generated

The verified bundle does not generate image thumbnails. The `data-bc-item-icon` is either a generic icon for the MIME type, or the host-supplied icon for the existing file. There is no on-the-fly preview of newly-picked images.

### 7. Filename direction is forced LTR

`direction: ltr` on `data-bc-item-title` ensures filenames render left-to-right even on RTL pages. This is correct for most filesystems but is a common surprise for RTL-only authors.

### 8. The native file input is hidden in `template2`

In the alternative skin, `::file-selector-button` and friends are set to `display: none`. This hides the native "Choose file" button so the parent's `::after` icon can be drawn on top. If you customize the skin further, you may need to restore visibility.

### 9. `multiple` is implicit; the input accepts many files

The verified `addFilesFromClient` iterates `inputElement.files`, which is always a list. The native `<input multiple>` attribute should be set; if you forget, only the first picked file is processed.

### 10. There is no built-in client-side size cap

Beyond the `mime-size` validation rule (which produces an error message), the upload UI does not refuse to read large files. A user picking a 1GB file will block the browser on FileReader for tens of seconds. Consider adding explicit size validation early in the pick handler if you support arbitrary user-selected files.

---

## Debugging guide

### 1. Confirm the file picker exists

In DevTools, look for `<input type="file" data-bc-file-input>`. If it is not there, the part's viewType may be set to something other than `upload`, or the schema is not rendering this part correctly.

### 2. Confirm files are picked

Open DevTools console and add:

```javascript
input.addEventListener("change", e => console.log(e.target.files));
```

Then pick files. If the FileList is empty, the picker did not commit.

### 3. Confirm the in-memory state

The `files` object should be populated after pick. Inspect it via the schema component's reference or by setting a breakpoint inside `addFilesFromClient`.

### 4. Confirm the data URL conversion

If submit produces empty file values, the FileReader may have failed silently. Wrap `CreateFileValueAsync` calls with `try/catch` and log errors.

### 5. Confirm the answer payload shape

After submit, log the answer JSON before it goes to `schemauploader`. The expected structure has `part: <partId>, values: [{value: {content, name, size, type}}, ...]` for added files.

### 6. Confirm `filesPath` is correct

If existing files render with broken download links, check the rendered `href`. It should be `<filesPath><file.url>`. If `filesPath` is wrong or missing, links will be invalid.

### 7. Confirm validation rules

If the upload UI accepts files that should be rejected, the `mime` and `mime-size` validators may not be enforced. Ensure the rules are configured on the part. See chapter 37 (upcoming) for validation specifics.

---

## When to use the upload UI

Use the schema upload viewType when:

- the form already lives inside a `<basis core="schema">`,
- you want answer JSON and binaries persisted as one logical operation (with `schemauploader`),
- the files are small to medium (under ~10MB each),
- the validation rules `mime` and `mime-size` cover your needs,
- and your server supports the two-phase post-then-upload flow that `schemauploader` implements.

Avoid it when:

- you need progressive upload (chunked transfer for large files),
- you want previews for image files,
- you need pause/resume support,
- the files are very large (hundreds of MB or larger),
- the form is not a schema (then plain `<input type="file">` plus a custom handler is simpler).

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, the file upload UI is **a per-part state machine** that stores files in three observable kinds — newly added (data + no url), existing (url + no data), or marked-for-deletion (mustDelete=true) — renders them as tiles in a fixed DOM structure under `[data-bc-upload-file-list]`, converts the binaries to data URLs only at submit time, and hands off the answer payload to the separate `schemauploader` command for two-phase persistence.

Internalizing that single picture explains every authoring choice and every debugging step in the rest of the chapter.

---

## Suggested progression

After this chapter, the most useful next readings are:

- [`02-08-schemauploader.md`](./02-08-schemauploader.md) for the post-pipeline that consumes this UI's output
- [`02-06-schema.md`](./02-06-schema.md) for the schema host that contains the upload part
- [`13-schema-component.md`](./13-schema-component.md) for the broader schema component model
- `37-schema-validation.md` (upcoming) for the `mime` and `mime-size` validation rules
- [`34-dialog-and-popup-system.md`](./34-dialog-and-popup-system.md) for adjacent UI scaffolding

---

## Summary

The file upload UI in BasisCore Client v2.39.6 is implemented as:

- a verified DOM template with `data-bc-file-input`, `data-bc-upload-file-list`, `data-bc-upload-file-item`, `data-bc-item-btn-delete`, `data-bc-item-download`, `data-bc-item-icon-frame`, `data-bc-item-icon`, `data-bc-item-title`,
- an in-memory state object per file with `mustDelete`, `name`, `url`, `type`, `size`, `data` fields,
- four observable file phases (newly added, already uploaded, marked deleted, locally deleted),
- three serialization methods (`getAddedAsync`, `getEditedAsync`, `getDeletedAsync`) that align with the schema's add / edit / delete operations,
- a FileReader-based data URL conversion that runs in parallel at submit time,
- two verified validators (`mime`, `mime-size`) for type and size restriction,
- a `filesPath` prefix that lets existing-file URLs be served from a separate origin,
- and a clean handoff to the `schemauploader` command for two-phase persistence.

Treating those eight facts as the working model is the version-accurate way to design, deploy, and debug file upload flows on a BasisCore page.
