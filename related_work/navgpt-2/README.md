# NavGPT-2

检索与下载：2026-10-15。本页是书目信息与初步相关性判断；尚未完成八条格式精读。

- **标题**：NavGPT-2: Unleashing Navigational Reasoning Capability for Large Vision-Language Models
- **作者**：Gengze Zhou, Yicong Hong, Zun Wang, Xin Eric Wang, Qi Wu
- **发表**：ECCV 2024；arXiv 首次提交 2024-07-17，当前 v2 更新于 2024-09-20。
- **论文**：[arXiv v2](https://arxiv.org/abs/2407.12366v2) · [在线 PDF](https://arxiv.org/pdf/2407.12366v2) · [本地 PDF](paper.pdf)
- **官方代码**：[GengzeZhou/NavGPT-2](https://github.com/GengzeZhou/NavGPT-2)
- **本地源码**：[source/](source/)；方法在 `source/paper/method.tex`，实验在 `source/paper/experiments.tex`。

## 与本项目的关系

论文用多视角图像和 instruction 形成视觉语言表示，由拓扑图导航策略预测动作，同时保留语言推理输出。它采用两阶段训练：先训练视觉对齐模块，再训练导航策略；视觉编码器和 LLM 保持冻结。主要设定为离散图上的 VLN，不能把 R2R 指标直接当作本项目 R2R-CE 的对照。依据：[论文方法与实验](https://arxiv.org/html/2407.12366v2)。

可后续查它如何区分语言推理输出与实际动作预测，以及历史如何进入策略。论文中的跨数据集 zero-shot 评估也不代表整个系统没有导航训练。

## 文件状态

英文 PDF（26 页）及 LaTeX 源码已保存；`.tex.orig` 保留脚本清洗前原文。

2026-10-15：用户手动从幻觉翻译下载 `~/文档/2407.12366v2_zh-Hans.pdf`，已复制为 [`paper_zh.pdf`](paper_zh.pdf)，原文件保留。已核对首页标题、arXiv v2 编号与 SHA-256 一致。

Zotero 主条目：`UF6TCN4G`。英文 v2 附件：`GE3YJ8IW`；中文 v2 附件：`FXRI9WBT`。附件标题分别为 `English PDF (arXiv v2)` 与 `Chinese PDF (hjfy, arXiv v2)`，均为 Zotero 管理的文件副本。标签：`vln-research`、`待精读`、`训练方法对照`。尚未完成八条格式精读。
