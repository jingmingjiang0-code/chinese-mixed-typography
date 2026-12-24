# 中文混排Skill · Chinese Mixed Typography

**[下载v1.0.0压缩包（ZIP）](https://github.com/jingmingjiang0-code/chinese-mixed-typography/releases/download/v1.0.0/chinese-mixed-typography-github.zip)** · [查看最新版本](https://github.com/jingmingjiang0-code/chinese-mixed-typography/releases/latest) · [中文规则与样例](README.zh-CN.md) · [English](#english)

> 这是由GPT老师生成的，大家看情况下载

这套规则让AI帮你校对Word、Excel、PPT、纯文本和Markdown里的中英文间距与双引号。先看一句话会怎么变。

| 校对前 | 校对后 |
| --- | --- |
| `请用 Office 365 打开 5 MB 的文件，选择 " Save As "。` | `请用Office365打开5MB的文件，选择“Save As”。` |

中文正文里，汉字、英文字母、数字这三类字符之间多余的空格会被去掉。`Save As`是两个英文单词，中间的空格会保留。

## 新手安装与使用

**装在哪里？** Skill是一份给AI助手读的操作说明。把它装进Codex或Claude Code后，在助手的对话框里使用。Word、Excel和PPT里不会多出按钮。

### 第1步　下载并解压

1. 点击上方的**下载v1.0.0压缩包**。如果你在GitHub发布页，请展开 **Assets（附件）**，点击 `chinese-mixed-typography-github.zip`。
2. Windows用户右键点击ZIP，选“全部解压缩”或“全部提取”。Mac用户双击ZIP。
3. 打开解压后的文件夹，找到 `skills`，再打开它。**找到里面的 `chinese-mixed-typography` 文件夹**。外层也有一个同名文件夹，打开后能直接看到 `SKILL.md` 和 `references` 的那一层才是要复制的。

**只想试一次？** 如果你的AI助手能读取附件，把 [SKILL.md](skills/chinese-mixed-typography/SKILL.md) 和 `references` 里的 [typography.md](skills/chinese-mixed-typography/references/typography.md)、[document-formats.md](skills/chinese-mixed-typography/references/document-formats.md) 这3个文件一起附上。告诉它“请按这3个文件的规则校对下面的文字”，再粘贴第3步的例句即可。这种方法不需要安装，下次新开对话时再附上这3个文件即可。

### 第2步　把文件夹放到助手能找到的地方

下面按个人安装举例。只选你正在用的助手，按对应的一行操作。

| AI助手 | Windows目标文件夹 | macOS或Linux目标文件夹 |
| --- | --- | --- |
| [`Codex`](https://learn.chatgpt.com/docs/build-skills) | `%USERPROFILE%\.agents\skills` | `~/.agents/skills` |
| [`Claude Code`](https://code.claude.com/docs/en/skills) | `%USERPROFILE%\.claude\skills` | `~/.claude/skills` |

- **Windows** 打开文件资源管理器，把表里的路径粘贴到顶部地址栏，按回车。如果提示找不到路径，先输入 `%USERPROFILE%` 并回车，在这里新建 `.agents` 或 `.claude`，再在里面新建 `skills`。已有的文件夹直接打开即可。
- **Mac** 在访达按 `Command + Shift + G`，粘贴表里的路径并回车。**Linux** 在文件管理器按 `Ctrl + L` 输入路径。如果目录还不存在，可以在终端运行 `mkdir -p ~/.agents/skills`（Codex）或 `mkdir -p ~/.claude/skills`（Claude Code），再打开对应路径。

回到解压包的 `skills` 文件夹，复制里面的 `chinese-mixed-typography`，粘贴到表中所选的目标文件夹。最后应当是这样的结构。

```text
skills/
└── chinese-mixed-typography/
    ├── SKILL.md
    ├── LICENSE
    └── references/
        ├── typography.md
        └── document-formats.md
```

### 第3步　用一句话检查安装结果

打开助手，新建对话。在Codex命令行或编辑器扩展里输入 `$`，在Claude Code里输入 `/`，查找并选择 `chinese-mixed-typography`。下面给出了完整的测试指令，可以直接复制到助手的聊天框里发送。

**`Codex`**

```text
$chinese-mixed-typography 请校对下一句，只返回修改后的句子。请用 Office 365 打开 5 MB 的文件，选择 " Save As "。
```

**`Claude Code`**

```text
/chinese-mixed-typography 请校对下一句，只返回修改后的句子。请用 Office 365 打开 5 MB 的文件，选择 " Save As "。
```

**预期结果**

`请用Office365打开5MB的文件，选择“Save As”。`

如果列表里找不到技能，先检查有没有多套一层同名文件夹、漏掉 `references`，或把文件保存成了 `SKILL.md.txt`。确认路径正确后，完全退出助手再重新打开。

### 第4步　用样稿练习，再处理自己的文档

打开解压包里的 `examples/office`，挑一份带 `-before` 的原稿。把它附到对话中，或放到助手当前打开的工作文件夹。按第3步选中技能，再发送下面这段话。

```text
请校对 word-before.docx 中的中英文数字间距和中文双引号。
让引号沿用周围汉字的字体，保留原有样式、表格和链接。
另存为 word-test.docx，不覆盖原稿。保存后重新打开检查，告诉我哪些地方改了、哪些无法核实。
```

打开生成的文件，和包里同名的 `-after` 校对稿对照。换成自己的文档时，记得把指令里的文件名也换掉。

| 文件 | 可以这样补充要求 | 怎么检查 |
| --- | --- | --- |
| Word | 保留标题、页眉和超链接。 | 选中双引号，看字体是否和相邻汉字一致。若仍有间距，检查段落的中西文、中文与数字自动间距。 |
| Excel | 只改文字单元格，保留公式、编号与数值格式。 | 用 `excel-before.xlsx` 练习时，核对E7仍为 `=SUM(E4:E6)`，结果为 `54.00`。 |
| PPT | 保留文本框位置、字号和演讲者备注。 | 用 `powerpoint-before.pptx` 练习时，检查有没有文字溢出或意外换行。 |
| TXT或Markdown | 保留换行、代码、网址和链接地址。 | 核对引号字符是否是 `“”`。字体由阅读软件决定。 |

**助手只能返回文字？** 生成可编辑的Office文件需要助手具备相应的文件编辑工具。若它无法保存文件或单独设置引号字体，可以先让它列出修改位置和建议，再手动核对。

[查看三组Office样稿与验证记录](examples/office/README.md) · [查看21条文本和Markdown用例](examples/cases.json)

---

## English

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
