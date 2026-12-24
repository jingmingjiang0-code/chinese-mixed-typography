# Chinese Mixed Typography

[简体中文](README.zh-CN.md)

> 这是由GPT老师生成的，大家看情况下载

An [Agent Skills](https://agentskills.io/specification) skill and a reusable house style for Chinese prose that contains English words and numbers. Use it when writing or proofreading an editable Word document, Excel workbook, PowerPoint deck, plain-text file, or Markdown file.

| Before | After |
| --- | --- |
| `使用 AI 生成 PPT，共 12 页。` | `使用AI生成PPT，共12页。` |
| `v 2 版本调用 API 3 次。` | `v2版本调用API3次。` |
| `使用 Power Query 和 Office 365。` | `使用Power Query和Office365。` |
| `包裹重 5 kg。` | `包裹重5kg。` |
| `请选择 " Save As " 功能。` | `请选择“Save As”功能。` |

In Chinese prose, the style removes typographic spaces at Han–Latin, Han–digit, and Latin–digit boundaries in both directions. It preserves English word boundaries, digit grouping, standalone English prose, and content that must be kept verbatim.

## Install

Copy the entire [`skills/chinese-mixed-typography/`](skills/chinese-mixed-typography/) directory into the skills directory of your client. Keep its `references/` directory beside `SKILL.md`.

| Client | Project skills directory | Personal skills directory | Invocation |
| --- | --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | `~/.agents/skills/` | `$chinese-mixed-typography` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/chinese-mixed-typography` |
| Other Agent Skills clients | See the client's installation guide | See the client's installation guide | Select the skill by name |

Here `~` means your home directory. One example request is “Apply the Chinese mixed typography skill to `report.docx` and save a proofread copy. Preserve the document's styles and links.”

With a client that accepts instruction files directly, provide [`SKILL.md`](skills/chinese-mixed-typography/SKILL.md) and its references, then ask the assistant to apply them. Editors and other tools can adopt the [typography rules](skills/chinese-mixed-typography/references/typography.md) by themselves.

## Document support

The skill provides instructions. Your client needs a suitable file tool to save `.docx`, `.xlsx`, or `.pptx` while preserving structure. For Word, the [format notes](skills/chinese-mixed-typography/references/document-formats.md) explain paragraph auto-spacing. In Office, the skill uses the surrounding Chinese font for `“”` where the editor supports character-level formatting. Plain text and Markdown store the same characters, and the reading app controls their glyphs.

## Try or contribute

Use [`examples/cases.json`](examples/cases.json) to compare the edited text against the expected result. Each case contains an `id`, `format`, `input`, and `expected`. The [Office validation report](examples/office/README.md#english) includes editable before-and-after files tested in desktop Word, Excel, and PowerPoint. To propose a rule change, include a short before-and-after example and identify any deliberate spaces or literal text.

## License

Distributed under the [MIT License](LICENSE).
