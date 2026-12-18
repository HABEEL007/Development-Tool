---
name: e2e-testing
description: Use when writing end-to-end browser tests with Playwright.
---

# E2E Testing

## Rules
1. Test critical user journeys only (login, checkout, core workflow), not every UI detail.
2. Select by role/label/text (`getByRole`, `getByLabel`); use `data-testid` only as fallback. Avoid CSS/XPath chains.
3. Rely on Playwright auto-waiting and web-first assertions (`expect(locator).toBeVisible()`). No fixed `sleep`.
4. Each test is isolated: own data, own state. Reuse login via stored auth state.
5. Use the Page Object pattern for repeated flows.
6. Run against a seeded test environment; stub third-party services.
7. Capture traces/screenshots on failure; run in CI.
8. Fix flaky tests at the root cause; do not add retries to hide them.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
