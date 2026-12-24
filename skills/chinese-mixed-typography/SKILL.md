---
name: chinese-mixed-typography
description: Normalize spacing around Chinese, English, and digits and use Chinese-context double quotes when writing or proofreading Chinese prose in Word, Excel, PowerPoint, plain text, or Markdown. 中文混排校对，处理中英文数字间距和中文双引号。
license: MIT
---

# Chinese Mixed Typography

Use the [typography rules](references/typography.md) as the default house style for Chinese prose in the requested scope. Apply explicit project or user style rules first.

1. Work on visible natural-language text in the requested scope. Read the relevant [document format notes](references/document-formats.md) for file-based work. Use format-aware editing for structured files and preserve meaningful whitespace, literal content, markup, formulas, and styles.
2. Remove typographic spaces at Han–Latin, Han–digit, and Latin–digit boundaries in Chinese prose, in both directions. Apply the Latin–digit rule to product names and letter-based units in prose (`Office 365` → `Office365`, `5 kg` → `5kg`). Preserve English word boundaries (`Save As`), digit grouping, pure English prose, and literal content that must retain its exact spelling.
3. Set double quotes governed by Chinese prose to `“` (U+201C) and `”` (U+201D). Where rendering and font settings are available, match the quote glyphs to the surrounding Chinese typeface.
4. For file edits, save in the requested format, reopen or re-read the output, and verify the affected text and relevant structure. For proofreading-only requests, report the locations and proposed edits. Report unresolved ambiguity or relevant checks the available tools could not perform.

Example: `请选择 " Save As " 功能，最多导出 12 页。` → `请选择“Save As”功能，最多导出12页。`
