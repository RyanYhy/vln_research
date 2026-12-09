# VLN-CE 方法效果分类：导航训练、模型开放与推理费用

核对日期：2026-10-17。用途：给阅读论文实验表建立参照，补充[指标读表指南](../experiment/navgpt3/论文实验读表指南_NavGPT3.md)。以下是原论文自报的代表结果，包含预印本，不是独立复现、排行榜全量统计或“行业平均准确率”。只比较连续环境，离散 R2R 不放入同一表。

## 分类口径

- **零样本**：本次方法没有针对导航任务训练/微调决策模型。基础模型本来经过预训练；这不保证其训练数据从未包含导航内容。若辅助 waypoint predictor 训练过，仍要单独注明。
- **训练过的**：导航策略/VLA 接受了导航数据训练。冻结 API Planner 配合训练 VLA 的系统也属于这一类，不能因为 Planner 冻结就将整个系统写成纯零样本。
- **开放权重**：确认对应模型权重可以下载。模型名称包含 Qwen 不足以证明导航权重开放。
- **费用**：开放权重不等于便宜；122B+35B 本地部署与 4B 模型的资源需求不同。API 也不等于昂贵。优先引用论文每 episode 推理费用，并注明计价与样本口径；没有费用记录就不擅自称为低成本。

所有 SR / SPL / OSR / nDTW 在表中使用百分数形式，例如 SPL 32.0 等于原始量纲 0.32。NE 用米。不同论文的 100 条任务未必相同；在同一论文固定系统内换模型，才更接近模型能力对照。

## 1. 零样本 + 开放权重

下表均为 R2R-CE val_unseen，完整与子集明确分开。

| 方法 | 决策模型 | 样本口径 | SR ↑ | SPL ↑ | 重要条件 |
|---|---|---|---:|---:|---|
| LightZeroNav | Qwen3-VL-4B | 100 条，3 次均值±标准差 | 27.0±3.0 | 18.0±2.0 | RGB；执行用前视、过渡用全景；无学习 waypoint |
| LightZeroNav | Qwen3-VL-8B | 同上 | 30.0±2.0 | 20.0±2.0 | 同上 |
| LightZeroNav | Qwen3-VL-32B | 同上 | 38.0±1.0 | 22.0±1.0 | 同上 |
| C²Nav | Qwen3-VL-8B-Instruct | OpenNav_R2R-CE_100 | 31.0 | 16.7 | RGB-D、里程计、几何控制 |
| C²Nav | Qwen3-VL-32B | 同上 | 39.0 | 23.5 | 同上 |
| AgenticNav v3 | Qwen3.8-27B | 100 条 | 48.0 | 33.57 | RGB-D、多视角、深度/动作/回忆工具、BEV |
| SpaceVLN | Qwen3.5-122B-A10B + 35B-A3B | 完整 1,839 条 | 48.9 | 32.0 | RGB-D、位姿、在线地图、检测/分割、规划时全景 |

依据：[LightZeroNav v2 Table I](https://arxiv.org/html/2603.16947v2)、[C²Nav](https://arxiv.org/abs/2609.15142)（本地 `related_work/c2nav/source/main.tex`）、[AgenticNav v3 Table II](https://arxiv.org/html/2606.10577v3)、[SpaceVLN v1 Table 1](https://arxiv.org/html/2606.08992v1)。Qwen3.8-27B 权重见[官方模型页](https://huggingface.co/Qwen/Qwen3.8-27B)。

判断：这些代表结果中，4B/8B 零样本模型约 27–31% SR，较大开放模型约 38–49%。不能从这个样本推断所有开放模型上限，也不能将 122B+35B 的资源需求称为“小模型成本”。

## 2. 零样本 + 旗舰 API，以及费用未知的闭源 API

| 方法 | 模型 | 样本口径 | SR ↑ | SPL ↑ |
|---|---|---|---:|---:|
| C²Nav | GPT-5.5 | 100 条 | 44.0 | 29.0 |
| AgenticNav v3 | GPT-5.5 | 100 条 | 55.0 | 48.41 |
| AgenticNav v3 | Gemini-2.5-Pro | 相同 100 条 | 58.0 | 42.91 |
| AgenticNav v3 | Gemini-3.7-Flash | 相同 100 条 | 76.0 | 66.50 |
| GPT-6-Astra 导航技术报告 | GPT-6-Astra，ultra | 固定 100 条，3 次均值±标准差 | 81.3±2.5 | 71.5±1.7 |
| NavGPT-3 工具消融，移除 VLA | GPT-6 Astra + Basic + Map + Backtrack | 100 条消融 | 83.0 | 69.04 |

依据：[C²Nav](https://arxiv.org/abs/2609.15142)、[AgenticNav v3 Table II](https://arxiv.org/html/2606.10577v3)、[GPT-6-Astra 技术报告 v2 Table 1](https://arxiv.org/html/2609.29861v2)、[NavGPT-3 v2 Table 3](https://arxiv.org/html/2610.10787v2)（本地 `Tables/tab_planner_tools.tex`）。

**本表的 76–83% 都是子集结果，不能写成完整 val_unseen 达到该值。** 技术报告仅用单目 RGB 和原始动作；AgenticNav 有 RGB-D 与工具。这些数字并非统一传感器和统一控制器比较。Gemini-3.7-Flash 在所查表中未给出每 episode 费用，因此保留为“闭源 API、费用未核实”，不因 Flash 名称就认定低价。

同框架的两个可比结论：C²Nav 的 8B→32B→GPT-5.5 为 31→39→44% SR；AgenticNav 的 Qwen3.8-27B→GPT-5.5→Gemini-2.5-Pro→Gemini-3.7-Flash 为 48→55→58→76%。不能由此推断任意 GPT 都高于任意开放模型，也不能拿 C²Nav 的 GPT44 与 AgenticNav 的 Qwen48 直接证明模型强弱。

## 3. 零样本 + 有实际费用记录的经济 API

SpaceVLN Table 7 的同框架模型部署对照，主设置为完整 R2R-CE val_unseen（论文没有为此表另列更小子集；未独立核对 episode 清单）：

| Planner / Executor | SR ↑ | SPL ↑ | 每 episode 推理费用（USD） | 部署 |
|---|---:|---:|---:|---|
| Qwen3-VL-Plus / Qwen3-VL-Flash | 40.3 | 未报告 | 0.028 | API |
| Qwen3.5-Plus / Qwen3.5-Flash | 53.3 | 34.5 | 0.010 | API |
| Kimi K2.5 | 50.4 | 未报告 | 0.092 | API |
| Qwen3.5-122B-A10B / 35B-A3B | 48.9 | 32.0 | 0.022 | 本地开放权重，论文折算 |

来源：[SpaceVLN v1 Table 1/7 与 Appendix C](https://arxiv.org/html/2606.08992v1)。SPL 只取对应模型的主表，不给 Qwen3-VL 配置挪用 Qwen3.5 的 SPL。费用是论文按缓存计费等假设报告的历史推理费用，不是今日报价，也不包含统一口径的硬件、训练、辅助模块与工程成本。本地成本与 API 成本不能直接视为全部支出同口径。

这说明“API 贵”和“API 便宜”必须查具体模型与上下文管理。该论文使用 RGB-D、位姿与地图，规划边界采集 12 视角；最多 260 个 primitive steps。Appendix B 还描述了 stable final arrival 等终止处理，严格复现需核对实现。不能直接把 53.3% 当作本项目 RGB 前视、默认 50 步下仅改 prompt 的预期成绩。

## 4. 训练过 + 可下载的导航权重

| 方法 | 规模 | R2R-CE SR ↑ | R2R-CE SPL ↑ | RxR-CE SR ↑ | RxR-CE SPL ↑ |
|---|---|---:|---:|---:|---:|
| NaVILA | 8B | 54.0 | 49.0 | 49.3 | 44.0 |
| NavGPT VLA | 4B | 74.33 | 68.13 | 81.41 | 69.86 |
| NavGPT VLA | 8B | 76.94 | 70.61 | 82.39 | 70.56 |

主表完整 val_unseen；RxR 仍要核对语言及版本，不与 SpaceVLN 的 en-US 2,433 子集直接排名。NaVILA 是单视角视频输入、导航训练并加入 human touring videos；NavGPT VLA 使用四视角输入，并经过大规模导航训练。两者不能把输入条件视为一致。

来源：[NaVILA v2 Table I](https://arxiv.org/html/2412.04453v2)、[NaVILA 官方代码及模型下载](https://github.com/AnjieCheng/NaVILA)、[NavGPT-3 v2 Table 6](https://arxiv.org/html/2610.10787v2)、[NavGPT3-4B 权重](https://huggingface.co/Metacognition-AI/NavGPT3-4B)、[NavGPT3-8B 权重](https://huggingface.co/Metacognition-AI/NavGPT3-8B)。NavGPT-3 的本地数字依据 `related_work/navgpt-3/source/Tables/tab_sota.tex`。

**Qwen-RobotNav 单列：**原论文全景 8B 报 R2R SR72.1 / SPL66.6，RxR SR76.5 / SPL65.7；但[官方仓库](https://github.com/QwenLM/Qwen-RobotNav)当前明确说没有发布导航模型权重的计划。它属于“训练过、公开论文结果、未开放对应导航权重”，不能因为底座 Qwen 开放就放进可下载导航模型组。数值见[原论文](https://arxiv.org/html/2606.18112)。

## 5. 训练过 + 旗舰 API Planner 的混合系统

| 方法 | 系统组成 | R2R SR ↑ | R2R SPL ↑ | RxR SR ↑ | RxR SPL ↑ |
|---|---|---:|---:|---:|---:|
| NavGPT-3 | Opus 5 + 训练 NavGPT VLA-8B + 工具 | 79.01 | 70.16 | 84.80 | 69.85 |
| NavGPT-3 | GPT-6 Astra + 训练 NavGPT VLA-8B + 工具 | 81.51 | 70.42 | 90.43 | 74.31 |

以上为[NavGPT-3 v2 Table 6](https://arxiv.org/html/2610.10787v2)完整 split。这里训练的是 VLA；不表示作者微调了 API 模型。API Planner、地图和回溯的组合提升最终 SR，但 R2R 的 SPL 并没有随 SR 一起上升：8B 单独 VLA 是 SR76.94 / SPL70.61，加入 Astra 系统后为 SR81.51 / SPL70.42。

NavGPT-3 Table 3 的费用是另外一套 **100 条消融**：Astra + Map + Backtrack、无 VLA 为 SR83 / SPL69.04 / 每 episode $0.469；加入 VLA 后为 SR82 / SPL69.12 / $0.391。它说明此子集工具组合下 VLA 可减 API 开销，不能将这些费用当作主表完整 split 的测得成本，也没有包含统一折算的本地 VLA GPU 成本。Opus 完整工具 + VLA 的子集费用 $0.397。

## 怎么形成粗略判断

这次选取的代表结果支持以下阅读参照，而非统一门槛：

1. 零样本 4B/8B 开放模型约三成 SR，并不罕见；更强模型与更复杂系统可到接近五成。
2. 经济 API 系统完整 R2R-CE 有约四成至五成多的报告；高分依赖传感器、地图、预算与控制。
3. 旗舰 API 的零样本系统已有八成左右的 **100 条子集**报告，不能再笼统声称“零样本都只有二三成”。
4. 训练开放 VLA 的代表完整 R2R-CE 结果从五成多到七成多；混合 API + 训练 VLA 系统达到八成左右。
5. 判断论文贡献应看同设置基线与消融。即便 SR 不高，若限制为小模型、RGB-only、无学习 waypoint、低预算，并在这些限制下有可信增益，仍有研究意义。

检索核对的主要版本：LightZeroNav `2603.16947v2`、SpaceVLN `2606.08992v1`、AgenticNav `2606.10577v3`、GPT-6-Astra 报告 `2609.29861v2`、NavGPT-3 `2610.10787v2`、NaVILA `2412.04453v2`。除 NaVILA 官方标注 RSS 2025 外，本次不依据预印本模板或网站宣传推断正式接收状态。

本次只做在线结果核对与分类笔记，未新增论文 PDF/源码归档、未改 Zotero、未改实验或运行模型。
