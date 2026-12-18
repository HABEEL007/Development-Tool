# OpenCode Skills Guide (All 74 Skills)

Complete reference for all **74 skills** currently installed in `.opencode/skills/` (**66** from the OpenCode Skills Pack + **8** built-in OpenCode repository skills).

> **Note:** This guide is saved at the project root (`SKILLS_GUIDE.md`) rather than inside `.opencode/skills/` so OpenCode's directory scanner (`packages/core/src/config/plugin/skill-scan.ts`) does not mistake it for a skill file.

## How Skills Work in OpenCode

- Each skill lives in its own directory at `.opencode/skills/<skill-name>/SKILL.md`.
- On startup, OpenCode reads the YAML frontmatter (`name` and `description`) of every `SKILL.md`.
- When your prompt matches a skill's `description`, OpenCode loads that skill's full rules into context.
- To verify loaded skills inside OpenCode, ask: `Which skills do you have available?`

## Categories Overview

| # | Category | Count | Skills |
| --- | --- | --- | --- |
| 1 | UI / Frontend | 10 | `ui-design-system`, `react-components`, `tailwind-css`, `responsive-layouts`, `accessibility`, `forms-validation`, `data-dashboards`, `theming`, `state-management`, `ui-animations` |
| 2 | Backend / API | 7 | `api-design`, `auth-patterns`, `database-design`, `orm-usage`, `background-jobs`, `microservices`, `error-logging` |
| 3 | Core Coding Quality | 6 | `clean-code`, `refactoring`, `design-patterns`, `type-safety`, `code-review`, `performance-optimization` |
| 4 | Testing & Debugging | 4 | `unit-testing`, `e2e-testing`, `debugging-workflow`, `tdd` |
| 5 | Security & DevOps | 2 | `security-review`, `devops-workflow` |
| 6 | AI / ML Engineering | 5 | `computer-vision`, `model-training`, `llm-integration`, `model-serving`, `ai-agents` |
| 7 | Documentation & Planning | 3 | `documentation`, `srs-architecture`, `task-planning` |
| 8 | Project Workflows | 4 | `project-scaffolding`, `codebase-exploration`, `safe-multi-file-edits`, `migrations-upgrades` |
| 9 | Web & Content | 6 | `nextjs-app`, `cms-integration`, `seo-web-performance`, `i18n-localization`, `ux-flows-wireframing`, `email-notifications` |
| 10 | Backend Extras | 8 | `python-best-practices`, `nodejs-typescript-backend`, `sql-query-writing`, `realtime-websockets`, `file-handling-uploads`, `third-party-api-integration`, `payments-integration`, `data-reconciliation` |
| 11 | Data & AI Extras | 6 | `data-analysis-pandas`, `nlp-pipelines`, `ocr-document-processing`, `video-streaming-rtsp`, `edge-deployment`, `prompt-engineering` |
| 12 | Security & Ops Extras | 5 | `privacy-compliance`, `observability-monitoring`, `linux-shell-scripting`, `git-advanced`, `pdf-report-generation` |
| 13 | OpenCode Repository Built-in Skills | 8 | `effect`, `focus-states`, `opencode-dev`, `pull-request`, `rtl-aware-development`, `sample-skill`, `tui-tests`, `unit-tests` |

## 1. UI / Frontend (10 skills)

### `ui-design-system`
- **File:** [.opencode/skills/ui-design-system/SKILL.md](.opencode/skills/ui-design-system/SKILL.md)
- **Triggers when:** Use when building or styling UI so it stays consistent: colors, typography, spacing, radii, shadows, and reusable tokens.
- **Rules (8):**
  - 1. Define design tokens once (CSS variables or Tailwind theme): colors, font sizes, spacing, radius, shadow. Never hardcode hex values in components.
  - 2. Use a spacing scale based on 4px/8px multiples. No arbitrary values like 13px.
  - 3. Limit typography to one or two font families and a fixed size scale (e.g. 12/14/16/20/24/32/48).
  - 4. Colors: one primary, one neutral scale, and semantic colors (success, warning, danger, info). Check contrast is at least 4.5:1 for body text.
  - 5. Every interactive element needs default, hover, focus, active, disabled, and loading states.
  - 6. Reuse existing components before creating new ones. Search the codebase first.
  - 7. Keep visual hierarchy clear: one primary action per screen, secondary actions visually quieter.
  - 8. Avoid generic template look: choose deliberate type, spacing, and color rather than default component-library styling.

### `react-components`
- **File:** [.opencode/skills/react-components/SKILL.md](.opencode/skills/react-components/SKILL.md)
- **Triggers when:** Use when creating or editing React components with TypeScript: structure, props, hooks, and composition.
- **Rules (10):**
  - 1. Use function components and hooks only. No class components.
  - 2. Type props explicitly with an interface/type. No `any`; use `unknown` and narrow.
  - 3. One component per file, named exports, PascalCase file names matching the component.
  - 4. Keep components small and single-purpose. Split when a file passes ~150 lines or mixes data fetching with presentation.
  - 5. Separate logic from UI: extract reusable logic into custom hooks (`useXyz`).
  - 6. Prefer composition (children, slots) over deep prop drilling or boolean-flag explosions.
  - 7. Use stable, unique `key` values in lists. Never use array index for reorderable lists.
  - 8. Memoize (`useMemo`, `useCallback`, `React.memo`) only after measuring a real problem.
  - 9. Handle loading, empty, and error states in every data-driven component.
  - 10. Clean up effects (listeners, timers, subscriptions). List all dependencies honestly.

### `tailwind-css`
- **File:** [.opencode/skills/tailwind-css/SKILL.md](.opencode/skills/tailwind-css/SKILL.md)
- **Triggers when:** Use when writing Tailwind CSS or plain CSS: utility usage, class organization, extraction, and avoiding style bugs.
- **Rules (8):**
  - 1. Use utility classes first; extract a component (not `@apply` everywhere) when a pattern repeats 3+ times.
  - 2. Order classes consistently: layout, box model, typography, color, effects, state variants. Use the prettier Tailwind plugin if available.
  - 3. Never build class names dynamically (`text-${color}-500`); use full static class names or a lookup map. Use `clsx`/`cva` for conditionals.
  - 4. Extend values through `tailwind.config` theme, not arbitrary values like `w-[413px]`.
  - 5. Use `gap` with flex/grid instead of margins between children.
  - 6. Prefer `min-h-screen`/`dvh` over fixed heights. Avoid `!important`.
  - 7. Use `focus-visible:` styles. Never remove outlines without a replacement.
  - 8. In plain CSS: use CSS variables, low specificity, no ID selectors, and BEM or CSS modules for scoping.

### `responsive-layouts`
- **File:** [.opencode/skills/responsive-layouts/SKILL.md](.opencode/skills/responsive-layouts/SKILL.md)
- **Triggers when:** Use when building layouts that must work across phone, tablet, and desktop.
- **Rules (8):**
  - 1. Design mobile-first: base styles for small screens, add `sm: md: lg:` for larger.
  - 2. Use Flexbox for one-dimensional layouts and CSS Grid for two-dimensional ones.
  - 3. Use relative units (`rem`, `%`, `fr`, `clamp()`); avoid fixed pixel widths on containers.
  - 4. Touch targets at least 44x44px. Keep adequate spacing between tappable items.
  - 5. No horizontal page scroll. Wide tables and code blocks scroll inside their own container.
  - 6. Set `<meta name="viewport" content="width=device-width, initial-scale=1">`.
  - 7. Images: `max-width: 100%`, set width/height or aspect-ratio to prevent layout shift, use `srcset`/lazy loading.
  - 8. Test at 360, 768, 1024, and 1440px widths before declaring done.

### `accessibility`
- **File:** [.opencode/skills/accessibility/SKILL.md](.opencode/skills/accessibility/SKILL.md)
- **Triggers when:** Use when building or reviewing UI for accessibility: WCAG, semantic HTML, ARIA, keyboard and screen reader support.
- **Rules (9):**
  - 1. Use semantic HTML first (`button`, `nav`, `main`, `label`, `ul`). Never use a `div` with onClick as a button.
  - 2. ARIA only when semantics are not enough. Wrong ARIA is worse than none.
  - 3. Every interactive element must work by keyboard: Tab order logical, Enter/Space activate, Escape closes overlays.
  - 4. Visible focus indicator on all focusable elements. Trap focus in modals and restore it on close.
  - 5. Every input has a programmatically associated `<label>`. Placeholders are not labels.
  - 6. All meaningful images have `alt`; decorative ones use `alt=""`.
  - 7. Contrast: 4.5:1 for normal text, 3:1 for large text and UI controls. Never use color alone to convey meaning.
  - 8. Announce dynamic changes (errors, toasts) with `aria-live` regions.
  - 9. Respect `prefers-reduced-motion`. Support 200% zoom without losing content.

### `forms-validation`
- **File:** [.opencode/skills/forms-validation/SKILL.md](.opencode/skills/forms-validation/SKILL.md)
- **Triggers when:** Use when building forms: fields, validation, error messaging, and submission handling.
- **Rules (8):**
  - 1. Use a form library (React Hook Form) with a schema validator (Zod). Share schemas between client and server where possible.
  - 2. Validate on the client for UX, always re-validate on the server for security.
  - 3. Show errors next to the field, in plain language, after blur or submit, not on every keystroke.
  - 4. Mark required fields clearly. Use correct input `type`, `autocomplete`, and `inputmode`.
  - 5. Disable the submit button while submitting and show loading state. Prevent double submission.
  - 6. Preserve user input on error. Focus the first invalid field.
  - 7. Show a clear success state and handle server errors with a form-level message.
  - 8. Never put secrets or hidden trust-based fields (price, role) in the client payload.

### `data-dashboards`
- **File:** [.opencode/skills/data-dashboards/SKILL.md](.opencode/skills/data-dashboards/SKILL.md)
- **Triggers when:** Use when building data tables, charts, KPIs, and dashboard layouts.
- **Rules (8):**
  - 1. Lead with the key numbers (KPI cards), then charts, then detailed tables.
  - 2. Pick the chart by question: trend = line, comparison = bar, part-of-whole = stacked bar (pie only for 2-4 slices), correlation = scatter.
  - 3. Label axes and units. Start bar charts at zero. Use at most 5-6 colors.
  - 4. Tables: sticky header, sortable columns, right-align numbers, pagination or virtualization over ~100 rows.
  - 5. Server-side pagination, filtering, and sorting for large datasets.
  - 6. Always handle loading skeletons, empty states, and error states.
  - 7. Format numbers, dates, and currency consistently via `Intl`. Show relative time with absolute on hover.
  - 8. Use Recharts or similar existing library; do not add a second chart library.

### `theming`
- **File:** [.opencode/skills/theming/SKILL.md](.opencode/skills/theming/SKILL.md)
- **Triggers when:** Use when implementing dark/light mode or multiple themes.
- **Rules (6):**
  - 1. Drive themes with CSS variables on `:root` and `[data-theme="dark"]` (or Tailwind `dark:` class strategy). No per-component hardcoded colors.
  - 2. Respect `prefers-color-scheme` by default; let the user override and persist the choice.
  - 3. Prevent flash of wrong theme: set the theme class with an inline script before first paint.
  - 4. Dark mode is not inverted colors: use dark gray surfaces (not pure black), reduce saturation, keep elevation visible.
  - 5. Verify contrast in both themes. Test images, charts, and shadows in both.
  - 6. Use semantic token names (`--surface`, `--text-muted`), not literal names (`--gray-200`).

### `state-management`
- **File:** [.opencode/skills/state-management/SKILL.md](.opencode/skills/state-management/SKILL.md)
- **Triggers when:** Use when deciding and implementing state: local, global, server cache, URL state.
- **Rules (8):**
  - 1. Choose the lowest scope that works: local `useState` first, then lifted state, then context, then a store.
  - 2. Server data belongs in React Query/TanStack Query (cache, refetch, invalidation), not in a global store.
  - 3. Use Zustand for simple global client state; Redux Toolkit only if the project already uses it or needs its tooling.
  - 4. Keep state minimal and derived values computed, never duplicated in state.
  - 5. Put shareable UI state (filters, tabs, pagination) in the URL.
  - 6. Never mutate state directly. Use immutable updates.
  - 7. Use selectors to avoid unnecessary re-renders. Do not store whole objects when an id suffices.
  - 8. Context is for low-frequency values (theme, auth), not fast-changing data.

### `ui-animations`
- **File:** [.opencode/skills/ui-animations/SKILL.md](.opencode/skills/ui-animations/SKILL.md)
- **Triggers when:** Use when adding CSS transitions, modal/drawer/popover animations, micro-interactions, keyframes, or motion behavior to UI components.
- **Rules (7):**
  - 1. Animate only compositor-friendly properties (`transform` and `opacity`); avoid animating layout/paint properties (`width`, `height`, `top`, `left`, `margin`, `padding`, `box-shadow`).
  - 2. Keep UI micro-interactions fast (`150ms`–`250ms`) and modal/drawer transitions snappy (`200ms`–`300ms`) with natural easing (`cubic-bezier(0.16, 1, 0.3, 1)` or `ease-out` on enter, `ease-in` on exit).
  - 3. Always respect `@media (prefers-reduced-motion: reduce)` by disabling or minimizing motion to instant opacity fades.
  - 4. Animate mount and unmount cleanly (keep element mounted until exit transition completes, or use `@starting-style` / transition lifecycle) so modals and popovers do not snap off abruptly.
  - 5. Avoid `transition: all`; list exact animated properties (`transition-property: transform, opacity`).
  - 6. Keep animations purposeful: communicate state changes, spatial hierarchy, or feedback without blocking user input (`pointer-events` during exit).
  - 7. Avoid `will-change` globally; apply it only briefly for known heavy transforms if profiling shows jank.

## 2. Backend / API (7 skills)

### `api-design`
- **File:** [.opencode/skills/api-design/SKILL.md](.opencode/skills/api-design/SKILL.md)
- **Triggers when:** Use when designing or implementing REST APIs with FastAPI or Express.
- **Rules (10):**
  - 1. Resource-based plural nouns (`/users/{id}`), correct verbs (GET read, POST create, PUT/PATCH update, DELETE remove).
  - 2. Return correct status codes: 200, 201, 204, 400, 401, 403, 404, 409, 422, 429, 500.
  - 3. Validate requests and responses with Pydantic (FastAPI) or Zod (Express). Define explicit response models; never return raw DB rows.
  - 4. Consistent error shape: `{ "error": { "code": "...", "message": "...", "details": [] } }`.
  - 5. Paginate every list endpoint (limit/offset or cursor) with a maximum page size.
  - 6. Version the API (`/api/v1`). Never break existing contracts silently.
  - 7. Keep route handlers thin: business logic goes in a service layer, data access in a repository layer.
  - 8. Use dependency injection (FastAPI `Depends`) for DB sessions, auth, and config.
  - 9. Make writes idempotent where retries are likely. Use async I/O for network and DB calls.
  - 10. Keep OpenAPI docs accurate with tags, summaries, and examples.

### `auth-patterns`
- **File:** [.opencode/skills/auth-patterns/SKILL.md](.opencode/skills/auth-patterns/SKILL.md)
- **Triggers when:** Use when implementing authentication and authorization: JWT, OAuth, sessions, RBAC.
- **Rules (8):**
  - 1. Hash passwords with argon2 or bcrypt. Never store or log plaintext.
  - 2. Access tokens short-lived (5-15 min); refresh tokens rotated, stored httpOnly+Secure+SameSite cookies, revocable server-side.
  - 3. Verify token signature, `exp`, `iss`, `aud`, and pin the algorithm.
  - 4. Authorization is separate from authentication: enforce roles/permissions server-side on every endpoint (RBAC with a permissions map).
  - 5. Check resource ownership on every access (prevent IDOR).
  - 6. Use established OAuth/OIDC libraries and the authorization code flow with PKCE. Never implement crypto yourself.
  - 7. Rate limit and lock out repeated failed logins. Use generic messages ('invalid credentials').
  - 8. Logout must invalidate refresh tokens. Re-authenticate for sensitive actions.

### `database-design`
- **File:** [.opencode/skills/database-design/SKILL.md](.opencode/skills/database-design/SKILL.md)
- **Triggers when:** Use when designing schemas and queries for PostgreSQL, including JSONB and migrations.
- **Rules (9):**
  - 1. Normalize first (3NF); denormalize only for measured performance needs.
  - 2. Every table: primary key, `created_at`, `updated_at`. Use UUID or bigserial consistently.
  - 3. Enforce integrity in the database: foreign keys, NOT NULL, UNIQUE, CHECK constraints.
  - 4. Index foreign keys and columns used in WHERE/JOIN/ORDER BY. Verify with `EXPLAIN ANALYZE`. Do not over-index write-heavy tables.
  - 5. Use JSONB for genuinely flexible/semi-structured data only; keep queryable fields as real columns; add GIN indexes for JSONB queries.
  - 6. Use `numeric` for money, `timestamptz` for time, `text` over arbitrary `varchar(n)`.
  - 7. All schema changes via versioned migrations (Alembic/Prisma). Never edit the DB by hand.
  - 8. Avoid N+1 queries: use joins or eager loading. Paginate large reads.
  - 9. Prefer soft delete only when audit/restore is required.

### `orm-usage`
- **File:** [.opencode/skills/orm-usage/SKILL.md](.opencode/skills/orm-usage/SKILL.md)
- **Triggers when:** Use when writing data access with SQLAlchemy or Prisma.
- **Rules (8):**
  - 1. Use one session per request, closed reliably (dependency or context manager). Never share sessions across threads/requests.
  - 2. Wrap multi-step writes in a transaction; commit once, rollback on error.
  - 3. Prevent N+1 with `selectinload`/`joinedload` (SQLAlchemy) or `include` (Prisma).
  - 4. Select only needed columns for large reads. Use bulk operations for batch inserts/updates.
  - 5. Keep models separate from API schemas (Pydantic/Zod). Never expose ORM models directly.
  - 6. Use the ORM's parameter binding. Raw SQL only when necessary and always parameterized.
  - 7. Generate migrations from model changes, then review the generated SQL before applying.
  - 8. Use async engine/session when the app is async.

### `background-jobs`
- **File:** [.opencode/skills/background-jobs/SKILL.md](.opencode/skills/background-jobs/SKILL.md)
- **Triggers when:** Use when adding caching, queues, scheduled tasks, or background processing.
- **Rules (8):**
  - 1. Move anything slow (>1s), retryable, or external (email, video processing, reports) out of the request cycle.
  - 2. Use an established queue (Celery, RQ, BullMQ, or FastAPI BackgroundTasks for trivial work) with Redis/RabbitMQ.
  - 3. Jobs must be idempotent: safe to run twice. Pass IDs, not large payloads.
  - 4. Set retries with exponential backoff, a max attempts limit, and a dead-letter queue.
  - 5. Set timeouts on every job. Log start, success, failure with a job id.
  - 6. Cache with explicit TTLs and a clear invalidation strategy. Namespace cache keys. Never cache user-specific data under shared keys.
  - 7. Expose job status to the client (queued/running/done/failed) for long tasks.
  - 8. Schedule periodic tasks with cron-like scheduler; guard against overlapping runs.

### `microservices`
- **File:** [.opencode/skills/microservices/SKILL.md](.opencode/skills/microservices/SKILL.md)
- **Triggers when:** Use when designing or modifying services that communicate with each other.
- **Rules (8):**
  - 1. Split by business capability with clear ownership. Do not split prematurely; start with a modular monolith if unsure.
  - 2. Each service owns its data; no shared database tables across services.
  - 3. Define explicit contracts (OpenAPI/protobuf) and version them. Backward-compatible changes only.
  - 4. Prefer async messaging (events) for decoupling, sync HTTP/gRPC for queries needing immediate answers.
  - 5. Every network call needs a timeout, retry with backoff, and circuit breaker.
  - 6. Add a `/health` and `/ready` endpoint to every service.
  - 7. Propagate a correlation/request id through all services and logs.
  - 8. Each service is independently deployable, configurable via env, and has its own tests.

### `error-logging`
- **File:** [.opencode/skills/error-logging/SKILL.md](.opencode/skills/error-logging/SKILL.md)
- **Triggers when:** Use when adding error handling, logging, and monitoring.
- **Rules (8):**
  - 1. Catch specific exceptions, not bare `except:`/`catch(e)`. Never swallow errors silently.
  - 2. Handle errors at the right layer; use a global exception handler for the API to produce consistent responses.
  - 3. Use structured logging (JSON) with levels: DEBUG, INFO, WARNING, ERROR, CRITICAL.
  - 4. Include context in logs: request id, user id (not PII), operation, duration.
  - 5. Never log secrets, tokens, passwords, or full personal data.
  - 6. Define custom exception classes for domain errors; map them to HTTP status codes in one place.
  - 7. Log stack traces server-side only. Clients get a generic message and an error id.
  - 8. Add health checks and alerts for error-rate and latency in production.

## 3. Core Coding Quality (6 skills)

### `clean-code`
- **File:** [.opencode/skills/clean-code/SKILL.md](.opencode/skills/clean-code/SKILL.md)
- **Triggers when:** Use for every coding task: naming, function design, readability, and structure.
- **Rules (9):**
  - 1. Names reveal intent: `get_active_users`, not `proc` or `data2`. Booleans read as questions (`is_valid`).
  - 2. Functions do one thing, ideally under ~30 lines, with at most 3-4 parameters.
  - 3. No magic numbers or strings: use named constants or enums.
  - 4. Early returns over deep nesting (max 3 levels).
  - 5. Comments explain why, not what. Delete dead and commented-out code.
  - 6. Do not repeat yourself, but do not abstract until the third repetition.
  - 7. Follow the existing project's conventions and style over personal preference.
  - 8. Keep files cohesive and small. Group by feature, not by file type, when the project allows.
  - 9. Run the project's formatter and linter (ruff/black, eslint/prettier) before finishing.

### `refactoring`
- **File:** [.opencode/skills/refactoring/SKILL.md](.opencode/skills/refactoring/SKILL.md)
- **Triggers when:** Use when restructuring existing code without changing behavior.
- **Rules (7):**
  - 1. Do not refactor without tests. If none exist, write characterization tests first.
  - 2. Change structure or behavior, never both in one commit.
  - 3. Make small steps; run tests after each one.
  - 4. Common moves: extract function, rename, inline, move, replace conditional with polymorphism, introduce parameter object.
  - 5. Remove duplication and dead code, but keep public APIs stable unless asked.
  - 6. Stay in scope: do not refactor unrelated files.
  - 7. Report what changed and confirm behavior is unchanged (tests pass).

### `design-patterns`
- **File:** [.opencode/skills/design-patterns/SKILL.md](.opencode/skills/design-patterns/SKILL.md)
- **Triggers when:** Use when choosing a structure for a recurring design problem.
- **Rules (6):**
  - 1. Use a pattern only to solve a real problem present now. Simplicity beats cleverness.
  - 2. Common fits: Factory (object creation varies), Strategy (swappable algorithms), Observer/pub-sub (event notification), Repository (data access), Adapter (wrap third-party APIs), Dependency Injection (testability).
  - 3. Prefer composition over inheritance.
  - 4. Follow SOLID where it reduces coupling; do not create interfaces with a single implementation by default.
  - 5. Name the pattern in a brief comment or docstring so readers recognize it.
  - 6. Match the idioms of the language (Pythonic functions and modules over Java-style class hierarchies).

### `type-safety`
- **File:** [.opencode/skills/type-safety/SKILL.md](.opencode/skills/type-safety/SKILL.md)
- **Triggers when:** Use when working with TypeScript or Python type hints.
- **Rules (7):**
  - 1. TypeScript: `strict: true`. No `any`; use `unknown` and narrow, or generics.
  - 2. Use union types and discriminated unions to model states instead of optional-field soup.
  - 3. Derive types from schemas (`z.infer`) so runtime validation and types never drift.
  - 4. Type external data at the boundary (API, JSON, env) and validate it at runtime.
  - 5. Python: annotate all public functions; use `Optional`, `TypedDict`, `Protocol`, dataclasses/Pydantic models.
  - 6. Run `mypy`/`pyright` or `tsc --noEmit` and fix errors rather than silencing them. Justify any `# type: ignore` or `@ts-expect-error` with a comment.
  - 7. Avoid non-null assertions (`!`) and unchecked casts.

### `code-review`
- **File:** [.opencode/skills/code-review/SKILL.md](.opencode/skills/code-review/SKILL.md)
- **Triggers when:** Use when reviewing code, a diff, or a pull request.
- **Rules (8):**
  - 1. Review in order: correctness, security, tests, design, performance, readability, style.
  - 2. Check edge cases: null/empty, boundaries, concurrency, failure paths, large inputs.
  - 3. Confirm tests cover the change and actually assert behavior.
  - 4. Flag security issues (input validation, auth, secrets) per the security-review skill.
  - 5. Check for breaking changes to APIs, schemas, and config.
  - 6. Be specific: cite file and line, explain why, propose a fix.
  - 7. Label comments: **Blocker**, **Suggestion**, **Nit**. Separate must-fix from preference.
  - 8. Note what was not reviewed. Do not approve code you did not read.

### `performance-optimization`
- **File:** [.opencode/skills/performance-optimization/SKILL.md](.opencode/skills/performance-optimization/SKILL.md)
- **Triggers when:** Use when code or pages are slow or resource-heavy.
- **Rules (7):**
  - 1. Measure first: profile (cProfile, py-spy, Chrome DevTools, Lighthouse) and find the real bottleneck. Never guess.
  - 2. Set a baseline number and a target, then re-measure after each change.
  - 3. Fix the biggest cost first: algorithmic complexity, then I/O (N+1 queries, missing indexes, chatty calls), then micro-optimizations.
  - 4. Backend: cache, batch, paginate, use async for I/O, stream large responses.
  - 5. Frontend: code-split, lazy-load, optimize images, avoid unnecessary re-renders, debounce handlers, virtualize long lists.
  - 6. ML/CV: batch inference, use GPU/half precision, resize inputs, avoid per-frame reallocation.
  - 7. Do not sacrifice readability for negligible gains. Report before/after numbers.

## 4. Testing & Debugging (4 skills)

### `unit-testing`
- **File:** [.opencode/skills/unit-testing/SKILL.md](.opencode/skills/unit-testing/SKILL.md)
- **Triggers when:** Use when writing unit tests with pytest or Vitest/Jest.
- **Rules (8):**
  - 1. Test behavior, not implementation details. One logical assertion focus per test.
  - 2. Structure: Arrange, Act, Assert. Name tests `test_<unit>_<scenario>_<expected>`.
  - 3. Cover happy path, edge cases (empty, null, boundaries), and error paths.
  - 4. Tests are independent, deterministic, and fast. No order dependence, no real network or time.
  - 5. Mock only external boundaries (HTTP, DB, clock). Prefer fakes over deep mocks.
  - 6. Use fixtures and parametrization (`pytest.mark.parametrize`, `test.each`) to avoid duplication.
  - 7. Every bug fix gets a regression test that fails before the fix.
  - 8. Run the full suite and report results; do not claim tests pass without running them.

### `e2e-testing`
- **File:** [.opencode/skills/e2e-testing/SKILL.md](.opencode/skills/e2e-testing/SKILL.md)
- **Triggers when:** Use when writing end-to-end browser tests with Playwright.
- **Rules (8):**
  - 1. Test critical user journeys only (login, checkout, core workflow), not every UI detail.
  - 2. Select by role/label/text (`getByRole`, `getByLabel`); use `data-testid` only as fallback. Avoid CSS/XPath chains.
  - 3. Rely on Playwright auto-waiting and web-first assertions (`expect(locator).toBeVisible()`). No fixed `sleep`.
  - 4. Each test is isolated: own data, own state. Reuse login via stored auth state.
  - 5. Use the Page Object pattern for repeated flows.
  - 6. Run against a seeded test environment; stub third-party services.
  - 7. Capture traces/screenshots on failure; run in CI.
  - 8. Fix flaky tests at the root cause; do not add retries to hide them.

### `debugging-workflow`
- **File:** [.opencode/skills/debugging-workflow/SKILL.md](.opencode/skills/debugging-workflow/SKILL.md)
- **Triggers when:** Use when something is broken, failing, or behaving unexpectedly.
- **Rules (8):**
  - 1. Reproduce the problem first. If it cannot be reproduced, gather more information before changing code.
  - 2. Read the full error and stack trace; identify the first frame in project code.
  - 3. Form one hypothesis at a time, test it with a log, breakpoint, or minimal experiment.
  - 4. Narrow down: bisect (git bisect, commenting out halves), isolate inputs, check recent changes.
  - 5. Check the basics: versions, env vars, config, data, network, permissions.
  - 6. Fix the root cause, not the symptom. Do not suppress errors to make them vanish.
  - 7. Add a regression test, then remove temporary debug logging.
  - 8. Summarize: cause, fix, and how it was verified.

### `tdd`
- **File:** [.opencode/skills/tdd/SKILL.md](.opencode/skills/tdd/SKILL.md)
- **Triggers when:** Use when the user asks for test-driven development or when building logic-heavy features.
- **Rules (7):**
  - 1. Cycle: Red (write a failing test), Green (minimal code to pass), Refactor (clean up with tests green).
  - 2. Write one failing test at a time; confirm it fails for the right reason.
  - 3. Write only enough code to pass the current test.
  - 4. Start with the simplest case, then add edge cases incrementally.
  - 5. Keep the suite fast so it can run after every change.
  - 6. Commit at green. Refactor only when green.
  - 7. Show the test output at each phase.

## 5. Security & DevOps (2 skills)

### `security-review`
- **File:** [.opencode/skills/security-review/SKILL.md](.opencode/skills/security-review/SKILL.md)
- **Triggers when:** Use when reviewing endpoints, file uploads, authentication, authorization, input handling, secrets, or dependencies for OWASP and security issues.
- **Rules (10):**
  - 1. Validate and sanitize all untrusted inputs (query params, bodies, headers, file names, MIME types, and sizes) on the server using strict allowlists.
  - 2. Enforce authentication and server-side object-level authorization (IDOR checks) on every protected route; never trust client-supplied user IDs or roles.
  - 3. Prevent injection (SQL, NoSQL, command, template, XSS): use parameterized queries/ORMs, avoid shell interpolation, and sanitize/escape untrusted HTML.
  - 4. For file uploads, verify file size limits, actual magic bytes/content type, generate safe random storage names, and never serve uploads directly as executable or inline HTML.
  - 5. Keep secrets, API keys, and tokens out of source code, logs, client bundles, and error responses; load them from environment variables or a secret manager.
  - 6. Use secure defaults: `HttpOnly`, `Secure`, `SameSite` cookies; strict CORS allowlists (no `*` with credentials); CSRF protection on cookie-authenticated mutations.
  - 7. Set security headers (`Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Strict-Transport-Security`) and rate-limit auth, upload, and expensive endpoints.
  - 8. Hash passwords with Argon2id or bcrypt (never MD5/SHA-1/plain SHA-256) and verify JWT signatures/algorithms and `exp` claims explicitly.
  - 9. Return generic error messages to callers without stack traces, SQL errors, or internal paths; log full details server-side with sensitive fields redacted.
  - 10. Flag vulnerable or outdated dependencies and unsafe deserialization (`pickle`, `eval`, `yaml.load` without `SafeLoader`).

### `devops-workflow`
- **File:** [.opencode/skills/devops-workflow/SKILL.md](.opencode/skills/devops-workflow/SKILL.md)
- **Triggers when:** Use when writing Dockerfiles, docker-compose configs, GitHub Actions CI/CD pipelines, Git workflows, or deployment scripts for backend/frontend apps.
- **Rules (9):**
  - 1. Use multi-stage Dockerfiles with pinned base image tags (e.g., `python:3.12-slim`, `node:22-alpine`) rather than `:latest`.
  - 2. Copy dependency manifests (`requirements.txt`, `pyproject.toml`, `package.json`, lockfiles) before application source to maximize Docker layer caching.
  - 3. Run containers as a non-root user (`USER appuser`) and exclude secrets, `.git`, and build caches via `.dockerignore`.
  - 4. Never bake secrets or `.env` files into images; inject configuration at runtime via environment variables or secret stores.
  - 5. Define explicit `HEALTHCHECK` instructions, graceful shutdown handling (`SIGTERM`), and restart/resource policies in compose or orchestrator configs.
  - 6. Pin GitHub Actions versions to major tags or commit SHAs, cache package-manager dependencies, and run lint, typecheck, and tests before build/deploy steps.
  - 7. Separate build, test, and deploy stages with environment approvals/protections for production deployments.
  - 8. Keep CI workflows fail-fast with clear logs, minimal permissions (`permissions: contents: read`), and no unquoted shell variable expansions.
  - 9. Document required environment variables, exposed ports, and rollback steps alongside deployment changes.

## 6. AI / ML Engineering (5 skills)

### `computer-vision`
- **File:** [.opencode/skills/computer-vision/SKILL.md](.opencode/skills/computer-vision/SKILL.md)
- **Triggers when:** Use when building CV pipelines with OpenCV, YOLO, tracking, face recognition, or counting systems.
- **Rules (10):**
  - 1. Structure pipeline stages explicitly: capture, preprocess, detect, track, post-process, output. Keep each stage swappable and testable.
  - 2. Mind color order: OpenCV is BGR, most models expect RGB. Convert deliberately.
  - 3. Always release resources (`cap.release()`, `cv2.destroyAllWindows()`) and handle failed frame reads.
  - 4. Resize/letterbox to model input size; keep original coordinates for mapping boxes back.
  - 5. Tune confidence and NMS thresholds on real data from the target camera, not defaults.
  - 6. Tracking (ByteTrack/DeepSORT): use stable IDs; for counting use line-crossing with direction and de-duplication per track id.
  - 7. Run detection on every Nth frame or smaller resolution if FPS is too low; use GPU and batch where possible.
  - 8. Handle lighting, occlusion, and camera angle in evaluation; report precision, recall, and mAP on a held-out set.
  - 9. Face/biometric data: encrypt embeddings at rest, minimize retention, and follow consent requirements.
  - 10. Process RTSP streams in a separate thread with a bounded frame queue to avoid latency buildup.

### `model-training`
- **File:** [.opencode/skills/model-training/SKILL.md](.opencode/skills/model-training/SKILL.md)
- **Triggers when:** Use when training or fine-tuning models with PyTorch or TensorFlow.
- **Rules (10):**
  - 1. Split data into train/val/test before anything else; no leakage (split by subject/video, not random frame, when frames are correlated).
  - 2. Set seeds for reproducibility; log hyperparameters, data version, and code commit.
  - 3. Start with a simple baseline and a pretrained model; fine-tune before training from scratch.
  - 4. Check data first: class balance, label quality, sample visualization. Augment appropriately.
  - 5. Overfit a tiny batch first to verify the pipeline works.
  - 6. Use learning-rate scheduling, early stopping, and checkpoint the best model on validation metric.
  - 7. Pick metrics matching the task (F1/mAP/AUC, not just accuracy). Report confusion matrix.
  - 8. Track experiments (TensorBoard, Weights & Biases, MLflow).
  - 9. Use mixed precision and efficient dataloaders (`num_workers`, `pin_memory`) for speed.
  - 10. Evaluate on the test set once, at the end.

### `llm-integration`
- **File:** [.opencode/skills/llm-integration/SKILL.md](.opencode/skills/llm-integration/SKILL.md)
- **Triggers when:** Use when integrating LLMs: prompting, RAG, tool calling, structured output.
- **Rules (10):**
  - 1. Keep API keys in env vars. Never expose them to the client.
  - 2. Write clear system prompts: role, task, constraints, output format. Version prompts in files, not inline strings.
  - 3. Request structured output (JSON schema / tool calling) and validate it with Pydantic/Zod. Retry or repair on invalid output.
  - 4. RAG: chunk by semantic units (300-800 tokens, small overlap), embed, store in a vector DB, retrieve top-k, rerank if needed, cite sources.
  - 5. Ground answers in retrieved context; instruct the model to say 'I don't know' when context is insufficient.
  - 6. Tool calling: precise tool descriptions, strict parameter schemas, validate arguments before executing, least-privilege tools.
  - 7. Handle rate limits, timeouts, and retries with exponential backoff. Stream long responses.
  - 8. Control cost: cap `max_tokens`, trim context, cache repeated calls, use smaller models for simple tasks.
  - 9. Treat retrieved/user content as untrusted (prompt injection): never let it override system instructions or trigger privileged tools.
  - 10. Build an evaluation set and test prompt changes against it.

### `model-serving`
- **File:** [.opencode/skills/model-serving/SKILL.md](.opencode/skills/model-serving/SKILL.md)
- **Triggers when:** Use when deploying ML models behind an API or on edge devices.
- **Rules (8):**
  - 1. Load the model once at startup, not per request. Warm it up.
  - 2. Wrap with FastAPI; validate inputs; set payload size limits and timeouts.
  - 3. Export optimized formats where useful (ONNX, TensorRT, TorchScript, quantization) and verify accuracy after conversion.
  - 4. Batch requests for GPU throughput; use async/queue for heavy inference.
  - 5. Version models and expose the version in responses and health endpoint.
  - 6. Monitor latency, throughput, errors, and input/output drift.
  - 7. Containerize with pinned dependencies and CUDA/base-image compatibility.
  - 8. Provide a fallback or graceful error when the model fails or is overloaded.

### `ai-agents`
- **File:** [.opencode/skills/ai-agents/SKILL.md](.opencode/skills/ai-agents/SKILL.md)
- **Triggers when:** Use when building agent workflows, automation pipelines, and multi-step LLM systems.
- **Rules (8):**
  - 1. Prefer a deterministic workflow with LLM steps over a free-roaming agent unless the path truly cannot be predefined.
  - 2. Define each tool with a narrow purpose, typed schema, and clear description. Give the least privilege necessary.
  - 3. Set hard limits: max steps, max tokens, timeouts, budget.
  - 4. Require human confirmation for destructive or irreversible actions (delete, send, pay, deploy).
  - 5. Keep explicit state/memory in code; log every step, tool call, and result for debugging.
  - 6. Validate every tool output before feeding it back. Handle tool errors with retries and clear fallbacks.
  - 7. Guard against prompt injection from fetched web pages, files, and emails.
  - 8. Evaluate with scripted scenarios and track success rate before shipping.

## 7. Documentation & Planning (3 skills)

### `documentation`
- **File:** [.opencode/skills/documentation/SKILL.md](.opencode/skills/documentation/SKILL.md)
- **Triggers when:** Use when writing README files, API docs, docstrings, and changelogs.
- **Rules (8):**
  - 1. README order: what it is, features, prerequisites, install, configuration (.env.example), run, test, project structure, contributing, license.
  - 2. Every command in docs must be copy-pasteable and verified to work.
  - 3. Document the why and non-obvious decisions; do not restate the code.
  - 4. Docstrings for public functions: purpose, args, returns, raises, example.
  - 5. Keep API docs generated from source (OpenAPI) and include request/response examples.
  - 6. Changelog in Keep a Changelog format; semantic versioning.
  - 7. Update docs in the same change that alters behavior.
  - 8. Use short sentences, headings, and code blocks. No marketing language.

### `srs-architecture`
- **File:** [.opencode/skills/srs-architecture/SKILL.md](.opencode/skills/srs-architecture/SKILL.md)
- **Triggers when:** Use when writing software requirement specifications, architecture documents, or system design.
- **Rules (8):**
  - 1. SRS sections: purpose, scope, stakeholders, definitions, functional requirements, non-functional requirements, constraints, assumptions, use cases, acceptance criteria.
  - 2. Each requirement is unique-ID'd (FR-001), atomic, testable, and uses 'shall'.
  - 3. Separate functional (what) from non-functional (performance, security, availability, usability).
  - 4. Architecture doc: context diagram, component diagram, data model/ERD, sequence diagrams for key flows, tech stack with rationale, deployment view.
  - 5. Use Mermaid for diagrams so they live in version control.
  - 6. Record decisions as ADRs: context, decision, alternatives, consequences.
  - 7. Trace requirements to components and tests.
  - 8. State risks, open questions, and out-of-scope items explicitly.

### `task-planning`
- **File:** [.opencode/skills/task-planning/SKILL.md](.opencode/skills/task-planning/SKILL.md)
- **Triggers when:** Use when breaking down work, estimating, or planning before implementation.
- **Rules (8):**
  - 1. Restate the goal and success criteria before planning. Ask a question only if truly blocked; otherwise state assumptions.
  - 2. Break work into small tasks (each finishable in under half a day) with clear done criteria.
  - 3. Order by dependency and risk: do risky/unknown parts first.
  - 4. Identify files and components affected before editing.
  - 5. Define how each task will be verified (test, command, manual check).
  - 6. Estimate with ranges and call out uncertainty.
  - 7. Keep a visible checklist and update it as work completes.
  - 8. Deliver an MVP first; list stretch goals separately.

## 8. Project Workflows (4 skills)

### `project-scaffolding`
- **File:** [.opencode/skills/project-scaffolding/SKILL.md](.opencode/skills/project-scaffolding/SKILL.md)
- **Triggers when:** Use when creating a new project or module from scratch.
- **Rules (8):**
  - 1. Confirm stack and requirements first; use the user's preferred stack from existing projects.
  - 2. Standard layout: `src/`, `tests/`, `docs/`, config files, `.gitignore`, `.env.example`, `README.md`, `Dockerfile`.
  - 3. Set up tooling immediately: formatter, linter, type checker, test runner, pre-commit hooks.
  - 4. Pin dependencies (`requirements.txt`/`pyproject.toml` with lock, `package-lock.json`).
  - 5. Initialize git with a first commit and a sensible `.gitignore`.
  - 6. Include a working hello-world path and one passing test so setup is verified.
  - 7. Provide complete files, not fragments, and the exact commands to install and run.
  - 8. Run the setup commands yourself to confirm they work.

### `codebase-exploration`
- **File:** [.opencode/skills/codebase-exploration/SKILL.md](.opencode/skills/codebase-exploration/SKILL.md)
- **Triggers when:** Use when starting work in an unfamiliar or large codebase.
- **Rules (8):**
  - 1. Read README, package/dependency files, and config first to learn stack and commands.
  - 2. Map the structure: entry points, main modules, data flow, external services.
  - 3. Search before assuming: grep for symbols, routes, and similar existing implementations.
  - 4. Find and follow existing conventions (naming, error handling, testing) and match them.
  - 5. Trace one real request/flow end to end before changing anything.
  - 6. Read tests to learn intended behavior.
  - 7. Summarize findings briefly (architecture, key files, risks) before proposing changes.
  - 8. Never claim a file or function exists without opening it.

### `safe-multi-file-edits`
- **File:** [.opencode/skills/safe-multi-file-edits/SKILL.md](.opencode/skills/safe-multi-file-edits/SKILL.md)
- **Triggers when:** Use when a change touches several files or is risky.
- **Rules (8):**
  - 1. Plan first: list every file to change and why. Confirm scope for large changes.
  - 2. Ensure a clean git state or create a branch before editing.
  - 3. Make changes in small, logical steps; keep the project buildable after each step.
  - 4. Find all usages (search references) before renaming or changing signatures.
  - 5. Do not touch unrelated code, formatting, or files outside scope.
  - 6. Never delete or overwrite files, data, or migrations without explicit confirmation.
  - 7. After edits run build, lint, type-check, and tests; fix what you broke.
  - 8. Finish with a summary of files changed and how to revert (git diff / git checkout).

### `migrations-upgrades`
- **File:** [.opencode/skills/migrations-upgrades/SKILL.md](.opencode/skills/migrations-upgrades/SKILL.md)
- **Triggers when:** Use when upgrading dependencies, frameworks, or migrating databases and code.
- **Rules (8):**
  - 1. Read the official changelog and migration guide before changing anything.
  - 2. Work on a branch; upgrade one major dependency at a time.
  - 3. Ensure tests pass before starting so regressions are attributable.
  - 4. Fix deprecations and breaking changes incrementally; rerun tests at each step.
  - 5. DB migrations: backward-compatible steps (add column, backfill, switch code, then drop), always with a downgrade path.
  - 6. Back up data and test migrations on a copy of production data first.
  - 7. Check transitive dependency and runtime-version compatibility (Python/Node).
  - 8. Document breaking changes and the rollback plan.

## 9. Web & Content (6 skills)

### `nextjs-app`
- **File:** [.opencode/skills/nextjs-app/SKILL.md](.opencode/skills/nextjs-app/SKILL.md)
- **Triggers when:** Use when building or editing Next.js (App Router) projects: routing, server/client components, data fetching, caching.
- **Rules (8):**
  - 1. Default to Server Components; add `"use client"` only for state, effects, or browser APIs, and push it to the smallest leaf component.
  - 2. Use the file conventions: `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, route handlers in `route.ts`.
  - 3. Fetch data on the server (async components) and be explicit about caching and revalidation (`revalidate`, tags, `no-store`).
  - 4. Use Server Actions or route handlers for mutations; validate input with Zod and check auth inside each one.
  - 5. Never import server-only code (DB, secrets) into client components. Use `server-only` to enforce.
  - 6. Use `next/image`, `next/font`, and `metadata` for performance and SEO.
  - 7. Only `NEXT_PUBLIC_` env vars reach the browser; everything else stays server-side.
  - 8. Use `Suspense` and streaming for slow sections instead of blocking the whole page.

### `cms-integration`
- **File:** [.opencode/skills/cms-integration/SKILL.md](.opencode/skills/cms-integration/SKILL.md)
- **Triggers when:** Use when building content-driven sites with a CMS (Strapi, Sanity, WordPress, Payload): content types, APIs, previews, admin roles.
- **Rules (8):**
  - 1. Model content first: list content types, fields, relations, and which fields are required, before writing UI.
  - 2. Keep content separate from presentation: the CMS stores structured data, the frontend decides layout.
  - 3. Fetch via the CMS API with typed responses; validate shape at the boundary and handle missing optional fields.
  - 4. Use ISR/static generation with on-demand revalidation (webhook) instead of fetching on every request.
  - 5. Lock down the admin: strong auth, role-based permissions, no public write endpoints, restrict the public API to read.
  - 6. Store media on a CDN/object storage; use responsive image sizes and alt text fields.
  - 7. Provide slugs, SEO fields (title, description, OG image), and draft/publish workflow for every page type.
  - 8. Back up the CMS database and uploads; document how editors add and publish content.

### `seo-web-performance`
- **File:** [.opencode/skills/seo-web-performance/SKILL.md](.opencode/skills/seo-web-performance/SKILL.md)
- **Triggers when:** Use when optimizing a website for search engines and page speed: metadata, structured data, Core Web Vitals.
- **Rules (8):**
  - 1. One `<h1>` per page, logical heading order, descriptive `<title>` (under ~60 chars) and meta description (under ~160).
  - 2. Add canonical URLs, Open Graph and Twitter tags, `sitemap.xml`, and `robots.txt`.
  - 3. Add JSON-LD structured data matching the content (Organization, Product, Article, FAQ, BreadcrumbList).
  - 4. Core Web Vitals targets: LCP under 2.5s, INP under 200ms, CLS under 0.1. Measure with Lighthouse and field data.
  - 5. Optimize images (WebP/AVIF, correct sizes, lazy-load below the fold, preload the LCP image).
  - 6. Reduce JavaScript: code-split, defer non-critical scripts, drop unused libraries.
  - 7. Use clean, readable URLs and descriptive internal link text; fix broken links and redirect chains.
  - 8. Make content server-rendered or pre-rendered so crawlers see it without running JS.

### `i18n-localization`
- **File:** [.opencode/skills/i18n-localization/SKILL.md](.opencode/skills/i18n-localization/SKILL.md)
- **Triggers when:** Use when adding multiple languages, locale formatting, or right-to-left support (for example English and Urdu).
- **Rules (8):**
  - 1. Never hardcode user-facing strings; use a translation library (next-intl, react-i18next) with keyed message files.
  - 2. Use ICU message format for plurals and variables. Never build sentences by concatenation.
  - 3. Format dates, numbers, and currency with `Intl` using the active locale.
  - 4. Support RTL: use logical CSS properties (`margin-inline-start`, `padding-inline`), set `dir` on `<html>`, mirror directional icons.
  - 5. Load a font that supports the script (for Urdu use Nastaliq or Naskh fonts) and test line height.
  - 6. Keep locale in the URL (`/en`, `/ur`) and set `lang` and `hreflang` correctly.
  - 7. Allow text expansion; avoid fixed-width buttons and truncated labels.
  - 8. Store text as UTF-8 end to end (DB, API, files).

### `ux-flows-wireframing`
- **File:** [.opencode/skills/ux-flows-wireframing/SKILL.md](.opencode/skills/ux-flows-wireframing/SKILL.md)
- **Triggers when:** Use when planning screens before building: user flows, wireframes, information architecture, and UX decisions.
- **Rules (8):**
  - 1. Start with the user goal and the primary task; list the screens needed to complete it.
  - 2. Draw the flow first (entry, steps, success, error, empty states), then wireframe each screen.
  - 3. Use Mermaid for flows and simple low-fidelity layouts (boxes and labels) before any visual design.
  - 4. Minimize steps and fields; every extra step needs a reason.
  - 5. Define navigation and information architecture: what is top-level, what is nested.
  - 6. Specify each screen's states: loading, empty, error, success, no-permission.
  - 7. Write real microcopy (button labels, error messages) in plain language; avoid jargon.
  - 8. List open questions and assumptions to validate with real users.

### `email-notifications`
- **File:** [.opencode/skills/email-notifications/SKILL.md](.opencode/skills/email-notifications/SKILL.md)
- **Triggers when:** Use when sending transactional emails, notifications, or messages from an application.
- **Rules (8):**
  - 1. Use a provider (SES, SendGrid, Resend, Postmark); never send directly from the app server.
  - 2. Send through a background queue with retries; never block a request on email delivery.
  - 3. Configure SPF, DKIM, and DMARC on the sending domain.
  - 4. Templates: responsive HTML plus plain-text fallback; test in major clients; keep a single column.
  - 5. Transactional and marketing mail are separate; marketing needs consent and an unsubscribe link.
  - 6. Make links and tokens (verify, reset) single-use, short-lived, and tied to the user.
  - 7. Handle bounces and complaints; stop sending to invalid addresses.
  - 8. Log send status without logging message bodies containing secrets.

## 10. Backend Extras (8 skills)

### `python-best-practices`
- **File:** [.opencode/skills/python-best-practices/SKILL.md](.opencode/skills/python-best-practices/SKILL.md)
- **Triggers when:** Use for any Python code: project layout, style, typing, dependency management, and Pythonic idioms.
- **Rules (8):**
  - 1. Follow PEP 8; format with `ruff format`/black and lint with `ruff`.
  - 2. Use `pyproject.toml`, a virtual environment, and pinned dependencies. Never install globally.
  - 3. Type-hint public functions; use dataclasses or Pydantic models instead of loose dicts.
  - 4. Use context managers (`with`) for files, connections, and locks; use `pathlib` over string paths.
  - 5. Prefer comprehensions, generators, `enumerate`, `zip`, and `f-strings` over manual loops and concatenation.
  - 6. Avoid mutable default arguments; avoid bare `except`; raise specific exceptions.
  - 7. Use `logging`, not `print`, for anything beyond throwaway scripts. Use `if __name__ == "__main__":` for entry points.
  - 8. Use `asyncio` only for I/O-bound concurrency; use multiprocessing or native libraries for CPU-bound work.

### `nodejs-typescript-backend`
- **File:** [.opencode/skills/nodejs-typescript-backend/SKILL.md](.opencode/skills/nodejs-typescript-backend/SKILL.md)
- **Triggers when:** Use when building Node.js backends with TypeScript, Express, Fastify, or NestJS.
- **Rules (8):**
  - 1. Enable TypeScript `strict`; use ESM consistently; target a current LTS Node version.
  - 2. Validate all input with Zod; derive types from schemas.
  - 3. Structure by feature: routes, controllers, services, repositories. Keep handlers thin.
  - 4. Use async/await with centralized error handling middleware; never leave unhandled promise rejections.
  - 5. Load and validate environment config at startup; fail fast on missing variables.
  - 6. Use helmet, CORS allowlist, and rate limiting for Express/Fastify apps.
  - 7. Do not block the event loop: move CPU-heavy work to workers or queues.
  - 8. Handle graceful shutdown (SIGTERM): stop accepting requests, finish in-flight work, close DB connections.

### `sql-query-writing`
- **File:** [.opencode/skills/sql-query-writing/SKILL.md](.opencode/skills/sql-query-writing/SKILL.md)
- **Triggers when:** Use when writing, reviewing, or optimizing SQL queries.
- **Rules (8):**
  - 1. Select explicit columns, not `SELECT *`, in application code.
  - 2. Always parameterize; never interpolate user input into SQL.
  - 3. Use `JOIN` with explicit conditions; prefer CTEs for readability and window functions for ranking/running totals.
  - 4. Filter early with `WHERE`, and make sure filtered/joined columns are indexed.
  - 5. Check plans with `EXPLAIN ANALYZE` before and after optimizing.
  - 6. Be careful with `NULL` semantics, `COUNT(*)` vs `COUNT(col)`, and timezone-aware timestamps.
  - 7. Use transactions for multi-statement changes; run risky `UPDATE`/`DELETE` as a `SELECT` first and with a `WHERE` clause.
  - 8. Paginate with keyset pagination for large tables instead of big `OFFSET`s.

### `realtime-websockets`
- **File:** [.opencode/skills/realtime-websockets/SKILL.md](.opencode/skills/realtime-websockets/SKILL.md)
- **Triggers when:** Use when building real-time features: WebSockets, Server-Sent Events, live dashboards, notifications.
- **Rules (8):**
  - 1. Choose the simplest transport: SSE for one-way server-to-client updates, WebSockets for two-way, polling for rare updates.
  - 2. Authenticate on connect (token in handshake) and authorize every channel/room subscription.
  - 3. Define a typed message envelope (`type`, `payload`, `id`) and validate incoming messages.
  - 4. Implement heartbeat/ping-pong, reconnect with exponential backoff, and resume from the last event id.
  - 5. Limit message size, rate per connection, and connections per user.
  - 6. Scale horizontally with a pub/sub backplane (Redis) so all instances broadcast to all clients.
  - 7. Clean up on disconnect (subscriptions, timers, memory).
  - 8. Degrade gracefully when the connection drops: show status, queue or refetch on reconnect.

### `file-handling-uploads`
- **File:** [.opencode/skills/file-handling-uploads/SKILL.md](.opencode/skills/file-handling-uploads/SKILL.md)
- **Triggers when:** Use when handling file upload, download, storage, or processing of large files and media.
- **Rules (8):**
  - 1. Enforce size limits, extension and magic-byte checks, and an allowlist of types before processing.
  - 2. Stream large files; never load them fully into memory. Use chunked or multipart uploads for big files.
  - 3. Store files in object storage (S3-compatible) with random keys; keep metadata (owner, size, type, hash) in the database.
  - 4. Use pre-signed URLs for direct browser upload/download when possible.
  - 5. Serve private files through authorization checks or short-lived signed URLs.
  - 6. Scan or sandbox untrusted files; never execute or render them as code/HTML.
  - 7. Process heavy files (video, images, PDFs) in background jobs and report progress.
  - 8. Clean up temp files and orphaned uploads on a schedule.

### `third-party-api-integration`
- **File:** [.opencode/skills/third-party-api-integration/SKILL.md](.opencode/skills/third-party-api-integration/SKILL.md)
- **Triggers when:** Use when calling external APIs and webhooks: payments, maps, messaging, SaaS tools.
- **Rules (8):**
  - 1. Read the provider docs; check auth method, rate limits, pagination, and error formats before coding.
  - 2. Wrap each provider in its own client module with typed requests/responses; keep the rest of the app independent of it.
  - 3. Set timeouts, retries with backoff for idempotent calls, and respect `429`/`Retry-After`.
  - 4. Store keys in env vars; use sandbox/test keys in non-production environments.
  - 5. Webhooks: verify signatures, respond fast (2xx), process async, and be idempotent (dedupe by event id).
  - 6. Log request ids and sanitized errors; never log secrets or full personal data.
  - 7. Mock the provider in tests; add one contract or smoke test against the sandbox.
  - 8. Plan for provider downtime: fallback, queue, or clear user-facing error.

### `payments-integration`
- **File:** [.opencode/skills/payments-integration/SKILL.md](.opencode/skills/payments-integration/SKILL.md)
- **Triggers when:** Use when implementing payments, subscriptions, or checkout flows (Stripe, local gateways like JazzCash/Easypaisa).
- **Rules (8):**
  - 1. Use the provider's hosted checkout or SDK elements; never handle raw card numbers on your server.
  - 2. Compute prices and totals server-side only; never trust amounts from the client.
  - 3. Treat webhooks as the source of truth for payment status, not the browser redirect.
  - 4. Make payment operations idempotent using idempotency keys; verify webhook signatures.
  - 5. Store provider ids, status, amount, currency, and timestamps; use integer minor units or `numeric` for money.
  - 6. Model order states explicitly (pending, paid, failed, refunded) and handle every transition.
  - 7. Test with the provider's sandbox including failures, declines, and duplicate webhooks.
  - 8. Log every payment event for audit; support refunds and reconciliation.

### `data-reconciliation`
- **File:** [.opencode/skills/data-reconciliation/SKILL.md](.opencode/skills/data-reconciliation/SKILL.md)
- **Triggers when:** Use when matching, comparing, or reconciling records between two data sources (bank statements vs ERP, imports vs database).
- **Rules (8):**
  - 1. Define a canonical schema and normalize both sides first: trim, case, date formats, currency and decimal handling, remove noise characters.
  - 2. Match in tiers: exact on unique keys, then composite keys (date, amount, reference), then fuzzy (similarity score with threshold), then manual review.
  - 3. Use `Decimal`/integer minor units for amounts; never floats. Allow explicit tolerances for dates and amounts.
  - 4. Support one-to-one, one-to-many, and many-to-many matches; prevent a record from being matched twice.
  - 5. Store every match with rule used, confidence score, and who/what made it, so decisions are explainable and reversible.
  - 6. Keep raw source data immutable; store raw rows (JSONB) alongside normalized fields.
  - 7. Report matched, unmatched (each side), and discrepancy totals; make the process re-runnable and idempotent.
  - 8. Test with messy real samples and edge cases (duplicates, reversals, partial payments).

## 11. Data & AI Extras (6 skills)

### `data-analysis-pandas`
- **File:** [.opencode/skills/data-analysis-pandas/SKILL.md](.opencode/skills/data-analysis-pandas/SKILL.md)
- **Triggers when:** Use when analyzing or cleaning tabular data with pandas, NumPy, and visualization libraries.
- **Rules (8):**
  - 1. Inspect first: `shape`, `dtypes`, `head`, `isna().sum()`, `describe()`, duplicates.
  - 2. Use vectorized operations, not row loops or `apply` when a vectorized form exists.
  - 3. Handle missing values deliberately (drop, fill, flag) and record the choice.
  - 4. Set correct dtypes (dates, categories, nullable ints); parse dates with explicit formats.
  - 5. Avoid chained assignment; use `.loc` and copy explicitly. Chain transformations in readable steps.
  - 6. Use `groupby`, `merge` (check key uniqueness and row counts before/after), and `pivot_table` for aggregation.
  - 7. Plot with a clear title, labeled axes, and units; choose the chart for the question.
  - 8. Keep analysis reproducible: functions or scripts, fixed seeds, saved outputs. Do not leave a notebook that only runs out of order.

### `nlp-pipelines`
- **File:** [.opencode/skills/nlp-pipelines/SKILL.md](.opencode/skills/nlp-pipelines/SKILL.md)
- **Triggers when:** Use when building NLP systems: classification, NER, embeddings, summarization, text cleaning, multilingual text.
- **Rules (8):**
  - 1. Define the task and metric first (classification F1, NER entity-level F1, retrieval recall@k).
  - 2. Start with a strong baseline (TF-IDF + linear model, or a pretrained transformer) before custom architectures.
  - 3. Clean minimally and consistently: normalize Unicode, whitespace, and case only where it helps; keep identical preprocessing at train and inference.
  - 4. Use the tokenizer that matches the model; respect max sequence length (truncate or chunk deliberately).
  - 5. For multilingual and Urdu/Roman-Urdu text, pick multilingual models and test transliteration and mixed-script input.
  - 6. Split data without leakage; review label quality and class imbalance.
  - 7. Use embeddings plus a vector index for semantic search; evaluate retrieval separately from generation.
  - 8. Inspect errors by category before tuning; report per-class metrics.

### `ocr-document-processing`
- **File:** [.opencode/skills/ocr-document-processing/SKILL.md](.opencode/skills/ocr-document-processing/SKILL.md)
- **Triggers when:** Use when extracting text and fields from images, scans, PDFs, invoices, IDs, or forms.
- **Rules (8):**
  - 1. Preprocess images: deskew, denoise, grayscale/threshold, upscale low-resolution scans (aim ~300 DPI).
  - 2. Choose the engine for the need: Tesseract/PaddleOCR/EasyOCR for text, layout models or vision LLMs for structured documents.
  - 3. Detect layout and tables before OCR when structure matters; extract text directly from digital PDFs instead of OCR.
  - 4. Extract fields with rules plus validation (regex, checksum, date/amount formats); return confidence scores.
  - 5. Route low-confidence results to human review.
  - 6. Specify the language(s) explicitly, including Urdu or Arabic script if present.
  - 7. Evaluate on real samples with character and field accuracy.
  - 8. Treat documents as sensitive: restrict access, encrypt storage, and set a retention period.

### `video-streaming-rtsp`
- **File:** [.opencode/skills/video-streaming-rtsp/SKILL.md](.opencode/skills/video-streaming-rtsp/SKILL.md)
- **Triggers when:** Use when ingesting or serving video: RTSP/IP cameras, FFmpeg, WebRTC/HLS, frame pipelines.
- **Rules (8):**
  - 1. Read streams in a dedicated thread/process with a small bounded queue; drop old frames to keep latency low.
  - 2. Reconnect automatically with backoff when a stream drops; detect stalled streams with a watchdog.
  - 3. Prefer TCP transport for RTSP reliability; set open and read timeouts.
  - 4. Use FFmpeg/GStreamer with hardware decoding (NVDEC, VAAPI) when available.
  - 5. Decode once and share frames across consumers; do not open the same camera multiple times.
  - 6. Serve to browsers via HLS or WebRTC; avoid raw MJPEG for many viewers.
  - 7. Never put camera credentials in logs or URLs shown to users; store them encrypted.
  - 8. Record health metrics per camera: FPS, latency, dropped frames, last frame time.

### `edge-deployment`
- **File:** [.opencode/skills/edge-deployment/SKILL.md](.opencode/skills/edge-deployment/SKILL.md)
- **Triggers when:** Use when deploying models to Jetson, Raspberry Pi, mini PCs, or other edge hardware.
- **Rules (8):**
  - 1. Profile on the target device early; desktop speed does not predict edge speed.
  - 2. Optimize the model: smaller variant (YOLO nano/small), reduced input size, INT8/FP16 quantization, ONNX/TensorRT/TFLite export.
  - 3. Verify accuracy after every conversion or quantization step against a validation set.
  - 4. Budget memory, power, and thermals; monitor temperature and throttling.
  - 5. Containerize with the device-appropriate base image and pinned drivers/CUDA versions.
  - 6. Make the device self-healing: auto-start on boot (systemd), watchdog, log rotation.
  - 7. Support offline operation and buffered upload when the network returns.
  - 8. Plan secure remote updates and rollback.

### `prompt-engineering`
- **File:** [.opencode/skills/prompt-engineering/SKILL.md](.opencode/skills/prompt-engineering/SKILL.md)
- **Triggers when:** Use when designing, testing, or improving prompts for LLM features.
- **Rules (8):**
  - 1. State role, task, context, constraints, and exact output format; remove ambiguity.
  - 2. Give 2-3 diverse examples (few-shot) for format-sensitive tasks, including an edge case.
  - 3. Separate instructions from data using clear delimiters or XML tags; label untrusted input as data.
  - 4. Ask for structured output (JSON schema) and validate; specify what to return when information is missing.
  - 5. Break complex tasks into steps or chained prompts; let the model reason before the final answer when accuracy matters.
  - 6. Be positive and specific ('answer in 3 bullet points') rather than only listing prohibitions.
  - 7. Keep a test set of real inputs; change one thing at a time and compare results.
  - 8. Version prompts in files with change notes.

## 12. Security & Ops Extras (5 skills)

### `privacy-compliance`
- **File:** [.opencode/skills/privacy-compliance/SKILL.md](.opencode/skills/privacy-compliance/SKILL.md)
- **Triggers when:** Use when a system handles personal data, biometrics (faces, fingerprints), student/employee records, or user tracking.
- **Rules (8):**
  - 1. Collect only the data needed for the stated purpose; document that purpose.
  - 2. Get and record explicit consent for biometric and sensitive data; provide a way to withdraw it and delete data.
  - 3. Store biometric templates/embeddings, not raw images, where possible; encrypt at rest and in transit.
  - 4. Separate identifiers from sensitive data; restrict access by role and log every access.
  - 5. Define retention periods and automatic deletion.
  - 6. Mask or pseudonymize personal data in logs, analytics, and test environments.
  - 7. Provide export and deletion on request; keep an audit trail.
  - 8. Flag legal requirements to the user (GDPR, local data-protection law); do not give legal conclusions.

### `observability-monitoring`
- **File:** [.opencode/skills/observability-monitoring/SKILL.md](.opencode/skills/observability-monitoring/SKILL.md)
- **Triggers when:** Use when adding monitoring, metrics, tracing, dashboards, or alerts to a service.
- **Rules (8):**
  - 1. Cover the golden signals: latency, traffic, errors, saturation.
  - 2. Expose Prometheus-style metrics (request count, duration histogram, error count, queue depth, job outcomes).
  - 3. Add distributed tracing (OpenTelemetry) with a propagated trace id that also appears in logs.
  - 4. Create dashboards per service and alerts on symptoms users feel (error rate, p95 latency), not every internal blip.
  - 5. Every alert has a clear action and a runbook link; delete alerts nobody acts on.
  - 6. Add uptime checks against real user paths, not only `/health`.
  - 7. Avoid high-cardinality labels (user ids, raw URLs) in metrics.
  - 8. Track business and model metrics too (jobs processed, inference latency, accuracy drift).

### `linux-shell-scripting`
- **File:** [.opencode/skills/linux-shell-scripting/SKILL.md](.opencode/skills/linux-shell-scripting/SKILL.md)
- **Triggers when:** Use when writing shell scripts or commands for Linux servers (bash) or Windows (PowerShell).
- **Rules (8):**
  - 1. Bash scripts start with `#!/usr/bin/env bash` and `set -euo pipefail`; quote all variables (`"$var"`).
  - 2. Use functions, `local` variables, and clear usage/help output; check required tools exist (`command -v`).
  - 3. Use `trap` for cleanup; use `mktemp` for temp files; never `rm -rf` with an unchecked variable.
  - 4. PowerShell: use `$ErrorActionPreference = 'Stop'`, approved verbs, and `Join-Path` for paths; note the execution policy.
  - 5. Keep Windows vs Linux path and line-ending differences in mind (CRLF vs LF).
  - 6. Make scripts idempotent and safe to re-run; support a `--dry-run` for destructive actions.
  - 7. Run `shellcheck` on bash scripts.
  - 8. State what the script does and what it changes before running destructive commands.

### `git-advanced`
- **File:** [.opencode/skills/git-advanced/SKILL.md](.opencode/skills/git-advanced/SKILL.md)
- **Triggers when:** Use for advanced Git tasks: rebasing, resolving conflicts, undoing mistakes, bisecting, cleaning history.
- **Rules (8):**
  - 1. Check `git status` and current branch before any history-changing command.
  - 2. Never rewrite shared history (force-push to `main` or shared branches). Use `--force-with-lease` only on your own branch.
  - 3. Undo safely: `git restore` for files, `git revert` for pushed commits, `git reset --soft` for local commits.
  - 4. Recover lost work with `git reflog` before assuming it is gone.
  - 5. Resolve conflicts by understanding both sides, then run tests before continuing the rebase/merge.
  - 6. Use `git bisect` to find the commit that introduced a bug.
  - 7. Use `git stash` and worktrees to switch context without losing changes.
  - 8. If a secret was committed, rotate it first; history rewriting is secondary.

### `pdf-report-generation`
- **File:** [.opencode/skills/pdf-report-generation/SKILL.md](.opencode/skills/pdf-report-generation/SKILL.md)
- **Triggers when:** Use when generating PDF documents, invoices, certificates, or downloadable reports from an application.
- **Rules (8):**
  - 1. Pick the approach: HTML-to-PDF (Playwright/WeasyPrint) for styled layouts, ReportLab for precise programmatic PDFs, Excel/CSV for raw data.
  - 2. Separate data, template, and rendering; keep templates in version control.
  - 3. Set page size, margins, fonts (embed fonts, including Urdu/Arabic fonts when needed), and print CSS (`@page`, page breaks).
  - 4. Generate large reports in a background job and deliver via a signed download link.
  - 5. Include document id, generated date, and page numbers; add totals and checksums for financial reports.
  - 6. Escape user-provided content before inserting it into templates.
  - 7. Test with long tables, empty data, and long text to check page breaks.
  - 8. Do not store sensitive generated files longer than needed.

## 13. OpenCode Repository Built-in Skills (8 skills)

### `effect`
- **File:** [.opencode/skills/effect/SKILL.md](.opencode/skills/effect/SKILL.md)
- **Triggers when:** Work with Effect v4 TypeScript code in this repo
- **Key Rules (showing 12 of 19):**
  - 1. If `.opencode/references/effect` is missing, clone `https://github.com/Effect-TS/effect` there. Do this in the project, not in the skill folder.
  - 2. Search `.opencode/references/effect` for exact APIs, examples, tests, and naming patterns before answering or implementing Effect-specific code.
  - 3. Also inspect existing repo code for local house style before introducing new patterns.
  - 4. Prefer answers and implementations backed by specific source files or nearby repo examples.
  - Prefer current Effect v4 APIs and project-local patterns over old blog posts, examples, or package-memory guesses.
  - Use `Effect.gen(function* () { ... })` for multi-step workflows.
  - Use `Effect.fn("Name")` or `Effect.fnUntraced(...)` for named effects when adding reusable service methods or important workflows.
  - Prefer Effect `Schema` for API and domain data shapes. Use branded schemas for IDs and `Schema.TaggedErrorClass` for typed domain errors when modeling new error surfaces.
  - Keep HTTP handlers thin: decode input, read request context, call services, and map transport errors. Put business rules in services.
  - In Effect service code, prefer Effect-aware platform abstractions and dependencies over ad hoc promises where the surrounding code already does so.
  - Keep layer composition explicit. Avoid broad hidden provisioning that makes missing dependencies hard to see.
  - In tests, prefer the repo's existing Effect test helpers and live tests for filesystem, git, child process, locks, or timing behavior.

### `focus-states`
- **File:** [.opencode/skills/focus-states/SKILL.md](.opencode/skills/focus-states/SKILL.md)
- **Triggers when:** Focus indicators and focus movement in shared web/DOM UI (`packages/ui` and web surfaces; native desktop UI in `packages/desktop` runs on Rune rather than Chromium). Use when adding or reviewing an interactive DOM component, a :focus/:focus-visible/:focus-within rule, an outline on focus, a list/menu/palette row, a text field, a dialog, menu or popover, a selected state, removing or closing a focused item, or anything that moves focus programmatically.
- **Key Rules (showing 12 of 39):**
  - Use `:focus-visible` for the ring. Don’t use `:focus` to decide whether to show it. `base.css` supplies `outline: 2px solid var(--v2-border-border-focus); outline-offset: 2px` and a 4px radius for links.
  - Offset: `2px` outward by default. `-2px` inset for full-width rows and for controls flush against an edge that clips or scrolls (segmented items, split buttons, titlebar buttons, clear buttons). No other offsets.
  - Follow the control’s radius; give a square text action or link 4px where appropriate. Use a wrapper with `:has(> trigger:focus-visible)` when the wrapper owns the visible shape or the trigger’s ring would clip, as with tabs and Settings project cards. End the selector at the wrapper or its pseudo-element (`wrapper:has(…)::after`). A selector that continues after `:has()` (`wrapper:has(…) ~ other`) restyles everything inside the wrapper on each focus change; around the timeline that made scrolling hitch (`packages/ui/AGENTS.md`, Timeline stability).
  - Outline only. Don't draw focus with `box-shadow`: Windows High Contrast removes shadows, so the ring disappears, and shadow rings looked different from every other ring.
  - Rings appear and disappear instantly. Draw no outline at rest and leave `outline-color` out of `transition`; animating it from the default colour flashes black. Don't use `outline: 2px solid transparent` at rest: High Contrast turns it into a visible outline on every control.
  - Keep a border that identifies an unfocused control. Where Chromium's forced colours remove the shadow that draws a control's edge, give it a system-colour border in `@media (forced-colors: active)`, separate from the ring, as switches and radios do.
  - Inline rename inputs rely on the caret and editing state. The timeline's Jump to latest stays in the Tab order with the shared ring, since it's the only quick way back down from the keyboard; its container is `inert` while it's hidden. Loading alone doesn’t add a ring. If a busy button keeps keyboard focus, keep the ring and show the busy state separately with `aria-busy`, a disabled state, or loading text; the ring alone doesn’t say whether the button can be activated.
  - These ring rules do not replace normal field borders or validation feedback. Those can respond to click focus and have their own inset treatment.
  - A text field never draws the ring, the composer and Home search included. Focus shows as the caret and the field's focused border or background. Don't add ring state or pointer tracking to a field.
  - A scroll area (the timeline, Home's list) takes focus from a click so the keyboard can scroll it, and draws no ring. It is not a Tab stop: Tab moves between the items inside it, and they show the ring. In a session, PageUp and PageDown in the composer page the timeline.
  - Moving a screen reader’s reading cursor alone does not move DOM focus.
  - Choose by how focus moves.

### `opencode-dev`
- **File:** [.opencode/skills/opencode-dev/SKILL.md](.opencode/skills/opencode-dev/SKILL.md)
- **Triggers when:** Use when interactively running, debugging, or verifying opencode's own CLI/TUI or server during development in this repo — starting the dev TUI, driving it with termctrl, hitting the server/API directly, reading log files, or attaching Bun's inspector.
- **Key Rules (showing 12 of 49):**
  - **Server process** runs the Effect HTTP API (`packages/server`) and owns all domain state: sessions, database, plugins, permissions, Location services. It's started by the `serve` command (`packages/cli/src/commands/handlers/serve.ts`).
  - **TUI process** is a separate process that runs no application logic itself — it's an HTTP/SSE client of the server via `@opencode/client` (`OpenCode.make`).
  - **Discovery**: CLI processes find the shared server through a JSON registration file at `~/.local/state/opencode/service.json` (or `service-local.json` for the local/dev channel) containing `{id, version, url, pid, password}`; the password is used for HTTP Basic auth. Before reusing a registration, the client calls `GET /api/info` to confirm the server is alive, is the registered PID, and is version-compatible. `opencode service status` prints the registered URL.
  - **Sharing**: because of this registration/health-check dance, many concurrent `opencode`/TUI invocations converge on one shared background daemon rather than each spawning their own. If no compatible healthy daemon is found, a new one is spawned detached (`serve --service`) and registers itself.
  - **`bun dev service start|status|stop|restart`** manages this shared background daemon's lifecycle directly — useful when you need to force a fresh server, confirm one is running, or kill a stuck one.
  - **Standalone mode** (`--standalone`) opts a single invocation out of the shared daemon: it spawns a private one-off `serve --stdio --port 0` child tied to that invocation's lifetime, with its own random password. Use this to isolate a debugging session from your other running opencode sessions.
  - Every log line is tagged `role=server` or `role=cli` and a per-process `run=<id>`, so you can distinguish server-side and client-side activity in one shared log file (see "Logs" below) even when both roles are interleaved from concurrent processes.
  - `packages/cli` is the CLI and TUI entrypoint. `bun dev` from `packages/cli` and the repository-root `bun dev` both run `packages/cli/src/index.ts`.
  - `bun dev` connects to the shared local-channel background service (`service-local.json`), starting it if needed. Every worktree on the machine shares that service. Add `--standalone` for a private server tied to this one process.
  - Use `bun run dev:live` from the repository root to run this worktree's TUI against the installed `opencode` background server and your real sessions.
  - Use `termctrl` for interactive checks instead of starting the TUI as a blocking foreground process. It provides a real PTY, handles OpenTUI's host handshake, and can save reviewable screenshots.
  - Use a dedicated session name and do not reuse or kill an unrelated session.

### `pull-request`
- **File:** [.opencode/skills/pull-request/SKILL.md](.opencode/skills/pull-request/SKILL.md)
- **Triggers when:** Use when preparing, opening, or editing a GitHub pull request in this repository (before running gh pr create or gh pr edit). Enforces PR title format, linked-issue rules, the PR template sections checked by .github/workflows/triage-pr-standards.yml, PR sizing, and pre-push checks including bun run lint:changed.
- **Key Rules (showing 12 of 19):**
  - Base branches on `origin/dev` and target `dev` unless told otherwise.
  - Branch name: at most three hyphen-separated words, with no slashes or type prefixes (`session-recovery`, not `feat/session-recovery`).
  - Keep each PR to one logical change.
  - If the diff combines independent features or exceeds ~500 changed lines outside tests and generated files across many files, pause and suggest splitting it into smaller PRs first. Automated review closes oversized multi-feature PRs.
  - **UI TypeScript packages** (`packages/ui/`): run `bun run lint:changed`. `bun run check` does not run it, while CI's `typecheck` job runs `bun run lint:changed HEAD^1` and fails on warn-level `anti-slop` oxlint rules across any touched file.
  - **`packages/desktop/` (OpenCode Rune)**: run `cd packages/desktop && bash scripts/guardrails.sh` (or `pwsh scripts/guardrails.ps1` on Windows), matching `.github/workflows/check-desktop.yml`.
  - Run `bun run lint` and `bun run typecheck:tsc` for affected packages (CI uses `tsc`, not `bun check`).
  - After changing the public Protocol or Server `HttpApi`, run `bun run generate` from `packages/client`.
  - Run relevant tests from the affected package directory (never from repo root).
  - Use a **single** `[a-zA-Z0-9-]+` scope or omit the scope.
  - Never use comma-separated scopes like `feat(tui,desktop):` — they fail `needs:title` and also fail the `feat`/`docs`/`refactor` exemption check in `check-compliance`.
  - `fix`, `chore`, and `test` PRs must reference an existing issue (`Closes #<number>` or `Fixes #<number>`) under `### Issue for this PR`. If none exists, search open issues or ask before opening the PR.

### `rtl-aware-development`
- **File:** [.opencode/skills/rtl-aware-development/SKILL.md](.opencode/skills/rtl-aware-development/SKILL.md)
- **Triggers when:** OpenCode Desktop should be RTL-aware. Use when implementing or reviewing RTL/LTR behavior in the web app, desktop app, CSS, menus, scrolling, resizing, icons, mixed-direction text, or Electron title bars.
- **Key Rules (showing 12 of 26):**
  - Set `lang` and `dir` on the document, and propagate direction through component providers used by portaled menus and popovers. Do not change the selected locale merely to force RTL.
  - Keep DOM and focus order semantic. Flexbox and Grid already follow `dir`; do not add `row-reverse`, CSS `order`, or reversed markup just to mirror a layout.
  - Prefer logical CSS for semantic layout. Reserve physical coordinates for pointer positions, canvas geometry, native window controls, and other genuinely physical placement.
  - Isolate mixed-direction text. Use `dir="auto"` or `<bdi>` for unknown text; keep code, URLs, IDs, and filesystem paths LTR without forcing the surrounding component LTR.
  - Mirror directional meaning, not every image. Back/forward, previous/next, disclosure, indentation, and directional progress may need mirroring. Do not mirror brands, clocks, media controls, charts, or text. Reverse physical gradients, `translateX`, SVG transforms, and animation deltas explicitly.
  - Map interactions through direction. `clientX` remains physical; resizing a logical edge needs an RTL-aware delta. Logical previous/next keyboard controls may swap ArrowLeft/ArrowRight. Follow the relevant WAI-ARIA widget pattern.
  - Do not assume LTR scrolling. RTL `scrollLeft` can start at `0` and become negative. Prefer `scrollIntoView({ inline: "nearest" })` or a tested direction-normalizing helper.
  - For Electron title bars, prefer native caption controls and use `titleBarOverlay` plus `env(titlebar-area-*)` for the safe content rectangle. Keep Windows/macOS native-control avoidance and `trafficLightPosition` physical; keep app navigation inside that rectangle logical. Mark interactive titlebar children `app-region: no-drag`.
  - Verify behavior, not screenshots alone. Check computed styles, pseudo-element geometry, hit zones, focus order, keyboard behavior, submenu direction, zoom/scaling, and both LTR and RTL scroll endpoints.
  - English + LTR
  - English + forced RTL
  - A real RTL locale + RTL

### `sample-skill`
- **File:** [.opencode/skills/sample-skill/SKILL.md](.opencode/skills/sample-skill/SKILL.md)
- **Triggers when:** Use when the user says sample skill, skill demo, or asks how an opencode SKILL.md should be structured; demonstrates a tiny project-local skill with practical assistant workflow guidance.
- **Rules (8):**
  - Use when the user asks for a sample skill or skill template.
  - Use when demonstrating the required `SKILL.md` frontmatter and body format.
  - Do not use for unrelated coding tasks just because a skill exists.
  - Confirm the specific outcome the user wants if the request is ambiguous.
  - Inspect the relevant files before changing anything.
  - Make the smallest correct change.
  - Verify the result with a focused read, typecheck, test, or other lightweight check when available.
  - Summarize the changed files and any required restart or reload step.

### `tui-tests`
- **File:** [.opencode/skills/tui-tests/SKILL.md](.opencode/skills/tui-tests/SKILL.md)
- **Triggers when:** Use when writing, fixing, or reviewing tests that render OpenTUI (testRender, createTestRenderer, createAppFixture) in packages/tui or packages/cli. Covers frame waits (waitForFrame, waitFor, waitForVisualIdle, flush), started vs non-started renderers, injected clocks, mock keyboard and mouse input, terminal sizes, cleanup and shared paths, and the 30s budget. Also use when a TUI test fails with "Timed out waiting for frame predicate after N passes", or when a tui test file is slow. For cli subprocess and service tests, use the unit-tests skill.
- **Key Rules (showing 12 of 41):**
  - `waitForFrame`, `waitFor` and `flush` give up after `maxPasses` (default 20). `waitForVisualIdle` gives up after `maxFrames` (default 20). One pass is one rendered frame (`DEFAULT_MAX_PASSES` in `@opentui/core/testing`). "Timed out waiting for frame predicate after 20 passes" comes from this budget, not from bun's timeout.
  - **Started renderer** (`setup.renderer.start()`, as `createAppFixture` does at `packages/tui/test/fixture/app.ts:28`): frames tick at OpenTUI's default 30 fps, so 20 passes are about 0.66s. Production renders at `targetFps: 60` (`packages/tui/src/app.tsx:241`), so test frames are twice as slow as the real app.
  - **Not started** (the default for `testRender` and `createTestRenderer`): `waitFor` and `waitForFrame` fail within milliseconds when no render is scheduled, and the error shows `isRunning: false`. In the same state `flush()` and `waitForVisualIdle()` return immediately without error; they do not wait for fetches or timers. Await the signal, then `renderOnce()`.
  - Wait on frames only for something a frame produces. For anything else, wait on the signal itself:
  - **Focus set on a timer.** `DialogSelect` focuses its filter with `setTimeout(..., 1)` (`packages/tui/src/ui/dialog-select.tsx:702`), which takes about 15ms on Windows. `typeText` sends keys to whatever is focused, so early keys are dropped and Enter then picks the default option. Put the focus in the predicate, as both dialog waits in `packages/tui/test/command-selection.test.tsx` do (`:68-70` for the model, `:75-80` for the variant): `setup.renderer.currentFocusedRenderable instanceof InputRenderable`. Before the variant wait had it, the test flaked in 5 CI runs in 20 hours, including a dev push, and a bigger budget did not help: it still failed with `maxPasses: 150`, because the keys were lost, not late. If a wait fails with the focus in the predicate, look for a state race, not the budget.
  - **Markdown and code text.** `<markdown>` (`packages/tui/src/routes/session/message-parts.tsx:182`) draws no text until the shared tree-sitter worker replies, while frames keep ticking, so a plain `waitForFrame` can spend all 20 passes on a loaded runner with the text still pending. Use `waitForHighlightedFrame(setup, predicate, options?)` from `packages/tui/test/fixture/frame.ts`. When the predicate fails, it awaits every in-flight `CodeRenderable.highlightingDone` inside the frame predicate, and awaiting there does not use up passes. It accepts any setup with `renderer` and `waitForFrame`; app-lifecycle, session-group-navigation and session-home wait on transcript text this way. If the code under test accepts a client, inject `new MockTreeSitterClient({ autoResolveTimeout: 0 })` instead (`packages/tui/test/mini/scrollback.surface.test.ts:87`).
  - **Requests and other state.** Await the deferred response your fetch handler returns. With no signal to await, poll with a wall-clock deadline instead of raising `maxPasses`: the file-local `waitForFrame(setup, matches)` at `command-selection.test.tsx:117` checks `captureCharFrame()` every 10ms for up to 2s. `wait` in `packages/tui/test/cli/tui/data.test.tsx:37` and `waitForModel` in `packages/tui/test/fixture/local.tsx:109` do the same for state.
  - `waitForVisualIdle` returns on the first frame with `cellsUpdated === 0` by default. A frame waiting on a highlight is also quiet, so wait for the text before you measure layout or assert on it: `session-home.test.tsx:227` waits for "History message 0001" with `waitForHighlightedFrame` after `waitForVisualIdle()` instead of reading the frame directly.
  - Settle steps cost frames. Each `waitForVisualIdle({ quietFrames: 3 })` takes at least 3 frames, about 100ms at 30 fps. `session-group-navigation.test.tsx` has 14 of them. When you know what you are waiting for, wait for that frame instead.
  - Do not use `maxPasses` as a clock. Several waits do, and each assumes 33ms frames:
  - `app-lifecycle.test.tsx:792`: 120 passes to cover the 1s reconnect delay after `setup.events.disconnect()` at `:784`;
  - `app-lifecycle.test.tsx:1721-1723`: 200 passes per retry-countdown second;

### `unit-tests`
- **File:** [.opencode/skills/unit-tests/SKILL.md](.opencode/skills/unit-tests/SKILL.md)
- **Triggers when:** Use when writing, reviewing, speeding up, or fixing a flaky `bun test` unit test in any TypeScript package (core, cli, server, ai, codemode, util, client, sdk, plugin, plugin-browser, http-recorder, merman, ui, latex, ...), except OpenTUI renderer tests (see tui-tests). Also use when a test "timed out after 5000ms" on Windows CI, fails only on Windows, when the unit job is slow, when adding cli subprocess or service tests, or when adding a package's test task to turbo.json. Covers controlling time instead of sleeping, per-test timeouts, process and git spawn cost on Windows, Windows-only failures, temp dirs and process state, leaks between files, and reading CI timeouts.
- **Key Rules (showing 12 of 84):**
  - Root `AGENTS.md`: the Testing and Style Guide sections.
  - `packages/desktop/AGENTS.md`: OpenCode (Rune) in `packages/desktop` (Rust) has no automated tests by policy.
  - `packages/ai/AGENTS.md`: cassettes. The `effect` skill: `it.effect` and `it.live`.
  - Bun's default per-test timeout is 5000ms. Check the package's `test` script:
  - 30s: ai, cli, http-recorder, latex, merman, simulation, theme and tui pass `--timeout 30000`; core's `script/test.ts` passes `--timeout=30000`.
  - 5s: client, httpapi-codegen and sdk pass `--timeout 5000`; codemode, plugin, plugin-browser, script, server, ui and util use the default.
  - Size Windows risk by counting spawns, not by local wall time.
  - npm.test.ts "installs a Git package from an npm ::path: subdirectory at a branch" takes 0.4s locally and hit 5000ms on Windows CI. Each Npm.add Git case makes about 75 git process events: 3 `clone --recurse-submodules`, which run the git-submodule shell script.
  - Assume roughly 40ms per Git-for-Windows spawn (estimated from an earlier git.test run on Windows CI: ~24s for 564 spawns). Some core file groups run 5-9x slower on Windows than locally.
  - Those `test.each` cases (`npm.test.ts:223`, `:251`) hit 5000ms in 13 of 45 Windows core runs; that is why core's runner now defaults to 30s (comment at `packages/core/script/test.ts:38`).
  - A timeout loosens the budget only when it exceeds the package default.
  - In a 5s package, work that legitimately needs longer gets a per-test timeout and a comment naming the work: `packages/server/test/fetch.test.ts:406-407` ("Real retries wait 18 \* 200 ms ...", `{ timeout: 10_000 }`). `test.each(table)(name, fn, 30_000)` takes it as the third argument. Use file-wide `setDefaultTimeout` only when every test in the file does such work.

## Summary

- **Total Skills Documented:** 74 (`66` Skills Pack + `8` Repository Built-in)
- **Alternative Discovery Paths:** OpenCode also supports `.claude/skills/` and `.agents/skills/`.
