# NavJev

检索、下载与 Zotero 入库日期：2026-10-17。本页为书目信息及初步相关性判断，尚未按八条格式精读。

- **标题**：NavJev: Efficient Vision-Language Navigation via Action-Centric Visual Compression and Discriminative Action-Semantic Memory
- **作者**：Kai Sheng, Liuyi Wang, Jinlong Li, Haojie Dai, Chengju Liu, Qijun Chen（同济大学）。
- **发表状态**：arXiv 预印本，2026-09-28 提交，目前仅 v1；未查到会议接收声明。源码中的会议模板不能作为接收依据。
- **论文**：[arXiv v1](https://arxiv.org/abs/2609.34969v1) · [在线 PDF](https://arxiv.org/pdf/2609.34969v1) · [官方项目页](https://kai-sheng-caesar.github.io/NavJev/)。项目页代码入口当前标注 `coming soon`。
- **项目文件**：[英文 PDF](paper.pdf)（10 页）、[幻觉翻译中文 PDF](paper_zh.pdf)（11 页）、[LaTeX 源码](source/)。方法在 `source/sec/4_method.tex`，实验在 `source/sec/5_experiments.tex`；脚本剥离了 TeX 注释，原文保存在 `.tex.orig`。

## 与本项目的关系

论文将全景 RGB-D 观测转换为候选 waypoint 的文字状态，再选 waypoint 或 STOP。ACVC（论文的 Action-Centric Visual Compression）整合候选方向、距离、BLIP 图像描述和 RAM 语义标签；DASM（Discriminative Action-Semantic Memory）去掉候选间共享的语义信息，保留有助区分路线的证据及历史；Jev 接收 instruction、文字候选与记忆，返回受约束的选项标签。依据：[论文原文](https://arxiv.org/html/2609.34969v1)及本地方法源码。

可对照本项目的观察压缩、历史上下文和决策接口设计。需要区分：它使用全景 RGB-D、SmartWay 的预训练 waypoint predictor，并以 waypoint 为动作；本项目是 VLM API 逐步输出四种 discrete action。论文的 zero-shot 不表示所有模块都没有预训练。

按本地实验源码，NavJev 在 Open-Nav 框架下使用 R2R-CE `val_unseen` 的 100 条 episode，报告 NE 7.48 m、Oracle Success 35.0%、SR 27.0%、SPL 22.4%，平均每个 waypoint 决策步 0.65 秒。这些不是本项目固定诊断 episode 的结果，也不是四动作循环的每个低层步耗时；表中监督方法还含完整 `val_unseen` 的参考数字。

## 中文译文来源

2026-10-17 查询 `https://hjfy.top/api/arxivFiles/2609.34969`，响应 `status=0` 且有 `zhCN`，随后立即下载已有中文 PDF；未提交新翻译任务。已核对中文首页标题、论文编号与 PDF 元数据中的 `Producer: https://hjfy.top/`。译文入口：[幻觉翻译论文页](https://hjfy.top/arxiv/2609.34969)。中文 PDF 重排后为 11 页，英文为 10 页；看图用英文，查表格与公式用源码。

常规脚本查询因代理路径发生 SSL 连接错误，改用无代理的 HTTPS 请求成功取得已有译文。TLS 校验保持开启。

## Zotero 与文件核对

唯一主条目：`84RB6F75`，类型 `preprint`，加入现有 `VLN` 集合（`KGITY4XA`）。两个 PDF 均已导入 Zotero 存储，项目另存副本；没有建立第二个中文主条目。

| 项目文件 | Zotero 附件 key | 附件标题 | SHA-256（项目与 Zotero 相同） |
|---|---|---|---|
| `paper.pdf` | `Y5G3CIQ7` | English PDF (arXiv v1) | `24ebfc01bdca5c21a37645c75afa9411ce11b8c21d2f9ee3fa9ce7330b9ab4e0` |
| `paper_zh.pdf` | `TYUAT6HT` | Chinese PDF (hjfy, arXiv v1) | `faab8842cbdb449613d1db82ec5ea8a7ab0e4e36d1c6cf33178596d2dcd12504` |

入库前查重未发现 NavJev；通过本机 Zotero Connector 导入，之后以只读 API 核对元数据、集合归属、两个 PDF 的父子关系和文件哈希。未直接改写 Zotero 数据库。
