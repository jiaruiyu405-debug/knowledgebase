---
title: harness/code_skills.py — 确定性抓放代码技能（全部经 move_eef 走同一执行器）
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-runtime]
---

# `harness/code_skills.py` — 确定性抓放代码技能

> **一句话定位**：给定 [perception.py](./perception.md) 算出来的物体 3D 位置和无碰撞偏航角，用确定性分段几何轨迹完成 `stage`（靠近上方）、`pick`（抓取）、`place`（放置）、`home`（让出视野）；**不直接步进仿真，每一步都发 `move_eef` 过同一个 `validator` 和 `Executor`**。

## 上下游关系
- **谁调用它**：[RouteRuntime._run_code](./route_runtime.md#_run_code)（同时导入 `CodeSkills`、`holding`、`gripper_width`）
- **它调用谁**：
  - [perception.py#grasp_height](./perception.md#grasp_height) — 算下探抓取高度
  - 回调宿主 `rt` 的 [RouteRuntime.submit_move](./route_runtime.md#submit_move)（把每小段移动送入校验与执行器）和 [RouteRuntime.refine_with_wrist](./route_runtime.md#refine_with_wrist)（抓取前手腕相机二次校准）

## 精简逻辑骨架

```python
SEG_M = 0.045    # 每段最多走 4.5 cm（比 Spec 限幅 5 cm 留安全余量）
SEG_RAD = 0.30   # 每段最多转 0.30 rad（比 Spec 限幅 0.35 rad 留余量）
HOLD_MIN, HOLD_MAX = 0.008, 0.075   # 夹爪宽度落此区间判定“正夹着物体”（空合爪≈0，全张开≈0.08）

class CodeSkills:
    def move_to(self, target, gripper, tol=0.01, max_segments=25):
        # 把长距离目标自动拆成多段 ≤4.5cm / ≤0.30rad 的 move_eef 请求逐段推进
        # 连续 3 段实测位移 <2mm 且转角 <0.02rad -> 判 stuck 及时止损退出

    def pick(self, obj):
        # 1. 应用 plan_grasp 算好的避障偏航角 yaw_deg
        # 2. stage(): 张爪 -> 抬到顶面上方 10 cm -> 水平移到正上方
        # 3. (可选) 调手腕相机 refine_with_wrist() 再细化一次中心（偏差在 3cm/2cm 内才采信，防看偏）
        # 4. descend(grasp_z) -> close(3段) -> lift(+12cm)
        # 5. 纯本体检查 holding(proprio) 确认是否真夹住了物体（返回 carry 高度供 place 用）

    def place(self, target, carry):
        # 1. 抬到安全高度 -> 移到目的地上方 -> 降到 target_top + carry + 2cm
        # 2. release (张爪) -> retreat (+8cm 抬起，此时手腕相机正好俯拍容器内部！)
```

## 核心函数与类详解

### `gripper_width` 与 `holding`
> 纯白名单本体工具函数：`width = q0 - q1`；落在 `(0.008, 0.075)` 之间视为夹住物体。我们在阶段三实验 5（[runtime.py#_update_release_wrist](./runtime.md#_update_release_wrist)）直接沿用了这组经过验证的物理阈值。

### `CodeSkills`
> 确定性技能集合，所有子步骤的执行结果都会记录进 `self.trace`，最后写入 `ledger.routes` 的 `detail_json` 便于复盘。
> - **`stage(obj)`**：给 `stage_vla` 组合执行器用——代码先把张开的夹爪精准送到物体顶面上方 6 cm，破除位置 OOD，然后把精细抓取交回 $\pi_{0.5}$。
> - **`pick(obj)`**：含“避障转腕 → 移至上方 → 手腕深度精修 → 下降合爪抬起 → 夹爪宽度验收”完整闭环。
> - **`place(target, carry)`**：利用抓取时的 `carry` 高度补偿，避免物体砸桌面或悬太高掉偏；松手后上抬 8 cm，紧接着让 `RouteRuntime` 截下 `place_view` 交给验收。
> - **`home(pos)`**：放完后张爪退回起手位，避免机械臂挡住前视相机影响后续判断。
