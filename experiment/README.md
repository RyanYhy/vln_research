# Related work 复现实验

从 2026-10-25 起，本目录按论文/方法存放其他 related work 的 GitHub 实现、代码阅读笔记、复现配置和实验结果。每个方法一个目录。

| 方法 | 工作区 | 当前进度 |
|---|---|---|
| NavGPT-3 | [navgpt3/](navgpt3/README.md) | 已下载官方实现（`f712329`），已归档读表指南；尚未安装环境或运行实验 |
| Three-Step Nav | [three-step-nav/](three-step-nav/README.md) | 已下载（`9fde5e1`）；已有 [代码解读](three-step-nav/doc/代码解读.md)；尚未安装环境或运行实验 |

方法目录约定：

```text
experiment/<方法>/
  README.md       # 来源、commit、当前进度与操作入口
  repo/           # 官方 GitHub 仓库，保留独立 .git
  笔记或配置文件   # 按实际需要添加
```

后续运行时，权重、输出和日志也归到该方法目录，或使用仓库默认路径并在 README 说明。已有场景数据按路径引用，避免重复下载；修改过的代码与官方版本差异应保留在对应仓库中。

论文材料仍在 [related_work/](../related_work/README.md)：PDF、LaTeX `source/`、精读 `summary.md`。GitHub 实现使用 `repo/` 命名，便于区分论文源码。

原先散放的文件已归位：

| 原文件 | 当前位置 |
|---|---|
| `论文实验读表指南_NavGPT3.md` | [navgpt3/论文实验读表指南_NavGPT3.md](navgpt3/论文实验读表指南_NavGPT3.md) |
| `evaluation.md` | [自建基线评测规范](../复现/zeroshot_vlm_vln/evaluation.md) |
| `results.md` | [自建基线结果登记](../复现/zeroshot_vlm_vln/results.md) |
| `方法效果分类_零样本与训练_API与开源.md` | [跨论文方法效果分类](../related_work/方法效果分类_零样本与训练_API与开源.md) |
