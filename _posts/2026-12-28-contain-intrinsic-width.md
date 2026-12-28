---
title: "contain-intrinsic-width"
date: 2026-12-28
categories: ["CSS"]
tags: ["contain-intrinsic-width"]
layout: single
source: "https://drafts.csswg.org/css-sizing-4/#propdef-contain-intrinsic-width"
---

`contain-intrinsic-width` provides a placeholder intrinsic width for an element whose contents are subject to size containment. Normally, size containment prevents descendants from contributing to the element’s size, effectively sizing it as though it were empty. This property lets the browser use a specified intrinsic inner width instead.

The property is defined in CSS Box Sizing Module Level 4, which is currently an Editor’s Draft. It should therefore be treated as a draft feature whose details may still change.

A practical use is pairing it with `content-visibility: auto`:

```css
.card {
  content-visibility: auto;
  contain-intrinsic-width: auto 20rem;
}
```

When `.card` is skipped because it is not relevant to the user, size containment applies and `20rem` acts as the fallback intrinsic width. The `auto` keyword tells the browser to use the element’s last remembered width when one is available, falling back to `20rem` otherwise.

The property also accepts a nonnegative length by itself, or `none`. Its initial value is `none`.

This is useful because containment-based performance techniques can otherwise produce unexpected geometry. If a component’s width normally depends on its descendants, removing those descendants from sizing calculations can make the component collapse or change the dimensions of a grid, horizontal scroller, or shrink-to-fit layout. Providing a realistic placeholder helps preserve layout while the browser skips rendering work. When a remembered size is available, the `auto <length>` form can further reduce layout shifts by reusing the element’s previous dimensions.

There are several caveats. `contain-intrinsic-width` is not a replacement for `width`, `min-width`, or `max-width`: it supplies an intrinsic size only when the relevant size containment is active. It also does not enable containment or improve performance by itself. In addition, this is the physical width property; writing-mode-sensitive designs may need to consider the corresponding logical sizing properties defined by the specification.

Browser support should be checked for the environments you target, especially because this feature comes from a draft module. Use it as a progressive enhancement where appropriate. Unsupported browsers will ignore the declaration, and support can be tested with `@supports (contain-intrinsic-width: 20rem)`.

Further reading: [CSS Box Sizing Module Level 4 — `contain-intrinsic-width`](https://drafts.csswg.org/css-sizing-4/#propdef-contain-intrinsic-width)
