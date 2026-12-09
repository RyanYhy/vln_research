# Three-Step Nav 代码阅读与复现

本目录集中存放 Three-Step Nav 的 GitHub 实现，以及后续复现笔记、配置与结果。

## 来源与当前进度

- 官方仓库：[ZoeyZheng0/ThreeStepNav](https://github.com/ZoeyZheng0/ThreeStepNav)（论文 / arXiv 里写的 `ZoeyZheng0/3-step-Nav` 会跳到同一仓库）。本地目录为 `repo/`，保留独立 Git 记录。
- 下载日期：2026-11-18。分支 `main`，commit `9fde5e1b049382765a3a59c558100bf6c4e1799d`（2026-09-29，Simplify README paper link）。浅克隆并完整检出，工作区干净。
- 论文版本：已归档 arXiv `2604.26946`，见 [文献说明](../../related_work/three-step-nav/summary.md)。论文版本与 GitHub commit 分别记录。
- 当前阶段：官方实现已下载；已写 [doc/代码解读.md](doc/代码解读.md)，并按代码对照改写论文 [summary.md](../../related_work/three-step-nav/summary.md)。尚未安装依赖、下载 waypoint / SpatialBot / RAM 权重或运行 Habitat 评测。

## 文件入口

| 材料 | 位置 |
|---|---|
| **代码逐步解读（论文 vs 实现）** | [doc/代码解读.md](doc/代码解读.md) |
| 官方实现与安装说明 | [repo/README.md](repo/README.md) |
| 主评测循环（子指令指针、审计触发） | [repo/vlnce_baselines/common/base_il_trainer_llm.py](repo/vlnce_baselines/common/base_il_trainer_llm.py) |
| Look forward / now / 历史 | [repo/vlnce_baselines/common/navigator/spatialNavigator.py](repo/vlnce_baselines/common/navigator/spatialNavigator.py) |
| Prompt 原文 | [repo/vlnce_baselines/common/navigator/prompts.py](repo/vlnce_baselines/common/navigator/prompts.py) |
| Look backward 决策代理 | [repo/vlnce_baselines/common/navigator/decision_agent.py](repo/vlnce_baselines/common/navigator/decision_agent.py) |
| 元动作实现说明 | [repo/vlnce_baselines/common/navigator/navigation_capabilities.py](repo/vlnce_baselines/common/navigator/navigation_capabilities.py) |
| 论文精读总结 | [summary.md](../../related_work/three-step-nav/summary.md) |
| 英文论文 / 中文论文 | [paper.pdf](../../related_work/three-step-nav/paper.pdf) / [paper_zh.pdf](../../related_work/three-step-nav/paper_zh.pdf) |
| 论文 LaTeX | [related_work/three-step-nav/source/](../../related_work/three-step-nav/source/) |

## 先沿一个 episode 读代码

1. `repo/run.py` + `run_OpenNav.yaml`：入口与 LLM / split。
2. `base_il_trainer_llm.py`：`get_actions` → `current_action_idx` → look now → `Completion Estimation` → decision agent。
3. `prompts.py` 里 `ACTION_DETECTION` / `MAPGPT_NAVIGATOR` / 决策侧能力说明。
4. waypoint predictor 与 Habitat 执行：候选点 → `envs.step` 的 angle/distance。

阅读目标是能解释：子指令如何拆、指针何时前进、审计失败时如何 Stay / Backtrack / Look Around。

后续自己的阅读笔记和复现说明直接写在本目录。公共场景数据优先引用现有路径，见 [dataset.md](../../dataset.md)。未安装依赖前不要把下载完成称为复现完成。
