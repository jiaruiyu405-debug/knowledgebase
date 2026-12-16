---
title: eval_report.py — 多批评测报告汇总 CLI
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-report]
---

# `eval_report.py` — 多批评测报告汇总 CLI

> **一句话定位**：23 行薄外壳脚本，接收任意多个 `run_matrix.py` 输出目录，调用 [aggregate.write](./harness/aggregate.md#write) 一键生成可回溯的完整评测报告。

## 上下游关系
- **谁调用它**：用户命令行执行 `python eval_report.py <dir1> <dir2> ... --out <out_dir> [--title ...]`
- **它调用谁**：[harness/aggregate.py#write](./harness/aggregate.md#write)

## 精简逻辑骨架

```python
def main():
    # 解析位置参数 roots（可传多个目录）以及 --out、--title
    runs = write(args.roots, args.out, args.title)
    print(f"{len(runs)} 条 episode，报告写在 {args.out}/report.md")
```

## 核心函数详解

### `main`
> 唯一入口函数，直接透传给 [aggregate.write](./harness/aggregate.md#write)。注意：建议把开发集（如 `init 0–2`）与未见测试集（如 `init 3–7`）分两次跑 `eval_report.py`，避免同一配置在开发集与测试集上被跨集合并。
