---
title: route 模式执行器与 code 深度抓放全流程精讲
date: 2026-12-18
tags: [embodied-ai, harness, code-walkthrough, route, perception]
---

# `route` 执行方式与 `code` 深度抓放全流程精讲

> **关联模块**：[00_总览与阅读路线](./00_总览与阅读路线.md) · [route_runtime.py](./harness/route_runtime.md) · [perception.py](./harness/perception.md) · [code_skills.py](./harness/code_skills.md) · [envs.py](./harness/envs.md) · [validator.py](./harness/validator.md) · [executor.py](./harness/executor.md)

---

## 一、`route` 模式四种执行方式横向总览

在 [route_runtime.py](./harness/route_runtime.md) 中，四种执行器共用同一套 [validator.py](./harness/validator.md) 和 [executor.py](./harness/executor.md)，但在**谁出动作、用什么感知、怎么止损、花多少成本**上完全不同：

| 执行方式            | 动作谁出                     | 用的感知                                        | 单次典型成本                        | 核心长板                            | 核心短板                             | 默认适用子目标（`ALLOWED`）                                        |
| :-------------- | :----------------------- | :------------------------------------------ | :---------------------------- | :------------------------------ | :------------------------------- | :-------------------------------------------------------- |
| **`vla`**       | $\pi_{0.5}$ 策略           | 224×224 双路 RGB + 8 维本体                      | 0 Token、极快（默认最多 20 块 = 200 步） | 熟布局极快、精细接触强、会开抽屉/抓碗边            | 位置 OOD（`_swap`）易抓空、卡死会死循环        | 除 `arm_motion` 外全适用                                       |
| **`code`**      | 确定性几何轨迹（分段 `move_eef`）   | 960×960 RGB-D + `robot_mask` + 256×256 手腕深度 | 1 次 VLM 选编号、150–200 步、0 策略调用  | **完全免疫位置扰动**、搜索无碰撞转腕角、不可抓则不动手   | 只能从正上方抓刚体（宽 `<7 cm`），做不了抽屉/旋钮/宽碗 | `pick_place`、`arm_motion`（`agent` 路由放开 `pick_place_dish`） |
| **`stage_vla`** | `code` 送爪到位 + `vla` 接手抓取 | 先用 RGB-D 靠近，再交 224×224 RGB 给 $\pi_{0.5}$    | 1 次 VLM 选编号 + 若干块 `vla`       | **破除位置 OOD** + 保留 VLA 精细接触与放置能力 | 需同时启用 `code` 和 `vla`；若定位不准靠近也偏   | `pick_place`（`agent` 路由放开 `pick_place_dish`）              |
| **`gpt`**       | VLM 直接发 `move_eef`       | 256×256 正像双图（`true_view`）+ 本体               | 默认最多 6 次 VLM 调用（~3 cm/次），贵且慢  | 最通用、不挑物体形态，适合最后几厘米兜底纠偏          | 从零做完整抓放需 ~40 次调用，无法打全场           | 除 `arm_motion` 外全适用（`agent` 全放开）                          |

### 四种执行器核心差异速记
1. **`vla`**（[_run_vla](./harness/route_runtime.md#_run_vla)）：给 $\pi_{0.5}$ 加上两道纯本体自动止损线——至少跑满 4 块后最近 4 块累计路程 `< 3 cm` 判 **`stalled`** 退出；夹爪命令从合变开满 3 次判 **`regrasp_loop`** 退出。
2. **`code`**（[_run_code](./harness/route_runtime.md#_run_code)）：把“看图认物体（VLM）”和“3D 几何定位 + 避障转腕 + 分段抓放（确定性代码）”彻底拆开（详见下文实景拆解）。
3. **`stage_vla`**（[_execute](./harness/route_runtime.md#_execute)）：先让 `code` 停在物体顶面上方 6 cm 破除位置 OOD，再原地无缝交回 `vla` 完成精细接触与放置。
4. **`gpt`**（[_run_gpt](./harness/route_runtime.md#_run_gpt)）：限时限次版 `direct` 模式（默认最多 6 次 `move_eef`），只当最后兜底纠偏。*(注：`_choose` 的选项里还有 `give_up`，用于无望时主动停机。)*

---

## 二、`code` 模式全流程实景图解（以 `libero_10` Task 0 抓字母汤入篮为例）

> **一句话分清它与之前模式的区别**：之前（`direct / vla / orchestrate`）都是让神经网络直接猜坐标或吐动作；而 **`code` 模式由深度相机管 3D 几何、VLM 只管看编号认人、确定性控制器管分段走路（全部走同一校验器）**。

### 直观先看图：处理过程与真正发给大模型的两张图

下面三张图是用 `libero_10` Task 0 `init 3` 的真实前视图，通过 [candidate_images()](./harness/perception.md#candidate_images) 生成的实际效果图（注意 `render_view` 渲染的是真实正像，篮子在右侧、标签文字不反）：

#### 图 1：扣掉机器人自身（红罩 `robot_mask`）与桌面（暗色）后留下的 5 个深度候选（绿框）
![扣掉机器人与桌面后的深度分割候选](./assets/mask_vis.png)

#### 图 2：发给大模型的 Image 1（`overview` 总览图：黄框 + 白底黑字编号 `1..5`）
![发给大模型的 overview 总览编号图](./assets/overview.png)

#### 图 3：发给大模型的 Image 2（`closeups` 局部高清放大拼图：`candidate 1..5`）
![发给大模型的 closeups 局部放大拼图](./assets/closeups.png)

---

### 具体例子：5 步逐环节输入、原理与真实输出

假设当前子目标 `sg` 为：`pick_place`，`object = "alphabet soup"`，`target = "basket"`，`relation = "in"`；机械臂停在初始位 `[-0.054, -0.006, 0.685]`、空爪（`held = False`）。

---

#### 第 1 步：渲染前视 RGB-D + 机器人自身遮罩（`render_view`）

* **调用**：`view = ex.env.render_view("agentview", 960)`（见 [envs.py](./harness/envs.md#liberoenv)）
* **视角与分辨率说明**： 
  * `agentview` 是桌前固定的**前视外部相机**（不是机械臂头部）。
  * **分辨率完全可以自己设置**：由 `RouteConfig.view_size = 960` 控制，`render_view(camera, size)` 会自动调大 MuJoCo 离屏画布上限（例如手腕二次校准只传 `256`，点选探针传 `480`，编号模式传 `960`）。前视特意选 `960` 是为了让 `closeups` 里的罐头英文标签清晰可辨，且小物体拥有足够密集的深度点。
  * **不影响 $\pi_{0.5}$ 的 `256×256` 图**：它用独立的 `mujoco.Renderer` 只读当前静止物理帧、不步进仿真，渲完立即把 EGL 上下文还给 robosuite。
* **什么是 `robot_mask`（为什么不算物体真值）**：
  * 它是一张 `960×960` 的**黑白布尔掩码图**：`True` 表示“这个像素拍到的是机器人自己（`robot0_ / gripper0_ / mount0_`）”，`False` 表示“其他一切（桌面、物体、背景）”，**完全不含任何物体标签**。
  * 真机上这是成熟标配模块 **Robot Self-Filter**（拿机器人已知 URDF 模型 + 当前关节角 + 相机标定，把自己投影到画面里抹掉），目的就是防止下一步把白色机械臂或夹爪手指当成桌面物体编上号。
* **这一步的输出**：一个 [CameraView](./harness/perception.md#cameraview) 对象：
  ```text
  CameraView(
    rgb        = (960, 960, 3) uint8   # 高清正像彩图
    depth      = (960, 960)   float32  # 每个像素沿相机光轴到相机的精确距离（米）
    fovy_deg   = 45.0                  # 垂直视场角（内参）
    cam_pos    = [x, y, z]             # 相机世界位置（外参）
    cam_mat    = 3x3 旋转矩阵           # 相机世界姿态（外参）
    robot_mask = (960, 960)   bool     # True = 机器人本体像素
  )
  ```

---

#### 第 2 步：3D 点云反投影、深度分割与事前抓姿体检（`segment_candidates` + `plan_grasp`）

* **调用**：`cands, table_z = segment_candidates(view, eef_pos=...)`（全程纯几何数学，**0 模型调用、0 物体真值**）
* **这正是经典无神经网络的 RGB-D 3D 点云技术**（注意顺序：**深度图在第 1 步相机渲染时就已经直接拿到了**，第 2 步是用深度图反投影出 3D 点云，再用点云来分割物体和算高度/尺寸）：
  1. **像素 → 3D 点云**（中学相似三角形 + 相机外参旋转平移，见 [CameraView._to_world](./harness/perception.md#cameraview)）：
     $$x_{\text{cam}} = \frac{(u - W/2)\cdot d}{f},\quad y_{\text{cam}} = -\frac{(v - H/2)\cdot d}{f},\quad z_{\text{cam}} = -d$$
     `960×960` 画面瞬间变成约 **92 万个带精确米制坐标 $(X, Y, Z)$ 的 3D 点**。
  2. **从点云直接读桌面、物体、高度与长宽**：
     * **桌面高度 `table_z`**：对工作区内所有点的 $Z$ 做 5 mm 分箱直方图，点数最多的那一层就是大桌面；
     * **切分物体（图 1）**：删掉桌面以下（$Z \le \text{table\_z} + 8\text{ mm}$）、删掉深度梯度跳变边界（把紧挨的物体切开）、删掉膨胀 3 像素后的 `robot_mask`，对剩余点做 **8 连通分割** 并编号 `1..5`；
     * **算高度、长宽与中心**：对单个物体的几千个点，取 $Z$ 的 **97% 分位数**作为顶面高 `top_z`（`top_z - table_z` 即物体高度），取 $X, Y$ 的 **5%–95% 分位差**即长宽 `size_cm`，取顶面 1.5 cm 一层的 $(X, Y)$ **中位数**即抓取中心 `top_center`（分位数与中位数天然抗边缘飞点噪声）。
  3. **顺手跑 `plan_grasp()` —— 机械臂动之前的“事前几何体检 + 选转腕角”**：
     * **⚠️ 注意：它不是用来验“有没有夹住”的！**（验夹住是抓完抬起后在第 5 步末尾靠 `grasp_check` 做的。）
     * 因为分割时手头现成有该物体点云 `w[own]` 和其他物体点云 `w[others]`，顺手花几毫秒以 15° 步长试 `0°–165°` 共 12 个夹爪偏航角，用 Panda 实测尺寸干两件事：
       1. **挑最佳转腕角 `yaw_deg`**：检查物体在闭合方向半宽是否 `< 3.6 cm`（张开两指宽 7.6 cm 留余量，帮长条盒如黄油盒转到窄边抓），且下探到抓取高度时手掌与手指扫过区域内邻居点数 `< 20`（帮密集杂物如紧贴橙汁盒的罐头转腕避障）；
       2. **提前打“拒止标签” `clear`**：若 12 个角度全都不满足（如宽大碗盘或被四面围死），标 `clear = False`，供第 4 步直接拒止不动手。
* **这一步的真实输出**（完整列表 `cands`，**留在代码内存**并落盘 `candidates.json`）：
  ```json
  [
    {
      "id": 1,
      "top_center": [-0.0812, -0.1620, 0.5210],
      "box_center": [-0.0805, -0.1615, 0.5210],
      "size_cm": [6.8, 6.9, 10.6],
      "top_z": 0.5210,
      "table_z": 0.4150,
      "pixel_box": [202, 450, 307, 600],
      "grasp": {
        "yaw_deg": 0,
        "half_width_cm": 3.4,
        "hand_hits": 0,
        "finger_hits": 0,
        "clear": true,
        "grasp_z": 0.4910
      }
    },
    {
      "id": 3,
      "box_center": [-0.0080, 0.2710, 0.5980],
      "size_cm": [21.4, 19.8, 18.3],
      "grasp": { "half_width_cm": 9.9, "clear": false }
    }
  ]
  ```

---

#### 第 3 步：数据分流、画编号图并调 VLM 只认编号（`candidate_images` → `route_pick`）

* **关键设计 —— 数据分流**：第 2 步算出的 3D 坐标和避障信息**绝不发给大模型**，全部留在代码内存里；发给大模型的只有：
  1. **图 2（`overview`）+ 图 3（`closeups`）**；
  2. **极简文本 `context.json`**（只有编号和长宽高 `size_cm`）：
     ```json
     {
       "mode": "route_pick",
       "instruction": "put both the alphabet soup and the tomato sauce in the basket",
       "queries": [
         {"id": "object", "description": "alphabet soup"},
         {"id": "target", "description": "basket"}
       ],
       "candidates": [
         {"id": 1, "size_cm": [6.8, 6.9, 10.6]},
         {"id": 2, "size_cm": [6.7, 6.8, 10.5]},
         {"id": 3, "size_cm": [21.4, 19.8, 18.3]},
         {"id": 4, "size_cm": [4.5, 9.2, 3.1]},
         {"id": 5, "size_cm": [4.2, 6.4, 3.3]}
       ]
     }
     ```
* **大模型返回的输出（`decision.json`）**——只做“看图选择题”，一个坐标都不猜：
  ```json
  {
    "choices": [
      {"id": "object", "candidate": 1, "reason": "candidate 1 has blue label with yellow soup letters"},
      {"id": "target", "candidate": 3, "reason": "candidate 3 is the woven basket on the right"}
    ]
  }
  ```

---

#### 第 4 步：回内存查 3D 坐标 + 前置安全拒止闸门（`_localize` → `_run_code`）
2
代码拿着模型报出的编号 `1` 和 `3`，回第 2 步的 `cands` 字典查表：
* **`object`（候选 1）**：取出 `top_center` 与 `grasp`，**在这里正式执行 `plan_grasp` 的拒止闸门**（[route_runtime.py](./harness/route_runtime.md#_run_code)）：
  * 若 `locs["object"]["grasp"]["clear"] == False` → **机械臂一毫米都不动**，立刻返回 `{"ok": False, "reason": "no_clear_grasp"}`，交给路由器换 `vla` 或 `gpt`，防止硬怼把桌面撞乱；
  * 为 `True` 才放行进入第 5 步抓放。
* **`target`（候选 3，篮子）**：改取包围盒中点 `box_center`（防止瞄准篮子单侧高边沿），且**不检查篮子的 `clear`**（篮子抓不起来，但往里放东西没问题）。
* 同时后台静默调 `record_truth_boxes()` 把真值包围盒写进 `ledger.sqlite`，仅供离线算定位误差。

---

#### 第 5 步：确定性分段抓放与事后夹持验收（[CodeSkills](./harness/code_skills.md#codeskills)）

* **⚠️ 深度调用频次说明（不是每个 `step` 都重算深度！）**：
  * 整套抓放（约 150–200 个控制步、30–40 段 `move_eef`）**最多只分析 2 次深度图**：第 1 步前视 `960×960` 深度 1 次 + 下面抓前手腕 `256×256` 深度 1 次（0 次 VLM）。
  * **其余几十段移动全程不看图、不算深度**，只做纯本体位置闭环——每段最多走 4.5 cm、转 0.30 rad，发 `move_eef` 前读一次当前末端坐标 `robot0_eef_pos` 算剩余向量，逐段经 [submit_move](./harness/route_runtime.md#submit_move) 过同一个 `validate()` 和 `Executor.submit()`（连走 3 段实测位移 `< 2 mm` 自动判 `stuck` 退出）。
  * *(边界：这套机制隐含**静态桌面假设**——若抓取途中物体被碰跑几厘米，旧坐标会抓空，靠抓完后的 `grasp_check` 发现没夹住，退回路由器重试或切 `vla`。)*

具体执行三段动作：
1. **`pick(locs["object"])`（抓取）**：
   * **使用偏航角**：取出 `yaw = obj["grasp"]["yaw_deg"]`，把朝下抓取姿态绕 Z 轴旋转 `yaw` 度；
   * `stage`：张爪 → 抬高 → 分多段移到物体顶面上方 10 cm；
   * **`wrist_refine`（第 2 次也是最后一次看深度，0 模型调用）**：此时手腕相机正对物体上方，渲 `256×256` 手腕深度并扣掉夹爪 `robot_mask` 重算中心，仅当与前视偏差 `< 3 cm 水平 / < 2 cm 高度` 时才采信微调居中（防看偏）；
   * `descend` → `close`（合爪 3 段）→ `lift`（上抬 12 cm）；
   * **`grasp_check`（这里才是真正验证“有没有夹住”！）**：读白名单本体 `robot0_gripper_qpos` 算两指宽度 `q0 - q1`，落在 `0.008–0.075 m` 之间才判 `holding = True`（空抓会合死到 `≈0`），并返回高度补偿 `carry = grasp_z - table_z`。
2. **`place(locs["target"], carry)`（放置）**：
   * 移至篮子上方 → 降到 `篮口高度 + carry + 2 cm` → `release` 松手 → `retreat` 上抬 8 cm → **截下手腕俯拍篮内图存为 `self.place_view`**（后续改名 `wrist_after_release` 交给 `_judge` 看篮内验收）。
3. **`home(self.home_pos)`（让出视野）**：
   * 张爪退回开局起手位，避免机械臂挡住前视相机。

#### 附：`plan_grasp`（事前体检）与 `grasp_check`（事后验夹住）4 节点时间线对照

|     顺序      | 所在步骤 / 函数                                                                         | 做什么                                                                  | 机械臂动了吗？ |
| :---------: | :-------------------------------------------------------------------------------- | :------------------------------------------------------------------- | :-----: |
| **1. 算出来**  | 第 2 步 [perception.py](./harness/perception.md#plan_grasp) `segment_candidates()`  | 分割出每个物体时顺手算 `{yaw_deg, clear, ...}` 存入候选字典                           |   没动    |
| **2. 闸门拦截** | 第 4 步 [route_runtime.py](./harness/route_runtime.md#_run_code) `_run_code()`      | 查 `locs["object"]["grasp"]["clear"]`，为 `False` 直接退回 `no_clear_grasp` |   没动    |
| **3. 指导转腕** | 第 5 步开头 [code_skills.py](./harness/code_skills.md#codeskills) `CodeSkills.pick()` | 取出 `yaw_deg` 旋转夹爪朝向再下抓                                               |   开始动   |
| **4. 验夹住**  | 第 5 步末尾 [code_skills.py](./harness/code_skills.md#codeskills) `CodeSkills.pick()` | 抓完抬起后读两指宽度 `holding()`，判是否真夹住                                        |   已抬起   |

---

## 三、为什么这套 `code` 定位与决策比纯大模型可靠得多？

总结成 4 个工程铁三角：
1. **真深度 + 精确标定（几何零幻觉）**：3D 坐标来自深度点云反投影（仿真精度毫米～1 cm 级，真机标定好也在厘米内），根本不是让大模型看 RGB 图盲猜坐标。
2. **分工扬长避短（VLM 只做选择题，不做填空题）**：VLM 看高清放大图认字选编号极准，把三维几何定位完全交给深度点云。
3. **分位数抗噪 + 手腕近距离二次校准**：97% 分位与中位数过滤边缘飞点，飞到物体上方后再用手腕深度精修一次抹平透视误差。
4. **事前碰撞自检拒止**：算出来夹不住或会撞邻居就直接认怂不动手，平稳交棒给 `vla` / `gpt`，避免硬怼破坏桌面现场。
