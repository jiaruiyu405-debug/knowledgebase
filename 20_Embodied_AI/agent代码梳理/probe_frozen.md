---
title: probe_frozen.py — 冻结单帧观测的策略一致性探针
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-probe]
---

# `probe_frozen.py` — 冻结单帧观测的策略一致性探针

> **一句话定位**：在真正烧预算跑矩阵前，冻结 LIBERO 的**同一帧初始观测**不步进，连发 **2 次正常预处理请求 + 1 次故意做错预处理的故障请求**，用来检查策略服务形状/量程是否正常、量化 $\pi_{0.5}$ 采样随机性、并证明**服务端对预处理错误是“静默吐错动作而不报错”的**。

## 上下游关系
- **谁调用它**：启动 $\pi_{0.5}$ 服务后手动跑诊断 `python probe_frozen.py --suite libero_object --task 0 --port 43861 --fault fault-no-rotate --out outputs/frozen_probe`
- **它调用谁**：[LiberoEnv](./harness/envs.md#liberoenv)、[PROPRIO_KEYS](./harness/contracts.md#whitelist)、[PolicyClient](./harness/policy.md#policyclient)

## 精简逻辑骨架

```python
def main():
    # 1. 打开 LiberoEnv，取一次 obs / images / proprio 后不再 step()
    # 2. 同一份观测连发 3 次推理：
    #    - normal-1 (libero-v1)
    #    - normal-2 (libero-v1)       -> 测两次之间的平均差 = π0.5 采样随机性量级
    #    - fault    (fault-no-rotate) -> 故意漏转 180°，验证服务端静默返回 (10,7) 但动作严重偏移
    # 3. 调 check() 检查形状、有限性、前 6 维是否在 [-1,1]、第 7 维夹爪超出量（如 -1.004）
    # 4. 保存 3 个 .npy 候选和 frozen_probe.json
```

## 核心函数详解

### `check`
> 对返回的 `(10, 7)` 候选做体检：校验全有限、前 6 维位姿增量都在 `[-1, 1]`、并测第 7 维夹爪超界幅度（夹爪偶发 `-1.004` 会被 [Executor._run_steps](./harness/executor.md#_run_steps) 裁剪并记 `CLIPPED_ROWS`）。

### `main`
> 跑完 3 次冻结推理并对比 `normal_vs_normal_mean_abs_diff`（采样波动）与 `fault_vs_normal_mean_abs_diff`（故障偏移），作为上场跑大矩阵前的链路体检证据。
