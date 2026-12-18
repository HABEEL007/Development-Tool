---
name: payments-integration
description: Use when implementing payments, subscriptions, or checkout flows (Stripe, local gateways like JazzCash/Easypaisa).
---

# Payments Integration

## Rules
1. Use the provider's hosted checkout or SDK elements; never handle raw card numbers on your server.
2. Compute prices and totals server-side only; never trust amounts from the client.
3. Treat webhooks as the source of truth for payment status, not the browser redirect.
4. Make payment operations idempotent using idempotency keys; verify webhook signatures.
5. Store provider ids, status, amount, currency, and timestamps; use integer minor units or `numeric` for money.
6. Model order states explicitly (pending, paid, failed, refunded) and handle every transition.
7. Test with the provider's sandbox including failures, declines, and duplicate webhooks.
8. Log every payment event for audit; support refunds and reconciliation.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
