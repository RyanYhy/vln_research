# NavGPT-3 代码阅读与复现

本目录集中存放 NavGPT-3 的 GitHub 实现、实验读表材料，以及后续复现笔记、配置与结果。

## 来源与当前进度

- 官方仓库：[metacognitionai/NavGPT-3](https://github.com/metacognitionai/NavGPT-3)。本地仓库目录为 `repo/`，保留独立 Git 记录。
- 下载日期：2026-10-25。分支 `main`，commit `f71232985b8a2edd2e2b57cc751f679c2f2b51b7`（[上游版本](https://github.com/metacognitionai/NavGPT-3/commit/f71232985b8a2edd2e2b57cc751f679c2f2b51b7)）。使用浅克隆与按需对象传输，当前版本文件已全部检出，仓库工作区干净。2026-11-05 再次核对 GitHub `main`，尖端仍是这一提交，没有新提交可拉取。
- 论文版本：已归档 arXiv `2610.10787v2`，见 [文献说明](../../related_work/navgpt-3/README.md)。论文版本与 GitHub commit 分别记录，不能视为同一个版本号。
- 当前阶段：官方实现已下载，准备阅读代码。尚未安装依赖、下载模型权重或运行推理与评测。

## 文件入口

| 材料 | 位置 |
|---|---|
| 官方实现与安装说明 | [repo/README.md](repo/README.md) |
| 官方命令、组件分工与工具接口 | [repo/docs/USAGE.md](repo/docs/USAGE.md) |
| 本地实验读表指南 | [论文实验读表指南_NavGPT3.md](论文实验读表指南_NavGPT3.md) |
| 论文精读总结 | [summary.md](../../related_work/navgpt-3/summary.md) |
| 英文论文 / 中文论文 | [paper.pdf](../../related_work/navgpt-3/paper.pdf) / [paper_zh.pdf](../../related_work/navgpt-3/paper_zh.pdf) |
| 论文 LaTeX | [related_work/navgpt-3/source/](../../related_work/navgpt-3/source/) |
| 跨论文方法效果与费用比较 | [方法效果分类](../../related_work/方法效果分类_零样本与训练_API与开源.md) |

## 先沿一个 episode 读代码

1. 从 `repo/configs/experiments/` 看模型、工具、观察与步数预算。
2. 沿 `repo/navgpt/planner/` 追踪上下文、工具调用、执行反馈与 episode 停止。
3. 看 `repo/navgpt/vla/agent.py` 如何保存四视图历史、采样输入和预测 waypoint。
4. 沿 `repo/navgpt/environment/` 核对实际移动、后续观察和指标，再按需读 VLA 的模型与处理器。

阅读目标是能解释一轮“输入 → 调用 → 执行 → 返回证据 → 下一轮决策”。重点区分 VLA stop 结束一次委托与 Planner 结束整条任务。

后续自己的阅读笔记和复现说明直接写在本目录，实验配置按需添加。若使用官方默认输出目录，结果会在 `repo/outputs/`；正式运行时记录准确位置、仓库 commit、模型版本、episode 清单、实际配置与指标。

## 硬件与后续验证

本机识别到 RTX 4050 Laptop GPU，6 GB 显存。适合阅读代码和分析日志；官方 4B BF16 模型仅权重估算已超过本机显存，默认配置的本地 VLA 推理需更大显存。此前 `nvidia-smi` 未能连接驱动，启动本机 GPU 实验前需另行核对。

可申请的单张 4090 建议先用于 4B、单 episode 推理验证，再扩至少量 episode。兼容性、峰值显存和速度尚未实测，不将此处估算当作已验证配置。公共场景数据优先引用现有路径，见 [dataset.md](../../dataset.md)。

NavGPT-3 的复现按其官方协议记录。自建基线的 [评测规范](../../复现/zeroshot_vlm_vln/evaluation.md) 与 [结果登记](../../复现/zeroshot_vlm_vln/results.md) 另行维护，两者的预算、输入和动作接口需要对齐后才能比较。
