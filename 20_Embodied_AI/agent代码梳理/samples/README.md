---
title: samples/README.md — 165 条离线样例数据说明
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, samples]
---

# `samples/README.md` — 165 条离线样例数据说明

> **便携说明**：遵循知识库便携原则，本目录**不拷贝原始 `eval_runs/` 数据文件进 Obsidian**，仅保留目录索引说明（原始数据存于本地工程目录的 `samples/eval_runs/`）。

## 包含的四批参考评测数据（共 165 条 episode）

| 子目录 | 内容 | 控制步上限 |
| :--- | :--- | :---: |
| `matrix_vla/` | 原版 LIBERO 4 套件 × 10 任务的 `vla`（VLA-only）基线 | 300 |
| `matrix_vla_pro/` | LIBERO-Pro 的 Position（`_swap`）与 Task（`_task`）扰动 × 4 套件 × 10 任务 `vla` | 300 |
| `matrix_pair_v2/` | 扰动套件上的 `direct` / `hybrid` 配对实验（Position 每套件 3 任务；Task 仅 `direct`） | 300 |
| `orchestration/` | `libero_10` Task 0 初态 0–2 上 `orchestrate / scripted / vla / direct` 四组对照 | 400 |

## 无 GPU 离线体验命令
- **一键重算整份汇总报告**：调用 [eval_report.py](../eval_report.md) 传入 `samples/eval_runs` 即可生成 165 条 episode 的完整 `report.md`。
- **回放任意单局时间线**：调用 [replay_episode.py](../replay_episode.md) 传入任意子目录，直接只读 `ledger.sqlite` 查看每步位移与耗时。
- **重算单局报告**：每条目录内保留 `ledger.sqlite` 和 `report.json`（删除 `report.json` 可用 [harness/report.py](../harness/report.md#write_report) 完整复原）。
