---
title: "writing-mode"
date: 2026-12-13
categories: ["CSS"]
tags: ["writing-mode"]
layout: single
source: "https://drafts.csswg.org/css-writing-modes-4/#block-flow"
---

The CSS `writing-mode` property controls whether lines of text are laid out horizontally or vertically and the direction in which blocks of lines progress. For example, ordinary English text usually uses horizontal lines stacked from top to bottom, while traditional Japanese layouts may use vertical lines progressing from right to left.

The property is defined in CSS Writing Modes Level 4. The cited document is a CSS Working Group Editor’s Draft, not a final Level 4 Recommendation, so draft details can still change. No precise introduction date is needed to use the feature: its core values are implemented widely enough for practical use, but developers should test the specific values they depend on.

A minimal example creates vertical text whose lines progress from right to left:

```html
<p class="vertical">A short vertical message.</p>
```

```css
.vertical {
  writing-mode: vertical-rl;
}
```

The current specification defines these values:

- `horizontal-tb`: horizontal lines, progressing from top to bottom
- `vertical-rl`: vertical lines, progressing from right to left
- `vertical-lr`: vertical lines, progressing from left to right
- `sideways-rl` and `sideways-lr`: sideways text with the corresponding block-flow direction

`writing-mode` is useful for more than reproducing traditional vertical scripts. It can support multilingual publishing, book-like headings, labels along charts, narrow navigation elements, and decorative layouts without rotating an entire box with a transform. Unlike `transform: rotate()`, it changes the element’s actual writing mode, so line layout and logical dimensions follow that mode.

It works especially well with logical properties such as `margin-block`, `padding-inline`, `block-size`, and `inline-size`. These describe spacing and sizing relative to the writing mode rather than fixed physical directions such as top or left, making components easier to reuse across horizontal and vertical layouts.

There are caveats. `writing-mode` is inherited, so applying it to a container can affect all descendants unless they override it. Existing code based on physical properties may also produce surprising results when the block and inline axes change. Glyph orientation is a related but separate concern, handled by properties such as `text-orientation`. The property changes visual layout, not document order or language semantics. Finally, test complex controls, tables, mixed-script content, and the `sideways-*` values in your target browsers rather than assuming identical behavior everywhere.

Further reading: [CSS Writing Modes Level 4 — Block Flow Direction](https://drafts.csswg.org/css-writing-modes-4/#block-flow)
