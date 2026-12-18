---
name: cms-integration
description: Use when building content-driven sites with a CMS (Strapi, Sanity, WordPress, Payload): content types, APIs, previews, admin roles.
---

# Cms Integration

## Rules
1. Model content first: list content types, fields, relations, and which fields are required, before writing UI.
2. Keep content separate from presentation: the CMS stores structured data, the frontend decides layout.
3. Fetch via the CMS API with typed responses; validate shape at the boundary and handle missing optional fields.
4. Use ISR/static generation with on-demand revalidation (webhook) instead of fetching on every request.
5. Lock down the admin: strong auth, role-based permissions, no public write endpoints, restrict the public API to read.
6. Store media on a CDN/object storage; use responsive image sizes and alt text fields.
7. Provide slugs, SEO fields (title, description, OG image), and draft/publish workflow for every page type.
8. Back up the CMS database and uploads; document how editors add and publish content.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
