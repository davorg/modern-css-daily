---
title: "image-resolution"
date: 2026-12-06
categories: ["CSS"]
tags: ["image-resolution"]
layout: single
source: "https://drafts.csswg.org/css-images-4/#the-image-resolution"
---

`image-resolution` controls the intrinsic resolution assumed for raster images used in or on an element. In practical terms, it determines how image pixels map to CSS pixels when the browser calculates an image’s natural size.

For example, an 800×400 image interpreted at `2dppx` has a natural size of 400×200 CSS pixels. The property does not resample the image, add detail, or select a higher-resolution source; `image-set()` is intended for source selection.

```css
img.high-density {
  image-resolution: 2dppx;
}
```

The initial value is `1dppx`, meaning one image pixel per CSS pixel. A `<resolution>` can use units such as `dppx`, `dpi`, or `dpcm`.

The specification also defines the `from-image` keyword, which tells the browser to use resolution information embedded in the image. It can be combined with an explicit resolution that acts as a fallback when the image has no intrinsic resolution:

```css
img.scan {
  image-resolution: from-image 300dpi;
}
```

This feature is useful when an asset’s pixel dimensions do not match the CSS dimensions at which it should naturally appear. Common cases include high-density graphics exported at twice their intended dimensions, scanned material with embedded resolution metadata, and image pipelines where changing each file’s metadata is inconvenient. Because `image-resolution` is inherited, it can also establish a resolution policy for images within a component or document section.

There are important caveats. `image-resolution` is defined in CSS Images Module Level 4, which is an Editor’s Draft rather than a finalized Recommendation. Browser implementation is not consistent, so it should currently be treated as progressive enhancement rather than the only mechanism controlling layout.

Provide explicit CSS `width`, `height`, or `aspect-ratio` where predictable sizing is essential. In browsers that do not recognize the property, the declaration is ignored and normal image-sizing rules apply. Also remember that assigning a higher resolution changes the assumed natural size, not the underlying bitmap quality.

Finally, test behavior with the image formats and metadata used by your application. Embedded resolution data is not equally meaningful or consistently present across all assets.

Further reading: [CSS Images Module Level 4 — Image Resolution](https://drafts.csswg.org/css-images-4/#the-image-resolution)
