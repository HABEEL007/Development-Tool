---
name: i18n-localization
description: Use when adding multiple languages, locale formatting, or right-to-left support (for example English and Urdu).
---

# I18N Localization

## Rules
1. Never hardcode user-facing strings; use a translation library (next-intl, react-i18next) with keyed message files.
2. Use ICU message format for plurals and variables. Never build sentences by concatenation.
3. Format dates, numbers, and currency with `Intl` using the active locale.
4. Support RTL: use logical CSS properties (`margin-inline-start`, `padding-inline`), set `dir` on `<html>`, mirror directional icons.
5. Load a font that supports the script (for Urdu use Nastaliq or Naskh fonts) and test line height.
6. Keep locale in the URL (`/en`, `/ur`) and set `lang` and `hreflang` correctly.
7. Allow text expansion; avoid fixed-width buttons and truncated labels.
8. Store text as UTF-8 end to end (DB, API, files).

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
