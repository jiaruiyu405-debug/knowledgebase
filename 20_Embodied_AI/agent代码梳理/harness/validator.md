---
title: harness/validator.py — 四道动作校验闸门
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-base]
---

# `harness/validator.py` — 四道动作校验闸门

> **一句话定位**：对模型（或代码技能）提出的 [DecisionProposal](./contracts.md#decisionproposal) 按固定顺序执行 **4 道硬校验**——通过返回 `None`，不通过返回结构化拒绝原因字典；**绝不偷偷改数或裁剪目标**，把拒绝原因原样打回让决策方重提。

## 上下游关系
- **谁调用它**：
  - [Runtime.step](./runtime.md#step)（提交给执行器前先预检，省去无效网络/传输）
  - [RouteRuntime.submit_move](./route_runtime.md#submit_move) / [RouteRuntime._run_gpt](./route_runtime.md#_run_gpt)（代码技能与大模型直接控制共用同一道闸门）
  - [Executor._precheck](./executor.md#_precheck)（执行器入库前**再次独立复检**，永不轻信客户端）
- **它调用谁**：[Spec](./contracts.md#spec)（读取限幅、坐标系和工作域参数）

## 精简逻辑骨架

```python
GRIPPER = {"open": -1.0, "close": 1.0}
TOOLS = ("move_eef", "give_up", "accept_vla")

def validate(proposal, obs_seq, eef_pos, eef_quat, spec: Spec, session=None):
    # 0. 工具名合法 + 会话身份一致（防止别的 episode 或旧代际建议混入）
    check_tool_and_session(proposal, session)

    # 分支 A：give_up -> 只查观测新鲜度（expected_obs_seq == obs_seq）
    if proposal.tool == "give_up":
        return check_obs_seq(...)

    # 分支 B：accept_vla -> 查候选是二维 (N,7) 有限数组 + 前缀步数 1..min(max_prefix_steps, N) + 观测新鲜度
    #         （候选是否属于本执行器登记、策略有没有换，由 Executor._check_candidate 接着查）
    if proposal.tool == "accept_vla":
        return check_vla_candidate_and_obs_seq(...)

    # 分支 C：move_eef -> 严格按 4 道顺序校验：
    #   第 1 道：数值有限（position_m 3维有限、quaternion_xyzw 4维有限且模长≈1、horizon 1..5、gripper 在 open/close）
    #   第 2 道：坐标系（frame_id == "robot0_base"）
    #   第 3 道：物理限幅与工作域
    #            - ||target_pos - eef_pos|| <= 0.05 m  -> 否则 LIMIT
    #            - 旋转夹角 <= 0.35 rad                -> 否则 LIMIT
    #            - target_pos 落在 workspace_min..max  -> 否则 WORKSPACE
    #   第 4 道：观测新鲜度（expected_obs_seq == obs_seq -> 否则 OBSERVATION_EXPIRED）
    return None
```

## 核心函数详解

### `validate`
> 校验主函数，全部拒绝码一览：

| 拒绝码 | 触发原因 | 常见场景 |
| :--- | :--- | :--- |
| `BAD_TOOL` | `tool` 不在 `move_eef / give_up / accept_vla` | 模型胡编工具名 |
| `BAD_SESSION` | 建议携带的 `episode_id` 或 `executor_generation` 不匹配 | 跨局/重启后旧消息重放 |
| `NO_CANDIDATE` / `BAD_CANDIDATE` | `accept_vla` 没带候选或候选含 `NaN`/维度不对 | 无策略服务却调 `accept_vla` |
| `NON_FINITE` / `BAD_QUATERNION` / `BAD_ENUM` | 坐标含 `NaN/Inf`、四元数未归一化、夹爪枚举非法 | 大模型数值幻觉 |
| `BAD_HORIZON` | `horizon_steps` 超出 `1..5`（`move_eef`）或 `1..10`（`accept_vla`） | 单步请求过长 |
| `BAD_FRAME` | `frame_id` 不是 `robot0_base` | 坐标系写错 |
| `LIMIT` | 欧氏位移 `> 0.05 m` 或转角 `> 0.35 rad` | 大模型想一步跨过大半张桌子（Direct 最常见拒绝） |
| `WORKSPACE` | 目标点越出 `[-0.6, 0.6] × [-0.6, 0.6] × [0.0, 1.4]` | 定位跑飞导致目标越界 |
| `OBSERVATION_EXPIRED` | `expected_obs_seq != 当前 obs_seq` | 基于过期画面发出的陈旧决策 |

> **为什么顺序固定？** 先拦截 `NaN` 和非法坐标系，再算欧氏距离和四元数夹角，避免校验器本身被脏数据炸崩溃。
