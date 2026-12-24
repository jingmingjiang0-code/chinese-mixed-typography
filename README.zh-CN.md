# 中文混排规范

[English](README.md)

> 这是由GPT老师生成的，大家看情况下载

这是一套可以独立采用的中文排版规则，也是一份遵循[Agent Skills规范](https://agentskills.io/specification)的Skill。适用于撰写或校对含中文、英文和数字的Word、Excel、PowerPoint、纯文本与Markdown文件。

| 原文 | 校对后 |
| --- | --- |
| `使用 AI 生成 PPT，共 12 页。` | `使用AI生成PPT，共12页。` |
| `v 2 版本调用 API 3 次。` | `v2版本调用API3次。` |
| `使用 Power Query 和 Office 365。` | `使用Power Query和Office365。` |
| `包裹重 5 kg。` | `包裹重5kg。` |
| `请选择 " Save As " 功能。` | `请选择“Save As”功能。` |

在中文正文中，删除汉字与英文字母、汉字与数字、英文字母与数字之间的排版空格，正反两个方向都适用。保留英文词与词之间的空格、数字分组、纯英文段落，以及代码、链接和公式等需要原样保留的内容。

## 安装和使用

把[`skills/chinese-mixed-typography/`](skills/chinese-mixed-typography/)整个目录复制到客户端的技能目录，确保`references/`和`SKILL.md`处于同一级。

| 客户端 | 项目技能目录 | 个人技能目录 | 调用方式 |
| --- | --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | `~/.agents/skills/` | `$chinese-mixed-typography` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/chinese-mixed-typography` |
| 其他支持Agent Skills的客户端 | 见客户端安装说明 | 见客户端安装说明 | 按技能名称选择 |

`~`表示当前用户的主目录，在Windows上可在地址栏用`%USERPROFILE%`打开。例如，可以请助手“用中文混排规范校对`报告.docx`，保留样式和超链接，另存一份校对版。”

如果客户端支持直接上传指令文件，可以把[`SKILL.md`](skills/chinese-mixed-typography/SKILL.md)和引用的文件一起提供给助手。人工校对或开发其他工具时，可直接使用[排版规则](skills/chinese-mixed-typography/references/typography.md)。

## 文件支持

Skill提供指令。保存`.docx`、`.xlsx`或`.pptx`需要客户端具备能保留文件结构的编辑工具。[格式说明](skills/chinese-mixed-typography/references/document-formats.md)包含Word段落自动间距、Excel公式和PPT文本样式的处理方式。Office编辑器支持字符级字体设置时，让`“”`沿用周围的中文字体。纯文本与Markdown保存相同字符，字形由阅读软件决定。

## 试用与贡献

[`examples/cases.json`](examples/cases.json)中的每条样例包含编号、格式、原文和预期结果。可以逐条交给助手，对照改写后的文本。[Office验证报告](examples/office/README.md)附有在桌面版Word、Excel和PowerPoint中检查过的可编辑原稿和校对稿。提交规则改进时，欢迎附上改写前后的示例，并注明哪些空格或文本需要原样保留。

## 许可证

本项目采用[MIT许可证](LICENSE)。
