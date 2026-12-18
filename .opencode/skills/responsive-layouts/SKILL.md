---
name: responsive-layouts
description: Use when building layouts that must work across phone, tablet, and desktop.
---

# Responsive Layouts

## Rules
1. Design mobile-first: base styles for small screens, add `sm: md: lg:` for larger.
2. Use Flexbox for one-dimensional layouts and CSS Grid for two-dimensional ones.
3. Use relative units (`rem`, `%`, `fr`, `clamp()`); avoid fixed pixel widths on containers.
4. Touch targets at least 44x44px. Keep adequate spacing between tappable items.
5. No horizontal page scroll. Wide tables and code blocks scroll inside their own container.
6. Set `<meta name="viewport" content="width=device-width, initial-scale=1">`.
7. Images: `max-width: 100%`, set width/height or aspect-ratio to prevent layout shift, use `srcset`/lazy loading.
8. Test at 360, 768, 1024, and 1440px widths before declaring done.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
