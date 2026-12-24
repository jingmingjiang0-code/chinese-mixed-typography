# Typography rules

This house style applies to natural-language text in a Chinese context, including Chinese text that embeds Latin-script words and Arabic numerals. Determine context locally, such as within a paragraph, cell, label, or quotation. Explicit user or project style rules take priority.

## Spacing

- Remove horizontal whitespace inserted for typographic padding between Han text and a Latin letter or digit, in either direction. The same principle applies to ordinary spaces, nonbreaking spaces, ideographic spaces, and similar spacing characters. `第 3 章使用 AI。` → `第3章使用AI。`
- Remove horizontal whitespace directly between a Latin letter and a digit in either direction in Chinese prose. Apply the same rule to product names, version strings in prose, counts, and letter-based units. `使用 Office 365。` → `使用Office365。`, `调用 API 3 次。` → `调用API3次。`, and `载重 5 kg。` → `载重5kg。`
- Keep English word boundaries (`Save As`), digit grouping (`10 000`), spaces in standalone English prose, and literal spans or labels whose exact spelling the task requires.
- Preserve structural whitespace, including line breaks, indentation, tabs used as delimiters, and Markdown hard breaks. Do not join text across paragraph, cell, structure, or line-break boundaries.

## Chinese-context double quotes

- Use `“` (U+201C) to open and `”` (U+201D) to close double quotations governed by a Chinese sentence. This includes a Chinese sentence quoting an English term or line of dialogue. `他说："Ready."` → `他说：“Ready.”`
- Remove padding immediately inside the Chinese quote pair and padding between the pair and adjacent Chinese prose. Preserve punctuation and meaningful spacing within the quoted material. Keep English quotation conventions where an English passage governs the quotes, including interior English quotes in a Chinese-framed quotation.
- Preserve ambiguous or unmatched marks, inch or arcsecond notation, and double quotes within literal content. Flag uncertain cases if they affect a requested check.
- The code points are shared with English curly double quotes. Where the format and available editor can control the quote glyphs, use the effective Chinese font of the surrounding prose. Preserve other character styling. Check stored whitespace separately from visible spacing inside the font's quote glyphs. Plain-text files rely on the reader's font for glyph selection.

## Literal content

Keep code, commands, URLs, email addresses, paths, exact identifiers, structured data, and verbatim excerpts intact. Edits may remove padding around an inline span if its visible reading and document syntax remain intact. When whitespace delimits a URL, code span, or other token, retain it if removing it would change parsing or the token itself.
