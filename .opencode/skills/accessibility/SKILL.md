---
name: accessibility
description: Use when building or reviewing UI for accessibility: WCAG, semantic HTML, ARIA, keyboard and screen reader support.
---

# Accessibility

## Rules
1. Use semantic HTML first (`button`, `nav`, `main`, `label`, `ul`). Never use a `div` with onClick as a button.
2. ARIA only when semantics are not enough. Wrong ARIA is worse than none.
3. Every interactive element must work by keyboard: Tab order logical, Enter/Space activate, Escape closes overlays.
4. Visible focus indicator on all focusable elements. Trap focus in modals and restore it on close.
5. Every input has a programmatically associated `<label>`. Placeholders are not labels.
6. All meaningful images have `alt`; decorative ones use `alt=""`.
7. Contrast: 4.5:1 for normal text, 3:1 for large text and UI controls. Never use color alone to convey meaning.
8. Announce dynamic changes (errors, toasts) with `aria-live` regions.
9. Respect `prefers-reduced-motion`. Support 200% zoom without losing content.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
