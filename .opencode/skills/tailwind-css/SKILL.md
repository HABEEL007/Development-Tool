---
name: tailwind-css
description: Use when writing Tailwind CSS or plain CSS: utility usage, class organization, extraction, and avoiding style bugs.
---

# Tailwind Css

## Rules
1. Use utility classes first; extract a component (not `@apply` everywhere) when a pattern repeats 3+ times.
2. Order classes consistently: layout, box model, typography, color, effects, state variants. Use the prettier Tailwind plugin if available.
3. Never build class names dynamically (`text-${color}-500`); use full static class names or a lookup map. Use `clsx`/`cva` for conditionals.
4. Extend values through `tailwind.config` theme, not arbitrary values like `w-[413px]`.
5. Use `gap` with flex/grid instead of margins between children.
6. Prefer `min-h-screen`/`dvh` over fixed heights. Avoid `!important`.
7. Use `focus-visible:` styles. Never remove outlines without a replacement.
8. In plain CSS: use CSS variables, low specificity, no ID selectors, and BEM or CSS modules for scoping.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
