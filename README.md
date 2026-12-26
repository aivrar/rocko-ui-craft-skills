# Rocko UI Craft Skills

> Official MIT Skill Pack (`v1.1.0`) for [**Agent Rocko**](https://github.com/aivrar/AgentRocko) (`topic:agent-rocko-skill`).

Frontend craft, purposeful motion transitions, keyboard accessibility, layout hierarchy, and safe canvas UI workflows.

- **Wiki & Reference:** [GitHub Wiki](https://github.com/aivrar/rocko-ui-craft-skills/wiki)
- **Releases & Checksums:** [Latest Release (`v1.1.0`)](https://github.com/aivrar/rocko-ui-craft-skills/releases/latest)
- **Companion Rocko Apps:** [Rocko Code IDE](https://github.com/aivrar/rocko-code-ide) · [Rocko App Manager](https://github.com/aivrar/rocko-app-manager) · [Rocko Motion Studio](https://github.com/aivrar/rocko-motion-studio)
- **Catalog:** [All Official Skill Packs](https://github.com/topics/agent-rocko-skill) · [Agent Rocko Ecosystem](https://agentrocko.com/projects/)

## Included Skills (6 Skills · 9 Curated Lessons)

| Skill | Purpose | File |
| --- | --- | --- |
| `accessible-keyboard-and-focus` | Build keyboard-navigable interfaces with semantic controls, visible focus states, logical tab order, and accessible labeling. | [`skills/accessible-keyboard-and-focus.md`](skills/accessible-keyboard-and-focus.md) |
| `layout-spacing-and-hierarchy` | Establish clean spacing scales, optical alignment, typographic hierarchy, and responsive layouts without visual clutter. | [`skills/layout-spacing-and-hierarchy.md`](skills/layout-spacing-and-hierarchy.md) |
| `purposeful-ui-transitions` | Design fast, tactile interface transitions using compositor-only properties, natural easing, interruptibility, and reduced-motion fallbacks. | [`skills/purposeful-ui-transitions.md`](skills/purposeful-ui-transitions.md) |
| `zero-jank-canvas-ui-hygiene` | Keep local Canvas and web UI views fast, memory-safe, DOM-safe, and free of external dependencies or layout jank. | [`skills/zero-jank-canvas-ui-hygiene.md`](skills/zero-jank-canvas-ui-hygiene.md) |
| `animated-react-components-craft` | Integrate React Bits components on demand with license review, inspected props, accessible behavior, and reduced-motion support. | [`skills/animated-react-components-craft.md`](skills/animated-react-components-craft.md) |
| `interactive-parallax-and-depth` | Create restrained depth effects using compositor-only transforms, clamped input, efficient updates, and reduced-motion fallbacks. | [`skills/interactive-parallax-and-depth.md`](skills/interactive-parallax-and-depth.md) |

## Curated Lessons

- `item-ui-01-reduced-motion` — Honor prefers-reduced-motion everywhere
- `item-ui-02-dom-safety` — Avoid raw HTML string injection sinks
- `item-ui-03-responsive-breakpoints` — Verify fluid layouts across viewport widths
- `item-ui-04-optical-alignment` — Align icons and badges optically
- `item-ui-05-compositor-only-motion` — Animate only compositor-friendly properties
- `item-ui-06-focus-and-hit-targets` — Keep focus rings and hit targets unmistakable
- `item-ui-07-react-bits-license` — Inspect component licenses before integration
- `item-ui-08-clamped-depth-input` — Clamp depth inputs and coalesce rendering
- `item-ui-09-static-motion-fallback` — Make motion optional throughout the lifecycle

## Provenance

The depth guidance adapts concepts attributed to Apache-2.0 Gemini DemoLab in the project brief. React Bits is an optional on-demand integration in user applications, subject to its exact release license and Commons Clause. No upstream source is bundled or vendored; the pack MIT license does not relicense those dependencies.

## Install in Agent Rocko

1. Open **Work → Role Packs** inside [Agent Rocko](https://github.com/aivrar/AgentRocko).
2. Search `topic:agent-rocko-skill` or paste `https://github.com/aivrar/rocko-ui-craft-skills` into **Import from GitHub**.
3. Review the preflight diff and secret scan, then approve installation.
4. Skills stage inert into the target role's **Value Check Skill Inbox** and lessons merge non-destructively.

Offline install: download `rocko-ui-craft-skills-v1.1.0.rocko-role.zip` and `SHA256SUMS.txt` from [GitHub Releases](https://github.com/aivrar/rocko-ui-craft-skills/releases/latest) and import the verified ZIP.

## License

MIT — see [`LICENSE`](LICENSE).
