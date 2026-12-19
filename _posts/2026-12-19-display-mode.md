---
title: "display-mode"
date: 2026-12-19
categories: ["CSS"]
tags: ["display-mode"]
layout: single
source: "https://drafts.csswg.org/mediaqueries-5/#display-mode"
---

`display-mode` is a CSS media feature that lets a page adapt to how its top-level browsing context is being presented. It is especially relevant to installable web applications, but it applies whether or not the site has a Web App Manifest.

The Media Queries Level 5 specification defines five values:

- `browser`: displayed in a conventional browser window or tab
- `standalone`: presented like a standalone application
- `minimal-ui`: standalone-like, with a minimal set of navigation controls
- `fullscreen`: using the available display area without browser chrome
- `picture-in-picture`: displayed in a floating picture-in-picture window

A minimal query looks like this:

```css
.install-prompt {
  display: block;
}

@media (display-mode: standalone) {
  .install-prompt {
    display: none;
  }
}
```

Here, an installation prompt is hidden when the site is already running in standalone mode. The media feature is discrete: a document matches one of the specified modes rather than a range of values.

This is useful because the appropriate interface can depend on the surrounding browser UI. A standalone application may need its own navigation controls, while those controls could be redundant in a normal browser tab. Fullscreen layouts may need different spacing, and picture-in-picture content generally benefits from a compact interface. Queries can also be reevaluated when the display mode changes, allowing the page to respond without JavaScript for purely presentational changes.

`display-mode` only reports the active presentation mode; it does not request or switch modes. Entering fullscreen, launching an installed app, or opening picture-in-picture requires the relevant browser mechanism or API.

There are also practical caveats. The feature is defined in Media Queries Level 5, and the linked specification is an Editor’s Draft rather than a finalized W3C Recommendation. Browser implementation may vary by mode and context, so test the modes your application depends on rather than assuming uniform support. Treat these queries as progressive enhancement: the default styles should remain usable when a query is unsupported or does not match.

Finally, avoid using `display-mode` as proof that a site is installed. It describes how the document is currently displayed, not its installation status or how it was launched.

Further reading: [CSS Media Queries Level 5 — `display-mode`](https://drafts.csswg.org/mediaqueries-5/#display-mode)
