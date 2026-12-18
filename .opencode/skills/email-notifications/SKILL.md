---
name: email-notifications
description: Use when sending transactional emails, notifications, or messages from an application.
---

# Email Notifications

## Rules
1. Use a provider (SES, SendGrid, Resend, Postmark); never send directly from the app server.
2. Send through a background queue with retries; never block a request on email delivery.
3. Configure SPF, DKIM, and DMARC on the sending domain.
4. Templates: responsive HTML plus plain-text fallback; test in major clients; keep a single column.
5. Transactional and marketing mail are separate; marketing needs consent and an unsubscribe link.
6. Make links and tokens (verify, reset) single-use, short-lived, and tied to the user.
7. Handle bounces and complaints; stop sending to invalid addresses.
8. Log send status without logging message bodies containing secrets.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
