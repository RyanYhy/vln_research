# C²Nav 精读总结

- 论文：C²Nav（Compare, then Commit）
- arXiv：[2609.15142](https://arxiv.org/abs/2609.15142)
- 依据：`source/main.tex`。没有现成中文 PDF。图只在 `paper.pdf`
- 本项目对照：Habitat + R2R-CE；`eval_spatial` 四动作；`eval_spatial_commit_stop` 曾把剩余米数写成 prompt 里的示例；`v1_subinstruction` 用 VLM 报 `last_passed_number`

---

## 1. 最精炼总结

C²Nav 让冻结的 VLM 只做比较，不报米数、不报置信度、不直接发不可逆的停。控制器先准备一小撮可行候选（视线、留下还是下一条、当前帧还是身后帧），VLM 排出名次或选出赢家；深度、步长、能不能停，留在控制器。三个时机：Seeing 选往哪看，Remembering 判断还在这一段还是下一段，Arriving 只在最后一段用证据梯子决定 hold / inspect / stop。没有训练过的 waypoint predictor。在 Open-Nav 公开的 100 条上，Qwen3-VL-8B 的 SR 31、OSR 41；同一套接口换成 GPT-5.5 是 SR 44、SPL 29。把「比较」换成「直接承诺一个方向」，SR 从 31 掉到 12。

## 2. 真实的输入与输出

### 简洁

**总输入：** R2R-CE instruction；逐步自我中心 RGB-D 和里程计。VLM 只看见 instruction、当前这一段的文字、候选 RGB、压缩后的 route sketch。深度和里程计不进 VLM。

**总输出：** 控制器执行的有界动作，以及最后是否 `stop`。成功 = 停在目标 3 m 内。VLM 的逐步输出是名次或二选一，不是 `FORWARD` 的米数。

各模块：

| 模块 | 谁在跑 | 训练？ | 输入 | 输出 |
|---|---|---|---|---|
| 开局解析 | 纯文本，一次 | 否 | instruction | 有序 route ladder，每段没有坐标 |
| Seeing | 冻结 VLM | 否 | 通过可行性过滤的候选视线（实现里是三张） | 这些视线的排序 |
| 控制器（Seeing） | 规则 | — | 排序 + 深度/碰撞 | 朝最高的可行视线转，只走一小段 |
| Route sketch | 控制器记账 | — | 位移、时间、转向证据、短视觉痕迹 | 追加一条，不是模型写的地图 |
| Transition | 冻结 VLM | 否 | 当前段 vs 下一段，加 sketch | 哪一个假设更像现在 |
| 切换门 | 规则 | — | VLM 的选择 + 是否走够 + 是否连续多次支持 | 接受或拒绝切段 |
| Arriving | 冻结 VLM + 证据梯子 | 否 | 当前画面 vs 身后固定路程的旧帧 | 三路证据各为 −1 / 0 / +1 |
| 停 | 控制器 | — | 证据梯子 + 深度/进度/碰撞否决 | hold、inspect 或 stop；否决后可 Walk-Back |

### 详细

**序数接口。** VLM 可以回索引、排序或两两赢家。接口不向它要像素坐标、航向角、距离、进度百分比、标量置信度或动作时长。选完之后，物理侧用深度、里程计、碰撞和固定步长把选择变成动作。

**Seeing。** 控制器先铺一小扇候选视线。深度和碰撞不够的先删掉，再问 VLM。错了只影响这一小段，不锁一条长轨迹。局部看不清时，Junction Glance 拉一圈更宽的扇区，只重新转向，不立刻长距离前进。

**Remembering。** sketch 里有这一段的位移、经过时间、粗转向、最近的视觉/文字痕迹，以及「更像当前段 / 下一段 / 含糊」。切段要先过一个物理进度门，再让 VLM 比较「留下」和「下一段」。控制器还要求时间上重复支持，单帧不够。

**Arriving。** 只在最后一段打开。三路证据：当前画面像不像终点、路程像不像走完、身后那一帧和现在哪一帧更像终点。呈现顺序可以交换，两边不一致就弃权，不强迫停。被否决的停点可以记一个 Walk-Back 标记，后面证据反了再走回去重判。

## 3. 流程描述

**一条 episode**

1. 把 instruction 解析成没有米数的 route ladder。
2. 每个控制周期：
   1. 做候选视线，删掉走不通的，VLM 排序，控制器短走一步。看不清就先转向再观察。
   2. 把这一步写进 route sketch。
   3. 走够了才问：还在这一段，还是已经更像下一段。要连续支持才切。
   4. 只有最后一段才走 Arriving 梯子。可以 hold、回头看、或 walk-back。
3. 非法输出、候选全不可行、证据不够：不编一个自由动作，保持当前段，重新观察。

```mermaid
flowchart LR
  RGB["候选 RGB"] --> VLM["冻结 VLM<br/>只排序"]
  DEPTH["深度 / 里程计"] --> CTRL["控制器"]
  VLM --> CTRL
  CTRL --> MOVE["短距离动作"]
  MOVE --> SK["route sketch"]
  SK --> TR["当前段 vs 下一段"]
  TR --> VLM
  SK --> AR["最后一段: 现在 vs 身后"]
  AR --> STOP["hold / inspect / stop"]
```

和本项目：你们一步里 VLM 同时看图、估进度、输出 `STOP` 或 0.25 m。他们把「选方向」「切段」「停」拆成三次比较，米数和停的否决在控制器。

**单步例子（按方法重建）**

```
当前段: turn left at the doorway
下一段: stop in front of the sofa
还没到最后一段，Arriving 关闭。

Seeing 候选（控制器已删掉贴墙的）:
  A 正前走廊
  B 左侧门口
  C 右侧家具
VLM 排序: B > A > C
控制器: 转向 B，只走一个短步。不让模型报「还剩 1.5 m」。

走够进度门之后:
  VLM 比较 H_stay=门口这一段 vs H_next=沙发
  若只支持一次 next，控制器不切。
```

## 4. 拆开包装：相对市面主流，特别在哪

这是冻结 VLM 的零样本 VLN-CE，低层是控制器而不是训练 waypoint predictor。同桌的有 Open-Nav（选点器训练过，LLM 选点）、LaViRA（大模型出方向和 stop，小模型出框，深度反投影）、Three-Step Nav（仍用 waypoint predictor，模型还要报地标距离）。

特别的地方是**答案形式**：同一观测、同一控制器，只把「比较两个选项」换成「直接给一个方向 / 一个是否到达」，SR 会掉。论文把这叫 role inversion。Seeing 这一换掉得最多（31 → 12）。

## 5. 拆掉包装：真实创新点

可以核对的，都在同一 100 条、同一控制器上：

- 比较式选方向 vs 直接承诺方向：SR 31.0 → 12.0，SPL 16.7 → 5.3。
- 比较式到达 vs 单帧绝对到达：SR 31.0 → 21.0。
- 去掉 Seeing：SR 31 → 14。去掉 Remembering：SR 25，OSR 仍 41（能靠近，段管理变差）。去掉 Arriving：SR 29。
- 模型变大有用，但接口不变：Qwen3-VL-4B SR 28，8B 31，32B 39，GPT-5.5 44。

包装句里不要直接信的：

- 主表里别的论文（LaViRA 36、Three-Step 34、AgenticNav 55）是从原文抄来的。他们自己写了控制器和 API 不同，不能当成同一实验的胜负。
- 「VLM 完全不判断停」不准确。VLM 仍比较当前帧和身后帧；停的门、否决和折返在控制器。
- 100 条是 Open-Nav 公开子集，不是完整 `val_unseen`。

## 6. 对比本项目实验

**相同**

- Habitat、R2R-CE、成功半径 3 m。
- 都想把「走到哪一段」和「走这一步」分开。
- 都碰到过：模型报一个进度数字，并不等于画面上真的到了。

**不同**

| | C²Nav | 本项目 |
|---|---|---|
| 模型看见的 | 候选 RGB + 文字 sketch | 一张前视 RGB |
| 模型输出 | 排序 / 二选一 | `STOP` / `FORWARD` / `TURN_*`，进度另报整数 |
| 米数 | 控制器用深度 | `commit_stop` 里模型按示例写 ~1.5 m |
| 切段 | 走够才问，还要重复支持 | `last_passed_number` 看当前帧，可一步就改 |
| waypoint predictor | 不用 | 不用 |

`eval_spatial_commit_stop` 失败是估距被示例钉死。这篇的对应设计是：不让模型输出剩余米数。`v1_subinstruction` 的 passed 更接近他们消融里的「绝对进度」：同一张图上直接判断过了几条。他们的 transition 消融里，改成绝对进度后 SR 从 31 降到 28，掉得比选方向那一刀小。

数字是 100 条点估计。不能和诊断集比。

## 7. 值得看、值得学到本项目的

1. **不可逆的决定不要让模型直接给绝对判断。** 停、长距离承诺，先比较两个具体选项（现在 vs 身后、这一段 vs 下一段）。
2. **切段前面加一个物理门**（真的走了一段），并且单帧不够。对着 `v1_subinstruction` 里进度几乎总是 0、或开局窗被标成走过。
3. **停了还能折返**（Walk-Back）只在控制器记账时成立。本项目 50 步掐停没有这条回路。

本阶段不实现：不改动作接口成排序、不接他们的控制器、不引入身后帧缓存，除非单独开一版并先写清要改什么。

## 8. 方法详细解释

评测文件是 Open-Nav 放出的 `OpenNav_R2R-CE_100`。默认骨干 `Qwen/Qwen3-VL-8B-Instruct`。成功要求停在 3 m 内，他们把这写成 correct final stopping，和 Open-Nav 代码里「走满 6/8 跳再量距离」不是同一接口。

Qwen3-VL-8B：NE 8.89，OSR 41，SR 31，SPL 16.7。GPT-5.5：NE 7.20，OSR 54，SR 44，SPL 29。OSR 高于 SR，仍有进圈但没停住的部分；Arriving 没有把它消掉。

去掉对比式 Transition 时 OSR 升到 43、SR 降到 26：更能靠近，段和停配合变差。这和「路过终点但结束时不在圈里」是同一类缺口。
