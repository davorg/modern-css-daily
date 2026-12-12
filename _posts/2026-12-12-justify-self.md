---
title: "justify-self"
date: 2026-12-12
categories: ["CSS"]
tags: ["justify-self"]
layout: single
source: "https://drafts.csswg.org/css-align-3/#propdef-justify-self"
---

`justify-self` controls how an individual box is aligned within its alignment container along the **inline axis**—the row axis in grid layout. Because it follows the document’s writing mode, values such as `start` and `end` are preferable when the intended alignment is logical rather than specifically left or right.

The property is defined in CSS Box Alignment Module Level 3, where alignment behavior is shared across layout systems. That module is still a draft standard, so details may continue to evolve; there is no need to associate the feature with a single introduction date.

A common use is overriding the alignment of one grid item:

```html
<div class="toolbar">
  <button>Save changes</button>
</div>
```

```css
.toolbar {
  display: grid;
}

.toolbar button {
  justify-self: end;
}
```

Here, the button is placed at the inline-end edge of its grid area. In a typical left-to-right horizontal writing mode, that means the right edge. In another writing mode or direction, the physical result may differ.

Useful values include `start`, `end`, `center`, and `stretch`. The initial value is `auto`, which generally allows the container’s `justify-items` value to determine the item’s alignment. This makes the distinction straightforward:

- `justify-items` sets the default alignment for a container’s children.
- `justify-self` overrides that alignment for one item.
- `justify-content` distributes space for the layout’s contents as a whole rather than positioning one item inside its own area.

This is useful today for interface details such as aligning one button, badge, image, or status label without adding wrapper elements or relying on physical-direction margins. It also produces layouts that adapt more naturally to right-to-left text and vertical writing modes.

There are caveats. Most importantly, `justify-self` does not apply to flex items; flexbox main-axis alignment is handled through features such as `justify-content` and auto margins. The property also needs available space in the alignment container to produce a visible movement. Auto margins can take precedence over self-alignment, and sizing constraints may limit the result.

Although grid is a practical and widely implemented context for `justify-self`, support and behavior should still be checked for the specific layout mode and browsers your project targets. Use feature testing, compatibility data, and real-browser testing rather than assuming identical behavior everywhere.

Further reading: [CSS Box Alignment Module Level 3 — `justify-self`](https://drafts.csswg.org/css-align-3/#propdef-justify-self)
