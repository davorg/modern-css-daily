---
title: "line-break"
date: 2026-11-29
categories: ["CSS"]
tags: ["line-break"]
layout: single
source: "https://drafts.csswg.org/css-text-3/#line-break-property"
---

The CSS `line-break` property controls how strictly a browser applies line-breaking rules within an element, especially around punctuation and symbols in Chinese, Japanese, and Korean text. It is inherited, so setting it on a container affects its descendants unless overridden.

`line-break` is defined in CSS Text Module Level 3. The linked specification is a CSS Working Group Editor’s Draft: it is standards-track work, but draft wording may still change. The feature should not be tied to a guessed introduction date.

The current syntax provides five values:

- `auto`: lets the browser choose appropriate line-breaking restrictions.
- `loose`: uses the least restrictive rules, which can suit short lines.
- `normal`: applies the usual line-breaking rules.
- `strict`: applies more restrictive rules, particularly around CJK punctuation.
- `anywhere`: allows wrapping around every typographic character unit, disregarding normal line-breaking prohibitions.

A minimal example:

```html
<p lang="ja" class="headline">
  CSSで日本語の改行規則を制御します。
</p>
```

```css
.headline {
  line-break: strict;
}
```

This is useful in multilingual layouts where automatic wrapping can leave opening or closing punctuation in typographically undesirable positions. Headlines, narrow cards, vertical navigation, captions, and other space-constrained components can benefit from choosing stricter or looser rules.

The `lang` attribute matters. Line-breaking behavior can depend on the content language, so authors should identify text correctly rather than relying on the browser to infer it. For ordinary Latin text, the differences among `loose`, `normal`, and `strict` may be limited; the property is primarily intended to refine conventions used in CJK typography.

Use `anywhere` carefully. It is an aggressive option that can prevent overflow, but it may produce breaks that are distracting or inappropriate for normal prose. It should not be treated as a universal fix for layout problems.

Browser behavior and support for individual values can differ, particularly in typographic edge cases. Test with the actual languages, punctuation, writing modes, and layout widths your site uses. If a particular value is essential, feature queries can provide a guarded enhancement:

```css
@supports (line-break: strict) {
  .headline {
    line-break: strict;
  }
}
```

Because the initial value is `auto`, unsupported declarations still leave the browser’s default line-breaking behavior in place.

Further reading: [CSS Text Module Level 3 — `line-break`](https://drafts.csswg.org/css-text-3/#line-break-property)
