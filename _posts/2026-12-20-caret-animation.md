---
title: "caret-animation"
date: 2026-12-20
categories: ["CSS"]
tags: ["caret-animation"]
layout: single
source: "https://drafts.csswg.org/css-ui-4/#caret-animation"
---

`caret-animation` controls whether the user agent automatically animates the text insertion caret—the blinking marker shown while editing an input, textarea, or editable element.

The property accepts two values:

- `auto`: the user agent decides whether and how to animate the caret.
- `manual`: the user agent does not animate the caret. Authors can then create their own effect by animating properties such as `caret-color`.

This prevents a browser’s built-in blinking from competing with an author-defined animation. A minimal custom blink looks like this:

```css
input {
  caret-animation: manual;
  animation: caret-blink 1s step-end infinite;
}

@keyframes caret-blink {
  50% {
    caret-color: transparent;
  }
}
```

When the input has an insertion caret, the animation switches its color to transparent halfway through each cycle. Setting `caret-animation: manual` is important: without it, the browser’s own caret animation could run at the same time.

This feature is useful for interfaces that need more deliberate caret behavior. A code editor might synchronize the caret with other visual states, while an application with a strong design system might use a specific blink rhythm. It can also provide a steady, nonblinking caret:

```css
.editor {
  caret-animation: manual;
}
```

That can help reduce visual distraction. If you add custom blinking, consider users who request reduced motion:

```css
@media (prefers-reduced-motion: reduce) {
  input {
    animation: none;
  }
}
```

Because `caret-animation: manual` remains in effect, the caret stays visible rather than reverting to the user agent’s blink.

`caret-animation` is defined in the CSS Basic User Interface Module Level 4, which is an Editor’s Draft rather than a finalized Recommendation. Implementation may therefore be incomplete or inconsistent. Check current compatibility data and test the exact editable controls your application supports.

Unsupported browsers will ignore the `caret-animation` declaration. However, they may still apply the accompanying `caret-color` animation while also running their native caret blink. For production use, consider placing the custom animation behind `@supports (caret-animation: manual)` so the two behaviors do not overlap. Also remember that operating-system settings, browser preferences, focus state, and platform conventions can affect how a caret is ultimately presented.

Further reading: [CSS Basic User Interface Module Level 4 — `caret-animation`](https://drafts.csswg.org/css-ui-4/#caret-animation)
