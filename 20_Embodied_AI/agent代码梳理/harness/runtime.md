---
title: harness/runtime.py — 五种基础模式的核心决策主循环
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-runtime]
---

# `harness/runtime.py` — 五种基础模式的核心决策主循环

> **一句话定位**：整套框架最核心的“调度大脑”——负责**防真值泄漏打包上下文、调 VLM/$\pi_{0.5}$、本地预检与拒绝回传、生成带哈希的 `ActionRequest`、回执丢失恢复、预算与停机控制**；承载 `direct`、`vla`、`hybrid`、`orchestrate`（含我们阶段三实验新增的 3 个开关）和 `scripted` 全部 5 种基础模式，同时也是 [RouteRuntime](./route_runtime.md#routeruntime) 的父类。

## 上下游关系
- **谁调用它**：
  - [runner.py#run_one](./runner.md#run_one) — 实例化 `Runtime` 并调用 `run_episode()`
  - [route_runtime.py](./route_runtime.md#routeruntime) — 继承 `Runtime`，复用 `_ask_model`、`_infer`、`_submit`、`budget_exhausted`、`new_request` 等基础设施
- **它调用谁**：
  - [contracts.py](./contracts.md)（`DecisionProposal`、`ActionRequest`、`WHITELIST`、`Spec`）
  - [validator.py#validate](./validator.md#validate)（客户端预检）
  - [executor.py](./executor.md)（通过 `Transport` 调用 `submit` / `query`，直接调用 `get_observation` / `register_candidate` / `ledger`）
  - [models.py](./models.md)（调 `model.decide`）
  - [policy.py#infer](./policy.md#infer)（调 `policy.infer`）

## `step_orchestrate()` 决策流（含阶段三三项实验开关）

```mermaid
flowchart TD
    O0["读当前快照 bundle & build_context()<br/>若开启 release_wrist 且缓存有图 -> 拼第3张图 wrist_after_release"] --> O1["_ask_model() 调 VLM"]
    O1 -->|"429/5xx退避"| O0
    O1 -->|"401/403等致命错"| STOP1["infra:model_config 停机"]
    O1 -->|拿到JSON| O2["校验 obs_seq 新鲜度"]
    O2 --> O3{"[开关C] explicit_subgoal_check?"}
    O3 -->|是| O3A["必填 active_subgoal_status<br/>落盘 subgoal_check.json(含真值审计)<br/>done必须宣布 / not_done禁宣布"]
    O3 -->|否| O4
    O3A --> O4{"tool 分发"}
    O4 -->|run_skill| S1{"[开关B] require_declare_done<br/>且换了不同物体?"}
    S1 -->|未宣布就换物体| REJ["拒绝 SUBGOAL_NOT_DECLARED"]
    S1 -->|通过| S2["循环 chunks 次调用 _run_chunk() 跑 π0.5"]
    S2 --> S3{"[开关D] release_wrist_snapshot?"}
    S3 -->|每块结束后| S4["_update_release_wrist()<br/>纯本体检测 持物松手+抬升2cm -> 缓存手腕图"]
    S4 --> S5["若 native_success 提前结束"]
    O4 -->|"declare_subgoal_done / finish"| D1["ledger.declare() 记当时真值<br/>清空 _active_skill 与 _release_wrist 缓存"]
    O4 -->|give_up| G1["返回 give_up 停机"]
```

## 精简逻辑骨架

```python
class Runtime:
    def run_episode(self):
        self.started = time.monotonic()
        while True:
            stop = self.step()               # 不断走决策段，直到返回非空 stop_reason
            if stop: break
        # 无论正常完成还是预算耗尽，最后把汇总元数据写入 ledger.session_meta
        self.executor.ledger.set_meta(stop_reason=stop, model_calls=..., wall_s=..., infra_wait_s=...)
        return stop

    def step(self):
        if self.mode == "orchestrate": return self.step_orchestrate()
        if self.mode == "scripted":    return self.step_scripted()
        # --- 以下处理 direct / vla / hybrid ---
        # 1. 查停机与预算 -> 拿快照 -> build_context()（顺手扫白名单防真值泄漏）
        # 2. vla/hybrid 先调 _infer() 向 π0.5 要候选块并向执行器登记凭据
        # 3. vla 自动构造 accept_vla；direct/hybrid 调 _ask_model() 问大模型
        # 4. parse_decision() -> validate() 预检 -> new_request() -> _submit() 提交执行器
        # 5. 根据回执更新 history、连续拒绝计数，命中 native_success / give_up / UNKNOWN 即停
```

## 核心组件与函数详解

### `scan_whitelist`
> 递归扫描任意字典/列表：只要键名像观测或真值字段（`*_pos / *_quat / *_image / robot0_*`）却不在 [WHITELIST](./contracts.md#whitelist) 里，立刻抛 `LeakError` 熔断（防真值泄漏最后一道防线）。

### `build_context`
> 把 [ObservationBundle](./contracts.md#observationbundle) 和最近 `history_segments` 段回执摘要组装成给模型的 JSON 输入，并强制调用 [scan_whitelist](#scan_whitelist)。

### `parse_decision`
> 把模型返回的 JSON 转成 [DecisionProposal](./contracts.md#decisionproposal)，识别 `_error`（`MODEL_ERROR`）、`_parse_error`（`PARSE_ERROR`）和非法工具名（`BAD_TOOL`）。

### `Transport`
> 进程内传输抽象层，封装 `submit` / `query`，带 `drop_next_receipt` 测试故障开关，专门用于验证回执丢失后 [Runtime.recover](#runtime) 查账本幂等恢复的能力。

### `Runtime`
> 核心运行时类，按职责拆成以下关键方法：

#### `_ask_model`
> 统一调 [model.decide](./models.md#openaicompatiblemodel) 并做**故障分级处理**：
> - 返回 `_fatal`（401/403/404 等）→ 设 `self.fatal`，下轮 `budget_exhausted()` 直接以 `infra:model_config` 停机；
> - 返回 `_error`（429/5xx/超时）→ 记 `model_errors += 1`、睡 `model_error_backoff_s`（60s），**不计入调用预算、不算拒绝，耗时记 `infra_wait_s` 不扣墙钟预算**；
> - 正常返回 → `model_calls += 1`，落盘 `decision.json` 并写入 `ledger.model_calls`。

#### `budget_exhausted`
> 每次决策前按固定优先级检查 6 条停机线：`infra:model_config` → `budget:control_steps` → `budget:model_calls` → `budget:wall_clock`（总耗时减 `infra_wait_s`）→ `budget:consecutive_rejections` → `infra:model_unavailable`。

#### `_infer`
> 调 [PolicyClient.infer](./policy.md#infer) 拿候选块 → 记 `ledger.policy_calls` → 调 [Executor.register_candidate](./executor.md#register_candidate) 拿防伪凭据并落盘 `candidate.npy`。

#### `_run_chunk`
> 给 `orchestrate` 和 `scripted` 用，一键完成“推理 → 算 `prefix_limit` → 封装 `accept_vla` 请求 → `_submit` 提交执行器”。

#### `new_request`
> 生成 `request_id` 与 `payload_hash` 打包成 [ActionRequest](./contracts.md#actionrequest)。

#### `recover`
> 回执在传输中丢失时，先拿同一个 `request_id` 查账本；已终结直接拿结果，账本没记录就原样重发（依靠执行器幂等去重保证绝不重复执行）。

#### `_update_release_wrist`
> **我们阶段三实验 5（组 D 方式 A）的核心补丁**：全程只用白名单 `robot0_gripper_qpos` 和 `robot0_eef_pos`（零真值、零固定坐标）：
> 1. 监测夹爪宽度从持物区间 `(0.008, 0.075)` 跳变到完全张开 `>= 0.075`；
> 2. 在松手点水平 `5 cm` 内（防止手臂撤回桌面覆盖篮内图）且抬升 `Δz > 2 cm` 时（最多跨 2 个 chunk 跟踪），立刻缓存并落盘当时手腕图 `wrist_after_release`；
> 3. 下次调 VLM 时作为第 3 张图发给模型；一旦 `declare_subgoal_done` 受理，立即清空缓存避免污染下一子目标。

### `step`
> `direct / vla / hybrid` 三种模式的单段执行主干（`orchestrate` 和 `scripted` 入口处直接转发给下面两个专用方法）。

### `step_orchestrate`
> 编排模式（L2）主循环：支持 `run_skill`（一次连跑 1–5 块 $\pi_{0.5}$）、`declare_subgoal_done`（记真值进 `declarations` 表供事后审计误验收率）、`finish`、`give_up`，以及上述 B/C/D 三个单变量对照开关。

### `step_scripted`
> 写死顺序盲切对照组：完全不调大模型、不看观测，按 `--plan` 给定的 `(子指令, 块数)` 机械轮流调 `_run_chunk` 直到成功、预算耗尽或 `plan_exhausted`。

### `run_episode`
> 外层 `while True` 驱动 `step()`，结束时把 `stop_reason`、调用数、各类等待时长写入 `ledger.session_meta`。
