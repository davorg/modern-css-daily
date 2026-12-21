---
title: "break-inside"
date: 2026-12-21
categories: ["CSS"]
tags: ["break-inside"]
layout: single
source: "https://www.w3.org/TR/css-break-3/#break-within"
---

`break-inside` controls whether a box may be split across fragmentation boundaries, such as pages or columns. It is defined by the W3C’s CSS Fragmentation Module Level 3. The linked specification is a Candidate Recommendation, meaning the feature is on the standards track but the module is not a final W3C Recommendation.

A common use is keeping a card, figure, or short section together in a multi-column layout:

```css
.cards {
  columns: 18rem;
}

.card {
  break-inside: avoid;
}
```

Here, the browser should avoid placing the beginning of a `.card` at the bottom of one column and the remainder at the top of the next.

The property accepts the following values:

- `auto`: adds no break constraint.
- `avoid`: avoids a break inside the box.
- `avoid-page`: avoids an internal page break.
- `avoid-column`: avoids an internal column break.
- `avoid-region`: avoids an internal region break.

The more specific values are useful when the same content can appear in different fragmentation contexts. For example, `avoid-column` can keep an item intact within columns without also requesting that it remain intact when printed across pages.

This feature is useful today for multi-column content and print styles. It can reduce awkward splits in cards, code examples, figures, tables, quotations, and other components whose contents are easier to understand when kept together. It is also more precise than redesigning markup solely to influence pagination or column flow.

However, `break-inside` is a constraint, not an absolute guarantee. If a box is taller than the available page or column—or cannot fit in an empty fragment—the user agent may need to split it or otherwise relax fragmentation rules. Avoiding breaks can also create visible empty space, especially when several large elements compete for limited room.

Behavior may vary between browsers, layout modes, and print pipelines, so test the actual output environments your project supports. Also note that `break-inside` only controls breaks within a box. To control a break before or after a box, use the corresponding `break-before` or `break-after` property.

Further reading: [CSS Fragmentation Module Level 3 — Breaking Within Boxes](https://www.w3.org/TR/css-break-3/#break-within)
