---
title: "video-dynamic-range"
date: 2026-12-29
categories: ["CSS"]
tags: ["video-dynamic-range"]
layout: single
source: "https://drafts.csswg.org/mediaqueries-5/#video-dynamic-range"
---

`video-dynamic-range` is a CSS media feature for detecting the dynamic range supported by the user agent and the output device’s video plane. It is useful on systems where video may be rendered through a different path from ordinary web graphics, with different display capabilities.

The feature has two values: `standard` and `high`. A `high` result indicates that the video plane can display a high dynamic range, including sufficient brightness, contrast, and color depth. The exact thresholds are intentionally left to user agents and devices.

`video-dynamic-range` is defined in Media Queries Level 5, which remains a CSS Working Group draft rather than a finalized Recommendation. Implementation availability can therefore vary, so it should be used as a progressive enhancement rather than as a requirement.

A minimal example looks like this:

```css
.video-frame {
  background: #222;
  color: white;
}

@media (video-dynamic-range: high) {
  .video-frame {
    background: black;
  }
}
```

Here, the default presentation works everywhere. When the browser reports high-dynamic-range video support, the surrounding video interface receives an alternative treatment. Real applications might use the query to adjust custom controls, overlays, captions, or other presentation associated with HDR video.

This feature is useful today because “the display supports HDR” is not always specific enough. A device or browser may treat video and general page graphics differently. The related `dynamic-range` feature describes the graphics environment, while `video-dynamic-range` specifically describes video output. That distinction lets developers make more informed presentation choices around video playback.

There are important caveats. The query reports an environmental capability; it does not tell you whether a particular file contains HDR video, whether that file’s codec is supported, or whether playback will successfully use an HDR pipeline. It also does not convert SDR content into HDR or select an appropriate video source by itself.

Browser and device support should be tested for the environments your application targets. Keep the baseline styles outside the media query so that browsers without support still receive a complete, usable experience. Also avoid treating `high` as a guarantee of identical results across displays: HDR hardware and rendering behavior can differ substantially.

Further reading: [CSS Media Queries Level 5: `video-dynamic-range`](https://drafts.csswg.org/mediaqueries-5/#video-dynamic-range)
