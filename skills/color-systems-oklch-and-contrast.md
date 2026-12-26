---
name: color-systems-oklch-and-contrast
description: "Construct perceptually uniform OKLCH color scales, semantic tokens, dark-mode surface elevation, and verified WCAG and APCA contrast."
---

# Color Systems, OKLCH, and Contrast

## Start with semantic roles
Separate palette primitives from interface decisions. Define neutral steps and a small accent family, then map them to canvas, surface, raised surface, primary text, secondary text, border, focus, action, danger, warning, and success. Components consume semantic tokens rather than choosing arbitrary palette indices. Keep disabled text, placeholder text, selected states, and links explicit so dark mode does not become a collection of local exceptions.

Use OKLCH for perceptually guided construction: L is lightness, C is chroma, and h is hue angle. A muted surface could begin at oklch(0.97 0.01 250), with dark text near oklch(0.22 0.02 250). An accent trial might use oklch(0.62 0.17 255). These are starting values, not guaranteed accessible pairs. Build a lightness ladder such as 0.98, 0.95, 0.90, 0.82, 0.72, 0.62, 0.50, 0.38, 0.26, and 0.16, then tune chroma near the extremes to avoid clipping and muddy edges.

## Manage gamut and fallback
Constant lightness changes can still look uneven across hues, so inspect swatches at actual component size. Some high-chroma OKLCH values fall outside sRGB. Check the target gamut and reduce chroma while preserving hue and lightness when a portable color is required. Do not rely on uncontrolled channel clipping, which can shift the apparent hue. Inspect supported wide-gamut displays separately from ordinary displays and record which output gamut the design supports.

Store a tested sRGB fallback before the OKLCH declaration where legacy support is required. Feature detection can select a modern token set, but both paths need contrast verification. Do not assume color-mix creates an accessible hover or disabled state automatically. A mixed result may have insufficient contrast, particularly on translucent surfaces. Convert the actual resolved output to the comparison color space and test it after compositing over its real background.

## Verify WCAG contrast numerically
For each sRGB channel encoded as c from 0 to 1, linearize with c divided by 12.92 when c is at most 0.04045; otherwise use ((c + 0.055) divided by 1.055) raised to 2.4. Relative luminance is 0.2126 times R plus 0.7152 times G plus 0.0722 times B using linear channels. Contrast is (lighter luminance + 0.05) divided by (darker luminance + 0.05). Black against white gives 21 to 1 and is a useful implementation sanity check.

For WCAG 2.2 AA, normal text needs 4.5 to 1 and large text needs 3 to 1. Large text is at least 18 pt, or 14 pt bold, approximately 24 CSS px or 18.67 CSS px bold. Necessary non-text control boundaries and graphical objects need 3 to 1 against adjacent colors where the criterion applies. Do not round a failing value upward: 4.49 is not 4.5. Aim for margin above thresholds because thin fonts, antialiasing, and display conditions can reduce perceived clarity.

Use APCA as a supplemental perceptual check, recording the exact algorithm version and its polarity-sensitive Lc result. Consult that version's font size and weight guidance rather than treating a single Lc number as universal. APCA is not the WCAG 2.2 AA conformance calculation. Report both measurements distinctly and resolve WCAG failures using the normative ratio. Never claim conformance because an APCA preview looked convincing.

## Dark mode and state coverage
In dark mode, raise surfaces with modest lightness increments rather than making every card pure black with a brighter shadow. Try canvas L 0.16, surface L 0.20, and raised surface L 0.24 as a trial ladder, then verify text and borders on each. Reduce chroma when bright accents bloom against dark backgrounds. Keep elevation steps visible in grayscale and avoid relying on shadows that disappear on dark surfaces.

Test default, hover, pressed, selected, focused, invalid, loading, and disabled states. A translucent hover fill changes the background against which text is measured. Do not use red versus green as the sole signal: pair status color with an icon, label, pattern, or position. Focus indicators must remain distinct on tinted selection and danger surfaces. In forced-colors mode, allow system colors and preserve boundaries and outlines instead of freezing the whole palette with forced-color-adjust.

## Verification gates
Produce a token matrix listing foreground, background, resolved output color, WCAG ratio, and supplemental APCA result. Include light, dark, high-contrast, translucent, and gradient cases; for text over gradients, inspect the least favorable region. Check real components with long labels and small metadata, not only palette swatches. Use color-vision simulations as a supplementary review and verify meaning without color. Reject unnamed local color overrides, untested fallbacks, and any conformance statement that lacks measured pairs and the relevant criterion.
