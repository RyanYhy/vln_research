# DataSet

> 每个数据集下完立刻补一段。**Agent 靠这份判断能不能直接用，别让它自己猜目录结构。**
> 场景网格很大，**不要复制进 `vln_research/DataSet/`**。本目录的 `DataSet/` 刻意留空并已 gitignore。

## 总览

| 数据集 | 用途 | 状态 | 位置 |
|---|---|---|---|
| R2R-CE（R2RVLN-v1） | 指令 + episode | 已就绪 | `../vln/data/datasets/r2r/` |
| Matterport3D（Habitat glb） | 场景网格 | `val_unseen` 所需 11 场景齐；非完整 90 场景 | `../vln/data/scene_datasets/mp3d/` |

`../lq_nav/data/` 有一份同类数据（更早的原型目录）。跑当前实验请用 **`vln/data`**：`vln/config/vln_r2r.yaml` 里的路径是相对于 `../vln/` 的。

```yaml
habitat.dataset.split: val_unseen
habitat.dataset.scenes_dir: data/scene_datasets/
habitat.dataset.data_path: data/datasets/r2r/{split}/{split}.json.gz
```

## R2R-CE 指令

**目录结构**：

```
../vln/data/datasets/r2r/
  train/train.json.gz
  val_seen/val_seen.json.gz
  val_unseen/val_unseen.json.gz
  test/test.json.gz
```

每条 episode 含 `episode_id`、`scene_id`、`start_position`、`goals[0].position`、`instruction.instruction_text`、测地线（`info.geodesic_distance`）等。评测脚本里的 `--episode_ids` 是 **1-based 列表下标**（见 `scripts/check_data.py` 打印的 `Episode N`），不是 JSON 里的 `episode_id` 字段。选 id 前先对一下。

**处理过程**：使用官方 VLN-CE / Habitat 格式；本仓库没有再做去重或改写 instruction。

**⚠️ 坑**：

- `check_data.py` 默认只打印前几条；改 `--split` / `--scene` 看全量。
- 压缩包也在同级：`R2R_VLNCE_v1-3.zip`、`MatterPort3D.zip`。不要对着 zip 跑评测。
- 旧实验目录 `results/val_unseen/streamvln` 已改名为 `legacy_streamvln`，与数据集无关。

```bash
cd ../vln
python scripts/check_data.py --split val_unseen
python scripts/check_data.py --split val_unseen --scene zsNo4HB9uLZ
```

## Matterport3D 场景

**2026-10-17 实际检查**：当前目录有 11 个 `*/*.glb`，恰好覆盖 R2R-CE `val_unseen` 所需的全部 11 个场景。`train` 所需 61 场景、`val_seen` 所需 53 场景、`test` 所需 18 场景均未在此目录找到。四个 split 的任务 JSON 都存在，不代表四个 split 的场景都已下载。

Habitat 用的 `*.glb` + `*.house` + `*_semantic.ply`。说明见：

`../vln/data/scene_datasets/mp3d/README.txt`

下载脚本（一般不必再跑）：`download_mp.py`。

## split

| split | episodes | scenes | 本项目怎么用 |
|---|---|---|---|
| train | 10819 | 61 | 零样本设定下不训练；不要拿来调 prompt 当测试 |
| val_seen | 778 | 53 | 副测（场景在 train 里见过） |
| val_unseen | 1839 | 11 | **主测** |
| test | 3408 | 18 | 未使用 |

**按场景分，不按样本分。** 希望泛化到没见过的楼；`val_unseen` 就是这个维度。

诊断用的 episode 编号见 [复现/zeroshot_vlm_vln/evaluation.md](复现/zeroshot_vlm_vln/evaluation.md)，不要每次换一批。

## 下数据

数据已经在盘上。若某台机器缺场景，用 MP3D / VLN-CE 官方流程填到 `vln/data/`，不要拷进 `vln_research/DataSet/`。
