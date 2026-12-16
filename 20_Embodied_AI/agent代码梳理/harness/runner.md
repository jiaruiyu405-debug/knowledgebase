---
title: harness/runner.py — 单局公共装配工厂
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-entry]
---

# `harness/runner.py` — 单局公共装配工厂

> **一句话定位**：[run_episode.py](../run_episode.md) 和 [run_matrix.py](../run_matrix.md) 共同调用的“装配流水线”，负责把仿真环境、单写执行器、VLM 大模型、$\pi_{0.5}$ 策略和对应运行时组装起来跑完一局，并确保**哪怕中途崩溃也不丢账本报告**。

## 上下游关系
- **谁调用它**：[run_episode.py#main](../run_episode.md#main)、[run_matrix.py#main](../run_matrix.md#main)
- **它调用谁**：
  - [Spec](./contracts.md#spec) · [LiberoEnv](./envs.md#liberoenv) · [Executor](./executor.md#executor)
  - [make_model](./models.md#make_model) · [PolicyClient](./policy.md#policyclient)
  - [Runtime](./runtime.md#runtime) / [RouteRuntime](./route_runtime.md#routeruntime)
  - [write_report](./report.md#write_report)

## 装配流程图

```mermaid
flowchart LR
    A["run_one(mode, ...)"] --> B["LiberoEnv 建仿真"]
    B --> C["Executor(env, ledger.sqlite, spec)"]
    C --> D{"按 mode 按需建客户端"}
    D -->|"direct/hybrid/orchestrate/route"| M["make_model (VLM)"]
    D -->|"vla/hybrid/orchestrate/scripted/route(含vla)"| P["PolicyClient (π0.5)"]
    M --> R{"mode == route ?"}
    P --> R
    R -->|是| RR["RouteRuntime.run_episode()"]
    R -->|否| RT["Runtime.run_episode()"]
    RR --> W["write_report(ledger.sqlite)"]
    RT --> W
    W --> G["可选: 拼 rollout.gif & 关闭资源"]
```

## 精简逻辑骨架

```python
def run_one(mode, suite, task, seed, init, spec, out, model_kind, policy_host, policy_port, gif, quiet, plan, route):
    # 1. 初始化环境与单写执行器（执行器构造时即创建 ledger.sqlite 并拍第一帧快照）
    env = LiberoEnv(suite, task, seed, init, size=spec.image_size)
    executor = Executor(env, out / "ledger.sqlite", spec)

    # 2. 按模式按需装配大模型与 π0.5 策略客户端（例如 scripted 两个都不多建，只建 policy）
    model = make_model(model_kind) if mode in ("direct", "hybrid", "orchestrate", "route") else None
    policy = PolicyClient(policy_host, policy_port, image_size=224) if needs_policy(mode, route) else None

    # 3. 路由模式进 RouteRuntime，其余 5 种模式进 Runtime
    rt = RouteRuntime(executor, model, spec, out, policy, route) if mode == "route" \
         else Runtime(executor, model, spec, out, policy, mode=mode, plan=plan)

    # 4. 跑完整局：捕获任何未处理异常，先写 crash:<异常名> 到账本并立刻重算报告，再向外抛出
    try:
        stop = rt.run_episode()
    except Exception as e:
        executor.ledger.set_meta(stop_reason=f"crash:{type(e).__name__}", ...)
        write_report(out / "ledger.sqlite", out)
        raise
    finally:
        if policy: policy.close()

    # 5. 从 ledger.sqlite 重算 report.json / report.md（可选把各段 agentview_image 拼成 rollout.gif）
    report = write_report(out / "ledger.sqlite", out)
    if gif: save_rollout_gif(out)
    executor.close()
    return report
```

## 核心函数详解

### `parse_plan`
> 将 `scripted` 模式的字符串 `"指令1::20||指令2::20"` 拆成 `[("指令1", 20), ("指令2", 20)]`，供 [Runtime.step_scripted](./runtime.md#step_scripted) 按固定块数切换子指令。

### `add_route_args`
> 统一往 `argparse` 注册 `route` 模式专属参数（`--router`、`--executors`、`--vla-max-chunks`、卡死检测阈值 `--stall-window`/`--stall-min-path`、`--gpt-max-calls`、`--no-wrist-refine`），避免单局与批量入口参数漂移。

### `route_config`
> 将解析好的命令行参数打包成 [RouteConfig](./route_runtime.md#routeconfig)。

### `run_one`
> 单局完整生命周期管理：建环境 → 建执行器 → 装配客户端 → 调 [Runtime.run_episode](./runtime.md#run_episode) 或 [RouteRuntime.run_episode](./route_runtime.md#run_episode) → 调 [write_report](./report.md#write_report) 产出权威报告 → 关闭 WebSocket 与 MuJoCo 渲染器。
