---
title: harness/ledger.py — SQLite 单一事实账本
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-base]
---

# `harness/ledger.py` — SQLite 单一事实账本

> **一句话定位**：整条 episode 的**唯一权威数据库（`ledger.sqlite`）**。写操作采用 `autocommit`（`isolation_level=None`）即时落盘，保证“先记账、再步进仿真”；崩溃重启后所有未终结请求一律标 `UNKNOWN`，且事后删除 `report.json` 也能从账本 100% 无损重算。

## 上下游关系
- **谁写入它**：
  - [Executor](./executor.md#executor)（唯一能写 `requests / request_events / scoring / truth_boxes` 的单写者）
  - [Runtime](./runtime.md#runtime) / [RouteRuntime](./route_runtime.md#routeruntime)（写 `model_calls / policy_calls / declarations / routes / localizations / session_meta`）
- **谁读取它**：
  - [report.py](./report.md#build_report) — 从账本重算单局 `report.json` / `report.md`
  - [aggregate.py](./aggregate.md#_orchestrate_mode) — 读 `session_meta['spec']` 自动区分四类编排子配置
  - [replay_episode.py](../replay_episode.md#replay) — 离线按时间线回放整局
  - [route_report.py](../route_report.md#load) — 读 `routes` 与 `scoring` 做路由归因和判断审计

## 数据库 10 张表全景图

| 表名 | 粒度 | 存什么 | 真值隔离属性 |
| :--- | :--- | :--- | :--- |
| `session_meta` | 每键 1 行 | `run_id`、`episode_id`、`executor_generation`、`spec`、`budgets`、`env`、`stop_reason`、各类耗时 | 公开元数据 |
| `requests` | 每条逻辑请求 1 行 | `request_id`、`payload_hash`、`status`（`ACCEPTED→RUNNING→COMPLETED/CANCELLED/REJECTED/UNKNOWN`）、`steps_executed`、前后末端位姿、`native_success`、`rejection_json` | `native_success` 仅离线读 |
| `request_events` | 只追加事件流 | 每次状态变迁与异常事件（`ACCEPTED`、`RUNNING`、`DUPLICATE_RETURNED`、`CONTENT_CONFLICT`、`CLIPPED_ROWS`、`UNKNOWN`） | 审计日志 |
| `model_calls` | 每次 VLM 调用 1 行 | `elapsed_s`、`input/output/cached_input_tokens`、`status`（`ok / error / parse_error`）、`raw_path` | 成本计费依据 |
| `policy_calls` | 每次 $\pi_{0.5}$ 推理 1 行 | `obs_seq`、`elapsed_s`、`horizon` | 策略成本依据 |
| `scoring` | 每次快照 1 行 | `control_step` + 环境所有 BDDL 目标谓词的真假列表 `progress_json` | **仅评分用，严禁回流模型** |
| `declarations` | 每次宣布 1 行 | 模型调 `declare_subgoal_done`/`finish` 时的 `subgoal` + 当刻真实谓词 `truth_json` + 截图路径 | **误验收率审计依据** |
| `routes` | `route` 模式每次尝试 1 行 | 子目标、执行器（`vla/code/stage_vla/gpt`）、路由器、理由、结果、起止步数与调用数 | 路由归因依据 |
| `localizations` | `route` 每次定位 1 行 | 选中候选编号、3D 估计坐标、手腕细化结果、相机标定 | 定位审计依据 |
| `truth_boxes` | `route` 定位快照 1 行 | 仿真器里所有物体的真实 3D 包围盒 | **仅离线算定位误差用** |

## 核心类与关键方法

### `Ledger`
> 轻量 SQLite 封装类，关键生命周期方法：

- **`accept(req, steps_requested, eef_before)`**：**先落盘 `status='ACCEPTED'`，之后才允许步进仿真**（WAL/先写账本思想）。
- **`running(request_id)` → `progress(request_id, steps_executed)`**：每确认执行 1 个物理控制步就更新一次 `steps_executed`，万一中途崩溃，账本里就是**已确认步数的精确下界**。
- **`complete(...)` / `reject(...)`**：写入终态（`COMPLETED` / `CANCELLED` / `REJECTED`）并往 `request_events` 追加事件。
- **`mark_unknown_unfinished()`**：执行器重启时由 [Executor.__init__](./executor.md#executor) 调用，扫描所有停在 `ACCEPTED` 或 `RUNNING` 的悬空请求，一律标为 `UNKNOWN`，**绝不猜测或补步数**。
- **`score(...)` / `declare(...)` / `truth_boxes(...)`**：单向写入真值审计表，与模型上下文物理隔离。
