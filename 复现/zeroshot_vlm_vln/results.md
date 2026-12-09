# Results

> 每跑完一版加一行。**不覆盖、不删，失败的和作废的也留着。**
> 数字都走 [evaluation.md](evaluation.md) 的标准流程，不贴临时挑的指标。

## 命名规则

**新实验：** `v<序号>_<改动的核心>` —— 序号连续，改动用领域里已有的词。  
**禁止** `test` / `final` / `final_v2` / `new` / 拿日期当唯一名字。

**历史 topic：** 已有名字（`eval_spatial`、`eval_spatial_stop` …）**不改写**。登记时写 topic id + `run_id`。代码入口在 `../vln/topics/<id>/run.py`。

下一版新实验从 **v1** 起编号（下面历史行不占 v 序号）。

## 版本表

指标均为小样本、模型多为 `qwen3-vl-plus`、成功半径 3 m。**只作机制趋势，不是论文主表。** 分析在 `../vln/docs/analyses/`。

| 版本 | 改了什么 | n / 范围 | SR | SPL | Oracle | NE | 结论 |
|---|---|---|---|---|---|---|---|
| `baseline` | 单帧 RGB + 动作历史 | 旧入口 n=1 | 0.00 | 0.00 | — | 5.05 | 旧 `results/val_unseen/baseline` 快照；topic 下尚无 summary |
| `history` | 历史 RGB 帧 | 旧入口 n=1 | 0.00 | 0.00 | — | 8.02 | 旧快照；不足以判断历史帧是否有用 |
| `costmap` | 局部可通行图进 prompt | 旧入口 n=4 | 0.00 | 0.00 | — | 8.19 | 旧快照；未按诊断集重跑 |
| `gpt` | 换模型对照 | 旧入口 n=7 | 0.43 | 0.39 | — | 4.92 | 旧快照；口径可能与后来 topic 不完全可比 |
| `spatial_cn` | 中文空间对齐 | 旧入口 n=6 | 0.17 | 0.17 | — | 6.01 | 英文主线改走 `eval_spatial` |
| `eval_spatial` | 英文空间对齐（居中再前进） | ep1–5 | 0.40 | 0.38 | 0.40 | 4.75 | **当前主基线**。路能走，到点不稳定。分析：[../vln/docs/analyses/2026-08-31_eval_spatial_ep1-5.md](../vln/docs/analyses/2026-08-31_eval_spatial_ep1-5.md) |
| `eval_spatial` | 同上 | ep8–15 | 0.00 | — | 0.38 | 6.92 | 拱门 / 大厅；Oracle>SR 说明有走过圈。同上文 ep1–5 分析后半 + stop 对照 |
| `eval_spatial_alias` | 动作输出改为 A–D | ep1–5 | 0.00 | 0.00 | 0.00 | 8.73 | 不支持「和 TURN_LEFT 撞词」；串义在语义层。分析：[../vln/docs/analyses/2026-08-31_eval_spatial_alias_semantic_confusion.md](../vln/docs/analyses/2026-08-31_eval_spatial_alias_semantic_confusion.md) |
| `eval_spatial_subgoal` | 指令转向=路口子目标 | ep1–5 | 0.00 | 0.00 | 0.00 | 7.90 | 话术对了，卧室三条拧死。分析：[../vln/docs/analyses/2026-08-31_eval_spatial_subgoal_v1.md](../vln/docs/analyses/2026-08-31_eval_spatial_subgoal_v1.md) |
| `eval_spatial_stop` | 近景才 STOP | 重叠 12 条 | 0.17 | — | 0.33 | 5.92 | 相对同 12 条 spatial 的 SR 0.25 / Oracle 0.50 没有变好。分析：[../vln/docs/analyses/2026-08-31_eval_spatial_stop_v1.md](../vln/docs/analyses/2026-08-31_eval_spatial_stop_v1.md) |
| `eval_spatial_stages` | 开局拆阶段，arrived 才切段 | ep1–3 | 0.00 | 0.00 | 0.00 | 8.13 | 解析对，arrived=0。分析：[../vln/docs/analyses/2026-09-01_eval_spatial_stages_ep1-3.md](../vln/docs/analyses/2026-09-01_eval_spatial_stages_ep1-3.md) |
| `eval_spatial_stages` | 同上 | ep8–18（11 条） | 0.00 | — | 0.27 | 7.78 | 挡住近窗 0 m 停，路更差。分析：[../vln/docs/analyses/2026-09-01_eval_spatial_stages_ep8-18.md](../vln/docs/analyses/2026-09-01_eval_spatial_stages_ep8-18.md) |
| `eval_spatial_commit_stop` | 看图禁 STOP；approach/commit；盲跑后系统 STOP | ep10–12 | 0.33 | 0.33 | 0.33 | 2.53 | **机制通、估距没通**；三条都 commit 成 1.5 m/6F。分析：[../vln/docs/analyses/2026-09-16_eval_spatial_commit_stop_arch.md](../vln/docs/analyses/2026-09-16_eval_spatial_commit_stop_arch.md) |
| `v1_subinstruction` | 开局抽 sub-instruction；每步看图只增 passed；末项已走过则直接 STOP；对不上原文则退回 spatial | ep1–3，`2026-09-23_0012_v1` | 0.00 | 0.00 | 0.00 | 8.49 | Ep1/3 抽取合法、passed 始终 0，衣帽间拧死；Ep2 双空格导致整份退回。没超过 spatial。分析：[../vln/docs/analyses/2026-09-23_v1_subinstruction_ep1-3.md](../vln/docs/analyses/2026-09-23_v1_subinstruction_ep1-3.md) |
| `v1_subinstruction` | 同上，但已去掉原文核对和退回 spatial | ep4,5,8,10–12,16–18，`2026-09-23_1300_ep4-18` | 0.11 | 0.10 | 0.44 | 5.86 | 仅 Ep8 掐停成功且 passed 仍为 0；Ep17 一段整句，开局系统 STOP。同一 9 条 spatial 也是 SR 0.11（成功条是 Ep18）。分析：[../vln/docs/analyses/2026-09-23_v1_subinstruction_ep4-18.md](../vln/docs/analyses/2026-09-23_v1_subinstruction_ep4-18.md) |
| `v1_subinstruction` | 进度提示词加 `[History]`（每步 `observe`） | ep1,8,17，`2026-09-23_1405_history` | 0.33 | 0.30 | 0.33 | 6.07 | passed 仍全是 0。Ep8 仍掐停成功（NE 1.15，上一跑 1.37）。Ep1 仍 NE 8.45。Ep17 进度不再误标，走路模型当步 STOP。分析：[../vln/docs/analyses/2026-09-23_v1_subinstruction_history_ep1-8-17.md](../vln/docs/analyses/2026-09-23_v1_subinstruction_history_ep1-8-17.md) |
| `v2_delegation` | 走路仍用 new_baseline；Planner 看分段前视，`left`/`right` 由程序转 30°，`center` 才交回低层 | 与 new_baseline 同一 50 条，`2026-11-05_2154_fifty` | 0.14 | 0.128 | 0.14 | 7.58 | 对照 baseline 的 SR 0.12 / Oracle 0.18 / NE 8.80。成功净增 1 条；Oracle 下降。17 次 Planner STOP 失败。分析：[../vln/docs/analyses/2026-11-06_v2_delegation_fifty.md](../vln/docs/analyses/2026-11-06_v2_delegation_fifty.md) |
| `v2-1_next_motion` | 相对 v2 把 `image_side` 换成 `next_motion`；**动作预算 100**（不是默认 50） | 与 new_baseline 同一 50 条，`2026-11-17_2155_fifty_100` | 0.16 | 0.125 | 0.20 | 8.17 | 对照 v2 的 0.14 / 0.14 / 7.58。成功 8 条；`max_steps` 从 29 降到 13，但 SR 只多 1 条，墙钟约 3×。对照页：[../vln/docs/analyses/2026-11-18_v2_vs_v2-1_vs_v2-2_compare.html](../vln/docs/analyses/2026-11-18_v2_vs_v2-1_vs_v2-2_compare.html) |
| `v2-2_four_view` | `look_around` 后才可选 90°、180°、-90°；前视 STOP 先用四向图确认 | ep7，追加进 `2026-11-07_1303_ep115_127`（115、127 不重跑） | 0.00 | 0.00 | 0.00 | 3.80 | 看见吧台近端就 Planner STOP，最近也是 3.80 m。同条 `new_baseline` 系统 STOP，NE 0.89。不是 50 条对照。分析：[../vln/docs/analyses/2026-11-08_v2-2_four_view_ep7.md](../vln/docs/analyses/2026-11-08_v2-2_four_view_ep7.md) |
| `v2-2_four_view` | 同上 | 与 new_baseline 同一 50 条，`2026-11-09_1335_fifty` | 0.10 | 0.087 | 0.12 | 8.11 | 对照 baseline 的 SR 0.12 / Oracle 0.18 / NE 8.80，以及 v2_delegation 的 0.14 / 0.14 / 7.58。成功 5 条，其中 4 条是步数用尽。转向占身体动作的一半。分析：[../vln/docs/analyses/2026-11-13_v2-2_four_view_fifty.md](../vln/docs/analyses/2026-11-13_v2-2_four_view_fifty.md) |
| `v2-3_place_sentence` | 低层只看地点句；阶段指针；当前阶段最多 4 张前视；70 步 | ep7，`2026-11-08_1744_ep7` | 0.00 | 0.00 | 0.00 | 8.02 | 停在「过泳池」，step 19 之后顶住仍向前，70 步用尽。没有跳到停止句。不是 50 条对照。分析：[../vln/docs/analyses/2026-11-08_v2-3_place_sentence_ep7.md](../vln/docs/analyses/2026-11-08_v2-3_place_sentence_ep7.md) |

旧入口原始日志：`../vln/results/val_unseen/<id>/`。  
Topic 跑次：`../vln/topics/<id>/results/<run_id>/`。

## 作废的版本（保留原因，别删）

- `eval_spatial_alias` 上一轮 CCW15/CW15（`2026-08-31_1940_semantic_confusion_comparison`）：结论方向与 A/B/C/D 相同，登记以 A/B/C/D 为准，不删跑次。
- `legacy_streamvln` / 旧目录名 `streamvln`：代码路径遗留，**不是** StreamVLN 论文复现。无 `summary.json`。

## 还没跑的

- ⬜ 诊断集（evaluation.md 里的固定 episode）上，用同一模型把 `eval_spatial` 补成一张可复述的对照表
- ⬜ 完整 `val_unseen` 主表（成本高，未排期）
- ⬜ `val_seen` 副测
- ⬜ 节点化 / move_base 对照相关的任何一版（本阶段明确不跑）
