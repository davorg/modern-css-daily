---
title: "@color-profile"
date: 2026-12-22
categories: ["CSS"]
tags: ["@color-profile"]
layout: single
source: "https://drafts.csswg.org/css-color-5/#at-profile"
---

`@color-profile` lets CSS associate a custom color-space name with an external ICC color profile. Colors can then use that profile through the `color()` function. This is useful when named spaces such as sRGB, Display P3, or Lab do not describe the color data used by a particular design, brand, device, or print-oriented workflow.

The feature is defined in CSS Color Module Level 5. That module is an Editor’s Draft rather than a finalized W3C Recommendation, so details may still change. Browser support should be checked for the environments you target rather than assumed.

A minimal example using an RGB ICC profile looks like this:

```css
@color-profile --brand-rgb {
  src: url("/profiles/brand-rgb.icc");
}

.logo {
  background-color: rgb(20 110 130);
  background-color: color(--brand-rgb 0.18 0.52 0.61);
}
```

The at-rule’s name must be a dashed identifier, such as `--brand-rgb`. The `src` descriptor points to the profile. That name then becomes the color-space identifier in `color()`. The number and meaning of the components depend on the profile; the example assumes a three-component RGB profile.

The first `background-color` declaration is an ordinary fallback. If a browser does not understand the custom color space, it can retain that earlier declaration. A fallback is also valuable when the profile cannot be loaded or parsed.

Why use this today? Some organizations already have authoritative ICC profiles for product colors, publishing pipelines, photography, proofing, or branded output. `@color-profile` provides a standards-based way to reference those profiles directly instead of manually approximating every color in a built-in CSS color space. It can also make color data easier to exchange between CSS and existing color-managed workflows.

There are important caveats. Because the feature remains a draft and implementation may be incomplete or absent, use feature detection, fallbacks, and testing on real target browsers. The referenced profile must be available and valid; network, access-policy, or parsing failures can prevent it from being used. A profile also does not guarantee that every display can reproduce every requested color: final output still depends on the browser’s color management, the operating system, and the device’s gamut and calibration.

For production work, treat custom profiles as progressive enhancement unless your supported environment is tightly controlled.

Further reading: [CSS Color Module Level 5 — `@color-profile`](https://drafts.csswg.org/css-color-5/#at-profile)
