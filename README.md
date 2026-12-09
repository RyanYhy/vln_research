# VLN 科研笔记

本仓库保存 VLN 研究的文档与交接材料：总纲、进度、假设讨论、文献精读、自建基线评测登记，以及其他论文的复现说明。

导航代码与原始跑次在旁边的 [`vln/`](../vln/)（GitHub：[`RyanYhy/vln_study`](https://github.com/RyanYhy/vln_study)），不在本仓库里。

## 从哪读起

1. [AGENTS.md](AGENTS.md) —— 目标、目录分工、硬规矩
2. [handoff.md](handoff.md) —— 当前进度与下一步
3. [用法.md](用法.md) —— 日常窗口怎么走
4. [研究方向_2026-10-26.md](研究方向_2026-10-26.md) —— 本次研究定位与候选假设

## 目录

| 路径 | 内容 |
|---|---|
| [related_work/](related_work/README.md) | 文献索引、精读 `summary.md`；本机另有 PDF / LaTeX，不上传 |
| [experiment/](experiment/README.md) | 其他论文的复现工作区说明；官方代码在各方法下的 `repo/`，不上传 |
| [复现/zeroshot_vlm_vln/](复现/zeroshot_vlm_vln/evaluation.md) | 自建零样本基线的评测规范与结果登记 |
| [brainstorm.md](brainstorm.md) | 问题和假设怎么讨论出来的 |
| [dataset.md](dataset.md) | R2R-CE / Matterport3D 路径说明 |

## 本仓库上传范围

只纳入 Markdown 笔记。下列内容留在本机，由 `.gitignore` 排除：

- `related_work/*/paper.pdf`、`paper_zh.pdf`、`source/`
- `experiment/*/repo/`（NavGPT-3、Three-Step Nav 等官方克隆）
- 权重与 `DataSet/`

官方仓库地址与 commit 写在各方法 README 里，例如 [experiment/navgpt3/README.md](experiment/navgpt3/README.md)、[experiment/three-step-nav/README.md](experiment/three-step-nav/README.md)。
