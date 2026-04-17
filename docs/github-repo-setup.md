# GitHub Repository Setup

本文档记录文献共享仓库在 GitHub 上的建议设置。

## 仓库基本信息

- Repository name: `embodied-ai-literature` 或 `ei-literature`
- Description: `Shared literature notes for embodied intelligence, embodied navigation, and related research.`
- Visibility: 小组内部协作初期建议使用 private；如果后续确认笔记内容均不包含内部项目细节，可再转为 public。
- Default branch: `main`

## 推荐开启的功能

- Issues: 用于提出待读论文、主题整理任务和复现需求。
- Pull Requests: 用于 review 每篇新增笔记。
- Discussions: 可选，用于开放式方向讨论；如果小组已经使用飞书/微信群，可以暂不开启。
- Wiki: 不建议开启，避免知识分散到两个系统。
文章内容统一维护在 Markdown 文件中。

## 分支与权限

- `main` 分支只接受 PR 合并。
- 至少 1 人 review 后再合并。
- 新成员可以从提交论文笔记开始熟悉流程。
- 维护者每月整理领域 README 和 taxonomy。

## Issue 标签建议

| Label | 用途 |
| --- | --- |
| `paper-to-read` | 候选待读论文 |
| `note-needed` | 需要补全文献笔记 |
| `area:ENAV` | 具身导航 |
| `area:VLN` | 视觉语言导航 |
| `area:FOUND` | 基础模型与具身智能 |
| `area:DATA` | 数据集与仿真器 |
| `area:EVAL` | 评测与 benchmark |
| `reproduction` | 复现相关 |
| `survey` | 综述或主题整理 |

## PR 模板建议

后续可以增加 `.github/pull_request_template.md`，要求提交者说明：

- 新增或修改了哪些论文笔记。
- 论文属于哪个主领域和哪些交叉领域。
- 是否有官方代码、项目主页和数据集。
- 这篇论文对小组研究的价值是什么。

## 是否公开论文和代码链接

建议公开记录论文链接、项目主页、官方代码和公开数据集链接。不要公开以下内容：

- 小组内部实验结论、未公开 idea、未发表项目细节。
- 服务器地址、账号、数据存储路径、私有 checkpoint 路径。
- 需要授权的数据或未公开资料的下载链接。

如果未来仓库设为 public，笔记中仍可以保留对本组研究的启发，但应避免写入尚未公开的具体技术路线和实验结果。
