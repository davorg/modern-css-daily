---
title: "font-synthesis-weight"
date: 2026-12-31
categories: ["CSS"]
tags: ["font-synthesis-weight"]
layout: single
source: "https://drafts.csswg.org/css-fonts-4/"
---

`font-synthesis-weight` controls whether a browser may create a synthetic bold face when the requested font weight is unavailable. It is useful when a typeface has carefully designed weights and automatically thickening another face would compromise its appearance or legibility.

The property accepts two values:

- `auto`, the initial value, allows weight synthesis.
- `none` prevents weight synthesis.

It is inherited, so it can be applied to a container to control all descendant text.

```css
.article {
  font-family: "Site Text", serif;
  font-synthesis-weight: none;
}

.article strong {
  font-weight: 700;
}
```

If `"Site Text"` does not provide a suitable 700-weight face, the browser will not manufacture one by emboldening another face. It may instead use another available face selected by the font-matching process. For that reason, disabling synthesis does not guarantee that the requested weight exists or that bold text will remain visually distinct.

The feature is defined in CSS Fonts Module Level 4. That module remains a draft rather than a finalized W3C Recommendation, so details may still evolve. `font-synthesis-weight` is the weight-specific longhand; it lets authors control synthetic weight without changing the handling of other kinds of font synthesis.

This control is especially relevant today because sites commonly use variable fonts, selected webfont weights, and subsets intended to preserve a type designer’s work. Synthetic bold can alter stroke contrast, close counters, or produce inconsistent results across rendering environments. Disabling it can therefore improve visual consistency and protect scripts or designs for which algorithmic emboldening is undesirable.

There are important caveats. Do not use `none` as a substitute for supplying the weights your design needs. If bold conveys emphasis, hierarchy, or meaning, ensure that an appropriate real face is loaded and available. Otherwise, users may see little difference between normal and bold text. Also remember that this property only governs synthesis: it does not load fonts, define weights, or force a particular face to win font matching.

Browser support should be checked for the environments your project targets rather than assumed. Where unsupported, the declaration is ignored and the browser’s normal synthesis behavior applies, making the feature suitable for progressive enhancement.

Further reading: [CSS Fonts Module Level 4](https://drafts.csswg.org/css-fonts-4/)
