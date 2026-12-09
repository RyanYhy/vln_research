# Three-Step Nav 精读总结

- 论文：Three-Step Nav（AISTATS 2026）
- arXiv：[2604.26946](https://arxiv.org/abs/2604.26946)
- 依据：`source/main.tex`、`source/supplement.tex`；图只在 `paper.pdf`
- 官方代码：[`experiment/three-step-nav/repo/`](../../experiment/three-step-nav/repo/)（commit `9fde5e1`）；逐步解读见 [`experiment/three-step-nav/doc/代码解读.md`](../../experiment/three-step-nav/doc/代码解读.md)
- 本项目对照：`eval_spatial` 的早停 / 从不 STOP；`eval_spatial_commit_stop` 的估距；`v1_subinstruction` 的开局拆分和 passed

下文接口以**论文 + 官方实现**对照写；两者不一致处单独标明，不以论文包装句覆盖代码行为。

---

## 1. 最精炼总结

Three-Step Nav 在 Open-Nav 式「训练 waypoint + 冻结大模型选点」之上，加三层提示：开局把 instruction 拆成有序子指令和地标（look forward）；每步只看当前子指令，在候选方向图里选落脚点并报是否做完（look now）；仅当报完成时再审计轨迹，决定换下一条、留下、回溯或环视（look backward）。子指令指针由程序维护（`current_action_idx`），模型不自己数第几段。在与 Open-Nav 相同的约 100 条 R2R-CE 上，GPT-5 报 SR 34、OSR 39、NE 5.87、SPL 29.12；关掉前后两层只留 look now 时 SR 掉到 20。

## 2. 真实的输入与输出

### 简洁

**总输入：** instruction；每步 12 向 RGB-D（每隔 30°）。评测模型论文写 `gpt-5-2025-08-07`。

**总输出：** 反复执行的 waypoint（angle + distance）；子指令指针的前进 / 停住 / 回溯；成功 = 停在目标 3 m 内。正文把 OSR 写成 “Object Success Rate”，表注是轨迹上到达过目标，读表按 Oracle Success。

各模块：

| 模块 | 谁在跑 | 训练？ | 输入 | 输出 |
|---|---|---|---|---|
| Waypoint predictor | Transformer（跟随 Open-Nav） | 是 | 12 向 RGB-D | 若干可走 `(angle, distance)`，映射到方向 0–11 |
| Look forward | 冻结 MLLM，开局（可 cache） | 否 | **代码：仅 instruction 文本**（论文还写了起点全景，仓库未接） | 多行子指令 + 每行地标列表 |
| 观察描述 | RAM + SpatialBot（可选权重） | 否 | 各候选方向 RGB（+ depth 给 SpatialBot） | 方向文字：物体 tags、场景与距离描述 |
| Look now | 冻结 MLLM，每步 | 否 | 当前子指令、地标、下一条预告、候选图+文字、本段历史 | Thought；Distance（名义）；Prediction（方向号）；Completion Yes/No |
| 低层 | Habitat `envs.step` | — | 选中方向的 angle/distance | 走到该点 |
| Look backward | 冻结 MLLM + 程序硬规则 | 否 | 轨迹图序列、当前子指令、本段文字历史；默认可读元动作源码说明 | Continue / Stay / Backtrack / Look Around |

### 详细

候选不是「先站到候选点再拍全景」。predictor 吃当前位置全景；每个候选配**朝该方向的当前画面**和 RAM/SpatialBot 短描述，MLLM 同时看图和字。

**进度指针：** 程序侧整数 `current_action_idx`。look now 只被喂 `action_list[idx]`；换段唯一正规路径是 Completion=`"Yes"` → 审计最终为 Continue → `idx += 1`。

**完成触发（论文 vs 代码）：**

- 论文 / 精读旧述：模型报距离 \(d_t\)，低于未公开阈值则审计。
- **官方代码：** 只认 `Completion Estimation == "Yes"`（字符串全等）。`Distance` 写在 prompt 里作软引导，**不解析、不参与分支**。

**Look backward 看什么（论文 vs 代码）：**

- 论文强调文字回放审计。
- **代码：** 把累积的 `chosen_images`（RGB）和说明一并送给多模态决策；文字历史 `nav_history` 在 Continue 时清空，轨迹图在 Continue 时**不清**。四条元动作之后还有 confidence / 末条 / 图太少等硬规则改写。

## 3. 流程描述

**一条 episode（按官方 trainer）**

1. Look forward：整句 → 子指令行；每行再抽地标；写入 cache。指针 `idx=0`。
2. 每步：
   1. waypoint predictor → 有候选的方向子集。
   2. 对各候选做 RAM/SpatialBot 文字观察。
   3. Look now：输出 Prediction + Completion（及 Thought/Distance）。
   4. 先把选中方向记入历史/轨迹图。
   5. 仅当 Completion 严格为 `"Yes"`：跑 look backward；按最终决策改指针或退步/环视观察。
   6. 若未 stop：仍执行本步已选的 `next_vp`（审计一般不重选落脚点）。
3. 成功半径 3 m；另有步数上限。

```mermaid
flowchart TD
  LF["look forward<br/>拆子指令+地标"] --> LOOP
  LOOP["每步: waypoint 候选"] --> NOW["look now<br/>Prediction + Completion"]
  NOW --> HIST["写入本段历史与轨迹图"]
  HIST --> Q{"Completion == Yes?"}
  Q -->|No| GO["envs.step 走 next_vp"]
  Q -->|Yes| BACK["look backward + 硬规则"]
  BACK --> C{"最终决策"}
  C -->|Continue| IDX["idx += 1<br/>清 nav_history"]
  C -->|Stay| KEEP["指针不动"]
  C -->|Backtrack| REV["反向 step<br/>弹历史/图"]
  C -->|Look Around| OBS["刷新观察文字<br/>不改 next_vp"]
  IDX --> GO
  KEEP --> GO
  REV --> GO
  OBS --> GO
  GO --> LOOP
```

**单步例子（按代码重建，非实验日志）**

```
action_list[1] = turn left at the doorway
landmark_list[1] = doorway
next = go to the sofa

候选方向: 0,1,2,9 ...
look now:
  Thought: 门口在左
  Distance: 2          ← 代码不读
  Prediction: 2
  Completion Estimation: Yes

→ 记方向 2 进历史
→ 进入 look backward（因为 Yes）
→ 若最终 Continue: idx 变为 2，清本段文字历史
→ 仍 envs.step 走向方向 2
```

若 Completion 为 `No`：不审计，指针不变，只走 Prediction。

## 4. 拆开包装：相对市面主流，特别在哪

范式：零样本 MLLM + **已训练** waypoint 的 VLN-CE 选点（Open-Nav 骨架）。

真正不一样的工程选择：

1. 开局强制切段，之后决策只看当前段（外加「下一条」预告）。
2. 完成不是自动 `passed += 1`，而是 **look now 报 Yes → 再审计** 才 Continue。
3. 审计侧有 Stay / Backtrack / Look Around，而不只是前进指针。
4. 默认把元动作的源码说明塞进审计 prompt（`USE_CODE_ANALYSIS`）。

Open-Nav 常靠走满选点次数由程序结束；这篇用子指令完成 + 审计挡早停，两套停法不能当成同一机制。

## 5. 拆掉包装：真实创新点

同一 100 条消融（GPT-5，论文表）：

| 配置 | SR | NE |
|---|---|---|
| 只有 look now | 20 | 6.55 |
| 有 look forward，无 look backward | 28 | — |
| 三步都开 | 34 | 5.87 |

换模型（三步都开）：GPT-5 SR 34；GPT-4o 28 / NE 6.70；GPT-4V 26 / NE 6.94。

主表零样本标最高：SR 34、SPL 29.12、NE 5.87、nDTW 57.70、OSR 39。同表 Open-Nav-GPT4 为 SR 19、NE 6.70。

不宜当成创新或已落地的：

- 「完全不用训练」—— waypoint 训练过。
- 「距离低于阈值触发审计」—— **仓库实现并未解析 Distance / 无阈值**；触发键是 Completion 字符串。
- 「look forward 看起点全景」—— **仓库只喂文本**。
- 表中 CA-Nav SR 25 来自完整 `val_unseen`，与自家 100 条不是同一实验。

## 6. 对比本项目实验

**相同**

- 都拆 instruction，再判断当前段过了没有。
- 早停与漂航是动机，也是 `eval_spatial` 的失败模式。
- 让模型写「离地标还有多远」在本项目 `commit_stop` 上已证伪过一次；这篇代码虽保留 Distance 字段，主开关已改成 Yes/No。

**不同**

| | Three-Step Nav（代码） | 本项目 |
|---|---|---|
| 观察 | 12 向 RGB-D + 方向描述 | 多为前视 RGB |
| 落脚点 | 训练 waypoint | 离散四动作等 |
| 进度 | `idx` + Completion Yes → 审计 Continue | `passed` 等，通常只增不回 |
| 完成后 | Stay / Backtrack / Look Around | 无对称审计四元动作 |
| 评测 | ~100 条，GPT-5 | 诊断集 / 50 条，`qwen3-vl-plus` 等 |

`v1_subinstruction` 的开局拆分类似 look forward；缺 look backward，进度常卡在 0。

## 7. 值得看、值得学到本项目的

1. **拆分之后要有回头核对**，不能拆完只往前拨；核对失败时 Stay / 回退比立刻进入下一条更安全。
2. **消融：只有 look now 时 SR 34→20**——长程不能只靠当前帧；进度调用应带历史。
3. **不要学「程序解析模型报的米数当阈值」**；他们自己的实现也没落地这一条，主开关是 Completion Yes/No + 二次审计。
4. 学职责切分时注意代码缺口：Look Around **不重选本步 waypoint**；Backtrack 的 `backtrack_flag` **未用来取消随后的前进 step**（详见代码解读）。

本阶段不接 waypoint predictor，不把动作改成选点。

## 8. 方法详细解释

- 数据：R2R-CE 跟随 Open-Nav 抽 100 条 val_unseen；RxR-CE 另抽英文 100 条。正文一处 R2R / RxR cite 对调，读表以表注为准。
- 指标：TL、NE、nDTW、SR（3 m）、OSR（按 Oracle）、SPL。
- Prompt 原文在仓库 `vlnce_baselines/common/navigator/prompts.py`（`ACTION_DETECTION`、`LANDMARK_DETECTION`、`MAPGPT_NAVIGATOR`）；审计在 `decision_agent.py`。
- 实现级逐步说明、同一步时间线、论文与代码对照表：见 [代码解读](../../experiment/three-step-nav/doc/代码解读.md)。本节不重复接口串接。
