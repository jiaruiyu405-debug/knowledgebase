---
title: harness/aggregate.py — 多批实验聚合、编排子配置拆分与六类失败归因
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-report]
---

# `harness/aggregate.py` — 多批实验聚合、编排子配置拆分与六类失败归因

> **一句话定位**：把多个 `run_matrix.py` 产出的目录汇成一份完整评测报告（`report.md` + 4 个 JSON），内置**重复 case 防覆盖拦截**、**六类失败主因自动分类**、**同 case 配对子集筛选**，以及我们最新修补的**编排四种子配置自动拆分**。

## 上下游关系
- **谁调用它**：[eval_report.py](../eval_report.md#main) 调用 `write()`
- **它读取谁**：递归扫描每个 `root` 下的 `declaration.json`、各 case 目录的 `report.json`（由 [report.py](./report.md) 产出）以及 `ledger.sqlite`（由 [ledger.py](./ledger.md) 产出，用于区分编排子配置）

## 精简逻辑骨架

```python
def load_runs(roots):
    # 1. 递归找 declaration.json（同一目录传两遍自动去重）
    # 2. 模式细化：
    #    - route       -> 按 router 与 executors 拆成 route:<router>:<executors>
    #    - orchestrate -> 调 _orchestrate_mode() 查 ledger.sqlite['spec'] 拆成 4 类配置，杜绝混算成 7/8！
    # 3. 逐 case 读 report.json，调用 classify(r) 打失败主因标签
    # 4. _check_unique(runs)：同一 (suite, task, seed, init, mode, budget) 出现两次或同批混模型 -> 直接报错停机！
    return runs, declarations

def write(roots, out_dir, title):
    runs, declarations = load_runs(roots)
    # 产出 5 个文件：runs.json / summary.json / summary_total.json / summary_paired.json / report.md
```

## 核心函数详解

### `classify`
> **六类失败主因自动归因**（按固定顺序命中第一条即停，一条失败只归一个主因）：
> 1. **基础设施**：`stop_reason` 为 `crash* / infra* / UNKNOWN`，或连续拒绝末尾全是 `MODEL_ERROR`；
> 2. **校验拒绝**：`stop_reason == "budget:consecutive_rejections"` 且拒绝码为 `LIMIT / NON_FINITE / BAD_*` 等；
> 3. **决策**：最后 8 段执行里末端净位移 `< 1.5 cm`（在原地徘徊/卡死）；
> 4. **执行未达**：`move_eef` 最近 8 段的目标与实测末端偏差中位数 `> 2 cm`；
> 5. **超时**：其余预算耗尽情况；
> 6. **感知**：需要物体真值或人工看图判断，脚本不自动判。

### `_orchestrate_mode`
> **我们为收尾审稿第一处意见新增的子配置识别器**：读取批次下 `ledger.sqlite` 的 `session_meta['spec']`，自动将 `orchestrate` 拆分为：
> - `orchestrate` → `编排（原版）`
> - `orchestrate:declare` → `编排（强制宣布）`
> - `orchestrate:explicit` → `编排（显式验收）`
> - `orchestrate:release_wrist` → `编排（松手抓拍）`
> 彻底避免把不同编排配置混成同一行，也避免了同目录多组对照触发重复 case 报错。

### `load_runs`
> 递归扫描所有 `declaration.json` 与 `report.json`，自动按配置细分 `route` 与 `orchestrate`，并调用 `_check_unique` 严守评测分母红线：绝不悄悄覆盖重跑结果、绝不默默合并换了模型的批次。

### `summarize` / `summarize_total` / `paired_cases` / `summarize_paired`
> 生成三层汇总视图：
> - `summarize`：按 `套件 × 扰动 × 模式 × 控制步上限` 细分；
> - `summarize_total`：按 `扰动 × 模式 × 控制步上限` 跨套件合并（若混了其他预算项，`_mixed_budget_note` 会在表头显式警告）；
> - `summarize_paired`：只保留**同扰动同预算下所有模式全都跑过的 case**（`paired_cases` 剔除缺模式的 case 并报告被剔除数），保证横比分母完全一致。

### `render`
> 渲染完整 `report.md`（评测声明 → 汇总 → 跨套件合计 → 同 case 配对子集 → 逐 case 并列对照 → 多目标部分完成与误验收明细 → 限制与边界）。

### `write`
> 调用 [load_runs](#load_runs) 与 [render](#render)，一键写出 `report.md` 及 `runs.json / summary.json / summary_total.json / summary_paired.json`。
