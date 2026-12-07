---
title: "forced-colors"
date: 2026-12-07
categories: ["CSS"]
tags: ["forced-colors"]
layout: single
source: "https://drafts.csswg.org/mediaqueries-5/#forced-colors"
---

`forced-colors` is a CSS media feature that detects whether the user agent is enforcing a limited, user-selected color palette. This mode is commonly used to improve readability and contrast by overriding some author-defined colors.

The feature is defined in CSS Media Queries Level 5, which is currently an Editor’s Draft rather than a final W3C Recommendation. The specification defines two values:

- `none`: forced colors mode is not active.
- `active`: forced colors mode is active.

A minimal query looks like this:

```css
@media (forced-colors: active) {
  .status-badge {
    border: 2px solid;
  }
}
```

This example adds a visible boundary without relying on a particular color. That matters because, in forced colors mode, the browser may replace author-selected colors for text, backgrounds, borders, outlines, SVG painting, and other affected properties. Shadows may also stop providing useful visual separation.

The feature is useful today because many interfaces communicate state through color alone. A pale background might distinguish a selected item, red and green might identify errors and success, or a box shadow might separate a dialog from the page. When a forced palette is applied, those distinctions can disappear.

Use the media query to restore distinctions through structure: borders, outlines, spacing, text labels, underlines, or different shapes. The specification also says that the active palette is exposed through CSS system colors, allowing styles to work with colors chosen by the user agent rather than assuming a particular high-contrast theme.

There are important caveats. `forced-colors: active` does not identify a particular operating system, theme, or set of colors. Do not assume that the palette is simply black and white, or that it always has a dark background. The user agent also sets an appropriate `prefers-color-scheme` value based on the palette.

Support should be checked for the browsers relevant to your project; unsupported browsers will not apply the media-query block. More importantly, test with an actual forced colors mode when possible. Emulation and visual inspection can help, but they may not reveal every issue, especially controls or states that depend entirely on subtle color differences.

Treat `forced-colors` as an enhancement to semantic markup and robust visual design—not as a replacement for them.

**Further reading:** [CSS Media Queries Level 5: Detecting Forced Colors Mode](https://drafts.csswg.org/mediaqueries-5/#forced-colors)
