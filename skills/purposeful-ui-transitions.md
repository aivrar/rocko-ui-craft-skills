---
name: purposeful-ui-transitions
description: "Design fast, tactile interface transitions using compositor-only properties, natural easing, interruptibility, and reduced-motion fallbacks."
---

# Purposeful UI Transitions

Add motion only where it clarifies spatial relationships, confirms input, or preserves continuity across state changes. Inspired by disciplined interaction-craft playbooks.

## Procedure

1. **Justify every animation**: Before animating a control, name what it communicates—origin, destination, hierarchy, or feedback. Remove decorative bounces that delay frequent user actions.
2. **Keep durations tight**: Target 100 to 160 ms for micro-feedback (hover, press, focus), 180 to 260 ms for popovers and drawers, and 260 to 360 ms for large surface transitions. Exits should feel slightly faster than entrances.
3. **Choose natural easing curves**: Use strong ease-out curves for entering elements so they respond instantly and settle softly. Reserve ease-in-out for elements moving between two resting positions on screen.
4. **Animate compositor properties only**: Limit transitions to `transform` and `opacity`. Avoid animating `width`, `height`, `top`, `left`, or large blur filters that trigger layout thrashing.
5. **Anchor transform origin**: Scale popovers, menus, and tooltips from the trigger button edge (`transform-origin`) so the interface feels physically connected.
6. **Ensure full interruptibility**: Favor CSS transitions or spring physics over rigid keyframe sequences so rapid toggling smoothly reverses direction instead of snapping awkwardly.
7. **Support reduced motion**: Wrap spatial movement in a `prefers-reduced-motion: reduce` rule that swaps sliding and scaling for brief opacity fades or immediate updates.

## Verification Checklist

- Every transition communicates state change without slowing repeat workflows.
- Rapid open-and-close interactions reverse cleanly with zero visual flicker.
- Only `transform` and `opacity` animate during interactive states.
- Reduced-motion mode removes spatial travel cleanly while preserving clarity.
