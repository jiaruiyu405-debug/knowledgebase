---
title: harness/contracts.py — 四个契约、白名单与执行边界 Spec
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-base]
---

# `harness/contracts.py` — 四个契约、白名单与执行边界 `Spec`

> **一句话定位**：定义整套系统最底层的“法律条文”——**模型能看哪 7 项观测、每步允许走多远、4 种核心消息结构由谁生成/谁只读、以及如何算防篡改哈希**。改边界数字只改这里，不改校验代码。

## 上下游关系
- **谁调用它**：几乎所有模块（[run_episode.py](../run_episode.md)、[run_matrix.py](../run_matrix.md)、[validator.py](./validator.md)、[executor.py](./executor.md)、[runtime.py](./runtime.md)、[route_runtime.py](./route_runtime.md)、[envs.py](./envs.md)、[policy_manifest.py](../policy_manifest.md)）
- **它调用谁**：无任何内部依赖（纯 Python 标准库 `dataclasses` / `hashlib` / `json`），是整个依赖树的最底层。

## 核心设计：四契约单向所有权

```mermaid
flowchart LR
    EX1["Executor"] -->|"生成(只读给上层)"| OB["1. ObservationBundle<br/>白名单观测快照"]
    OB --> MD["Model / Runtime"]
    MD -->|"生成(不填身份字段)"| DP["2. DecisionProposal<br/>模型建议"]
    DP --> RT["Runtime"]
    RT -->|"分配 request_id + 算 hash"| AR["3. ActionRequest<br/>带身份的逻辑请求"]
    AR --> EX2["Executor"]
    EX2 -->|"执行落盘后生成"| ER["4. ExecutionReceipt<br/>权威回执(summary去真值)"]
```

## 白名单观测（防真值泄漏红线）

### `WHITELIST`
> 严禁物体位姿真值进入模型上下文！整个运行期间允许交给模型的观测严格限定为以下 **7 项**（由 [scan_whitelist](./runtime.md#scan_whitelist) 递归扫描把关）：
- **2 路图像（`IMAGE_KEYS`）**：`agentview_image`（前视 256×256）、`robot0_eye_in_hand_image`（手腕 256×256）
- **5 项本体（`PROPRIO_KEYS`）**：`robot0_joint_pos`、`robot0_joint_vel`、`robot0_eef_pos`、`robot0_eef_quat`、`robot0_gripper_qpos`

## 核心类与函数详解

### `Spec`
> 执行边界与实验开关的唯一配置表（dataclass），支持 `spec.hash()` 生成 16 位配置指纹冻结进 `declaration.json` 和 `ledger.sqlite`。

```python
@dataclass
class Spec:
    # --- 动作物理安全边界（供 validator.py 使用） ---
    base_frame: str = "robot0_base"
    max_segment_distance_m: float = 0.05     # move_eef 单段位移 ≤ 5 cm
    max_segment_rotation_rad: float = 0.35   # move_eef 单段转角 ≤ 0.35 rad
    max_horizon_steps: int = 5               # move_eef 单段最多 5 步
    max_prefix_steps: int = 10               # accept_vla 单块最多执行 10 步前缀
    workspace_min = (-0.6, -0.6, 0.0)        # 工作空间下界
    workspace_max = (0.6, 0.6, 1.4)          # 工作空间上界（给抬高跨过物体留余量）
    controller = "OSC_POSE"; control_hz = 20.0
    pos_scale_m = 0.05; rot_scale_rad = 0.5  # 归一化命令 [-1,1] 到物理量的缩放

    # --- 预算与容错边界（供 runtime.py 使用） ---
    max_control_steps: int = 300             # 控制步总预算
    max_model_calls: int = 40                # 大模型有效调用预算
    max_policy_calls: Optional[int] = None   # 策略调用上限（默认不设）
    max_wall_s: float = 1800.0               # 墙钟上限（扣除接口失败等待）
    max_consecutive_rejections: int = 5      # 连续校验拒绝停机阈值
    model_error_backoff_s: float = 60.0      # 429/5xx 限流退避等待
    max_model_errors: int = 30               # 连续接口失败停机阈值

    # --- 阶段三编排实验开关（我们对照实验新增） ---
    max_skill_chunks: int = 5                # 单次 run_skill 最多连跑 5 块
    require_declare_done: bool = False       # 组 B：切换子目标前必须先调 declare_subgoal_done
    explicit_subgoal_check: bool = False     # 组 C：每段回来必须显式输出 active_subgoal_status
    release_wrist_snapshot: bool = False     # 组 D：chunk 间纯本体检测“松手+抬起”抓拍手腕图
```

### `ObservationBundle`
> 由 [Executor.get_observation](./executor.md#get_observation) 生成。打包 `obs_seq`（快照序号）、`episode_id`、`executor_generation`（执行器代际）、`control_step`、任务指令、`proprio`（5 项本体）和上一段 `last_receipt_summary`。图像数组不放这里，避免 JSON 膨胀。

### `DecisionProposal`
> 由 [parse_decision](./runtime.md#parse_decision) 把模型 JSON 转成结构化建议（`tool`、`expected_obs_seq`、`target`、`horizon_steps`、`reason`）。模型绝不填写 `request_id`、`candidate` 或 `candidate_binding`（后两项由 `Runtime` 在 `accept_vla` 时贴上）。

### `ActionRequest`
> 由 [Runtime.new_request](./runtime.md#new_request) 生成，给建议贴上 `request_id`、`episode_id`、`executor_generation`、`obs_seq` 并调用 `compute_hash()` 计算 `payload_hash`。执行器靠 `(request_id, payload_hash)` 实现**幂等去重与内容防篡改**。

### `ExecutionReceipt`
> 由 [Executor](./executor.md#executor) 生成的权威回执，含 `status`（`COMPLETED / CANCELLED / REJECTED / UNKNOWN / RUNNING`）、`steps_requested`、`steps_executed`、`eef_before`、`eef_after`、`native_success`、`rejection`。
> - 关键方法 `summary()`：返回给大模型的**脱敏公开摘要**，刻意剔除 `native_success`，防止真值泄漏给模型。

### `payload_hash`
> 先调用 `canonical_json`（键排序 + 浮点固定 6 位小数）再算 SHA-256。只要任何字段改了一个小数位，摘要就会变，供 [Executor._precheck](./executor.md#_precheck) 检测重放冲突与篡改。

### `policy_hash`
> 对策略身份字典取 16 位短哈希，供 [Executor.register_candidate](./executor.md#register_candidate) 把候选动作块绑定到具体某个策略服务版本。
