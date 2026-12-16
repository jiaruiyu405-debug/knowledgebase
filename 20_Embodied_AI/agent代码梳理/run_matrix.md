---
title: run_matrix.py — 批量实验矩阵与声明冻结入口
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-entry]
---

# `run_matrix.py` — 批量实验矩阵与声明冻结入口

> **一句话定位**：按 `任务 × seed × 初态` 笛卡尔积批量调用 [run_one](./harness/runner.md#run_one)，并在开跑前把配置和分母冻结进 `declaration.json`，实现**防删坏样本、防串配置续跑**的评测纪律。

## 上下游关系
- **谁调用它**：用户命令行执行批量实验；[probe_localize.py](./probe_localize.md) 借用了它的 [parse_range](#parse_range)
- **它调用谁**：
  - [Spec](./harness/contracts.md#spec) — 计算 `spec.hash()` 冻结控制器边界与开关
  - [model_identity](./harness/models.md#model_identity) — 不实例化模型，直接从环境变量算出模型指纹写入声明
  - [run_one](./harness/runner.md#run_one) — 逐 case 执行单局
  - [parse_plan](./harness/runner.md#parse_plan) / [add_route_args](./harness/runner.md#add_route_args) / [route_config](./harness/runner.md#route_config)
- **产物谁消费**：`declaration.json` 和每个子目录下的 `report.json` 会被 [eval_report.py](./eval_report.md)（[load_runs](./harness/aggregate.md#load_runs)）和 [route_report.py](./route_report.md) 递归扫描汇总。

## 精简逻辑骨架

```python
def main():
    args = parse_cli_args()
    spec = Spec(...)
    cases = [(t, s, i) for t in parse_range(args.tasks)
                       for s in parse_range(args.seeds)
                       for i in parse_range(args.init)]

    # 1. 构造评测声明：锁死 mode、suite、tasks/seeds/inits、budgets、spec_hash、分母、模型身份、策略 manifest 哈希、路由哈希
    declaration = {...}

    # 2. 断点续跑安全闸门：如果 <out>/declaration.json 已存在，逐项比对上述冻结字段
    #    只要换了模型、改了预算、改了编排开关或换了策略权重，立刻 SystemExit 拒绝续跑！
    if decl_path.exists():
        verify_frozen_fields_unchanged(old_decl, declaration)
        declaration["started"] = old_decl["started"]      # 保留首次开始时间
        declaration["resumed"] = old_decl.get("resumed", []) + [now]
    decl_path.write_text(declaration)

    # 3. 逐 case 执行（已有 report.json 的直接跳过并读入，实现中断续跑）
    rows = []
    for task, seed, init in cases:
        case_dir = out / f"{suite}_t{task:02d}_s{seed}" (+ f"_i{init}")
        if (case_dir / "report.json").exists():
            r = read_json(case_dir / "report.json")
        else:
            r = run_one(..., out=case_dir, quiet=True)
        rows.append(extract_summary_row(r))
        write_matrix(out, declaration, rows)   # 每跑完一条就实时刷新 matrix.json / matrix.md
```

## 核心函数详解

### `parse_range`
> 解析类似 `"0-4,7"` 的编号字符串为整数列表 `[0, 1, 2, 3, 4, 7]`，被 `--tasks`、`--seeds`、`--init` 及 [probe_localize.py](./probe_localize.md) 共用。

### `main`
> 批量调度与声明冻结主流程

- **三大工程防坑机制**：
  1. **事前锁分母**：还没跑第一条 case，`declaration.json` 就已经把 `denominator = len(cases)` 和 `started` 时间落盘，证明事后没删掉失败 case。
  2. **续跑防串批**：续跑时校验 `mode / suite / tasks / seeds / init_state_index / plan / budgets / spec_hash / denominator / model / policy_manifest_sha256 / route` 共 12 项冻结字段；任何一项变了都拒绝续跑（由 [tests/README.md](./tests/README.md) 中的 `test_batches` 与 `test_route` 守护）。
  3. **实时落盘**：每跑完 1 个 case 就覆写一次 `matrix.json` / `matrix.md`，中途断电或限流也能看到实时进度。

### `write_matrix`
> 把当前已完成的 `rows` 汇总成 `<out>/matrix.json` 和 `<out>/matrix.md`（含完成数、成功数、成功率、停止原因分布和逐 case 表格）。
