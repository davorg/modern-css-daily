---
title: "environment-blending"
date: 2026-12-11
categories: ["CSS"]
tags: ["environment-blending"]
layout: single
source: "https://drafts.csswg.org/mediaqueries-5/#environment-blending"
---

`environment-blending` is a CSS media feature for adapting a page to how a display’s pixels visually combine with the surrounding environment. It does not apply blending itself; instead, it lets CSS detect the display’s blending mode and choose appropriate styles.

The feature has three discrete values:

- `opaque`: The display obscures what is behind it, as with a conventional monitor.
- `additive`: Displayed light is added to light from the environment. Black contributes no light, while lighter colors contribute progressively more.
- `subtractive`: The display filters light passing through it. White filters nothing, while darker colors remove progressively more light.

It is defined in Media Queries Level 5, which remains a draft specification rather than a finalized W3C Recommendation. Its behavior or syntax could therefore still change.

A minimal example uses a normal opaque-display design as the fallback, then adapts it for other environments:

```css
.notice {
  color: #111;
  background: white;
}

@media (environment-blending: additive) {
  .notice {
    color: white;
    background: black;
  }
}

@media (environment-blending: subtractive) {
  .notice {
    color: black;
    background: white;
  }
}
```

On an additive display, black adds no light and can appear effectively transparent against the environment, while bright text remains visible. On a subtractive display, white removes no light, while dark text provides contrast by filtering light. The `opaque` case is covered here by the base styles, though it can also be queried explicitly with `(environment-blending: opaque)`.

This is useful for interfaces intended to work across conventional screens and displays that visually mix content with the real world. Examples can include heads-up or transparent displays. Rather than relying on device names or user-agent detection, authors can describe the relevant environmental property directly. That makes `environment-blending` suitable for progressive enhancement: establish readable default styles first, then add targeted adjustments.

The main caveat is implementation availability. Do not assume that every browser or display exposes this media feature, even when hardware has additive or subtractive characteristics. If the media feature is unsupported, the query will not match, so the base design must remain usable. Authors should also test on actual target hardware: a matching value describes the broad blending model, not the device’s brightness, ambient lighting, contrast, or color fidelity.

Further reading: [CSS Media Queries Level 5 — `environment-blending`](https://drafts.csswg.org/mediaqueries-5/#environment-blending)
