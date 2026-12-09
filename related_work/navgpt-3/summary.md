# NavGPT-3 精读：接口、实验与读表

- 核对：2026-10-17；依据本地 arXiv `2610.10787v2` LaTeX。
- [英文论文](paper.pdf) · [中文论文](paper_zh.pdf) · [来源与归档](README.md)。arXiv 预印本，未由模板推断会议接收。
- 实验教学另见 [VLN 实验读表指南](../../experiment/navgpt3/论文实验读表指南_NavGPT3.md)。这是论文分析，不是本项目新跑次。

## 1. 最精炼总结

NavGPT-3 将高层语言模型 Planner、观测/状态/工具接口（harness）、执行协调 runtime 与训练过的导航 VLA 组合。Planner 可以把 instruction 或剩余部分交给 VLA；VLA 根据四视图历史预测 waypoint，执行后返回路线关键帧与状态，Planner 决定修正、回溯、再委托或结束 episode。VLA 的停止只结束一次委托，最终任务停止权在 Planner。完整系统包含约 19.28M effective records 训练的动作策略，不能归为本项目的零样本四动作 VLM API。

## 2. 真实输入与输出

**系统总输入：** 路线 instruction、环境返回的视觉与移动观测、执行历史；harness 维护可见区域地图、已访问位置引用及注释。论文称真实目标距离和成功标签只供离线 evaluator。

**系统总输出：** 实际执行的导航轨迹、工具结果与显式 episode 终止；VLA 内部输出八个 agent-local waypoint，每步只执行第一个。

| 模块 | 是否训练 | 输入 | 输出 |
|---|---|---|---|
| Planner | 本研究不在线更新其权重；prompt/工具曾在 train 子集开发 | instruction、视图、路线关键帧、允许读取的状态与工具 | 带参数的工具调用；最终 terminate_episode |
| Harness | 无学习参数的接口与状态组织 | 观察、调用、轨迹、位置引用 | 校验后的执行、图片与结构化反馈、持久状态 |
| Runtime | 规则式权限与调度 | 线程状态、事件、优先级 | 运动控制权保留、转交、撤销与恢复 |
| NavGPT VLA | **训练** Qwen3-VL-Instruct + MLP 动作头 | instruction，至多 16 次观察，每次前/右/后/左四图 | 八个累计 `(x,y,θ)`；只执行第一个后重新预测 |
| Codec allocation | 规则式分配，模型在相应输入格式上训练 | 时序、相机方向、低分辨率相邻帧像素变化 | 在固定视觉 token 预算内调整每张图的分辨率/token |
| 环境与移动执行 | 执行模块 | waypoint / 合法工具动作 | 实际位移、碰撞/停止状态、后续观察 |

waypoint 指期望到达的位置与朝向；Planner 本身不直接回归这八个数。Codec 在这里是按图像变化分配视觉预算的规则，不是训练一个视频压缩器。地图只展示已观察区域；不能将其描述为公开全场景地图。图中的位置引用是论文接口概念，本项目仍不把它引入 prompt。

## 3. 流程描述

1. 初始化 instruction、环境与空的路线状态；Planner 读取允许提供的当前观察。
2. Planner 选择观察、相对移动、地图、语义注释或导航委托等可用工具。
3. 若委托 VLA，VLA 持续接收 instruction 和视觉历史，预测八个 waypoint，逐次执行第一个。
4. 委托因 VLA stop、委托预算、episode 预算或中断结束；返回最多八张路线关键帧、终点视图与执行状态。
5. Planner 用返回证据检查 instruction，必要时回溯、局部修正或再次委托。
6. Planner 显式终止 episode，离线 evaluator 计算目标距离、成功与路径指标。工具操作结束不等于 episode 成功。

```mermaid
flowchart TD
    A[Instruction 与当前观察] --> B[Planner 选工具]
    B --> C[Harness 校验与组织上下文]
    C --> D[Runtime 授权执行]
    D --> E[可选 VLA 预测 waypoint]
    E --> F[环境执行与新观察]
    D --> F
    F --> G[路线关键帧 终点视图 执行状态]
    G --> B
    B --> H[显式终止 episode]
    H --> I[离线 SR SPL NE OSR nDTW]
```

**单步具体例子（按方法重建的教学示意，非实验日志）：** instruction 为“离开卧室，经过走廊桌子，在楼梯前停下”。Planner 可以把整句或剩余 sub-instruction 委托 VLA；四视图和历史进入 VLA，输出八个 waypoint，只执行第一个，并继续观察。委托返回后，最多八张关键帧与终点视图让 Planner 发现桌子已经经过、当前位置尚未满足楼梯前停止要求，于是重新委托或修正。其接口不强制输出 K 个外部候选点、固定文字观察或数值 passed；不能把本项目的解析字段套到这篇论文。最终 terminate_episode 与 VLA stop 分开。

## 4. 拆包装：相对市面主流特别在哪

归类为**训练 VLA + 高层语言模型与工具的分层 VLN-CE 系统**。区别于零样本 LLM 在固定候选 viewpoint 中逐步选点，也区别于单独训练一个导航策略。论文把持久空间状态、执行反馈、可撤销的局部任务结束、回溯工具与异步执行协调作为系统的一部分；VLA 用跨任务/跨具身数据训练。

## 5. 拆包装：真实创新点与证据

- 工具与上下文组织：Table 3、视觉 prompt 组织实验；高 SR 配置未必同时具有最高效率。
- Planner/VLA 协作：VLA 减少 Planner 交互、降低动作更新间隔；是否提升 SR 依赖 Planner 和工具，不能笼统说加 VLA 必然更准。
- Codec 分配：固定 token 总预算，结合变化、时序与方向；在不同训练范围与模型规模下消融，其收益不完全一致。
- Runtime 协调：实机 matched 2×2 比较重叠执行与优先级监控，减少混淆检测器质量和调度贡献的风险。
- human-level 是与离散英语 RxR 人类参考的数值比较，非严格同条件 CE 人机试验。完整系统的高结果也不能包装成零样本 API 成绩。

## 6. 对比本项目实验

| 维度 | NavGPT-3 | 本项目 |
|---|---|---|
| 主任务 | R2R-CE / RxR-CE | R2R-CE |
| 策略训练 | 训练 4B/8B VLA；Planner 权重不在线更新 | 不训练导航策略 |
| 视觉 | 四视图与时序历史 | 前视 RGB 640×480 |
| 动作接口 | 工具、学习 waypoint、回溯、地图引用 | STOP / MOVE_FORWARD / TURN_LEFT / TURN_RIGHT |
| 终止分工 | VLA stop 结束委托，Planner 结束 episode | 走路模型或系统 STOP；进度由当前变体处理 |
| 预算 | 论文 episode 500 环境步，委托 200；另有 turn/timeout | 评测循环 50 步掐停 |
| 数字范围 | Table 6 完整 split；Table 3/5 子集 | 当前为很小的诊断集 |

不能把本项目 SR 与 81.51 直接排名；既没有对齐样本，也没有对齐观察、训练、执行和预算。地图/位姿/控制器支持也要列为系统输入条件，而不能把提升完全归因 prompt。

## 7. 值得学到本项目的

- 分开解释“某段执行结束”和“整条 instruction 完成”，避免 stop、passed 与 episode 成功相互替代。
- 观察、历史与执行反馈应提供判断进度所需的证据；光让模型输出一个数字，不代表它获得了证据。
- 用消融验证是否有效，同时看 SR、OSR、SPL 与成本；不要只引用完整系统最好结果来论证某一个模块。
- **本阶段不实现**训练 VLA、地图/回溯工具、线程 runtime、局部规划器或论文中的位置引用。此处是阅读所得，不是已授权的实验修改。

## 8. 方法详细解释与实验数值

### VLA、训练与视觉预算

`Section/Method.tex`：VLA 初始为 Qwen3-VL-Instruct，MLP 输出 24 维，即八个 `(x,y,θ)`。训练导航用轨迹 MSE，语言/QA/grounding 用 next-token loss；导航样本不承担 next-token 监督，QA/grounding 不把空轨迹当零位移学习。完整混合 83 来源、11 类、约 19.28M effective records，记录不是独立 episode，部分路线被不同视图或变体复用。

`AppendixC_AllocationDetails.tex`：评测 VLA 的视觉预算 3,072 token，最多 16 次观察，相机权重前/右/后/左为 `(2,1,0.5,1)`，每图上下限 4 / 196；视觉预算随机化属于训练设置。变化分数来自连续保留帧的 64×64 RGB 缩略图绝对差，不需要光流网络。论文图中的 flow/mask 用于解释变化，不是 allocator 的额外输入。

本地 LaTeX 提供工具、任务 prompt 的内容描述，但未给出完整可直接复制的系统 prompt 原文；不补造一份并称作论文 prompt。

### Table 6 主表

源：`Tables/tab_sota.tex`，全 R2R-CE / RxR-CE Val-Unseen。以下数值在 0–100 尺度，NE 为米。

| 配置 | R2R NE / OSR / SR / SPL | RxR NE / nDTW / SR / SPL |
|---|---|---|
| NavGPT VLA 4B | 3.32 / 81.67 / 74.33 / 68.13 | 2.87 / 75.79 / 81.41 / 69.86 |
| NavGPT VLA 8B | 2.97 / 82.49 / 76.94 / 70.61 | 2.65 / 76.74 / 82.39 / 70.56 |
| NavGPT-3 Opus 5 + 8B VLA | 2.77 / 84.07 / 79.01 / 70.16 | 2.27 / 75.09 / 84.80 / 69.85 |
| NavGPT-3 Astra + 8B VLA | 2.18 / 86.99 / 81.51 / 70.42 | 1.56 / 78.47 / 90.43 / 74.31 |

R2R Astra 的 SR +4.57 点、SPL -0.19 点；RxR 的 SR +8.04 点、nDTW +1.73、SPL +3.75。其他方法中 Robostral 的 R2R SPL 74.2 高于本系统，不能宣称主表所有指标第一。Opus 在 RxR 的 SR 上升但 nDTW/SPL 下降，说明终点与整段路线要分别解释。

### 子集、预算与主张边界

- Table 3 的 100 条消融：Astra basic SR72；无 VLA 的 Map+Backtrack SR83；完整系统 SR82，tokens 从 basic325.0k降到155.0k，平均动作更新间隔由 Planner 决策转为 VLA 0.78s。
- Table 5 检查间隔：None→16 step 的 SR77→83，SPL67.51→77.36，tokens179.2k→2319.5k。需要同时报告预算。
- RSI 开发用另一组 train100 条，评测用固定 val_unseen100 条；完整主表使用全集，不将这三类数字混写。
- Appendix E：子集与全集描述统计相近不等于代表性证明；OpenNav 公共文件和 v1.3 的100条初始 heading 全不同，作者修正。
- Human 行脚注：90.4 SR / 77.7 nDTW 是离散英语 RxR 人类值，论文系统为 CE；公开项目页也说明差异。
- ObjectNav Table7 有版本、subset 和更严格 stop差异；Appendix E matched500条更适合做系统对照。EQA 的裁判模型变化需另查，不能当 SR 同一个问题。
- `Experiment.tex` 的 basic四工具描述与 Appendix A“full configuration 无 primitive motion tools”一句存在接口表述出入；需要实际配置核对，不能自行消除。
- 没有独立运行或审计全部发布代码；本文总结依据论文与已核对官方发布信息，不能称为已复现。
