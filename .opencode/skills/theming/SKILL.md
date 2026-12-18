---
name: theming
description: Use when implementing dark/light mode or multiple themes.
---

# Theming

## Rules
1. Drive themes with CSS variables on `:root` and `[data-theme="dark"]` (or Tailwind `dark:` class strategy). No per-component hardcoded colors.
2. Respect `prefers-color-scheme` by default; let the user override and persist the choice.
3. Prevent flash of wrong theme: set the theme class with an inline script before first paint.
4. Dark mode is not inverted colors: use dark gray surfaces (not pure black), reduce saturation, keep elevation visible.
5. Verify contrast in both themes. Test images, charts, and shadows in both.
6. Use semantic token names (`--surface`, `--text-muted`), not literal names (`--gray-200`).

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
