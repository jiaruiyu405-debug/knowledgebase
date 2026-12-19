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

---

## 完整链路：`move_to` → `submit_move` → `Executor` 闭环执行

> 核心分工：**`code` 决定下一小段终点坐标（≤ 4.5 cm） → `submit_move` 按规矩填申请单并过安检 → `Executor` 实时闭环算出每步 7 维电机动作**。没有任何代码能绕过安全底座直接步进仿真。

### 1. 四步流转（长距离切小段 → 归一化执行）
1. **`CodeSkills.move_to()` 切小段**：按 `SEG_M = 0.045 m`、`SEG_RAD = 0.30 rad` 截取下一站目标 `pos + step`（开/合爪 `set_gripper()` 则填原地 `pos`），调 [RouteRuntime.submit_move](./route_runtime.md#submit_move)（`horizon = 5`）。
2. **`RouteRuntime.submit_move()` 打包过闸门**：查停机/预算 → 包装成和大模型完全一致的 `move_eef` JSON → 经 [validate](./validator.md#validate) 预检 → `new_request()` 贴上 `request_id` 与 `payload_hash` → 提交给执行器。
3. **[Executor.submit](./executor.md#submit) 闭环算 5 步动作**：重检哈希与四道校验、先落盘 `ACCEPTED` 后，每推进 1 步（0.05 s）重新读取当前真实位置 `cur`，计算：
   - 位置 3 维：`clip((target_pos - cur_pos) / 0.05, -1, 1)`
   - 姿态 3 维：`clip(rot_err / 0.5, -1, 1)`
   - 夹爪 1 维：`"open" = -1.0`，`"close" = +1.0`
   - 拼成 7 维 `OSC_POSE` 动作传给 `env.step()`，每步更新 [Ledger](./ledger.md#ledger) 的 `progress()`。
4. **回执复核**：5 步完返回 `eef_after`；`move_to()` 判断距终点 `≤ 1 cm` 且转角 `≤ 0.05 rad` 记 `reached`，否则继续切下一段；**连续 3 段位移 `< 2 mm` 且转动 `< 0.02 rad` 判 `stuck` 止损**。

> **区分两道检查**：`no_clear_grasp` 是 [RouteRuntime._run_code](./route_runtime.md#_run_code) 动手前的**能力自检**（干不了就 0 步放弃、换执行器）；[validator](./validator.md#validate) 拒绝是**通用安全底线**（动作违规、不许动）。

### 2. 五步闭环数值例子（`x: 0.000 → 0.045 m`，夹爪张开）

> JSON 里**只给目标点 `0.045 m`**，没有 5 步明细；受惯性与 20 Hz 响应影响，以下按“每步走完约一半命令量”示意真实闭环过程：

| 控制步 | 开始位置 `cur` | 剩余误差 `err` | 归一化 `err / 0.05` | 下发 7 维动作 | 走完后位置 |
| :---: | :---: | :---: | :---: | :--- | :---: |
| **1** | `0.000 m` | `+0.045 m` | `+0.90` | `[+0.90, 0, 0, 0, 0, 0, -1.0]` | `0.022 m` |
| **2** | `0.022 m` | `+0.023 m` | `+0.46` | `[+0.46, 0, 0, 0, 0, 0, -1.0]` | `0.034 m` |
| **3** | `0.034 m` | `+0.011 m` | `+0.22` | `[+0.22, 0, 0, 0, 0, 0, -1.0]` | `0.039 m` |
| **4** | `0.039 m` | `+0.006 m` | `+0.12` | `[+0.12, 0, 0, 0, 0, 0, -1.0]` | `0.042 m` |
| **5** | `0.042 m` | `+0.003 m` | `+0.06` | `[+0.06, 0, 0, 0, 0, 0, -1.0]` | **`0.044 m`** |

- **中途被挡住时**（如卡在 `0.010 m`）：每步重读误差仍是 `+0.035 m`，持续输出 `+0.70` 闭环追赶；最终回执如实报告 `eef_after = 0.010 m`，连卡 3 段后由 `move_to()` 判 `stuck`。
- **与 `accept_vla` 的本质区别**：`move_eef`（`code` / `gpt`）只给**终点目标**、由执行器每步闭环算动作；`accept_vla`（`vla`）已给齐 **10 行完整 7 维动作数组**，执行器不算误差、原样开环回放前 `horizon` 行。
