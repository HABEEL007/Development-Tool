---
name: ui-design-system
description: Use when building or styling UI so it stays consistent: colors, typography, spacing, radii, shadows, and reusable tokens.
---

# Ui Design System

## Rules
1. Define design tokens once (CSS variables or Tailwind theme): colors, font sizes, spacing, radius, shadow. Never hardcode hex values in components.
2. Use a spacing scale based on 4px/8px multiples. No arbitrary values like 13px.
3. Limit typography to one or two font families and a fixed size scale (e.g. 12/14/16/20/24/32/48).
4. Colors: one primary, one neutral scale, and semantic colors (success, warning, danger, info). Check contrast is at least 4.5:1 for body text.
5. Every interactive element needs default, hover, focus, active, disabled, and loading states.
6. Reuse existing components before creating new ones. Search the codebase first.
7. Keep visual hierarchy clear: one primary action per screen, secondary actions visually quieter.
8. Avoid generic template look: choose deliberate type, spacing, and color rather than default component-library styling.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
