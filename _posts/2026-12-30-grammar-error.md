---
title: "::grammar-error"
date: 2026-12-30
categories: ["CSS"]
tags: ["::grammar-error"]
layout: single
source: "https://drafts.csswg.org/css-pseudo-4/#selectordef-grammar-error"
---

`::grammar-error` is a CSS pseudo-element for styling text that the user agent has identified as grammatically incorrect. It belongs to the family of highlight pseudo-elements: rather than selecting an element or creating a box, it represents the highlighted range containing the suspected error.

A minimal example is:

```css
textarea::grammar-error {
  text-decoration-line: underline;
  text-decoration-style: wavy;
  text-decoration-color: green;
}
```

If the browser’s grammar checker flags part of the text in the `<textarea>`, that range can receive the specified decoration. The selector can also be written by itself when the styling should apply wherever grammar errors are exposed:

```css
::grammar-error {
  text-decoration-color: green;
}
```

The feature is defined in CSS Pseudo-Elements Module Level 4. That module remains a draft rather than a finalized W3C Recommendation, so details and implementations may still evolve. Browser support is not uniform; test the behavior in the browsers and editing contexts your application targets.

The key limitation is that CSS does not perform grammar checking. `::grammar-error` only styles ranges that the user agent has already classified as errors. Whether anything is flagged can depend on the browser, operating system, installed language tools, document language, user preferences, and whether grammar checking is enabled. The same sentence may therefore be highlighted differently—or not at all—for different users.

Authors also cannot use this pseudo-element to define grammar rules, obtain the flagged text, replace it, or accept a suggested correction. It is a presentation hook, not a grammar-checking API. As with other highlight pseudo-elements, only the properties permitted for these highlights can affect their rendering; ordinary box layout properties should not be expected to apply.

Despite those caveats, `::grammar-error` is useful today as a progressive enhancement. It lets editors, messaging tools, form-heavy applications, and content-management systems align native grammar indicators with their visual design. For example, an application can distinguish grammar warnings from spelling warnings, improve contrast against a custom background, or make the indicator consistent with its accessibility palette—while leaving detection and correction workflows to the user agent.

Use it to enhance native behavior, but do not rely on it as the sole way to communicate validation errors or other information essential to completing a task.

Further reading: [CSS Pseudo-Elements Module Level 4: `::grammar-error`](https://drafts.csswg.org/css-pseudo-4/#selectordef-grammar-error)
