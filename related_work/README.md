# related_work

本目录保存论文 PDF、LaTeX 源码、精读总结和跨论文比较。GitHub 实现及复现实验统一放在 [experiment/](../experiment/README.md)，按方法建目录；NavGPT-3 的工作区是 [experiment/navgpt3/](../experiment/navgpt3/README.md)。方法效果与费用比较见 [方法效果分类](方法效果分类_零样本与训练_API与开源.md)。

检索日期：2026-09-21（DeepXiv + arXiv）。优先精读前 5 篇的英文 PDF + LaTeX 已落在本目录。中文 PDF 只从幻觉翻译（[hjfy.top](https://hjfy.top/)）取**现成**文件到同目录 `paper_zh.pdf`；没有现成译文就不加、也不提交新翻译。其余条目的英文 PDF 默认仍不下载。需要再抓时用：

```bash
bash ~/.cursor/skills/research-workflow/scripts/fetch-paper.sh <arxiv-id> <目录名>
# 只补中文：
bash ~/.cursor/skills/research-workflow/scripts/fetch-hjfy-zh.sh <arxiv-id> related_work/<目录名>
```

2026-10-15 按用户点名补查 NavGPT-2 / NavGPT-3：两篇英文 PDF + LaTeX 源码已下载，书目信息见 [`navgpt-2/README.md`](navgpt-2/README.md)、[`navgpt-3/README.md`](navgpt-3/README.md)。用户随后手动下载幻觉翻译中文 v2，本窗口已从 `~/文档/` 复制到各目录的 `paper_zh.pdf`，并将两篇论文的英文、中文 v2 加入 Zotero。尚未按八条格式精读。Zotero 实际盘点与整理建议见 [`zotero管理.md`](zotero管理.md)。

2026-10-17 按用户点名新增 **NavJev**：英文 PDF、LaTeX 源码及幻觉翻译现成中文 PDF 已保存至 [`navjev/`](navjev/README.md)，中英 PDF 已作为同一主条目的附件导入 Zotero 的 `VLN` 集合，两边文件哈希一致。尚未八条精读。新增论文沿用项目与 Zotero 双份归档，细则见 [AGENTS.md](../AGENTS.md)「读论文的规矩」。

2026-10-17 按用户点名，用 **NavGPT-3 v2** 学习 VLN 实验指标与读表。已核对 LaTeX 主表、消融、子集审计、人类参考脚注与预算，完成 [`navgpt-3/summary.md`](navgpt-3/summary.md) 和[指标与读表指南](../experiment/navgpt3/论文实验读表指南_NavGPT3.md)。NavGPT-2 仍未八条精读；本次未运行论文系统、未改实验，也未改 Zotero 标签。

2026-10-17 按用户点名下载 **SpaceVLN v1 / LightZeroNav v2**：英文 PDF、LaTeX 源码和幻觉翻译现成中文均已保存，中英附件已导入 Zotero 的 `VLN` 集合（现 14 篇），两边哈希一致。**LightZeroNav 的现成中文实际是同编号旧版 EmergeNav v1；指定 v2 查询无现成中文，不能把该中文当成 v2。**此前 `emergenav` 索引条目已按 arXiv 最新 v2 标题改为 `lightzeronav`，同一编号不重复登记。详情见 [`spacevln/README.md`](spacevln/README.md)、[`lightzeronav/README.md`](lightzeronav/README.md)。本次仅检索归档，尚未八条精读。

2026-10-22 用户精读 NavGPT-3，点名核对其图记忆/回溯、验证/恢复引用：**HAM-VLN v1 建议优先精读；EmbodiedSkills v1 先定向读 §3.2–3.6、§5.5、§6**。两篇英文、LaTeX 和幻觉翻译现成中文均已归档，中英附件已入 Zotero 唯一 `VLN` 集合（现 16 篇），四个附件哈希一致。**EmbodiedSkills 最新 v2 已改题并改变研究重点，本次归档 NavGPT-3 引用标题对应的 v1，中英与源码一致。**阅读理由见 [`ham-vln/README.md`](ham-vln/README.md)、[`embodiedskills/README.md`](embodiedskills/README.md)。尚未完成两篇八条精读，未改实验。

2026-11-17 用户点名归档 **HSGM / MapGPT / Qwen-RobotNav**：英文 PDF（hjfy OSS 镜像，直连 arXiv 易超时截断）、LaTeX 源码，以及幻觉翻译现成中文；三篇中文当前均为 **5 页 preview**（`unlocked=false`，未提交解锁或新翻译）。中英附件已入 Zotero 唯一 `VLN` 集合（现 19 篇），项目/Zotero SHA-256 一致。书目见 [`hsgm/`](hsgm/README.md)、[`mapgpt/`](mapgpt/README.md)、[`qwen-robotnav/`](qwen-robotnav/README.md)。尚未八条精读，未改实验。

目录名建议与下表「目录」列一致。排序口径：**零样本 VLN-CE + 提示词 / 决策接口** 优先；有开源代码加分，没有也按相关度留下。

更长的中文笔记（已有、勿复制过来当第二份真相）：

`../vln/docs/VLN_Prompt_Engineering_Papers.md`

本项目对照：Habitat + R2R-CE，VLM API 逐步输出 `STOP` / `MOVE_FORWARD` / `TURN_LEFT` / `TURN_RIGHT`。已看见的失败是早停、从不 STOP、阶段 `arrived` 不触发、commit 步数被示例钉死。

精读后写 `related_work/<目录>/summary.md`，八条固定格式见 [AGENTS.md](../AGENTS.md)「读论文的规矩」。优先精读前 5 篇已有总结：[`opennav/summary.md`](opennav/summary.md)、[`ca-nav/summary.md`](ca-nav/summary.md)、[`c2nav/summary.md`](c2nav/summary.md)、[`three-step-nav/summary.md`](three-step-nav/summary.md)、[`lavira/summary.md`](lavira/summary.md)。

---

## 优先精读（相关度从高到低）

| 目录 | 论文 | arXiv | 代码 | 为何相关 |
|---|---|---|---|---|
| `opennav` | Open-Nav（ICRA 2025） | [2409.18794](https://arxiv.org/abs/2409.18794) | [GitHub](https://github.com/YanyuanQiao/Open-Nav) | VLN-CE + 时空 CoT prompt（指令理解 / 进度估计 / 决策）；开源 LLM。和本项目设定最近。**已下载**（含中文）→ [`opennav/`](opennav/)；精读总结 [`opennav/summary.md`](opennav/summary.md) |
| `ca-nav` | CA-Nav（TPAMI） | [2412.10137](https://arxiv.org/abs/2412.10137) | [GitHub](https://github.com/Chenkehan21/CA-Nav-code) | 子指令切换靠约束判定，不是靠模型口头说 arrived。直接对照 `eval_spatial_stages`。**已下载**（含中文）→ [`ca-nav/`](ca-nav/)；精读总结 [`ca-nav/summary.md`](ca-nav/summary.md) |
| `c2nav` | C²Nav | [2609.15142](https://arxiv.org/abs/2609.15142) | 未见开源 | 先比较、再承诺；限制 VLM 做不可逆 STOP / 进度判定。对照 `eval_spatial_commit_stop`。**已下载**（幻觉翻译无现成中文，不加）→ [`c2nav/`](c2nav/)；精读总结 [`c2nav/summary.md`](c2nav/summary.md) |
| `three-step-nav` | Three-Step Nav（AISTATS 2026） | [2604.26946](https://arxiv.org/abs/2604.26946) | [GitHub](https://github.com/ZoeyZheng0/3-step-Nav) | 针对早停和漂航：look forward / now / backward。对照早停与从不 STOP。**已下载**（含中文）→ [`three-step-nav/`](three-step-nav/)；精读总结 [`three-step-nav/summary.md`](three-step-nav/summary.md) |
| `lavira` | LaViRA（ICRA 2026） | [2510.19655](https://arxiv.org/abs/2510.19655) | [GitHub](https://github.com/NJU-R-L-Group-Embodied-Lab/lavira-code) | 语言规划 / 视觉接地 / 低层动作分层；不用训练 waypoint predictor；可用 Qwen-VL。**已下载**（含中文）→ [`lavira/`](lavira/)；精读总结 [`lavira/summary.md`](lavira/summary.md) |
| `vlmnav` | VLMnav | [2411.05755](https://arxiv.org/abs/2411.05755) | 未见开源 | 现成 VLM + 画面标注箭头的视觉 prompt，直接选动作。最像「只改 prompt、不训练」 |
| `lightzeronav` | LightZeroNav（v2；v1 题为 EmergeNav） | [2603.16947v2](https://arxiv.org/abs/2603.16947v2) | 本次未找到官方代码入口 | 开放 VLM、RGB、局部执行与全景阶段验证分开，无 waypoint predictor。**已下载英文 v2 + 源码、幻觉翻译旧版 EmergeNav v1 中文，均已入 Zotero** → [`lightzeronav/README.md`](lightzeronav/README.md)；中文版本与英文不同 |
| `spacevln` | SpaceVLN（2026，预印本） | [2606.08992v1](https://arxiv.org/abs/2606.08992v1) | [项目页](https://charles-donne.github.io/SpaceVLN/)（筹备中） | 零样本 VLN-CE；在线空间认知记忆、阶段进度与空间推理。需区分地图、传感器和执行接口。**已下载英文 v1、幻觉翻译中文与源码，已入 Zotero** → [`spacevln/README.md`](spacevln/README.md) |
| `ham-vln` | HAM-VLN（2026，预印本） | [2607.29600v1](https://arxiv.org/abs/2607.29600v1) | 原文与源码未找到官方代码入口 | NavGPT-3 图记忆/回溯引用；决策同时写进度与记忆，按 subgoal 检索历史和失败证据。100 条子集，还用深度、位姿和局部规划。**已归档中英 v1、LaTeX 并入 Zotero** → [`ham-vln/README.md`](ham-vln/README.md)；建议优先精读 |
| `smartway` | SmartWay（IROS 2025） | [2503.10069](https://arxiv.org/abs/2503.10069) | [GitHub](https://github.com/sxyxs/SmartWay-Code) | VLN-CE 上 history-aware prompt + 回退。注意它仍用 waypoint predictor |
| `navjev` | NavJev（2026，预印本） | [2609.34969](https://arxiv.org/abs/2609.34969) | [项目页](https://kai-sheng-caesar.github.io/NavJev/)；代码 coming soon | 零样本 VLN-CE；waypoint 几何 + BLIP 描述 + RAM 标签压成文字候选，维护区分候选的语义记忆，再用 Jev 选择。使用预训练 waypoint predictor；100 条 episode，不能与本项目四动作小样本直接比。**已下载 PDF（含幻觉翻译中文）+ 源码，已入 Zotero** → [`navjev/README.md`](navjev/README.md) |
| `mapgpt` | MapGPT（ACL 2024） | [2401.07314](https://arxiv.org/abs/2401.07314) | [GitHub](https://github.com/chen-judge/MapGPT) | 拓扑地图写进 prompt、多步规划。本仓库 costmap 线的出处。**已下载**（英文全文 + 中文 5 页预览 + 源码，已入 Zotero）→ [`mapgpt/README.md`](mapgpt/README.md) |
| `hsgm` | HSGM（2026，预印本） | [2606.00095](https://arxiv.org/abs/2606.00095) | [GitHub](https://github.com/Teacher-Tom/HSGM_public) | training-free；高层 VLM 规划 + 低层几何控制；分层语义–几何地图。对照 `v2_delegation` 的规划/执行拆分。**已下载**（英文全文 + 中文 5 页预览 + 源码，已入 Zotero）→ [`hsgm/README.md`](hsgm/README.md) |
| `navgpt` | NavGPT（AAAI） | [2305.16986](https://arxiv.org/abs/2305.16986) | [GitHub](https://github.com/GengzeZhou/NavGPT) | 零样本逐步推理、历史、子目标。本仓库 reason / subgoal 的出处 |

## 其次（零样本提示词，离当前 discrete API 主线稍远）

| 目录 | 论文 | arXiv | 代码 | 说明 |
|---|---|---|---|---|
| `fast-smartway` | Fast-SmartWay | [2511.00933](https://arxiv.org/abs/2511.00933) | 未见开源 | 不要全景、不要 waypoint；前视 RGB-D。观察设定更接近本项目 |
| `instructnav` | InstructNav（CoRL 2024） | [2406.04882](https://arxiv.org/abs/2406.04882) | [GitHub](https://github.com/LYX0501/InstructNav) | Dynamic Chain-of-Navigation + value map。规划链强，低层不是四动作 API |
| `ao-planner` | AO-Planner（AAAI） | [2407.05890](https://arxiv.org/abs/2407.05890) | [GitHub](https://github.com/chen-judge/AO-Planner) | 可通行区域画进图再 prompt（Visual Affordances Prompting） |
| `discussnav` | DiscussNav | [2309.11382](https://arxiv.org/abs/2309.11382) | [GitHub](https://github.com/LYX0501/DiscussNav) | 多角色讨论式 prompt |
| `topograph-prompt` | TopoGraph-and-VisitInfo Prompting | [2509.20499](https://arxiv.org/abs/2509.20499) | 未见开源 | 把拓扑和访问记录写进 prompt；VLN-CE 上明确做提示词系统 |
| `o2c-nav` | O2C-Nav | [2609.06476](https://arxiv.org/abs/2609.06476) | [GitHub](https://github.com/kkpsq/O2C-Nav-Code) | 每步只调一次 MLLM；waypoint 画在 RGB 上当视觉标记 |
| `himemvln` | HiMemVLN | [2603.14807](https://arxiv.org/abs/2603.14807) | [GitHub](https://github.com/lvkailin0118/HiMemVLN) | 开源模型 + 分层记忆，针对「导航失忆」 |
| `agenticnav` | AgenticNav | [2606.10577](https://arxiv.org/abs/2606.10577) | 未见开源 | 把动作 / 深度 / 记忆做成 tool-calling，而不是把历史全塞进 prompt |
| `gpt6-astra-vln` | GPT-6-Astra in a Navigation Workflow | [2609.20116](https://arxiv.org/abs/2609.20116) | 未见开源 | 观察–决策–执行的裸 API 循环；报告理解和走完之间的缝。设定很像本仓库 |
| `lvlm-action-space` | Following Route Instructions with LVLMs | [2508.02917](https://arxiv.org/abs/2508.02917) | [GitHub](https://github.com/Vebjorhk/masters-thesis-VLN) | 现成 LVLM、不改结构；对比低层四动作 vs 全景候选 |
| `pivot` | PIVOT | [2402.07872](https://arxiv.org/abs/2402.07872) | 未见本表收录仓库 | 迭代视觉 prompt。VLMnav 的前身手法，不是 VLN-CE 论文 |
| `gta` | GTA（One Agent to Guide Them All） | [2602.15400](https://arxiv.org/abs/2602.15400) | 未见开源 | 度量世界表示再交给 MLLM；R2R-CE 数字高，系统比纯 prompt 重 |
| `spatialgpt` | SpatialGPT（ACM MM 2025） | 无稳定 arXiv | [GitHub](https://github.com/nobodynovember/SpatialGPT) | 离散 R2R 上的空间 CoT + 结构化空间记忆 |

## 任务底座（必读，但不是方法）

| 目录 | 论文 | arXiv | 代码 | 说明 |
|---|---|---|---|---|
| `vln-ce` | VLN-CE | [2004.02857](https://arxiv.org/abs/2004.02857) | [GitHub](https://github.com/jacobkrantz/VLN-CE) | 连续 Habitat、R2R-CE、SR / SPL 等指标定义 |

## 对照、不是本项目方法

| 目录 | 论文 | arXiv | 代码 | 说明 |
|---|---|---|---|---|
| `streamvln` | StreamVLN | [2507.05240](https://arxiv.org/abs/2507.05240) | [GitHub](https://github.com/InternRobotics/StreamVLN) | 训练 Video-LLM。旧结果目录曾误用这个名字 |
| `navgpt-2` | NavGPT-2（ECCV 2024） | [2407.12366](https://arxiv.org/abs/2407.12366) | [GitHub](https://github.com/GengzeZhou/NavGPT-2) | 离散图导航；训练 Q-former / 视觉投影与导航策略，LLM 和视觉编码器冻结。**已下载 PDF（含中文）+ 源码，已入 Zotero** → [`navgpt-2/`](navgpt-2/) |
| `navgpt-3` | NavGPT-3（2026，预印本） | [2610.10787](https://arxiv.org/abs/2610.10787) | [GitHub](https://github.com/metacognitionai/NavGPT-3) · [项目页](https://metacognitionai.github.io/NavGPT3/) | VLN-CE；高层 Planner + 上下文 / 工具 / 执行反馈 + 训练过的 NavGPT VLA。可对照进度与停止判定；完整系统不属于本项目零样本 API 设定。**已下载 PDF（含中文）+ 源码，已入 Zotero** → [`navgpt-3/`](navgpt-3/)；[精读总结](navgpt-3/summary.md)，[实验读表指南](../experiment/navgpt3/论文实验读表指南_NavGPT3.md) |
| `qwen-robotnav` | Qwen-RobotNav（2026，技术报告） | [2606.18112](https://arxiv.org/abs/2606.18112) | [GitHub](https://github.com/QwenLM/Qwen-RobotNav) | 训练过的可扩展导航模型；官方暂无发布导航权重。放「训练过、权重未开放」对照。**已下载**（英文全文 + 中文 5 页预览 + 源码，已入 Zotero）→ [`qwen-robotnav/README.md`](qwen-robotnav/README.md) |
| `embodiedskills` | EmbodiedSkills（NavGPT-3 引用标题对应的 v1） | [2609.01281v1](https://arxiv.org/abs/2609.01281v1) | 本次未下载实现仓库 | 机械臂 VLA 框架；定向学执行后用新证据决定继续、推进、重观察、恢复。不是零样本 VLN 基线。**已归档中英 v1、LaTeX 并入 Zotero** → [`embodiedskills/README.md`](embodiedskills/README.md)。最新 v2 改题并转向世界动作模型辅助候选选择，勿混读 |
| `travel` | TRAVEL | [2502.07306](https://arxiv.org/abs/2502.07306) | 未见开源 | 训练免费，但假设已知拓扑图，和本项目在线逐步决策不同 |

---

每篇落地后应是：

```
related_work/<目录名>/
  paper.pdf
  paper_zh.pdf   # 仅当幻觉翻译已有现成中文 PDF
  source/
  summary.md     # 精读后按 AGENTS.md 八条写
```
