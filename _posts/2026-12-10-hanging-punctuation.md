---
title: "hanging-punctuation"
date: 2026-12-10
categories: ["CSS"]
tags: ["hanging-punctuation"]
layout: single
source: "https://www.w3.org/TR/css-text-3/#hanging-punctuation-property"
---

`hanging-punctuation` controls whether certain punctuation marks may extend beyond the start or end edge of a line. This creates optical alignment: the main text remains visually aligned while quotation marks, brackets, commas, or stops “hang” into the margin.

The property is defined in CSS Text Module Level 3. The linked specification is published as a W3C Candidate Recommendation Draft, meaning it is on the standards track but is not a completed W3C Recommendation. The specification does not define a browser-introduction date.

A minimal example is:

```css
blockquote {
  hanging-punctuation: first last;
}
```

Here, `first` allows an opening bracket or quotation mark at the start of the element’s first formatted line to hang. `last` does the equivalent for a closing bracket or quotation mark at the end of its last formatted line. The property is inherited, so applying it to a container can affect descendant text.

The specification also defines two options for stops and commas at line endings:

- `force-end` makes a qualifying stop or comma at the end of a line hang.
- `allow-end` lets it hang only when it would not otherwise fit on the line before justification.

These keywords can be combined according to the specification’s grammar, while `none` disables hanging punctuation and is the initial value.

This feature is useful for editorial layouts, quotations, articles, and other text-heavy designs. Without hanging punctuation, a large opening quotation mark can make the first line appear indented even when its text starts at the same logical position. Hanging the mark produces a cleaner visual edge without adding wrappers, negative margins, or font-specific positioning. End punctuation can similarly make justified or narrow columns look more balanced.

There are important caveats. Browser implementation is not uniform, so test the exact values you use in your supported browsers rather than assuming the whole property is available. Unsupported declarations are ignored, leaving normally positioned punctuation as a reasonable fallback. Results can also vary with the punctuation characters, language, writing system, font metrics, line breaking, and justification. The feature should therefore be treated as typographic enhancement rather than something required for readable content or critical alignment.

**Further reading:** [CSS Text Module Level 3: `hanging-punctuation`](https://www.w3.org/TR/css-text-3/#hanging-punctuation-property)
