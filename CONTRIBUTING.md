# Contributing Guide

本文档说明小组成员如何向文献仓库提交论文笔记。

## 提交流程

1. 选择论文的主领域，例如 `ENAV`、`VLN` 或 `FOUND`。
2. 复制 [`templates/paper-note-template.md`](templates/paper-note-template.md)。
3. 按命名规则创建文件：`YYYY_VENUE_FirstAuthor_ShortTitle.md`。
4. 填写元信息、摘要、方法、实验、局限和复现价值。
5. 在对应领域的 `README.md` 中添加一行索引。
6. 提交 Pull Request，并在 PR 描述中说明这篇论文为什么值得收录。

## Review 标准

Review 时优先看以下问题：

- 元信息是否完整，尤其是年份、venue、paper_url、code_url 和 open_source_status。
- 笔记是否用自己的话解释论文，而不是直接复制摘要。
- 是否说明任务设定、实验指标和可复现性。
- 是否把论文放入合适领域，并标注交叉领域。
- 是否对本组研究有明确启发或排除价值。

## 不建议的内容

- 只贴论文摘要，没有自己的分析。
- 只记录结果数字，不解释实验设置和指标。
- 不标注代码是否开源。
- 同一篇论文在多个目录重复维护全文笔记。
- 在公开仓库中写入服务器地址、账号、私有数据路径或未公开项目细节。
