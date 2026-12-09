---
title: "relative color syntax"
date: 2026-12-09
categories: ["CSS"]
tags: ["relative color syntax"]
layout: single
source: "https://drafts.csswg.org/css-color-5/#relative-colors"
---

Relative color syntax lets CSS derive a color from another color. Instead of repeating channel values or calculating variants in a preprocessor, you start with an “origin color,” expose its channels, and optionally modify them.

The feature is defined in CSS Color Module Level 5. That module is still a draft rather than a finalized W3C Recommendation, so implementations and details should be checked against current specifications and compatibility data.

A minimal example changes only the alpha channel:

```css
:root {
  --brand: #0b57d0;
}

.button {
  background-color: rgb(from var(--brand) r g b / 60%);
}
```

The `from` keyword introduces the origin color. In this `rgb()` function, `r`, `g`, and `b` refer to the origin color’s red, green, and blue channels. The output keeps those channels while setting alpha to `60%`.

Channels can also be adjusted with calculations:

```css
.button:hover {
  background-color: oklch(
    from var(--brand)
    calc(l * 0.85)
    c
    h
  );
}
```

Here, the origin color is converted to the output function’s color space, `oklch`. Its lightness channel `l` is reduced, while chroma `c` and hue `h` are preserved. Relative syntax is available across the color functions covered by the specification, with channel names appropriate to each function.

This is useful for design systems built around custom properties. A single token can generate translucent backgrounds, hover states, borders, or lightness variants without duplicating the source color. It also keeps the relationship between colors visible in CSS: readers can see that a hover color is derived from `--brand`, rather than having to compare unrelated literals. Because the destination function controls the color space, developers can choose spaces such as `oklch()` when perceptual adjustments are important.

There are caveats. Browser support is not universal, so verify support for the browsers and embedded web views your project targets. Where necessary, provide an earlier fallback declaration:

```css
.button {
  background-color: #6f8fcf;
  background-color: rgb(from var(--brand) r g b / 60%);
}
```

Also remember that channel meanings and ranges depend on the chosen color function. Calculations that make sense for `rgb()` channels may not make sense for `oklch()` channels. Test derived colors for contrast, gamut behavior, and accessibility rather than assuming a mathematical adjustment produces a suitable UI color.

Further reading: [CSS Color Module Level 5 — Relative Colors](https://drafts.csswg.org/css-color-5/#relative-colors)
