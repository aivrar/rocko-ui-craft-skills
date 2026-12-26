---
name: purposeful-ui-transitions
description: "Choreograph fast, restrained UI transitions with exact durations, enter and exit easing, shared layout morphs, and gesture velocity."
---

# Purposeful UI Transitions

## Assign meaning before timing
Give each transition one job: acknowledge input, show origin and destination, preserve identity, or reveal hierarchy. A frequent action should become usable immediately even while its visual transition settles. Avoid choreographies that require the user to wait for one decorative animation before performing the next action. Maintain a motion inventory with trigger, properties, duration, easing, interruption rule, reduced-motion behavior, and focus destination.

Start with 100 to 160 ms for hover and press feedback, 180 to 240 ms for a popover entrance, 140 to 180 ms for its exit, and 260 to 340 ms for a large panel change. These are tuning ranges, not accessibility guarantees. A tiny 4 px translation does not need a 400 ms journey. Stagger only a few nonessential items at 20 to 30 ms intervals and cap total stagger delay at 120 ms. Never delay the main control or readable result behind a long cascade.

## Choose curves and origins
An entrance can use cubic-bezier(0.16, 1, 0.3, 1), providing early response and gentle settling. A deliberate exit can use cubic-bezier(0.4, 0, 1, 1) with a shorter duration. Use cubic-bezier(0.4, 0, 0.2, 1) when an object moves between two persistent resting positions. Keep all timing control points valid and inspect the resulting velocity rather than choosing a curve by name alone. Large overshoot can imply playfulness but is usually distracting in dense work interfaces.

Anchor scaling to the trigger edge. A menu opening below a button should have a top transform origin aligned with that button. Use modest scale ranges such as 0.98 to 1 with opacity 0 to 1. Keep text movement small to preserve readability. Shadows and filters can repaint large regions; prefer static shadows while the surface moves. Transform and opacity are candidates for compositing, not a guarantee that the browser will avoid all painting.

## Shared layout and interruption
For a shared layout morph, measure the first rectangle, apply the new layout, and measure the last rectangle in a controlled read phase. Derive dx = first.left - last.left, dy = first.top - last.top, sx = first.width divided by last.width, and sy = first.height divided by last.height. Guard zero dimensions. Invert with transform-origin at the top start and animate the transform to identity. Avoid scaling live text when the distortion is visible; move a surface shell and crossfade or independently translate its contents.

Do not read layout after every per-frame style write. Batch measurements before mutation and invalidate them on resize or font load. Use stable shared identities so unrelated items never morph into one another. A closing animation must not keep an invisible element focusable. Transfer focus according to the logical state change, mark outgoing duplicates inert, and remove temporary layers when the animation finishes or is canceled.

Rapid toggles must retarget from the current visual position. CSS transitions can reverse naturally; an animation API integration should read or preserve its current progress before replacing an effect. Handle animation cancellation as a normal completion path. Clear temporary transforms, resolve pending state once, and remove will-change. Do not let an old onfinish callback unmount a newly reopened panel. Use a generation counter or cancellation token to distinguish stale completions.

## Gestures and reduced motion
Estimate gesture velocity from recent samples over approximately 50 to 100 ms rather than one noisy event. Choose a unit such as CSS px per second and use it consistently. A bounded projection can use projected = position + velocity times 0.15 seconds; clamp it to legal snap points. Combine displacement and direction so a slow drag past halfway can complete while a short accidental flick does not. Keep standard page scrolling and provide keyboard buttons for the same outcome.

For reduced motion, remove translation, scale, parallax, and spring overshoot. Use immediate state changes or a brief opacity fade only when appropriate; the static state must carry the full meaning. Listen for preference changes during playback and cancel the effect cleanly. Do not simply set duration to a tiny value if application logic relies on a transitionend event, since that event may not occur as expected. Complete state through an explicit shared finalization function.

## Verification gates
Exercise open-close-open sequences at intervals shorter than the animation duration. Resize during motion, navigate away, change the motion preference, and remove the triggering element. Inspect focus, click interception, duplicate content, and final transforms after every interruption. Profile on representative hardware with a loaded page and inspect paint flashing and frame times. Record the slowest path and check that actions remain responsive. Reject an animation whose success depends on a single uninterrupted timeline or whose reduced-motion mode hides information.
