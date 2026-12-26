---
name: zero-jank-canvas-ui-hygiene
description: "Keep Canvas and rich dashboard interfaces at 60 FPS using compositor-only transforms, virtualized lists, and bounded resize handling."
---

# Zero-Jank Canvas UI Hygiene

## Set a frame and memory budget
At 60 Hz a frame lasts about 16.67 ms; at 120 Hz it lasts about 8.33 ms. JavaScript shares that interval with style, layout, paint, compositing, and browser work. Start with a scripting target below 6 ms for a busy 60 Hz dashboard, then profile rather than treating that target as a promise. Define representative traces: initial load, dense scrolling, live updates, pane resize, and switching between projects. Record hardware, pixel ratio, dataset size, and refresh rate with any performance claim.

Use requestAnimationFrame to coalesce rendering. Event handlers update pending input and request one frame only if none is scheduled. In the callback, read shared measurements, compute the next state, then write styles and draw. Clear the scheduled handle before deciding whether another frame is needed. An idle dashboard should stop requesting frames unless it actually has continuous content. Pause work when the document is hidden and when the panel is offscreen; resume with a bounded delta rather than simulating minutes of missed frames.

## Size Canvas deliberately
Separate CSS size from backing-buffer size. Set backing width to round(cssWidth times dpr) and backing height similarly. After assigning buffer dimensions, call setTransform(dpr, 0, 0, dpr, 0, 0) so draw coordinates stay in CSS px; do not repeatedly multiply the current transform. Changing width or height resets drawing state, so restore styles and clipping explicitly. A 1200 by 800 surface at dpr 2 requires about 15.36 million bytes for one RGBA buffer, before intermediate surfaces or browser overhead.

Cap pixel ratio or backing dimensions when profiling shows a memory or fill-rate problem, and document the quality tradeoff. Do not resize the buffer on every pointer move. Observe the containing element, compare rounded dimensions with the previous values, and schedule at most one resize in the next frame. Skip zero-sized hidden panels until they become measurable. Avoid observer loops by not writing dimensions that change the same observed box repeatedly. Redraw after resize only when the logical size or pixel ratio changed.

## Bound work for rich dashboards
Virtualize long lists when row count and measured rendering cost justify it. With a 600 px viewport and 40 px fixed rows, 15 rows are visible; 5 overscan rows on each side gives about 25 mounted rows. Set the spacer height from total rows times row height and derive the first visible index from scroll offset. For variable heights, maintain measured offsets and preserve a visible anchor when measurements update. Stable record keys prevent state from attaching to the wrong row after sorting.

Keep keyboard focus and selected records stable across virtualization. A focused row cannot silently unmount during a small scroll. Give tables accessible headers and use correct row counts where needed. For live telemetry, separate ingestion rate from display rate: retain raw data if required while rendering aggregates at a bounded cadence, such as 10 updates per second. Downsample charts according to visible pixel columns and preserve extrema so narrow spikes do not disappear.

## Control painting and lifecycle
Prefer transform and opacity for moving overlays, while recognizing that large layers still consume memory and bandwidth. Avoid animating width, top, or giant blur filters in a hot path. Cache static chart backgrounds and redraw dirty regions only when the bookkeeping is cheaper than a full clear. OffscreenCanvas is an option only after checking support, worker transfer cost, and main-thread accessibility needs; it is not an automatic performance fix.

Register listeners and observers in a lifecycle owner and release them on panel removal. Cancel frames and timers, disconnect ResizeObserver and IntersectionObserver, abort pending requests, and drop large bitmap references. Run repeated mount and unmount cycles and compare retained memory after garbage collection settles. Bundled local fonts, icons, and scripts keep offline panels deterministic; do not add remote assets or analytics as an incidental dependency.

## Safety and verification
Render dynamic strings with textContent or framework escaping. Construct nodes with createElement and replaceChildren rather than parsing untrusted markup. Validate bridge messages against explicit argument shapes and state revisions so a late response cannot overwrite a newer selection. Keep loading, empty, stale, and error states visible without rebuilding the entire document on each update.

Inspect performance traces for long tasks, forced synchronous layout, paint storms, and allocation spikes. Test a dense list, a large Canvas at high pixel ratio, rapid resize, hidden-tab resume, and a failed data request. Compare frame-time distributions rather than reporting only average FPS; a few 100 ms stalls matter even with a high average. Record dropped frames and interaction delay under realistic load. Sign off only with observed measurements, a bounded redraw policy, and a cleanup check that shows no accumulating listeners or detached panels.
