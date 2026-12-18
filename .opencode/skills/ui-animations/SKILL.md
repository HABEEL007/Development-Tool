---
name: ui-animations
description: Use when adding CSS transitions, modal/drawer/popover animations, micro-interactions, keyframes, or motion behavior to UI components.
---

# Ui Animations

## Rules
1. Animate only compositor-friendly properties (`transform` and `opacity`); avoid animating layout/paint properties (`width`, `height`, `top`, `left`, `margin`, `padding`, `box-shadow`).
2. Keep UI micro-interactions fast (`150ms`–`250ms`) and modal/drawer transitions snappy (`200ms`–`300ms`) with natural easing (`cubic-bezier(0.16, 1, 0.3, 1)` or `ease-out` on enter, `ease-in` on exit).
3. Always respect `@media (prefers-reduced-motion: reduce)` by disabling or minimizing motion to instant opacity fades.
4. Animate mount and unmount cleanly (keep element mounted until exit transition completes, or use `@starting-style` / transition lifecycle) so modals and popovers do not snap off abruptly.
5. Avoid `transition: all`; list exact animated properties (`transition-property: transform, opacity`).
6. Keep animations purposeful: communicate state changes, spatial hierarchy, or feedback without blocking user input (`pointer-events` during exit).
7. Avoid `will-change` globally; apply it only briefly for known heavy transforms if profiling shows jank.

## Done when
The rules above are followed, enter/exit and reduced-motion behavior are verified where possible, and any unverified part is stated.
