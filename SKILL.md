---
name: official-vehicle-trim-config-extraction
description: Use when extracting official vehicle trim configuration webpages, verifying extracted configuration tables against rendered screenshots, or generating screenshot-checked Excel workbooks.
---

# 官网版型配置获取

## Overview

Use this skill to turn an official vehicle configuration webpage into a verified Excel workbook. The core rule is: extract from structured webpage data or rendered DOM first, verify against screenshots, and make any webpage/extraction mismatch visible.

## Workflow

1. **Capture the official source**
   - Browse or fetch the official vehicle configuration URL.
   - Search page source for embedded configuration data such as `configJson`, `window.configJson`, `__NEXT_DATA__`, table JSON, or API payloads.
   - If the page is rendered dynamically, use Playwright/Browser to inspect the rendered DOM.
   - Prefer structured page data and rendered table DOM over OCR; use screenshots as visual evidence and fallback extraction input.

2. **Build a source matrix**
   - Normalize extracted data into rows shaped as:
     `配置类 | 配置项 | 版型1 | 版型2 | ...`
   - Preserve the official category order, trim order, prices, wording, and footnotes.
   - Normalize display symbols only when needed:
     `●` = included, `○/⚪/O` = optional, `-` = not equipped or missing.
   - Keep official composite fields as official rows. Do not split or semantically compare rows unless the user asks for a later comparison task.

3. **Capture the rendered webpage**
   - Open the page at a desktop viewport.
   - Dismiss cookie banners, popups, or fixed overlays only when they obscure the configuration table.
   - Scroll vertically and horizontally until every row and trim column has been covered.
   - Save screenshots for all covered regions and extract rendered DOM text at the same page state.

4. **Compare extraction with the webpage**
   - Compare every `(配置类, 配置项, 版型)` cell from the source matrix with rendered DOM text.
   - Use screenshots to confirm areas where DOM extraction is missing, clipped, hidden, or suspicious.
   - Record mismatches, missing rows, missing trim columns, symbol differences, and obvious OCR/DOM extraction errors.

5. **Resolve webpage/extraction mismatches**
   - If source data and rendered webpage differ, use the rendered webpage/screenshot result as the final value.
   - Mark corrected cells or rows with light red fill in the workbook.
   - If a value cannot be confirmed from the screenshot or rendered DOM, do not guess. Leave the value as `-` or blank according to user requirements and record it as unresolved.
   - Add a `截图核对` sheet that lists screenshot paths, mismatch count, missing count, and notes for corrected or unresolved items.

## Workbook Output

- Create a `配置矩阵` sheet with trims as columns and `配置类/配置项` as the first columns.
- Create a `截图核对` sheet with extraction statistics, screenshot file paths, and mismatch notes.
- Create a `官网备注` sheet when the page has footnotes, disclaimers, or option-package notes.
- Freeze header rows and left columns; use readable widths; keep official wording in output cells.

## Implementation Notes

- Use the bundled spreadsheet runtime and `@oai/artifact-tool` for `.xlsx` creation, inspection, rendering, and export when available.
- Use Playwright/Browser for rendered page inspection and screenshots.
- Keep extraction scripts task-local under the workspace unless the exact same site structure will be reused repeatedly.
- Do not depend on visual screenshots alone for dense tables when rendered DOM text is available.
- Preserve official wording in output cells. Use normalization only for extraction keys or symbol consistency.

## Verification Checklist

Before delivering:

- Re-open the generated workbook and inspect all expected sheets.
- Inspect key ranges from `配置矩阵` and `截图核对`.
- Scan for formula errors even when formulas are not expected.
- Render at least one representative sheet preview and confirm red mismatch fills are visible.
- Confirm screenshot count and scroll coverage match the webpage table dimensions.
- Report mismatch, missing, and unresolved counts in the final answer.

## Common Mistakes

- Treating official JSON as final without checking the rendered webpage.
- Missing hidden rows or rightmost trims because the table has internal scroll.
- OCRing screenshots when rendered DOM text is available.
- Silently choosing source data when screenshots show a different value.
- Forgetting that optional symbols vary by site (`⚪`, `○`, `O`) and may need normalization.
