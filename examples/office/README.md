# Office样稿验证

[English](#english)

三组可编辑样稿均通过检查。先依照[Skill](../../skills/chinese-mixed-typography/SKILL.md)校对，再比对原稿和校对稿的文件结构，并在Windows桌面版Microsoft Office 16.0.19127.21032中打开校对稿检查显示。测试样稿为这些检查专门制作。

| 应用 | 原稿 | 校对稿 | 检查结果 |
| --- | --- | --- | --- |
| Word | [DOCX](word-before.docx) | [DOCX](word-after.docx) | 校对正文、页眉和表格共4处。目标段落关闭中西文及中文数字自动间距。保留标题样式、粗体、斜体、超链接、表格和页码域。 |
| Excel | [XLSX](excel-before.xlsx) | [XLSX](excel-after.xlsx) | 校对B4至B6。保留富文本斜体、色带、编号`00123`、日期和数值格式。5条公式和缓存结果完全一致，重新计算后的可见结果一致。 |
| PowerPoint | [PPTX](powerpoint-before.pptx) | [PPTX](powerpoint-after.pptx) | 校对同一页的4个文本框。保留全页对象位置、字号、字重、颜色和演讲者备注，文本没有溢出。 |

三份样稿都测试了英文字母和数字之间的两个方向，`Office 365`校对为`Office365`，`5 MB`校对为`5MB`。文件检查也扫描了全部11处修改过的文字，确认字母和数字之间没有残留横向空格。`Save As`保留两个英文词之间的空格。

三份校对稿均使用`“`（U+201C）和`”`（U+201D）。读取保存后的字体设置，确认每组双引号由Arial改为周围汉字使用的微软雅黑（Microsoft YaHei），`Save As`仍使用原来的Arial斜体。也检查了本机微软雅黑字体对两个引号码位的字形覆盖。中文引号仍有字体自带的字形留白，保存后的引号两侧没有额外空格字符。

Excel的E4至E6分别显示`6.00`、`12.00`、`36.00`，E7用`SUM(E4:E6)`计算，显示`54.00`。B9仍用`="第 "&C4&" 页"`生成`第 3 页`，该处作为公式生成文字记录，公式与结果原样保留。

文件结构比对只允许目标文字、两个引号的字体设置和Word测试段落的自动间距属性发生变化。在校对稿中恢复这些预期差异后，修改过的XML部件与原稿一致，其余打包部件逐字节一致。结果适用于这三组样稿及测试环境。

## English

The three editable sample pairs passed a package comparison and a visual check of the edited files in Microsoft Office for Windows, build 16.0.19127.21032. The Skill was applied before the checks. Use the links in the table above to download the original and edited files.

- **Word:** Four text passages in the body, header, and table were normalized. Both paragraph auto-spacing properties were turned off for the affected paragraphs. Styles, emphasis, hyperlink, table, and the `PAGE` field were preserved.
- **Excel:** Three text cells (`B4:B6`) were normalized. Cell and run styling, the leading-zero ID, date, number formats, all five formula expressions, and their stored results were preserved. A desktop Excel recalculation displayed `6.00`, `12.00`, `36.00`, and the `54.00` total. The formula-generated label in `B9` still displays `第 3 页`.
- **PowerPoint:** Four text boxes on a single slide were normalized. Shape positions, styling, and speaker notes were preserved. The slide fit without overflow in desktop PowerPoint.

Every pair tests Latin–digit spaces in both directions. The edited files show `Office365` and `5MB`. A scan of all 11 edited passages verified that neither direction retains horizontal whitespace. `Save As` retains its English word boundary.

Each edited file contains a quote pair `“”` encoded as U+201C/U+201D and assigned to Microsoft YaHei like the surrounding Han characters. The embedded `Save As` retains its original italic Arial styling, and the test machine's Microsoft YaHei font contains both quotation glyphs. Natural glyph spacing is visible in the Office preview. The saved text contains no added spaces around these quotes.

The package comparison allowed changes only to the target text, the quote font assignments, and the tested Word auto-spacing properties. Reverting these differences made the edited XML parts equivalent to their originals. All other package parts were byte-for-byte identical. The conclusions apply to these fixtures and this test environment.
