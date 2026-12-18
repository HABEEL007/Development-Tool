---
name: file-handling-uploads
description: Use when handling file upload, download, storage, or processing of large files and media.
---

# File Handling Uploads

## Rules
1. Enforce size limits, extension and magic-byte checks, and an allowlist of types before processing.
2. Stream large files; never load them fully into memory. Use chunked or multipart uploads for big files.
3. Store files in object storage (S3-compatible) with random keys; keep metadata (owner, size, type, hash) in the database.
4. Use pre-signed URLs for direct browser upload/download when possible.
5. Serve private files through authorization checks or short-lived signed URLs.
6. Scan or sandbox untrusted files; never execute or render them as code/HTML.
7. Process heavy files (video, images, PDFs) in background jobs and report progress.
8. Clean up temp files and orphaned uploads on a schedule.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
