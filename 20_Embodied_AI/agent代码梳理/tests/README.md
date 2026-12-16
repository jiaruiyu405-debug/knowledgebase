---
title: tests/ — 6 套无 GPU 单元测试与系统底线总表
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, tests]
---

# `tests/` — 6 套无 GPU 单元测试与系统底线总表

> **一句话定位**：全库共 6 个测试文件、**48 条单元测试**，全部跑在 [FakeEnv](../harness/envs.md#fakeenv) / 假桌面环境与 [ScriptedModel](../harness/models.md#scriptedmodel) 上，**不需要 MuJoCo、GPU 或大模型额度**。看懂这 6 组测试在测什么，就等于看懂整套 `harness` 最核心的工程红线。
>
> 运行命令：`python -m unittest discover -s tests -v`

---

## 一、6 个测试文件与守护模块一览

| 测试文件 | 用例数 | 核心守护对象 | 对应主模块 |
| :--- | :---: | :--- | :--- |
| `test_regression.py` | 10 | 幂等去重、防冲突、观测过期、回执丢失恢复、崩溃 `UNKNOWN`、四道校验、防真值泄漏、账本重算 | [executor.md](../harness/executor.md) · [validator.md](../harness/validator.md) · [runtime.md](../harness/runtime.md) · [report.md](../harness/report.md) |
| `test_extensions.py` | 8 | 中途取消、接口失败退避不算拒绝、编排/写死顺序/失败归因、**阶段三新增 B/C/D 三开关** | [runtime.md](../harness/runtime.md) · [report.md](../harness/report.md) · [aggregate.md](../harness/aggregate.md) |
| `test_candidates.py` | 6 | $\pi_{0.5}$ 候选登记与核对（防旧帧、防越界、防纠偏后接旧尾、防换策略、防未登记） | [executor.md](../harness/executor.md#register_candidate) · [validator.md](../harness/validator.md#validate) |
| `test_infra.py` | 7 | 401/403 配置错立即停机 vs 429 限流退避、VLA-only 预算边界、策略调用上限、Codex 目录隔离 | [models.md](../harness/models.md) · [runtime.md](../harness/runtime.md#_ask_model) |
| `test_batches.py` | 7 | 换模型拒绝续跑、跨批重复 case 拦截、混模型报错、同 case 配对筛选、**编排 4 种子配置拆分** | [run_matrix.md](../run_matrix.md) · [aggregate.md](../harness/aggregate.md#_orchestrate_mode) |
| `test_route.py` | 10 | 规则升级阶梯、定位失败/撞邻居不动手、代码越界拒绝、`UNKNOWN` 停机、LLM/Agent 越界拦截与预算约束 | [route_runtime.md](../harness/route_runtime.md) · [perception.md](../harness/perception.md) · [code_skills.md](../harness/code_skills.md) |

---

## 二、逐套件关键底线速览

### 1. `test_regression.py`（10 条核心底座回归）
- `01–02` **幂等与防冲突**：同 `request_id` 同内容返回旧回执不重跑；同 ID 不同内容报 `CONTENT_CONFLICT`（[Executor._precheck](../harness/executor.md#_precheck)）。
- `03` **观测过期**：环境推进后拿旧 `obs_seq` 发请求被拒 `OBSERVATION_EXPIRED`（[validate](../harness/validator.md#validate)）。
- `04` **回执丢失恢复**：通过 [Transport](../harness/runtime.md#transport) 吞掉一次回执，验证 [Runtime.recover](../harness/runtime.md#runtime) 查账本拿到真实结果而不重复执行。
- `05` **崩溃 `UNKNOWN`**：触发 `ExecutorCrash` 后重启执行器，验证未终结请求标 `UNKNOWN` 且执行器停机（[Ledger.mark_unknown_unfinished](../harness/ledger.md#ledger)）。
- `06–08` **硬校验与会话隔离**：超 5 cm 报 `LIMIT`、含 `NaN` 报 `NON_FINITE`、错 `episode_id`/旧代际报 `BAD_SESSION`。
- `09–10` **零泄漏与无损重算**：非白名单键进入上下文触发 `LeakError`（[scan_whitelist](../harness/runtime.md#scan_whitelist)）；删掉 `report.json` 可从账本无损重算（[write_report](../harness/report.md#write_report)）。

### 2. `test_extensions.py`（8 条编排与阶段三扩展用例）
- `11–15`：验证 `cancel_event` 中途取消记 `CANCELLED`、接口失败不计拒绝、基础 `orchestrate` 宣布审计、`scripted` 盲切、以及 [aggregate.classify](../harness/aggregate.md#classify) 失败主因分类。
- `16`（组 B）：开 `--require-declare-done` 后，未宣布就切换不同物体被拒 `SUBGOAL_NOT_DECLARED`，重试同一物体允许直接续跑（[step_orchestrate](../harness/runtime.md#step_orchestrate)）。
- `17`（组 C）：开 `--explicit-subgoal-check` 后，必填 `active_subgoal_status`，判 `done` 不宣布被拒 `MUST_DECLARE_WHEN_DONE`，判 `not_done` 强行宣布被拒 `INCONSISTENT_SUBGOAL_STATUS`，同时落盘 `subgoal_check.json`。
- `18`（组 D 方式 A）：开 `--release-wrist-snapshot` 后，模拟夹爪从持物宽度张开并抬升 `> 2 cm`，验证缓存并回传第 3 张图 `wrist_after_release`，且 `declare_subgoal_done` 受理后立即清空缓存（[_update_release_wrist](../harness/runtime.md#runtime)）。

### 3. `test_candidates.py`（6 条 VLA 候选核对）
- 验证 [Executor._check_candidate](../harness/executor.md#register_candidate) 的全部防线：新鲜候选放行；旧帧候选拒 `STALE_CANDIDATE`；超剩余步数拒 `BAD_HORIZON`；人工纠偏 `move_eef` 后企图续用旧候选尾部被拒；中途换策略拒 `POLICY_MISMATCH`；伪造未登记候选拒 `UNKNOWN_CANDIDATE`。

### 4. `test_infra.py`（7 条接口容错与预算口径）
- 区分 HTTP `400/401/403/404` 配置错（直接 `infra:model_config` 停机，不空等）与 `429/5xx` 限流（退避等待，不计调用预算与墙钟预算）；确认 `vla` 模式默认只受 `max_control_steps` 约束，且 `CodexCLIModel` 每进程目录互不覆盖。

### 5. `test_batches.py`（7 条批次与聚合红线）
- 覆盖 [run_matrix.py](../run_matrix.md) 换模型拒绝续跑、[aggregate.py](../harness/aggregate.md) 跨批重跑拦截、重复目录去重、同批混模型报错、配对子集只保留模式齐全 case；
- 含我们新增的 **`test_orchestrate_subconfigs_are_split_by_ledger_spec`**：验证 4 类编排配置（原版 / 强制宣布 / 显式验收 / 松手抓拍）按 `ledger.sqlite` 自动拆分，不会误报重复也不会混算。

### 6. `test_route.py`（10 条路由安全边界）
- 在轻量 `TableEnv` 上验证 [RouteRuntime](../harness/route_runtime.md#routeruntime) 全部关键规则：$\pi_{0.5}$ 原地卡死自动切 `code` 接管；定位失败或 [plan_grasp](../harness/perception.md#plan_grasp) 发现手掌会撞邻居时不动手臂；代码技能越出工作区照样被 `validator` 拒绝；出现 `UNKNOWN` 立刻停机不换执行器；`llm`/`agent` 选了禁用执行器或越界预算一律拒绝重问；换路由配置不许续跑。
