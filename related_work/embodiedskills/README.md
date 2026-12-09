# EmbodiedSkills（NavGPT-3 引用的 v1）

下载与相关性核对：2026-10-22。值得下载，当前先定向读验证、恢复和相关消融，优先级低于 HAM-VLN，不必马上全篇精读。本页尚未完成 AGENTS.md 八条格式，不代替 `summary.md`。

- **标题**：EmbodiedSkills: A Unified Framework for Orchestrating, Training, and Deploying VLA Agents
- **作者**：Wei Wang, Wenqiao Zhang, Yutong Lin, Yuqian Yuan, Tianwei Lin, Jinhao Mao, Zhenxuan Fan, Mingjian Gao, Yang Dai, Wentong Li, Zheqi Lv, Zheng Dong, Yingjie Niu, Jiaqi Zhu, Jun Xiao, Chao Li, Yueting Zhuang
- **版本**：arXiv `2609.01281v1`，2026-09-01，匹配用户给出的标题与 NavGPT-3 参考文献 `embodiedskills2026`。
- **论文**：[arXiv v1](https://arxiv.org/abs/2609.01281v1) · [英文 PDF](paper.pdf) · [幻觉翻译中文 v1](paper_zh.pdf)
- **LaTeX**：[source/](source/)；方法 `sections/3.methodology.tex`，训练 `sections/4.agentic_rl.tex`，实验 `sections/5.experiments.tex`，局限 `sections/6.limitations.tex`。未下载实现仓库。

## 注意版本差异

查询时最新版为 **2026-10-09 的 v2**，已改题为 *EmbodiedSkills: World Action Model-augmented Cascaded Skills for Vision-Language-Action Agent*，重点转向借助训练的世界动作模型，在冻结 VLA 的动作候选间预测后果、选择动作；方法结构与实验基准也明显变化，见 [v2](https://arxiv.org/abs/2609.01281v2)。

本目录英文、中文、LaTeX **全部是 v1**，用于理解 NavGPT-3 引用标题对应的验证、恢复机制；未下载 v2，不将两个版本描述或数字混写。以后若更新，保持同一 Zotero 主条目并明确附件版本。

## 为什么值得定向读

v1 将 Observe / Plan / Preflight / Execute / Verify / Recover 纳入同一循环。低层执行有限动作序列后，Verify 用**最新执行后的观察**评估当前 subgoal，再选择 Advance、Continue、Reobserve、Replan、Recover 或 Finish。局部 subgoal 判断与环境定义的整条任务成功分开。

对应本项目的问题：passed 变化依据什么证据？一次动作没有完成 sub-instruction 时，如何继续当前段，而不误切段或整条 STOP？可以学输入职责、状态输出和证据时序，但尚无证据说明迁到本项目就能修复 passed。

## 优先读什么

1. **§3.2、§3.4**：模型提案与执行前条件、结构合法性检查怎样区分。检查合法不等于语义正确。
2. **§3.5–3.6**：有限动作执行后取新观察，怎样选择继续、重新观察、重规划或恢复；核对验证的真实输入和标签依据。
3. **§5.5**：固定动作预算下去掉验证、去掉 subtask、每段只做一个 chunk 的消融。
4. **§6**：验证在遮挡、视觉歧义与不可见属性下仍可能失败，多次模型调用和重观察也增加延迟。

## 与本项目的边界

主要实验是 RoboTwin、LIBERO、RMBench 的机械臂操作，使用任务适配的低层 VLA，并讨论规划、调度等组件训练。它不是零样本 R2R-CE 导航基线，其成功率不能与本项目 SR / SPL 比较。学习重点是动作结束后提供什么验证证据、验证失败怎样进入下一次决策；不建议当前引入 VLA 训练、RL 或整套六阶段系统。本次未改实验。

## 归档状态

英文 v1 为 20 页；8 个 `.tex` 已归档，原文留为 `.tex.orig`。幻觉翻译显式 `2609.01281v1` 有现成中文，已保存并核对首页标题及版本入口，未提交新翻译任务。

Zotero 主条目 `GEALVVZD`，英文附件 `YXUZWB4B`，中文 `3ZAYKA7V`；均导入 Zotero 文件存储，注明语言、v1 和 hjfy 来源，作为用户指定的 NavGPT-3 关联参考加入唯一 `VLN` 集合 `KGITY4XA`，不新建分类。项目与 Zotero 的 PDF 哈希一致，见 [archive.json](archive.json)。
