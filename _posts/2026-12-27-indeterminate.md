---
title: ":indeterminate"
date: 2026-12-27
categories: ["CSS"]
tags: [":indeterminate"]
layout: single
source: "https://drafts.csswg.org/selectors/#indeterminate-pseudo"
---

`:indeterminate` is a CSS pseudo-class for form controls and other UI elements whose state is neither fully selected nor unselected. It lets styles follow the element’s actual state without adding and synchronizing a separate class.

The pseudo-class is defined in Selectors Level 4. That specification remains a draft, so it should not be described as a finalized Recommendation. The specification leaves host languages to determine which elements can be indeterminate. In HTML, relevant cases include:

- A checkbox whose `indeterminate` IDL property is `true`.
- A radio-button group in which no radio button is checked.
- A `<progress>` element without a `value`, representing unknown progress.

A common use is a “Select all” checkbox that represents a partially selected group:

```html
<style>
  input:indeterminate + label {
    font-weight: bold;
  }
</style>

<input type="checkbox" id="select-all">
<label for="select-all">Select all items</label>

<script>
  document.querySelector("#select-all").indeterminate = true;
</script>
```

There is no HTML `indeterminate` attribute for checkboxes. The example therefore sets the DOM property with JavaScript. Once set, the selector matches automatically; no extra CSS class is required.

This is useful today because indeterminate state is often meaningful application state. A parent checkbox can show that only some child options are selected, while an indeterminate progress bar can indicate that work is happening but its completion percentage is unknown. Styling these states directly reduces the risk that a class and the underlying control state drift apart.

There are some caveats. `:indeterminate` only selects an existing state—it does not create or manage that state. Checkbox logic still needs JavaScript, and user interaction may change or clear the property, so applications should update it whenever related selections change. Indeterminate checkedness is also separate from a checkbox’s submitted form value; do not treat it as a third submitted value automatically.

Exact matching behavior depends on the document language, and rendering can vary across controls and browsers. Test the particular elements and styling properties your project uses in its supported browsers rather than assuming identical presentation. Finally, visual styling should complement clear labels and sound form semantics, not replace them.

Further reading: [Selectors Level 4 — The Indeterminate-value Pseudo-class](https://drafts.csswg.org/selectors/#indeterminate-pseudo)
