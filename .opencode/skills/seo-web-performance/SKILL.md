---
name: seo-web-performance
description: Use when optimizing a website for search engines and page speed: metadata, structured data, Core Web Vitals.
---

# Seo Web Performance

## Rules
1. One `<h1>` per page, logical heading order, descriptive `<title>` (under ~60 chars) and meta description (under ~160).
2. Add canonical URLs, Open Graph and Twitter tags, `sitemap.xml`, and `robots.txt`.
3. Add JSON-LD structured data matching the content (Organization, Product, Article, FAQ, BreadcrumbList).
4. Core Web Vitals targets: LCP under 2.5s, INP under 200ms, CLS under 0.1. Measure with Lighthouse and field data.
5. Optimize images (WebP/AVIF, correct sizes, lazy-load below the fold, preload the LCP image).
6. Reduce JavaScript: code-split, defer non-critical scripts, drop unused libraries.
7. Use clean, readable URLs and descriptive internal link text; fix broken links and redirect chains.
8. Make content server-rendered or pre-rendered so crawlers see it without running JS.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
