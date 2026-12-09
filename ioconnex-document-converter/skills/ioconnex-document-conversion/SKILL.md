---
name: ioconnex-document-conversion
description: Convert documents to clean Markdown or text with IOConnex Document Converter — PDFs, scanned images (OCR), spreadsheets, and office files, plus URL-to-text extraction.
---

# Document conversion with IOConnex Document Converter

Use the `ioconnex-document-converter` MCP server's tools. File inputs are
base64-encoded bytes:

- `pdf_to_markdown` — PDF → Markdown, one section per page. Prefer this
  for PDFs; it preserves page structure.
- `ocr_image` — image → recognized text. Use for scans, screenshots, and
  photos of documents.
- `parse_spreadsheet` — CSV/XLSX → Markdown tables. Use when the numbers
  matter; tables survive better than prose extraction.
- `convert_document` — general document file → Markdown or text, dispatched
  on the filename extension. Use when the format is mixed or unknown.
- `url_to_clean_text` — public URL → main text. Use to read a web page
  without navigation boilerplate.

## Workflow

1. Identify the input type and pick the specific tool over the general
   `convert_document` when one matches (PDF → `pdf_to_markdown`, image →
   `ocr_image`, spreadsheet → `parse_spreadsheet`).
2. Convert once, then work from the returned Markdown. Quote figures from
   the converted tables rather than re-deriving them.
3. For long documents, summarize section by section from the converted
   output instead of re-converting.
4. If conversion output looks garbled (broken tables, missing pages), say
   so plainly and try `convert_document` as a fallback before concluding
   the document is unreadable.

## Cost discipline

Each call costs $0.008 after a free tier of 50 calls per IP per month.
Convert each document once and reuse the result. If a call returns an
HTTP 402 payment challenge, the free tier is exhausted — tell the user
the per-call price and that payment requires an x402-capable wallet; do
not retry in a loop.

## Privacy note

Documents are transmitted to IOConnex's hosted server for conversion.
Warn the user before sending sensitive documents (financial records,
medical files, credentials) to any third-party converter, and never send
secrets or private keys.
