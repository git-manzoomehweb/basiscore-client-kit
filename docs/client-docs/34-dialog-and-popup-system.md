# §34 — Dialog and Popup System

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §13 Schema component / §17 UI scaffolding](./BasisCore-Complete-Reference-v2.39.6.md#13-schema-component)
>
> Related chapters in this documentation pack:
> [`13-schema-component.md`](./13-schema-component.md),
> [`33-iframe-postmessage-protocol.md`](./33-iframe-postmessage-protocol.md),
> `35-file-upload-subsystem.md` (next),
> `36-schema-lookup-autocomplete-reference.md` (upcoming),
> `38-schema-helper-uis.md` (upcoming)

This chapter explains **the dialog and popup scaffolding shipped with BasisCore Client v2.39.6 — the `data-bc-html-container` modal system, the `data-bc-autocomplete-popup-container` autocomplete dropdown, the `data-bc-help-tooltip` CSS tooltip mechanism, the precise HTML template, the layered CSS that supports RTL/LTR direction and skin variants, the click-to-close lifecycle, and how the same scaffolding is reused for schema iframes, lookup pickers, file uploads, and helper UIs**.

Modals are not a separate command in BasisCore. They are reusable HTML/CSS templates that several schema-internal subsystems instantiate when they need to show transient UI on top of the page. Knowing the verified template and its lifecycle lets you style modals consistently, customize them per skin, and recognize them in DevTools when something goes wrong.

---

## Why this chapter matters

The same modal scaffolding appears in several places in the bundle, with subtle differences:

- as the host for an iframe-based complex value editor (chapter 33),
- as the visible part of a lookup or autocomplete picker (chapter 36, upcoming),
- as the file selection helper of the upload subsystem (chapter 35, upcoming),
- and as the help/info popups of the schema helper UIs (chapter 38, upcoming).

If you do not know the canonical template, debugging any of these feels like staring at one-off code. Once you do know it, the same recognizable structure lets you walk the DOM, attach styles, and override behavior consistently across all four subsystems.

This chapter documents the verified template, the verified CSS that styles it, and the verified lifecycle that opens, closes, and disposes it.

---

## Verified implementation evidence in v2.39.6

The bundle contains the canonical modal template literally embedded as a string passed to `Util.parse(...)`. The verified template, with whitespace normalized, is:

```html
<div data-bc-html-container>
  <div data-bc-html data-sys-html>
    <div data-bc-title data-sys-html-header>
      <button data-bc-btn-close data-sys-text>X</button>
    </div>
    <div data-bc-body  data-sys-html-body></div>
    <div data-bc-footer data-sys-html-footer></div>
  </div>
</div>
```

Five things are worth noting from this verified template.

1. **There are two parallel attribute families**: `data-bc-*` for semantic identity (used by the runtime to find elements via `querySelector`), and `data-sys-*` for system styling (used purely by the bundled CSS).
2. **The modal is a 5-element nest**: container → modal box → title bar → body → footer.
3. **The footer exists in the template even when empty**. Many usages leave it empty; the file upload and validation paths populate it with action buttons.
4. **The X button has its own attribute** (`data-bc-btn-close`) for runtime click binding, distinct from the body click binding on the container.
5. **There is no aria attribute scaffolding** on the verified template. Accessibility annotations would have to be added by the integrating page if needed.

The bundle also ships verified CSS for the modal, registered through webpack's CSS loader. The relevant declarations are described below.

---

## The dialog system in one sentence

In BasisCore Client v2.39.6, dialogs and popups are **reusable HTML scaffolds with a shared `data-bc-html-container` template, styled by a layered RTL/LTR-aware stylesheet, opened by toggling `display: block` on the container, and closed by either a backdrop click or the X button in the title bar — independent of any specific command or schema part**.

That single sentence accounts for everything else in the chapter.

---

## The semantic attributes in detail

### `data-bc-html-container` — the backdrop container

The outermost element. Acts as the dimmed backdrop and the click target that closes the modal when the user clicks outside.

The verified runtime binding is:

```javascript
this.modalElement.addEventListener("click", () => this.onClose());
```

So clicking anywhere on `data-bc-html-container` calls `onClose()`. The trick that makes this work without dismissing every click inside the modal is a verified piece of **CSS layering** rather than `event.stopPropagation()`: the container's `data-bc-html` child is `position: absolute` with a centered `transform`, while the container itself has no inner padding. So clicks that originate inside `data-bc-html` are still descendants of `data-bc-html-container` and *would* bubble up — but the verified handler does not check `event.target` and will close the modal even when the user clicks inside.

This is intentional. The pattern in the bundle is: **the user closes the modal with any click**. If the embedded UI needs to stop click propagation (for example, an iframe), the embedded UI calls `event.stopPropagation()` on its own root.

For the iframe-specific pattern, see [`33-iframe-postmessage-protocol.md`](./33-iframe-postmessage-protocol.md) where the iframe's `contentWindow` does not bubble click events to the host page.

### `data-bc-html` — the modal box

The white card that contains the actual modal content. Centered using a verified RTL/LTR-aware transform:

```css
[data-bc-html-container] [data-bc-html] {
  height: auto;
  position: absolute;
  top: 50%;
  background: white;
  border-radius: 5px;
  padding-bottom: 10px;
}

[data-bc-schema-direction="rtl"] [data-bc-html-container] [data-bc-html] {
  left: 50%;
  transform: translateX(-50%) translateY(-50%);
}

[data-bc-schema-direction="ltr"] [data-bc-html-container] [data-bc-html] {
  right: 50%;
  transform: translateX( 50%) translateY(-50%);
}
```

So the modal centers vertically with `top: 50%` plus `translateY(-50%)`, and horizontally based on whether the page is RTL or LTR. The RTL case anchors at `left: 50%` and pulls back; the LTR case anchors at `right: 50%` and pushes forward. The result looks identical in both directions, but the underlying anchoring is direction-aware.

### `data-bc-title` — the modal title bar

The top section of the modal. Contains the X close button by default. Styled with:

```css
[data-bc-html-container] [data-bc-title] {
  line-height: 20px;
  border-bottom: 1px dashed #ccc;
  border-top-left-radius: 5px;
  border-top-right-radius: 5px;
  background-color: #f7f7f7;
  padding: 5px 0px;
}

[data-bc-schema-direction="rtl"] [data-bc-html-container] [data-bc-title] {
  direction: rtl;
  text-align: left;
}

[data-bc-schema-direction="ltr"] [data-bc-html-container] [data-bc-title] {
  direction: ltr;
  text-align: right;
}
```

Note that for RTL, the title text aligns left, and for LTR, it aligns right. That counter-intuitive direction is verified — it places the X button on the side opposite the text alignment.

### `data-bc-body` — the modal content area

The main content area. Empty by default; the calling subsystem fills it with whatever the modal should display:

- an iframe (chapter 33),
- a search input plus result list (autocomplete picker),
- a file picker UI (upload subsystem),
- a help text or info content (helper UIs).

Styled with:

```css
[data-bc-html-container] [data-bc-body] {
  min-height: 50px;
  padding: 8px;
  background-color: #fff;
  border-bottom-left-radius: 5px;
  border-bottom-right-radius: 5px;
}
```

The `min-height: 50px` ensures the modal is never visually empty — even before the embedded content sizes itself.

### `data-bc-footer` — the modal footer

The bottom section. Empty by default. Some subsystems populate it with action buttons (Cancel, OK, Submit). The footer's button styling is:

```css
[data-sys-html-footer] button {
  background-color: #034b85;
  border: none;
  border-radius: 8px;
  color: white;
  width: 80px;
  height: 36px;
}

[data-sys-html-footer] button:hover {
  cursor: pointer;
  background-color: #0058a0;
}
```

So any `<button>` placed inside `data-sys-html-footer` automatically picks up the BasisCore primary-action styling.

### `data-bc-btn-close` — the close button

The X button in the title bar. The verified click binding (in the schema iframe path) is:

```javascript
this.modalElement
    .querySelector("[data-bc-btn-close]")
    .addEventListener("click", () => this.onClose());
```

In other subsystems (search popup), the binding looks slightly different:

```javascript
this._element
    .querySelector("[data-bc-btn-close]")
    .addEventListener("click", this.onCloseClick.bind(this));

onCloseClick(t) {
  t.preventDefault();
  this._element.remove();
}
```

So **two patterns coexist** in the bundle:

- *display-toggle* close — sets `display: none`, modal stays in DOM (schema iframe modal)
- *destroy* close — removes the modal from DOM entirely (search popup)

The visual effect is the same; the lifecycle implications are different. See "Two lifecycle patterns" below.

---

## The system-styling attributes

The `data-sys-*` family is used by the bundled stylesheet for visual rules. They overlap with the `data-bc-*` family and exist on the same elements — but their roles are different.

| attribute | role |
|---|---|
| `data-sys-html` | applied to the modal box; pairs with `data-bc-html` for styling |
| `data-sys-html-header` | applied to the title bar; pairs with `data-bc-title` |
| `data-sys-html-body` | applied to the content area; pairs with `data-bc-body` |
| `data-sys-html-footer` | applied to the footer; pairs with `data-bc-footer` |
| `data-sys-text` | applied to text-bearing elements (the X button); generic styling hook |

The intended separation is: **`data-bc-*` attributes are stable runtime contracts, `data-sys-*` attributes are styling hooks that may change between skins**. If you write a custom skin, target `data-sys-*`. If you write a runtime extension, target `data-bc-*`.

---

## The `data-bc-schema-direction` and `data-bc-schema-skin` parent attributes

The modal CSS is sensitive to two parent-level attributes:

### `data-bc-schema-direction="rtl"` versus `data-bc-schema-direction="ltr"`

Toggles the RTL/LTR transforms on `data-bc-html`, the alignment direction on `data-bc-title`, and a number of other layout details. The schema component sets this attribute on its main container based on the schema's configured direction.

If you are using the modal scaffolding outside the schema component, you should set this attribute manually on a parent of the modal — typically on `<body>` or on a wrapping `<div>`. Without it, the modal will render but with neither RTL nor LTR-specific positioning, which may look broken.

### `data-bc-schema-skin="template2"`

Toggles a slightly different visual treatment — smaller `border-radius` (4px instead of 5px), different field heights (40px instead of 35px), and so on. This is the verified "alternative skin" provided by the bundle.

If neither attribute is set, the modal uses the default skin (5px corners, 35px field heights). If `template2` is set, the alternative styling kicks in for any descendant element that has matching CSS.

For broader skin model details, see [`13-schema-component.md`](./13-schema-component.md).

---

## Two lifecycle patterns

The bundle uses two patterns for modal lifetime. Knowing which one your subsystem uses is essential for debugging.

### Pattern A — display-toggle (the schema iframe modal)

Verified open:

```javascript
this.modalElement.style.display = "block";
```

Verified close:

```javascript
this.modalElement.style.display = "none";
```

The modal HTML is created **once** when the part is initialized and stays in the DOM forever. Opening and closing only flip the `display` property. Subsequent opens reuse the same modal instance.

This pattern is appropriate when:

- the modal is bound to a specific input or part on the page,
- opening the modal repeatedly is common,
- the modal's state may need to persist between opens.

### Pattern B — destroy-on-close (the search popup)

Verified open:

```javascript
document.body.appendChild(this._element);
```

Verified close:

```javascript
onCloseClick(event) {
  event.preventDefault();
  this._element.remove();
}
```

The modal HTML is created fresh when the user opens it, appended to the body, and removed entirely when closed. Each open creates a new instance.

This pattern is appropriate when:

- the modal is created in response to a user action (button click, keyword detected, etc.),
- the modal's state should always start fresh,
- the modal is not bound to a long-lived part.

The visible behavior is identical; the DOM-level lifecycle is different.

---

## The autocomplete popup variant — `data-bc-autocomplete-popup-container`

The bundle also defines a separate but structurally similar popup template for autocomplete dropdowns. The verified CSS is parallel to the main modal:

```css
[data-bc-autocomplete-popup-container] {
  background-color: rgba(0, 0, 0, 0.4);
  position: fixed;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  text-align: center;
  z-index: 999999999;
}

[data-bc-autocomplete-popup-container] [data-bc-autocomplete-popup] {
  height: auto;
  width: 400px;
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translateX(-50%) translateY(-50%);
}

[data-bc-autocomplete-popup-container] [data-bc-title] {
  line-height: 20px;
  border-bottom: 1px dashed #ccc;
  /* matches the main modal title styling */
}
```

Three differences from the main modal.

### 1. Fixed width

The autocomplete popup has `width: 400px` baked into the CSS, with no min/max bounds. The main modal does not specify a width and lets contents drive the size.

### 2. Always centered, no RTL/LTR variation

The transform is always `translateX(-50%) translateY(-50%)` — there are no separate RTL and LTR transforms. The autocomplete popup content typically does not need direction-specific layout because the input field and result list are direction-aware on their own.

### 3. Reuses `data-bc-title` for styling consistency

Although the container is `data-bc-autocomplete-popup-container` instead of `data-bc-html-container`, the title bar still uses the standard `data-bc-title` attribute. This keeps the visual treatment consistent across both modal kinds.

For the autocomplete and lookup picker behavior, see chapter 36 (upcoming).

---

## The CSS-only tooltip — `data-bc-help-tooltip`

The third popup-like mechanism in the bundle is much simpler: a CSS-only tooltip activated by an attribute and using `:hover` and CSS pseudo-elements.

The verified usage is:

```html
<span data-bc-help-tooltip="More information about this field">?</span>
```

The verified CSS is:

```css
[data-bc-help-tooltip] {
  position: relative;
  z-index: 2;
  cursor: pointer;
}

[data-bc-help-tooltip]:before,
[data-bc-help-tooltip]:after {
  visibility: hidden;
  opacity: 0;
  pointer-events: none;
  transition: all 0.5s;
}

[data-bc-help-tooltip]:before {
  position: absolute;
  bottom: 15px;
  margin-bottom: 5px;
  padding: 7px;
  width: max-content;
  max-width: 300px;
  border-radius: 5px;
  background-color: hsla(0, 0%, 20%, 0.9);
  color: #fff;
  content: attr(data-bc-help-tooltip);
  font-size: 12px;
  line-height: 1.2;
}

[data-bc-help-tooltip]:after {
  /* triangle pointer */
  position: absolute;
  bottom: 15px;
  width: 0;
  border-top: 5px solid hsla(0, 0%, 20%, 0.9);
  border-right: 5px solid transparent;
  border-left: 5px solid transparent;
  content: " ";
}

[data-bc-help-tooltip]:hover:before,
[data-bc-help-tooltip]:hover:after {
  visibility: visible;
  opacity: 1;
}
```

So setting `data-bc-help-tooltip="..."` on any element gives it a hover tooltip whose text is the attribute value, with a triangle pointer below. The tooltip is positioned **above** the element (`bottom: 15px`).

Three rules follow.

### 1. The tooltip text is whatever the attribute holds

It is read via `content: attr(data-bc-help-tooltip)`. So `<span data-bc-help-tooltip="Hello">?</span>` shows "Hello" on hover. Plain text only — no HTML markup is rendered.

### 2. The tooltip caps at 300px wide

That is `max-width: 300px` on the `:before` pseudo-element. Long text wraps within that bound.

### 3. The tooltip uses RTL-aware horizontal positioning

```css
[data-bc-schema-direction="rtl"] [data-bc-help-tooltip]:before {
  right: 50%;
  margin-right: -15px;
  text-align: right;
}

[data-bc-schema-direction="ltr"] [data-bc-help-tooltip]:before {
  left: 50%;
  margin-left: -15px;
  text-align: left;
}
```

So inside an RTL schema, the tooltip aligns to the right of the trigger element. Inside an LTR schema, it aligns to the left. As with everything else in this chapter, this is sensitive to the parent `data-bc-schema-direction` attribute.

For the help button mechanism that typically pairs with this tooltip, see chapter 38 (upcoming).

---

## Worked example — opening a custom dialog using the verified scaffolding

Suppose you want to show a custom confirmation dialog that uses the same visual treatment as the rest of the BasisCore page. You can compose it manually:

```html
<div data-bc-schema-direction="rtl">
  <div id="my-modal" data-bc-html-container>
    <div data-bc-html data-sys-html>
      <div data-bc-title data-sys-html-header>
        Are you sure?
        <button data-bc-btn-close data-sys-text>X</button>
      </div>
      <div data-bc-body data-sys-html-body>
        <p>This action cannot be undone.</p>
      </div>
      <div data-bc-footer data-sys-html-footer>
        <button id="confirm">OK</button>
        <button id="cancel">Cancel</button>
      </div>
    </div>
  </div>
</div>

<button id="open">Delete</button>

<script>
  const modal = document.getElementById("my-modal");

  document.getElementById("open").addEventListener("click", () => {
    modal.style.display = "block";
  });

  modal.querySelector("[data-bc-btn-close]").addEventListener("click", () => {
    modal.style.display = "none";
  });

  modal.addEventListener("click", (e) => {
    if (e.target === modal) modal.style.display = "none";
  });

  modal.querySelector("#confirm").addEventListener("click", () => {
    modal.style.display = "none";
    // perform deletion
  });

  modal.querySelector("#cancel").addEventListener("click", () => {
    modal.style.display = "none";
  });
</script>
```

What this gives you for free:

- the bundled CSS centers the modal box, dims the backdrop, and applies the title bar treatment,
- the X button picks up the verified hover-opacity styling,
- the OK and Cancel buttons in the footer pick up the primary-action styling,
- the layout adapts to RTL because of the parent `data-bc-schema-direction="rtl"`.

The key trick in this example is the `e.target === modal` check on the backdrop handler — it is the verified pattern for distinguishing "click on backdrop" from "click on modal box content." Without it, every click anywhere inside the modal would close it.

For the schema-internal pattern that does close on any click, see "Two lifecycle patterns" above. The schema's iframe usage relies on the iframe contentWindow not bubbling click events; for a non-iframe modal, you typically want the explicit target check.

---

## Verified pitfalls and implementation nuances

### 1. The modal closes on any backdrop click without target check

The verified runtime handler is `addEventListener("click", () => this.onClose())` — it does not test `event.target`. For schema-iframe usage, this works because the iframe's content does not bubble. For your own usage without an iframe, you must add a target check, otherwise clicks anywhere inside the modal close it.

### 2. RTL/LTR positioning depends on the parent attribute

If `data-bc-schema-direction` is missing on a parent, the modal's transform-based centering does not match either case fully. You may see the modal appear in an unexpected position. Always set this attribute on a wrapper.

### 3. The footer is empty by default

A modal without footer content has visible bottom padding because of `padding-bottom: 10px` on `data-bc-html`. That is intentional. Do not set `padding: 0` to "fix" it.

### 4. The z-index is 999999999

Nine nines. Modals sit above virtually everything. If you have your own absolutely-positioned UI that needs to appear over a modal (rare), you have to use a higher z-index — and you almost certainly do not want to.

### 5. Empty body still has 50px of height

The verified `min-height: 50px` on `data-bc-body` ensures the modal does not collapse to nothing during loading. Account for that when measuring or animating.

### 6. The X button has no aria-label

Add one if accessibility matters for your application. The verified template just shows the literal character "X".

### 7. Two lifecycle patterns coexist; pick one consistently

The schema iframe modal stays in the DOM. The search popup is created and destroyed. Both work; mixing them in the same subsystem confuses cleanup. Pick one and document which.

### 8. The `data-bc-help-tooltip` text is HTML-escaped automatically

Because it is rendered via `content: attr(...)`, any HTML in the attribute value is shown as plain text. So `data-bc-help-tooltip="<b>bold</b>"` shows the literal characters, not bold text. This is correct behavior; do not try to inject HTML.

### 9. The `data-bc-help-tooltip` width caps at 300px

Long help text wraps. If you have very long help text, consider opening a help modal (via `data-bc-html-container`) instead.

### 10. The autocomplete popup has a fixed width

`width: 400px` is hard-coded in the verified CSS. Long autocomplete result rows scroll horizontally. There is no host option to widen it.

---

## Recognizing modals in DevTools

For quick reference when debugging, these are the signatures of each popup kind:

| modal kind | container attribute | width behavior | typical content |
|---|---|---|---|
| schema iframe modal | `data-bc-html-container` | content-driven, clamped | `<iframe data-bc-iframe>` |
| custom dialog | `data-bc-html-container` | content-driven | arbitrary HTML |
| autocomplete picker | `data-bc-autocomplete-popup-container` | fixed 400px | search input + result list |
| search popup | `data-bc-html-container` (destroy lifecycle) | content-driven | `<input data-bc-search>` + `<ul data-bc-result>` |
| help tooltip | (none — pure CSS) | text-driven, max 300px | `attr(data-bc-help-tooltip)` content |

Looking at the topmost element in DevTools tells you which subsystem opened the modal and what kind of lifecycle to expect.

---

## Debugging guide

### 1. Confirm the modal element exists

In DevTools, search for `[data-bc-html-container]` or `[data-bc-autocomplete-popup-container]`. If neither exists, the subsystem failed before reaching the modal-creation step.

### 2. Confirm the parent has direction set

If the modal looks off-center or weirdly aligned, check whether a parent has `data-bc-schema-direction="rtl"` or `="ltr"`. Without it, transform positioning does not engage fully.

### 3. Confirm the display state

The container alternates between `display: none` (closed) and `display: block` (open). Check the inline style. If neither is set, the CSS default of `display: none` applies and the modal stays hidden.

### 4. Confirm the click handlers are attached

The X button should have a click listener. The container should also have one. If clicks are not closing the modal, the subsystem may have failed to attach handlers — common when the modal is appended to the DOM after the runtime expected.

### 5. Confirm the z-index stacking

If the modal is opened but not visible, check whether some other absolutely-positioned element on the page has an even higher z-index. The verified value is `999999999` — beating it is rare.

### 6. Confirm the skin attribute

If the modal's visual treatment looks off compared to the rest of the page, check whether `data-bc-schema-skin="template2"` is set on a parent. The CSS for the alternative skin is conditional and won't apply otherwise.

---

## When to use the dialog scaffolding

Use `data-bc-html-container` directly when:

- you need a modal with the same visual treatment as schema-internal modals,
- you want the bundled CSS to handle layout, dimming, and z-index,
- the modal is part of a BasisCore-styled application.

Use `data-bc-autocomplete-popup-container` when:

- you specifically want the autocomplete picker treatment (fixed width, simpler centering),
- you are building a custom autocomplete experience,
- you want to match the visual style of lookup/autocomplete schema parts.

Use `data-bc-help-tooltip` when:

- you need a small hover tooltip with plain text,
- the text fits comfortably in 300px,
- you do not need interactive content inside the tooltip.

Avoid the scaffolding when:

- you want a non-modal popover (the backdrop is unconditional in `data-bc-html-container`),
- you need keyboard focus trapping or aria scaffolding (you would have to add it yourself),
- your design is intentionally different from the schema visual language.

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, dialogs and popups are **shared HTML scaffolds with two parallel attribute families** — `data-bc-*` for runtime contracts, `data-sys-*` for styling hooks — opened by toggling display on the container, closed by either backdrop click or X button, and styled by a layered CSS sheet that respects parent `data-bc-schema-direction` and `data-bc-schema-skin` attributes. The same template powers iframe modals, autocomplete pickers, file uploads, and helper UIs.

Internalizing that single picture explains every authoring choice and every debugging step in the rest of the chapter.

---

## Suggested progression

After this chapter, the most useful next readings are:

- [`33-iframe-postmessage-protocol.md`](./33-iframe-postmessage-protocol.md) for the iframe-specific use of this scaffolding
- `35-file-upload-subsystem.md` (next) for the file-picker use of this scaffolding
- `36-schema-lookup-autocomplete-reference.md` (upcoming) for the autocomplete picker
- `38-schema-helper-uis.md` (upcoming) for the help tooltip and other helper UIs
- [`13-schema-component.md`](./13-schema-component.md) for the schema component that drives most modal usage

---

## Summary

The dialog and popup system in BasisCore Client v2.39.6 is implemented as:

- a verified five-element HTML template (`data-bc-html-container` → `data-bc-html` → `data-bc-title` / `data-bc-body` / `data-bc-footer`),
- two parallel attribute families (`data-bc-*` runtime hooks, `data-sys-*` styling hooks),
- a layered RTL/LTR-aware stylesheet that responds to parent `data-bc-schema-direction` and `data-bc-schema-skin` attributes,
- two recognized lifecycle patterns (display-toggle versus destroy-on-close),
- a parallel `data-bc-autocomplete-popup-container` template for autocomplete pickers with fixed 400px width,
- a CSS-only `data-bc-help-tooltip` mechanism for hover tooltips up to 300px wide,
- and reuse across the schema iframe modal (chapter 33), file upload subsystem (chapter 35), autocomplete picker (chapter 36), and helper UIs (chapter 38).

Treating those seven facts as the working model is the version-accurate way to design, deploy, and debug any popup or modal interaction on a BasisCore page.
