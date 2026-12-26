# Rocko UI Craft Skills

Version **2.0.0** · Author **aivrar** · **MIT** · 10 skills · 20 curated lessons

Production interface design and frontend craft covering OKLCH color systems, WCAG 2.2 accessibility, fluid typography, surface polish, purposeful motion, UX writing, and zero-jank Canvas UI.

[Wiki and reference](https://github.com/aivrar/rocko-ui-craft-skills/wiki) · [Latest release and checksums](https://github.com/aivrar/rocko-ui-craft-skills/releases/latest)

## Included skills

Each skill provides concrete implementation guidance, failure modes, and verification gates. The pack contains procedures and lessons, not executable application dependencies or bundled component libraries.

| Skill | Coverage |
| --- | --- |
| [accessible-keyboard-and-focus](skills/accessible-keyboard-and-focus.md) | Design WCAG 2.2 keyboard navigation, roving tabindex, focus traps, ARIA live announcements, reduced motion, and 200 percent zoom resilience. |
| [layout-spacing-and-hierarchy](skills/layout-spacing-and-hierarchy.md) | Establish disciplined 4 px and 8 px spacing rhythm, visual grouping, responsive grid structure, and translation and RTL headroom. |
| [purposeful-ui-transitions](skills/purposeful-ui-transitions.md) | Choreograph fast, restrained UI transitions with exact durations, enter and exit easing, shared layout morphs, and gesture velocity. |
| [zero-jank-canvas-ui-hygiene](skills/zero-jank-canvas-ui-hygiene.md) | Keep Canvas and rich dashboard interfaces at 60 FPS using compositor-only transforms, virtualized lists, and bounded resize handling. |
| [animated-react-components-craft](skills/animated-react-components-craft.md) | Build and integrate animated React components on demand with clean licensing, hydration safety, and strict GPU layer discipline. |
| [interactive-parallax-and-depth](skills/interactive-parallax-and-depth.md) | Implement smooth pointer and scroll parallax depth layers with strict clamping, perspective control, and reduced-motion static fallbacks. |
| [color-systems-oklch-and-contrast](skills/color-systems-oklch-and-contrast.md) | Construct perceptually uniform OKLCH color scales, semantic tokens, dark-mode surface elevation, and verified WCAG and APCA contrast. |
| [typography-scale-and-optical-polish](skills/typography-scale-and-optical-polish.md) | Configure fluid modular type scales, readable line measure, tabular numerals, optical alignment, clean truncation, and proper punctuation. |
| [surfaces-shadows-icons-and-states](skills/surfaces-shadows-icons-and-states.md) | Polish UI surfaces with concentric border radii, layered elevation shadows, aligned SVG icon grids, and complete interactive component states. |
| [interface-copy-forms-and-design-tokens](skills/interface-copy-forms-and-design-tokens.md) | Write concise action-oriented labels, constructive error recovery, safe destructive confirmations, inline form validation, and design token specs. |

## Curated lessons

The nine existing v1 lesson IDs are retained. Eleven new lessons extend the catalog to 20 records; each record contains only its ID, title, and content.

- `item-ui-01-reduced-motion` — Honor prefers-reduced-motion everywhere
- `item-ui-02-dom-safety` — Avoid raw HTML string injection sinks
- `item-ui-03-responsive-breakpoints` — Verify fluid layouts across viewport widths
- `item-ui-04-optical-alignment` — Align icons and badges optically
- `item-ui-05-compositor-only-motion` — Animate only compositor-friendly properties
- `item-ui-06-focus-and-hit-targets` — Keep focus rings and hit targets unmistakable
- `item-ui-07-react-bits-license` — Inspect component licenses before integration
- `item-ui-08-clamped-depth-input` — Clamp depth inputs and coalesce rendering
- `item-ui-09-static-motion-fallback` — Make motion optional throughout the lifecycle
- `item-ui-10-target-size-and-zoom` — Separate target size requirements from comfort targets
- `item-ui-11-roving-focus-and-dialogs` — Treat focus as a lifecycle contract
- `item-ui-12-spacing-and-rtl` — Derive responsive structure from content
- `item-ui-13-interruptible-motion` — Make transitions retargetable and bounded
- `item-ui-14-canvas-and-virtualization` — Budget pixels and mounted rows
- `item-ui-15-hydration-and-layer-budget` — Enhance a deterministic React first render
- `item-ui-16-oklch-and-gamut` — Build semantic color scales with gamut checks
- `item-ui-17-contrast-evidence` — Keep WCAG and APCA results distinct
- `item-ui-18-fluid-type-and-loading` — Verify typography beyond the ideal font state
- `item-ui-19-surface-state-matrix` — Specify surfaces and every interaction state
- `item-ui-20-copy-validation-and-tokens` — Tie copy and tokens to observed outcomes

## Online installation

1. In Agent Rocko, open **Work → Role Packs**.
2. Use **Import from GitHub** with `https://github.com/aivrar/rocko-ui-craft-skills`, or find the pack through `topic:agent-rocko-skill`.
3. Review the selected release version, manifest, preflight diff, and secret-scan results before approving installation. Choose v2.0.0 when a newer latest release is offered and this exact version is required.
4. Select the intended role. Skills stage inert into its **Value Check Skill Inbox** and lessons merge non-destructively. Review the staged procedures before adopting them into a working role.

## Offline installation

1. On a connected machine, open the [release page](https://github.com/aivrar/rocko-ui-craft-skills/releases/latest) and select the v2.0.0 release.
2. Download `rocko-ui-craft-skills-v2.0.0.rocko-role.zip` and the release's `SHA256SUMS.txt`. Confirm the archive's SHA-256 matches its exact entry in the checksum file. A checksum detects transfer changes; trust in the checksum source remains necessary.
3. Transfer the verified archive to the offline machine. In **Work → Role Packs**, use the local ZIP import, review the preflight, and approve the intended role import.
4. Confirm the imported manifest says v2.0.0 and the catalog contains 10 skills and 20 lessons. If the archive or checksum is unavailable, obtain the matching release assets before proceeding.

These are installation instructions, not a claim that this source checkout has published a release. The pack needs no recommended companion application and installs no animation library. Application integration happens separately under that application's dependency and license workflow.

## Scope and verification

### Verify a source or installed pack

Before adopting this version, check the following against the manifest and catalog:

- The pack ID is `rocko-ui-craft-skills` and the version is `2.0.0`.
- All ten skills listed above are present, and each skill's frontmatter name and description match its manifest entry.
- The lesson catalog contains exactly 20 unique IDs, including the nine retained v1 IDs listed above. Each lesson has only `item_id`, `title`, and `content` fields.
- Skill bodies contain concrete implementation and verification guidance. Importing the pack does not establish that an application meets accessibility or performance requirements.

For an application using these procedures, record the browser, device, viewport, and relevant assistive technology alongside observed results. Complete a keyboard journey through navigation, forms, dialogs, and error recovery. Repeat with reduced motion, zoom, long translations, both text directions, and light and dark themes. Profile animation and Canvas behavior on representative hardware; record missed frame budgets and unresolved issues before signoff.

The accessibility procedures distinguish WCAG 2.2 requirements from design comfort targets. APCA is supplemental to the WCAG contrast calculation. Frame budgets and motion durations are starting points to profile on representative hardware, not performance guarantees. Use the verification gates in each skill with real content, keyboard input, zoom, both text directions, light and dark modes, and reduced motion.

## Provenance and license

This pack is MIT licensed. Optional React Bits integrations require review of the exact selected release's license, notices, and any Commons Clause restrictions; this pack does not relicense those dependencies or vendor their source. Depth guidance adapts concepts attributed to Apache-2.0 Gemini DemoLab in the project brief into original implementation guidance. Importing actual upstream code requires its own source and notice review.
