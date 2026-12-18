---
name: data-dashboards
description: Use when building data tables, charts, KPIs, and dashboard layouts.
---

# Data Dashboards

## Rules
1. Lead with the key numbers (KPI cards), then charts, then detailed tables.
2. Pick the chart by question: trend = line, comparison = bar, part-of-whole = stacked bar (pie only for 2-4 slices), correlation = scatter.
3. Label axes and units. Start bar charts at zero. Use at most 5-6 colors.
4. Tables: sticky header, sortable columns, right-align numbers, pagination or virtualization over ~100 rows.
5. Server-side pagination, filtering, and sorting for large datasets.
6. Always handle loading skeletons, empty states, and error states.
7. Format numbers, dates, and currency consistently via `Intl`. Show relative time with absolute on hover.
8. Use Recharts or similar existing library; do not add a second chart library.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
