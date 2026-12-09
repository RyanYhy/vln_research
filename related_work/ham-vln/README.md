# HAM-VLN

下载与相关性核对：2026-10-22。建议在 NavGPT-3 之后优先精读。本页是书目与阅读建议，尚未完成 AGENTS.md 八条格式，不代替 `summary.md`。

- **标题**：HAM-VLN: Harnessing Hierarchical Agentic Memory for Zero-Shot Vision-and-Language Navigation
- **作者**：An Liu, Bingxi Liu, Hongyu Ding, Yixuan Jiang, Yaran Chen, Fulin Tang, Cong Leng, Hong Zhang, Jian Cheng
- **版本**：arXiv `2607.29600v1`，2026-07-31；查询时仅有 v1。使用 AAAI 模板不等于已接收。
- **论文**：[arXiv v1](https://arxiv.org/abs/2607.29600v1) · [英文 PDF](paper.pdf) · [幻觉翻译中文](paper_zh.pdf)
- **LaTeX**：[source/](source/)；方法 `sections/3_method.tex`，实验 `sections/4_experiments.tex`，消融 `tables/ablation.tex`。本次核对的原文与源码未找到论文自身的官方代码入口，未下载实现仓库。

## 为什么值得精读

NavGPT-3 在 Introduction 以 `hamvln2026` 引用其图记忆与回溯。HAM-VLN 的高层 MLLM 在一次决策中同时输出动作、语义记录和指令进度更新；近期画面留在有限窗口，旧经验按当前 subgoal 检索。回溯时保存放弃分支的理由，之后检索到相关地点才重新读到失败证据。

本项目加 History 后 `last_passed_number` 仍可全程为 0，值得对照：**哪些状态显式保存、进度变化依据什么证据、旧观察何时重新提供给模型**。这只是阅读价值，不代表图记忆已被证明能修复 passed；论文进度状态仍含模型判断，需要继续核对更新规则和实现。

## 建议阅读顺序

1. **§3.2**：近期画面、指令进度和持久图分别存什么；决策输出哪些字段真正写入下一步状态。
2. **§3.3**：当前未完成 subgoal 怎样形成检索查询；哪些历史能进入上下文。
3. **§3.4**：何时回溯、保存什么失败证据。失败记录供模型参考，不是永久禁行规则，也不直接改变检索分数。
4. **Table 4 / §4.4–4.5**：同一系统去掉图、换成完整原始历史、去掉失败记忆的消融，以及回溯的 episode 示例。

## 与本项目的边界

论文用全景 RGB、深度与位姿；轻量模型输出像素目标，再经三维投影和 fast-marching 局部规划执行。其接口比 VLM 直接选四动作更复杂。实验高层为 Gemini-3.1-Pro、视觉接地为 Qwen3.6-35B，另有本地检索编码器；“不额外调用模型维护记忆”不等于每个低层动作只有一次模型调用。

R2R-CE 等各用 100 条 `val_unseen` 子集、重复三次；SR 61.0±1.7 是该口径，不是完整 split。可先学结构化进度、失败证据和历史检索，本阶段不实现图、回溯控制器或局部规划器。本次未改 prompt、代码或实验。

## 归档状态

英文 v1 为 9 页；11 个 `.tex` 已归档，清洗前原文留为 `.tex.orig`。幻觉翻译显式 `2607.29600v1` 无文件，但基础编号 `2607.29600` 返回现成中文，已保存。查询时 arXiv 仅有 v1，译文标题和内容已核对；其下载入口不带版本号，不能据此推断以后新版本也一致。未提交翻译任务。

Zotero 主条目 `TCJBVRZY`，英文附件 `X83WCASP`，中文 `S5K9JQNB`；均导入 Zotero 文件存储，注明语言、v1 和中文 hjfy 来源，加入唯一 `VLN` 集合 `KGITY4XA`。四处文件对应关系与 SHA-256 见 [archive.json](archive.json)，项目与 Zotero 两份 PDF 哈希一致。
