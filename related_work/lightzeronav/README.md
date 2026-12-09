# LightZeroNav

检索、下载与 Zotero 入库日期：2026-10-17。本页为书目与归档记录，尚未八条精读。

**版本提醒：英文和源码为 LightZeroNav v2；现成中文为旧版 EmergeNav v1，不能用于核对 v2 的方法名、作者列表、表格或结果。**

- **v2 标题**：LightZeroNav: Zero-Shot Vision Language Navigation in Continuous Environments Based on Lightweight VLMs
- **v2 作者**：Kun Luo, Xiangyu Dong, Xiaoguang Ma, Haoran Zhao, Yaoming Zhou。
- **版本与日期**：arXiv `2603.16947v2`，2026-05-16 修订；同编号首次提交于 2026-03-16。按预印本记录，未据模板推断正式接收。
- **原文入口**：[LightZeroNav v2](https://arxiv.org/abs/2603.16947v2) · [旧版 EmergeNav v1](https://arxiv.org/abs/2603.16947v1)。
- **本地文件**：[英文 LightZeroNav v2](paper.pdf)（8 页）· [中文 EmergeNav v1](paper_zh.pdf)（13 页）· [LaTeX 源码 v2](source/)（主文件 `source/TMM6.tex`，清洗前原文为 `.tex.orig`）。

## 名称与中文版本核对

此前索引写作 EmergeNav，实际对应这个 arXiv 编号的 v1：*EmergeNav: Structured Embodied Inference for Zero-Shot Vision-and-Language Navigation in Continuous Environments*，作者为 Kun Luo、Xiaoguang Ma。v2 标题改为 LightZeroNav，作者、方法表述与表格都有版本差异。本次依 v2 下载英文和源码，索引统一到 `lightzeronav/`，Zotero 仅建一个主条目。

2026-10-17 查询 `https://hjfy.top/api/arxivFiles/2603.16947` 得到已有 `zhCN`，立即下载后检查首页，确认题名为 EmergeNav、作者为 Kun Luo / Xiaoguang Ma；PDF 元数据中译文生成于 2026-04-10，早于 v2 提交。另查 `/api/arxivFiles/2603.16947v2`，响应 `status=0` 但没有 `zhCN`，所以本次未取得 LightZeroNav v2 中文，也未提交新翻译任务。译文入口：[幻觉翻译](https://hjfy.top/arxiv/2603.16947)。

`paper_zh.pdf` 保留这份已有旧译文，书目说明与 Zotero 附件标题均明确标注 v1；精读当前版本用英文 v2 与 `source/TMM6.tex`。

## 初步相关性

LightZeroNav v2 针对轻量 VLM 的输入冗余、进度估计与执行/阶段切换混杂问题，采用 RGB 观测，将局部动作执行与全景阶段验证分开，不使用 waypoint predictor 或图搜索。它与本项目的阶段进度、视觉历史和职责划分有关；本次仅归档，未据此调整 prompt 或运行论文系统。依据：[v2 摘要与原文](https://arxiv.org/abs/2603.16947v2)及本地 v2 源码。

## Zotero 与文件核对

唯一主条目 `ZRXJCYPX`，类型 `preprint`，按 LightZeroNav v2 著录；加入 `VLN` 集合 `KGITY4XA`。书目 Extra 和中文附件标题已注明旧版来源，中英 PDF 均导入 Zotero 存储。

| 项目文件 | Zotero 附件 key | 附件标题 | SHA-256（两处一致） |
|---|---|---|---|
| `paper.pdf` | `K72TU855` | English PDF (LightZeroNav, arXiv v2) | `3a3af1b9f7c9b103fb180c696fa8063e8807ad02cd018f51a08a24f7ecbae695` |
| `paper_zh.pdf` | `AP5FX87P` | Chinese PDF (hjfy, EmergeNav arXiv v1; older version) | `11d6fe5f3df98faf0ea2596dbcfc4e0d2f6ca2bf85cc28525e2c14b370c045e6` |

入库前按 LightZeroNav、EmergeNav 和 arXiv 编号查重；通过 Connector 导入，用只读 API 核对集合、附件父子关系及哈希，未直接改写数据库。
