# Handoff

> 每个窗口结束前更新这份。**下一个 Agent 只读 AGENTS.md + 这份就能接上。**
> 写给「完全不知道前情的人」看，不要用只有你懂的简称。
> 最后更新：2026-11-19 · `v2-1` fifty_100 已跑完 50/50

---

## 一句话现状

**2026-11-19（已完成）：** `v2-1_next_motion` `--tag fifty_100` 同一 50 条、预算 100 已跑完。跑次 `topics/v2-1_next_motion/results/2026-11-17_2155_fifty_100`：SR 0.16、SPL 0.125、OSR 0.20、NE 8.17；成功 1/13/19/85/100/121/127/136；`max_steps` 13、`planner_stop` 37。报告 `vln/reports/runs/v2-1_next_motion/2026-11-17_2155_fifty_100/7e8d70fbc79ca541/index.html`。对照页 `vln/docs/analyses/2026-11-18_v2_vs_v2-1_vs_v2-2_compare.html`。与旧 50 步对照须写明预算不同。

**2026-11-19（续跑中，已过时）：** 用户要求跑完 `v2-1_next_motion` `--tag fifty_100` 剩余 10 条。跑次 `topics/v2-1_next_motion/results/2026-11-17_2155_fifty_100`（预算 100）。从 40/50 续跑；日志 `results/logs/fifty_100_resume_20261119_130855.log`。未完成前不要当正式结果登记；与旧 50 步对照须写明预算不同。

**2026-11-19（探针已完成）：** `v2-2-2_escape` `--tag stuck_escape`，ep 7/16/37/127。跑次 `topics/v2-2-2_escape/results/2026-11-19_1145_stuck_escape`。目录 SR 0.75，**不是正式对照**。仅 ep7 触发 escape 一次（右 60°），NE 从顶住 8.02 降到停时 5.24 仍失败；16/37/127 成功且 `escape_count=0`。分析 `vln/docs/analyses/2026-11-19_v2-2-2_escape_stuck_escape.md`；报告 `vln/reports/runs/v2-2-2_escape/2026-11-19_1145_stuck_escape/c82f97ac13b67fd1/index.html`。

**2026-11-18（已暂停，可续跑）：** `v2-1_next_motion` `--tag fifty_100`，跑次 `2026-11-17_2155_fifty_100`（预算 100）。用户要求先停：等当前 ep13 跑完后停进程。已完成 **40/50**，还剩 10；SR 0.15（成功 19、121、127、13）；ep25 刚开被掐，续跑会归档重跑。进程已停。续跑同一 `--tag fifty_100`（默认 `--resume`）。未完成前不要当正式结果登记；与旧 50 步对照须写明预算不同。

**2026-11-18（新 topic）：** 用户确认名 `v2-2-2_escape`（相对 `v2-2-2` 的先后顺序）。以 `v2-2-2` 为底新建 `topics/v2-2-2_escape/`：`blocked_forward` 不进普通 handback，进唯一 escape phase——挂 ±60° 相机、Planner 只选 left|right、程序转 60°（4×15°）+ 前进 1、再普通交回；冷却 5 步、每集最多 5 次。低层仍是 `new_baseline`。单元测试 17 项通过。入口 `topics/v2-2-2_escape/run.py`。滑动窗口 / 地点表未做。

**2026-11-18（文献代码解读）：** 已下载 Three-Step Nav 到 `experiment/three-step-nav/repo/`（`9fde5e1`）。按代码对照改写 [related_work/three-step-nav/summary.md](related_work/three-step-nav/summary.md)；新增 [experiment/three-step-nav/doc/代码解读.md](experiment/three-step-nav/doc/代码解读.md)（look forward/now/backward、硬规则、论文 vs 实现、同一步时间线）。README / experiment 索引已链到该文档。未装依赖、未下权重、未跑评测。

**2026-11-18（续跑中，已过时）：** 用户要求继续 `v2-1_next_motion` `--tag fifty_100`。跑次 `topics/v2-1_next_motion/results/2026-11-17_2155_fifty_100`（预算 100）。从 26/50 续跑；未完成前不要当正式结果登记；与旧 50 步对照须写明预算不同。

**2026-11-18（已暂停，可续跑）：** `v2-1_next_motion` `--tag fifty_100`，跑次 `topics/v2-1_next_motion/results/2026-11-17_2155_fifty_100`（预算 100）。用户要求当前 ep 结束后再暂停：已完成 **26/50**，还剩 24；ep91 已写完后停进程。`TbHJrupSAjP_106` 刚开被掐断，续跑会归档重跑。进程已停。续跑同一 `--tag fifty_100`（默认 `--resume`）。未完成前不要当正式结果登记；与旧 50 步对照须写明预算不同。

**2026-11-18（续跑中，已过时）：** 用户要求继续跑完 `v2-1_next_motion` `--tag fifty_100`。跑次仍是 `topics/v2-1_next_motion/results/2026-11-17_2155_fifty_100`（预算 100）。暂停时 7/50；续跑已启动，未完成前不要当正式结果登记。与旧 50 步对照须写明预算不同。

**2026-11-17（已暂停，可续跑）：** `v2-1_next_motion` 同一 50 条、动作预算 100。跑次 `topics/v2-1_next_motion/results/2026-11-17_2155_fifty_100`。用户要求当前 ep 结束后暂停：已完成 7/50（10、16、43、61、70、76、79），全失败；`2azQ1b91cZZ_88` 中断未写完，续跑会归档重跑。进程已停。续跑：在 `vln/` 用 habitat 环境执行同一命令加 `--tag fifty_100`（默认 `--resume`）。未完成前不要当正式结果登记；与旧 50 步对照须写明预算不同。

**2026-11-17（文献归档，已完成）：** 用户点名 HSGM / MapGPT / Qwen-RobotNav。英文 PDF + LaTeX 已落 `related_work/hsgm|mapgpt|qwen-robotnav/`；中文取幻觉翻译现成文件，当前均为 **5 页 preview**（未解锁全文、未提交翻译）。Zotero 主条目 `2KPNIGZR` / `JENPTCUF` / `XM4LREHG`，各挂中英附件，均在 `VLN`（现 19 篇）；项目与 Zotero SHA-256 一致。索引与 `zotero管理.md` 已更新。尚未八条精读。

**2026-11-17（新 topic）：** 新建 `topics/v2-2-2/`。相对 `v2-2_four_view`：Planner 说 stop 立刻结束（无四向图 stop_check）；`look_around` 只看、不解锁 90/180/-90；`turn_around` 仅当原指令匹配掉头用语且整集最多一次（12×15°）。低层仍是 `new_baseline`。单元测试通过。尚未跑 Habitat / 50 条。入口 `topics/v2-2-2/run.py`。

**2026-11-16（搁置）：** 近处可通行先不做。用户看过上色深度后认为地/障难分，离线提升有限，先不管，后续再解决。不开闭环、不开 `v2-2-1_free_space`。离线材料保留：`vln/probes/free_space/`、跑次 `results/2026-11-16_2014_offline1`（含 `index.html`）、分析 `vln/docs/analyses/2026-11-16_probe_free_space_offline1.md`；brainstorm 已记。`vln/topics/` 未改。下一个窗口按用户当次任务推进，不要默认继续 free_space 闭环。

**2026-11-16（离线已跑，已过时为「等选变体」）：** 五种呈现测完。`rgb_depth` 最好但仍薄；`rgb_map` 最差。用户已决定搁置，见上一段。

**2026-11-13（下一步）：** 看过 `2026-11-09_1335_fifty` 的画面后，用户认为走过的方位可能要拓扑图，卡住和碰撞可能要深度或近处可通行区域。助手建议先做近处可通行，不改 `v2-3_place_sentence` 的合同。ep13 step 16 确实用四向图要厨房布局和障碍物。分析 `vln/docs/analyses/2026-11-13_v2-2_fifty_what_to_change.md`。尚未改代码。

**2026-11-13（合同对照）：** `v2_delegation` 用 `image_side` 决定 30° 转或交给低层。`v2-1_next_motion` 把这个字段换成 `next_motion`，`target` 仍不执行。`v2-2_four_view` 在此之上加 `look_around`、四向图之后的 90°/180°/-90°，以及前视 STOP 的四向图复核。低层、交回、50 步预算三版相同。说明 `vln/docs/analyses/2026-11-13_v2_delegation_vs_v2-1_v2-2.md`。v2-1 没有 50 条。

**2026-11-13：** `v2-2_four_view` 的 `2026-11-09_1335_fifty` 是同一 50 条。SR 0.10、SPL 0.087、Oracle Success 0.12、NE 8.11 m、平均 49.6 步。baseline 是 0.12 / 0.116 / 0.18 / 8.80；`v2_delegation` 是 0.14 / 0.128 / 0.14 / 7.58。成功是 67、100、103、121、142，其中只有 121 是 Planner STOP。42 条走满步数。转向占身体动作的 49.8%。分析 `vln/docs/analyses/2026-11-13_v2-2_four_view_fifty.md`。早先 115、127、7 的单条不并进这张表。

**2026-11-08（地图）：** 用户确认 episode 4 的楼层地图作为以后的画法，旧报告先不管。用 habitat 环境执行 `python -m tools.experiment_viewer build` 时，新报告的地图按高度画：出发层随高度变淡，目标层的墙和连接楼梯逐渐出现。走过的轨迹是较深灰蓝色 `(72, 104, 116)`，最短路径仍是 `(140, 167, 172)`。代码在 `vln/tools/experiment_viewer/floor_map.py`。系统 Python 没有 Habitat 时仍用原来的单层上色。演示页 `vln/reports/demo/ep4_floors/index.html` 保留，不是正式结果。已有快照没有重做。

**2026-11-08（v2-3 试跑）：** `2026-11-08_1744_ep7`。SR 0、SPL 0、Oracle Success 0、NE 8.02 m、71 步、max_steps。阶段停在 1/3，低层句子一直是 “Go straight past the pool.”。step 19 起到 8.02 m 后再也不靠近，19 次交回是连续微小前进，模型仍选 forward。没有 `look_around`。报告 `vln/reports/runs/v2-3_place_sentence/2026-11-08_1744_ep7/2757cb8cef8f97d5/index.html`。分析 `vln/docs/analyses/2026-11-08_v2-3_place_sentence_ep7.md`。

**2026-11-08（v2-3）：** 用户同意新建 `topics/v2-3_place_sentence/`。低层只看 Planner 写的地点句。原始指令按阶段走：后一句没有新的走、转、停，就并进前一阶段。与后面阶段原文几乎相同的句子不交给低层。`clause_done` 只在走过之后的交回把阶段加一。每次 Planner 请求是新消息。当前阶段最多 4 张前视；`look_around` 再加左、后、右，前视不重复。还没到最后阶段时，前视 STOP 不结束 episode。最后阶段的结束复核才附上每个已结束阶段的第一张和判定走完时的那一张。导航步数上限是 70，`v2-2_four_view` 仍是 50。单元测试通过。episode 7 的试跑见上一段。

**2026-11-08（查看器）：** `delegation.js` 源码现为 v6，同一步的两次 Planner 回复按顺序显示；`v2-3` 会多显示阶段，以及被退回的地点句。已生成的报告快照仍是当时复制出去的脚本，`c84406d320af5372` 是 v5。同一个 step 上的 `look_around` 和随后的四向图回复、以及前视 STOP 和 STOP 确认，都按提问顺序显示。`look_around` 的空 `instruction` 不再写成「下一段仍用上面这句」。低层 prompt 里的句子单独放在这些回复下面。新报告 `vln/reports/runs/v2-2_four_view/2026-11-07_1303_ep115_127/c84406d320af5372/index.html`。旧快照 `657ce588abf168c4` 仍是改之前的页面。没有改策略，没有重跑。

**2026-11-08：** `v2-2_four_view` 把 episode 7 追加进 `2026-11-07_1303_ep115_127`，115 与 127 没有重跑。7：场景 `x8F5xyUWy9e`，泳池、吧台、椅子。距离从 10.45 m 降到 3.80 m 后 Planner STOP，SR 0、SPL 0、Oracle Success 0、NE 3.80 m、31 步。没有用 90°、180° 或 -90°。同条 `new_baseline` 是系统 STOP，NE 0.89 m。不是 50 条对照。目录现为 3 条，平均 SR 0.33。报告 `vln/reports/runs/v2-2_four_view/2026-11-07_1303_ep115_127/657ce588abf168c4/index.html`。分析 `vln/docs/analyses/2026-11-08_v2-2_four_view_ep7.md`。

**2026-11-07：** `v2-2_four_view` 新合同已跑 `2026-11-07_1303_ep115_127`。127：开局 `look_around` 后 180°，第一次 STOP 被四向图退回，第二次确认，SR 1、SPL 0.898、Oracle Success 1、NE 2.64 m、50 步、planner_stop。115：同样先 180°，后来用了 -90° 和 90°，最近 2.73 m，50 步用尽时 NE 3.31 m，SR 0、Oracle Success 1、max_steps。不是 50 条对照。报告 `vln/reports/runs/v2-2_four_view/2026-11-07_1303_ep115_127/5a8e1f6b5b0f9b47/index.html`。旧合同跑次 `2026-11-06_1833_ep127` 保留。

**2026-11-06：** `v2-2_four_view` 的 `2026-11-06_1833_ep127` 里有 episode 127 和 115，127 没有重跑。115：开局 `turn_around` 出衣柜，SR 0、SPL 0、Oracle Success 0、NE 5.32 m、47 步、planner_stop，最近 4.88 m。127 仍是 SR 0、Oracle 1、NE 3.49 m。两条合在一起的目录均值不是单条结果。新报告 `vln/reports/runs/v2-2_four_view/2026-11-06_1833_ep127/b55a9f46396f182b/index.html`。旧快照 `dc607a917ae7ced3` 只有 127。

**2026-11-05（画面一侧已接入并重跑 episode 1）：** `2026-11-05_2131_ep1_side`。`continue` 带 `target` 与 `image_side`；left/right 由程序转 30° 后再交给 Planner。本条 SR 1、NE 2.05 m、44 步、Planner STOP。step 19 选了左侧起居区并实际转向。报告 `vln/reports/runs/v2_delegation/2026-11-05_2131_ep1_side/ebc2036720b3b467/index.html`。不是 50 条对照。

**2026-11-05（仓库核对）：**用户要求检查并同步 `experiment/navgpt3/repo`。本地 `main` 工作区干净，提交 `f71232985b8a2edd2e2b57cc751f679c2f2b51b7`（2026-10-14，Use a YouTube badge beside project resources）。`git fetch` 与 GitHub API 都显示上游 `main` 尖端相同，领先/落后均为 0，因此没有执行 pull。未安装依赖、未下载权重、未跑实验。**

**2026-11-04（代码架构对照，只读）：用户要求详细了解 `vln_research/experiment/navgpt3/repo`（commit `f712329`）并对照 `vln/topics/new_baseline`。已沿主配置 `navgpt3_astra_r2r.yaml` 读完 launch → Planner runner → 八个 MCP 工具 → VLA `/act` → Environment `teleport`。仓库是三个 HTTP 进程：Planner（Claude/Codex SDK + MCP 工具）、Environment（Habitat-Sim 0.1.7，不用 Habitat-Lab）、NavGPT VLA（Qwen3-VL + MLP，8 个 waypoint，每步只执行下标 1 的 TELEPORT）。论文里的 ZEOS 线程 runtime 不在本仓库，README 写明 Unitree 部署另发；本仓库的复核是同步的，主配置 `review_every: 0`，VLA 停或单次委托满 200 步才把证据交回 Planner。`terminate_episode` 才结束 episode。`new_baseline` 仍是单进程 Habitat-Lab、前视 RGB、一次 API 最多 2 个离散动作、评测循环 50 步系统 STOP，走路和停止是同一个模型。两边都是 R2R-CE、成功半径 3 m、前进 0.25 m，但观察、动作、预算、是否训练不能直接比 SR。未安装依赖、未下载权重、未改两边代码、未跑实验。**

**2026-10-26（Cursor 交接已整理）：用户要求让后续 Cursor 知道本次讨论方向与整套工作流。新增 [研究方向_2026-10-26.md](研究方向_2026-10-26.md)，记录原始框架、用户确认的论文假设优先 / 单张4090 / 暂按RGB-D＋位姿、NavGPT-3核对结果、相关工作边界、候选事件触发复核机制、最小对照及否定条件。事件触发仍为助手建议，用户尚未选定执行器、模型或实施方向。已更新 [AGENTS.md](AGENTS.md)、[用法.md](用法.md)、[brainstorm.md](brainstorm.md) 和 [Cursor规则](../.cursor/rules/vln-research-workflow.mdc)，规则按 AGENTS→handoff→研究方向→用法交接；用法包含可复制接手语、文献/Zotero、实验、评测、回放/人工诊断、复现与交接步骤。修正规则和用法中“v1_subinstruction 尚未运行”的过时说法，并说明旧基线隔离限制的适用范围。建议用 Cursor 打开 ..；只打开子目录时显式附四份交接文档。下一窗口先理解和核对候选研究问题，按用户当次任务推进，不把归档当成新实验授权。本轮仅写上述文档和规则，没有修改实验代码、原始跑次或结果表，没有安装依赖、下载权重、调用导航模型或跑实验。**

**2026-10-26（brainstorm，尚未确定实施方向）：用户已精读 NavGPT-3，对自建 harness＋高层指令理解/进度判断＋低层规划器/VLA＋拓扑记忆的创新性和成功率感到迷茫；可申请单张4090、不希望走模型训练路线。异步答复明确：观测先按 RGB-D＋位姿讨论，优先验证可发表研究假设。已只读核对本项目50条基线分析（qwen3-vl-plus，SR12%、OSR18%，6次成功仅1次模型主动STOP）、子指令进度诊断、NavGPT-3 v2论文及本地官方实现。NavGPT VLA已输出agent-local八航点、每步执行首个；本地 navigation.py 将其转换为TELEPORT，environment/r2r.py 的teleport检查落点可导航性，可导航则设位姿，否则回退原语动作。真实机器人waypoint跟踪不应等同该仿真接口；官方README称Unitree部署runtime代码后续另发，不能说论文完全没做真机导航。论文Section4.4已提出event-triggered review；附录频率对照中两次受阻请求延后到既定检查，不是立即事件触发。额外检索发现AdaNav已研究不确定性触发推理；CA-Nav/C²Nav已有约束切段、语义/几何职责分离，所以这些宽泛口号不能直接算新贡献。讨论候选假设：用与当前instruction有关、具有几何证据的状态转换来调度高层复核，在相同在线预算下改善成功率/路线一致性，区别于固定周期、随机调度、通用受阻/视觉变化触发。需要先核对更近相关工作及事件可检测性，尚未证实原创或有效、用户尚未确定采用。建议先固定现成执行器/Planner/上下文，只改变调度，做小规模离线事件诊断再闭环；不要同时重写SLAM、局部规划、拓扑图和调度。坐标落地可由RGB-D＋位姿构建已观察局部地图/可达候选，VLM选候选，规划器执行；不应默认完整navmesh路径查询等同在线建图。仅更新本交接，无模型调用、权重下载、实验运行、指标登记或代码修改；旧主线限制未因本次讨论自动解除。**

**2026-10-25（目录整理完成）：用户指定 `vln_research/experiment/` 今后专门存其他 related work 的 GitHub 实现与复现实验，每个方法一个目录。首个为 `experiment/navgpt3/`，官方仓库 `https://github.com/metacognitionai/NavGPT-3.git` 已浅克隆并完整检出到 `repo/`，commit `f71232985b8a2edd2e2b57cc751f679c2f2b51b7`，独立 Git、工作区干净。原 `experiment/` 四份文件已归位：读表指南→`experiment/navgpt3/论文实验读表指南_NavGPT3.md`；evaluation/results→`复现/zeroshot_vlm_vln/`；跨论文方法效果分类→`related_work/方法效果分类_零样本与训练_API与开源.md`。新增 experiment、navgpt3、复现三个 README；同步 AGENTS、用法、文献索引、相关说明和 `.cursor/rules/vln-research-workflow.mdc`。论文 PDF/LaTeX/精读总结继续在 `related_work/navgpt-3/`，通过链接聚合；GitHub 实现用 repo/，避免与论文 source/ 混淆。164 个本地 Markdown 链接有效、原文档无缺失、results.md 哈希与移动前一致。未移动已有场景或原始跑次，未安装依赖、下载权重、调用模型或运行实验。本机显卡已识别为 RTX 4050 Laptop GPU（6GB），nvidia-smi 在当前工具环境未连通驱动；硬件适配估算未实测。当前下一步是按 navgpt3/README 的入口读代码，不能把下载完成称为复现实验完成。**

**2026-10-25（阅读后下一步咨询）：用户确认已完整读完的是 NavGPT-3，询问是否复现实验、如何开始，以及可申请的一张 RTX 4090 是否够用。本轮只读核对项目基线、精读总结及当前官方仓库/4B与8B模型卡，未下载代码或权重、未安装依赖、未跑实验。建议先沿单条 episode 理解 config → Planner/工具与返回证据 → VLA → 环境执行，再用官方4B权重做单卡少量推理验证；4090适配判断尚未实测，不承诺8B完整配置可用。当前研究仍是零样本提示词与上下文，不因本次咨询引入训练VLA或更换主线。**

**2026-10-23（最新已安装，替代此前两种候选比较方案）：用户认为功能复杂，明确改为只编辑①本轮instruction，②完整正文（历史在正文内），③图片及含义；删除System prompt、独立history编辑区、候选模式/名称/选择操作。默认回复一次就执行完批次（最多2动作）再暂停，只有一个“提交并执行”按钮。原图来源选择、预览折叠，保留STOP/退出/结果。inputs.py注册3插件，只构造USER消息，history/step占位符从实际上下文替换，手写历史直接改正文；标准Action History/History列表可提取进call.input_history，自由文字保留在request，标not_structured不伪造结构化历史。当前网页editor_version=3，旧进程前端提示重启。图片含义绑定仍用相邻“来源/说明文本+图片”块，整卡重排，确切字节/hash留证，不保证模型自动理解。**

**指定step复跑（通过CLI，默认不用）：--replay_from 源跑次或episode目录 --replay_step N [--replay_repeat 1]，单episode/输出repeat1、新tag。新replay.py只读v2源记录，重放0..N-1实际动作，不请求模型，逐步核对position/rotation/RGB JPEG/已记录metrics/环境步数；step N执行前暂停供编辑。位于原动作批次中间也能新建决策。载入源call的instruction、正文、确切图文绑定，旧自定义history转换正文；baseline current槽位推导来源step并在后续步骤更新当前图像/实际历史。非空System源请求明确拒绝无损载入，不静默删改。无call用默认输入。源/目标目录不得互相包含，split/环境配置需相同，源文件哈希变化或恢复不符中断留证。动作前缀在新run逐步独立留图、action_source=replay、无假call，纳入整条轨迹SR/SPL和100步总预算（用户确认“最大步数2”的2是笔误）；新决策从N继续，仍每批暂停。只测一批后点强制STOP，再用另一个tag复跑即可。此为人工干预诊断，不能当自动独立结果。interventions/replay.json保存源指纹/前缀/核对，episode.replay保存前缀与新动作数，报告banner/动作来源区分。旧legacy缺原状态不可指定step复跑，需从头跑；旧候选证据和报告comparison插件继续可读。**

**终端与入口：run.py默认tag v4_manual_simple（公共记录格式仍v2），--editor_plugins instruction,prompt,images。新增console.py将Python stdout/stderr及native FD1/2详细输出统一写run/logs/<时间>_<ID>.log，终端仅启动/必要错误/完成概况和网址；--verbose显示全部。结束由现有UI同端口/report/安全提供生成报告，不需要另起服务，最后打印HTML报告URL和实验网页。进程关闭后URL失效但reports文件保留，可用主网站长期查看。logs/与web/排除报告证据fingerprint，原调用/编辑/replay证据仍包含。run.py参数错误仍在终端直说，traceback进日志。当前用户8766仍是旧v3_manual_test1进程，未替用户停止；需其退出后新tag重启，不能用旧代码tag混写。**

**验证与交付：实际安装版77项Python（manual53、baseline9、viewer15）全过，Node旧UI与播放器通过，Python/JS语法、README链接/代码块、git diff --check通过。真实Habitat+假HTTP在/tmp/vln_manual_simple_smoke（源step2，改instruction/正文/历史/上传与排序，执行2动作后暂停再模型STOP，正式总5步）及/tmp/vln_manual_simple_stop_smoke（源step1位于原batch中间，执行2动作后人工STOP，总4步）通过。Chrome检查仅3编辑区、无system/history分区/比较、前缀0API、图文绑定、刷新草稿、滚动与DOM稳定、手机布局、同端口报告；终端实测只有6行状态/网址，无Habitat噪音，参数错误明确。12449个旧原始数据和受保护代码文件hash不变，未动src/evaluator.py/policy_base.py/model_turn.py/eval_spatial；不真调模型、不记正式研究结果、不commit/push。安装26文件、移除旧comparison.py/trials.py及专用前端/比较测试共6文件；安装前备份、日志/截图/证据哈希/安装清单在/tmp/vln_manual_simple_review/，临时开发副本已清理；8773/8774测试UI已停，用户8765/8766未触碰。manual README/总README/viewer README/evaluation已同步。后续以此段为准，下方“两种比较”是被用户撤回的历史方案。**

**2026-10-23（输入字段说明核查，只读）：用户询问 System prompt、User正文是否包含instruction、动作历史格式和预览缺instruction。已核对 inputs.py / 前端与当前本机8766的只读state：v3_manual_test1、step0 waiting，user模板有{{instruction}}和{{history}}，system为空，实际preview_messages已有完整instruction（嵌在USER正文靠后的Instruction:行），不是丢失。当前历史输入只允许STOP/MOVE_FORWARD/TURN_LEFT/TURN_RIGHT，前端每行输入，后端替换为Python列表样式repr（非严格JSON），step0通常[]。未改运行代码、草稿、跑次或调用模型；后续如调整界面可加instruction/history注入状态提示，不能默认将占位符已删除的字段重新强行注入。**

**2026-10-23（两种比较已完成并安装到实际 vln）：用户确认①同一画面多次请求模型，比较期间保持不动，选定后执行；②同一起点分别试执行，每个方案执行后恢复起点，再选择正式执行。已说明①是 prompt 研究主工具、②是可选局部诊断，并完成两种可选择及同 step 混用。主按钮默认“生成候选（保持不动）”，模式切换可“生成候选并试执行”；保留次按钮“直接调用并执行”。每份候选可命名，显示输入修改类别/哈希/图像和历史数量、动作与 reason；已有候选试执行复用原动作，不重复请求 API。同一个候选只试一次，不覆盖证据。选较早候选后，下步继承选中的编辑状态。step / call / conversation 独立，多 call 可以比较后只执行一份，一个选中 call 可以对应多实际 step。**

**证据与恢复：新增 topics/manual_prompt/comparison.py（StepComparison）、trials.py（TrialRunner）、实时 static/plugins/comparison.mjs 和报告 tools/experiment_viewer/static/plugins/comparison.js，接入 studio/controller/policy/web、app/index/CSS、实验侧 evaluator/recorded_loop、V2Adapter/manual 插件。每实际 step 的 comparison.json 保存全部候选紧凑索引、输入摘要、选择、试执行摘要，完整请求/回复仍在规范 calls/。诊断文件在 steps/step_XXX/trials/call_ID/{trial.json,after_observation.jpg,steps/step_000/{step.json,observation.jpg}}。范围是一个返回动作批次（默认最多两个动作；接近预算时可补系统 STOP），不是全 episode 分支评测。通过原始 env.step 试执行，绕过正式计数；恢复方式为重置同一 episode 并重放正式动作前缀，核对位姿1e-6、RGB完全一致、全部评测信息签名、环境步数与 active，恢复失败中断并保留未完成证据。试 STOP / 诊断中断也先恢复。比较期间不展示真实距离/地图/成功；只显示RGB、动作、位移、碰撞。诊断动作不写主轨迹、实际历史或SR/SPL。额外记录candidate_calls/errors、diagnostic_trials/steps、human_selected_decisions，人工挑选结果不得当自动单次决策结果。**

**安装验证与文档：75 项 Python（manual51 = 原43+比较8，baseline9，viewer15）在实际安装代码上全过；Node旧网页与播放器检查通过。真实 Habitat+假HTTP（fake-offline，无真实模型费用）验证固定画面多次回复、较早候选采用、已有候选试执行不重调模型、STOP恢复、非零正式动作前缀恢复、正式3步/5call/3诊断共4步严格分离。Chrome验证草稿/候选刷新恢复、原位滚动、手机布局、两种模式与原直接执行；报告验证候选表/试执行缩略图/选择与当前查看区别/多动作来源/播放不拉页/原始prompt不导出。报告工程产物 /tmp/vln_manual_comparison_qa/reports/runs/manual_prompt/vln_manual_comparison_smoke/8283864f290cd6e7/index.html，原始工程跑次 /tmp/vln_manual_comparison_smoke/。总README、manual README、viewer README、复现/zeroshot_vlm_vln/evaluation.md已更新。建议新tag v3_manual_compare（默认tag仍v2_manual_context，公共记录格式仍v2）；tag不自动加日期，不要用旧代码tag混写。完整操作见 ../vln/topics/manual_prompt/README.md。9982 个历史数据及受保护共享代码哈希不变，未改src/evaluator.py/policy_base.py/model_turn.py/eval_spatial，不真调模型、不commit/push、不登记假模型研究指标。工程日志/截图/原证据哈希/安装清单与安装前备份在 /tmp/vln_manual_comparison_review/，临时开发副本已清理；8771/8772测试服务已关闭，未触碰用户8765。**

**2026-10-23（最新需求澄清）：用户询问 tag 含义、目录是否带日期，并提出同一个 episode 的同一个 step 多次对比及合理展示。已核对当前实现：tag 是累计实验组目录名，`results/v2_manual_context/` 不自动加日期；启动时间在 launches.jsonl，同 tag 的完成条目会跳过。当前底层 EpisodeRecorder 支持一步多 call，报告基础插件也能切换多个 call，但 StudioPolicy 目前提交后立即执行，尚没有“同画面多次调用后选一个执行”或“同状态反复实际执行分支”的网页操作。已通过异步选择项询问用户更需要哪一种（推荐先比较模型回复再选择执行；另一种是各方案真实执行后恢复起点）。目前仅检查代码并说明方案，没有修改运行代码、目录规则或历史数据。后续按用户选择接入，保留全部对比证据、仅将正式采用轨迹计入主评测；真实分支需要恢复位姿、动作计数和评测状态，不能只重设相机。**

**2026-10-23（manual_prompt 迁移已完成，代码已安装到实际 vln）：默认 `--record_format v2`；新增 `inputs.py` 四类后端插件、`studio.py`、`studio_policy.py`、`recorded_loop.py`、`studio_web.py` 与 `static/` 前端插件。支持编辑 instruction、完整 system/user prompt、动作历史、当前 / 已经过的 step / 上传图片及说明。prompt 用 `{{instruction}}` / `{{history}}` / `{{step}}` 占位符；删去占位符就不注入对应字段，不把未发送历史冒充输入。图片卡片按“不可变来源 step / 哈希 + 可编辑含义 + 图片”成对排序，实际说明紧邻图片发送；预览与 API 使用同一构造函数。前后端都是注册插件，样式沿用报告查看器，网页轮询不重建输入与阅读内容。**

**输出整理：公共 episode.json / conversations.json / step / call 格式与 new_baseline v2 对齐；每个 step 独立图片；正式人工编辑、提交模板、备注、事件、STOP 和中断证据放 episode 的 `interventions/`。每次启动写 `launches.jsonl`，episode 关联 launch_id，同 tag 仍累计多次启动。全部网页中间数据集中在跑次 `web/episodes/<scene>_<id>/repeat_XX/<尝试ID>/`，含 draft / preview / assets / uploads / 最终界面图 / 可选视频；已发送图片另存 call/inputs，最终真实观察在末 step after_observation。报告 fingerprint 排除整个 web/，清理草稿不改变证据版本；interventions 继续纳入哈希。默认不写 MP4 / 拼接 frame，显式 --save_video 的视频也放 web/。**

**兼容与真实性：100 导航动作 + 系统 STOP、人工 STOP、退出补跑、tag 累计与 attempts 归档保留；未发 API 的 STOP 没有假 call，放弃的模型计划完整保留；迟到的人工请求不改写已经执行的模型 STOP 来源。`manual_context_edited_rounds` 根据相对当前默认输入的 edited_plugins 计算，自动更新图像和实际历史不计作人工修改。旧结果不改写，仅用 `--record_format legacy` 及旧网页继续；新旧格式在写元数据前隔离。默认新 tag 为 v2_manual_context，run.py 新增 --description / --no-report / --editor_plugins。正常结束自动生成 HTML，查看器用独立 manual.js 插件展示人工信息并正确显示 100 步预算。**

**验证与文档：实际安装版 43 项 manual 测试 + 9 baseline + 15 viewer = 67 项 Python 全通过，Node 播放状态检查通过。真实 Habitat 在 `/tmp/vln_manual_v2_smoke/` 用假 HTTP 完成两个 forward + STOP，Chrome 验证完整 system/user prompt、自定义 history、上传与重排、历史 step 图片、刷新恢复、手机布局、原位置提交与滚动稳定，生成报告在 `/tmp/vln_manual_v2_qa/reports/`；另做 Chrome 报告检查，确认图文/备注、原始 prompt 不导出、人工 STOP/100 步显示与回放稳定。工程验收无真实模型调用和费用，不登记研究结果。9982 个旧实验数据与受保护共享代码文件哈希不变。总 README、manual README、README_legacy、查看器 README 与 evaluation.md 均已更新；tests/browser_qa.mjs 保留在代码仓。工程日志/截图/原始哈希清单转存 `/tmp/vln_manual_v2_review/`，临时开发副本清理；测试服务 8768/8769 关闭，不影响用户 8765。没有 commit/push。**

**2026-10-23（工具说明）：用户要求把 HTML 报告、manual_prompt 网页逐轮改 instruction、Habitat episode 可视化三个工具的用法分别写入 README，并询问 manual_prompt 是否也应对齐 new_baseline 输出格式。已更新 `vln/README.md` 作为总入口、`vln/tools/experiment_viewer/README.md`、`vln/topics/manual_prompt/README.md`，新增 `vln/scripts/README.md`。包含启动命令、端口、操作、数据位置、退出与当前限制；建议报告网站用 8765、人工网页用 `--ui_port 8766`。`scripts/view_episode.py` 当前固定 `TARGET_EPISODE_ID = 11`、没有命令行选 episode，N 键未递增索引会重开同条；README 如实注明，脚本未改。已核对两套网页 CLI 的 --help 与文档链接，没有启动 Habitat 或调用 API。**

**格式结论：manual_prompt 应统一到公共 v2 step / call / conversation 与完整证据结构，同时保留 instruction 修改、备注、人工等待、强制 STOP 和中断记录；没有 API 请求的人工 STOP 不建假 call，模型计划与实际动作分别保留。对齐约定已写入 manual_prompt README 的“与 new_baseline v2 的格式对齐（尚未接入）”。本次只改 README，没有迁移 manual_prompt 代码、没有自动报告或 `--record_format v2` 参数，不能声称已经对齐。manual 的 100 步预算、人工干预、tag 累计组与 baseline 的 50 步独立跑次仍需区分；历史数据不改写。四份 README 的本地链接、代码块及 Git 已跟踪改动的空白检查通过；7508 个原始证据与受保护代码文件哈希仍完全一致。没有真实模型调用或 commit/push。文档工作区自身没有 Git 仓库。**

**2026-10-23（查看器后续修正）：用户要求实验 / 跑次名称下增加本轮改动说明，并反馈自动播放拉动整页、暂停按钮按不到。现已加入 `meta.json.description` / `--description`，目录与报告顶部显示同一段说明；只给旧报告补文字可 `python3 -m tools.experiment_viewer build --run <目录> --description "说明"`，不改原始数据。现有 50 条跑次说明保存在 `tools/experiment_viewer/run_descriptions.json`，明确“沿用 eval_spatial prompt，选样改为前 50 组任务各取第一条 instruction，最多 2 动作、最近 10 步历史”。新报告快照为 `reports/runs/new_baseline/2026-10-13_1720_first_instruction_50/f3344ebaa25cd0e0/index.html`；主网站默认选最新。旧 c671... 快照继续保留，已打开的旧回放标签需回到主网站重新进入新版。**

**滚动修正：移除每帧对缩略图的 `scrollIntoView`，只调整缩略图条的 `scrollLeft`；保留当前图片 DOM、避免暂停/播放时重建内容，预留回放区域高度并关闭动态区域的浏览器滚动锚定，播放控制栏保持可见。Chrome 在 1440×800 窗口复现旧版自动拉动约 174px；新版验证换帧与手动阅读位置保持、原位置鼠标点击暂停成功、末步高度变化不拉动页面、缩略图正常水平跟随。24 项 Python 测试、Node 播放器检查与 Chrome 桌面/手机检查通过。没有调用模型、改原始跑次或提交/push。`复现/zeroshot_vlm_vln/evaluation.md` 已要求后续每跑次写说明，查看器 README 已补操作方法。**

**2026-10-23（实验输出整改已完成）：用户批准以 `new_baseline` 为首个接入对象。默认 v2 独立记录 conversation / call / 实际执行 step，每个 step 有自己的观察图，不跨 step 去重；保留模型完整动作批次、执行候选和实际执行的对应关系。完整 request/messages、确切发送图片、response、HTTP 重试、输入历史、配置和相关代码快照独立归档；HTML 只导出动作、reason、历史、图像与评测信息。默认不生成 MP4/拼接 frame，`--save_video` 可显式导出。v2 与 legacy 不互相续跑；旧目录原样保留。代码在 `vln/tools/experiment_io/`、`vln/tools/experiment_viewer/` 与 `topics/new_baseline/` 的实验侧模块；没有改 `src/evaluator.py`、`src/policy_base.py`、`src/model_turn.py`、`topics/eval_spatial/` 或 baseline 的 prompt。**

**查看入口已生成：`../vln/reports/index.html`；正式旧跑次报告为 `reports/runs/new_baseline/2026-10-13_1720_first_instruction_50/c671c8af2ac537a0/index.html`，50 episodes / 2446 steps / 1217 calls / 45 次系统 STOP，SR 0.12、SPL 0.116413、Oracle 0.18、NE 8.803120，与原记录一致。`reports/` 已 Git 忽略。启动：在 `vln/` 运行 `python3 -m tools.experiment_viewer serve`，访问 `http://localhost:8765`；报告依赖本地 HTTP，不要只用 file:// 双击。需要新快照时 `python3 -m tools.experiment_viewer build --topic new_baseline`，不调用模型。操作与插件契约见 `vln/tools/experiment_viewer/README.md`。**

**验证：23 项 Python 测试、Node 播放器状态测试、Chrome 桌面/手机交互检查通过；真实 Habitat 使用假 HTTP 返回在 `/tmp/vln_habitat_output_smoke_final/` 做了单步 STOP 与完成后 no-op 检查，并验证 v2 图像、地图与前后指标在浏览器可读。没有真实模型调用、费用或新的正式实验结果，勿把 smoke 指标登记为研究结果。7508 个受保护文件哈希核对无变化，包括原始跑次与共享代码。`复现/zeroshot_vlm_vln/evaluation.md` 已同步新输出约定。本轮没有 commit/push，HEAD 仍为下面的改动前备份 `0c0c95f...`；测试预览服务在收尾时关闭。后续真实实验继续在 Habitat 环境运行原入口，默认 v2；显式续跑旧目录加 `--record_format legacy`。**

**2026-10-23：用户准备改动 `vln`，要求先将当前版本上传到原 GitHub 仓库，并明确指定主分支。已将 `../vln/` 原有未提交代码与分析报告（62 个文件）提交并推送到 `RyanYhy/vln_study` 的 `master`：`0c0c95f9e7ffe4c7facfce772c1d3d1f6894d10c`，提交信息 `Back up current VLN experiments before further changes`。备份标签 `backup-2026-10-23-before-changes` 已推送并核对指向同一提交；远端 master 与本地 HEAD 一致，本地当前为 master，工作区干净。按既有 `.gitignore` 排除数据集、原始 results、`.env` 和缓存；本次备份不包含独立的 `vln_research/` 文档工作区。未改实验逻辑、未跑实验；`src/evaluator.py` 的已有改动原样纳入备份。下一步由用户指定具体项目改动。**

**2026-10-22：用户正在精读 NavGPT-3，询问其图记忆/回溯与验证/恢复两篇引用是否值得读。初步核对结论：HAM-VLN 值得优先精读；EmbodiedSkills 先定向读 v1 的 §3.2–3.6、§5.5、§6，机械臂训练设定不能直接迁为 VLN 实验证据。两篇 `paper.pdf`、LaTeX `source/` 和幻觉翻译现成 `paper_zh.pdf` 已归档到 `related_work/ham-vln/`、`related_work/embodiedskills/`，README 记理由与边界，尚未八条精读。HAM-VLN 仅 v1，中文从基础编号入口取得；EmbodiedSkills 最新 v2 已改题并转向世界动作模型辅助候选选择，本次特意保存用户给出及 NavGPT-3 引用标题对应的 v1，中英源码一致。Zotero 主条目 `TCJBVRZY` / `GEALVVZD`，均加入唯一 `VLN` 集合（16 篇），四个附件哈希一致，见各目录 `archive.json`。正常文库 19 个文献主条目、46 个附件、6 条笔记、158 条批注。原有条目保留，无新翻译任务，未改实验。**

**2026-10-17（最新下载）：SpaceVLN `2606.08992v1` 的英文、幻觉翻译中文、LaTeX 已放 `related_work/spacevln/`；LightZeroNav `2603.16947v2` 英文及源码已放 `related_work/lightzeronav/`，该目录 `paper_zh.pdf` 实际为同编号旧版 EmergeNav v1 的现成译文，指定 v2 查询无中文，不能拿旧中文核对 v2 表格。两篇均已入 Zotero 唯一 `VLN` 集合（现 14 篇）；主条目分别 `RT49K6AH`、`ZRXJCYPX`，四个 PDF 两处哈希一致。索引原 EmergeNav 条目已改为 LightZeroNav v2，同编号不重复。README、Zotero 管理记录已更新，尚未八条精读，未提交新翻译任务。正常文库 17 个文献主条目、42 个附件、6 条笔记、158 条批注。未改实验。**

**2026-10-17（指标学习续）：用户明确要求按“零样本/训练过”及“昂贵 API/开放或便宜模型”查当前效果。新增 `related_work/方法效果分类_零样本与训练_API与开源.md`，并在读表指南顶部链接。主口径 R2R-CE val_unseen；LightZeroNav 开放 4B/8B/32B 子集 SR27/30/38；C²Nav 同系统 Qwen8B31、32B39、GPT-5.5 44；AgenticNav v3 同100条 Qwen3.8-27B48、GPT55、Gemini2.5Pro58、Gemini3.7Flash76（Flash 费用未核实）。SpaceVLN 完整1839条：本地 Qwen3.5大模型48.9/32 SPL，Qwen3.5Plus/Flash API53.3/34.5；缓存感知每条$0.010，Qwen3VLPlus/Flash40.3、$0.028。GPT-6-Astra报告零样本100条81.3±2.5，不是完整split。训练开放组 NaVILA54/49、NavGPT VLA8B76.94/70.61；混合Astra+训练VLA完整81.51/70.42。Qwen-RobotNav官方说暂无发布权重计划，不能因底座Qwen而称可下载导航模型。费用为论文历史口径，不等于统一全成本。只查在线原始资料，未新下PDF/源码、未改Zotero、未改实验。**

**2026-10-17 · VS Code Markdown 预览排查：用户反馈打开 `.md` 后右上角没有预览按钮，但已亲自确认 `Ctrl+Shift+V` 能正常打开预览。VS Code 1.109.2；内置 `vscode.markdown-language-features` 已加载、未禁用，`Markdown Preview` 已注册；用户设置仅有 PDF 打开关联，没有覆盖 Markdown，未发现第三方 Markdown 预览冲突。可以确认预览功能正常；按钮未显示的具体界面原因（工具栏折叠、隐藏等）尚未核实，不能当成已找到确定原因。本窗口未修改 VS Code 设置、未安装扩展、未改实验。**

**2026-10-17（数据集学习之后）：用户要求理解 SR / SPL / NE / OSR / nDTW 等指标、当前方法结果范围、为何 SR 80% 与 19% 都能见于论文，并指定 NavGPT-3 作为 LaTeX 读表示例。已核对本地 v2 的 Table 6（完整 split）、Table 3/5（100 条消融）、Appendix D/E、训练与工具接口，并查官方近期资料。新增 `experiment/navgpt3/论文实验读表指南_NavGPT3.md` 和 `related_work/navgpt-3/summary.md`（八条），更新 README 索引。关键：NavGPT-3 是训练 VLA + Planner 系统；R2R SR76.94→81.51，SPL70.61→70.42；RxR SR82.39→90.43。Human90.4 来自离散英语 RxR，不是严格同条件 CE 人机比较。19% 可定位到 Open-Nav-GPT4 的约100条子集；跨训练/输入/预算不可直接排名。未改实验、未独立运行 NavGPT-3、未改 Zotero 标签。NavGPT-2 / NavJev 仍未八条精读。**

**2026-10-17：按用户点名新增 NavJev（arXiv `2609.34969v1`，2026-09-28）。英文 `paper.pdf`、幻觉翻译已有的中文 `paper_zh.pdf`、LaTeX `source/` 已保存到 `related_work/navjev/`；书目信息与初步相关性见该目录 README，尚未八条精读。Zotero 主条目 `84RB6F75`，英文附件 `Y5G3CIQ7`、中文 `TYUAT6HT`，已加入唯一 `VLN` 集合 `KGITY4XA`（现 12 篇）；两边附件哈希一致。正常文库 15 个文献主条目、38 个附件、6 条笔记、158 条批注。用户再次要求项目与 Zotero 双份保存，已明确补入 AGENTS.md。访问本机 Zotero / 幻觉翻译需绕过当前代理；TLS 校验未关闭，未提交新翻译任务。未改实验代码、未跑实验。**

**2026-10-15：NavGPT-2 / NavGPT-3 的中英 v2 已入 Zotero，中文从用户 `~/文档/` 原件复制到项目各自 `paper_zh.pdf`，原件保留、哈希已核对；两篇源码及 README 齐，尚未八条精读。六条重复网页已移入废纸篓。用户明确只需一个 `VLN` 集合，不按主线、训练方式或扩展方向细分；已建集合 `KGITY4XA` 并核实包含 11 篇 VLN 论文，其他 3 份资料保留原位。正常文库有 14 个文献主条目、36 个附件记录、6 条笔记、158 条批注。VS Code 已安装 `tomoki1207.pdf` v1.2.2 并设置 PDF 默认用 `pdf.preview`；已打开 NavGPT-2 中文 PDF 验证实际显示。详情见 `related_work/zotero管理.md`。未改实验代码、未跑实验。**

**`v1_subinstruction` 的 History 已跑 episode 1、8、17（`2026-09-23_1405_history`）。SR 0.33，和这三条加 History 之前一样。`last_passed_number` 全程 0。Ep1 的 observe 写了门已不在画面里，数字不跟。Ep17 早停改由走路模型发出。分析：`vln/docs/analyses/2026-09-23_v1_subinstruction_history_ep1-8-17.md`。走路正文仍不改。**

---

## 已经确定不用再动的

- ✅ 新增论文双份归档（2026-10-17 再次明确）：项目保存 PDF、已有中文与源码；Zotero 一篇一个主条目，中英 PDF 为子附件，加入现有 `VLN` 集合并核对文件哈希。NavJev、SpaceVLN、LightZeroNav、HAM-VLN、EmbodiedSkills 已完成；集合现为 16 篇（含用户指定的 NavGPT-3 关联参考）。LightZeroNav 中英文版本不同，详见该目录 README；EmbodiedSkills 本次统一归档引用标题对应的 v1，最新 v2 已改题，不要混读。规则已写入 `AGENTS.md`，不需要每次再询问是否入库。
- ✅ 评测底座：Habitat + R2R-CE，`val_unseen`，成功半径 3 m，前进一步 0.25 m，评测循环默认最多 50 步掐停。配置在 `../vln/config/vln_r2r.yaml`。
- ✅ 代码布局：一个研究方向 = `../vln/topics/<id>/`（`policy.py` + `run.py` + `results/<run_id>/`）。时间戳跑次不覆盖。
- ✅ 分析归档：读完数据后的结论只写 `../vln/docs/analyses/`，不写进原始跑次目录。
- ✅ 当前主 prompt 基线是英文空间对齐 `eval_spatial`（居中再前进）。后续变体都相对它改一刀。
- ✅ 科研文档工作区在 ``；代码仍在 `../vln/`。日常怎么走见 [用法.md](用法.md)。
- ✅ 个人 skill：`research-workflow`（骨架/抓论文）、`grill-me` + `grilling`（点名盘问，已关自动调用）。不装 `grill-with-docs`。澄清节点用**新窗口**点名 grill，拍板写入 [brainstorm.md](brainstorm.md)，不要新建 `CONTEXT.md`。
- ✅ DeepXiv MCP：包装服务 `~/.cursor/mcp-servers/deepxiv_mcp.py`，配置 `~/.cursor/mcp.json`，token 在 `~/.env`。自动申请的 token 不能跑 `ask_arxiv`（403）；`search_papers` / `get_paper_brief` 可用。
- ✅ Zotero MCP：`zotero-mcp-server` 0.12.4 装在独立 venv `~/.cursor/mcp-servers/zotero-venv`（不要装进 conda base，会把 mcp 降到 1.x、弄坏 DeepXiv）。`~/.cursor/mcp.json` 里 `zotero` 走 `python -m zotero_mcp serve`，`ZOTERO_LOCAL=true`。本机 Zotero 9 本地 API 只读；入库用 connector。
- ✅ Zotero 整理（2026-10-15）：全部主条目 key、清理记录、批注分布见 [related_work/zotero管理.md](related_work/zotero管理.md)。NavGPT-2 / 3 中英附件已导入；六条重复网页已移入废纸篓，未清空；11 篇 VLN 论文已归入唯一集合 `VLN`（`KGITY4XA`）。用户不需要按方法、训练或主线细分，后续沿用。发现综述附件 `PFEFIGT4`、NavGPT 英文 `GTSHSSLR` 本机目前只有文本缓存，未找到 PDF；后者有 89 条批注，恢复时保留原附件身份，不要删掉重导。
- ✅ VS Code PDF 预览：`tomoki1207.pdf` v1.2.2 已安装；用户设置 `workbench.editorAssociations` 中 `*.pdf` 指向 `pdf.preview`，已实际打开 NavGPT-2 中文 PDF 验证。旧的二进制提示标签关闭后重开即可。
- ✅ [related_work/README.md](related_work/README.md) 已覆盖重排（2026-09-21）。CA-Nav 现有稳定 arXiv `2412.10137`。优先精读前 5 篇 PDF+LaTeX 已落盘，并在 Zotero 成 preprint + Full Text PDF（keys：Open-Nav `RCW22USL`，CA-Nav `WHBME86E`，C²Nav `MRW27U48`，Three-Step Nav `8RUEI6ZQ`，LaViRA `KDNBC9UE`）。入库时 connector 多造的 6 条短标题网页已于 2026-10-15 移入废纸篓：`E2TQ7GPJ` `NG9RYEIE` `NK9AJGFQ` `FSBHUQ6S` `D3FLPC5J` `ELGZ62EY`。
- ✅ 幻觉翻译中文 PDF：有现成的才下。Open-Nav、CA-Nav、Three-Step Nav、LaViRA 已有 `paper_zh.pdf`。C²Nav（`2609.15142`）没有现成译文，**不加、不提交翻译**。规则在 [AGENTS.md](AGENTS.md)「读论文的规矩」。脚本：`~/.cursor/skills/research-workflow/scripts/fetch-hjfy-zh.sh`（只拉已有 zhCN）。
- ✅ 精读总结固定八条，写在 `related_work/<目录>/summary.md`。优先精读前 5 篇都已写：Open-Nav、CA-Nav、C²Nav、Three-Step Nav、LaViRA。索引在 [related_work/README.md](related_work/README.md)。

## 正在做

- 🔄 指标与实验阅读：用户现在从数据集转向读实验表；先看 `experiment/navgpt3/论文实验读表指南_NavGPT3.md`，具体论文精读见 `related_work/navgpt-3/summary.md`。教学手算数据均标为虚构；主表数据按本地 v2 源码。NavGPT-3 的开发 train100、消融 val100、主表完整 split 要分开；本项目默认50步而论文预算500，动作语义也不同。初始朝向、传感器、终止、collision/sliding、模型与样本量都是可比性条件。下一学习内容由用户指定。
- 🔄 2026-10-17 数据集学习继续：用户问场景实例、MP3D / R2R / RxR 完整下载是否走 Hugging Face。已核对官方 MP3D 浏览器与访问申请、R2R 下载脚本、RxR Google Cloud Storage 与可视化代码、VLN-CE 的 CE 版本入口。只查资料，未下载数据。实查本机 MP3D 只有 11 个 GLB，完整覆盖 `val_unseen`；其他 split 的场景缺失，四个 split 的任务 JSON 均在。已修正 `dataset.md` 的“已就绪”口径，不能把现有 MP3D 称为完整 90 场景。
- 🔄 用户开始学习 VLN 前置知识，已询问常见任务数据集及区别、场景数据集是否只有 MP3D 和 HM3D，当前深入比较 MP3D 与 HM3D。本窗口查阅原始论文和官方资料，介绍任务数据集与本项目 R2R-CE / `val_unseen`；场景层面重点区分 MP3D（经典基准环境）、HM3D / Gibson（也用于扩大 VLN 训练数据）与 Replica / HSSD / ProcTHOR 等更广义具身环境，避免把 Habitat 支持的场景都称为常用 VLN 基准。比较 MP3D / HM3D 时说明独立数据集、90 / 1000 场景、数据与标注差异，以及两者均可用于连续环境；HM3DSem 是部分场景的语义标注扩展。没有改实验或下载新论文；尚未指定下一项学习内容。
- 🔄 数据集学习继续：用户追问 R2R / RxR / R4R 的详细理解。已核对三篇原论文的任务与采集方式：R2R 最短路线配三条人工英语指令；RxR 两层路线采样、多语言独立标注、Guide / Follower 与词—位姿时间对齐；R4R 拼接 R2R 路线和指令，强调路径忠实度及 CLS。讲解示意与论文统计要分开，避免把 R2R 的 4–6 条图边解释成低层动作数，或把 R4R 的 4 解释为固定四间房。
- 🔄 `v1_subinstruction` 诊断集已跑、已登记、已写分析
  - 跑次：`vln/topics/v1_subinstruction/results/2026-09-23_1300_ep4-18`。分析：`vln/docs/analyses/2026-09-23_v1_subinstruction_ep4-18.md`
  - 代码：不再退回 `eval_spatial`。不改 `eval_spatial`，不改 `src/evaluator.py`
  - 拆分和 passed 的逐条原文：`vln/docs/analyses/2026-09-23_v1_subinstruction_split_and_passed.md`
  - History 已跑：`2026-09-23_1405_history`。passed 仍全是 0。分析：`vln/docs/analyses/2026-09-23_v1_subinstruction_history_ep1-8-17.md`
  - **下一步**：用户点名后再动。不要把「observe 里写了不在画面里」当成 passed 已经会跟着走。走路 `_spatial_body` 仍不改
- 🔄 文献与实验交接仍有效
  - 已排除：把 `vln/` 整仓改成 GitHub 那套文件夹名；复制 `data/` 和历史 `results/`；用 `grill-with-docs` 在仓库根写 `CONTEXT.md`
  - 需要跑实验时，先读 [用法.md](用法.md) 和 [复现/zeroshot_vlm_vln/evaluation.md](复现/zeroshot_vlm_vln/evaluation.md)，在 `vln/` 里跑，登记到 [复现/zeroshot_vlm_vln/results.md](复现/zeroshot_vlm_vln/results.md)

## 还没动

- ⬜ 局部规划不在第一版。episode 1–3 已跑，不要用换 episode 代替看衣帽间
- ⬜ 其余 related_work 条目的 PDF 和 `summary.md`（VLMnav 及以后；已下载的优先精读 5 篇总结已写完）
- ⬜ 在完整 `val_unseen` 或固定诊断集上重跑 `eval_spatial` 作为正式对照表（现有数字都是小样本）

---

## 踩过的坑，别再踩

1. **效果看起来变好，先看是不是评测口径变了** —— 必须同时报 SR / SPL / NE / Oracle Success；成功半径固定 3 m。
2. **居中不等于到点** —— `eval_spatial` 能走出走廊，仍会远看地标就 STOP、或 50 步从不 STOP。
3. **拱门 / 近窗会早停** —— 大拱门从远处就「清晰可认」；台球室开局窗在前景会被当成该停。
4. **指令里的 turn left 会在语义层被当成持续左转** —— 把输出改成 A/B/C/D 解不开；`eval_spatial_alias` ep1–5 的 SR 从 0.40 掉到 0.00。
5. **禁止「因指令而连转」会把碰巧有效的单向左转也禁掉** —— `eval_spatial_subgoal` 卧室三条卡在同一处（剩余约 8.73 m）。
6. **阶段解析对了，arrived 可以全程为 0** —— `eval_spatial_stages` 锁在第 1 段，SR 0。
7. **commit 时的剩余步数会被 prompt 示例吸住** —— `eval_spatial_commit_stop` 三条都写成 ~1.5 m ≈ 6 FORWARD。分析：`../vln/docs/analyses/2026-09-16_eval_spatial_commit_stop_arch.md`。
8. **旧结果目录曾叫 `streamvln`，不等于在复现 StreamVLN** —— StreamVLN 是训练 Video-LLM；本项目是 API 零样本。
9. **sub-instruction 对不上原文会整份退回，一个空格就够** —— 只适用于 `2026-09-23_0012_v1`。之后代码已不再退回。Ep1/3 名单合法时 passed 仍可以全程为 0。分析：`../vln/docs/analyses/2026-09-23_v1_subinstruction_ep1-3.md`。
10. **passed 可以在人已经进圈时仍是 0；只有一段时开局看见名词就会系统 STOP** —— `2026-09-23_1300_ep4-18`：Ep8 成功时 passed 仍是 0；Ep12 走路模型在 passed 0/2 时自己停在拱门；Ep17 一段整句，step 0 系统 STOP，NE 8.61 m。分析：`../vln/docs/analyses/2026-09-23_v1_subinstruction_ep4-18.md`。

---

## 给下一个窗口的第一句话

> 最新manual_prompt已精简安装：只有instruction、完整正文（内含history）、图片/说明，默认一次回复执行完批次后暂停。CLI --replay_from <v2源跑次> --replay_step N 可在新tag重放同episode前缀并核对后，从N暂停编辑再继续；100步总预算不重置，单轮测试后人工STOP。默认tag v4_manual_simple，日志进logs/，最后打印同端口/report/与实验网页。77项Python/Node/真实Habitat假模型/Chrome检查通过，12449旧文件hash不变，无真实API/commit/push；日志备份/tmp/vln_manual_simple_review/。用户8766仍旧进程需退出重启，未替用户操作。以下两种比较方案是历史需求，已被本次精简撤销，不要重新加回默认网页。

> manual_prompt 两种比较方式已安装：默认固定画面生成多个候选后选择执行，也可试执行一个返回批次并完整恢复再选择。独立比较插件展示候选/诊断图片/最终选择，comparison.json与trials/保存证据；只正式采用的动作计入主指标。新操作建议 --tag v3_manual_compare --ui_port 8766，见 vln/topics/manual_prompt/README.md。75项Python、Node、真实Habitat假模型和Chrome两界面检查通过，9982旧证据哈希不变；测试服务已停，未真实API/commit/push。工程日志在 /tmp/vln_manual_comparison_review/。以下“尚未接入”等叙述均是之前阶段历史记录。

> 最新 manual_prompt 已迁移 v2 并安装到实际 vln，支持完整 prompt / history / 多图与含义编辑，前后端插件与报告同风格。正式人工证据在 interventions/，网页中间数据全部在 web/，完整调用与 step 保持 v2；旧数据只用 legacy。启动见 vln/topics/manual_prompt/README.md，建议 --tag v2_manual_context --ui_port 8766 --description。67 项 Python、Node、真实 Habitat 假 HTTP + Chrome 编辑器与报告检查通过，9982 个旧证据和受保护文件哈希不变，未真实调用模型或提交 GitHub。以下“尚未迁移”段落仅是此前工具文档阶段的历史记录。

> 最新已补齐三个工具 README，总入口在 `vln/README.md`。manual_prompt 当前仍是旧格式，README 已说明 v2 对齐目标，但运行代码尚未迁移；不要误称支持 `--record_format v2` 或自动 HTML。用户问格式是否需要统一，结论是应统一公共记录、保留人工干预语义。此前 new_baseline 的 v2 输出和 localhost 报告已完成，当前最新正式报告快照 f3344ebaa25cd0e0；本地更改尚未提交，HEAD 为备份 0c0c95f。旧的“工作区干净、等待改动”段落属于备份时的历史状态。

> 2026-10-23 已按用户要求把 vln 当前版本上传到原仓库 `https://github.com/RyanYhy/vln_study` 的主分支 `master`。提交 `0c0c95f`，备份标签 `backup-2026-10-23-before-changes`，远端核对一致。当前本地也在 master，工作区干净；数据集、原始跑次、`.env` 和独立 vln_research 文档工作区未包含。用户准备改动项目，等待其指定具体内容；本次仅备份原有文件，未改实验逻辑。

> 最新完成 NavGPT-3 两篇引用的归档：HAM-VLN 建议优先精读，EmbodiedSkills 先看验证/恢复与消融；见各目录 README。两篇中英 PDF 和源码均已保存，Zotero `VLN` 集合现 16 篇，附件哈希一致。EmbodiedSkills 已改题的最新 v2 与这里的 v1 方法重点不同，本次按用户给出和引用标题统一存 v1，勿混用。用户仍在精读 NavGPT-3；这两篇尚未按八条写 summary.md，实验主线未改。

> 最新完成 SpaceVLN / LightZeroNav 双份归档，见 `related_work/spacevln/README.md`、`related_work/lightzeronav/README.md`；Zotero 已入唯一 `VLN` 集合（14 篇），附件哈希一致。SpaceVLN 中英 v1；LightZeroNav 英文与源码 v2、中文是 EmergeNav v1 旧译文，已注明，不能混引。两篇尚未八条精读。下方是较早的指标学习与文献交接，实验主线未改。

> 最新请求是按训练方式和模型费用/开放性分类理解当前效果；详见 `related_work/方法效果分类_零样本与训练_API与开源.md`。不要把开放权重等同便宜、Flash等同已核实低价、子集80%等同完整split80%，也不要把Qwen-RobotNav当已开放导航权重。新检索表明近期零样本旗舰API的100条子集也可约80%，经济Qwen API完整R2R-CE有53.3%的自报结果；旧例子二三成不代表当前上限。本次没有新增论文归档、没有改实验。

> 用户正在学习 VLN 实验指标与读表。指定 NavGPT-3 v2，已完成 `related_work/navgpt-3/summary.md` 八条精读与 `experiment/navgpt3/论文实验读表指南_NavGPT3.md`。重点是先确认可比条件，再看 SR / OSR / SPL / NE / nDTW；81.51% 属于训练 VLA + Planner 的完整 CE 系统，Open-Nav 的19%属于零样本决策子集。实验未改，NavGPT-2 与 NavJev 仍待精读。下方较早窗口的“NavGPT-3 尚未精读”记录是历史状态。

> 最新新增文献是 NavJev：`related_work/navjev/` 已有中英 PDF 和源码，Zotero `84RB6F75` 已入 `VLN` 集合（12 篇），两边文件哈希已核对。尚未八条精读。新增论文要同时放项目与 Zotero，规则已写入 AGENTS.md；本机 Zotero API 只读，入库走 Connector。若代理导致本机 502 或幻觉翻译 SSL 错误，对这些请求禁用代理即可重试，保留 TLS 校验。

> 最近窗口已完成 Zotero 整理和 VS Code PDF 预览配置：NavGPT-2 / NavGPT-3 中英 v2 已入库；六条重复网页已移入废纸篓；用户指定所有 VLN 论文放同一个 `VLN` 集合，已归入 11 篇，不要再按训练方式或主线细分。`tomoki1207.pdf` 扩展已安装并实际显示中文 PDF。详细状态见 `related_work/zotero管理.md`。两篇 NavGPT 新文献尚未按八条格式精读。以下实验交接仍有效。

> 先读 `AGENTS.md`、`handoff.md` 和 `用法.md`。`v1_subinstruction` 已跑诊断集 `2026-09-23_1300_ep4-18`：SR 0.11，8 条 passed 始终 0，Ep17 开局系统 STOP。分析在 `vln/docs/analyses/2026-09-23_v1_subinstruction_ep4-18.md`。episode 1–3 还没用去掉退回之后的代码重跑。不要改 `eval_spatial` 和 `src/evaluator.py`。跑实验必须走 `复现/zeroshot_vlm_vln/evaluation.md`；分析写到 `vln/docs/analyses/`。
