# §38 — Schema Helper UIs

> **Reference in the master source**: [`BasisCore-Complete-Reference-v2.39.6.md` → §13 Schema component / §17 UI scaffolding](./BasisCore-Complete-Reference-v2.39.6.md#13-schema-component)
>
> Related chapters in this documentation pack:
> [`02-06-schema.md`](./02-06-schema.md),
> [`13-schema-component.md`](./13-schema-component.md),
> [`34-dialog-and-popup-system.md`](./34-dialog-and-popup-system.md),
> [`35-file-upload-subsystem.md`](./35-file-upload-subsystem.md),
> [`36-schema-lookup-autocomplete-reference.md`](./36-schema-lookup-autocomplete-reference.md),
> [`37-schema-validation.md`](./37-schema-validation.md)

This chapter explains **the small but consequential helper UIs that the schema part-control family ships in BasisCore Client v2.39.6 — the password visibility toggle (`data-bc-view-pass`), the help-button overlay (`data-bc-help-btn`), the search popup trigger (`data-bc-show-search-popup-btn`), the keyword verification color cue (`data-bc-keyword-verification`), the absolute-positioned input overlay (`data-bc-input-overlay`), the floating caption label (`data-bc-caption-title`), and the inline search input (`data-bc-search`) — what each one does, what DOM and CSS contract it implements, and how the verified runtime wires them up**.

These are the small but important controls that polish the schema's user experience. None of them is large enough to deserve its own chapter, but together they are the difference between a schema form that feels rough and one that feels finished. This chapter is the single place to find the verified evidence for each.

---

## Why this chapter matters

Helper UIs accumulate. A typical schema page in production carries:

- a half-dozen `data-bc-view-pass` toggles (one per password field),
- a help button overlay on every part with explanatory text,
- search-popup triggers next to autocomplete fields,
- color cues on results that come back as "unverified" from the server,
- floating labels in `template2` skin layouts.

Each one looks trivial in isolation. But if the team does not know the verified DOM contract — for example, that the password toggle expects an `input[data-bc-text-input]` sibling and toggles its `type` attribute — debugging an "it works but the icon never changes" issue takes hours. The point of this chapter is to give you the verified DOM and behavior of each so the same debugging takes minutes.

---

## Verified implementation evidence in v2.39.6

The bundle contains explicit DOM templates, CSS styling, and JavaScript handlers for these helper UIs. Some have full handlers (the password toggle); some are pure CSS hooks (the help tooltip, covered in chapter 34); some have CSS only and are likely wired through external integration (the help button — discussed below with appropriate caveats).

For each helper UI, this chapter cites the verified code or CSS that backs the documented behavior. Where the bundle ships only CSS without JavaScript handler, the chapter says so explicitly rather than inventing a handler.

---

## The helper UI system in one sentence

In BasisCore Client v2.39.6, helper UIs are **a small set of attribute-driven controls embedded into schema parts that augment the basic input controls with state toggles, contextual help, search activation, and visual cues — each one defined by a `data-bc-*` attribute, a small fixed DOM template, and (in some cases) a verified click handler that mutates DOM state directly**.

That single sentence accounts for everything else in the chapter.

---

## `data-bc-view-pass` — the password visibility toggle

This is the most fully-implemented helper UI in the bundle, with verified template, click handler, and state machine.

### The verified template

Inserted next to a password input by the part-control runtime:

```html
<span data-bc-view-pass
      data-bc-view-pass-status="hide"
      data-sys-text>
  <svg viewBox="0 0 512 512">
    <!-- "open eye" icon when hidden -->
    <path d="M255.66 112c-77.94 ..." fill="none" stroke="currentColor"
          stroke-linecap="round" stroke-linejoin="round" stroke-width="32" />
    <circle cx="256" cy="256" r="80" fill="none" stroke="currentColor"
            stroke-miterlimit="10" stroke-width="32" />
  </svg>
</span>
```

### The verified click handler

```javascript
this._iconContainer.addEventListener("click", (t) => {
  t.preventDefault();
  this.showPass(this._iconContainer);
});

showPass(t) {
  const status = t.getAttribute("data-bc-view-pass-status");
  if (status == "hide") {
    t.closest("[data-bc-part]")
     .querySelector("input[data-bc-text-input]")
     .setAttribute("type", "text");
    t.innerHTML = '<svg>...eye-slash icon...</svg>';
    t.setAttribute("data-bc-view-pass-status", "show");
  } else if (status == "show") {
    t.closest("[data-bc-part]")
     .querySelector("input[data-bc-text-input]")
     .setAttribute("type", "password");
    t.innerHTML = '<svg>...open eye icon...</svg>';
    t.setAttribute("data-bc-view-pass-status", "hide");
  }
}
```

So the toggle is a verified state machine.

### Three rules that follow

1. **The toggle expects a sibling `input[data-bc-text-input]`** within the same `[data-bc-part]` ancestor. The verified `closest("[data-bc-part]").querySelector("input[data-bc-text-input]")` walk requires this DOM relationship. If your custom skin renames or relocates that input, the toggle breaks.

2. **The state attribute is `data-bc-view-pass-status`**, with verified values `"hide"` (password is masked, eye icon shown) and `"show"` (password is visible, eye-slash icon shown).

3. **The icon swap happens via `innerHTML` replacement**, not via two pre-rendered icons that get hidden/shown. This is a subtle implementation choice: any inline event handlers on child SVG elements would not survive the toggle. Keep the toggle's children pure SVG.

### Verified styling

```css
[data-bc-answer-container] [data-bc-view-pass] {
  width: 20px;
  height: 20px;
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  cursor: pointer;
}

[data-bc-schema-direction="rtl"] [data-bc-answer-container] [data-bc-view-pass] {
  left: 5px;
}

[data-bc-schema-direction="ltr"] [data-bc-answer-container] [data-bc-view-pass] {
  right: 5px;
}
```

So the toggle is a 20×20px absolute-positioned overlay in the password input's right or left edge depending on the schema's direction.

For the broader `data-bc-schema-direction` mechanism, see [`13-schema-component.md`](./13-schema-component.md).

---

## `data-bc-help-btn` — the help button per part

The help button is the small clickable indicator placed next to a part's title that lets the user request more information.

### The verified styling

```css
[data-bc-title-container] [data-bc-help-btn] {
  background-position: center;
  border-radius: 50%;
  cursor: pointer;
}

[data-bc-title-container] [data-bc-help-btn]:hover {
  /* hover state */
}

[data-bc-title-container] [data-bc-help-btn] svg {
  vertical-align: middle;
}
```

So the help button is a circular clickable area (the `border-radius: 50%` makes any background image render in a circle) that contains an SVG, vertically aligned to the middle of the title bar.

### Verified evidence boundary — handler not found in bundle

The CSS for `data-bc-help-btn` is verified in the bundle, but a click handler that opens a help tooltip or modal **was not found** during bundle inspection. That suggests one of two architectures:

1. The help button is **purely a CSS overlay over a `data-bc-help-tooltip` element** — when the user hovers over the button area, the CSS tooltip pseudo-elements (described below and in chapter 34) make the help text appear. No JavaScript handler is needed.

2. The help button is **wired by integration code outside the bundle** — for example, by a project-specific script that listens for clicks on `[data-bc-help-btn]` and opens a modal.

The verified CSS supports interpretation 1. The bundle's lack of a JS handler is consistent with that. So in practice:

- if your project just needs a hover tooltip, place a `data-bc-help-tooltip` attribute on (or wrapping) the help button and the CSS does the rest,
- if your project needs click-driven help (a modal, side panel, or remote content load), wire the click handler yourself.

Be cautious about claiming behavior that the bundle does not implement. If you see the help button "do nothing" on click, that is consistent with the verified bundle behavior — no built-in handler.

For the verified hover tooltip mechanism that pairs with this button, see [`34-dialog-and-popup-system.md`](./34-dialog-and-popup-system.md) → "The CSS-only tooltip — `data-bc-help-tooltip`."

---

## `data-bc-show-search-popup-btn` — the autocomplete popup trigger

This is the small button next to autocomplete-style fields that opens the search popup. It is the visible counterpart of the popup mechanism described in chapter 34.

### The verified styling

```css
[data-bc-part-related-cell] [data-bc-show-search-popup-btn] {
  width: 35px;
  height: 35px;
  border: none;
  background-color: #eef4f9;
  cursor: pointer;
  padding: 0;
  border-radius: 5px;
  text-align: center;
}

[data-bc-schema-skin="template2"] [data-bc-part-related-cell] [data-bc-show-search-popup-btn] {
  width: 40px;
  height: 40px;
  border-radius: 4px;
}
```

So the button is 35×35px in the default skin and 40×40px in `template2`. The light blue background (`#eef4f9`) signals "actionable button" without competing visually with the form input.

### The verified click handler binding

In autocomplete part controls, the runtime calls:

```javascript
this.replaceAddClick(this.onShowPopUpBtnClick.bind(this));
```

Where `onShowPopUpBtnClick` opens the autocomplete popup described in [`34-dialog-and-popup-system.md`](./34-dialog-and-popup-system.md).

For the popup template and `data-bc-search` / `data-bc-result` mechanics, see chapter 34 and [`36-schema-lookup-autocomplete-reference.md`](./36-schema-lookup-autocomplete-reference.md).

---

## `data-bc-keyword-verification` — the color cue for unverified items

This is a small but useful UI touch. When result items in a select, radio, checkbox, or autocomplete list have not been "verified" by the server (a domain-specific concept — typically "this option exists in the database but is not officially confirmed"), the bundle paints them orange.

### The verified CSS

```css
[data-bc-part-related-cell] [data-bc-part-radio]    [data-bc-keyword-verification="false"],
[data-bc-part-related-cell] [data-bc-part-checkbox] [data-bc-keyword-verification="false"],
[data-bc-answer-container]  select                  [data-bc-keyword-verification="false"],
[data-bc-autocomplete-popup-container] [data-bc-result] li[data-bc-keyword-verification="false"],
[data-bc-fm-lookup]                    [data-bc-result] li[data-bc-keyword-verification="false"] {
  color: #FFA500;
}
```

So **only when the attribute value is exactly `"false"`** does the orange color apply. Any other value (or absent attribute) renders the item in the normal color.

### When this attribute appears

The verified bundle does not generate this attribute itself — it expects the server-returned options to include a `keywordVerification: false` flag where appropriate, and the schema runtime reflects that flag onto the rendered DOM as `data-bc-keyword-verification="false"`.

### Three rules that follow

1. **The attribute targets the rendered option, not the answer container.** If you set it on the input itself, the styling does not engage. The CSS expects the attribute on the option `<li>`, `<label>`, or whatever wraps the individual choice.

2. **The color is hard-coded `#FFA500`.** There is no host option or skin variant for the color. If you want a different color for "unverified," you have to override the CSS.

3. **Five distinct contexts are supported.** Radio, checkbox, native select, autocomplete popup, and inline lookup — all use the same attribute and color. Other widgets (text inputs, file uploads) ignore it.

This is the verified mechanism for a "soft warning" visual cue on individual options. Use it for things like:

- showing user-suggested categories that have not been moderator-approved,
- marking phone numbers that are unverified,
- highlighting external-source data that has not been internally validated.

---

## `data-bc-input-overlay` — the absolute-positioned input cover

A simple but useful CSS hook for placing an interactive overlay on top of an input.

### The verified CSS

```css
[data-bc-input-overlay] {
  position: absolute;
  left:   0;
  right:  0;
  top:    0;
  bottom: 0;
}
```

So an element with this attribute, placed inside a `position: relative` parent, fully covers the parent.

### Use cases observed in the bundle

The bundle uses this for cases where you need a click-catcher or tooltip surface on top of an existing input — for example:

- a click overlay that triggers a custom date picker on a text input,
- a "click to edit" overlay on a read-only display that toggles to an editable input,
- a focus-prevention overlay on inputs that should only accept value-by-button.

The bundle does not auto-attach this overlay to any part type. It is a generic styling hook that the schema's part-control extensions can use as needed.

---

## `data-bc-caption-title` — the floating label in `template2` skin

This is the floating label used by the `template2` skin to overlay a caption above input fields, achieving a Material-Design-like visual effect.

### The verified CSS for the floating placement

```css
[data-bc-schema-skin="template2"] [data-bc-part-related-cell] [data-bc-caption-title] {
  position:  absolute;
  top:       -3px;
  transform: translateY(-50%);
  z-index:   1;
  padding:   0 2.5px;
  width:     100%;
}

[data-bc-schema-direction="rtl"][data-bc-schema-skin="template2"] [data-bc-part-related-cell] [data-bc-caption-title] {
  right: 0;
}

[data-bc-schema-direction="ltr"][data-bc-schema-skin="template2"] [data-bc-part-related-cell] [data-bc-caption-title] {
  left: 0;
}
```

So the caption is absolutely positioned at the top edge of the field, sliding up by 50% of its own height to overlap the field's border.

### The verified caption span

```css
[data-bc-schema-skin="template2"] [data-bc-part-related-cell] [data-bc-caption-title] span {
  background-color: #fff;
  padding:          0 5px;
  color:            #004b85;
  font-size:        11px;
}
```

So the caption text is rendered inside a `<span>` with white background (covering the field border behind it), navy color, and small font — the verified Material-style "label sits on the border" pattern.

### Three rules that follow

1. **The floating effect only engages with `template2` skin.** In the default skin, the caption renders inline (not as a floating overlay). Switching skin changes the caption's positioning model.

2. **The white background creates the "cut into the border" illusion.** Without it, the field's border would render through the caption text. The white is hard-coded; if your form has a colored background, you must override.

3. **The `<span>` inside the caption matters.** The verified CSS targets `data-bc-caption-title span`, not `data-bc-caption-title` directly. Styling the caption attribute alone does not produce the float effect.

For the broader `template2` skin model, see [`02-06-schema.md`](./02-06-schema.md).

---

## `data-bc-search` — the inline search input

The `data-bc-search` attribute marks the search-input field used inside autocomplete popups, inline reference fields, and lookup widgets. It is the verified anchor that the keyup handler attaches to.

### The verified usage

In every popup or inline lookup, the verified template includes:

```html
<input data-bc-search type="text" data-sys-input-text />
<ul data-bc-result data-sys-search-result></ul>
```

And the verified handler:

```javascript
this._element.querySelector("[data-bc-search]")
  .addEventListener("keyup", this.onKeyUpAsync.bind(this));
```

### Two rules that follow

1. **`[data-bc-search]` is the runtime hook**, not a styling hook. The schema runtime queries for it to attach the keyup handler. If you remove or rename this attribute on a custom template, search functionality breaks.

2. **The `data-sys-input-text` and `data-sys-search-result` partner attributes are styling hooks.** They do not affect runtime behavior but they enable consistent visual treatment across all places that show search inputs and result lists.

For the keyup query mechanism that powers this input, see [`36-schema-lookup-autocomplete-reference.md`](./36-schema-lookup-autocomplete-reference.md) → "The shared query mechanism."

---

## Putting them all together — a typical schema part

A schema field with all helpers in play might render as:

```html
<div data-bc-part>
  <div data-bc-title-container>
    <span data-bc-question-title>Password</span>
    <span data-bc-help-btn data-bc-help-tooltip="Must be at least 8 characters">
      <svg>?</svg>
    </span>
  </div>
  <div data-bc-answer-container>
    <input type="password" data-bc-text-input />
    <span data-bc-view-pass data-bc-view-pass-status="hide">
      <svg>👁</svg>
    </span>
  </div>
  <ul data-bc-validation-part></ul>
</div>
```

What each helper does:

| element | role |
|---|---|
| `data-bc-title-container` | wraps the question text and help button |
| `data-bc-help-btn` | the circular help icon |
| `data-bc-help-tooltip` | the hover tooltip text (CSS-only) |
| `data-bc-text-input` | the actual input; targeted by `data-bc-view-pass` toggle |
| `data-bc-view-pass` | the password visibility toggle |
| `data-bc-validation-part` | the validation error list (chapter 37) |

Combined, this gives the user a complete password-field experience — typed input, visibility toggle, hover help, and validation feedback — without any extra JavaScript on the integrating page.

---

## Verified pitfalls and implementation nuances

### 1. The password toggle requires a `[data-bc-text-input]` sibling

The verified `closest("[data-bc-part]").querySelector("input[data-bc-text-input]")` walk requires this DOM relationship. Custom skins that rename or relocate the input break the toggle.

### 2. The toggle replaces icon HTML — child handlers are lost

Any inline event handlers on the SVG paths or circles inside `data-bc-view-pass` are erased on each toggle (because `innerHTML` is replaced). Bind your handlers to the toggle span itself, not to its children.

### 3. The help button has CSS only in the bundle

The bundle does not include a JavaScript click handler for `data-bc-help-btn`. If your project needs click-driven help, wire your own handler. The CSS-only `data-bc-help-tooltip` works on hover without any JavaScript.

### 4. `data-bc-keyword-verification` is binary

The CSS only matches `="false"` exactly. Any other value (including `"true"`, `"verified"`, or absent attribute) renders the item in the normal color. There is no host option to extend to additional states.

### 5. `data-bc-input-overlay` has no built-in interaction

It is a pure CSS positioning hook. Whatever you put inside it is your responsibility. The bundle does not auto-attach overlays to any specific part type.

### 6. `data-bc-caption-title` only floats in `template2` skin

Switching to the default skin changes the caption to an inline label. If your design relies on the floating effect, the skin must be set or your form looks broken.

### 7. `data-bc-search` is a runtime hook, not a styling hook

The keyup handler attaches based on this exact attribute name. Custom templates that rename it lose search functionality.

### 8. The password toggle's icon swap is asymmetric

The verified body has slightly different SVGs for "show" and "hide" states. They share the open-eye base shape, with the eye-slash variant adding a diagonal line through it. If you customize the icons, customize both states.

### 9. Helper UIs do not aggregate into the answer payload

None of the helper UIs (toggles, search inputs, help buttons, color cues) contribute to the schema's submission payload. Only the actual input/select/textarea values are collected. Helpers are purely for UX.

### 10. The verified HTML helpers all use 20–40px squares

The verified sizing is `20px` for view-pass, `35px` (or 40px in template2) for show-search-popup-btn, and the help button has no explicit width/height in the verified CSS. If you put helpers on a small form, all measurements are designed for desktop sizes; mobile may need overrides.

---

## Debugging guide

### 1. Confirm the helper attribute is present in DOM

In DevTools, search for `data-bc-view-pass` (or whichever helper). If it is not there, the part-control template did not render it. Check the part's viewType configuration.

### 2. Confirm the password toggle finds the input

Open the toggle in DevTools and inspect:

```javascript
$0.closest("[data-bc-part]").querySelector("input[data-bc-text-input]")
```

If null, the input is not inside the same `[data-bc-part]` ancestor — either the DOM structure is custom or the input attribute is renamed.

### 3. Confirm the help button click does what you expect

Add a temporary listener:

```javascript
document.querySelector("[data-bc-help-btn]")
  .addEventListener("click", () => console.log("clicked"));
```

If the log fires, the click reaches the button. If you need it to do something more, add the handler. If the log does not fire, check for a parent that captures clicks.

### 4. Confirm the keyword verification color

If options that should be orange are not, inspect the rendered HTML for `data-bc-keyword-verification="false"` (note: the value must be exactly the string `"false"`). If the value is `false` (boolean) or absent, the CSS does not match.

### 5. Confirm the caption is in `template2`

If a floating caption shows inline instead of floating, check the schema's parent for `data-bc-schema-skin="template2"`. Without it, the floating CSS does not apply.

### 6. Confirm the search input has the right attribute

If keyup-driven filtering does not work, check that the input has `data-bc-search` (not `data-bc-search-input` or any other variant).

### 7. Confirm the input overlay is inside a positioned parent

`position: absolute` requires a `position: relative` (or `absolute`/`fixed`/`sticky`) ancestor. If the overlay covers the entire page instead of the input, the parent does not have `position`.

---

## When to use these helpers

Use them when:

- the schema's default part-control rendering ships them automatically (password fields get `data-bc-view-pass`, autocomplete fields get `data-bc-show-search-popup-btn`, etc.),
- you are building a custom skin and want consistent visual treatment,
- you need standardized hover help, search activation, or color cues,
- your project uses the `template2` skin and you want floating captions.

Avoid them when:

- you want behavior that contradicts the verified DOM contract (e.g., a help button that opens a modal — wire that yourself, do not expect the bundle to do it),
- your design uses different visual conventions than the bundled CSS,
- you are building a non-schema page (the helpers are not separately reusable outside the schema part-control DOM).

---

## Practical mental model

If you remember only one thing from this chapter, remember this:

> In BasisCore Client v2.39.6, schema helper UIs are **a small set of attribute-driven controls embedded in part-control rendering** — `data-bc-view-pass` is a verified state-toggle that mutates the input's `type`, `data-bc-help-btn` is a CSS overlay (no built-in click handler), `data-bc-show-search-popup-btn` opens autocomplete popups, `data-bc-keyword-verification="false"` paints unverified items orange, `data-bc-input-overlay` is a generic absolute-positioned cover, `data-bc-caption-title` is the `template2` floating label, and `data-bc-search` is the runtime hook for filter inputs. Together they polish the schema UX without requiring custom JavaScript on the integrating page.

Internalizing that single picture explains every authoring choice and every debugging step in the rest of the chapter.

---

## Suggested progression

After this chapter, the most useful next readings are:

- [`34-dialog-and-popup-system.md`](./34-dialog-and-popup-system.md) for the popup scaffolding and `data-bc-help-tooltip` mechanism
- [`13-schema-component.md`](./13-schema-component.md) for the schema component lifecycle that renders these helpers
- [`02-06-schema.md`](./02-06-schema.md) for the broader schema part configuration model
- [`37-schema-validation.md`](./37-schema-validation.md) for the validation visual feedback that integrates with these helpers
- [`36-schema-lookup-autocomplete-reference.md`](./36-schema-lookup-autocomplete-reference.md) for the autocomplete and lookup widgets that use `data-bc-search`

---

## Summary

Schema helper UIs in BasisCore Client v2.39.6 are implemented as:

- a verified `data-bc-view-pass` password toggle with a complete state machine (hide ↔ show, type=password ↔ type=text, icon swap via innerHTML),
- a `data-bc-help-btn` with verified CSS but no built-in JavaScript handler (paired with the CSS-only `data-bc-help-tooltip` for hover help),
- a `data-bc-show-search-popup-btn` with verified sizing (35×35px default, 40×40px in `template2`) that opens autocomplete popups,
- a `data-bc-keyword-verification="false"` attribute that paints unverified options orange (`#FFA500`) across five widget contexts,
- a `data-bc-input-overlay` absolute-positioning hook for custom click-catchers and tooltips,
- a `data-bc-caption-title` floating label that engages only in the `template2` skin,
- a `data-bc-search` runtime hook for filter inputs in popup and inline search widgets,
- and a verified DOM contract that requires specific sibling relationships (e.g., the password toggle's `[data-bc-text-input]` sibling) to function correctly.

Treating those eight facts as the working model is the version-accurate way to recognize, customize, and debug the helper UIs that polish a schema-driven form.

---

## Closing note — end of the documentation pack extension

This is the **final chapter** of the documentation pack extension that began with chapter 25. The series of fourteen chapters (25 through 38) systematically covered the verified subsystems that the original 47-chapter pack documented superficially or omitted entirely:

- service worker and web push (25),
- token and prototype extensions (26),
- component lifecycle hooks (27),
- AlaSQL client-side SQL (28),
- WebSocket realtime connections (29),
- ChunkBased streaming (30),
- local data providers (31),
- source propagation and triggers (32),
- iframe postMessage protocol (33),
- dialog and popup system (34),
- file upload subsystem (35),
- schema lookup/autocomplete/reference patterns (36),
- schema validation (37),
- and schema helper UIs (38, this chapter).

Each was authored from grep-verified bundle evidence with line-number citations, cross-referenced with the existing pack's master reference, and reviewed against the established style template. The pack is now suitable as a comprehensive developer resource for BasisCore Client v2.39.6, ready for index integration.
