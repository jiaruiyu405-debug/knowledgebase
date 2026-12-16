---
title: README.md — harness 项目导览与常用命令
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, readme]
---

# `README.md` — 项目导览与常用命令

> 对应源码根目录 `README.md` 的精简导读版；全局依赖图与阅读路线见 [00_总览与阅读路线.md](./00_总览与阅读路线.md)。

## 一、核心设计思想
- **职责分离**：大模型只输出结构化建议（[DecisionProposal](./harness/contracts.md#decisionproposal)），不碰仿真、不写账本、不判成功；所有动作必须经 [validate](./harness/validator.md#validate) 和 [Executor](./harness/executor.md#executor) 校验与记账。
- **单一事实源**：所有单局报告（[report.py](./harness/report.md)）和跨批汇总（[aggregate.py](./harness/aggregate.md)）都能从 `ledger.sqlite` 完全重算，账本之外不存第二份事实。
- **真值严格隔离**：物体位姿与目标谓词真值只写进 `ledger.sqlite` 的 `scoring`、`declarations`、`truth_boxes` 表，绝不流入模型上下文（由 [scan_whitelist](./harness/runtime.md#scan_whitelist) 防护）。

## 二、常见命令速查

| 目的 | 入口文件 | 说明 |
| :--- | :--- | :--- |
| 跑单局调试 | [run_episode.md](./run_episode.md) | 支持 `--mode direct/vla/hybrid/orchestrate/scripted/route` |
| 批量跑实验矩阵 | [run_matrix.md](./run_matrix.md) | 自动冻结 `declaration.json`，支持断点续跑与配置防串 |
| 汇总多批实验报告 | [eval_report.md](./eval_report.md) | 递归找 `declaration.json`，按编排子配置自动拆分汇总 |
| 路由实验专项报告 | [route_report.md](./route_report.md) | 精确 McNemar 检验 + 执行器归因 + 判断真值审计 |
| 零显卡回放单局 | [replay_episode.md](./replay_episode.md) | 只读 `ledger.sqlite`，按时间线打印每次调用与位移 |
| 记录策略权重指纹 | [policy_manifest.md](./policy_manifest.md) | 锁定 checkpoint、norm_stats、openpi commit、预处理版本 |
| 检查策略服务一致性 | [probe_frozen.md](./probe_frozen.md) | 冻结一帧，对比正常预处理与故意故障预处理的输出差异 |
| 离线测定位误差 | [probe_localize.md](./probe_localize.md) | 只跑规划与定位，对照仿真包围盒真值算水平/高度误差 |
| 跑全部回归单测 | [tests/README.md](./tests/README.md) | 无需 GPU/模型额度，验证 48 条安全、预算与路由底线 |

## 三、每条 episode 输出目录结构
- `ledger.sqlite`：唯一事实账本（见 [harness/ledger.md](./harness/ledger.md)）
- `segments/000/` …：每个决策段的观测图、`context.json`、`model_raw.json`、`decision.json`、`validation.json`、`request.json`、`receipt.json`（及编排扩展的 `subgoal_check.json`、`release_events.json`、`wrist_after_release.png`）
- `report.json` / `report.md`：由 [write_report](./harness/report.md#write_report) 从账本重算出的单局报告
