---
title: "font-synthesis-style"
date: 2026-12-18
categories: ["CSS"]
tags: ["font-synthesis-style"]
layout: single
source: "https://drafts.csswg.org/css-fonts-4/#font-synthesis-style-prop"
---

When CSS requests italic or oblique text, the chosen font family may not contain a matching face. Browsers can compensate by mechanically slanting a normal face, producing a synthetic oblique style. `font-synthesis-style` controls whether that synthesis is allowed.

The property accepts two values:

- `auto`, the initial value, permits the browser to synthesize an oblique face when needed.
- `none` prevents that synthetic styling.

It is inherited, so it can be applied to a container to control all descendant text. A minimal example is:

```css
.emphasis {
  font-style: italic;
  font-synthesis-style: none;
}
```

Here, the browser still looks for an appropriate italic or oblique face, but it must not create one by artificially slanting a normal face. The exact result depends on font matching and which font resources are available.

This is useful when synthetic slanting would undermine a typeface’s design. Real italic faces often contain redrawn letterforms, adjusted spacing, and different proportions rather than simply tilted versions of upright glyphs. Preventing synthesis can therefore improve typographic consistency in editorial layouts, design systems, brand identities, and interfaces where glyph shape matters.

The property is also more focused than disabling every kind of font synthesis. It governs synthesized style only; synthesized weight and other forms of synthesis are controlled separately. That lets developers reject faux italics without necessarily changing how missing bold faces are handled.

There are important caveats. Setting `font-synthesis-style: none` does not provide an italic font. Make sure the relevant italic or oblique face is installed or loaded—typically through an appropriate web-font setup—if styled text must visibly differ from upright text. Font loading failures and user font substitutions can also affect the final rendering.

Support should be verified for the browsers required by a project rather than assumed. An unsupported browser will ignore the declaration and may continue synthesizing an oblique face. If behavior is critical, test with the actual fonts and target environments; `@supports (font-synthesis-style: none)` can be used when conditional styling is needed.

`font-synthesis-style` is defined in CSS Fonts Module Level 4, a CSS Working Group draft. Because it is part of a draft specification, developers should consult the current specification and test implementations rather than rely on a presumed implementation date or uniform behavior.

Further reading: [CSS Fonts Module Level 4 — `font-synthesis-style`](https://drafts.csswg.org/css-fonts-4/#font-synthesis-style-prop)
