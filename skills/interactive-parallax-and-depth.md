---
name: interactive-parallax-and-depth
description: "Create restrained depth effects using compositor-only transforms, clamped input, efficient updates, and reduced-motion fallbacks."
---

# Interactive Parallax and Depth

Adapt depth and parallax craft attributed to Apache-2.0 Gemini DemoLab into original implementation guidance.

## Procedure

1. Define the hierarchy depth should communicate. Keep text and essential controls on a stable plane; use a small number of decorative layers with conservative movement limits.
2. Measure the interaction container outside the hot rendering path. Normalize pointer coordinates relative to its bounds, clamp each axis from minus one to one, and clamp scroll progress from zero to one with a guard for zero scroll range.
3. Map bounded inputs to small translate and rotate transforms. Animate only compositor-friendly transform and opacity properties; avoid layout properties, animated blur, and oversized promoted layers.
4. Collect pointer and scroll input, then apply at most one update per animation frame. Separate layout reads from writes, refresh measurements on resize, and pause work when the scene is offscreen or the document is hidden.
5. Reset pointer offsets on exit or cancellation and use a neutral fallback on touch devices. Preserve document scrolling, hit targets, focus order, and content readability at every extreme.
6. Honor prefers-reduced-motion both initially and on changes. Disable parallax, tilt, and continuous movement, cancel pending frames, and show a static composition with the same information.
7. Clean up event listeners and observers on unmount. Test all clamped boundaries, resize, short pages, repeated entry, keyboard use, and the reduced-motion state. Profile representative hardware before claiming smooth performance.

## Verification Checklist

- Pointer and scroll extremes cannot move content out of reach.
- Only transform and opacity change during animation frames.
- Static fallbacks preserve all information and controls without tracking input.
