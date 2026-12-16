---
title: route_report.py — 路由实验专项汇总（McNemar + 执行器归因 + 判断审计）
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-report]
---

# `route_report.py` — 路由实验专项汇总

> **一句话定位**：专门补充 [eval_report.py](./eval_report.md) 没有的三项路由实验分析——**同 case 精确 McNemar 显著性检验**、**各执行器（`vla / code / stage_vla / gpt`）尝试与完成归因**、以及 **`route_judge` 验收判断对照真值审计**。

## 上下游关系
- **谁调用它**：用户命令行执行 `python route_report.py outputs/route --compare r2:r2-code llm:r2 --out outputs/route_report`
- **它读取谁**：约定目录结构 `<root>/<组名>/<套件>/<case>/` 下的 `declaration.json`、`report.json`、`ledger.sqlite`（`routes` 与 `scoring` 表）及 `segments/*/context.json`、`decision.json`。

## 精简逻辑骨架

```python
def load(root):
    # 递归找 declaration.json，取上上级目录名为组名 (group)
    # 读 report.json + ledger.sqlite 的 routes 表，并调 judge_audit() 对账每次 route_judge

def mcnemar_exact(b, c):
    # 按同 case 配对统计“仅 A 成功 (b)”与“仅 B 成功 (c)”，用二项分布算双侧精确 p 值

def summarize(runs, compares):
    # 输出 5 张表：
    # 1. 各组成功数与成本中位数
    # 2. 按 case 配对的精确 McNemar 检验表
    # 3. 路由组内各执行方式的尝试次数、平均步数、完成任务数（取原生成功时最后一次尝试的执行器）
    # 4. 子目标判断四格混淆表（说完成真完成 / 误报 / 漏报 / 真未完成）
    # 5. 逐 case 执行器流转序列（如 ✓ vla→code 182）
```

## 核心函数详解

### `judge_audit`
> 把每次 `route_judge` 决策与它前面那次非停机尝试对齐，查找 `scoring` 表在尝试结束步数时的目标谓词真值，离线算出路由验收器的精确混淆矩阵。

### `load`
> 扫描 `<root>` 下全部路由与基线批次，组装带 `routes` 序列和 `judges` 审计结果的列表。

### `mcnemar_exact`
> 小样本配对二分类（成功/失败）的标准精确显著性检验，避免用大样本卡方近似失真。

### `summarize` 与 `main`
> 汇总生成 `<out>/report.md` 和 `<out>/summary.json`。
