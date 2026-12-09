# VLN 项目：研究目标与工作约定

已有实现是在 Habitat + R2R-CE 上用视觉语言模型 API 逐步决策，研究 prompt、多模态上下文和子指令进度，不训练导航策略。已有实现与下一步研究候选要分开描述。

**当前目标（2026-10-26）：用户已精读 NavGPT-3，希望优先验证有机会支持论文的研究假设；资源有限，可申请单张4090，不希望以训练大型模型为主要路线，观测暂按 RGB-D＋位姿讨论。助手提出“与当前指令有关、具有几何证据的状态变化触发高层复核”作为候选，用户尚未确定采用。完整思路与待定项见 [研究方向_2026-10-26.md](研究方向_2026-10-26.md)。**

已有进度：`v1_subinstruction` 已跑 episode 1–3 及固定诊断集，passed 几乎不动；`new_baseline` 50 条分析为 SR12%、OSR18%。NavGPT-3 官方代码已下载，未安装依赖、下载权重或运行复现。尚未指定投稿会议 / 期刊。不能把候选方案或讨论算成已实现工作。

---

日常窗口和点名 grill 怎么走，见 **[用法.md](用法.md)**。

## 你（Agent）每次进来先读什么

1. **本文件** —— 在做什么、目录怎么分、硬规矩
2. **[handoff.md](handoff.md)** —— 上一个窗口做到哪了、下一步是什么
3. **[研究方向_2026-10-26.md](研究方向_2026-10-26.md)** —— 首次接手、讨论定位或研究方向时读；区分用户确认与助手建议
4. **[用法.md](用法.md)** —— 首次接手时读，了解论文、实验、结果分析和交接的一整套流程
5. 要动自建基线实验，再读 [复现/zeroshot_vlm_vln/results.md](复现/zeroshot_vlm_vln/results.md) 和 [复现/zeroshot_vlm_vln/evaluation.md](复现/zeroshot_vlm_vln/evaluation.md)；要做论文复现，读 [experiment/README.md](experiment/README.md) 和对应方法目录的 README

**不要读完整个仓库再开始。** 上下文很贵，按需读。原始跑次不要整目录塞进上下文。

---

## 目录分工

本目录（`vln_research/`）保存科研文档和 related work 的独立复现工作区。自建零样本导航项目的实现与原始跑次在 `../vln/`；其他论文的 GitHub 实现和复现实验按方法放在 `experiment/<方法>/`。

| 路径 | 是什么 | 什么时候看 |
|---|---|---|
| 本目录 `AGENTS.md` | 项目总纲 | 每个新窗口第一个读 |
| [用法.md](用法.md) | 日常窗口 / grill 窗口怎么走 | 不清楚工作流时 |
| [handoff.md](handoff.md) | 进度交接 | **每次都读**；窗口结束前更新 |
| [brainstorm.md](brainstorm.md) | 问题和假设怎么聊出来的（倒序） | 想不通为什么这么设计时 |
| [研究方向_2026-10-26.md](研究方向_2026-10-26.md) | NavGPT-3 对照、用户偏好、候选假设、验证与否定条件 | 接手本次研究定位讨论时 |
| [related_work/](related_work/) | 文献索引、PDF、LaTeX 源码、精读总结与跨论文比较 | 要引用、要对比方法时 |
| [experiment/](experiment/README.md) | 其他 related work 的 GitHub 实现、复现笔记、配置与结果；每篇一个目录 | 下载实现、读代码、复现论文时 |
| [experiment/navgpt3/](experiment/navgpt3/README.md) | NavGPT-3 复现工作区；官方 GitHub 代码在 `repo/` | 读 NavGPT-3 实现或准备推理验证时 |
| [复现/](复现/README.md) | 自建零样本基线的说明、评测规范与结果登记 | 要确认本项目方法与测评记录时 |
| [复现/zeroshot_vlm_vln/evaluation.md](复现/zeroshot_vlm_vln/evaluation.md) | 标准化测评：数据、指标、可视化写死 | 跑任何一版之前 |
| [复现/zeroshot_vlm_vln/results.md](复现/zeroshot_vlm_vln/results.md) | 每一版实验一行，不覆盖不删 | 跑完追加；看趋势时读 |
| [dataset.md](dataset.md) | R2R-CE / Matterport3D 路径与 split | 动数据、选 episode 时 |
| `../vln/topics/<id>/` | 策略 `policy.py` + 入口 `run.py` + 原始跑次 `results/` | 改 prompt、跑实验 |
| `../vln/probes/<名字>/` | 单项判断的离线诊断（非导航跑次，不出 SR） | 测呈现/传感器/判断能力时 |
| `../vln/src/` | Habitat 循环、评测、共享基础设施 | 改评测循环时（本阶段默认别改） |
| `../vln/docs/analyses/` | 读完跑次之后的结论 | 写失败机制、给下一步建议 |
| `../vln/docs/EXPERIMENTS.md` | topic 入口与旧结果对照 | 找怎么跑 |
| `../lq_nav/` | 更早的代码原型 | 只在追溯原型时 |

自建基线在 `../vln/` 跑；论文复现按 `experiment/<方法>/README.md` 的说明在对应独立仓库中操作。`related_work/<方法>/source/` 是论文 LaTeX，`experiment/<方法>/repo/` 是 GitHub 实现，不要混用。公共数据按原路径引用，避免复制已有场景和原始跑次。

---

## 读论文的规矩

文献清单见 [related_work/README.md](related_work/README.md)。更长的笔记在 `../vln/docs/VLN_Prompt_Engineering_Papers.md`。

以后用 `~/.cursor/skills/research-workflow/scripts/fetch-paper.sh` 抓的文献会落在 `related_work/<目录名>/paper.pdf` + `source/`。中文 PDF 只从幻觉翻译（[hjfy.top](https://hjfy.top/)）取现成文件，另存同目录 `paper_zh.pdf`：

1. 查 `/api/arxivFiles/<arxiv-id>`，有 `zhCN` 就立刻下载。
2. **没有现成译文就不加**，不提交新翻译任务，也不自己生成中文 PDF。只补已有中文时跑 `scripts/fetch-hjfy-zh.sh`。

**新增论文要同时归档到项目和 Zotero**（用户于 2026-10-17 再次确认）：项目保留英文 `paper.pdf`、LaTeX `source/` 和已有的中文 `paper_zh.pdf`；Zotero 一篇论文只建一个主条目，中英 PDF 作为其子附件导入 Zotero 存储，注明语言、版本和中文来源，并加入唯一的 `VLN` 集合，不新建方法子分类。先查重，导入后核对集合、附件及文件哈希；更新 [related_work/README.md](related_work/README.md)、[related_work/zotero管理.md](related_work/zotero管理.md) 和 handoff。正式精读总结仍以项目 `summary.md` 为准。

按要问什么选文件：

- 泛读（讲了什么、什么方法）→ `paper.pdf`；有中文时可用 `paper_zh.pdf`
- 细查（表里的数、公式、引用）→ `source/*.tex`
- 看图 → 只能英文 `paper.pdf`

精读一篇之后，在 `related_work/<目录>/summary.md` 写八条（不要只放在聊天里，也不要写进 `vln/docs/VLN_Prompt_Engineering_Papers.md`）：

1. **最精炼总结** —— 三四句说清这篇实际在干什么、决策接口是什么、零样本覆盖到哪；放在「真实输入与输出」上面
2. **真实输入与输出** —— 简洁版最上方先写系统**总输入**、**总输出**，下面才是各模块表（模块 / 是否训练 / 输入 / 输出）；再分模块写细节。术语（热力图、NMS 等）在首次出现的模块里解释。不要用论文标题代替接口
3. **流程描述** —— 一条 episode 怎么循环、一步里谁把什么交给谁（条目 + mermaid）。后面补一个**单步具体例子**（instruction → 分解 → K 个点 → 文字观察 → 进度 → 选点）。论文没有逐步日志就标明是按方法重建的示意，数字不要写成实验结果。不要只复述 overview 图注
4. **拆包装：相对市面主流特别在哪** —— 先归入已有范式（有监督 VLN-CE / 微调 VLM / 零样本 LLM 选点 / …），再写真正不一样的工程或算法选择
5. **拆包装：真实创新点** —— 哪些是可核对的贡献，哪些是零样本、CoT、连续环境等包装句
6. **对比本项目实验** —— 与 `eval_spatial` 及已跑变体的相同 / 不同；数字口径能否比
7. **值得学到本项目的** —— 能迁的职责切分或失败教训；明确不学、本阶段不实现的
8. **方法详细解释** —— 实现细节、prompt 原文、表里的数；接口和串接已在前面的不要再复述一遍。以 `source/*.tex` 为准

默认 **不下载其余条目的英文 PDF**。优先精读前 5 篇（Open-Nav、CA-Nav、C²Nav、Three-Step Nav、LaViRA）已经下到 `related_work/<目录>/`，并进了本机 Zotero。用户点名再抓后面的。

---

## 硬规矩

1. **不要自己发明术语。**解释工作时用领域里已有的词：VLN、VLN-CE、R2R、Habitat、Matterport3D、instruction、episode、val_unseen、success rate (SR)、SPL、navigation error (NE)、Oracle Success、success radius、zero-shot、VLM、prompt、discrete action（`STOP` / `MOVE_FORWARD` / `TURN_LEFT` / `TURN_RIGHT`）。用户在 brainstorm 里写过的「节点」对照先放着，未定义清楚前不要写进 prompt 或代码。
2. **改实验之前先说你要改什么、为什么。**不要直接动手跑。
3. **每版实验都要有名字。**新实验用 `vN_改动`，历史 topic 名不改写。见 [复现/zeroshot_vlm_vln/results.md](复现/zeroshot_vlm_vln/results.md)。不许出现 `test2` / `final_v2_new`。
4. **跑完必须走标准化测评。**自建基线见 [复现/zeroshot_vlm_vln/evaluation.md](复现/zeroshot_vlm_vln/evaluation.md)，不要临时挑指标。论文复现遵循对应官方协议并记录实际配置，不能直接套用自建基线的 50 步预算。
5. **自建基线原始跑次留在 `vln/topics/<id>/results/<run_id>/`。**分析 markdown 写到 `vln/docs/analyses/`，并更新那里的 `README.md` 索引。其他论文的复现材料归入 `experiment/<方法>/`，原始输出遵循该仓库配置并在方法 README 说明位置。不要迁移或改写已有原始跑次。
6. **窗口快满了跟用户说，更新 handoff。**不要硬撑到被截断。
7. **保护已有基线：** `v1_subinstruction` 已跑 episode 1–3，以及诊断集 4/5/8/10–12/16–18，不再因原文对不上退回 `eval_spatial`。维护这版实验时，不改 `eval_spatial`、`src/evaluator.py`，不插入局部规划器；prompt 用 sub-instruction 和 passed。这个限制来自既有实验的隔离要求，不禁止讨论新方向；用户后续明确授权新实验时，在新版本落实，不反复请求已经获得的授权。
8. **研究状态要写准。** 用户已确认的目标、助手提出的假设、代码已实现的行为、实测结果分开记录。最新用户指令优先；本次仅归档讨论，不自动启动模型调用或新框架实现。
