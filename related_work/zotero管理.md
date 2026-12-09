# Zotero 管理记录

更新日期：2026-11-17。通过本机 Zotero 只读 API 读取个人文库，并检查附件文件。用户确定的分类规则：**只建一个 `VLN` 集合，把 VLN 相关论文放在一起，不按训练方式、主线、对照或扩展方向细分。**集合已建立并核对成员。六条重复网页已进入废纸篓，未清空废纸篓，未合并条目。

## 现在有什么

**2026-11-17 最新核对（HSGM / MapGPT / Qwen-RobotNav 入库后）**：新增三个 preprint 主条目、六个中英 PDF 附件。`VLN` 集合现含 **19** 篇。中文均为幻觉翻译 **5 页 preview**（附件标题已注明）；英文全文项目/Zotero SHA-256 一致。主条目：HSGM `2KPNIGZR`、MapGPT `JENPTCUF`、Qwen-RobotNav `XM4LREHG`。详见各目录 `archive.json`。未改已有条目、笔记或批注，未跑实验。

**2026-10-22 历史核对（HAM-VLN / EmbodiedSkills 入库后）**：新增两个主条目、四个中英 PDF。当时正常文库 19 个文献主条目、`VLN` 集合 16 篇。EmbodiedSkills 是用户指定的 NavGPT-3 关联参考；其最新 v2 已改题，当时特意保存引用标题对应的 v1。

**2026-10-17 历史核对（SpaceVLN / LightZeroNav 入库后）**：在 NavJev 之后新增 SpaceVLN、LightZeroNav 两个主条目和四个 PDF。正常文库当时有 17 个文献主条目（16 个 preprint、1 个 journalArticle）、42 个附件、6 条笔记、158 条批注，共 223 条记录；`VLN` 集合含 14 篇论文。LightZeroNav 的中文附件明确标为 EmergeNav v1 旧译文，英文为 LightZeroNav v2。以下导入和清理数字保留较早历史过程。

导入前：12 个文献主条目、6 个重复网页条目、32 个附件记录、6 条笔记、158 条批注；集合为 0。附件记录包含 PDF、网页快照和笔记插图，不能把附件数当论文数。导入后新增 NavGPT-2、NavGPT-3 两个主条目和四个 PDF 附件：现有 14 个文献主条目、6 个重复网页条目、36 个附件记录；笔记和批注数量不变。

清理后（不含废纸篓）：14 个文献主条目、0 个网页条目、36 个附件记录、6 条笔记、158 条批注，共 214 条记录。已核对恰好移除了下述六个网页 key；其余条目、附件、笔记和批注保留。随后新增一个 `VLN` 集合，key 为 `KGITY4XA`，包含 11 个论文主条目，无子集合。

`VLN` 集合现包含以下 19 篇论文与关联参考：

| 论文 | 主条目 key |
|---|---|
| Open-Nav | `RCW22USL` |
| CA-Nav | `WHBME86E` |
| C²Nav | `MRW27U48` |
| Three-Step Nav | `8RUEI6ZQ` |
| LaViRA | `KDNBC9UE` |
| NavGPT | `9XDNWAKJ` |
| NavGPT-2 | `UF6TCN4G` |
| NavGPT-3 | `SWI8GY2M` |
| NavJev | `84RB6F75` |
| SpaceVLN | `RT49K6AH` |
| LightZeroNav（含 EmergeNav v1 旧中文） | `ZRXJCYPX` |
| HAM-VLN v1 | `TCJBVRZY` |
| EmbodiedSkills v1（NavGPT-3 验证/恢复关联参考） | `GEALVVZD` |
| StreamVLN | `UWNA96BY` |
| From Instruction Following to Cognitive Navigation: A Survey on the Evolution of Vision-and-Language Navigation | `GCAQ2DQD` |
| Co-NavGPT | `EFBTHNBN` |
| HSGM | `2KPNIGZR` |
| MapGPT | `JENPTCUF` |
| Qwen-RobotNav | `XM4LREHG` |

其余三个主条目保留原位，未新建其他集合：LLaVA-Video `CVZ7BMUC`、深入理解 AI Agent：设计原理与工程实践 `N9KF5BX3`、FAST-LIO `ZYDX7C3X`。相关模型背景材料不因曾用于导航就自动视为 VLN 论文。

集合只用于集中查找论文；加入集合不会复制论文或更改附件父子关系。任务、训练和评测设定的差别继续写在论文精读总结中，不用集合名表达。

## 具体混乱在哪里

1. **VLN 论文已集中到单一集合。**原来集合为 0；现在已建 `VLN` 并归入 11 篇论文。已有标签保留，本次没有额外建立阅读状态分类。
2. **六条短标题网页与正式论文重复，现已移入废纸篓。**清理前重新核实它们均无子附件、笔记或批注：Open-Nav `E2TQ7GPJ` / `NG9RYEIE`、CA-Nav `NK9AJGFQ`、C2Nav `FSBHUQ6S`、Three-Step Nav `D3FLPC5J`、LaViRA `ELGZ62EY`。用户已授权清理，通过 Zotero 界面操作后，用本地 API 核实六个 key 均在废纸篓、已从正常文库移除；正式主条目保留。未清空废纸篓。
3. **项目文件和 Zotero 的附件不齐。**Open-Nav、CA-Nav、Three-Step Nav、LaViRA 在项目里已有中文 PDF，但各自 Zotero 主条目下当前只有英文 PDF。可后续补为中文子附件，无需再建中文论文主条目。C²Nav 仍遵守“没有现成译文就不加”。
4. **两条 PDF 记录在本机未找到对应文件。**综述 `PFEFIGT4`、NavGPT 英文 `GTSHSSLR` 的存储目录里目前只有 `.zotero-ft-cache`，没有 API 所列 PDF。可能尚未从同步端下载，需在 Zotero 中打开检查。NavGPT 另有 `AWRRXC8I`（`NavGPT.pdf`）和中文 `4UCVRGHZ`，但不能据此直接删掉旧附件。

批注分布：NavGPT 89、Co-NavGPT 41、StreamVLN 28。NavGPT 的 89 条批注挂在上述 `GTSHSSLR` 上；恢复其文件时应保留原附件身份及页码对应关系。不要用删除旧附件、重导新附件的方式处理。

## 配合当前工作流的规则

- **VLN 论文放进 `VLN`。**遵循用户确认的单一集合方案，不再自行增加方法或用途子分类，也不批量改写现有标签。
- **一篇论文一个主条目。**英文原文与中文译文都挂在它下面，附件标题注明语言、版本、译文来源。这次两篇已采用 `English PDF (arXiv v2)` / `Chinese PDF (hjfy, arXiv v2)`。
- **Zotero 保存书目、PDF、批注；项目保存正式总结。**八条精读总结仍以 `related_work/<目录>/summary.md` 为准；Zotero 可放一句当前问题和总结文件路径，避免复制一整份总结后两边失配。LaTeX 保留在项目 `source/`。
- **保留文件副本管理方式。**本次附件导入 Zotero 存储，项目里另有可追溯副本；不把附件链接到可能被清理的 `~/文档`。英文用于看图，细查数字与公式用源码，中文用于泛读。
- **新增论文先归类，再决定是否精读。**整理书目不代表要下载索引里的全部论文；仍优先已有五篇和用户点名的论文。

重复网页已清理，VLN 集合已完成。后续新增 VLN 论文沿用此集合；两个本地缺文件的附件仍待核对同步和原文件。

## VS Code PDF 预览

已按用户要求安装 [vscode-pdf](https://marketplace.visualstudio.com/items?itemName=tomoki1207.pdf)，扩展 ID `tomoki1207.pdf`，本机安装版本 `1.2.2`。在用户设置 `VS Code user settings.json` 中新增 `workbench.editorAssociations` 的 `"*.pdf": "pdf.preview"` 关联，保留其他设置；改动前备份在 `/tmp/vscode_settings_before_pdf_20261015.json`。

已在 VS Code 打开 `related_work/navgpt-2/paper_zh.pdf`，界面实际显示中文正文与 PDF 翻页、搜索、缩放控件。以后点击 PDF 默认预览；如果安装前已打开的旧标签仍显示二进制文件提示，关闭该标签后重新打开即可。

## 本次已完成

2026-11-17 新增：

| 论文 | 项目归档 | Zotero 主条目 / 英文 / 中文 |
|---|---|---|
| HSGM | [hsgm/README.md](hsgm/README.md) | `2KPNIGZR` / `LHUJ8CKM` / `ZYLMZ3YY` |
| MapGPT | [mapgpt/README.md](mapgpt/README.md) | `JENPTCUF` / `8GYMWVY5` / `KBI4FY94` |
| Qwen-RobotNav | [qwen-robotnav/README.md](qwen-robotnav/README.md) | `XM4LREHG` / `UZ9W8LW5` / `V29FSJY4` |

中文均为 hjfy 现成 preview（前 5 页），附件标题已注明；未提交解锁或新翻译。英文取自 hjfy OSS 镜像（直连 arXiv 曾超时截断）。六份 PDF 项目/Zotero 哈希一致。

2026-10-22 新增：

| 论文 | 项目归档 | Zotero 主条目 / 英文 / 中文 |
|---|---|---|
| HAM-VLN v1 | [ham-vln/README.md](ham-vln/README.md)，英文、LaTeX、现成中文 | `TCJBVRZY` / `X83WCASP` / `S5K9JQNB` |
| EmbodiedSkills v1 | [embodiedskills/README.md](embodiedskills/README.md)，英文、LaTeX、现成中文 | `GEALVVZD` / `YXUZWB4B` / `3ZAYKA7V` |

中文均只取幻觉翻译现成文件，无新翻译任务。HAM-VLN 显式 v1 查询无文件、基础编号入口有中文；查询时 arXiv 仅有 v1，首页及内容已核对，入口差异记在该目录 README。EmbodiedSkills 中英和源码均为 v1，避免与最新 v2 的新标题和方法混读。SHA-256 与来源见各目录 `archive.json`。本次给出精读优先级与阅读问题，尚未写两篇八条格式总结，未改已有条目、笔记、批注或实验。

以下为 2026-10-15 的导入记录：

| 论文 | 用户提供的原文件 | 项目副本 | Zotero 主条目 / 英文 / 中文 |
|---|---|---|---|
| NavGPT-2 | `~/文档/2407.12366v2_zh-Hans.pdf` | [navgpt-2/paper_zh.pdf](navgpt-2/paper_zh.pdf) | `UF6TCN4G` / `GE3YJ8IW` / `FXRI9WBT` |
| NavGPT-3 | `~/文档/2610.10787v2_zh-Hans.pdf` | [navgpt-3/paper_zh.pdf](navgpt-3/paper_zh.pdf) | `SWI8GY2M` / `SA8K8UKA` / `NBP3YZB2` |

已核对两份中文首页标题与 arXiv v2 编号，项目副本、Zotero 存储副本和用户原文件 SHA-256 相同；英文附件也与项目原文哈希一致。原文件保留在 `~/文档`。导入使用本机 Connector，未直接改写数据库。新主条目标记 `vln-research`、`待精读`、`训练方法对照`；未改动旧条目的分类、标签、笔记或批注。

## 2026-10-17：NavJev 双份归档

用户再次明确新增论文需同时保存到项目与 Zotero，已把此要求补入项目 `AGENTS.md`「读论文的规矩」。NavJev（`2609.34969v1`）已查重，通过本机 Connector 创建一个 preprint 主条目并加入唯一 `VLN` 集合；中英 PDF 都作为该条目的子附件导入 Zotero 存储。已有条目、附件、笔记和批注未改。

| 论文 | 项目文件 | Zotero 主条目 / 英文 / 中文 |
|---|---|---|
| NavJev | [英文](navjev/paper.pdf) · [幻觉翻译中文](navjev/paper_zh.pdf) · [源码](navjev/source/) | `84RB6F75` / `Y5G3CIQ7` / `TYUAT6HT` |

中文直接取自幻觉翻译 API 返回的已有 `zhCN`，没有创建翻译任务。已核对两种语言 PDF 的首页与来源、集合归属、主条目与附件父子关系，以及项目 / Zotero 文件 SHA-256 一致。完整书目、来源和哈希见 [navjev/README.md](navjev/README.md)。尚未八条精读。

技术备注：访问本机 Zotero 和幻觉翻译时，常规环境代理曾导致 502 / SSL 错误；本次为这些请求明确禁用代理后成功，未关闭 TLS 校验。本机 API 继续只读；新增书目和 PDF 使用 `/connector/saveItems`、`/connector/updateSession`、`/connector/saveAttachment`，未直接写数据库。

## 2026-10-17：SpaceVLN / LightZeroNav 双份归档

用户点名下载两篇，沿用项目与 Zotero 双份保存。两篇均先按题名和 arXiv ID 查重，再通过 Connector 新建唯一主条目；英文和现成中文分别作为子附件导入，统一加入已有 `VLN` 集合。项目另存中英 PDF 与 LaTeX 源码，四个 PDF 的项目 / Zotero 副本 SHA-256 均一致。

| 论文 | 项目目录 | Zotero 主条目 / 英文 / 中文 |
|---|---|---|
| SpaceVLN v1 | [spacevln/README.md](spacevln/README.md) | `RT49K6AH` / `PU5JE9L2` / `EG7N5CWZ` |
| LightZeroNav v2 | [lightzeronav/README.md](lightzeronav/README.md) | `ZRXJCYPX` / `K72TU855` / `AP5FX87P` |

**LightZeroNav 版本差异**：默认幻觉翻译 API 返回同编号 EmergeNav v1 的现成中文，首页标题、两位作者与译文生成时间均支持其为旧版；指定 `2603.16947v2` 查询没有现成 `zhCN`。因此中文附件标题使用 `Chinese PDF (hjfy, EmergeNav arXiv v1; older version)`，书目 Extra 也注明它不是 v2。没有另建 EmergeNav 主条目，没有提交新翻译。英文和源码为已核对的 LightZeroNav v2。

SpaceVLN 中英均对应仅有的 v1。详情、来源与哈希见各目录 README；本次尚未八条精读，未改旧论文的笔记或批注。
