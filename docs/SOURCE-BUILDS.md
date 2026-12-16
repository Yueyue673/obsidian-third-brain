# What changed in 0.4.0 / 0.4.0 变化与示例

[Install](GETTING-STARTED.md) · [中文上手](GETTING-STARTED.md#中文上手) · [Changelog](../CHANGELOG.md)

## English

### See what changed after a refresh

In a fresh test vault, create two Markdown notes in **Local excerpts** mode. Put both paragraphs below in `Sketch.md` and only the first paragraph in `Copies/Brush.md`. This is a synthetic example.

```text
A shared observation about the pressure of a brush.

A distinct observation about the grain of the paper.
```

1. **Refresh notes**. The shared passage has two sources. Search for `pressure` and check both quotations.
2. Replace the passage in `Copies/Brush.md` with `A separate study of the colour of ink.` and refresh. The shared fragment now has one source. Its evidence changed, so the panel counts one update and one addition. The paper-grain fragment keeps its original date.
3. Refresh again without edits. The panel says **No fragment changes**.

Counts compare indexed fragments, including their source revisions. A changed ID counts as one removal and one addition. Removal from the index does not delete the note. Counts appear only after success and clear on the next search or refresh. A change in extraction policy or generation settings can rebuild the index and renew dates even when records match. Counts do not measure model calls, rewritten files or the quality of a change.

### Keep the conditions with the passage

Local excerpts preserve complete local paragraphs and nested list groups with their full ancestor `#`–`######` headings, up to 16,384 UTF-16 code units for the combined context, so a matching ending is not detached from opening or heading-only conditions. Different heading contexts stay separate when body text matches. Each heading and body has its own verified quotation; the displayed context is assembled, not one contiguous quote. An oversized group blocks the whole refresh with guidance; review a copy without dropping conditions/examples, then retry explicitly. This is structural preservation, not automatic semantic atomicity. AI chunking is unchanged. See [Testing status](VERIFICATION.md).

Unordered direct children under a one-line list parent ending in `:` or `：` can yield focused excerpts, without requiring `Example:` or `Condition:` labels. The complete parent and shared restrictions remain with the point; omitted siblings appear under **Same-list source context** without another click. Groups with more than 16 points, numbered/standard checklist groups and ambiguous structures remain whole rather than multiplying context or guessing independence. Compare this conservatively retained original text before reusing the point; the plugin has not inferred which siblings are necessary. This context does not turn sibling words into a direct search match.

Local excerpts also keep an immediately preceding paragraph ending in `:` or `：` with every root item of its list. Blank lines are allowed; intervening prose, headings, code/hidden boundaries and Canvas nodes end that scope. This preserves explicit introductions, not implied conditions from arbitrary earlier text. The introduction shares the same size/quotation bounds and has its own exact source evidence; AI processing is unchanged.

Local excerpts also retain immediately following, same-indent list items explicitly labelled `Example:`, `Examples:`, `Counterexample:`, `Counterexamples:`, `例子：`, `示例：` or `反例：` with the preceding point, including their descendants. Unlabelled next points remain separate. This preserves literal adjacent example context, not implied references or all Markdown formatting; the same size/evidence bounds apply. AI processing is unchanged.

Source labels use the existing restricted plain-text grammar (letters/numbers, spaces, underscores, plus signs and dashes), not arbitrary YAML values. A quoted unsupported value such as `"inlet, then outlet"` is ignored whole rather than turned into two properties; neighboring supported values remain available. A normal local **Refresh notes** repairs previously parsed explicit labels and their generated links. AI generation settings are unchanged: this does not re-edit cached AI interpretations. Only single-line scalar/list entries are supported, not a general YAML schema.

### Cancelling a refresh

Cancelling a note refresh also pauses automatic updates for the current plugin session. With a daily/weekly schedule, the panel keeps a pause reminder visible after searching or reopening it. A successful manual **Refresh notes**, or reloading the plugin, resumes them. Searches and settings saves do not undo this pause; cancelling a search does not pause maintenance.

The idea box now shows the search shortcut: Ctrl + Enter (Command + Enter on Mac).

## 中文

### 试试一次只变一条的更新

在空测试库里选「本地摘录」。新建两篇 Markdown 笔记，把下面两段都写进 `Sketch.md`，在 `Copies/Brush.md` 里只放第一段。这是自编示例。

```text
A shared observation about the pressure of a brush.

A distinct observation about the grain of the paper.
```

1. 点「更新笔记」，搜索 `pressure`。说笔压的那段有两份出处，可以逐条核对。
2. 把 `Copies/Brush.md` 里的文字换成 `A separate study of the colour of ink.`，再更新。笔压片段只剩一份出处，文字相同也算更新；谈墨色的新段落记为新增。另一段讲纸张纹理，内容和出处都没变，保留原日期。
3. 不改笔记，再更新一次。面板会显示「片段无变化」。

统计按片段标识比较，也核对来源版本。标识改变会记为移出一条、新增一条；移出索引不会删除原笔记。只有更新成功才显示统计，下次搜索或更新时清除。更换提炼规则或生成设置时会重新处理，记录相同也可能重置日期。数字不代表模型调用次数、文件写入量或内容质量。

### 让摘录带上适用条件

本地摘录会完整保留段落、嵌套列表组及其各级 `#`–`######` 标题，合计最多 16,384 个 UTF-16 代码单元，避免末尾命中丢掉开头或仅写在标题里的条件。正文相同但标题语境不同会保留为不同片段；标题与正文分别核验引文，显示时组合，不伪造一段连续原文。超限会阻止本轮更新并给出提示；请先在副本中检查，保留条件和例子，再明确重试。这是结构保留，不代表已自动拆成语义原子观点；AI 分块不变。详见[测试记录](VERIFICATION.md)。

单行列表父项以 `:` 或 `：` 结尾时，其直接无序子项可生成聚焦摘录，不必先补写「例子：」「条件：」标签。完整父项和共同限制仍随要点保留，其余同组原文直接显示在「同组原文语境」下，无需另点展开。超过 16 个要点的组、编号／标准复选清单和结构含糊的列表仍整组保留，避免大量重复语境或猜测独立性。复用要点前请对照这些保守保留的同组原文；插件未推断哪些条目是必要前提，也不会把语境里的词算成该要点的直接搜索命中。

本地摘录也会把紧邻列表、以 `:` 或 `：` 结尾的完整前导段落带到每个顶层条目里，中间允许空行。普通正文、新标题、代码／隐藏内容边界和 Canvas 节点会结束这段语境；不会猜测更早文字里的隐含条件。前导段落有自己的精确出处，并计入相同的长度和引文上限；AI 处理不变。

本地摘录会把紧跟一个要点、同级且明确以「例子：」「示例：」「反例：」或英文 `Example:`／`Examples:`／`Counterexample:`／`Counterexamples:` 开头的列表项及其子项一并保留。后面没有这些标记的新要点仍单独成片。这只保留相邻、明确标记的例子语境，不推断隐含指代或覆盖所有 Markdown 格式；长度／引文上限、AI 处理不变。

来源属性沿用受限的纯文本规则（文字、数字、空格、下划线、加号和连字符），不接受任意 YAML 内容。插件会整体忽略 `"inlet, then outlet"` 这类含不支持标点的值，不再拆成两个用户未声明的属性；旁边合法的值仍可使用。本地模式正常「更新笔记」即可修正旧解析属性及生成链接，不重置生成设置，也不会重新提炼已有 AI 缓存。仅支持单行标量／列表条目，不是完整 YAML 解析器。

### 取消更新

取消笔记更新后，本次插件运行期间的自动更新也会暂停。使用每日或每周更新时，继续搜索或重开面板，仍能看到暂停提示。手动「更新笔记」成功，或重新加载插件后恢复。搜索和保存设置不会解除暂停；取消搜索不影响自动更新。

想法输入框下方会提示搜索快捷键 Ctrl + Enter（Mac 上为 Command + Enter）。
