---
name: data-analysis-pandas
description: Use when analyzing or cleaning tabular data with pandas, NumPy, and visualization libraries.
---

# Data Analysis Pandas

## Rules
1. Inspect first: `shape`, `dtypes`, `head`, `isna().sum()`, `describe()`, duplicates.
2. Use vectorized operations, not row loops or `apply` when a vectorized form exists.
3. Handle missing values deliberately (drop, fill, flag) and record the choice.
4. Set correct dtypes (dates, categories, nullable ints); parse dates with explicit formats.
5. Avoid chained assignment; use `.loc` and copy explicitly. Chain transformations in readable steps.
6. Use `groupby`, `merge` (check key uniqueness and row counts before/after), and `pivot_table` for aggregation.
7. Plot with a clear title, labeled axes, and units; choose the chart for the question.
8. Keep analysis reproducible: functions or scripts, fixed seeds, saved outputs. Do not leave a notebook that only runs out of order.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
