# EI-group-paper

Shared literature notes for embodied intelligence, embodied navigation, and related research.

本仓库用于具身智能研究小组共同维护文献阅读笔记。核心目标不是简单堆论文列表，而是形成一个可检索、可比较、可复用的研究知识库，帮助成员快速了解具身导航及相关方向的研究脉络、经典方法、最新进展、开源资源和可复现性情况。

## 收录范围

优先收录与具身智能、具身导航和智能体在三维环境中感知、规划、交互、执行相关的论文，包括但不限于：

- Embodied Navigation: PointGoal Navigation、ObjectGoal Navigation、ImageGoal Navigation、Audio-Visual Navigation、Exploration、Semantic Navigation。
- Vision-and-Language Navigation: R2R、REVERIE、RxR、CVDN、SOON、VLN-CE、语言指令跟随与开放词表导航。
- Embodied Question Answering and Task Completion: EQA、TEACh、ALFRED、Habitat-Web、Mini-BEHAVIOR、长程任务规划。
- Embodied Manipulation: 机器人操作、视觉语言操作、移动操作、长程家务任务与 sim-to-real。
- Foundation Models for Embodied AI: VLM、LLM、World Model、policy learning、agent memory、tool use、multi-modal planning。
- Datasets and Simulators: Habitat、AI2-THOR、Matterport3D、HM3D、Gibson、Replica、ScanNet、RoboTHOR、BEHAVIOR、Open X-Embodiment。
- Evaluation and Benchmarking: 指标、评测协议、泛化、鲁棒性、闭环评估、真实机器人验证。
- Systems and Reproducibility: 训练框架、分布式实验、数据处理、复现实践、工程经验。

## 领域缩写

| 缩写 | 领域名称 | 主要内容 |
| --- | --- | --- |
| `ENAV` | Embodied Navigation | 点目标、物体目标、图像目标、语义导航、探索和地图构建 |
| `VLN` | Vision-and-Language Navigation | 视觉语言导航、指令跟随、跨模态 grounding、开放词表导航 |
| `ALFRED` | Embodied Task Completion | 家务任务、长程任务、EQA、TEACh、ALFRED 类任务 |
| `MANIP` | Embodied Manipulation | 机器人操作、移动操作、视觉语言操作和 sim-to-real |
| `FOUND` | Foundation Models for Embodied AI | VLM/LLM 驱动智能体、世界模型、记忆、规划和工具使用 |
| `DATA` | Datasets and Simulators | 数据集、仿真器、场景资产、标注协议和数据构建 |
| `EVAL` | Evaluation and Benchmarking | 评测指标、benchmark、泛化、鲁棒性和可复现性分析 |
| `SYS` | Systems and Reproducibility | 训练框架、工程实践、复现记录和实验基础设施 |

一篇论文可以只放在一个主领域目录中，并在笔记头部用 `secondary_areas` 标注交叉领域，避免重复维护多个版本。

## 会议与期刊范围

优先覆盖以下会议和期刊：

| 类别 | 名称 |
| --- | --- |
| AI / ML | NeurIPS, ICML, ICLR, AAAI, IJCAI, AISTATS |
| Computer Vision | CVPR, ICCV, ECCV, WACV, BMVC, TPAMI, IJCV |
| Robotics | CoRL, ICRA, IROS, RSS, RA-L, TRO, IJRR, T-RO |
| NLP / Multimodal | ACL, EMNLP, NAACL, COLING, TACL |
| Graphics / Simulation | SIGGRAPH, SIGGRAPH Asia, TOG |
| Systems / Data | MLSys, SIGMOD, VLDB, KDD, WWW, UIST, CHI, CSCW |

也可以收录 arXiv 预印本、技术报告和重要开源项目，但需要在笔记中明确 `venue_type` 和 `publication_status`。

## 年份范围

- 经典论文：不限年份，尤其是定义任务、数据集、仿真器、指标或代表性方法的论文。
- 系统性整理：优先覆盖 2017 年至今，因为 2017 年后具身 AI、Habitat、AI2-THOR、VLN 等方向快速形成主流 benchmark。
- 最新进展：重点追踪最近 3 年的顶会、期刊、arXiv 和开源项目。

## 开源链接要求

每篇笔记都应尽量记录以下链接：

- `paper_url`: 论文页面、arXiv、OpenReview 或出版方页面。
- `project_url`: 项目主页，没有则写 `N/A`。
- `code_url`: 官方代码仓库优先，没有则写 `N/A`；非官方复现需要标注。
- `dataset_url`: 相关数据集或 benchmark 页面，没有则写 `N/A`。
- `open_source_status`: 使用 `official-code`、`unofficial-code`、`no-code`、`dataset-only`、`unknown` 之一。

不要求所有论文都有开源代码，但不允许省略开源状态。这样后续做复现或调研时可以快速筛选。

## 推荐文件结构

```text
literature-repo/
├── README.md
├── CONTRIBUTING.md
├── docs/
│   ├── naming.md
│   └── taxonomy.md
├── templates/
│   └── paper-note-template.md
└── areas/
    ├── ENAV/
    │   └── README.md
    ├── VLN/
    │   └── README.md
    ├── ALFRED/
    │   └── README.md
    ├── MANIP/
    │   └── README.md
    ├── FOUND/
    │   └── README.md
    ├── DATA/
    │   └── README.md
    ├── EVAL/
    │   └── README.md
    └── SYS/
        └── README.md
```

单篇论文笔记建议放在主领域目录下，文件名采用：

```text
YYYY_VENUE_FirstAuthor_ShortTitle.md
```

示例：

```text
areas/VLN/2018_CVPR_Anderson_R2R.md
areas/ENAV/2020_CVPR_Chaplot_ObjectGoalNavigation.md
areas/FOUND/2023_arXiv_Driess_PaLM-E.md
```

## 笔记最小标准

每篇文献笔记至少包含：

- 元信息：标题、作者、年份、会议/期刊、领域、主题标签、论文链接、代码链接和开源状态。
- 一句话结论：这篇论文解决什么问题，核心贡献是什么。
- 问题设定：任务输入、输出、环境、智能体能力和评测方式。
- 方法概述：模型、训练数据、推理流程和关键设计。
- 实验与结果：数据集、指标、主要 baselines、结果是否显著。
- 优点与局限：适合本组研究借鉴的点，以及不能直接复用的风险。
- 复现价值：是否值得复现、需要哪些资源、预计难点。

## 维护节奏

- 每位成员阅读论文后提交一篇 Markdown 笔记。
- 组会分享前至少提前一天提交笔记，方便其他成员预读。
- 每月整理一次领域 README，把新增论文归入主题索引。
- 每季度更新一次 taxonomy，合并重复主题，补充新方向。

## 当前决策

本草案先采用“领域目录 + 单篇论文 Markdown 笔记 + 领域 README 索引”的轻量结构。它比数据库或网页系统更容易起步，也更适合通过 GitHub PR 做 review。等笔记规模超过约 300 篇后，再考虑自动生成网页、BibTeX 索引或检索数据库。
