---
title: harness/route_runtime.py — 多执行器动态路由运行时（--mode route）
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-runtime]
---

# `harness/route_runtime.py` — 多执行器动态路由运行时（`--mode route`）

> **一句话定位**：继承自 [Runtime](./runtime.md#runtime)，实现“**规划器拆子目标 → 路由器选执行方式（`vla / code / stage_vla / gpt`）→ 执行并监测卡死/反复松爪 → 验收子目标或升级换执行器**”的异构协作闭环。

## 全局定位：本质澄清、相比前序模式的优缺点

### 1. 技术本质澄清（与直觉易混的三处边界）
- **不止是“更高清的 `direct`”**：`code` 的本质升级在于 **RGB-D 深度反投影算 3D 坐标 + 语义/几何解耦（VLM 只报编号做选择题）+ `plan_grasp` 自身遮罩与避障偏航角检查**，而非单纯把图放大到 960×960。
- **控制层分工**：[code_skills.py](./code_skills.md) 并不手算 IK 逆解，它只在笛卡尔末端空间做**直线分段插值**（`≤ 4.5 cm / horizon=5`）；[Executor](./executor.md) 每步闭环把误差归一化为 7 维 `OSC_POSE` 命令；真正的“末端位姿 → 关节力矩”由仿真器（robosuite/MuJoCo）内部的 `OSC_POSE`（操作空间控制）完成。
- **动静互补（`code` vs `vla`）**：`code` 与 `stage_vla` 前半段均属**“拍一次照、埋头执行”**的开环快照模式（且手腕二次细化有 `3 cm / 2 cm` 硬过滤，物体中途挪远会被直接丢弃）；而 `vla`（$\pi_{0.5}$）每 10 步（0.5 s）重看当前帧，在**训练分布内的小幅动态挪动**上反而比 `code` 更抗干扰。

### 2. 相较于前面 5 种模式的核心优点
1. **打破单执行器天花板**：`orchestrate` 即使验收满分也救不了 `init 4` 碰撞卡死或位置 `_swap`；`route` 能靠异构工具切换真正救场。
2. **语义与几何解耦破除空间 OOD**：VLM 只认编号、深度几何算 `(x, y, z)` 与无碰撞角度，规避 `direct` 盲猜 3D 和 `vla` 位置掉分。
3. **自带异常止损，告别死磕超时**：`vla` 跑满 4 块后触发 `stalled` / `regrasp_loop` 立即退场；`code` 遇 `no_clear_grasp` 直接 **0 步不动交棒**。
4. **安全底座与归因评测统一**：所有执行器经 `submit_move` 走同一套 `validator` 与 `Executor`；`routes` 表支持 McNemar 检验与完成归因。
5. **比 `hybrid` 省干预**：只在规划、切出和多子目标验收时调大模型，顺风局尽量不打断底层连续执行。

### 3. 自身问题与边界（6 个硬伤）
1. **开环快照抗动态扰动差**：中途人为挪动物体超过 `3 cm`，`refine_with_wrist()` 会当成“看偏”丢弃新位置，导致抓空；需重定位/视觉伺服才能解决。
2. **手工几何原语覆盖窄**：`code` 仅支持正上方夹取刚体，面对宽碗盘、抽屉/旋钮（铰接物体）、推拉、柔性体只能拒止并退回 `vla` / `gpt`。
3. **传感门槛高、Sim-to-Real 落差大**：额外依赖 960×960 对齐 RGB-D、精准标定与 `robot_mask`，真机易受反光/黑体深度空洞与标定误差影响。
4. **启发式阈值脆弱**：硬编码 `carry = 0.05 m`（高/矮物体易卡死或弹飞）、悬停遮挡 `target`、`stalled / regrasp_limit` 在精细慢动作中易误判早退。
5. **不提升底层策略本身**：本质是外挂工具调度器，能力上限仍锁死在现有执行器集合内。
6. **系统复杂度与成本上升**：多了感知、规划、路由、验收等环节；无扰动顺风局仍远不如零成本的 `vla` / `scripted` 划算。

### 4. 五模式横向速查

| 模式 | 空间 OOD（`_swap`） | 动态挪动目标 | 复杂操作（抽屉/碗盘） | 卡死自救 | 工程/传感门槛 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`vla`** | 弱 | **强（0.5 s 闭环）** | **强** | 无 | 最低（双 256 RGB） |
| **`direct` (`gpt`)** | 弱（盲猜 3D） | 弱（太慢） | 弱 | 有但极慢极贵 | 低 |
| **`hybrid`** | 弱 | 中 | 中 | 有但打断频繁 | 中 |
| **`orchestrate`** | 弱 | 强（底层闭环） | 强（底层能力内） | 无（仅重复喊话） | 中（加松手抓拍） |
| **`route`** | **强（`code` 补位）** | **弱（开环快照）** | 依赖切回 `vla` | **强（止损换工具）** | **最高（高分 RGB-D + 标定）** |

> **演进视角**：`route` 是不重训模型条件下最务实的分层工程解法；若要同时攻克动态跟踪、复杂接触与真机泛化，仍需走向 **实时视觉追踪 + VLA RL 后训练 / 残差控制 / 力触觉反馈**。

### 5. 模拟举例：为什么手腕细化卡 `3 cm / 2 cm`，以及中途挪动物体时会发生什么？

- **为什么要设 `3 cm / 2 cm` 硬过滤？** [refine_with_wrist](#refine_with_wrist) 底层调 [refine_top_center](./perception.md#refine_top_center)，属于**无语义的纯深度盲看**（不调 VLM、不看颜色/标签），只在旧坐标周围 **`radius = 4 cm`** 圈里取最高层点云。它只为**防止看串成旁边更高的邻居物体**（如牛奶盒/篮沿），前提是“静态桌面 + 小误差微调”；放宽过滤反而更容易抓错邻居。
- **中途横向挪动罐头的 3 种模拟情况**（假设刚完成前视 `_localize()`，罐头原在 `(0, 0)`，`code.pick()` 正在飞过去）：

| 挪动距离 | `refine_with_wrist()` 表现 | [CodeSkills.pick](./code_skills.md#codeskills) 结果 | 关键说明 |
| :---: | :--- | :--- | :--- |
| **`1.5 cm`** | 扫到新顶面，通过 `< 3 cm` 且 `< 2 cm` 核对 | `recenter` 居中 → **抓成功** | 门槛内的小误差能被救回 |
| **`3.5 cm`** | 在 `4 cm` 圈内**其实已扫到新位置**，但被 `≥ 3 cm` 硬过滤丢弃 | 退回 `(0, 0)` 空抓 → **`grasp_failed`** | 最尴尬的“看见了却不用”，白烧约 80–110 步 |
| **`10 cm`** | 移出 `4 cm` 搜索圈，点数不足返回 **`None`** | 退回 `(0, 0)` 盲抓空气 → **`grasp_failed`** | 若旧坐标 3 cm 内刚好换进来另一个无关物体，会**直接错抓并扔进篮子** |

- **`grasp_failed` 之后会重定位吗？**
  - **规则路由 `r2`（`code → vla → gpt`）**：**不会重跑 `code`**（已记入 `tried`），直接切 `vla`——若新位置在 $\pi_{0.5}$ 训练分布内，0.5 s 闭环视觉反而可能追上；若在 OOD 区域则大概率失败，再切 `gpt`（30 步）往往走不到。
  - **大模型路由 `llm` / `agent`**：代码不禁止重选 `code`，看图发现目标位移后可**再触发一次 `_localize()`** 重定位；但前面空抓已烧掉约 100 步，在 300 步总上限下极易踩超时红线。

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

> **真正运行时的时间线速览（`T0 → T6`）** — 下方方法详情已按此先后顺序排列，不再按 `.py` 定义顺序跳着看：
> ```text
> T0 启动 run_episode() ──▶ 每一轮进 step()：
>  ├─ T1（仅第1轮）_plan()    ：总指令 + 正像图 ──▶ 子目标列表 subgoals
>  ├─ T2（每轮开头）_choose()  ：subgoal + 历史 + holding ──▶ (执行器, 理由, budget)
>  ├─ T3 派活 _execute()       ：清空 place_view，分 4 条支线
>  │    ├─ 支线A _run_vla()    ──▶ 循环 _vla_chunk() + 检 stalled / regrasp_loop
>  │    ├─ 支线B _run_code()   ──▶ B1 _localize() ──▶ B2 拒止闸门 ──▶ B3 refine_with_wrist + submit_move ──▶ 截 place_view + home()
>  │    ├─ 支线C stage_vla     ──▶ 先走 B1→B2→stage()，成功原地接 支线A _run_vla()
>  │    └─ 支线D _run_gpt()    ──▶ 限时限次直发 move_eef
>  ├─ T4 记账与硬停机（step内）：写 ledger.routes；若 native_success / UNKNOWN / 超预算 ──▶ 跳 T6
>  └─ T5 _judge() 验收推进     ：看结果 + place_view ──▶ done 则 sg_index+1，回到 T2
> T6 收尾 run_episode() ──▶ 补写 route_config / subgoals 到账本，交回 runner.py 出报告
> ```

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

## 核心方法详解（按运行时间顺序 `T0 → T6` 排列）

### `RouteRuntime`

### `run_episode`
> **`[T0 启动 & T6 收尾]`** 复用父类 [Runtime.run_episode](./runtime.md#run_episode) 的外层 `while True` 循环；结束时额外把 `route_config`、`route_config_hash` 与 `subgoals` 补写进 `ledger.session_meta`（确保报告和离线脚本能完整回溯本局路由配置）。
> - **输入 → 输出**：接收 `executor / model / policy / RouteConfig`（`__init__` 记下 `down_quat` 和 `home_pos`）→ 不断驱动 [#step](#step) → 退出后把 `stop_reason` 交回 [runner.py](./runner.md#run_one) 重算报告。

### `step`
> **`[T0–T5 单轮调度中枢]`** 驱动整局的单轮状态机，**严格按以下 8 步走一轮**（返回 `stop_reason` 则终止整局，返回 `None` 进入下一轮）：

1. **停机与预算闸门**：检查 `ex.halted` 与 `budget_exhausted()`；
2. **首次规划（T1）**：若 `self.subgoals is None`，调 [#_plan](#_plan) 返回；若 `sg_index >= len(subgoals)`，返回 `"plan_exhausted"`；
3. **选执行器（T2）**：调 [#_choose](#_choose)`(sg)` 得 `(executor, reason, budget)`（若 `llm`/`agent` 选错被拒则返回 `None` 原地重问）；
4. **主动放弃**：若 `executor == "give_up"`，写入 `ledger.routes` 后返回 `"give_up"`；
5. **派活执行（T3）**：记录起点 `cs0, mc0`，调 [#_execute](#_execute)；若 `outcome.get("infra")` 为真则跳过记账直接返回 `None` 重试；
6. **记录归因（T4）**：读取结束本体 `holding / gripper_width`，写入内存 `self.attempts[sg["id"]]` 与数据库 **`ledger.routes`**（含子目标、尝试序数、执行器、路由器、理由、结果、起止控制步与起止调用数、可选 `budget` 与 `trace`）；
7. **硬停机拦截（T4）**：若 `outcome.get("stop")` 非空（`native_success`、预算耗尽或 **`UNKNOWN`**），**立刻返回终止整局，绝不换执行器掩盖**；
8. **验收推进（T5）**：调 [#_judge](#_judge)；判 `done` 则 `self.sg_index += 1` 进入下一个子目标（**回到 T2**）。

#### `_plan`
> **`[T1 · 仅第 1 轮]`** 输入：总任务指令 + 翻正双图 → 输出：`self.subgoals` 有序子目标列表 → 流向 **[T2 `_choose`](#_choose)**。
>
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
> **`[T2 · 每轮开头]`** 输入：当前 `sg` + `tried/attempts` + `holding`（`llm/agent` 另加正像双图与剩余预算）→ 输出：`(executor, reason, budget)` → 若 `give_up` 跳 **T6**，否则流向 **[T3 `_execute`](#_execute)**。
>
> 决定本轮派谁上场，返回 `(executor, reason, budget)`。三类路由共享同一套拆解（[#_plan](#_plan)）、执行与卡死止损（[#_execute](#_execute)）、记账验收（[#_judge](#_judge)）链路，**差异全部集中在 `_choose` 这一步**。

- **1. 规则路由（`r1 / r2 / r3`）—— 零模型调用、3 步静态查表**（固定 `budget=None`，同一子目标下每种执行器最多试一次）：
  1. **接力捷径优先**：若上一轮停下时 `last["holding"] == True`（本体夹爪宽度落在 `0.008–0.075 m`）+ `code` 在可用列表 + `code` 未试过 + 当前为 `pick_place` → 直接破格派 `code` 接手放置（完整过程见文末[补充复盘](#补充复盘规则路由抓起卡死-code-接力放置全流程与工程隐患)）。
  2. **按阶梯 `ladder_for()` 顺选首个未试执行器**（并按 `NEEDS` 依赖表随 `--executors` 自动过滤消融项，如拿掉 `code` 时 `stage_vla` 与 `code` 均被自动剔除）：
     - `pick_place`：`r1` 走 `vla → code → gpt`（赌顺风）；`r2` 走 `code → vla → gpt`（赌 `_swap` 扰动）；`r3` 走 `stage_vla → code → gpt`（赌几何破 OOD + VLA 精抓）。
     - `pick_place_dish / articulated / push`：全部跳过 `code`，走 `vla → gpt`。
     - `arm_motion`：只走 `code`；`unknown`：走 `gpt → vla`。
  3. **阶梯全试完仍未完成** → 返回 `give_up` 结束整局。

- **2. 大模型路由（`--router llm`）—— 看现场动态派活**（`mode="route_select"`，提示词见 [models.md](./models.md) 的 `SELECT_PROMPT`，同样 `budget=None`）：
  - **喂给模型的 6 项现场信息**（规则路由完全不看图也不看预算）：翻正双图（[true_view](./perception.md#true_view)）+ 当前子目标 `sg` + 允许列表 `allowed_for() + ["give_up"]` + 本体与 `gripper_width` + 历次尝试明细 `attempts`（`executor / outcome / steps / holding`）+ 剩余总预算 `remaining`（`control_steps / model_calls`）。
  - **相比规则路由多出的 3 点灵活性**：
    1. **首轮看图直选 & 四执行器全开放**：`pick_place` 的 `ALLOWED` 表同时开放 `vla / code / stage_vla / gpt`（规则 `r1/r2` 阶梯里没有 `stage_vla`），开局即可跳过注定卡死的执行器；
    2. **按死因对症切换 & 提前止损**：能区分 `stalled`、`no_clear_grasp`、`grasp_failed` 选下家；看到剩余步数已救不回时可直接选 `give_up` 止损；
    3. **不硬禁重选，但硬拦越界**：Prompt 仅建议“无进展换人”，代码不锁死次数；但选了 `allowed` 外的执行器会立刻拒收 **`EXECUTOR_NOT_ALLOWED`** 并在当前帧重问。
  - **工程权衡**：每选一次多花 1 次 VLM 调用和墙钟；若看图误判，在纯 `_swap` 套件上可能反而跑不过先验写对的 `r2`，需在 [route_report.md](../route_report.md) 用 `--compare llm:r2` 做配对 McNemar 检验核对净收益。

- **3. 自主预算路由（`--router agent`）—— 选人 + 自定预算 + 短步试探**（`mode="route_agent"`，提示词见 [models.md](./models.md) 的 `AGENT_PROMPT`；与 `llm` 路由相同的上下文与校验流程不再赘述，仅多出 **3 处放权与约束**）：
  1. **放宽 `AGENT_ALLOWED` 白名单**：不再靠经验提前封杀——`pick_place_dish`（碗盘）也允许试 `code / stage_vla`（塞不进两指时交由 [plan_grasp](./perception.md#plan_grasp) 返回 `no_clear_grasp` 自动不动手）；`arm_motion` 也放开 `gpt`。
  2. **大模型自定本次尝试预算 `budget`**：上下文额外附带 `budget_limits`（`vla / stage_vla` 上限 `--vla-max-chunks`，`gpt` 上限 `--gpt-max-calls`）及历史每次给过的 `budget`；模型必须输出整数 `budget`（`code / give_up` 填 `0`），越界立刻拒收 **`BUDGET_OUT_OF_RANGE`** 原地重问。
  3. **短预算试探 + 灵活续用**：无需一上来给满 20 块 `vla`，可先派 5–6 块探路，段末回到 `_choose` 看现场决定**续用同一种**还是**立刻切换**（代价是路由调用更密，常需调高 `--max-calls`）。

- **三档路由器核心差异速查**：

| 对比项 | 规则路由（`r1/r2/r3`） | 大模型路由（`llm`） | 自主预算路由（`agent`） |
| :--- | :--- | :--- | :--- |
| 选人依据 | `type` + `tried` + `holding`（不看图） | 翻正双图 + 历次 `outcome` + 剩余预算 | 同 `llm` + `budget_limits` |
| `pick_place` 选项 | 固定阶梯（各最多 1 次） | `vla / code / stage_vla / gpt` 全开 | 同 `llm`，且碗盘放开 `code / stage_vla` |
| 单次尝试预算 | 写死默认值（`budget=None`） | 写死默认值（`budget=None`） | 模型每次动态分配整数 `budget` |
| 校验拦截码 | 无（纯本地查表，0 Token） | `EXECUTOR_NOT_ALLOWED` | `EXECUTOR_NOT_ALLOWED` / `BUDGET_OUT_OF_RANGE` |

#### `_execute`
> **`[T3 · 统一派活入口]`** 输入：`(executor, sg, budget)` → 前置动作：强制清空 `self.place_view = None`（防上轮残留俯拍图污染本轮验收）→ 分发到下面 **支线 A / B / C / D** → 输出：`outcome` 交回 **[T4 `step()`](#step)**。

- **4 路分发规则**：
  - `vla` → **[支线 A `#_run_vla`](#_run_vla)**`(sg["vla_instruction"], budget)`
  - `code` → **[支线 B `#_run_code`](#_run_code)**`(sg, instruction=总指令)`
  - `stage_vla`（**支线 C**）→ **串行接力**：先调 `_run_code(sg, stage_only=True)`（走 **B1 → B2 → `stage()`**）；若遇 `infra / stop / not ok`（含 `no_clear_grasp` 或定位失败）立刻早退；否则原地无缝调用 `_run_vla(sg["vla_instruction"], budget)`，并把 `stage` 的 `reason / trace / localizations` 挂进返回字典留档。
  - `gpt` → **[支线 D `#_run_gpt`](#_run_gpt)**`(sg, budget)`

#### `_run_vla`
> **`[T3 · 支线 A]`** 输入：`sg["vla_instruction"]` + 块数上限 `budget` → 输出：`outcome`（含 `native_success / stalled / regrasp_loop / chunk_cap / stop`）→ 交回 **[T4 `step()`](#step)**。
>
> 逐块运行 $\pi_{0.5}$（底层经 `_vla_chunk` 推理并提交执行），同时挂上两道**纯白名单本体自动止损线**，彻底告别像 `init 4` 那样撞死 350 步。

- **与父类 `_run_chunk` 的差异**：`_vla_chunk()` 除了提交 `accept_vla` 拿到回执，还会把**实际执行的那几行动作数组 `candidate[:steps]`** 一并返回，专门喂给 `releases(rows, last)` 统计夹爪命令由合（`> 0`）变开（`< 0`）的次数。
- **每块结束后检查 5 种退出条件**（默认上限 `max_chunks = cfg.vla_max_chunks = 20`，`agent` 路由下用传入的 `budget`）：

| 返回 `reason` | 触发条件 | 是否置 `stop`（停整局） |
| :--- | :--- | :---: |
| **`native_success`** | `receipt.native_success == True`（`ok=True`） | 是（胜利停机） |
| **`ex.halt_reason / budget / UNKNOWN`** | 全局预算耗尽或执行器异常 | 是（停整局） |
| **`stalled`** | 已跑满 `min_chunks=4` 块，且最近 `stall_window=4` 块末端累计路程 `< 0.03 m` | 否（退回换执行器） |
| **`regrasp_loop`** | 夹爪命令由合变开累计 `>= regrasp_limit=3` 次 | 否（退回换执行器） |
| **`chunk_cap`** | 用完本次尝试的 `max_chunks` 块仍未完成 | 否（退回换执行器） |

#### `_run_code`
> **`[T3 · 支线 B]`** 输入：`sg` + 当前是否已持物 `held` → 内部依次串起 **[B1 `_localize`](#_localize) → B2 拒止闸门 → B3 `CodeSkills`（回调 [`refine_with_wrist`](#refine_with_wrist) 与 [`submit_move`](#submit_move)）** → 输出：`outcome` + `trace` + 更新后的 `self.place_view` → 交回 **[T4 `step()`](#step)**。
>
> `code` 执行器的完整 6 步流程：**能不抓就不抓、能只放就不重抓、会撞邻居就 0 步放弃**。

1. **双重核验是否已持物**：`held = holding(当前本体) and 上轮 holding`（防止上轮说抓住了但交接时滑落）。
2. **`arm_motion` 捷径**：若子目标类型是纯动夹爪，跳过定位，直接按文本里的 `"close"/"open"` 调 `skills.set_gripper()` 返回。
3. **按需组装 `queries` 并定位（B1）**：
   - 没持物（`not held`）才查 `("object", sg["object"])`；
   - 非 `stage_only` 且有目的地 `sg["target"]` 才查 `("target", sg["target"])`；
   - 调 [#_localize](#_localize) → 若返回 `"infra"` 直接透传重试；若任一角色定位缺失，**0 步不动**返回 `localize_failed:<角色>`。
4. **拒止闸门 `no_clear_grasp`（B2）**：仅在 `not held` 时检查 `locs["object"]["grasp"]["clear"]`；若为 `False`（太宽塞不进两指或任何偏航角都会撞邻居），**机械臂一毫米都不动（0 步）**，直接返回 `{"ok": False, "reason": "no_clear_grasp"}` 交棒给下家。
5. **`stage_only=True` 早退分支**（给 `stage_vla` 支线 C 用）：只调 `skills.stage(locs["object"])` 把张开夹爪送到顶面上方 6 cm 后直接返回。
6. **完整抓放 + 留俯拍图 + 让视野（B3）**：
   - 若 `not held`：调 `skills.pick(locs["object"])` 拿到实测 `carry`（抓取失败则直接返回 `grasp_failed` 或 `stop`）；若 `held` 则跳过 `pick()` 直接沿用默认 `carry = 0.05`；
   - 若没有 `sg["target"]`（纯抓取任务）：返回 `picked`；
   - 调 `skills.place(locs["target"], carry)`；成功后**立刻从手腕相机截下 `self.place_view`**（松手后正俯拍篮内，供 [#_judge](#_judge) 看清），再调 `skills.home(self.home_pos)` 退回起手位清出前视视野。

#### `_localize`
> **`[T3 · B1 · 由 _run_code 调用]`** 输入：`queries` + 960×960 前视 RGB-D → 输出：`locs` 字典（或 `"infra"` / `None`）→ 交回 **[`_run_code` 第 4 步](#_run_code)**。
>
> 渲染 `960×960` 前视 RGB-D → 深度分割出编号候选 → VLM 只看图选编号 → 查表取出深度 3D 坐标（**语义认人与几何算坐标彻底解耦**）。

- **完整 4 步流水线**：
  1. **渲染公开 RGB-D**：调 `env.render_view("agentview", view_size=960)`，拿到高清彩色图、深度图与仅含机械臂本体的 `robot_mask`（零物体真值）。
  2. **深度分割 + 算抓姿**：调 [segment_candidates](./perception.md#segment_candidates) 分出桌面候选 `cands`（每个候选自带 `top_center`、`box_center`、`size_cm` 和 [plan_grasp](./perception.md#plan_grasp) 预先算好的 `grasp`）。
  3. **让 VLM 做选择题**（`mode="route_pick"`，提示词见 [models.md](./models.md) 的 `PICK_PROMPT`）：
     - 若 `cands` 非空，调 [candidate_images](./perception.md#candidate_images) 生成**总览编号图 `overview` + 局部放大拼图 `closeups`**，连同每个候选的 `size_cm` 发给模型；模型只返回 `{"choices": [{"id": "object", "candidate": 1, ...}]}`。
     - 若 `cands` 为空，跳过调模型直接进入映射。
  4. **按角色查表取 3D 中心 + 落盘**：
     - `role == "object"`（要抓的物体）→ 取 **`top_center`**（顶面中心，方便从正上方下抓）；
     - `role == "target"`（放置目的地）→ 取 **`box_center`**（整体包围盒中心，避免篮子提手/边沿把放置点带偏）；
     - 同步写入 `candidates.json`、`localization.json`、`ledger.localizations`，并后台调 `ex.record_truth_boxes()` 记离线真值（仅事后算误差用，返回值不回传）。
- **异常与返回**：接口限流/失败返回 `"infra"`（上层不记尝试直接重来）；某角色没选到合法编号则该项为 `None`（由 [#_run_code](#_run_code) 报 `localize_failed`）。

#### `refine_with_wrist`
> **`[T3 · B3 · pick() 飞抵上方后回调]`** 输入：旧估计坐标 `estimate` + 256×256 手腕 RGB-D → 输出：细化中心 `ref`（或 `None`）→ 返回给 `CodeSkills.pick()` 做 `3 cm / 2 cm` 过滤。
>
> 机械臂飞到物体正上方后，用手腕相机 `256×256` 深度就近再居中一次——**纯本地几何，零大模型调用**。

- **参数与调用**：由 [CodeSkills.pick](./code_skills.md#codeskills) 回调，内部调 [refine_top_center](./perception.md#refine_top_center)（搜索半径 `radius=0.04 m`、桌面参考环 `ring=0.08 m`），自动扣掉手腕画面里的夹爪 `robot_mask`，结果以 `query_id="wrist"` 写入 `ledger.localizations`。
- **与上层配合**：`refine_with_wrist` 只负责算坐标并返回（点太少返回 `None`）；**`3 cm` 水平 / `2 cm` 高度硬过滤**是在 [CodeSkills.pick](./code_skills.md#codeskills) 里做的（原因与挪动模拟见[上文第 5 节](#5-模拟举例为什么手腕细化卡-3-cm-2-cm以及中途挪动物体时会发生什么)）。

#### `submit_move`
> **`[T3 · B3 · 每小段移动时回调]`** 输入：`(pos, quat, gripper, horizon, reason)` → 输出：回执状态字典（`COMPLETED / REJECTED / UNKNOWN / STOP`）→ 返回给 `CodeSkills.move_to()` 决定下一段。
>
> 给 [CodeSkills](./code_skills.md#codeskills) 提供的唯一发令口：强迫代码技能和大模型平起平坐，把每小段目标包装成 `move_eef` 走同一套 `validator` 与 `Executor`。

- **5 步流转**：① 查 `ex.halted` 与 `budget_exhausted()`（撞线返回 `{"status": "STOP", "stop": ...}`）→ ② 打包标准 `move_eef` JSON（含 `expected_obs_seq`、`robot0_base`、`horizon_steps`）→ ③ `parse_decision()` + [validate](./validator.md#validate) 预检（失败直接记拒绝返回 `REJECTED`，耗 0 步）→ ④ `new_request()` 贴 ID/哈希并 `_submit()` → ⑤ 翻译回执为统一字典：

| 返回字典 | 含义 | 上层 `CodeSkills.move_to` 怎么处理 |
| :--- | :--- | :--- |
| `{"status": "COMPLETED"}` | 本段走完 | 重读末端误差，未到则切下一小段（≤4.5 cm） |
| `{"status": "COMPLETED", "stop": "native_success"}` | 这一段里环境原生判成功 | 立即层层返回，整局胜利停机 |
| `{"status": "REJECTED", "rejection": ...}` | 四道校验或执行器拒收 | 中断当前技能并记录拒绝码 |
| `{"status": "UNKNOWN", "stop": "UNKNOWN"}` | 回执丢失/执行器崩溃 | 整局立刻停机，绝不换执行器掩盖 |
| `{"status": "STOP", "stop": ...}` | 全局停机或预算耗尽 | 立即层层退出 |

> 逐控制步归一化公式与 5 步数值演示见 [code_skills.md](./code_skills.md#完整链路move_to-submit_move-executor-闭环执行)。

#### `_run_gpt`
> **`[T3 · 支线 D]`** 输入：`sg["vla_instruction"]` + 翻正双图 + 调用次数上限 `budget` → 输出：`outcome`（`gpt_give_up / UNKNOWN / native_success / gpt_call_cap`）→ 交回 **[T4 `step()`](#step)**。
>
> 限时限次版的 `direct` 模式——把全局指令换成当前子目标指令，最多调用 `max_calls`（默认 `cfg.gpt_max_calls = 6`，`agent` 路由下用传入的 `budget`）次大模型做局部兜底纠偏。

- **与普通 `direct` 模式的 4 处差异**：
  1. **指令聚焦**：`ctx["instruction"] = sg["vla_instruction"]`（只盯当前子目标）。
  2. **正像视角**：图像先经 [true_view](./perception.md#true_view) 水平翻正再发给模型。
  3. **工具收紧**：只允许 `move_eef` 和 `give_up`，返回其他工具直接拒绝 `BAD_TOOL`；所有 `move_eef` 经同一套 [validate](./validator.md#validate) 与 `_submit()` 执行。
  4. **接口失败不扣次**：`_ask_model()` 退避返回 `None` 时直接 `continue`，不递增 `used`。
- **4 种退出结果**：`gpt_give_up`（模型主动放弃）、`UNKNOWN`（置 `stop`）、`native_success`（置 `stop`）、`gpt_call_cap`（用完本次调用上限，未置 `stop`，退回路由器）。

#### `_judge`
> **`[T5 · 验收与推进]`** 输入：`sg` + 本轮 `outcome` 摘要 + 翻正双图 + 可选第 3 张图 `self.place_view` → 输出：`True`（推进 `sg_index += 1`）或 `False` → **回到 [T2 `_choose`](#_choose)** 开始下一轮。
>
> 执行完一次尝试后，决定“当前子目标算不算做完了”（单子目标省钱跳过，多子目标才问 VLM 并做真值记账）。

- **单子目标短路**：若 `len(self.subgoals) == 1`，直接返回 `False`（不调模型）——单目标任务没触发环境原生成功就是没做完。
- **多子目标验收**（`mode="route_judge"`，提示词见 [models.md](./models.md) 的 `JUDGE_PROMPT`）：
  - **喂给模型的输入**：当前两路图 +（若刚刚跑完 `code.place` 则附加第 3 张图 **`wrist_after_release = self.place_view`**，全部经 `true_view()` 翻正）+ `subgoal` + `proprio` + `gripper_width` + 本次 `attempt` 摘要（`executor / reason / steps`）。
  - **记账与审计**：仅当返回 `status == "done"` 时，调用 `ex.ledger.declare(...)` 记录宣布文字与当刻 `ex.goal_progress()` 真值，返回 `True` 推进子目标（供 [route_report.md](../route_report.md) 事后算出精确四格混淆矩阵）。

---

## 四种执行方式单次控制步预算速查

> **总前提**：所有执行器共享整局全局步数上限 `Spec.max_control_steps`（默认 **300 步**，`libero_10` 常用 **400 步**），每执行一块或一小段前都会检查。

| 执行方式 | 规则路由（`r1/r2/r3`）& `llm` 路由 | `agent` 路由（模型自定 `budget`） | 单步/单块粒度 | 常见实际消耗 / 提前退出 |
| :--- | :--- | :--- | :--- | :--- |
| **`vla`** | **最多 200 步**（`20` 块 × `10` 步） | **`budget × 10` 步**（`1..--vla-max-chunks` 块） | 每块最多 `10` 步 | 跑满 4 块（40 步）后触发 `stalled` / `regrasp_loop` 提前退 |
| **`code`** | **无单次步数上限**（仅受全局封顶） | 同左（模型填 `budget=0`） | 每段 `move_eef` 固定 `5` 步（≤4.5 cm） | 完整 `pick+place+home` 实测约 **150–200 步**；拒止不动为 **0 步** |
| **`stage_vla`** | **`stage`（无单独上限）+ `vla`（最多 200 步）** | **`stage`（无单独上限）+ `vla`（`budget × 10` 步）** | 前半 `5` 步/段，后半 `10` 步/块 | `stage` 送至顶面上方约 **30–60 步**，随后接 `vla` |
| **`gpt`** | **最多 30 步**（`6` 次 × `5` 步） | **最多 `budget × 5` 步**（`1..--gpt-max-calls` 次） | 每次调用 `1..5` 步 | 校验拒绝占 1 次调用但耗 **0 步**（`agent` 示例常把上限调至 60） |

> **复刻与深挖建议**：`route` 的高保值核心在于**监控止损 + 异构升级 + 归因评测（`route_runtime` / `route_report`）**以及 **`stage_vla` 破除 OOD 思路**；古典 RGB-D 8 连通分割与手量 Panda 碰撞盒（`perception` / `code_skills`）仅适合作为最小闭环验证工具（如补跑 `libero_10` `init 4` 或 `libero_object_swap` 5 任务），**不建议投入大量精力手调规则阈值**。

---

## 补充复盘：规则路由“抓起卡死 → `code` 接力放置”全流程与工程隐患

### 1. 接力全流程（以 `r1` 跑多物体搬运为例）
1. **第 1 轮 `vla`（无定位）**：`_run_vla` 直接发子指令，抓起罐头但在途中触发 `stalled`（最近 4 块路程 `< 3 cm`）退出；`step()` 测得 `holding=True` 写入 `attempts` 与 `ledger.routes`，`_judge` 判未完成。
2. **第 2 轮触发接力捷径**：`_choose` 命中 `holding=True` 条件，破格切 `code` 接棒。
3. **`_run_code` 只定位 `target`、不重抓**：
   - 二次核实 `held = holding(当前本体) and 上轮 holding`（防中途滑落）；
   - `queries` 跳过 `object`，**只放 `[("target", sg["target"])]`** → 调 `_localize` 渲染 960×960 RGB-D（扣 `robot_mask`）让 VLM 选目的地编号，取 `box_center` 作为目标中心；
   - 跳过 `plan_grasp` 碰撞检查与 `skills.pick()`，直接以默认估算值 `carry = 0.05` 调 [CodeSkills.place](./code_skills.md#codeskills)（保持 `"close"`：`rise` 抬高防撞 → `over` → `lower` 到 `ttop + 0.05 + 0.02` → `release` 松爪 → `retreat` 上抬 8 cm）；
   - 截下俯拍手腕图 `self.place_view`，再调 `skills.home()` 退回起手位让出视野，交 `_judge` 验收推进（若 `release` 时已触发 `native_success` 则直接胜利停机）。

### 2. 两个真实工程隐患与改进方向
- **隐患 1：硬编码 `carry = 0.05 m` 的放置高度风险**
  - **为什么不重跑 `pick()`**：就地松手重抓既可能把物体摔歪/滚走变成 `no_clear_grasp`，又白烧 80–120 步预算与一次定位调用，工程上得不偿失。
  - **实际隐患**：抓**矮扁物体**（真实 `carry ≈ 0.015 m`）松手时底面悬空 `5.5 cm` 落入浅盘易弹飞；抓**高长物体顶部**（真实 `carry ≈ 0.10 m`）最致命——`lower` 还没到目标高度底面就提前顶死台面，触发 `move_to` 判 `stuck` 中断，**走不到 `release` 松手**。
  - **改进思路**：直接从前视深度图估算夹爪正下方非机器人点云最低点得 `carry ≈ eef_pos[2] - z_min`；或在 `lower` 阶段水平已对准但因触底报 `stuck` 时，顺应改为就地 `release` 松手。
- **隐患 2：悬停遮挡 `target` 与主动感知（Active Perception）避坑**
  - **实际隐患**：若 `vla` 卡死时正好把罐头挡在篮子正前方，扣掉 `robot_mask` 后罐头仍可能遮挡篮子，导致 `localize_failed:target` 或中心偏移。
  - **两个实现避坑**：① **绝不能往低处降（如 `z = 0.05` 在桌面以下，或离桌 5 cm 正好挡视线），也绝不能调张爪的 `skills.home()`（会半路扔掉物体）**，必须**保持 `gripper="close"` 向上抬高到安全高位**（如 `home_pos[2]`）清出前视视野；② **不要靠“判断两物体图像是否交叉”触发**（未定位 `target` 前不知道它在哪，存在鸡生蛋死锁）。
  - **推荐改法**：
    1. **事前合并（最优，零额外步数）**：既然 `place()` 第一步本来就要闭爪 `rise`，在 `held == True` 时直接**先闭爪抬高到高位，再调 `_localize(target)`**，一次动作同时完成“让视野”与“安全抬升”；
    2. **事后兜底**：仅在 `localize_failed:target` 或估出 `target` 与当前 `eef_pos` 水平距离过近（如 `< 10 cm`）时，闭爪抬高重试一次定位。
