---
title: "@font-feature-values"
date: 2026-11-30
categories: ["CSS"]
tags: ["@font-feature-values"]
layout: single
source: "https://drafts.csswg.org/css-fonts-4/#font-feature-values"
---

`@font-feature-values` lets CSS authors assign readable names to font-specific alternate glyph features. Instead of scattering numeric OpenType feature indexes throughout a stylesheet, you can define aliases such as `informal` or `fancy` and use them with `font-variant-alternates`.

The feature is specified in CSS Fonts Module Level 4. The linked specification is an Editor’s Draft rather than a final W3C Recommendation, so details may still change.

A minimal example looks like this:

```css
@font-feature-values "Brand Sans" {
  @styleset {
    informal: 1;
  }
}

.note {
  font-family: "Brand Sans", sans-serif;
  font-variant-alternates: styleset(informal);
}
```

Here, `informal` represents stylistic set 1 for the `"Brand Sans"` family. If that font provides the corresponding OpenType feature, text in `.note` can use its alternate glyphs.

The specification defines nested rules for the alternate categories supported by `font-variant-alternates`: `@stylistic`, `@styleset`, `@character-variant`, `@swash`, `@ornaments`, and `@annotation`. Their declared names are then referenced through matching functions such as `styleset()`.

This indirection is useful because feature numbers are font-specific and rarely communicate intent. A declaration such as `styleset(informal)` is easier to review and maintain than a bare numeric association. It also creates a central place to update mappings when a project changes fonts or when different font families assign different numbers to conceptually similar alternates.

There are important caveats. `@font-feature-values` does not load a font or discover which features it supports; use `@font-face` or another loading method separately, and consult the font’s documentation for the correct values. If the chosen font lacks the requested feature, the rule cannot manufacture the missing glyph behavior.

Mappings are associated with named font families, so fallback fonts may not interpret an alias in the same way. Browser support and interoperability can also vary. Test the exact nested rule and `font-variant-alternates` function you intend to use, and ensure that ordinary text remains acceptable when the feature is unavailable. Treat alternate glyphs as progressive enhancement unless they are thoroughly tested across your supported environments.

**Further reading:** [CSS Fonts Module Level 4: `@font-feature-values`](https://drafts.csswg.org/css-fonts-4/#font-feature-values)
