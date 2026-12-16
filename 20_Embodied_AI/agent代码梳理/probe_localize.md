---
title: probe_localize.py — 路由定位前置探针（E0：pick vs point 误差评测）
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-probe]
---

# `probe_localize.py` — 路由定位前置探针（E0）

> **一句话定位**：在把代码技能接进 `route` 闭环之前，**不动机械臂、不跑执行器**，单独评测“VLM 规划拆子目标 + 两种物体 3D 定位方式（`pick` 深度分割按编号选 vs `point` 模型直接指像素）”的水平/高度误差，用离线仿真包围盒真值把“认错物体”和“深度分割误差（oracle）”拆开算清楚。

## 上下游关系
- **谁调用它**：用户命令行执行 `python probe_localize.py --model openai --suite libero_object_swap --tasks 0-4 --method pick --out outputs/e0`
- **它调用谁**：
  - [LiberoEnv](./harness/envs.md#liberoenv)（读初始图、渲染高分 RGB-D、以及离线真值 `offline_goal_pairs / offline_object_box`）
  - [make_model](./harness/models.md#make_model)（调 `route_plan` 和 `route_pick / route_point`）
  - [perception.py](./harness/perception.md)（`segment_candidates`、`candidate_images`、`refine_top_center`、`true_view`）
  - [run_matrix.py#parse_range](./run_matrix.md#parse_range)

## 两种定位路线对比

| 方法 (`--method`) | 做法 | 优点与设计定位 |
| :--- | :--- | :--- |
| `pick`（默认，被 [RouteRuntime._localize](./harness/route_runtime.md#_localize) 正式采用） | 960×960 深度图先分割编号 → 模型看总览图+放大拼图选编号 → 3D 坐标完全取深度点 | VLM 只做擅长的“看图认人”，不猜像素坐标，精度大幅高于直接指点 |
| `point`（对照基线） | 模型在 480×480 前视图上直接输出 `(u, v)` 像素 → 反投影后用深度细化 | 容易指偏几像素导致深度落到桌面或邻居上 |

## 精简逻辑骨架

```python
def run_case(model, suite, task, init, out, method="pick"):
    # 1. 打开 LiberoEnv，先调模型 route_plan 拆子目标，筛出需要定位的 pick_place / pick_place_dish 查询
    # 2. 按 method 走 pick_case() 或 point_case()：
    #    - 算出模型估计的 3D 坐标 est
    #    - 用 env.offline_object_box() 算水平误差 xy_err_cm、顶面高度误差 top_err_cm、是否认对物体 right_object
    #    - 同步计算 oracle（离真值最近的候选）误差，把“分割上限”和“模型认错”解耦
    # 3. 调 draw() 在图上画绿点(真值)、蓝点(估计中心)、红点(point模型指点)存成 mark.png
    # 4. 每跑完一个 case 追加写入 rows.jsonl（支持中断续跑），最后调 summarize() 写 summary.md
```

## 核心函数详解

### `pick_case` 与 `point_case`
> 分别实现编号选择定位和像素指点定位两条链路，并同步产出 `oracle_xy_err_cm` 参照。

### `errors` / `locate` / `draw` / `summarize`
> 离线真值误差计算、像素反投影细化、可视化三色标点图 `mark.png` 以及按 `object / target × 类型` 分类汇总中位数/P90/最大误差表 `summary.md`。
