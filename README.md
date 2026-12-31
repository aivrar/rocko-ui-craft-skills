# Rocko UI Craft Skills

![Rocko UI Craft Skills](https://agentrocko.com/assets/skills/rocko-ui-craft-skills-hero.png)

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

---

## Part of the Agent Rocko Ecosystem

This skill pack is built for [**Agent Rocko**](https://github.com/aivrar/AgentRocko) — an open-source, MIT-licensed local-first multi-agent AI desktop workspace for Windows and Linux. Install any official app directly from **Apps → Discover** (`topic:agent-rocko-app`) or any official skill pack from **Work → Role Packs** (`topic:agent-rocko-skill`).

### Official MIT Rocko Apps (12 Apps)

| Project | Version | What It Does | Links |
| --- | --- | --- | --- |
| [**Agent Rocko**](https://github.com/aivrar/AgentRocko) | **Core Hub** | Local-first multi-agent AI desktop workspace (Windows & Linux), Canvas apps, Role/Skill Packs & GPU creative studios | [Website](https://agentrocko.com/) · [Wiki](https://github.com/aivrar/AgentRocko/wiki) · [Windows `.exe`](https://github.com/aivrar/AgentRocko/releases/latest) |
| [**Rocko App Manager**](https://github.com/aivrar/rocko-app-manager) | `v1.2.2` | Starter hub & visual App Builder — pin apps, wrap GitHub repos, design `rocko-app.json` blueprints | [Wiki](https://github.com/aivrar/rocko-app-manager/wiki) · [Releases](https://github.com/aivrar/rocko-app-manager/releases) |
| [**Rocko DAW**](https://github.com/aivrar/rocko-daw) | `v0.4.1` | AI-native multi-track DAW — tactile piano roll, live stereo oscilloscope & FFT, per-track FX rack, FluidSynth WAV synthesis, Overtone 48 kHz mastering & ACE-Step 1.5 | [Wiki](https://github.com/aivrar/rocko-daw/wiki) · [Releases](https://github.com/aivrar/rocko-daw/releases) |
| [**Rocko 3D Studio**](https://github.com/aivrar/rocko-3d-studio) | `v0.4.2` | 3D Asset Factory — WebGL2 Cook-Torrance PBR viewport, shared `ashen_core` rendering, opt-in installers (`TRELLIS.2`, `TripoSR`, `UniRig`, `Hunyuan3D-2`, `HY-Motion-1.0`, `nerfstudio`) & procedural meshes | [Wiki](https://github.com/aivrar/rocko-3d-studio/wiki) · [Releases](https://github.com/aivrar/rocko-3d-studio/releases) |
| [**Rocko Game Studio**](https://github.com/aivrar/rocko-game-studio) | `v0.3.3` | Co-driven 2D & 3D playable game workbench — JS engine packs (Three.js/PlayCanvas/Phaser/Rapier/Gelatin/Rigby2D), Godot 4, shared Raea MP4 render & portable HTML5 export | [Wiki](https://github.com/aivrar/rocko-game-studio/wiki) · [Releases](https://github.com/aivrar/rocko-game-studio/releases) |
| [**Rocko CAD Studio**](https://github.com/aivrar/rocko-cad-studio) | `v0.3.1` | Code-first parametric mechanical CAD & 3D printing workbench in millimeters — CNC 3D viewport, printability checks, CadQuery/OpenSCAD/FreeCAD installers & binary STL/OBJ export | [Wiki](https://github.com/aivrar/rocko-cad-studio/wiki) · [Releases](https://github.com/aivrar/rocko-cad-studio/releases) |
| [**Rocko Motion Studio**](https://github.com/aivrar/rocko-motion-studio) | `v0.3.3` | Code-first 60 FPS motion graphics, explainers & launch video workbench — shared `raea` & `ashen_core`, `openmontage`, `bloodshot`, beat-synced timeline, Brand Kits & VME handoff | [Wiki](https://github.com/aivrar/rocko-motion-studio/wiki) · [Releases](https://github.com/aivrar/rocko-motion-studio/releases) |
| [**Rocko Code IDE**](https://github.com/aivrar/rocko-code-ide) | `v0.1.2` | VS Code-inspired co-driven codebase workbench — live diffs, SHA-256 locking, local Git, diagnostics, bounded runner & Stage 2 OpenVSCode status | [Wiki](https://github.com/aivrar/rocko-code-ide/wiki) · [Releases](https://github.com/aivrar/rocko-code-ide/releases) |
| [**Rocko LoRA Studio**](https://github.com/aivrar/rocko-lora-studio) | `v0.2.1` | FLUX.2, Wan 2.2, Qwen-Image, LTX-Video, HunyuanVideo, Z-Image Turbo, Flux, Wan 2.1 & SDXL LoRA training studio wrapping `ostris/ai-toolkit` | [Wiki](https://github.com/aivrar/rocko-lora-studio/wiki) · [Releases](https://github.com/aivrar/rocko-lora-studio/releases) |
| [**Rocko Model Arena**](https://github.com/aivrar/rocko-model-arena) | `v0.1.0` | Zero-dependency blind side-by-side AI evaluation lab — shuffled cards, unique-word diff highlights, local Elo leaderboard (base 1500, K=32) & Markdown/JSON scorecards | [Wiki](https://github.com/aivrar/rocko-model-arena/wiki) · [Releases](https://github.com/aivrar/rocko-model-arena/releases) |
| [**Rocko Talking Studio**](https://github.com/aivrar/rocko-talking-studio) | `v0.3.1` | Audio-driven lip-sync & portrait expression studio — 1-click isolated `MuseTalk` & `LivePortrait` runtime installers, TTS integration & VME handoff | [Wiki](https://github.com/aivrar/rocko-talking-studio/wiki) · [Releases](https://github.com/aivrar/rocko-talking-studio/releases) |
| [**Rocko Torrent**](https://github.com/aivrar/rocko-torrent) | `v0.1.4` | BitTorrent & open-weight AI model downloader — PirateFace, NostrFace, AcademicTorrents, Internet Archive, Torznab, magnets, optional seeding & static GGUF safety scanning | [Wiki](https://github.com/aivrar/rocko-torrent/wiki) · [Releases](https://github.com/aivrar/rocko-torrent/releases) |
| [**Rocko Train Studio**](https://github.com/aivrar/rocko-train-studio) | `v0.2.3` | Full-spectrum local model & adapter trainer (LLM QLoRA, VLM, `FLUX.2`, `Wan 2.2`, `LTX-Video`, `Kokoro-82M`, `ACE-Step 1.5`, `Whisper`, embeddings & `AnyFlow`) + static GGUF safety checks | [Wiki](https://github.com/aivrar/rocko-train-studio/wiki) · [Releases](https://github.com/aivrar/rocko-train-studio/releases) |

### Official Curated MIT Skill Packs (6 Packs · `v2.0.0` · `74` Deep Skills, `140` Lessons · [`topic:agent-rocko-skill`](https://github.com/topics/agent-rocko-skill))

Install directly inside Agent Rocko via **Work → Role Packs → Discover & Import → Search GitHub (Skill Packs)**:

| Skill Pack | Version | Included Craft | Links |
| --- | --- | --- | --- |
| [**Rocko GameDev Skills**](https://github.com/aivrar/rocko-gamedev-skills) | `v2.0.0` | 24 deep skills, 40 lessons — photoreal Three.js/WebGPU, every visual style, GPU/CPU speed & compression, all engines, combat feel, procedural worlds, adaptive audio & rollback netcode | [Wiki](https://github.com/aivrar/rocko-gamedev-skills/wiki) · [Release](https://github.com/aivrar/rocko-gamedev-skills/releases/latest) |
| [**Rocko 3D Blender Skills**](https://github.com/aivrar/rocko-3d-blender-skills) | `v2.0.0` | 12 deep skills, 24 lessons — metric GLB, UV/PBR cage baking, rigging/blendshapes, watertight LODs, bpy automation, Geometry Nodes, CAD decimation & Blender MCP/Ashen handoff | [Wiki](https://github.com/aivrar/rocko-3d-blender-skills/wiki) · [Release](https://github.com/aivrar/rocko-3d-blender-skills/releases/latest) |
| [**Rocko Motion Video Skills**](https://github.com/aivrar/rocko-motion-video-skills) | `v2.0.0` | 10 deep skills, 20 lessons — damped beat-reactor envelopes, spring/easing choreography, 3D/Ashen shots, VME/FFmpeg bt709 rendering, -14 LUFS audio ducking & shortform cuts | [Wiki](https://github.com/aivrar/rocko-motion-video-skills/wiki) · [Release](https://github.com/aivrar/rocko-motion-video-skills/releases/latest) |
| **Rocko UI Craft Skills** *(this pack)* | `v2.0.0` | 10 deep skills, 20 lessons — OKLCH/WCAG/APCA color systems, fluid typography, concentric surfaces/shadows/icons, purposeful motion, UX copy/tokens & zero-jank Canvas UI | [Wiki](https://github.com/aivrar/rocko-ui-craft-skills/wiki) · [Release](https://github.com/aivrar/rocko-ui-craft-skills/releases/latest) |
| [**Rocko Gemini Dev Skills**](https://github.com/aivrar/rocko-gemini-dev-skills) | `v2.0.0` | 10 deep skills, 20 lessons — context caching, multimodal verification, structured tool loops, thinking budgets, streaming retries, eval harnesses & Search/Code grounding | [Wiki](https://github.com/aivrar/rocko-gemini-dev-skills/wiki) · [Release](https://github.com/aivrar/rocko-gemini-dev-skills/releases/latest) |
| [**Rocko Game Modding Skills**](https://github.com/aivrar/rocko-game-modding-skills) | `v2.0.0` | 8 deep skills, 16 lessons — sandbox isolation, Unreal/Unity/Godot/Bethesda loaders, DDS/BC7 normals, skeleton retargeting, audio banks, digest rollback & VME showcases | [Wiki](https://github.com/aivrar/rocko-game-modding-skills/wiki) · [Release](https://github.com/aivrar/rocko-game-modding-skills/releases/latest) |

> **Explore more:** [agentrocko.com](https://agentrocko.com/) · [User Manual](https://agentrocko.com/manual/) · [All Projects](https://agentrocko.com/projects/) · [Rocko Apps Guide](https://github.com/aivrar/AgentRocko/wiki/Rocko-Apps) · [Role & Skill Packs Guide](https://github.com/aivrar/AgentRocko/wiki/Role-and-Skill-Packs)

## License

MIT — see [LICENSE](LICENSE).
