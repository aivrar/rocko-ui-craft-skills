---
name: interactive-parallax-and-depth
description: "Implement smooth pointer and scroll parallax depth layers with strict clamping, perspective control, and reduced-motion static fallbacks."
---

# Interactive Parallax and Depth

## Establish a stable composition
Use depth to communicate a small number of planes: a static background, one or two decorative middle layers, and a stable content plane. Keep essential text, focused controls, and primary actions on the stable plane. Begin with maximum translations of 4, 8, and 12 CSS px and tilt no greater than 3 degrees. Increase those bounds only when representative input tests show no clipping, distracting travel, or target drift. A shallow effect often communicates hierarchy more clearly than dramatic movement.

This is original implementation guidance adapting depth concepts attributed to Apache-2.0 Gemini DemoLab in the project brief. If a later implementation imports actual upstream code, review that exact source and preserve its required notices. Attribution of a concept does not license arbitrary component source. Keep the depth effect optional and independent of content delivery so a static scene remains a complete interface.

## Normalize and clamp input
Measure the container's bounding rectangle before the hot update path. Given pointer coordinate x, container left l, and width w, compute nx = clamp(2 times (x - l) divided by max(w, 1) - 1, -1, 1). Compute ny similarly using height. Define clamp(v, a, b) = min(b, max(a, v)). Reject non-finite values and skip tracking for a hidden or zero-sized container. Store the most recent input in mutable state rather than rerendering the component for every pointermove.

For a layer with amplitude a, use tx = nx times a and ty = ny times a. If tilt is used, rotateY = nx times 3 degrees and rotateX = -ny times 3 degrees. Set perspective on a parent, beginning around 900 to 1200 px, and use transform-style: preserve-3d only on the small group that requires it. Large translateZ values under short perspective can greatly magnify the plane; inspect corner extremes before approving them. Do not use depth to move a clickable target away from the pointer.

Scroll progress is clamp((scrollY - start) divided by max(end - start, 1), 0, 1). For end less than or equal to start, choose the documented static state rather than relying on division guards to invent meaningful progress. Recompute start and end after layout changes, font load, or container resize. Avoid reading getBoundingClientRect after each transform write. Scroll-linked decorative movement should remain bounded even when the browser overscrolls or restores a saved scroll position.

## Coalesce updates and smooth by time
Pointer and passive scroll handlers update targets and request one animation frame if none is pending. In the frame callback, read measurements if invalidated, update interpolation, and write all transforms together. A time-based smoothing coefficient is alpha = 1 - exp(-dt divided by tau), where dt and tau use the same units. With tau around 80 ms, current += alpha times (target - current) approaches the target consistently across refresh rates. Cap dt after a hidden tab resumes to avoid a large jump.

Stop scheduling when the distance to the target is below a small threshold, such as 0.1 px, and snap to the target. Do not leave a perpetual loop running on a settled card. On pointerleave, pointercancel, or lost pointer capture, set the target back to neutral and allow a short settle. Touch and coarse-pointer devices should use a neutral composition unless the interaction has a tested alternative that preserves page scrolling. Do not require hovering to reveal essential information.

## Lifecycle and fallback
Use IntersectionObserver to suspend offscreen work and document visibility to stop hidden-page updates. One active scene should not leave a listener on every decorative child. Disconnect observers, remove listeners, cancel the current frame, and release promoted layers on unmount. Resize invalidates measurements once; coalesce repeated notifications rather than synchronously writing sizes back into the observed box. Keep large shadows and filters static to avoid repainting oversized regions on every frame.

Honor prefers-reduced-motion on initial load and on changes. When reduce becomes active, cancel tracking and interpolation, clear spatial transforms, and display the neutral composition immediately. Remove unnecessary listeners while reduced motion is active. Returning to normal motion can restart tracking from neutral without a surprise leap toward stale pointer coordinates. Keyboard users must receive identical information and actions without any pointer simulation.

## Verification gates
Test all four pointer corners, pointer exit while tilted, touch scrolling, short pages, zero scroll range, resize while active, and restoration to a mid-page position. Inspect text at 200 percent zoom and verify focus outlines are never clipped by the moving shell. Check both text directions and ensure decorative transforms do not reverse semantic layout. Profile a page with several scenes, not only one isolated card. Use paint flashing, layer inspection, and frame traces to confirm the effect remains bounded. Record hardware and scene count with timing results; reject depth that needs continuous idle work or hides content in its static fallback.
