---
name: typography-scale-and-optical-polish
description: "Configure fluid modular type scales, readable line measure, tabular numerals, optical alignment, clean truncation, and proper punctuation."
---

# Typography Scale and Optical Polish

## Set roles before sizes
Choose a body face for sustained reading and a restrained set of roles: caption, body, label, section heading, page heading, and display. Start body text at 16 CSS px with a line-height near 1.5, then test the actual font's x-height and density. A modular ratio of 1.2 gives 16, 19.2, 23.04, 27.65, and 33.18 px. Round only when it improves consistency; the ratio is a design tool rather than a requirement to use every step on one screen.

Set component labels around 14 to 16 px and distinguish hierarchy with size, weight, spacing, and placement before adding more colors. Avoid a page where every line is semibold. Use genuine font weights and test variable font axes rather than relying on synthetic bold. A display face can support identity, but it should not carry small numeric tables or dense help text unless its legibility has been measured in those roles.

## Derive fluid sizing
Use clamp with rem endpoints so the type scale can respond to the user's settings. A heading that grows from 24 px at a 320 px viewport to 40 px at 1280 px has slope (40 - 24) divided by (1280 - 320) = 0.016667. Its linear expression is approximately 18.667 px + 1.6667vw. With a 16 px root, an initial implementation is clamp(1.5rem, 1.1667rem + 1.6667vw, 2.5rem). Treat the root assumption as part of the derivation, then test altered default font sizes and zoom.

Do not make viewport units the only size driver. Verify the result at 200 percent zoom and confirm text remains meaningfully enlarged. Let headings wrap and avoid fixed-height containers that clip the second line. A narrow heading may need a smaller maximum width or different wording, not another breakpoint. Use text-wrap: balance as a progressive enhancement for short headings and preserve readable fallback wrapping in unsupported browsers.

## Measure and space text
Constrain prose to roughly 55 to 75 characters per line, often starting at 65ch. The ch unit measures the zero glyph rather than an exact average character, so inspect the selected language and font. Aim for body line-height around 1.45 to 1.65 and heading line-height around 1.1 to 1.25, adjusting for accents and scripts. Keep paragraph gaps distinct from line gaps so a long text block has visible structure.

Verify the WCAG text-spacing override scenario: line-height 1.5 times the font size, paragraph spacing 2 times, letter spacing 0.12em, and word spacing 0.16em. This is a resilience test, not a prescription to apply those values by default. No content or functionality should be lost under applicable overrides. Do not hard-code Latin tracking rules onto Arabic or scripts where letter spacing can harm shaping. Test real translated text and fallback glyphs.

## Numerals and optical details
Use font-variant-numeric: tabular-nums for changing counters and aligned numeric tables. Confirm the chosen face actually supplies tabular figures. Combine with lining-nums when appropriate for dashboards; use proportional numerals for prose where they read more naturally. Align numerical columns to the end and keep units consistent. Reserve enough width for the largest expected value so transitions from 99 to 100 do not shift adjacent controls.

Inspect punctuation and symbol metrics: use a true minus for negative values where the font supports it, an en dash for ranges, proper quotation marks for editorial text, and nonbreaking spacing where a value and unit should stay together. Preserve ordinary machine-readable punctuation in code and identifiers. Never substitute typographic glyphs into commands or data values that users need to copy exactly.

Align icons with the text's optical center, not merely the line box center. A 16 px icon beside a 20 px line-height may need a 1 px adjustment, but inspect at actual resolution before committing it as a token. Large rounded letters can appear inset from a straight edge; allow a documented optical correction rather than disturbing the whole grid. Do not globally translate all glyphs to solve one asymmetric icon.

## Loading, truncation, and verification
Bundle licensed fonts locally where offline operation is required. Use font-display behavior appropriate to the product, preload only truly critical faces, and compare fallback metrics. Size-adjust and ascent or descent overrides can reduce layout movement when their values are derived from the actual fonts. Track font-induced layout shifts on a slow connection rather than assuming a cached desktop result represents first load.

Use single-line ellipsis only when the full value remains available through an accessible detail view, expansion, or associated text. A title tooltip alone does not reliably serve touch or keyboard users. Avoid truncating primary actions, validation errors, or financial amounts. Multi-line clamping needs a clear way to reach omitted content. Test empty strings, long names, emoji, diacritics, CJK, both text directions, and missing font files. Accept the scale only when it survives zoom, spacing overrides, delayed loading, and maximum-length content without clipped controls or unreadable metadata.
