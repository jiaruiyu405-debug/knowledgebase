---
title: harness/report.py — 单局账本重算与误验收审计
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-report]
---

# `harness/report.py` — 单局账本重算与误验收审计

> **一句话定位**：只读 `ledger.sqlite`，把一条 episode 重算成 `report.json` 和可读的 `report.md`，并完成**部分完成数（`items_done/items_total`）**与**子目标误验收（`false_acceptances`）**的离线真值对账。哪怕把 `report.json` 删掉，也能 100% 重算回来。

## 上下游关系
- **谁调用它**：[runner.py#run_one](./runner.md#run_one)（每局结束或崩溃时调用 `write_report`）
- **它调用谁**：[Ledger](./ledger.md#ledger)（读 `requests`、`model_calls`、`policy_calls`、`scoring`、`declarations`、`session_meta`）
- **产物谁消费**：[aggregate.py#load_runs](./aggregate.md#load_runs) 与 [route_report.py#load](../route_report.md#load) 读每局的 `report.json` 做跨批汇总。

## 精简逻辑骨架

```python
def audit_declarations(declarations):
    # 对每条 declare_subgoal_done / finish 记录：
    # - finish 匹配全部 BDDL 谓词；subgoal 按物体英文词匹配对应谓词（如 "alphabet soup" -> alphabet_soup_1）
    # - 当时匹配到的谓词全为 True -> true_at_declaration = True，否则 False（记一次误验收 FP）

def build_report(ledger_path):
    led = Ledger(ledger_path)
    # 1. 读 requests：累计已执行控制步、区分 COMPLETED / CANCELLED / REJECTED(剔除旧账本 MODEL_ERROR) / UNKNOWN
    # 2. 读 model_calls：分开统计有效调用 model_calls 与接口失败 model_errors，汇总输入/输出/缓存 Token
    # 3. 读 scoring 最后一条：算出最终部分完成 items_done / items_total
    # 4. 调 audit_declarations(led.declarations())：算出 false_acceptances（宣布了但真值为假的次数）
    # 5. 原生成功 native_success 只认 executed 请求里任一条环境原生 native_success == True
    return report_dict

def write_report(ledger_path, out_dir):
    r = build_report(ledger_path)
    save(out_dir / "report.json", r)
    save(out_dir / "report.md", report_markdown(r))
    return r
```

## 核心函数详解

### `audit_declarations`
> 误验收率审计核心：
> - 通过 `_object_words(predicate)` 把类似 `in alphabet_soup_1 basket_1_contain_region` 解析出 `['alphabet', 'soup']`，去匹配模型宣布文本 `subgoal`；
> - 若匹配到的谓词在宣布那一刻为 `False`，则 `true_at_declaration = False`，最终累加进 `false_acceptances`。
> - 若模型宣布的文字对不上任何谓词（比如瞎写），`verdict = None`（不会假装成 `True`）。

### `build_report`
> 单局权威指标重算入口：把“成功、控制步、调用数、接口失败、拒绝数、UNKNOWN、部分完成、误验收、四类时间、三类 Token、逐段轨迹 `segments`”全部统一算成一个结构化字典。

### `write_report`
> 落盘 `report.json` 和人类可读的 `report.md`。
