---
name: surfaces-shadows-icons-and-states
description: "Polish UI surfaces with concentric border radii, layered elevation shadows, aligned SVG icon grids, and complete interactive component states."
---

# Surfaces, Shadows, Icons, and States

## Define a small surface system
Choose a limited set of surfaces: page canvas, contained card, raised popover, and modal layer. Each needs a background token, boundary treatment, radius, and elevation intent. Do not create a new shadow for every component. A card in a dense table may need only a border; a floating menu needs separation from the content underneath. In dark mode, a small lightness step and subtle border often communicate elevation more reliably than a black shadow.

Define radii such as 4, 8, 12, 16, and 24 px with semantic roles. Concentric corners follow inner radius = max(0, outer radius - inset), measured between the relevant curves. For an outer radius of 16 px and an 8 px inset, an inner radius of 8 px is a good start. Account for border thickness and the actual padding box; blindly subtracting a token can misalign the visible arcs. A pill button is intentionally independent of a card's concentric geometry and should be treated as a documented exception.

## Tune elevation without mud
Use layered shadows to separate near contact from broad ambient depth. A starting card recipe is 0 1px 2px rgb(0 0 0 with 0.08 alpha) plus 0 8px 24px rgb(0 0 0 with 0.10 alpha), expressed using the project's supported color syntax. A popover may need a stronger contact shadow and broader ambient lobe. Tune at actual size on real backgrounds; a shadow that looks elegant on white can look dirty over tinted content.

Avoid using shadow darkness as the only elevation cue. Add a boundary when surfaces blend, and verify sufficient non-text contrast for boundaries needed to identify controls. Large blurred layers can be expensive to repaint. Keep shadows static during movement when possible and profile overlapping translucent surfaces. Avoid backdrop blur as a default readability fix; it needs a solid or sufficiently opaque fallback and contrast verification against varied content behind it.

## Establish an icon grid
Use a consistent source family and viewBox, such as a 24 by 24 design grid with a 2-unit stroke, then inspect rendered sizes at 16, 20, and 24 CSS px. Not every icon survives scaling equally. Match stroke caps, joins, optical weight, and internal negative space. A play triangle may need a 1 px horizontal correction inside a circular button because its visual mass is asymmetric. Keep that correction local to the glyph rather than shifting the hit target.

Use currentColor for icons that should follow text, but keep status icons semantically tied to their state token. Decorative icons are hidden from assistive technology. Icon-only buttons need concise accessible names and visible focus; tooltips supplement rather than replace the name. Keep a 44 by 44 px comfortable interactive area around a smaller glyph where layout permits. Ensure focus outlines survive overflow clipping and do not disappear behind an adjacent raised surface.

## Specify the full state matrix
For each control define default, hover, pressed, focus-visible, selected or checked, disabled, loading, invalid, and success states as applicable. Hover can slightly change fill; pressed can deepen it and use at most a small scale effect if motion is allowed. Focus-visible remains an independent outline so keyboard users can distinguish focus from selection. Selected state needs a persistent cue, such as a checkmark or active indicator, rather than a hover tint that vanishes when the pointer leaves.

Disabled controls should prevent the action and expose the correct semantics. Use native disabled when appropriate, recognizing it removes a button from sequential focus. If aria-disabled is used to preserve discoverability, block activation in every input path and explain the reason. Reduced opacity can accidentally erase a necessary boundary or text; review it in context rather than setting every disabled component to 0.3. Do not use disabled styling to represent loading when users need a cancel route.

A loading action should keep its width stable, prevent duplicate submission, and expose progress or busy state without repeatedly announcing a spinner. Reserve the label width or retain an invisible visual label while providing one correct accessible name. Distinguish optimistic success from confirmed completion and recover visibly when the request fails. Inline errors should identify the failing action and provide a retry that does not duplicate an already completed effect.

## Verification gates
Build a state gallery with all relevant combinations, including focus on selected, invalid with focus, loading after validation, and disabled in dark mode. Inspect at 100 and 200 percent zoom, with forced colors, reduced motion, and long labels. Compare real SVGs rather than placeholder boxes. Check that icon shapes remain crisp, concentric corners have even spacing, and shadow stacking follows the intended layer order.

Use keyboard and pointer tests to verify state transitions as well as screenshots to verify appearance. Open a menu near viewport edges and confirm its boundary, focus ring, and close control are visible. Profile several raised surfaces moving together and inspect paint cost. Deliver a token table and a state matrix with explicit exceptions; reject components whose only polished state is default on a white canvas.
