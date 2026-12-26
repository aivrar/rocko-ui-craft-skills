---
name: zero-jank-canvas-ui-hygiene
description: "Keep local Canvas and web UI views fast, memory-safe, DOM-safe, and free of external dependencies or layout jank."
---

# Zero-Jank Canvas UI Hygiene

Build self-contained local application interfaces that stay snappy under frequent updates, avoid runtime leaks, and uphold strict DOM safety.

## Procedure

1. **Construct DOM nodes safely**: Always render dynamic strings with `document.createElement`, `textContent`, `setAttribute`, and `replaceChildren`. Never assign untrusted data into raw HTML parsing sinks.
2. **Stay 100 percent self-contained**: Bundle fonts, icons, styles, and scripts locally. Avoid external CDN links, remote font fetches, or third-party tracking assets that break offline environments.
3. **Coalesce high-frequency updates**: Batch canvas redraws and live telemetry updates inside `requestAnimationFrame`. Avoid thrashing the DOM on every mouse move or streaming chunk.
4. **Respect device pixel ratio**: Scale canvas backing buffers by `window.devicePixelRatio` while keeping CSS dimensions fixed so lines, waveforms, and badges render crisply on high-DPI displays.
5. **Prevent resource and listener leaks**: Clean up timers, ResizeObservers, AbortControllers, and event listeners whenever panels unmount or projects switch.
6. **Avoid synchronous layout reads after writes**: Separate DOM measurement passes from style mutations to eliminate forced synchronous layouts inside tight interaction loops.
7. **Keep tool bridge payloads disciplined**: Use explicit `arguments` payloads (never ambiguous shorthand keys), guard optimistic state revisions, and render concise empty, loading, and error states.

## Verification Checklist

- Zero raw HTML string injection sinks appear anywhere in UI scripts.
- Zero external asset URLs or CDN references exist in HTML, CSS, or JS.
- Animations and canvas redraws stay smooth under 16.6 ms per frame.
- Switching views repeatedly leaves zero dangling timers or duplicate listeners.
