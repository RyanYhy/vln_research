# CA-Nav 精读总结

- 论文：Constraint-Aware Zero-Shot Vision-Language Navigation in Continuous Environments（TPAMI）
- arXiv：[2412.10137](https://arxiv.org/abs/2412.10137)
- 依据：`source/CA-Nav-Major-Revision-Clean.tex`。图只在 `paper.pdf`
- 本项目对照：Habitat + R2R-CE，VLM 逐步输出 `STOP` / `MOVE_FORWARD` / `TURN_LEFT` / `TURN_RIGHT`；主基线 `eval_spatial`；当前诊断是 `v1_subinstruction`（开局拆子指令，另一次调用标 `last_passed_number`）

---

## 1. 最精炼总结

CA-Nav 把 VLN-CE 做成「按约束逐条完成子指令」。LLM 只在开局把 instruction 拆成子指令，并给每条标上物体 / 地点 / 方向约束。之后切换不靠模型说 arrived：物体用 Grounding DINO（约 5 m 内看见），地点用 BLIP2 问答，方向用里程计在时间窗里算转角。当前约束去刷一张价值图，超像素里分最高的区域中心当成 waypoint，Fast Marching Method 规划出低层动作。零样本覆盖的是导航策略不在 R2R 上训练；检测器、BLIP2、语义地图都是现成模型。完整 `val_unseen` 上 SR 25.3、OSR 48.0、SPL 10.8。

## 2. 真实的输入与输出

### 简洁

**总输入：** R2R-CE / RxR-CE instruction；每步前视 RGB-D（水平视场 79°）和里程计。动作粒度是前进 0.25 m、转弯 30°、`STOP`。

**总输出：** 一条低层动作轨迹和最终停点。成功 = 结束时距目标 ≤ 3 m（真机改成 1 m）。策略每步输出的是「走向价值图上的一个 waypoint」，不是 VLM 直接吐四动作。

各模块：

| 模块 | 谁在跑 | 训练？ | 输入 | 输出 |
|---|---|---|---|---|
| Instruction Decomposition | LLM（开局一次，few-shot） | 否 | 整句 instruction | 有序子指令；每条带物体 / 地点 / 方向约束 |
| 约束是否满足 | Grounding DINO / BLIP2 / 里程计 | 检测与 VQA 用现成权重 | 当前 RGB 或位姿序列 | 当前约束集合是否全部满足 |
| 卡住保护 | 规则 | — | 在同一约束上的步数 | 满 25 步强制切换；未满 10 步不许切 |
| Value Map | BLIP2 相似度 + 深度语义地图 | 否（现成） | 当前 RGB、约束 prompt、位姿、已走轨迹 | 可通行区域上的价值图 |
| Waypoint | SLIC 超像素 | 否 | 价值图 | 平均分最高区域的几何中心 |
| 最后一条 | RepViT-SAM | 否 | 当前 RGB | 目标 mask 中心，当作终点 waypoint |
| 低层 | FMM | 否 | waypoint + 占据 | `FORWARD` / `TURN` / `STOP` |

LLM 不在每步决策里。论文把这一点标成 Efficient LLM Usage。

### 详细

**拆指令。** 约束分三类：物体（chair）、地点（bedroom）、方向（turn left）。物体和地点会拿去刷价值图。prompt 四段：任务说明、输出定义、few-shot、提醒。正文说 few-shot 是为了把输出格式钉住。

**切换。** 队列里永远只处理第一条还没满足的约束集合。集合里的约束要逐个查，全部满足才切到下一条。物体：开放词检测，距离阈值正文写 empirical 5 m。地点：BLIP2 问 “Can you see the \<location\>?”，答 yes 算满足。方向：不看当前朝向，看时间窗 τ（empirical 5）内两个位姿的叉积和点积。

**价值图。** 深度建成可通行语义图（SemExp 那路）。当前画面和约束 prompt 的 BLIP2 余弦相似度，涂在相机视锥里；光轴附近权重大，视锥外为 0。切约束时不把旧图清零，乘衰减 γ=0.5。走过的格子按访问次数乘 λ=0.95，鼓励别原地打转。

**选点。** 不用 frontier 只看探索边界。SLIC 把价值图切成超像素，选平均价值最高的一块，waypoint 是它的中心。最后一条子指令改用分割 mask 的中心。FMM 把 waypoint 变成低层动作。何时发出 `STOP`，方法正文没有写成单独判据；评测仍按标准「停在 3 m 内」。

## 3. 流程描述

**一条 episode**

1. LLM 把 instruction 拆成子指令队列，每条挂约束集合。
2. 重复直到结束：
   1. 拍前视 RGB-D，读里程计。
   2. 检查当前约束集合：物体 / 地点 / 方向。全部满足，或在同一约束上已走 25 步，则切到下一条（未满 10 步不切）。
   3. 用当前约束刷价值图，选出一个 waypoint。
   4. FMM 走出若干低层动作，朝这个 waypoint 走。
3. 成功：结束位置距目标 ≤ 3 m。

```mermaid
flowchart LR
  I["instruction"] --> LLM["LLM 开局一次"]
  LLM --> Q["子指令 + 约束队列"]
  RGBD["前视 RGB-D"] --> CHK["DINO / BLIP2 / 里程计"]
  ODOM["里程计"] --> CHK
  Q --> CHK
  CHK --> CUR["当前约束"]
  RGBD --> MAP["价值图"]
  CUR --> MAP
  MAP --> WP["超像素中心"]
  WP --> FMM["FMM"]
  FMM --> ACT["FORWARD / TURN / STOP"]
```

和本项目的差别：你们是「前视 RGB → VLM → 四动作」，进度是另一次 VLM 说 `last_passed_number`。他们是「前视 RGB-D → 检测 / 问答 / 里程计判定约束 → 价值图选点 → 规划器迈步」。

**单步例子（按方法重建，不是实验日志）**

```
Instruction:
  Walk past the stairs, turn left at the doorway, and stop in front of the sofa.

开局 LLM:
  1. walk past the stairs
       地点/物体: stairs
  2. turn left at the doorway
       物体: doorway
       方向: turn left
  3. stop in front of the sofa
       物体: sofa

当前队列停在第 2 条。这一步：
  Grounding DINO: doorway 在 3 m 内 → 物体约束满足
  里程计窗: 窗口内转角还没到左转 → 方向约束未满足
  → 不切换

价值图: 当前画面和 "doorway / turn left" 的相似度涂在视锥上
waypoint: 左侧高价值超像素的中心
FMM: TURN_LEFT 30°，再 FORWARD 0.25 m 若干次
```

## 4. 拆开包装：相对市面主流，特别在哪

市面上靠近的是三类：有监督 VLN-CE（低层动作或 waypoint 都在 R2R 上训练）、零样本文本 LLM 选点（NavGPT / Open-Nav，每步把图写成字再问 LLM）、价值图导航（VLFM / InstructNav，用相似度或规则图选 frontier）。

CA-Nav 落在第三类，再加一条开局 LLM 拆约束。和 Open-Nav 的差别是：没有 12 向全景，没有训练过的 waypoint predictor，LLM 不每步选点。和 InstructNav 的差别是：自我中心而不是全景，LLM 不每步重规划。

真正不一样的是**切换证据不在语言模型嘴里**。物体看检测距离，地点看 VQA 是否看见，方向看里程计转角。25 步强制切、10 步不许切，是规则，不是模型自觉。

## 5. 拆掉包装：真实创新点

可以核对的：

1. 子指令切换有可检查的满足条件，并且消融过「没有约束管理」会伤 SR（正文 ablation；OSR 48 对 SR 25.3 说明走到附近和停对仍是两件事）。
2. 价值图在切约束时衰减而不是清零，避免一切换就失去已探索区域。
3. 选点用整张价值图的超像素，不只看 frontier。
4. 评的是完整 R2R-CE `val_unseen`（1839 条），不是 Open-Nav 那约 100 条。零样本里 SR **25.3**、OSR **48.0**、NE **7.58**、SPL **10.8**。Open-Nav-Llama 在他们表里是 SR 16.0（那是 100 条子集，和 1839 条不是同一口径）。

不宜当成创新的：

- 「零样本 VLN-CE」：导航策略不训练，但 Grounding DINO、BLIP2、SAM、语义地图都是训练过的感知模块。
- LLM 拆约束：few-shot 信息抽取。他们自己把 LLM 标成只在开局用。
- SPL 10.8 低于 Open-Nav-Llama 的 12.9：SR 更高的同时路径效率更差。OSR 几乎是 SR 的两倍，进过 3 m 圈却没停好的比例很大。

## 6. 对比本项目实验

**相同**

- 都是 VLN-CE、R2R、成功半径 3 m、前进一步 0.25 m。
- 都把 instruction 拆成有序片段，再单独做「这段过了没有」。
- 都已经看到：语言上拆对了，不等于视觉上知道该切。

**不同**

| | CA-Nav | 本项目 |
|---|---|---|
| 观察 | 前视 RGB-D，视场 79° | 前视 RGB |
| 转弯 | 30° | 15° |
| 谁看图 | DINO / BLIP2 / SAM | 导航 VLM |
| 进度 | 检测距离、VQA、里程计转角 | `v1_subinstruction` 里 VLM 报 `last_passed_number` |
| 走路 | 价值图 + FMM | `eval_spatial` 的居中再前进 |
| 评测 | 完整 `val_unseen` | 固定诊断集，50 步掐停 |

和已跑变体：

- `eval_spatial_stages`：阶段 JSON 合法但 `arrived` 几乎不动。CA-Nav 的对应物是约束检查，不是再问一次「到了吗」。
- `v1_subinstruction`：进度调用看当前前视图，自己标 passed。CA-Nav 的物体约束至少要求检测器在距离内看见；方向约束看的是走过的位姿，不是当前朝向。这和「指令里的 turn left 被当成持续左转」不是同一层。
- 早停：他们 OSR 48、SR 25，停错仍是主缺口。强制 25 步切换是防卡死，不是防远看就停。

数字不能和诊断集 SR 比。

## 7. 值得看、值得学到本项目的

1. **切子指令要有画面或位姿上的满足条件**，不要只让 VLM 说 passed。物体「看见且够近」、方向「窗口内实际转过」是可迁移的分工；检测器和 5 m / 10 步 / 25 步这些数不要直接抄。
2. **切段失败要有上限**。他们用 25 步强制换约束，避免锁死在第一条。你们卧室三条曾锁在门口。上限是规则，换约束之后价值图还衰减保留，不是把记忆清掉。
3. **方向约束用轨迹，不用当前朝向。** 直接对着 `eval_spatial_alias` 里「turn left 被当成持续左转」。

本阶段不实现：不接 Grounding DINO、不建价值图、不把转弯改成 30°、不把 FMM 搬进 `policy.py`。

## 8. 方法详细解释

低层动作集合里有 `STOP`。最后一条子指令的 waypoint 来自 RepViT-SAM 的 mask 中心，再交给 FMM。正文没有把「何时发 STOP」写成与约束检查对称的公式。表上 OSR 48.0、SR 25.3：进过成功半径却没在结束时停在 3 m 内的比例很大。他们抽了 25 条 oracle 成功但没停对的轨迹，检查约束是否在终点附近失效。

主表口径是完整 R2R-CE `val_unseen`，1839 条。后来一些 100 条子集论文把 25.3 抄进同一张表，那个数不是在 Open-Nav 的 100 条上测的。

真机成功半径改成 1 m，动作仍是 0.25 m / 30°。房间是他们自己标的指令，不能和仿真主表放在一起当 SR 提升。
