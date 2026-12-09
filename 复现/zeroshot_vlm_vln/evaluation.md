# Evaluation

> **标准化测评流程。**跑完任何一版说一句「用标准化测评测一下 vN」，照这份执行。
> 这份文档的作用是**防止 cherry-pick**——写死了就不会只报好看的那个指标。

## 一句话触发

```
用标准化测评测一下 <版本名>
```

版本名：新实验用 `vN_改动`（见 [results.md](results.md)）。历史 topic（`eval_spatial` 等）保持原名，不要为了登记去改跑次目录。

## 1. 用什么数据

| 用途 | 数据集 | 说明 |
|---|---|---|
| 训练 | 无 | 本项目是零样本 VLM API，不训练导航策略 |
| 测试 · 主 | R2R-CE `val_unseen` | 主结果表用这个 split |
| 测试 · 诊断 | 下面「固定诊断 episode」 | 日常改 prompt 时先跑这一批，跨版本对比 |
| 测试 · 副 | R2R-CE `val_seen` | 泛化对照；未跑之前不要写进主表 |

**split 按场景分，不按样本分。**  
`val_unseen` 的场景不在训练集里。我们希望模型泛化到没见过的 Matterport3D 场景；按样本随机切会泄漏场景。

数据路径与下载说明见 [`../../dataset.md`](../../dataset.md)。工作目录：`../vln/`。

仿真口径（不要悄悄改）：

- 成功半径 3.0 m（`habitat.task.measurements.success.success_distance`）
- 前进一步 0.25 m，转弯 15°
- 评测循环默认最多 50 步后系统 STOP（与 Habitat `max_episode_steps: 500` 不是同一层；报结果时写明实际掐停步数）
- RGB 640×480

## 2. 报哪些指标

**每次必须同时报**，包括不好看的：

| 指标 | 含义 |
|---|---|
| n | episode 数（写明 id 列表） |
| SR | Success Rate，停在成功半径内 |
| SPL | Success weighted by Path Length |
| NE | 最终 Navigation Error（米） |
| Oracle Success | 轨迹上是否曾经进入成功半径（走过又离开也能看出来） |

可选但有信息量：主动 STOP 次数 vs 50 步掐停次数；平均前进距离 vs 测地线。

**必须同时报的参照系**（否则数字没有意义）：

| 参照 | 是什么 |
|---|---|
| `eval_spatial` | 当前主 prompt 基线（英文空间对齐、居中再前进）。同一批 episode、同一模型 |
| 上界 / Oracle Success | 说明是「从没进圈」还是「进过又离开」 |
| 随机对照 | 未做；没有随机政策数字之前，不要把小样本 SR 当成方法胜利 |

模型名、API、`--tag`、git commit 写进跑次 `meta.json`，登记到 results 时抄过来。每个新跑次还要填写 `description`，用一两句写明相对哪一版改了什么及本轮 episode 范围；`new_baseline` 入口使用 `--description`。该文字显示在 localhost 实验目录的跑次名称下，避免只凭时间戳或 tag 判断改动。

现有数字都是 **n 很小的机制实验**，只能当趋势和失败分析，不能当论文主表。完整 `val_unseen`（1839 条）还没按本口径跑过。

## 3. 必须出的可视化

**每次都要，不管这版结果好不好——效果差的可视化才最有信息量。**

1. **`new_baseline` 默认采用 v2 输出**：每个实际执行 step 的独立 `observation.jpg`、`step.json`；当次调用完整 request、prompt 文本、实际输入图片、完整 response 与解析结果。系统强制 STOP 也有完整记录；一个 call 的动作批次与实际执行 step 分开。
2. **HTML 报告为默认查看入口**：localhost 主网站按跑次与 episode 浏览，图片逐步播放。默认不生成 MP4 或拼接 frame；需要视频时显式 `--save_video`，登记时说明。其他历史 topic 仍沿用原 `frame.jpg` + `turn/` + 视频约定；不要求迁移旧跑次。
3. **固定诊断 episode 上的失败说明** —— 同一批 id 才能跨版本比。量化指标说好不好，失败样例说为什么

### 固定诊断 episode（val_unseen 编号，1-based）

来自已有分析里反复出现的结构，先锁这一批，以后不要每次换人：

| id | 为什么固定 |
|---|---|
| 1, 2, 3 | 同一起点/终点、只换指令（卧室出发，场景 `zsNo4HB9uLZ`） |
| 4, 5 | 上楼（场景 `TbHJrupSAjP`） |
| 8 | 大厅吧台，spatial 曾走成 F50 |
| 10, 11, 12 | 拱门大厅，早停 / commit 估短 |
| 16, 17, 18 | 台球室 / 近窗早停 vs 拆阶段后不再 0 m 停 |

改 prompt 的最小集：先跑 `1,2,3`；涉及 STOP / 拱门再加 `10,11,12`；涉及上楼再加 `4,5`。

## 4. 输出到哪

原始跑次（不要改这个约定）：

```
../vln/topics/<id>/results/<run_id>/
  meta.json
  summary.json
  episodes.jsonl
  episodes/<scene>_<ep>/
```

`new_baseline` v2 的 episode 内保存 `episode.json`、`conversations.json`、`steps/step_XXX/observation.jpg` + `step.json`，调用保存在发起时 step 的 `calls/call_XXXX/`。保留每个 step 的图片，不做跨 step 图片去重；多张输入与历史图在当次调用的 `inputs/` 中保存。重复的初始图由 step 0 代替，配置和相关代码保存到跑次 `config_snapshot/`。原始证据不进入 HTML，只导出用于展示的动作、reason、输入历史和图像。完整格式与插件接口见 `../vln/tools/experiment_viewer/README.md`。

`manual_prompt` 默认 v2，网页只编辑本轮 instruction、完整正文、图片及对应含义；动作历史在正文中修改，不设 System prompt、独立历史编辑区或候选比较方式。一次提交请求一次模型，执行完返回动作批次后暂停。图文按相邻的说明与图片成对发送，实际请求、字节、来源 step 和说明留证。正式人工证据放 episode 的 `interventions/`；网页草稿、预览、上传暂存和展示画面集中在跑次 `web/`，运行详细日志放 `logs/`，二者排除报告证据哈希。终端默认精简、支持 --verbose，结束打印同端口 /report/ 网址。

指定 step 复跑仅通过 --replay_from / --replay_step 开启：单个 episode，源记录为 v2，新 tag 保存结果，源跑次只读。先重放实际动作前缀，逐步核对位姿 / 图像 / 评测状态 / 环境步数，不请求模型；到指定 step 执行前暂停供编辑。可在原动作批次中间产生新决策，继续按“回复→批次→暂停”运行。前缀纳入完整轨迹与100步总预算，动作来源标 replay，不建假 call。interventions/replay.json 保存源指纹、前缀和核对；核对失败中断并保留未完成证据。只测一批时执行后人工STOP。该结果属于人工干预诊断，不能当作独立自动导航正式对照。历史候选比较证据保留，报告兼容展示。

本 topic 仍为 100 个导航动作后额外系统 STOP，允许人工干预；不得与自动 baseline 的 50 步当作严格同条件结果。`meta.json.description` 描述累计 tag 组，`launches.jsonl` 记录各次启动及其 episode 选择，结果关联 `launch_id`。代码 / 插件 / 配置改变用新 tag。历史 `p1` 等结果原样保留，只能显式 `--record_format legacy` 续跑，禁止与 v2 混写。操作和文件用途见 `../vln/topics/manual_prompt/README.md`；工程验收的假 HTTP 指标不登记为正式研究结果。

报告输出到 `../vln/reports/`，每个跑次按源哈希形成固定快照，附 episode / step CSV 和源文件哈希清单。旧报告不覆盖、旧跑次不改写；中断/补跑的 `attempts/` 继续保留并排除在当前指标之外。v2 与 legacy 不互相续跑，避免混写。

只读生成已有报告与启动主网站（在 `vln/` 中，不调用模型）：

```bash
python3 -m tools.experiment_viewer build --topic new_baseline
python3 -m tools.experiment_viewer serve
# http://localhost:8765
```

分析 markdown：

```
../vln/docs/analyses/YYYY-MM-DD_<topic>_<run_id或标签>.md
```

并更新 `../vln/docs/analyses/README.md` 索引一行。

然后把主结果 **追加** 到 [results.md](results.md)，**不要覆盖已有行**。

## 不要做的

- 只报表现最好的那个指标
- 只报平均不报 Oracle / NE
- 效果不好就跳过可视化和分析
- 每次换一批失败样例
- 把分析正文写进 `topics/*/results/`
- 为了「好看」改成功半径或 episode 集合
- 本阶段实现节点提取或局部规划器来「先把数做上去」
