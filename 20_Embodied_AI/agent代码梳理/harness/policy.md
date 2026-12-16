---
title: harness/policy.py — π0.5 策略服务 WebSocket 客户端
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-client]
---

# `harness/policy.py` — $\pi_{0.5}$ 策略服务 WebSocket 客户端

> **一句话定位**：通过 `openpi` 的 WebSocket 协议连接本地/云端 $\pi_{0.5}$ 推理服务（默认 `127.0.0.1:43861`），把白名单观测打包成策略要求的数据格式，拿回 `(10, 7)` 原生归一化候选动作块（不改任何数值）。

## 上下游关系
- **谁调用它**：
  - [runner.py#run_one](./runner.md#run_one) — 在 `vla / hybrid / orchestrate / scripted / route(含vla)` 模式下创建并最终 `close()`
  - [Runtime._infer](./runtime.md#_infer) — 每需要一块 VLA 动作时调 `policy.infer(images, proprio, instruction)`
  - [policy_manifest.py](../policy_manifest.md) & [probe_frozen.py](../probe_frozen.md) — 校验预处理版本与服务端元数据
- **它调用谁**：无内部模块依赖；动态将环境变量 `HARNESS_OPENPI_CLIENT_SRC` 加入 `sys.path` 导入 `openpi_client`（**刻意不 `pip install`**，防止它的 `numpy<2` 依赖把 `.venv` 里的 `numpy` 降级）。

## 精简逻辑骨架

```python
PREPROCESS_VERSIONS = {
    "libero-v1":         "图像转180度 + resize_with_pad到224x224；state = pos(3) + rotvec(3) + gripper(2)",
    "fault-no-rotate":   "故障对照：忘了转180度（探针用，服务端照常返回(10,7)不报错）",
    "fault-state-order": "故障对照：state 把 rotvec 排在 pos 前（pi05_libero 不读 state，是空实验）",
}

class PolicyClient:
    def element(self, images, proprio, instruction):
        # 1. 把 5 项本体里的位置(3) + 四元数转旋转向量(3) + 夹爪(2) 拼成 8 维 float32 state
        # 2. 两路 256x256 图像（已在 LiberoEnv.images 转过 180°）resize_with_pad 到 224x224
        return {
            "observation/image": view_224,
            "observation/wrist_image": wrist_224,
            "observation/state": state_8d,
            "prompt": instruction,
        }

    def infer(self, images, proprio, instruction):
        # 发 WebSocket 请求，校验返回为 (N, 7) 二维数组，返回 (candidate, elapsed_s)
        out = self.client.infer(self.element(images, proprio, instruction))
        return np.asarray(out["actions"], dtype=float), elapsed
```

## 核心类与方法详解

### `PolicyClient`
> 构造时会自动查询一次 `get_server_metadata()` 写进 `self.identity`，随后由 [Executor.set_policy](./executor.md#executor) 绑定到执行器，用来防中途偷偷换权重。

### `element`
> **策略侧预处理核心**：
> - 画面分辨率从 256×256 经 `resize_with_pad` 变成 224×224（这也是评测声明中必须写清“大模型看 256×256，策略看 224×224 与 8 维 state”的出处）。
> - 四元数经 `scipy` 转成 3 维轴角 `rotvec`，拼出 `8` 维 `observation/state`。

### `infer`
> 同步调用策略推理并计时，返回未经修改的 `(10, 7)` 归一化动作块（前 6 维为 `OSC_POSE` 位姿增量，第 7 维为夹爪 `-1 开 / +1 合`）。注意：若 `serve_policy.py`（43861 端口）未启动，连接会卡住。
