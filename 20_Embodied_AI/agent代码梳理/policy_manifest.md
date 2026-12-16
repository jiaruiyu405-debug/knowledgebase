---
title: policy_manifest.py — 策略权重与预处理指纹冻结工具
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-probe]
---

# `policy_manifest.py` — 策略权重与预处理指纹冻结工具

> **一句话定位**：为 $\pi_{0.5}$ 策略服务生成一份完整指纹文件 `policy_manifest.json`（含 checkpoint 文件校验、`norm_stats.json` SHA-256、预处理版本、`openpi/lerobot` commit、控制器规格与在线服务元数据）。把这份文件传给 `run_matrix.py --policy-manifest`，**就能从工程上杜绝“中途偷偷换权重还接着续跑”**。

## 上下游关系
- **谁调用它**：实验开跑前命令行手动执行 `python policy_manifest.py --ckpt ... --openpi ... --port 43861 --out outputs/policy_manifest.json`
- **它调用谁**：[Spec](./harness/contracts.md#spec)、[PREPROCESS_VERSIONS / PolicyClient](./harness/policy.md#policyclient)
- **产物谁消费**：[run_matrix.py#main](./run_matrix.md#main) 会对 `policy_manifest.json` 算 SHA-256 冻结进 `declaration.json`。

## 精简逻辑骨架

```python
def main():
    # 1. 核对 checkpoint 目录文件列表与总字节数（有 --files 时核对 GCS CRC32C 校验结果）
    # 2. 计算 norm_stats.json 的 SHA-256（缺这个文件服务虽能启动，但归一化量程全错！）
    # 3. 读 openpi 的 git HEAD 和 uv.lock 里锁定的 lerobot commit
    # 4. 打包预处理版本 (libero-v1)、输入维度 (224x224 + 8维 state)、控制器规格 (Spec)
    # 5. 若给了 --port，连一次 PolicyClient 读取在线 server_metadata
    # 6. 写入 --out 指定的 policy_manifest.json
```

## 核心函数详解

### `sha256` / `git_head` / `lerobot_commit`
> 分别负责计算权重归一化统计文件 `norm_stats.json` 的摘要、提取 `openpi` 仓库 commit、以及从 `uv.lock` 正则解析 `lerobot` 依赖的 commit。

### `main`
> 组装并落盘策略指纹，打印人类可读的核对摘要；后续对比两批实验策略是否完全一致，只需 `diff` 两份 `policy_manifest.json`。
