# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the App

No build tools or dependencies. Open `index.html` directly in a browser:

```bash
# Quick local server (any of these work):
python3 -m http.server 8080
npx serve .
```

Or just double-click `index.html` — the app is fully self-contained.

## Architecture

The entire application lives in a single file: `index.html`. It contains HTML structure, all CSS (in `<style>`), and all JavaScript (in `<script>`), with no external dependencies.

**Global state:**
- `logoDataURL` — base64 data URL of the uploaded logo image, or `null`
- `itemCounter` — monotonically increasing ID used for row `id` attributes; reset to `rows.length` after a removal

**Core data flow:**
1. User edits inputs → `recalc()` fires on every `oninput` event → updates the totals display in the form
2. "Preview Invoice" → `renderPreview()` re-reads all field values and re-computes totals → injects HTML into `#invoicePreview` inside `#previewModal`
3. "Print / Save PDF" → `renderPreview()` then `window.print()`; `@media print` hides the close/print buttons

`recalc()` and `renderPreview()` both independently compute totals from current DOM values — this is intentional, as `renderPreview` builds a snapshot for the print layout.

## Ghana GRA VAT Tax Calculation

All three levies are applied independently on the **tax-exclusive subtotal** (not cascaded):

| Label | Rate | Basis |
|-------|------|-------|
| NHIL | 2.5% | subtotal |
| GETFund Levy | 2.5% | subtotal |
| VAT | 15% | subtotal |
| **Total Tax** | **20%** | subtotal |

`grandTotal = subtotal * 1.20`

Do not change this calculation model without verifying against current GRA requirements.

## Key Conventions

- **Always use `escapeHtml()`** before inserting any user-provided string into the `#invoicePreview` innerHTML. It works by setting `div.textContent` and reading back `.innerHTML`, which escapes `<`, `>`, `&`, `"` via the browser's own serializer.
- Date display uses `en-GB` locale (`formatDate()`) with `T00:00:00` appended to prevent timezone-shifted off-by-one dates.
- `formatNum()` formats numbers to 2 decimal places with thousands separators; it does **not** prepend currency — callers add the currency prefix separately.
- Logo re-attach: after `removeLogo()` or a logo load, the hidden file `<input>` is recreated inside `#logoPreview` and its `change` listener is re-bound manually (no event delegation is used).
