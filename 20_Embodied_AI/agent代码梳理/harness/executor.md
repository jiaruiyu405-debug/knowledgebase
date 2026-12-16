---
title: harness/executor.py — 单写执行器（去重、候选核对、先落盘再执行）
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-base]
---

# `harness/executor.py` — 单写执行器

> **一句话定位**：整套 harness 最核心的安全网关——**一条 episode 只有它能步进仿真环境、只有它能推进 `obs_seq` 和写请求账本**。哪怕客户端重发、乱序、篡改、崩溃或拿旧候选混充，都在这里被铁壁拦下。

## 上下游关系
- **谁调用它**：
  - [runner.py#run_one](./runner.md#run_one) — 实例化并最终 `close()`
  - [Runtime](./runtime.md#runtime) / [RouteRuntime](./route_runtime.md#routeruntime) — 调 `get_observation`、`register_candidate`、`submit`、`query`
- **它调用谁**：
  - [Spec / ExecutionReceipt / ObservationBundle / payload_hash / policy_hash](./contracts.md)
  - [Ledger](./ledger.md#ledger) — 先落盘再步进
  - [validate](./validator.md#validate) — 入库前独立复检四道校验
  - [LiberoEnv / FakeEnv](./envs.md#liberoenv) — 唯一底层步进调用点

## `submit()` 完整状态机与拦截漏斗

```mermaid
flowchart TD
    S["submit(ActionRequest, DecisionProposal)"] --> P1{"执行器已 halted?<br/>(native_success/give_up/UNKNOWN)"}
    P1 -->|是| R1["拒绝 EPISODE_HALTED"]
    P1 -->|否| P2{"request_id 已在账本?"}
    P2 -->|"同ID同hash"| D1["幂等返回旧回执<br/>(DUPLICATE_RETURNED)"]
    P2 -->|"同ID不同hash"| R2["拒绝 CONTENT_CONFLICT"]
    P2 -->|否| P3["核对 session(episode_id + generation)<br/>重算 payload_hash"]
    P3 --> P4["调用 validate() 四道校验"]
    P4 --> P5{"tool == accept_vla?"}
    P5 -->|是| P6["_check_candidate()<br/>核对登记表/快照/策略/剩余步数"]
    P5 -->|否| EX
    P6 -->|通过| EX["ledger.accept() 先落盘 ACCEPTED"]
    EX --> RN["ledger.running() -> 逐控制步 step() + ledger.progress()"]
    RN --> SN["_new_snapshot() 推进 obs_seq<br/>ledger.complete() + _score() 记真值"]
    SN --> RET["返回 ExecutionReceipt<br/>(若 native_success 则置 halted=True)"]
```

## 精简逻辑骨架

```python
class Executor:
    def __init__(self, env, ledger_path, spec, ...):
        self.ledger = Ledger(ledger_path)
        # 重启恢复机制：把上次崩溃前悬空的 ACCEPTED/RUNNING 请求全标 UNKNOWN，代际 +1，若有 UNKNOWN 直接停机
        unknown = self.ledger.mark_unknown_unfinished()
        self.generation = self.ledger.meta("executor_generation", 0) + 1
        self.halted = bool(unknown)
        self.candidates = {}    # 内存候选登记表：重启即清空，旧候选自动作废
        self._new_snapshot()    # 拍第 1 帧快照 (obs_seq = 1)
        self._score()           # 把初始目标谓词真值写入 scoring 表

    def register_candidate(self, rows):
        # π0.5 每推理一次，执行器给这块候选发一张防伪凭据 (candidate_id, obs_seq, generation, policy_hash)
        self.candidates[cid] = {..., "rows_hash": payload_hash(rows)}
        return binding

    def submit(self, req, proposal, on_step=None, cancel_event=None):
        with self.lock:
            kind, receipt = self._precheck(req, proposal)
            if kind != "ok": return receipt       # duplicate 返回旧回执，reject 落盘拒绝
            if proposal.tool == "give_up":
                mark_completed_and_halt("give_up"); return receipt
            if proposal.tool == "accept_vla":
                # 原样回放 π0.5 候选的前 horizon_steps 行
                return self._run_steps(req, horizon, lambda i: rows[i], on_step, cancel_event)
            # move_eef：每步闭环计算位置/旋转误差，经 pos_scale_m / rot_scale_rad 归一化成 7 维 OSC_POSE 命令
            return self._run_steps(req, horizon, eef_command, on_step, cancel_event)
```

## 核心类与方法详解

### `Executor`
> 线程安全（内部 `self.lock` 串行化）的单写执行器。

### `get_observation`
> 把当前快照打包成只含 5 项白名单本体的 [ObservationBundle](./contracts.md#observationbundle) 和 `last_receipt.summary()`。同一物理状态重复读取，`obs_seq` 不变。

### `register_candidate`
> 与 `_check_candidate` 配对，防止 **VLA 候选错配/过期/偷换**（由 `tests/test_candidates.py` 6 条单测守护）：
> 1. 没登记过 → `UNKNOWN_CANDIDATE`
> 2. 凭据或动作行被改动 → `CANDIDATE_MISMATCH`
> 3. 画面已推进或执行器已重启（如纠偏后再企图续用旧候选尾部）→ `STALE_CANDIDATE`
> 4. 中途换了策略服务 → `POLICY_MISMATCH`
> 5. 请求步数超过剩余总预算 → `BAD_HORIZON`

### `_precheck`
> 受理前全部检查（幂等去重 → 防冲突 → 会话代际 → 重算摘要 → [validate](./validator.md#validate) → 候选核对）。也被对外暴露的 `check()` 复用（供 ROS2 Action 网关在接收 goal 前预检）。

### `submit`
> 唯一能推进环境的入口。支持三种工具：`give_up`（0 步停机）、`accept_vla`（直接按行执行策略候选）、`move_eef`（实时闭环比例控制转成 7 维 `OSC_POSE` 命令）。

### `_run_steps`
> **先落盘再执行**的核心循环：
> 1. 调 [Ledger.accept](./ledger.md#ledger) 落盘 `ACCEPTED`（测试故障注入点 `fault_crash_after_accept` 就在这里触发 `ExecutorCrash`）；
> 2. 逐控制步执行 `env.step(np.clip(raw, -1, 1))`（越界分量裁剪并记录 `CLIPPED_ROWS` 事件），每步写 `ledger.progress()`；支持 `cancel_event` 中途取消（终态记 `CANCELLED`）；一旦 `env.check_success()` 命中立即提前结束；
> 3. 拍新快照（`obs_seq += 1`）→ 写终态 → 调 `_score()` 记录新快照下的真值进度 → 若成功则置 `self.halted = True`。
