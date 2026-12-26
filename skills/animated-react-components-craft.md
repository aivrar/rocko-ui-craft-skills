---
name: animated-react-components-craft
description: "Integrate React Bits components on demand with license review, inspected props, accessible behavior, and reduced-motion support."
---

# Animated React Components Craft

Use React Bits as an optional dependency in the user's application, never as a library bundled into this skill pack.

## Procedure

1. Identify the interaction the component improves and confirm the application already supports the required React environment. Prefer the smallest component that serves that interaction.
2. Inspect the selected release's actual license and notices before installation. Honor the Commons Clause and its restrictions on selling the software; do not assume an MIT label removes those conditions. If the intended distribution is unclear, resolve it before integrating.
3. Install only the requested component on demand into the authorized user application using the project's established dependency workflow. Inspect the official installation instructions and dependency changes; never bundle or vendor raw React Bits library source in this pack or a reusable resale collection.
4. Read the component's current props, defaults, dependencies, and lifecycle behavior. Bound speed, particle counts, dimensions, and external inputs. Do not invent prop names or pass arbitrary untrusted markup.
5. Preserve semantic controls, keyboard activation, visible focus, and accessible names. Decorative layers must not intercept clicks or hide meaningful content from assistive technology.
6. Honor prefers-reduced-motion on initial render and when the setting changes. Disable spatial travel, looping motion, and pointer tracking in that mode; retain a static or immediate state that communicates the same result.
7. Profile the integrated view, constrain costly effects, and release animation frames, observers, and listeners on unmount. Verify narrow layouts, repeated mounting, rapid input, and the no-animation fallback.

## Verification Checklist

- License and notices match the exact installed release and intended use.
- Only necessary dependencies enter the user application; no raw library source enters the pack.
- Real props, keyboard behavior, cleanup, and reduced motion are verified.
