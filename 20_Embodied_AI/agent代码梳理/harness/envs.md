---
title: harness/envs.py — 环境适配器（LiberoEnv 与 FakeEnv）
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-base]
---

# `harness/envs.py` — 环境适配器（`LiberoEnv` 与 `FakeEnv`）

> **一句话定位**：把底层 MuJoCo/LIBERO 仿真包成统一接口（`observe / step / check_success / goal_progress / images`），并提供无 GPU 单元测试专用的 `FakeEnv`。同时解决 **LIBERO-Pro `_task` 指令错配**、**双路图像转 180°**、以及 **RGB-D 渲染切换 EGL 上下文**三个经典大坑。

## 上下游关系
- **谁调用它**：
  - [runner.py#run_one](./runner.md#run_one) — 实例化 `LiberoEnv` 交给 [Executor](./executor.md#executor)
  - [probe_frozen.py](../probe_frozen.md) / [probe_localize.py](../probe_localize.md) — 直接开环境取帧或离线真值
  - [tests/README.md](../tests/README.md) — 用 `FakeEnv` 脱离 MuJoCo 跑回归单测
- **它调用谁**：[IMAGE_KEYS](./contracts.md#whitelist)、[CameraView](./perception.md#cameraview)

## 精简逻辑骨架

```python
class LiberoEnv:
    def __init__(self, suite, task_id, seed, init_index, size=256, settle_steps=10):
        # 1. 打开 LIBERO 离屏仿真，固定 seed 并加载第 init_index 条初态
        self.env = OffScreenRenderEnv(bddl_file_name=bddl, camera_heights=size, camera_widths=size)
        self.obs = self.env.set_init_state(bench.get_task_init_states(task_id)[init_index])
        # 2. 静置 10 步（夹爪张开、速度归零），让掉落物体落稳再交给 Agent
        for _ in range(settle_steps):
            self.env.step([0, 0, 0, 0, 0, 0, -1.0])
        # 3. 避坑！LIBERO-Pro 的 _task 扰动只改 .bddl 内部 (:language ...)，没改文件名；
        #    所以 _task 套件必须调用 read_bddl_language(bddl)，否则发出去的是旧指令！
        self.instruction = read_bddl_language(bddl) if suite.endswith("_task") else task.language
        # 4. 计算初态数组的 sha256 放进 meta，证明配对实验各组起跑线严格一致
        self.meta = {..., "init_state_sha256": sha256(self.init_state)}

    def images(self):
        # 两路 256x256 RGB 旋转 180°（[::-1, ::-1]），与 openpi π0.5 训练预处理约定对齐
        return {k: self.obs[k][::-1, ::-1] for k in IMAGE_KEYS}

    def render_view(self, camera="agentview", size=480):
        # 给 route 模式用：单独用 mujoco.Renderer 渲高分辨率 RGB + 深度 + 机器人自身分割遮罩
        # 关键防坑：渲完必须把 robosuite 自己的 EGL 上下文 make_current() 还回去，否则后续 256 图全变噪点！
        return CameraView(camera, rgb, depth, fovy, cam_pos, cam_mat, robot_mask=robot_mask)
```

## 核心类与方法详解

### `read_bddl_language`
> 正则提取 `.bddl` 文件里的 `(:language ...)` 文本。这是解决 **LIBERO-Pro Task 扰动指令错配** 的关键函数。

### `LiberoEnv`
> 真实 LIBERO 仿真封装，方法严格分为**运行时公开接口**与**离线真值接口**两类：

- **运行时接口**（[Executor](./executor.md#executor) 使用）：
  - `observe()` / `step(action)`：读当前观测 / 执行 1 步 7 维归一化 `OSC_POSE` 命令。
  - `images()`：返回旋转 180° 后的前视与手腕 256×256 RGB（注意：相对真实视角是左右镜像的，因此 `route` 模式给大模型看前会经 [true_view](./perception.md#true_view) 翻回正像）。
  - `check_success()`：环境原生成功裁判（唯一算数的是它）。
  - `goal_progress()`：逐条评估 BDDL 目标谓词真假（如 `in alphabet_soup_1 basket_1_contain_region`），只给执行器写进 `scoring`/`declarations` 表。
  - `render_view(camera, size)`：零步进只读渲染高分辨率 RGB-D 与 `robot_mask`（仅机器人自身几何，不含物体分割真值），封装成 [CameraView](./perception.md#cameraview) 供 [perception.py](./perception.md) 使用。
- **离线真值接口**（方法名全部带 `offline_` 前缀，严禁进模型上下文与技能）：
  - `offline_names()` / `offline_object_box(name)` / `offline_goal_pairs()`：供 [Executor.record_truth_boxes](./executor.md#executor) 和 [probe_localize.py](../probe_localize.md) 离线算 3D 定位误差。

### `FakeEnv`
> 无 MuJoCo 依赖的轻量假环境：每步让末端向动作方向前进一半、支持按步数触发成功、支持注入额外非白名单键用于测试 [scan_whitelist](./runtime.md#scan_whitelist) 防泄漏。
