---
name: animated-react-components-craft
description: "Build and integrate animated React components on demand with clean licensing, hydration safety, and strict GPU layer discipline."
---

# Animated React Components Craft

## Select a component and review its provenance
Start from the requested interaction and the application's existing React setup. Prefer a small component that clarifies a result or action over a whole animation kit. Inspect the exact release, source provenance, dependencies, license, notices, and distribution terms before installation. React Bits is optional and must be integrated on demand into the authorized user application. Some releases or components may carry Commons Clause restrictions; inspect the actual license rather than assuming an MIT label grants unrestricted resale rights.

Record the version and the relevant notices in the application's dependency record. If intended distribution conflicts with terms or remains unclear, resolve that issue before integrating the dependency. Do not vendor upstream component source into this pack or a reusable resale collection. An original small implementation may be preferable when the desired effect is simple; do not copy protected source and relabel it. Keep the pack's MIT terms distinct from any third-party dependency terms.

## Define props and state boundaries
Read the actual component API and defaults. List required props, supported events, React version constraints, styling assumptions, and any browser-only modules. Do not invent a speed or reducedMotion prop because a similarly named component has one. Wrap external components behind a narrow adapter that accepts domain values, bounds particle counts and dimensions, and exposes application semantics. Reject non-finite numbers and clamp external values before they reach transforms or shader uniforms.

Separate logical state from animation progress. An expanded section should expose aria-expanded as soon as the logical state changes; the visual shell can settle afterward. Keep controls native and labeled. Decorative layers use pointer-events: none and are hidden from assistive technology. Avoid creating separate visible and screen-reader copies that both announce the same content. Keep focus on stable elements while animated siblings reorder, and use stable record IDs instead of array indices for keys.

## Hydration and effect ownership
The server render and first client render must produce the same markup. Do not use window width, current time, random values, or matchMedia directly to choose a different initial tree. Use deterministic IDs and a stable static initial composition. CSS media queries can provide an immediate reduced-motion style before JavaScript runs. Read browser-only inputs after mount, then enable optional effects without replacing meaningful content or moving focus.

Each effect owns its event listeners, animation frame, observer, and animation handle. Return cleanup that cancels all of them. React Strict Mode can run setup, cleanup, and setup again in development; test that sequence and ensure no duplicate listeners or perpetual loops remain. Avoid setState on every pointer event. Store high-frequency input in refs and flush visual updates once per frame. Use state for semantic changes that should trigger a React render, such as selection or expanded status.

## Bound layers and motion
Animate transform and opacity where practical, but inspect actual paint and compositing behavior. Do not apply will-change to every card in a list. Promote only active surfaces when measurements justify it, then release the hint after completion. A 1000 by 600 element at dpr 2 has roughly 9.6 million bytes of raw RGBA pixel data for one surface; filters and copies can increase the cost. Many full-screen layers can exhaust mobile memory even when JavaScript is quiet.

Start with 120 ms press feedback and 200 ms panel entry, then tune to the interaction. Cap particles and effect area using a measured budget; for example, compare 20, 40, and 80 particles on target hardware rather than choosing a large count by appearance alone. Pause offscreen effects with IntersectionObserver and pause hidden-document work. Avoid animated full-screen blur, unbounded springs, or perpetual text shimmer on working interfaces. Keep essential text static and readable.

## Motion preference and failure states
Honor reduced motion before enabling spatial effects and listen for changes during use. On a change to reduce, cancel frames and transforms and render the complete static result. An immediate state change is safer than a tiny-duration spring that still crosses the screen. The component must remain useful if an optional animation module fails to load. Keep a static fallback with the same content dimensions so progressive enhancement does not cause layout jumps.

## Verification gates
Test server rendering and hydration with no mismatch warnings, then test repeated mounting, route changes, fast toggles, and removal during playback. Confirm keyboard activation, focus visibility, screen-reader names, and reduced motion both before load and during animation. Exercise a narrow pane, 200 percent zoom, long translated labels, and a dense instance count. Inspect network and bundle changes so only necessary dependencies enter the application. Record the exact version, license decision, measured performance, cleanup behavior, and any remaining fallback limitation before accepting the component.
