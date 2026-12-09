# VLN 实验指标与读表指南：以 NavGPT-3 v2 为例

核对日期：2026-10-17。示例论文为本项目已保存的 NavGPT-3，arXiv `2610.10787v2`（2026-10-12）。这是预印本，arXiv 页面未注明会议接收；不能由 LaTeX 模板名 `iclr2027_conference` 推断已被 ICLR 接收。这里只解释与核对实验，不改任何导航代码或评测口径。

**先确定实验条件，再解释数字。VLN 没有跨数据集、跨训练方式、跨动作接口都通用的“行业准确率”。** SR 是完整 episode 的成功比例，不能解释为每个动作或每句话的准确率。

2026-10-17 补充：按“是否导航训练 × 旗舰 API / 开放权重 / 经济 API”整理的新结果与费用，见[方法效果分类](../../related_work/方法效果分类_零样本与训练_API与开源.md)。近期零样本子集结果已出现约 80% SR，不能用本篇中的较早代表例子概括所有零样本方法；完整 split 与 100 条子集仍需分开。

## 1. 一次导航怎样被计分

一个 episode 开始于初始位置和朝向，模型得到 instruction，根据观察执行动作，最终停止或被预算限制终止。评测器保存实际轨迹，并与目标和参考路线比较。真实目标坐标、真实距离、成功标签可供离线评测使用，不意味着允许作为策略输入。

记第 i 条 episode 的实际轨迹为 P_i，终点为 p_i，目标位置为 g_i；d 为规定的距离函数，成功阈值为 τ，S_i 是该 episode 的成功标记；l_i 是起点到目标的最短可通行距离，L_i 是实际走过的路径长度。以下按典型 R2R / R2R-CE 规则讲解，其他任务需要核对成功条件。

| 指标 | 计算与单位 | 回答什么 | 易误读之处 |
|---|---|---|---|
| NE ↓，Navigation Error | 单条 d(p_i,g_i)，全体取均值；米 | 最后离目标多远 | 通常是绕开障碍的最短可通行距离；不是图像距离。均值不描述所有 episode |
| SR ↑，Success Rate | (1/N)ΣS_i；常乘 100 | 多少任务在目标附近结束 | 常见阈值 3 m；正常成功还涉及 STOP / 终止规则。不是“每步正确率” |
| OSR / OS ↑，Oracle Success Rate | (1/N)Σ1[min_{p∈P_i}d(p,g_i)<τ] | 多少轨迹曾经到过目标附近 | Oracle 只是假设沿这条轨迹能选对停止时刻，不会修复路线，也不等于作弊规划器 |
| SPL ↑，Success weighted by Path Length | (1/N)Σ S_i·l_i/max(l_i,L_i) | 成功并且走得高效吗 | 必须逐条先算再平均，不能用 SR 乘总体平均长度比代替 |
| TL / PL，Trajectory / Path Length | 实际移动距离累计，再平均；米 | 走了多少路 | 早停和原地卡住也会很短，因此单独没有“越小越好”的结论；转向耗时不一定计入距离 |
| nDTW / NDTW ↑ | 实际路线与参考路线做保持顺序的动态时间规整，再归一化 | 是否依次走过指令对应的路线 | 78 分不是 78% 的句子执行正确；不能当成另一种成功率 |
| SDTW / sDTW ↑ | 单条 S_i·nDTW_i，再平均 | 成功且符合参考路线吗 | 失败 episode 得 0；不是只对成功样本取平均 |
| CLS ↑ | 参考路线覆盖程度 × 长度匹配分数 | 覆盖了参考路线多少，长度是否合理 | 与 nDTW 衡量方式不同，不要把覆盖直接当作对顺序的完整刻画 |

距离、轨迹重采样、近似 DTW、碰撞和终止的具体实现需跟随 benchmark。离散导航常用导航图最短距离；连续环境的 NE 通常用 navmesh 测地距离；nDTW 的点间代价可能使用图距离或坐标距离，不能未经核对把所有论文实现视为一样。

常用公式：

\[
\mathrm{SR}=\frac1N\sum_i S_i,\qquad
\mathrm{SPL}=\frac1N\sum_i S_i\frac{l_i}{\max(l_i,L_i)}.
\]

\[
\mathrm{nDTW}(R,P)=\exp\left[-\frac{\mathrm{DTW}(R,P)}{|R|\tau}\right],\qquad
\mathrm{SDTW}_i=S_i\mathrm{nDTW}_i.
\]

前两式依据 [On Evaluation of Embodied Navigation Agents](https://arxiv.org/abs/1807.06757)，后两式依据 [General Evaluation for Instruction Conditioned Navigation using Dynamic Time Warping](https://arxiv.org/abs/1907.05446)。CLS 依据 [R4R 原论文](https://aclanthology.org/P19-1181/)。

统一单位后通常有 `0 ≤ SPL ≤ SR ≤ OSR ≤ 1`，SDTW 也不超过 SR、nDTW。表中四舍五入可能产生极小表观差异。`0.8` 与 `80` 常只是 0–1 / 0–100 的区别；NE 的 2.18 则是米。

## 2. 用四条虚构轨迹手算

**以下完全是教学示例，不是任何论文或项目跑次。** 假设每条最短距离均为 10 m，成功阈值 3 m，终止规则相同。

| Episode | 实际长度 L | 最终 NE | 曾到过 3 m 内 | 成功 S | 单条 SPL |
|---|---:|---:|---|---:|---:|
| A | 10 m | 1 m | 是 | 1 | 10/10=1 |
| B | 20 m | 2 m | 是 | 1 | 10/20=0.5 |
| C | 20 m | 5 m | 是，之后离开 | 0 | 0 |
| D | 8 m | 6 m | 否 | 0 | 0 |

SR=2/4=50%；OSR=3/4=75%；NE=(1+2+5+6)/4=3.5 m；SPL=(1+0.5+0+0)/4=37.5%；TL=14.5 m。

- C 解释了 OSR 高于 SR：同一条已走出的轨迹有成功停止机会，但实际终止时没成功。
- D 解释了为什么“路径短”不自动好：它可能过早停止。
- B 解释了为什么 SR 不区分走直路和绕路，而 SPL 会区分。
- 即使两条路线都到终点，绕过指令要求的中间区域也可能降低 nDTW。

## 3. 数字之间能看出什么

| 观察 | 可提出的诊断 | 还需要看什么 |
|---|---|---|
| OSR 高、SR 明显低 | 曾经接近目标，停止时机或后续移动可能有问题 | 轨迹、STOP 原因、是否系统掐停 |
| OSR 和 SR 都低 | 很多路线从未接近目标 | 地标识别、动作执行、碰撞、路线与进度 |
| SR 上升，SPL 不升或下降 | 新成功的代价或成功样本构成发生变化 | 路径长度、回溯、逐 episode 配对比较 |
| SR 高，nDTW 低 | 到达终点但参考路线执行可能较差 | 是否跳过中间路段，采样与 DTW 实现 |
| NE 均值下降，SR 没变 | 失败样本可能靠得更近但未跨成功阈值 | 距离分布、逐条结果 |
| SR 高但延迟、成本很大 | 性能可能依赖更多推理或执行预算 | token、调用数、端到端时间、GPU 和费用 |

这些是诊断假设，不能单凭汇总指标认定某个模块导致失败。SR 不直接评估碰撞、安全、能耗或实时性，需要额外记录相应指标。

## 4. 为什么 19% 的论文仍有研究价值

本项目里存在真实例子：Open-Nav，官方仓库标注 ICRA 2025。

- 本地 `../../related_work/opennav/source/main.tex:235`：仿真评测约 100 条 R2R-CE episode。
- 同文件 `:290` 起：表头为 TL / NE / nDTW / OSR / SR / SPL。
- Llama3.1：NE 7.25，OSR 23，SR 16，SPL 12.90。
- GPT-4：NE 6.70，OSR 23，SR 19，SPL 16.10。
- 同表 DiscussNav-GPT4：SR 11、SPL 10.51；Random：SR 2、SPL 1.50。
- 论文的零样本范围是无需训练其 LLM 导航决策；系统仍使用预训练 waypoint predictor 和感知模型，不能说整个系统从未训练。

其研究问题是现成、尤其开源 LLM 能否结合感知与结构化推理进行零样本连续导航。论文价值还取决于同条件基线、机制证据、泛化、复现与当时进展，不能由 SR 单值推断审稿理由。反过来，今天报告 19% 并不会自动成为有价值的贡献，必须有相应研究问题和证据。

来源：[Open-Nav 原论文](https://arxiv.org/abs/2409.18794)、[官方仓库与 ICRA 状态](https://github.com/YanyuanQiao/Open-Nav)。

## 5. 截至核对日期的代表结果：用来定位条件，不作为统一排名

| 方法 | 训练 / 系统条件 | 评测范围 | SR | SPL |
|---|---|---|---:|---:|
| Open-Nav-Llama3.1 | 零样本 LLM 决策，预训练 waypoint | R2R-CE 约 100 条 | 16.0 | 12.90 |
| Open-Nav-GPT4 | 同上，换成 GPT-4 | 同论文子集 | 19.0 | 16.10 |
| CA-Nav | 无 VLN 策略训练，感知模型 + RGB-D/位姿 + 地图控制 | R2R-CE 完整 val_unseen | 25.3 | 10.8 |
| Three-Step Nav，GPT-5 | 零样本规划，预训练 waypoint | R2R-CE 100 条 | 34.0 | 29.12 |
| LaViRA，Gemini-2.5-Pro + Qwen-32B | 零样本规划与视觉接地，深度 + FMM | R2R-CE 100 条，3 次 | 38.3±0.6 | 28.3±0.9 |
| C²Nav，GPT-5.5 | 冻结 VLM 比较决策，RGB-D/位姿控制，无学习 waypoint | OpenNav R2R-CE 100 条 | 44.0 | 29.0 |
| NavGPT-3，Astra 无 VLA 工具配置 | 现成 Planner + Map / Backtrack；不调用导航 VLA | 论文 R2R-CE 100 条消融子集 | 83.0 | 69.04 |
| NavGPT VLA 8B | 大规模训练过的动作策略 | 完整 R2R-CE val_unseen | 76.94 | 70.61 |
| NavGPT-3，GPT-6 Astra + 8B VLA | Planner + 训练策略 + 观测地图与回溯工具 | 完整 R2R-CE val_unseen | 81.51 | 70.42 |
| 同一个 NavGPT-3 系统 | 同上 | 完整 RxR-CE val_unseen | 90.43 | 74.31 |

以上是论文报告的代表值；早期与部分近期零样本方法为十几到四十多，而 NavGPT-3 的强 Planner 加空间工具、**不调用 VLA** 的消融已在其 100 条上达到 83。完整训练及系统结果可在特定协议上达到七八十甚至 RxR-CE 九十。因此不能建立“零样本只能二三十、训练才能八十”的固定分界。这是有限样本构成的认识参照，不是行业均值或最新全球排名。各方法有不同传感器、控制器、API 和版本；不能用这个表直接归因某方法更优。特别是 RxR-CE 得分高于 R2R-CE，不能据此推断 RxR 普遍更容易。

额外来源：[CA-Nav](https://arxiv.org/abs/2412.10137)、[Three-Step Nav](https://arxiv.org/abs/2604.26946)、[LaViRA](https://arxiv.org/abs/2510.19655)、[C²Nav](https://arxiv.org/abs/2609.15142)。数值同时核对了本地各篇 LaTeX。

## 6. 实读 NavGPT-3 Table 6：主结果

源文件：`../../related_work/navgpt-3/source/Tables/tab_sota.tex`。`\caption` 明确写 full R2R-CE / RxR-CE Val-Unseen；R2R-CE 全集为 1,839 条，见 Appendix E 及 `tab_subset_audit.tex`。RxR 语言与 episode 清单应继续按公开评测配置核对，不能将不同语言、Guide/Follower 或 challenge 划分混用。

LaTeX `\label{tab:sota}` 是内部引用名；编译后的英文 PDF 对应 Table 6。

```tex
... & NE$\downarrow$ & OSR$\uparrow$ & SR$\uparrow$ & SPL$\uparrow$
NavGPT VLA & 8B & 2.97 & 82.49 & \mc{23}{76.94} & \mc{24}{70.61} ...
... & GPT-6 Astra & ... 2.18 ... 86.99 ... 81.51 ... 70.42 ...
```

`\mc` 为表格颜色包装，阅读指标应取其第二个参数，前面的颜色参数不能当试验数。

### 6.1 R2R-CE 的逐行理解

| 方法 | NE ↓ | OSR ↑ | SR ↑ | SPL ↑ |
|---|---:|---:|---:|---:|
| NavFoM 7B（由本表引用） | 4.61 | 72.1 | 61.7 | 55.3 |
| Qwen-RobotNav 8B（由本表引用） | 3.53 | 78.5 | 72.1 | 66.6 |
| Robostral Navigate 8B（由本表引用） | 3.20 | 81.3 | 77.4 | **74.2** |
| NavGPT VLA 8B | 2.97 | 82.49 | 76.94 | 70.61 |
| NavGPT-3，Opus 5 | 2.77 | 84.07 | 79.01 | 70.16 |
| NavGPT-3，GPT-6 Astra | **2.18** | **86.99** | **81.51** | 70.42 |

同一个 8B VLA 加上完整 Astra 系统后，SR 增加 **4.57 个百分点**，NE 减少 0.79 m，OSR 增加 4.50 个百分点，但 SPL **减少 0.19 个百分点**。这支持完整系统提高终点成功率，不支持“所有指标都提升”。表内最高 SPL 属于 Robostral；该比较是不同训练数据、结构和完整系统的公开结果比较，不能将差值全部归因 Planner。

OSR 86.99 与 SR 81.51 相差 5.48 个百分点，意味着按同一成功口径，约 5.48% episode 的已生成轨迹曾进入成功区而最终没成功。它提示检查停止及后续行为，但不证明其余失败都能靠改 STOP 修好。

若查看 SPL/SR，VLA 约 0.918，完整系统约 0.864，等于成功 episode 中效率因子的均值；成功样本集合也发生变化，不能直接推出每一条路径都变长。

### 6.2 RxR-CE 的成功与路线质量

| 方法 | NE ↓ | nDTW ↑ | SR ↑ | SPL ↑ |
|---|---:|---:|---:|---:|
| NavGPT VLA 8B | 2.65 | 76.74 | 82.39 | 70.56 |
| NavGPT-3，Opus 5 | 2.27 | 75.09 | 84.80 | 69.85 |
| NavGPT-3，GPT-6 Astra | 1.56 | 78.47 | 90.43 | 74.31 |

Astra 相对 VLA 增加 8.04 个 SR 百分点，nDTW 增加 1.73 分，SPL 增加 3.75 分。Opus 的 SR 虽增加 2.41 点，nDTW 与 SPL 却下降，再次说明到达率与路线质量需要分别读。

`Model=GPT-6 Astra` 或 `Opus 5` 是高层 Planner 名称，两行仍包含同一个训练过的 8B VLA。论文 VLA 训练混合约 19.28M effective records；它们是训练样本计数，不是 1,928 万条独立路线。不能把 81.51 当作“裸 API + prompt”的成绩。

### 6.3 人类参考的脚注

`tab_sota.tex:4` 明确标注 Human 行为 English RxR Val-Unseen，**measured in DE**。系统行在 CE，人类在离散导航图中执行，因此 90.43 vs 90.4 是跨执行协议的参考。作者使用 human-level 表述；稳妥解读是其汇总数字接近引用的人类参考，不代表严格同条件人机试验，也不代表所有真实机器人任务达到人类水平。

官方项目页也注明这个差异：[NavGPT-3 项目页](https://metacognitionai.github.io/NavGPT3/)。

## 7. 实读 Table 3 / 5：消融与预算

Table 3 对应 `Tables/tab_planner_tools.tex`；这些是相同 100 条子集上的条件比较，不是完整 1,839 条。Astra 部分：

| 配置 | SR | SPL | tokens / episode |
|---|---:|---:|---:|
| Basic | 72 | 62.26 | 325.0k |
| Basic + Map + Backtrack，无 VLA | **83** | 69.04 | 190.8k |
| Basic + VLA | 75 | 67.83 | 227.9k |
| Basic + VLA + Map + Backtrack | 82 | **69.12** | **155.0k** |

读法：空间工具有帮助；VLA 与完整工具结合显著减少 Planner 交互与 token，但这个子集上并没有超过 tools-only 的 SR。83 vs 82 是 100 条里差一条，未报告相应配对不确定性时不应夸大优劣。该表中的跨 Planner 比较还同时改变 provider scaffold，作者明确不能解释为纯模型能力排名。

Table 5 `Tables/tab_interrupt.tex`：不周期检查时 SR 77、SPL 67.51、tokens 179.2k；每 16 个 VLA step 检查时 SR 83、SPL 77.36、tokens 2,319.5k。提升需要约 12.94 倍累计处理 token。正文指每次检查重读历史上下文，所以这个量不是唯一文本字数。Inference 不含通信及 harness 开销，reaction 不等于机器人刹停延迟；VLA 本地算力也不能因为 API 表里未收费就视为免费。

另一个不同的 100 条集用于 RSI 开发，来自 train，不能与 val_unseen 消融子集混用。原文的训练集开发最好 81%、消融 82/83%、完整主表 81.51% 属于不同实验。

## 8. 读表之前先写下这些条件

1. 任务：路线跟随、ObjectNav、REVERIE 物体指认、EQA？不同任务的 SR/Acc 不混比。
2. 数据与版本：R2R 还是 R2R-CE；RxR 哪种语言；哪个 release？
3. split：val_seen、val_unseen、test-unseen；是否在评测集调过 prompt？
4. 样本：完整 split 或固定子集，N、多次运行与平均方式；同一路线多条描述也可能相关。
5. 训练：导航策略是否训练，导航数据量、预训练 waypoint 与感知模型；“zero-shot”覆盖哪个模块？
6. 输入与动作：前视/多视角，RGB/RGB-D，位姿、地图；四动作、学习 waypoint、全局已知图还是在线建图？
7. 预算与物理：最大步数、调用次数、超时、碰撞/sliding、回溯和探索是否计入长度？
8. 成功与停止：半径、距离定义、主动 STOP 或系统终止、失败/超时/API 错误如何计入分母？
9. 证据强度：相关工作数字引用还是统一重跑；均值±标准差、置信区间、同 episode 配对分析？
10. 成本：端到端时间、反应时间、输入/输出/cached token、API 费用、本地 GPU。

主结果表回答完整系统表现，消融回答某组件的证据，泛化表回答换环境或任务表现；定性视频解释机制，不代替总体成功率。

## 9. 与本项目对照

当前项目为前视 RGB 640×480、现成 VLM API、四种离散动作、前进 0.25 m / 转向 15°、3 m 成功半径，评测循环在 50 步触发系统 STOP。NavGPT-3 使用训练 VLA、四视图、地图/回溯等工具，论文 episode / delegation 上限 500 / 200 环境步，还设置 Planner 200 turn 与 2,400 s 超时。动作语义不同，步数不能换成完全等价的米制预算；本项目仅前进动作计，50 步即便全向前也只有 12.5 m。

因此现有 3 条或 9 条诊断集不应与它的 81.51 直接排名。诊断实验研究早停、进度等失败机制；论文主结果需要固定集合、同模型与同预算对照，并报告 SR / SPL / NE / OSR / N。一个 episode 在 N=3 时改变 SR 33.3 个百分点，在 N=100 时改变 1 点，在 N=1,839 时约改变 0.054 点。

若把 100 条看作近似独立二项试验，19/100 的 Wilson 95% 区间约为 12.5%–27.8%；这只是统计教学示意，不是 Open-Nav 报告的区间，且不能涵盖场景相关、路线重复或模型漂移。重复运行的标准差同样不是跨场景泛化置信区间。

## 10. 本次核对的边界

- 已逐项核对本地 v2 主表、消融、预算、子集审计与人类脚注；网站用于版本和发布状态确认。
- 没有运行 NavGPT-3 或独立复现它的结果；主表的其他方法是该论文引用值。
- Appendix E 明确提示 OpenNav 子集与 R2R-CE v1.3 的初始朝向有差异，作者修正后评测；相同 episode ID 不足以证明相同执行协议。
- Table 7 ObjectNav 含不同版本/样本与停止口径，Appendix E 的 matched-episode 表更适合分析系统差异；EQA 的 LLM judge 变化也是独立混杂因素。
- `Experiment.tex` 描述 basic 四工具一直存在，但 Appendix A 的末句写 full configuration 没有 primitive motion tools。这处接口表述需对照实际发布配置再解释，不用自己的猜测消除。
- 阅读指标和源码并不授权改实验；本次没有改 `eval_spatial`、`src/evaluator.py` 或运行策略。
