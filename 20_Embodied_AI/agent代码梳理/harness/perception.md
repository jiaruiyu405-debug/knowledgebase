---
title: harness/perception.py — 路由模式的公开 RGB-D 几何感知与避障抓姿规划
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-runtime]
---

# `harness/perception.py` — 路由模式的公开 RGB-D 几何感知与避障抓姿规划

> **一句话定位**：只使用公开传感器量（高分辨率 RGB-D、相机内外参标定、机器人自身轮廓遮罩，**零物体真值**），把桌面上的物体自动分割并编号给大模型认人，把像素反投影回 3D 世界坐标，并用深度点云搜索**不撞邻居的无碰撞夹爪偏航角**。

## 上下游关系
- **谁调用它**：
  - [envs.py#LiberoEnv](./envs.md#liberoenv) — `render_view()` 构造并返回 `CameraView`
  - [route_runtime.py](./route_runtime.md#_localize) — 调用 `segment_candidates`、`candidate_images`、`refine_top_center`、`true_view`
  - [code_skills.py#CodeSkills](./code_skills.md#codeskills) — 调用 `grasp_height` 计算下探抓取高度
  - [probe_localize.py](../probe_localize.md) — 离线评估 `pick`（编号选）与 `point`（点像素）两种定位方案误差
- **它调用谁**：无内部模块依赖（`numpy`、`scipy.ndimage`、`PIL`）。

## 感知流水线（从图像到可抓取 3D 坐标与避障角）

```mermaid
flowchart LR
    V["CameraView<br/>(高分RGB + 深度 + 相机标定 + robot_mask)"] --> TH["table_height()<br/>高度直方图众数估桌面 z"]
    TH --> SC["segment_candidates()<br/>去桌面/去深度跳变边界/去机器人自身 -> 8连通分割"]
    SC --> PG["plan_grasp()<br/>遍历0..165°偏航角: 检查物宽+手掌/手指防撞邻居"]
    SC --> CI["candidate_images()<br/>画总览编号图 + 各候选局部放大拼图 -> 给 VLM 选编号"]
    V --> RF["refine_top_center()<br/>手腕相机就近用深度细化顶面中心"]
```

## 核心类与函数详解

### `CameraView`
> 相机帧数据容器，封装针孔相机投影与反投影几何：
> - `world_points()` / `_to_world()`：把整张 `(H, W)` 深度图按焦距 `focal` 和相机外参 `(cam_pos, cam_mat)` 一次性反投影成 `(H, W, 3)` 世界系点云。
> - `pixel_to_world(u, v)`：取像素周围窗口深度中位数反投影成 3D 点。
> - `world_to_pixel(p)`：把 3D 点投影回图像像素（用于离线画误差标注点）。
> - `calibration()`：导出公开标定参数写入 `ledger.localizations`。

### `true_view`
> 将 `LiberoEnv.images()` 里左右镜像的画面水平翻正（`v[:, ::-1]`），让路由模式的大模型看到文字不反的正常视角。

### `table_height`
> 在工作空间内对点云 `z` 轴做 5 mm 分箱直方图，取点数最多的高度区间中位数作为桌面高度 `table_z`。

### `segment_candidates`
> **零真值桌面物体分割器**：
> 1. 筛掉桌面以下的点（`z <= table_z + 0.008`）、深度梯度跳变边缘（把紧挨着的物体切开）、以及膨胀 3 像素后的 `robot_mask`（避免把机械臂当物体）；
> 2. 做 8 连通分量提取，滤掉太小噪点和过高背景；
> 3. 每个候选输出两套中心：抓取用顶面层中位数 `top_center`，容器放置用 5%–95% 包围盒中点 `box_center`，并立刻调用 [plan_grasp](#plan_grasp) 计算避障抓姿。

### `candidate_images`
> 生成给 VLM 认物体用的两张可视化图：`overview`（每个候选画黄框标编号）+ `closeups`（按 5 列拼出每个候选的正方形高清局部放大图，方便大模型读罐头文字标签）。

### `refine_top_center`
> 手腕相机就近深度细化：当机械臂移动到物体上方后，去掉手腕里的夹爪 `robot_mask`，只用深度重新计算物体顶面中心（容器则取整体中位数，避免把篮子提手当中心）。

### `grasp_height`
> 抓取末端高度公式：`max(顶面下 3 cm, 物体半高, 桌面留 2 mm 指尖余量)`。

### `plan_grasp`
> **无碰撞抓取偏航角搜索器**（正好对应我们排查 `init 4` 橙汁盒卡死时提到的几何避障能力！）：
> - 以 15° 步长遍历 `0°–165°` 的夹爪偏航角 `yaw`；
> - 用实测 Panda 手掌与两根手指的几何尺寸，检查两点：
>   1. **放得进**：物体在闭合方向半宽 `< PAD_HALF_GAP - 2mm`（约 3.6 cm，所以宽碗/盘子会被自动判定抓不下）；
>   2. **不撞邻居**：下降到 `grasp_z` 时，手掌和手指扫过的空间内其他物体点云数量 `< min_hits`。
> - 找不到安全角度时返回 `clear=False`，让 [RouteRuntime._run_code](./route_runtime.md#_run_code) **直接放弃不动手**，平稳升级交给下一种执行器。
