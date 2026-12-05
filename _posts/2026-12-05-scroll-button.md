---
title: "::scroll-button()"
date: 2026-12-05
categories: ["CSS"]
tags: ["::scroll-button()"]
layout: single
source: "https://drafts.csswg.org/css-overflow-5/#scroll-buttons"
---

`::scroll-button()` is a CSS pseudo-element that adds a browser-managed scrolling control to a scroll container. Activating the control scrolls the container by one page in the direction supplied as its argument. The browser also handles button semantics and disables the control when no further scrolling is possible in that direction.

The feature is currently defined in the editor’s draft of CSS Overflow Module Level 5. It is not yet a finalized web standard, so its behavior or syntax may still change.

The direction can be physical—`left`, `right`, `up`, or `down`—or logical—`block-start`, `block-end`, `inline-start`, or `inline-end`. Logical directions are often preferable because they adapt to the document’s writing mode.

Here is a minimal horizontal example:

```html
<div class="gallery">
  <article>First item</article>
  <article>Second item</article>
  <article>Third item</article>
</div>
```

```css
.gallery {
  display: flex;
  gap: 1rem;
  overflow-x: auto;
}

.gallery article {
  flex: 0 0 80%;
}

.gallery::scroll-button(inline-start) {
  content: "Previous";
}

.gallery::scroll-button(inline-end) {
  content: "Next";
}

.gallery::scroll-button(inline-start):disabled,
.gallery::scroll-button(inline-end):disabled {
  opacity: 0.4;
}
```

Setting `content` causes each generated button to appear. The `inline-start` button scrolls toward the start of the inline axis, while `inline-end` scrolls toward its end. The controls can be styled with ordinary CSS, including state selectors such as `:disabled`.

This is useful because common interfaces—carousels, tab strips, galleries, and horizontally overflowing lists—often need previous and next controls. Historically, developers have implemented those controls with extra HTML, JavaScript click handlers, scroll-distance calculations, and boundary-state management. `::scroll-button()` moves that basic behavior into the browser while keeping visual styling in CSS.

The main caveat is browser availability. Support is not universal, and a draft feature should not be the only way users can reach content. Keep the container natively scrollable, avoid hiding a usable scrollbar without an equivalent fallback, and test keyboard, touch, writing-mode, and accessibility behavior in the browsers your project supports. Use the feature as progressive enhancement unless your supported browser set is known to implement it.

Further reading: [CSS Overflow Module Level 5 — Scroll Buttons](https://drafts.csswg.org/css-overflow-5/#scroll-buttons)
