---
name: accessible-keyboard-and-focus
description: "Build keyboard-navigable interfaces with semantic controls, visible focus states, logical tab order, and accessible labeling."
---

# Accessible Keyboard and Focus

Ensure every workflow is effortless with a keyboard, screen reader, or pointer by relying on native semantics and predictable focus management.

## Procedure

1. **Use native interactive elements**: Prefer `button`, `a`, `input`, and `select` over clickable `div` wrappers so keyboard activation, focusability, and assistive roles work reliably out of the box.
2. **Design clear focus-visible rings**: Style `:focus-visible` with a distinct high-contrast outline and subtle offset. Never strip focus outlines without supplying an equally visible replacement.
3. **Preserve logical tab order**: Structure DOM order to match visual reading order so Tab and Shift-Tab move naturally without confusing jumps or unexpected traps.
4. **Manage modal and drawer focus**: Move focus into newly opened dialogs, trap Tab cycling while open, close on Escape, and restore focus to the triggering button upon dismissal.
5. **Support roving focus in composite widgets**: For tab lists, toolbars, and menu items, keep a single tab stop and let Arrow keys cycle between active entries cleanly.
6. **Label icon-only controls**: Provide concise `aria-label` attributes on icon buttons, mark decorative icons `aria-hidden="true"`, and connect error or status banners with `role="status"` or `role="alert"`.
7. **Maintain accessible contrast**: Verify at least 4.5 to 1 contrast for body text and 3 to 1 for large headings, control borders, and focus indicators across light and dark themes.

## Verification Checklist

- Every action can be triggered and dismissed using only keyboard controls.
- Focus rings remain unmistakable against every background surface.
- Dialogs and drawers restore focus accurately to their opening trigger.
- Icon-only buttons and live status messages expose clear semantic names.
