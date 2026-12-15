---
title: "font-synthesis-small-caps"
date: 2026-12-15
categories: ["CSS"]
tags: ["font-synthesis-small-caps"]
layout: single
source: "https://drafts.csswg.org/css-fonts-4/#font-synthesis-small-caps"
---

`font-synthesis-small-caps` controls whether a browser may create synthetic small-cap glyphs when the selected font does not provide genuine small caps.

Browsers can simulate small caps by scaling down uppercase letters. This preserves the visual distinction between uppercase and lowercase text, but the result is often typographically inferior: strokes may look too thin, spacing may be awkward, and the simulated letters may not align well with the font’s intended proportions.

The property accepts two values:

- `auto` allows the browser to synthesize small caps when necessary. This is the initial value.
- `none` prevents synthetic small caps.

A minimal example combines it with `font-variant-caps`, which actually requests small-cap forms:

```css
.abbreviation {
  font-variant-caps: small-caps;
  font-synthesis-small-caps: none;
}
```

This tells the browser to use small caps for `.abbreviation`, but not to fake them by shrinking capital letters if the chosen font lacks suitable glyphs.

The property is useful when typographic quality matters more than approximating the requested style. For example, a design system may use a font with carefully drawn OpenType small caps for abbreviations, headings, or publication metadata. Disabling synthesis prevents a fallback font—or an incorrectly loaded font—from silently producing noticeably weaker imitations.

It also gives developers more precise control than disabling every kind of font synthesis. You can prohibit synthetic small caps while retaining the browser’s normal behavior for other synthesized font characteristics.

There are important caveats. Setting `font-synthesis-small-caps: none` does not add small-cap glyphs to a font, nor does it guarantee that genuine small caps will appear. The result still depends on the available fonts, their supported features, font matching, and fallback behavior. Test with the actual font files and content used by your site.

Implementation support should also be checked for your target browsers. Browsers that do not recognize the property will ignore the declaration and may continue synthesizing small caps. Feature queries can test whether the syntax is recognized, but they cannot confirm that a particular font contains well-designed small-cap glyphs.

`font-synthesis-small-caps` is defined in CSS Fonts Module Level 4. That module remains draft standards work rather than a finalized W3C Recommendation, so implementations and the specification may continue to evolve.

**Further reading:** [CSS Fonts Module Level 4: `font-synthesis-small-caps`](https://drafts.csswg.org/css-fonts-4/#font-synthesis-small-caps)
