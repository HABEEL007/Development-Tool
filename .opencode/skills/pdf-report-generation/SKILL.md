---
name: pdf-report-generation
description: Use when generating PDF documents, invoices, certificates, or downloadable reports from an application.
---

# Pdf Report Generation

## Rules
1. Pick the approach: HTML-to-PDF (Playwright/WeasyPrint) for styled layouts, ReportLab for precise programmatic PDFs, Excel/CSV for raw data.
2. Separate data, template, and rendering; keep templates in version control.
3. Set page size, margins, fonts (embed fonts, including Urdu/Arabic fonts when needed), and print CSS (`@page`, page breaks).
4. Generate large reports in a background job and deliver via a signed download link.
5. Include document id, generated date, and page numbers; add totals and checksums for financial reports.
6. Escape user-provided content before inserting it into templates.
7. Test with long tables, empty data, and long text to check page breaks.
8. Do not store sensitive generated files longer than needed.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
