---
title: "block-ellipsis"
date: 2026-12-14
categories: ["CSS"]
tags: ["block-ellipsis"]
layout: single
source: "https://drafts.csswg.org/css-overflow-4/#block-ellipsis"
---

`block-ellipsis` provides an indicator when a block’s remaining content is discarded after a limited number of lines. Unlike `text-overflow`, which commonly signals clipped overflow at the inline edge of a single line, `block-ellipsis` is designed for multi-line, block-axis truncation.

The property is defined in CSS Overflow Module Level 4. That specification is still an Editor’s Draft, so the feature is not yet a stable, universally implemented part of CSS and may change before standardization.

A minimal example using the current longhand syntax is:

```css
.excerpt {
  max-lines: 3;
  continue: discard;
  block-ellipsis: "…";
}
```

Here, `max-lines` limits the block to three lines, while `continue: discard` removes the remaining content. `block-ellipsis` supplies the string displayed at the end. The browser may remove some content from the final visible line to make room for that marker.

The property accepts three forms:

- `no-ellipsis` displays no marker.
- `auto` lets the user agent choose an appropriate marker.
- A `<string>`, such as `"…"` or `" (more)"`, provides a custom marker.

`block-ellipsis` does not limit content by itself. It controls the marker associated with discarded block content, so it must be used as part of a clamping setup such as the one above. The `line-clamp` shorthand can also represent this combination, but the longhands make each role explicit.

This is useful for card grids, search results, article previews, product descriptions, and other interfaces where excerpts should occupy a predictable amount of vertical space. A custom string can communicate truncation more clearly than a visual fade or abrupt cutoff.

The main caveat is implementation support. Because this is a draft feature, do not assume that every browser recognizes these properties or behaves identically. Check current compatibility data and treat it as progressive enhancement; without support, the declarations are ignored and the full content may remain visible. Also avoid hiding essential information without providing a way to reach the complete text. Custom strings may need localization, and layouts should allow enough inline space for the chosen marker.

Further reading: [CSS Overflow Module Level 4 — Block Ellipsis](https://drafts.csswg.org/css-overflow-4/#block-ellipsis)
