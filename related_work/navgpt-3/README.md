# NavGPT-3

检索与下载：2026-10-15。2026-10-17 已依据本地 v2 LaTeX 完成[八条格式精读](summary.md)，并以实验表编写[指标与读表指南](../../experiment/navgpt3/论文实验读表指南_NavGPT3.md)。本页保留书目信息与归档状态；未独立运行复现。

- **标题**：NavGPT-3: Harnessing Context in a Hierarchical Navigation Runtime
- **作者**：Gengze Zhou, Yicong Hong, Jiazhao Zhang, Xunyi Zhao, Jian Zhou, Zixing Lei, Zun Wang, Chongyang Zhao, Xionghui Chen, Stephen Gould, Anton van den Hengel, Qi Wu
- **发表状态**：arXiv 预印本；首次提交 2026-10-07，当前 v2 更新于 2026-10-12。arXiv 页面未注明会议接收。
- **论文**：[arXiv v2](https://arxiv.org/abs/2610.10787v2) · [在线 PDF](https://arxiv.org/pdf/2610.10787v2) · [本地 PDF](paper.pdf)
- **官方资源**：[项目页](https://metacognitionai.github.io/NavGPT3/) · [代码](https://github.com/metacognitionai/NavGPT-3) · [8B 权重](https://huggingface.co/Metacognition-AI/NavGPT3-8B)
- **论文 LaTeX 源码**：[source/](source/)；方法在 `source/Section/Method.tex`，实验在 `source/Section/Experiment.tex`，接口说明在 `source/Section/Appendix/AppendixA_NavigationInterface.tex`。
- **GitHub 实现与复现工作区**：[experiment/navgpt3/](../../experiment/navgpt3/README.md)；官方仓库放在该目录的 `repo/`，复现准备与代码阅读材料也归入该工作区。

## 与本项目的关系

研究 R2R-CE / RxR-CE 上的分层导航：Planner 通过观测、空间工具、持久状态与执行反馈组织推理，可把指令交给训练过的 NavGPT VLA 执行。VLA 停止只结束这次委托，整条任务是否完成由 Planner 决定。依据：[官方项目页](https://metacognitionai.github.io/NavGPT3/)、[官方代码说明](https://github.com/metacognitionai/NavGPT-3)。

对当前 `v1_subinstruction` 的阅读价值：上下文怎样组织、执行后返回什么证据、局部动作结束与 episode 结束怎样区分。完整系统包含训练过的动作策略，不能归入本项目的零样本 VLM API 四动作设定；阅读结论与数字边界见 [summary.md](summary.md)，本阶段不因读论文引入训练策略、地图工具或局部规划器。

官方仓库当前说明已提供 VLA 推理、harness 和仿真评测代码，ZEOS 实机部署与线程管理代码计划另行发布，不能把所有 runtime 功能视为已公开实现。

## 文件状态

英文 PDF（36 页）及 LaTeX 源码已保存；`.tex.orig` 保留脚本清洗前原文。

2026-10-15：用户手动从幻觉翻译下载 `~/文档/2610.10787v2_zh-Hans.pdf`，已复制为 [`paper_zh.pdf`](paper_zh.pdf)，原文件保留。已核对首页标题、arXiv v2 编号与 SHA-256 一致。

Zotero 主条目：`SWI8GY2M`。英文 v2 附件：`SA8K8UKA`；中文 v2 附件：`NBP3YZB2`。附件标题分别为 `English PDF (arXiv v2)` 与 `Chinese PDF (hjfy, arXiv v2)`，均为 Zotero 管理的文件副本。归档时标签：`vln-research`、`待精读`、`训练方法对照`；2026-10-17 完成项目精读文件，本次未改 Zotero 标签。

本次按 v2 归档；搜索摘要可能仍是 v1，后续引用数值应查本地 v2 源码。
