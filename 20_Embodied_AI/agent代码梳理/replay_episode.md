---
title: replay_episode.py — 零显卡离线账本时间线回放器
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-report]
---

# `replay_episode.py` — 零显卡离线账本时间线回放器

> **一句话定位**：**纯 Python 标准库、只读 `ledger.sqlite`**，在没有 GPU 和模型额度的普通电脑上，把一条 episode 里每次模型调用、策略推理、动作段请求和子目标宣布按精确时间戳排序回放出来，是复盘失败根因的神器。

## 上下游关系
- **谁调用它**：用户命令行执行 `python replay_episode.py <episode_dir>` 或 `python replay_episode.py --list <dir>`
- **它读取谁**：只读模式打开 `<episode_dir>/ledger.sqlite`（读取 `session_meta`、`model_calls`、`policy_calls`、`requests`、`scoring`、`declarations` 表，见 [harness/ledger.md](./harness/ledger.md)）。

## 精简逻辑骨架

```python
def replay(ep_dir):
    # 1. 以只读 URI 打开 ledger.sqlite，打印任务指令、模式、模型、策略、预算
    # 2. 把 4 类事件统一收集为 (ts, kind, 文本) 并按时间戳排序：
    #    - model_calls  -> 耗时、状态、输入/缓存/输出 Token
    #    - policy_calls -> 耗时、候选步数
    #    - requests     -> 调 describe_request() 显示工具、步数、请求位移 vs 实测位移(cm)、拒绝原因、真值进度
    #    - declarations -> 宣布的子目标及当刻真值
    # 3. 逐行打印相对耗时 (+xx.x s)，末尾汇总段数、模型/策略耗时中位数与最终停止原因
```

## 核心函数详解

### `describe_request`
> 把 `requests` 表的一行翻译成可读诊断行：
> - 若 `REJECTED`：直接打印拒绝码与超限数值；
> - 若 `move_eef`：同时算出**请求走多少 cm** 与 **实测走到多少 cm（含 xyz 分量）**，一眼看出是否“执行未达”或撞墙卡死；
> - 附带该段结束后 `scoring` 表里的真值进度（如 `进度 1/2`）。

### `replay`
> 以只读模式打开 `ledger.sqlite`，按时间戳混排回放单条轨迹全过程。

### `list_runs`
> 递归列出目录下所有带 `ledger.sqlite` 的 episode 及其模式、停止原因和总控制步数。
