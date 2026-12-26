---
name: layout-spacing-and-hierarchy
description: "Establish clean spacing scales, optical alignment, typographic hierarchy, and responsive layouts without visual clutter."
---

# Layout Spacing and Hierarchy

Organize screens so users immediately recognize primary actions, secondary details, and calm negative space across every viewport size.

## Procedure

1. **Use a consistent spacing scale**: Anchor padding, margins, and gaps to a predictable rhythm (4, 8, 12, 16, 24, 32, and 48 px) so related groups snap into alignment naturally.
2. **Apply proximity over extra borders**: Separate groups with generous whitespace and subtle background elevation before reaching for heavy borders or nested boxes.
3. **Establish clear visual hierarchy**: Pair size, font weight, and muted secondary tones so every screen has one dominant heading, clear section headers, and crisp scannable metadata.
4. **Tune optical alignment**: Balance asymmetric glyphs (such as play icons or chevrons) inside circular and square buttons visually rather than relying strictly on geometric centers.
5. **Align nested radii harmoniously**: When placing a rounded control inside a rounded container, subtract the padding from the outer radius so inner and outer corners share smooth curvature.
6. **Build responsive containers**: Use flexible grid columns (`minmax` with sensible minimums) and test compact, tablet, and wide layouts for zero horizontal overflow or awkwardly stretched lines.
7. **Constrain readable line lengths**: Keep prose blocks around 55 to 75 characters wide and use `tabular-nums` for counters, timers, tables, and live metrics so digits never jitter horizontally.

## Verification Checklist

- Spacing follows a disciplined scale with tighter inner gaps than outer gaps.
- Primary actions stand out immediately without excessive bold colors.
- Numeric counters and tables use `tabular-nums` to prevent layout wobble.
- Layouts remain balanced and overflow-free across narrow and wide panes.
