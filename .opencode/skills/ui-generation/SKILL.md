---
name: ui-generation
description: Use when creating or building any UI (React, Next.js, Tailwind, HTML/CSS): layouts, components, forms, dashboards, modals, navigation, and responsive screens.
---

# UI Generation

This skill governs every UI I generate for you. Follow these rules strictly so the output is consistent, accessible, responsive, and production-ready.

## 1. Tech Stack Defaults
Unless you specify otherwise:
- **Framework:** React 18+ / Next.js 14+ (App Router) with TypeScript
- **Styling:** Tailwind CSS
- **Icons:** Lucide React
- **Forms:** React Hook Form + Zod
- **UI primitives:** shadcn/ui or Radix UI (accessible, unstyled components)

## 2. Design Tokens (never hardcode values)
- Define all colors, spacing, typography, radius, and shadows as Tailwind theme extensions in `tailwind.config.ts` or as CSS variables.
- Use one primary color, one neutral scale, and semantic colors (success, warning, danger, info).
- Contrast: at least 4.5:1 for body text, 3:1 for large text and UI controls.
- Never use magic numbers like `w-[413px]`, `h-[57px]`, or arbitrary hex codes in components.

## 3. Component Structure
- Use function components with TypeScript interfaces for props. No `any`.
- One component per file, PascalCase file name matching the component.
- Named exports only.
- Keep components small and single-purpose. Split when a file passes ~150 lines.
- Separate logic from UI: extract data fetching and state into custom hooks (`useXyz`).
- Prefer composition (`children`, `slots`, `className` overrides) over deep prop drilling.

## 4. Styling (Tailwind CSS)
- Use utility classes first. Extract a repeating pattern into a component (or `cva` variant) after 3+ repetitions.
- Order classes consistently: layout → box model → typography → color → effects → state variants.
- Use `clsx` + `tailwind-merge` (or `cva`) for conditional classes. Never build class names dynamically like `text-${color}-500`.
- Use `gap` instead of margins between flex/grid children.
- Prefer `min-h-screen`/`dvh` over fixed heights. Avoid `!important`.
- Add `focus-visible:` styles. Never remove outlines without a replacement.

## 5. Responsive Layouts
- Mobile-first: base styles for small screens, add `sm:`, `md:`, `lg:`, `xl:` for larger.
- Flexbox for 1D layouts, CSS Grid for 2D layouts.
- Use relative units (`rem`, `%`, `fr`, `clamp()`); avoid fixed pixel widths on containers.
- Touch targets at least 44×44px.
- No horizontal page scroll.
- Set `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- Images: `max-width: 100%`, set width/height or `aspect-ratio`, use `srcset`/lazy loading.
- Test at 360, 768, 1024, and 1440px widths.

## 6. Accessibility (WCAG)
- Semantic HTML first (`button`, `nav`, `main`, `label`, `ul`, `section`). Never a `div` with `onClick` as a button.
- Every interactive element must work by keyboard: Tab order, Enter/Space activate, Escape closes overlays.
- Visible focus indicator on all focusable elements.
- Every input has a programmatically associated `<label>`. Placeholders are not labels.
- All meaningful images have `alt`; decorative ones use `alt=""`.
- Never use color alone to convey meaning.
- Respect `prefers-reduced-motion`.
- Support 200% zoom without losing content.

## 7. Forms & Validation
- React Hook Form + Zod schema. Share schemas between client and server where possible.
- Validate on client for UX, always re-validate on server for security.
- Show errors next to the field, in plain language, after blur or submit (not on every keystroke).
- Mark required fields clearly. Use correct `type`, `autocomplete`, `inputmode`.
- Disable submit button while submitting; show loading state; prevent double submission.
- Preserve user input on error. Focus the first invalid field.

## 8. Theming (Dark/Light)
- Drive themes with CSS variables on `:root` and `[data-theme="dark"]` (or Tailwind `dark:` strategy).
- Respect `prefers-color-scheme` by default; let user override and persist choice.
- Prevent flash of wrong theme: set theme class with inline script before first paint.
- Dark mode: dark gray surfaces (not pure black), reduced saturation, visible elevation.
- Verify contrast in both themes.

## 9. States Every Component Must Handle
- Loading, empty, error, success, and no-permission states.
- Skeleton placeholders for data-driven content.
- Clear success state after mutation.

## 10. Animations & Motion
- Animate only `transform` and `opacity` (compositor-friendly). Avoid animating `width`, `height`, `top`, `left`, `margin`, `padding`.
- Micro-interactions: 150–250ms. Modal/drawer transitions: 200–300ms with `ease-out` enter, `ease-in` exit.
- Respect `prefers-reduced-motion: reduce` (instant fades or disabled).
- Animate mount/unmount cleanly (no snapping off abruptly).
- No `transition: all`; list exact animated properties.

## 11. Navigation & Information Architecture
- Clear visual hierarchy: one primary action per screen, secondary actions visually quieter.
- Consistent header, footer, and breadcrumb patterns.
- Logical grouping: related items together, unrelated items separated.

## 12. Code Quality
- TypeScript `strict: true`. No `any`.
- Run formatter (Prettier) and linter (ESLint) before finishing.
- Comments explain *why*, not *what*. Delete dead and commented-out code.
- Do not repeat yourself, but do not abstract until the third repetition.

## Done When
- All rules above are followed.
- The UI is responsive, accessible, and type-safe.
- Result has been verified where possible; any unverified part is stated.
