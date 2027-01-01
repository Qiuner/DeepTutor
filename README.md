# Windows LAN clipboard verification / Windows 局域网剪贴板验收

- Fixed dev baseline: 625ef78e21cb33cb1154da7be3fb3cd5355f2769.
- Fixed PR head: 755a4aa05ee5492b396f7a8967d9e28e9034313d.
- Windows Chromium through an insecure HTTP LAN origin, with native browser copy and paste and synthetic data.

| Scenario / 场景 | Fixed dev | Fixed head |
| --- | --- | --- |
| Chat selection → sidebar Note / 聊天选区 → 侧栏笔记 | One paragraph, cells concatenated | Prose, aligned editable formula table, prose |
| Native paste source / 原生粘贴来源 | No source link | No source link |
| Fresh browser context / 新浏览器上下文 | Sidebar shows Create a note. Saved note opens directly | Same |
| Excerpt source / 摘录来源 | Saved source ID and clickable Return to source | Same |
| Ordinary plain text / 普通纯文本 | Paste event carries the exact blank lines and tabs. Saved text trims edge whitespace and collapses repeated blank lines into paragraph separation | Same |

| Evidence | Fixed dev | Fixed head |
| --- | --- | --- |
| Native clipboard → Note | [Before](dev-native-bound-side.png) | [After](candidate-native-bound-side.png) |
| Fresh sidebar context | [dev](dev-fresh-side.png) | [Head](candidate-fresh-side.png) |
| Excerpt return link | [dev](dev-excerpt-source.png) | [Head](candidate-excerpt-source.png) |
| Ordinary plain paste | [dev](dev-plain-note.png) | [Head](candidate-plain-note.png) |

Independent Windows QA of the same head also covered [mouse selection of empty rows](blind-empty-rows.png), [right/center/left formula table after reopen](blind-aligned.png), [reopen following a 503](blind-503.png), and [reopen following offline retry](blind-offline.png).

独立 Windows 盲测与开发者对照验收使用同一固定分支头。表格的部分选区保留剪贴板中的原始空行和 Tab。笔记编辑器照旧将普通纯文本转换为段落，因此并不以笔记里的段落数量反推剪贴板中的空行数量。
