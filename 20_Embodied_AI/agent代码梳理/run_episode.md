---
title: run_episode.py — 单局运行 CLI 入口
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-entry]
---

# `run_episode.py` — 单局运行 CLI 入口

> **一句话定位**：薄薄一层命令行外壳，把终端参数组装成边界配置 [Spec](./harness/contracts.md#spec)（以及可选的 [RouteConfig](./harness/route_runtime.md#routeconfig)），再原样交给 [run_one](./harness/runner.md#run_one) 跑完一条 episode。

## 上下游关系
- **谁调用它**：用户命令行直接执行 `python run_episode.py ...`
- **它调用谁**：
  - [Spec](./harness/contracts.md#spec) — 打包所有控制步、调用数、墙钟及编排开关
  - [parse_plan](./harness/runner.md#parse_plan) — 把 `--plan "指令1::20||指令2::20"` 解析成列表（仅 `scripted` 模式用）
  - [add_route_args](./harness/runner.md#add_route_args) / [route_config](./harness/runner.md#route_config) — 复用 `route` 模式参数定义
  - [run_one](./harness/runner.md#run_one) — 真正的单局装配与执行函数

## 精简逻辑骨架

```python
def main():
    # 1. 解析命令行参数：模式、模型后端、策略端口、套件/任务/seed/初态、预算上限、GIF 开关
    args = parse_cli_args()   # 内部调用 add_route_args(ap) 挂载路由专属参数

    # 2. 把预算与三个编排实验开关打包进不可乱改的 Spec
    #    注意：开了 explicit_subgoal_check 会自动联动打开 require_declare_done
    spec = Spec(
        max_control_steps=args.max_control_steps,
        max_model_calls=args.max_calls,
        max_wall_s=args.max_wall_s,
        max_policy_calls=args.max_policy_calls,
        require_declare_done=(args.require_declare_done or args.explicit_subgoal_check),
        explicit_subgoal_check=args.explicit_subgoal_check,
        release_wrist_snapshot=args.release_wrist_snapshot,
    )

    # 3. 交给公共入口跑完一局，并输出 report.json / report.md
    run_one(
        mode=args.mode, suite=args.suite, task=args.task,
        seed=args.seed, init=args.init, spec=spec, out=args.out,
        model_kind=args.model, policy_host=args.policy_host, policy_port=args.policy_port,
        gif=args.gif, plan=parse_plan(args.plan),
        route=route_config(args) if args.mode == "route" else None,
    )
```

## 核心函数详解

### `main`
> 命令行参数解析与分发入口

- **关键参数分组**：
  1. **模式选择**：`--mode`（`direct / vla / hybrid / orchestrate / scripted / route`）。
  2. **任务定位**：`--suite`、`--task`、`--seed`、`--init`（注意：`seed` 管物理随机性，`init` 管从初态文件取哪一条，二者正交）。
  3. **预算上限**：`--max-control-steps`、`--max-calls`、`--max-policy-calls`、`--max-wall-s`。
  4. **阶段三编排实验开关**（我们对照实验新增，直接透传进 [Spec](./harness/contracts.md#spec)）：
     - `--require-declare-done`（组 B：切子目标前强制宣布）
     - `--explicit-subgoal-check`（组 C：每段强制输出 `active_subgoal_status` 并联动开启强制宣布）
     - `--release-wrist-snapshot`（组 D 方式 A：chunk 间纯本体检测“松手+抬起”抓拍手腕关键帧）
- **跳转入口**：具体装配与运行流程见 [harness/runner.md#run_one](./harness/runner.md#run_one)。
