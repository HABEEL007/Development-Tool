---
name: forms-validation
description: Use when building forms: fields, validation, error messaging, and submission handling.
---

# Forms Validation

## Rules
1. Use a form library (React Hook Form) with a schema validator (Zod). Share schemas between client and server where possible.
2. Validate on the client for UX, always re-validate on the server for security.
3. Show errors next to the field, in plain language, after blur or submit, not on every keystroke.
4. Mark required fields clearly. Use correct input `type`, `autocomplete`, and `inputmode`.
5. Disable the submit button while submitting and show loading state. Prevent double submission.
6. Preserve user input on error. Focus the first invalid field.
7. Show a clear success state and handle server errors with a form-level message.
8. Never put secrets or hidden trust-based fields (price, role) in the client payload.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
