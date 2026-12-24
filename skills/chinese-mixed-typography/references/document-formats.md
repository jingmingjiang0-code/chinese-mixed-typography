# Document format notes

Treat the visible paragraph, text box, or cell as the reading unit. Detect relevant boundaries across adjacent style runs, then edit the affected characters in place. Preserve styles, links, and structural elements. If the available tool can only extract text from a structured file, report findings or return reviewed text as requested and state the limitation.

On reopening an Office file, check the saved characters and quote font assignments against the adjacent Chinese text. For a preservation check, compare with the original file. Review the original and resulting formula expressions, number formats, geometry, and run styles where they are relevant to the edit.

## Word (`.docx`)

- Check the relevant editable text, including body paragraphs, headings, tables, and headers or footers when in scope. Preserve field codes, bookmarks, links, list structure, and untouched run styles.
- For mixed Chinese paragraphs subject to the house style, turn off the paragraph's automatic East Asian–Latin and East Asian–number spacing. In WordprocessingML, set `w:autoSpaceDE` and `w:autoSpaceDN` to `w:val="0"` in `w:pPr` of the affected paragraphs. Update the effective properties in place and preserve any other paragraph settings. [Microsoft Office format reference](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-oe376/388a39a6-1f0d-480f-ac78-f9cd683587c8)
- Match Chinese quote glyphs to the local Chinese typeface where needed. If changing a quote run, account for both East Asian and Latin font resolution and preserve its other styling. Preview in a Word-compatible renderer when available to check visual spacing and glyphs.

## Excel (`.xlsx`)

- Edit natural-language text cells or other editable labels in scope. Preserve formulas, calculated and typed values, cell types, data validation, number formats, and identifiers. A string that looks numeric can still be an identifier.
- For a formula-generated label with a typography issue, report the cell reference and proposed change. Change the formula only when the request authorizes it. Keep rich-text run styling, including on any quote whose font needs adjustment.

## PowerPoint (`.pptx`)

- Check the relevant headings, text boxes, and table cells. Preserve text-box boundaries, paragraph and list levels, links, and unaffected runs. Where a quote's font needs changing, use the surrounding Chinese typeface while retaining the run's other styling.
- Check the affected slides for changed wrapping or overflow, since new glyphs and spacing can change line lengths.

## Plain text (`.txt`) and Markdown (`.md`)

- Retain text encoding, line endings, and structural whitespace. For Markdown, edit visible prose and link labels while preserving link targets, code, HTML attributes, metadata, and markup syntax.
- In rendered Markdown prose, treat character references that decode to horizontal whitespace, such as `&#x20;`, as whitespace when checking a mixed-script or letter–digit boundary. Preserve the literal spelling inside protected content such as code spans.
- Check rendering when deleting whitespace around formatting syntax. Keep the whitespace if deletion would change parsing. For example, moving `_AI_` next to Han text can stop it from parsing as emphasis.
- Verify quote characters in the saved source. When publishing and layout are in scope, use the publication's language and font settings to control the quote glyphs. The source characters alone cannot guarantee a specific visual appearance.
