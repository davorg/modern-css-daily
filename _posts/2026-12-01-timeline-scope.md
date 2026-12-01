---
title: "timeline-scope"
date: 2026-12-01
categories: ["CSS"]
tags: ["timeline-scope"]
layout: single
source: "https://drafts.csswg.org/scroll-animations-1/#timeline-scope"
---

`timeline-scope` controls where a named scroll or view progress timeline can be referenced. Normally, a timeline created with `scroll-timeline-name` or `view-timeline-name` is available within the subtree of the element that defines it. That does not help when the timeline source and the animated element are siblings.

Applying `timeline-scope` to a common ancestor expands the named timeline’s scope to that ancestor’s subtree. This lets one descendant provide the timeline while another descendant uses it.

```html
<div class="stage">
  <div class="scroller">
    <div class="content">Scroll this area</div>
  </div>

  <div class="box">Animated</div>
</div>
```

```css
.stage {
  timeline-scope: --scroll-progress;
}

.scroller {
  height: 10rem;
  overflow-y: auto;
  scroll-timeline-name: --scroll-progress;
  scroll-timeline-axis: block;
}

.content {
  height: 30rem;
}

.box {
  animation-name: fade-and-grow;
  animation-duration: 1s;
  animation-timing-function: linear;
  animation-fill-mode: both;
  animation-timeline: --scroll-progress;
}

@keyframes fade-and-grow {
  from {
    opacity: 0.3;
    transform: scale(0.8);
  }

  to {
    opacity: 1;
    transform: scale(1);
  }
}
```

Here, `.scroller` defines `--scroll-progress`, while `.box` consumes it. Because the two elements are siblings, `.stage` declares `timeline-scope: --scroll-progress` so the timeline can be resolved throughout that subtree.

This is useful for real component layouts. The element that scrolls is often not the element being animated: a panel might drive a progress indicator, illustration, header, or sibling content area. `timeline-scope` supports those relationships without restructuring the DOM or writing JavaScript scroll handlers. It also keeps the connection explicit through a named timeline.

The property accepts `none` or a comma-separated list of custom identifiers, so a container can scope more than one named timeline. Timeline names are `<dashed-ident>` values, such as `--scroll-progress`.

`timeline-scope` is defined in the CSS Scroll-driven Animations Module Level 1 draft. It is not a finalized web standard, so details may still change. Browser implementation may also be incomplete or inconsistent; check current compatibility data and test your specific layout. Treat scroll-driven effects as progressive enhancement, and make sure content remains usable when the animation or timeline is unavailable.

Further reading: [CSS Scroll-driven Animations Level 1: `timeline-scope`](https://drafts.csswg.org/scroll-animations-1/#timeline-scope)
