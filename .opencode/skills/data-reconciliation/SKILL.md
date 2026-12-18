---
name: data-reconciliation
description: Use when matching, comparing, or reconciling records between two data sources (bank statements vs ERP, imports vs database).
---

# Data Reconciliation

## Rules
1. Define a canonical schema and normalize both sides first: trim, case, date formats, currency and decimal handling, remove noise characters.
2. Match in tiers: exact on unique keys, then composite keys (date, amount, reference), then fuzzy (similarity score with threshold), then manual review.
3. Use `Decimal`/integer minor units for amounts; never floats. Allow explicit tolerances for dates and amounts.
4. Support one-to-one, one-to-many, and many-to-many matches; prevent a record from being matched twice.
5. Store every match with rule used, confidence score, and who/what made it, so decisions are explainable and reversible.
6. Keep raw source data immutable; store raw rows (JSONB) alongside normalized fields.
7. Report matched, unmatched (each side), and discrepancy totals; make the process re-runnable and idempotent.
8. Test with messy real samples and edge cases (duplicates, reversals, partial payments).

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
