---
title: harness/route_runtime.py — 多执行器动态路由运行时（--mode route）
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-runtime]
---

# `harness/route_runtime.py` — 多执行器动态路由运行时（`--mode route`）

> **一句话定位**：继承自 [Runtime](./runtime.md#runtime)，实现“**规划器拆子目标 → 路由器选执行方式（`vla / code / stage_vla / gpt`）→ 执行并监测卡死/反复松爪 → 验收子目标或升级换执行器**”的异构协作闭环。

## 上下游关系
- **谁调用它**：[runner.py#run_one](./runner.md#run_one)（当 `mode == "route"` 时实例化并运行）
- **它调用谁**：
  - 父类 [Runtime](./runtime.md#runtime)（复用 `_ask_model`、`_infer`、`_submit`、`budget_exhausted`、`new_request`）
  - [perception.py](./perception.md)（`segment_candidates`、`candidate_images`、`refine_top_center`、`true_view`）
  - [code_skills.py](./code_skills.md)（`CodeSkills`、`holding`、`gripper_width`）
  - [validator.py#validate](./validator.md#validate)（代码技能与 `gpt` 模式的 `move_eef` 均走同一道校验）
  - [models.py](./models.md)（调用 `route_plan / route_pick / route_select / route_agent / route_judge` 提示词）

## 路由主循环流程图

```mermaid
flowchart TD
    S0["step(): 检查停机与预算"] --> S1{"尚未拆子目标?"}
    S1 -->|是| PL["_plan(): VLM 把总指令拆成有序子目标列表"]
    S1 -->|否| CH["_choose(sg): 选执行方式 (及 agent 预算)"]
    CH -->|"r1/r2/r3"| C1["查升级阶梯 ladder_for()<br/>(若夹着物体停下优先交 code 放置)"]
    CH -->|"llm / agent"| C2["问 VLM 选允许列表中的执行器<br/>(越界或超预算直接拒并重问)"]
    C1 --> EX["_execute(executor, sg, budget)"]
    C2 --> EX
    EX -->|vla| EV["_run_vla(): 跑块 + 检卡死(stalled) / 反复抓放(regrasp_loop)"]
    EX -->|code| EC["_run_code(): 深度分割选编号 -> 查避障 -> pick & place -> 截 place_view -> home"]
    EX -->|stage_vla| ES["先 _run_code(stage_only=True) 送到上方 -> 再 _run_vla()"]
    EX -->|gpt| EG["_run_gpt(): 大模型直控 move_eef 最多 gpt_max_calls 次"]
    EV --> LG["ledger.route() 记录尝试归因"]
    EC --> LG
    ES --> LG
    EG --> LG
    LG --> JD{"_judge(): 多子目标问 VLM 验收<br/>(可附 wrist_after_release)"}
    JD -->|done| NX["sg_index += 1 进入下一子目标"]
    JD -->|not_done| S0
```

## 核心配置与路由器种类

### `RouteConfig`
> 路由配置 dataclass（支持 `hash()` 写入 `declaration.json` 防止续跑串配置）：
> - **5 种路由器（`router`）**：
>   - `r1`（VLA 优先）：`pick_place` 阶梯 `vla → code → gpt`
>   - `r2`（代码优先）：`pick_place` 阶梯 `code → vla → gpt`
>   - `r3`（代码靠近+VLA 抓优先）：`pick_place` 阶梯 `stage_vla → code → gpt`
>   - `llm`：由大模型看图与历史尝试在允许列表里选执行器
>   - `agent`：放开碗盘也可试 `code`（抓不下会自动拒），且每次尝试由大模型**自定预算**（`vla` 块数 / `gpt` 调用数），跑完一段后再决定继续还是切换
> - **VLA 卡死止损参数**：`min_chunks=4`、`stall_window=4`、`stall_min_path_m=0.03`（最近 4 块累计路程 `< 3 cm` 判 `stalled`）、`regrasp_limit=3`（反复合爪松爪 3 次判 `regrasp_loop`）。

## 核心方法详解

### `RouteRuntime`

#### `_plan`
> 调模型（`mode="route_plan"`，提示词见 [models.md](./models.md) 的 `PLAN_PROMPT`）看**两路正像图（经 [true_view](./perception.md#true_view) 翻正）+ 总任务指令**，由 VLM 自己把任务拆成有序子目标并打上 6 类类型标签之一，**不是写死正则/关键词匹配**。

- **6 类 `SUBGOAL_TYPES` 标注标准（按物理抓法/操作方式划分）**：

| 类型 (`type`)           | 提示词定义与举例                                                                   | 为什么要单拎出这一类                                  |
| :-------------------- | :------------------------------------------------------------------------- | :------------------------------------------ |
| **`pick_place`**      | 顶部/桶身可直接抓的刚体（`can, box, carton, bottle, jar, sauce, butter, cheese, book`） | 最适合 `code` 从正上方下抓，或 `stage_vla`             |
| **`pick_place_dish`** | 需捏边沿或提手的器皿（`bowl, plate, mug, cup, moka pot, pan`）                         | 宽碗盘通常塞不进 Panda 张开约 7.6 cm 的两指，默认跳过 `code`   |
| **`articulated`**     | 开关/铰接动作（`open/close a drawer, door, microwave; turn a stove/knob`）         | 确定性“上抓下放”完全干不了，路由直接禁用 `code`，只给 `vla / gpt` |
| **`push`**            | 沿桌面推动物体                                                                    | 禁用 `code`，走 `vla / gpt`                     |
| **`arm_motion`**      | 只动夹爪或手臂（不搬物体）                                                              | 不需要策略，直接走 `code`                            |
| **`unknown`**         | 以上都不属于                                                                     | 兜底，走 `gpt / vla`                            |

- **输入 → 输出示例**：输入 `"open the top drawer and put the bowl inside"` + 正像两图，模型返回：
  ```json
  {
    "subgoals": [
      {"id": 1, "type": "articulated", "object": "top drawer", "target": "", "relation": "none", "vla_instruction": "open the top drawer"},
      {"id": 2, "type": "pick_place_dish", "object": "bowl", "target": "top drawer", "relation": "in", "vla_instruction": "put the bowl in the top drawer"}
    ]
  }
  ```
- **格式校验与标错兜底**：
  - `check_plan()` 只校验 `subgoals` 非空、`type` 在 6 个枚举值内（Codex 后端额外用 `ROUTE_SCHEMAS["route_plan"]` 强约束 JSON Schema）、`vla_instruction` 非空；不合法则拒收（`BAD_PLAN` / `BAD_SUBGOAL`）并在同一帧重问。
  - 代码不靠真值纠正模型的语义分类；万一模型把宽碗错标成 `pick_place` 派给了 `code`，后续 [plan_grasp](./perception.md#plan_grasp) 用深度量到放不进两指时会自动返回 `no_clear_grasp` 不动手，平稳切换下一个执行器。

#### `_choose`
> 决定本轮派谁上场：规则路由按 `ladder_for()` 依次升级（若上一轮停下时夹爪正夹着物体 `holding=True`，直接破格切给 `code` 去放置）；`llm`/`agent` 路由调大模型并严格拦截非法执行器（`EXECUTOR_NOT_ALLOWED`）和越界预算（`BUDGET_OUT_OF_RANGE`）。

#### `_localize`
> 渲染 960×960 前视 RGB-D → [segment_candidates](./perception.md#segment_candidates) 分割编号 → [candidate_images](./perception.md#candidate_images) 画总览与放大拼图让 VLM 选号 → 位置完全取深度点，并记账 `ledger.localizations` 与离线真值 `record_truth_boxes()`。

#### `refine_with_wrist`
> 由 [CodeSkills.pick](./code_skills.md#codeskills) 回调，手腕到物体上方后用 256×256 深度二次居中，**零大模型调用**。

#### `submit_move`
> 给 [CodeSkills](./code_skills.md#codeskills) 提供的统一发令口：把代码生成的目标位姿包装成 `move_eef`，完整走 `parse_decision → validate → new_request → _submit`，保证代码技能绝不绕过安全底座。

#### `_run_vla`
> 逐块跑 $\pi_{0.5}$，实时统计末端路程与夹爪释放次数（`releases()`），一旦撞上类似 `init 4` 的原地卡死或反复抓空立刻止损返回 `stalled / regrasp_loop`，把机会让给下一个执行器。

#### `_run_code`
> 定位 → 若 `grasp.clear == False`（会撞邻居或太宽）立刻不动手返回 `no_clear_grasp` → `pick` & `place` → 放完松手截下 `self.place_view` 手腕图再退回 `home` 让出前视视野。

#### `_run_gpt`
> 限制在 `max_calls` 次内，用 `true_view` 让大模型直控 `move_eef` 做小幅纠偏。

#### `_execute`
> 按选定执行器名分发到 `_run_vla`、`_run_code`、`stage_vla`（先 `stage_only=True` 送到上方再交 `_run_vla`）或 `_run_gpt`。

#### `_judge`
> 单子目标任务不浪费调用（没原生成功就是没做完）；多子目标任务才调 VLM（`mode="route_judge"`，若刚跑完 `code.place` 则把 `place_view` 作为第 3 张图 `wrist_after_release` 一起给模型），判 `done` 时写入 `ledger.declarations` 供事后审计。

### `step`
> 串起 `规划 → 选择 → 执行 → 记 routes 表 → 验收推进` 单轮循环。

### `run_episode`
> 复用父类 [Runtime.run_episode](./runtime.md#run_episode) 外层循环，结束时把 `route_config` 与 `subgoals` 补写进 `session_meta`。
