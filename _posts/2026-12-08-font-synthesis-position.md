---
title: "font-synthesis-position"
date: 2026-12-08
categories: ["CSS"]
tags: ["font-synthesis-position"]
layout: single
source: "https://drafts.csswg.org/css-fonts-4/#font-synthesis-position"
---

`font-synthesis-position` controls whether a browser may synthesize subscript or superscript glyphs when a font does not provide suitable forms. It does not move text by itself; the requested position comes from `font-variant-position`.

The property accepts two values:

- `auto`, the initial value, allows synthesis.
- `none` prevents synthesis.

It is inherited, so it can be set on a container to control all descendant text.

```css
.ordinal {
  font-variant-position: super;
  font-synthesis-position: none;
}
```

```html
<p>21<span class="ordinal">st</span></p>
```

With this example, the browser requests the font’s superscript forms for “st”. If the selected font does not provide them, `font-synthesis-position: none` prevents the browser from manufacturing a substitute.

This distinction matters because designed superscript and subscript glyphs are not always just scaled-down, shifted versions of ordinary letters. A type designer may adjust their stroke weight, width, spacing, and proportions so that they remain legible and visually balanced. Synthetic forms can therefore look inconsistent, especially in carefully typeset interfaces, mathematical material, annotations, or ordinals.

The property is useful today when typographic consistency is more important than guaranteeing an apparent subscript or superscript effect. It also gives component and design-system authors a way to state that synthetic positioning is unacceptable rather than silently accepting a browser-generated approximation.

There are important caveats. Setting `font-synthesis-position: none` does not ensure that a font contains the requested variants. Test every font in your stack, including fallback fonts, because text may not receive the intended positioned appearance when those forms are unavailable. The property also does not replace other positioning techniques: HTML `<sub>` and `<sup>` commonly receive user-agent styles based on font size and vertical alignment, which are separate from the behavior controlled here.

Support should be checked for the browsers relevant to your project rather than inferred from support for `font-variant-position` or other `font-synthesis-*` properties. Unsupported browsers will ignore the declaration. Treat the result as a typographic enhancement and ensure the content remains understandable without it.

`font-synthesis-position` is defined in CSS Fonts Module Level 4. The linked specification is an Editor’s Draft, so the feature is on the standards track but the draft may still change.

**Further reading:** [CSS Fonts Module Level 4 — `font-synthesis-position`](https://drafts.csswg.org/css-fonts-4/#font-synthesis-position)
