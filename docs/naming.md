# Naming Rules

## 文件名

单篇论文笔记采用：

```text
YYYY_VENUE_FirstAuthor_ShortTitle.md
```

示例：

```text
2018_CVPR_Anderson_R2R.md
2023_arXiv_Driess_PaLM-E.md
2024_ICLR_Author_OpenVocabularyNavigation.md
```

规则：

- `YYYY` 使用论文正式发表年份；arXiv 论文使用首次公开年份。
- `VENUE` 使用会议、期刊或 `arXiv`。
- `FirstAuthor` 使用第一作者姓氏，首字母大写。
- `ShortTitle` 用 2-6 个英文单词压缩标题，去掉空格和特殊字符。
- 文件名使用 ASCII，避免中文、空格和标点。

## 领域目录

主领域目录使用固定缩写：

```text
ENAV, VLN, ALFRED, MANIP, FOUND, DATA, EVAL, SYS
```

若论文跨多个领域，只在主领域保存全文笔记，在 front matter 的 `secondary_areas` 中标注其他领域。

## 标签

`topics` 建议使用小写短语，例如：

```text
object-goal-navigation
semantic-map
instruction-following
open-vocabulary
habitat
sim-to-real
llm-planning
```

同义标签需要在 [`taxonomy.md`](taxonomy.md) 中统一。
