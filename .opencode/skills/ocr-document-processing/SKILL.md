---
name: ocr-document-processing
description: Use when extracting text and fields from images, scans, PDFs, invoices, IDs, or forms.
---

# Ocr Document Processing

## Rules
1. Preprocess images: deskew, denoise, grayscale/threshold, upscale low-resolution scans (aim ~300 DPI).
2. Choose the engine for the need: Tesseract/PaddleOCR/EasyOCR for text, layout models or vision LLMs for structured documents.
3. Detect layout and tables before OCR when structure matters; extract text directly from digital PDFs instead of OCR.
4. Extract fields with rules plus validation (regex, checksum, date/amount formats); return confidence scores.
5. Route low-confidence results to human review.
6. Specify the language(s) explicitly, including Urdu or Arabic script if present.
7. Evaluate on real samples with character and field accuracy.
8. Treat documents as sensitive: restrict access, encrypt storage, and set a retention period.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
