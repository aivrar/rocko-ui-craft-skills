---
name: accessible-keyboard-and-focus
description: "Design WCAG 2.2 keyboard navigation, roving tabindex, focus traps, ARIA live announcements, reduced motion, and 200 percent zoom resilience."
---

# Accessible Keyboard and Focus

## Establish the interaction contract
Use native buttons for actions, links for navigation, and labeled inputs for data. A native button already provides Enter and Space activation; do not attach duplicate key handlers that submit twice. Keep visible label text in the accessible name so speech input can target it. Decorative SVGs are hidden from assistive technology. A disabled action needs an adjacent explanation when users otherwise cannot discover why it is unavailable. Never use a positive tabindex to repair an illogical DOM sequence.

Map every workflow before styling: entry point, primary action, validation error, cancel route, and final focus destination. Keep DOM reading order aligned with visual order. CSS grid placement must not make Tab jump between distant columns. Provide a skip link to the main region and landmarks with distinct names when repeated. Test the page with styles removed to expose ordering mistakes that a screenshot conceals.

## Composite widgets and roving focus
Use roving tabindex only for a widget with an established keyboard pattern, such as a toolbar or tab list. Give one eligible item tabindex 0 and its peers tabindex -1. Arrow keys move focus in the widget; Home and End reach its boundaries. For horizontal widgets account for text direction, and leave vertical page scrolling alone unless Up and Down are part of that widget's pattern. Tab must leave the composite rather than visit each item. Skip unavailable items according to the chosen pattern and document that choice.

For tabs, link each tab to its panel and expose aria-selected. Automatic activation is appropriate only when panels appear without noticeable delay; otherwise arrows move focus and Enter or Space selects. If an active item is deleted, move focus to the next surviving item, then the previous one, then the widget's logical fallback. Do not leave focus on a detached node. For long virtualized collections, keep the focused item mounted or use a carefully tested aria-activedescendant pattern with stable IDs.

## Modal lifecycle
Prefer a native dialog opened with showModal when platform support meets the application target. Supply an accessible title and visible close control. Choose initial focus deliberately: a safe action for a short confirmation, or a heading with tabindex -1 for a long explanation. Make background content inert while the modal is active. For custom traps, calculate eligible visible focus targets after DOM changes, wrap both Tab directions, and handle the zero-target case by focusing the dialog container.

Escape closes the topmost dismissible layer. Closing a nested popover must not dismiss its parent dialog. Store the opener before showing the modal and restore focus if it still exists and is usable; otherwise use the nearest meaningful surviving action. Remove inert state and key handlers even when the component exits through an error path. A visual exit animation must not leave an invisible modal intercepting keyboard input.

## Focus, targets, and announcements
Start with a 2 px solid focus-visible outline and 2 px offset. Verify at least 3 to 1 contrast against adjacent colors as a design target and inspect forced-colors mode. Do not clip outlines with overflow on rounded cards. Sticky headers and bottom bars must not fully hide the focused control; use scroll-padding and scroll-margin sized to their actual overlap. Aim for 44 by 44 CSS px targets. WCAG 2.2 AA target size minimum is 24 by 24 CSS px subject to its spacing and other exceptions; do not mistake a comfortable design target for the normative threshold.

Keep a polite role=status region mounted before updating its text. Announce outcomes such as “3 results loaded” once per meaningful update, not on every keystroke. Use role=alert sparingly for urgent failures, without stealing focus. Link field errors with aria-describedby, set aria-invalid after validation, and move focus to an error summary after a failed submission. The summary should link to each invalid field and describe how to fix it.

## Verification gates
Run a full keyboard journey using Tab, Shift-Tab, Enter, Space, Escape, arrows, Home, and End. Verify every focus destination after deleting records, closing layers, changing routes, and handling errors. Inspect names, roles, and states with a screen reader rather than relying on ARIA attributes alone. Repeat at 200 percent zoom and at a 320 CSS px viewport for reflow, with long translations and both text directions. At 400 percent zoom inspect the applicable WCAG reflow expectations separately. Enable reduced motion before loading and while a dialog is open; cancel spatial effects and retain immediate state changes. Record browser, assistive technology, viewport, and any unresolved keyboard path before signoff.
