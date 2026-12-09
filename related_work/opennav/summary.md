# Open-Nav 精读总结

- 论文：Open-Nav: Exploring Zero-Shot Vision-and-Language Navigation in Continuous Environment with Open-Source LLMs（ICRA 2025）
- arXiv：[2409.18794](https://arxiv.org/abs/2409.18794)
- 依据：`source/main.tex`（表、公式、prompt 原文）；图只在 `paper.pdf`；停靠怎么发生以官方仓库 `vlnce_baselines/common/base_il_trainer_llm.py` + `navigator/prompts.py` 为准（论文没写清）
- 本项目对照：Habitat + R2R-CE，VLM 逐步输出 `STOP` / `MOVE_FORWARD` / `TURN_LEFT` / `TURN_RIGHT`；主基线 `eval_spatial`

---

手动总结：  
1.本地部署开源文本大模型，不是多模态的  
2.是选点类型的，选点器在室内 RGB-D 上训练过，LLM负责拆进程，判断选哪个点，现在进度在哪了
3.输入是全向的深度图+RGB图
4.停下来：开局把 instruction 拆成动作行，用行数定死高层选点次数：不超过 6 行就走 6 次，超过 6 行就走 8 次。次数到了，训练循环直接结束这条 episode，再用最后位置到目标的距离判断成功
## 1. 最精炼总结

Open-Nav 用开源 LLM 做 VLN-CE 导航器，但 LLM 不迈步、不转向、也**不输出 STOP**：每步由训练过的 waypoint predictor 从全景 RGB-D 提出周围可站的点，SpatialBot / RAM 把场景写成字，LLM 按「拆指令 → 估进度 → 选点」选出下一个落脚点，控制器走过去。停靠是训练循环在走满 **6 或 8 次**高层选点后强制结束（次数由拆出的动作条数决定），再看最终位置是否 ≤3 m。零样本只覆盖选哪个点。仿真 SR 约 16（Llama）/ 19（同框架 GPT-4），接口与本项目的四动作 VLM 不同，数字不能直接比。

## 2. 真实的输入与输出



### 简洁

**总输入：** R2R-CE instruction；每步当前位置的 12 向 RGB + 12 向 depth（起点由 episode 给定）。

**总输出：** 一条最多 6 或 8 次高层选点的连续轨迹，以及强制结束时的最终位置。成功 = 该位置距目标 ≤ 3 m（真机 2 m）。逐步策略输出永远是「下一个方向点」；代码里没有 LLM 可发的 `STOP`。

各模块：


| 模块                        | 谁在跑                        | 训练？ | 输入                     | 输出                                         |
| ------------------------- | -------------------------- | --- | ---------------------- | ------------------------------------------ |
| Waypoint Prediction       | DCVLN 网络                   | 是   | 12 向 RGB-D             | K 个相对当前位姿的 `(角度, 距离 m)`                    |
| Scene Perception          | SpatialBot + RAM（不是导航 LLM） | 否   | RGB-D（及候选点附近观察）        | 空间描述 D_{\text{spatial}} + 物体集合 o_i（**文字**） |
| Instruction Comprehension | **导航 LLM**（另一次 prompt）     | 否   | 整句 instruction         | actions + landmarks                        |
| 历史摘要 T_{\text{text}}      | **导航 LLM** 自己写             | 否   | 过往文字观察 + 过往推理          | 压缩后的轨迹摘要                                   |
| Progress Estimation       | **导航 LLM**（第二阶段 prompt）    | 否   | 分解结果 + T_{\text{text}} | 「做到哪了」的文本                                  |
| Decision Making           | **导航 LLM**（第三阶段）           | 否   | 拼盘写进 prompt            | **永远**输出一个 viewpoint ID（0–11 中有候选的那些）；即使 thought 写「已完成」也必须选点 |
| 何时结束 episode            | 训练循环（不是 LLM）               | —   | 已走步数 vs `step_length`（动作条数≤6 则为 6，否则 8） | 强制 `done`；成功按最后位置 ≤3 m 自己算，不发 Habitat `STOP` |
| 下游执行                      | waypoint 控制器               | —   | 选中的 `(角度, 距离)`         | 走到该点                                       |


STOP 不是「不选点」。导航 prompt 第 7 条写明：即使认为 instruction 已完成，Prediction 仍必须是 Candidate Viewpoint IDs 里的一个数字。`stop_flag` 在代码里初始化后从未被置 True。评测约 100 条随机 episode，不是完整 `val_unseen`。

### 详细

**环境。** 12 张图围成一圈（0°, 30°, …, 330°），RGB 和 depth 成对。Habitat 低层仍是移动方向和距离，但这个接口不对 LLM 开放。

**Waypoint Prediction。** 把连续 Habitat 收成「周围能站的几个点」。这是整条链里真正处理连续空间、避障、落脚点的模块。

1. 12 张 RGB、12 张 depth 各进一个 ResNet50，每张图变成一个特征向量（压缩后的视觉摘要）。
2. **线性融合**：同一朝向的 RGB 向量和 depth 向量首尾拼接（公式里的 \parallel），再乘矩阵 W_m。就是一层全连接，不是新的融合网络。
3. **相邻视角 Transformer**：12 个朝向围成一圈。每个朝向做注意力时只看自己和左右邻（相差 30°），避免把对面墙壁和当前走廊混在一次注意力里。
4. MLP 把每个朝向变成「沿这个方向、不同距离好不好走」的分数。12 个方向拼成一张 **热力图**：以机器人为原点的极坐标格子（角度 × 距离），分数高 = 适合当下一个站立点。不是温度，是落脚点置信度。
5. **NMS（非极大值抑制）**：门口往往是一片高分格子。NMS 只留局部峰值、压掉几乎重合的格子，避免五个点都挤在同一扇门里。峰值就是 K 个 waypoint。

输出是稀疏候选，不是完整可通行地图；点与点之间怎么走，由下游控制器执行。

**Scene Perception。** SpatialBot 吃 RGB + depth，写出带距离 / 空间关系的描述。RAM 吃 RGB，检出物体。两路都变成字。

**LLM Navigator**（本地 Llama3.1-70B / Qwen2-72B / Gemma2-27B / Phi3-14B，**纯文本，不看图**）。同一类模型、不同 prompt，分成三阶段：拆指令、估进度、选点。历史摘要也是它写的。看图的是 SpatialBot / RAM，不是它。

决策里论文把两件事都叫成 CoT，要分开：拼进 prompt 的候选点/指令/历史/进度/观察是**输入**；模型写出来的 decision thought 才是**输出思维链**；最后多一个选点。

---



## 3. 流程描述

**一条 episode**

1. 拿到 instruction。
2. 指令理解（偏开局一次；正文未写死每步重跑）：拆成 actions + landmarks。
3. 重复直到 `current_step == step_length`（6 或 8，由拆出的动作条数决定），**不是**直到模型说停：
  1. 在当前位置拍 12 向 RGB-D。
  2. Waypoint predictor → K 个 `(角度, 距离)`，按 30° 扇区编成方向 ID 0–11（有候选的才进列表）。
  3. SpatialBot + RAM → 当前场景 / 各候选点的文字观察。
  4. 进度估计（仍是导航 LLM）：对照分解后的指令和历史摘要，按序判断做到哪一步。
  5. 决策：拼盘写进 prompt；LLM 生成 thought，并**必须**选出一个方向 ID。Direction 0 是正前方那个 waypoint（带距离），不是原地停留。
  6. 控制器按该点的 `(角度, 距离)` 走过去（Habitat 高层 action 4）；历史摘要追加。
4. 步数用尽则强制结束。成功：最终位置距目标 ≤ 3 m（代码自己算 `distance[-1]<=3`，不是官方 VLN-CE 的发 `STOP`）。

**一步里谁把什么交给谁**

```mermaid
flowchart LR
  RGBD["12向 RGB-D"] --> WP["Waypoint predictor<br/>训练过"]
  RGBD --> SP["SpatialBot + RAM<br/>看图写字"]
  WP --> K["K 个 (θ, d)"]
  SP --> TXT["文字观察"]
  I["instruction"] --> DEC["导航 LLM<br/>拆指令"]
  DEC --> AL["actions + landmarks"]
  AL --> PE["导航 LLM<br/>进度估计"]
  H["T_text<br/>也是导航 LLM 写的"] --> PE
  PE --> ST["做到哪了"]
  K --> LLM["导航 LLM 决策"]
  TXT --> LLM
  AL --> LLM
  ST --> LLM
  H --> LLM
  LLM --> THOUGHT["输出: decision thought"]
  LLM --> PICK["输出: 选中一个点"]
  PICK --> CTRL["下游走到该点"]
  THOUGHT --> H
```



和本项目的差别就在这一张图：你们是「前视 RGB → VLM → 四动作」；他们是「全景 RGB-D → 先出点再写成字 → LLM 选点 → 控制器走路」。

**单步例子（按方法重建的内容格式）**

论文没有公开逐步日志；真机图（`paper.pdf` Figure vis）只有 Thought。下面用一条典型 R2R 口吻的 instruction，把**某一步**各模块会留下的东西写成格式。角度、距离、描述是示意，用来看接口，不是实验结果。

```
Instruction:   （环境给的，不是模型写的）
  Walk past the stairs, turn left at the doorway, and stop in front of the sofa.

指令理解（导航 LLM，开局一次）:
  Actions:    1. walk past the stairs
              2. turn left at the doorway
              3. stop in front of the sofa
  Landmarks:  stairs, doorway, sofa

—— 当前这一步：历史显示已经走过楼梯，人还在走廊里 ——

历史摘要 T_text（导航 LLM 自己写的，不是仿真器、也不是 SpatialBot）:
  "Moved forward along the hallway. Stairs are now behind the agent."

Waypoint predictor → K 个 (角度, 距离):
  W1  (  0°, 1.8 m)   正前方走廊
  W2  ( 30°, 1.2 m)   右前方靠墙
  W3  (-90°, 2.0 m)   左侧门口
  W4  (180°, 1.0 m)   背后来路

SpatialBot + RAM → 文字观察（专用看图模型；导航 LLM 是纯文本，看不见这些 RGB）:
  当前场景:  "Hallway. A doorway is about 2 m on the left.
              Stairs already behind. A sofa is visible through the doorway."
  W1: "The corridor continues; no doorway. Empty hallway ~2 m ahead."
  W2: "Wall and furniture; not a passage."
  W3: "A doorway; living room beyond; sofa about 3 m past the door."
  W4: "The hallway we came from; stairs visible."

进度估计（仍是导航 LLM，第二阶段；不是独立分类器）:
  1. walk past the stairs     DONE
  2. turn left at the doorway NOT DONE   ← 当前该做
  3. stop in front of the sofa  还不能算完成（前序未完成）

决策 —— 先分清输入 / 输出:

  【输入 prompt】系统把下面这些拼进给 LLM 的文本（论文把这摊拼盘也叫 CoT，其实还没开始推理）:
    候选点 W1–W4
    原 instruction
    actions + landmarks
    T_text
    进度: 卡在第 2 步
    各点文字观察

  【输出思维链】LLM 生成的 decision thought（示意）:
    下一步是左转进门。W3 是左侧门口且文字里写了 sofa。

  【输出动作】选 W3 / 某个 Direction ID。即使 thought 写「该停了」也仍要选一个点。
  停靠不在这一步：整条 episode 走满 6 或 8 次选点后由训练循环结束。

下游: 控制器转到该角度、走对应距离，不经过 LLM。
```

对照：你们同一步可以输出 `STOP`。他们同一步必须输出一个方向点；Direction 0 是正前方候选点，不是原地不动。真机图里 *stay in this position / Direction 0* 是 Thought 的口吻，Prediction 仍是方向编号。代码里没有「不选点 = 停」。

OSR 23 vs SR 16 更说得通：轨迹上进过 3 m 圈，但第 6/8 跳结束时人不在圈里（走过了或还没到）。

---



## 4. 拆开包装：相对市面主流，特别在哪

市面上和这篇坐同一张桌子的，大致三类：

1. **有监督 VLN-CE**（CMA / RecBERT / BEVBert / ETPNav）：同一套 waypoint 思想，但导航策略在 R2R-CE 上训练。数字高（SR 约 37–60），换真机物体就容易垮。
2. **微调大模型**（NaviLLM、NaVid）：用大量导航样本改 VLM/LLM 权重。不是 prompt 零样本。
3. **零样本 LLM 导航器**（NavGPT、DiscussNav）：视觉先 caption 成字，LLM 选下一步。原作多在 **离散图节点** 上；DiscussNav 已经是「指令分析 / 完成估计 / 决策」多角色。

Open-Nav 的包装句是：「第一个认真用开源 LLM 做零样本 VLN-CE，还加了时空 CoT 和细粒度空间感知。」

拆掉句子之后，**真正和主流不一样的只有三处工程选择**，算法骨架并不新：

- **部署对象**：导航器从 GPT-4 API 换成本地 Ollama 开源 LLM（成本 / 隐私）。这是系统设定，不是新的导航公式。
- **连续环境怎么接 LLM**：他们自己写了，是 **沿用 VLN-CE 传统 waypoint predictor**，因为直接预测低层动作更难。也就是把 NavGPT 类「选候选点」接到 Krantz / DCVLN 的候选点生成上。连续空间的难部分没有交给 LLM。
- **观察怎么写成字**：不用 BLIP 式房间/家具 caption，改用 SpatialBot（RGB-D 空间描述）+ RAM（细粒度物体）。LLM 仍然只读文本。

三阶段 CoT（理解 / 进度 / 决策）和 DiscussNav 的多专家分工同构，换了开源模型和更重的感知前端。论文 **没有** 把这三阶段拆掉做导航消融，所以不能根据主表 SR 证明「CoT 是增益来源」。

---



## 5. 拆掉包装：真实创新点

可以算作贡献的：

1. **实证**：在「冻结的 waypoint 候选 + 文本化观察」这个接口上，70B 级开源 LLM（4-bit Llama3.1）可以把 no-training 的 SR 做到 16，相对他们复现的 DiscussNav-GPT4（SR 11）略高；同一框架换成 GPT-4 导航器是 SR 19。说明在这个接口上，开源模型不是完全不能用。
2. **感知前端**：把 depth 和细粒度检测写进给 LLM 的观察，而不只是 RGB caption。这是观察表征的选择，不是新的决策算法。
3. **真机同一套流水线**（办公室 / 实验室 / 游戏室，各 20 条指令）：有监督模型当零样本搬到真机时 SR 约 20–27，他们报 Open-Nav 35。这更像「不依赖 MP3D 视觉训练」的泛化，不是 CoT 本身的证明。

不宜当成创新的：

- **「零样本 VLN-CE」**：导航 LLM 不训练；waypoint 模块训练过。零样本只覆盖「选哪个点」，不覆盖「连续空间里点从哪来」。
- **时空 CoT**：指令拆 action/landmark 是信息抽取；进度估计是模型对着自己的历史摘要做 checklist，没有独立的视觉到达判据；决策仍是离散选点。
- **指令理解消融**：用 SPICE/BLEU 衡量拆动作/地标的文本质量。Qwen2 拆动作更好，Llama 导航 SR 更高——他们自己也写了，**理解分数 ≠ 走得对**。这和本项目 `eval_spatial_stages`（阶段 JSON 合法但 `arrived` 不动）是同一类现象，不是新机制。

主表量级要放在眼里：Open-Nav-Llama SR **16** / SPL **12.90**；有监督 RecBERT SR 48。这是「有候选点的 LLM 选点器」，不是四动作 API 的成绩。

---



## 6. 对比本项目实验：相同与不同

**相同**

- 任务都是 VLN-CE / Habitat / R2R-CE，成功半径仿真都是 3 m。
- 导航器本身都不在 R2R 上做模仿学习或 RL。
- 都把 instruction 拆成可跟踪的片段（他们：action + landmark；你们：`eval_spatial_stages` 的阶段列表）。
- 都单独做「走到哪了」这一层（他们：Progress Estimation；你们：`arrived`、`commit_stop` 估距）。
- 都已看到：**语言层拆对了，不等于视觉层知道该切段 / 该停。**

**不同（接口级，比 prompt 措辞更重要）**


|              | Open-Nav                 | 本项目（`eval_spatial` 主线）                          |
| ------------ | ------------------------ | ----------------------------------------------- |
| 观察           | 12 向 RGB-D               | 前视 RGB 640×480                                  |
| 谁看图          | SpatialBot / RAM         | 导航 VLM 直接看 `current` 图                          |
| 导航模型         | 文本 LLM                   | 多模态 VLM（主实验 `qwen3-vl-plus`）                    |
| 每步动作空间       | K 个 waypoint             | `STOP` / `MOVE_FORWARD`(0.25 m) / `TURN_*`(15°) |
| 连续空间谁负责      | 预训练 waypoint predictor   | 模型自己决定转多少、是否前进、是否停                              |
| 历史           | LLM 摘要轨迹                 | 动作名列表进 prompt                                   |
| 评测           | ~100 条随机 episode         | 固定诊断 episode，循环默认 50 步掐停；完整 `val_unseen` 未跑     |
| 早停 / 从不 STOP | LLM 不能发 `STOP`；走满 6/8 跳由系统掐停 | 失败主因之一：远看地标就 STOP，或 50 步从不 STOP |                 |


**泛化和绕开 STOP 是两件事。** waypoint 训练过，所以全栈不是零样本。早停/从不 STOP 被绕开，主要不是因为训练数据，而是因为 **LLM 根本没有 STOP 这个输出**：prompt 要求即使认为做完了也必须再选一个 viewpoint；训练循环在 6 或 8 次高层选点后强制结束。Direction 0 仍是带着距离往前走，不是原地留。

**进度估计不负责停。** 它只产出「Executed Actions」文本，喂给下一轮选点。停是步数用尽。OSR 23 / SR 16 表示进过圈但第 6/8 跳结束时不在圈里的情况仍在；平均 NE 7.25 m 说明多数失败是路没走到。论文写 “stops within 3 meters”，代码是 `distance[-1]<=3`，没有发官方 VLN-CE 的 `STOP`。

因此：他们的 SR 不能当你们四动作 Agent 的上限或对照。本仓库 `复现/` 也写了，未跑官方 Open-Nav 代码；以后若要对齐数字，应单开 `复现/opennav/`，不要和自建 topic 混表。

**和你们已跑变体的逐条对应**

- `eval_spatial`：居中再前进。Open-Nav 没有「画面几何对齐」这一层，对齐被 waypoint 的几何选点代替。
- `eval_spatial_alias` / `subgoal`：指令里的 turn left 串义。Open-Nav 把 turn left 抽成文本 action，真正执行的是「走向某个 (θ, d)」；低层动作名不进 LLM 输出，这条串义被接口消掉了，不是被 prompt 消掉的。
- `eval_spatial_stages`：拆段后 `arrived` 几乎为 0。Open-Nav 的进度估计同样没有画面到达标准，只是历史 checklist；他们没报告「锁在第一段」这种逐步失败。
- `eval_spatial_commit_stop`：估距被示例钉死。Open-Nav 不让模型报剩余米数/步数；距离在 waypoint 的 d 里。预知停这个问题他们没做，也被接口绕开了。

---



## 7. 值得看、值得学到本项目的

**值得学（不搬 waypoint、不改本阶段代码的前提下）**

1. **先分清「谁负责几何」**。他们把落脚点和距离交给专用模块，LLM 只做「哪一个候选更像当前子目标」。你们现在把几何、语义、STOP 全塞进同一次 VLM 调用。以后若要借鉴，应借鉴这种 **职责切分**，而不是他们的网络。
2. **进度层必须有独立证据**。他们的 Progress Estimation 设计意图对（按序、用历史、禁止跳步），实现上证据仍是模型自己的话。你们已经用 `arrived` 证明：没有可检查的画面标准，阶段注入等于没注入。读这篇是为了确认「只加文字 checklist」不够，不是为了再抄一份 checklist。
3. **指令理解分数不要当导航分数**。他们 Llama vs Qwen 的分裂，直接支持你们把「阶段 JSON 合法」和「SR」分开记账。
4. **观察里写空间事实，而不是写评语**。SpatialBot 给的是距离/关系描述。你们的 reason 常是「居中 / 走廊通」。若以后往 prompt 里加东西，优先加可核对的空间事实（来自 depth 或检测），不要加更多口吻规则。
5. **负例：主表不能当方法胜利**。抽 100 条、共用 waypoint、不消融 CoT。对照 `复现/zeroshot_vlm_vln/evaluation.md`：必须同时报 SR / SPL / NE / Oracle Success，诊断集固定。

**明确不学、本阶段也不实现**

- 不要接入 DCVLN waypoint predictor 当本项目基线。
- 不要把导航器换成纯文本 LLM、把图从 VLM 拿掉。
- 不要把他们的真机 SR 写进本项目对照表。

**下一篇更该看的缺口（这篇留下的）**

Open-Nav 几乎不回答你们真正卡住的问题：没有候选点时，如何判定 STOP、如何判定子目标到达。这两问更接近 CA-Nav（约束切换）和 C²Nav（先比较再承诺 STOP）。

---



## 8. 方法详细解释

逐步发生的事（接口见 §2，串接见 §3；这里补实现和数字）：

**（1）候选点。** 每个位置对 12 个视角抽 RGB、depth 特征，拼接后经 W_m 得到 v_i^{\text{rgbd}}。Transformer 只看相邻视角 i-1,i,i+1，MLP 成热力图，NMS 得到 K 个 \Delta w_i=(\text{angle}, \text{distance})。连续空间先被量化成「附近能站的点」，和离散 VLN 的邻居节点同一角色。

**（2）把每个候选点写成字。** SpatialBot 吃 RGB-D，强调物体间距离、相对智能体的远近。RAM 在 RGB 上做开放词汇识别。LLM 仍看不见像素。

**（3）指令理解。** 固定 prompt：只输出带标号的 action/landmark 短语，不要开场白。纯文本抽取。

**（4）进度估计。** 四步：地标/动作是否已遇到或执行；方向是否按指令变过；每条规定动作是否完成；**后面的完成必须以前面完成为条件**。没有单独的视觉分类器说「到了楼梯」。

**（5）决策。** 拼成一次 CoT，写出思路并选出 viewpoint。低层插值/转向由 waypoint 执行器负责。

**仿真实现。** waypoint 用 DCVLN 预训练；LLM 用 Ollama；Llama3.1-70B / Qwen2-72B 为 4-bit 才能进 48 GB；指标为 TL / NE / nDTW / OSR / SR / SPL。no-training 各方法 **共用同一 waypoint predictor**，比的是导航器不是整条连续控制。

**主表数字**（`table_performance_comparison` / `table_llm`）

- Open-Nav-Llama3.1：NE 7.25，OSR 23，SR 16，SPL 12.90
- Open-Nav-GPT4：NE 6.70，OSR 23，SR 19，SPL 16.10
- DiscussNav-GPT4：SR 11，SPL 10.51
- Random 选 waypoint：SR 2
- RecBERT（有监督）：SR 48，SPL 43.22

消融只换 LLM，不拆感知、不拆三阶段、不对比「直接低层动作」。