---
name: layout-spacing-and-hierarchy
description: "Establish disciplined 4 px and 8 px spacing rhythm, visual grouping, responsive grid structure, and translation and RTL headroom."
---

# Layout Spacing and Hierarchy

## Build a measurable rhythm
Define spacing tokens at 4, 8, 12, 16, 24, 32, 48, and 64 CSS px. Use 4 px for tight icon relationships, 8 px for label and helper clusters, 16 px for control groups, and 24 to 32 px between distinct sections. These are defaults rather than a mandate to force every dimension onto a grid. A 1 px border and a 2 px optical correction remain legitimate exceptions. Name those exceptions so repeated visual drift does not become an undocumented second scale.

Group by proximity before adding dividers. A field label should sit closer to its input than to the preceding field: try 8 px within the field and 24 px between fields. Set a card's internal gap to 12 or 16 px and its external section gap to 32 px. Use a single primary action in each decision region. If a secondary control has the same saturated fill, size, and position as the main action, hierarchy is unresolved even when all margins align.

## Derive grids from content
Start with one column and grow only when the content can support it. A three-column card row with a 240 px minimum card and two 24 px gaps needs at least 768 px of inner width. Add container padding before selecting the viewport breakpoint. Do not choose a breakpoint merely because a familiar device has that width. For repeating cards, use repeat(auto-fit, minmax(min(100%, 15rem), 1fr)). For a main and aside layout, use minmax(0, 1fr) for the main track so long content cannot force overflow.

Set min-inline-size: 0 on flex and grid children that contain truncating text. Use max-inline-size on prose regions instead of stretching paragraphs across a wide dashboard. Reserve explicit space for thumbnails with aspect-ratio and known image dimensions to prevent content jumps. Tables may need a labeled scroll region on small screens; do not hide essential columns just to obtain a clean screenshot. Keep the selected row, header context, and keyboard focus visible while scrolling.

## Separate alignment from decoration
Align text blocks on common starts and baselines. Compare visible glyph edges as well as box edges; a large round heading may need a small optical inset. Use the same control height for peers, then adjust an asymmetric icon by 1 px only after inspecting it at actual size. Do not use arbitrary margins to conceal a mismatched line-height. Build a debugging overlay that shows container bounds, track gaps, and baseline relationships, then remove the overlay from the deliverable.

Keep density intentional. A data table may use 32 to 40 px rows while primary touch actions benefit from 44 px or more. When reducing density, preserve hit regions even if the painted icon is only 16 px. Separate the visible affordance from its interactive area. Do not increase all padding to make a sparse page feel designed; improve the relationship among title, supporting text, content, and action first.

## Translation, direction, and zoom
Use padding-inline, margin-block, inset-inline-start, and text-align: start. Avoid hard-coded left offsets for labels and trailing icons. Mirror directional arrows only when their meaning follows reading direction; logos and media transport symbols require an explicit decision. Allocate roughly 30 to 50 percent text expansion as an early stress fixture, then test actual translations because short English labels can expand much more. Let button labels wrap when appropriate and keep their accessible names intact.

At 200 percent zoom, navigation should wrap or collapse before controls collide. Test 320, 768, 1024, and 1440 CSS px widths as sample probes, plus widths immediately around each content breakpoint. Increase default text size without changing viewport width to catch fixed-height inputs. A long unbroken identifier needs overflow-wrap: anywhere in an appropriate text region, not clipping. Preserve meaningful number grouping and do not split short units from values casually.

## Review with evidence
Capture empty, loading, dense, error, and maximum-content states. Compare vertical intervals numerically instead of approving only a sparse happy path. Check that group gaps exceed internal gaps, title hierarchy remains obvious in grayscale, and one primary action dominates each region. Measure document scrollWidth against clientWidth; investigate any unexpected horizontal overflow rather than hiding it globally. Test both directions and keyboard order after each major grid rearrangement.

Finish with a small layout specification: container maximum width, minimum supported pane width, spacing tokens, column transition conditions, target heights, and documented optical exceptions. Record screenshots at the same viewport and zoom before and after a change. Reject a layout if its apparent balance depends on placeholder strings, a single card count, or a missing validation message. Those inputs change during normal use and must be part of the design contract.
