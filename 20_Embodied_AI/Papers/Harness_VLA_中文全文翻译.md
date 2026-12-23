---
title: "Harness VLA：通过记忆引导的智能体将冻结 VLA 驾驭为可靠的操作原语（中文全文翻译）"
source: "arXiv:2607.08448v5"
authors: "Yixian Zhang*, Huanming Zhang*, Feng Gao, Xiao Li, Zhihao Liu, Yi Nie, Chunyang Zhu, Jiaxing Qiu, Yuchen Yan, Jiyuan Liu, Wenhao Tang, Jiaji Rao, Zhengru Fang, Changxu Wei, Yu Wang, Wenbo Ding†, Chao Yu†"
website: "https://harnessvla.github.io/"
code: "https://github.com/RLinf/RPent"
date: 2026-12-22
translated_date: "2026-12-22"
tags: [embodied-ai, paper-translation, harness-vla, rpent]
---

# Harness VLA：通过记忆引导的智能体将冻结 VLA 驾驭为可靠的操作原语

**原文**：*Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents*（[arXiv:2607.08448v5](https://arxiv.org/abs/2607.08448v5)）

**作者**：Yixian Zhang$^{1,*}$　Huanming Zhang$^{1,*}$　Feng Gao$^{2}$　Xiao Li$^{3}$　Zhihao Liu$^{4}$　Yi Nie$^{1,2}$　Chunyang Zhu$^{5}$　Jiaxing Qiu$^{5}$　Yuchen Yan$^{5}$　Jiyuan Liu$^{7}$　Wenhao Tang$^{1}$　Jiaji Rao$^{1}$　Zhengru Fang$^{6}$　Changxu Wei$^{1}$　Yu Wang$^{1}$　Wenbo Ding$^{1,\dagger}$　Chao Yu$^{1,\dagger}$

1. 清华大学（Tsinghua University）　2. Striding AI　3. 普渡大学（Purdue University）　4. 中国科学院自动化研究所（Institute of Automation, Chinese Academy of Sciences）　5. 无问芯穹（Infinigence AI）　6. 香港科技大学（Hong Kong University of Science and Technology）　7. 中关村学院（Zhongguancun Academy）

$^*$ 共同第一作者。　$^\dagger$ 通讯作者。

**项目主页**：https://harnessvla.github.io/  
**代码仓库**：https://github.com/RLinf/RPent

> **译注**：本译文尽量忠实于 `arXiv:2607.08448v5` 原文逐段翻译；保留关键英文术语、原语名（如 `vla_act`、`move_to`）、基准名、引用编号 `[xx]`、数学符号及 JSON/Prompt 代码块原貌以确保技术准确性。原文摘要与正文对 RoboCasa365 增益存在少量小数表述差异（摘要/第 3.2 节正文写 `27.1` 个百分点或 `57.1%`，表 4 与表 22 写 `57.2%`），译文按原文如实保留。

---

## 摘要（Abstract）

语言条件下的机器人操作既需要精确的富接触（contact-rich）控制，也需要对语言、场景和长程任务进行鲁棒推理。端到端视觉-语言-动作（Vision-Language-Action, VLA）模型能够提供强大的局部视觉运动技能，但它们是在同分布（in-distribution）任务轨迹上训练的，在部署扰动（如语义重指向、目标重绑定、空间布局偏移以及不稳定的局部接触）下往往性能退化。LLM 编程智能体（LLM coding agents）提供了互补的语义与组合推理能力，但纯粹的解析原语（analytic primitives）难以应对不规则抓取、受限放置以及铰接物体（articulated-object）交互。

我们提出了 **Harness VLA**，这是一个记忆增强的智能体框架（memory-augmented agentic framework），它将冻结的 VLA 暴露为一个可重试的富接触原语，并将其与一个规模小且固定的解析原语库相组合，后者用于定位（grounding）、摆位（staging）、搬运（transport）、导航（navigation）与释放（release）。该约束框架（harness）并不扩充技能库，而是从任务专属执行轨迹（task-specific execution traces）、全局成功规则（global success rules）以及失败模型（failure models）中学习这些固定原语的工作范围（operating range）。通过将语义重绑定、非接触执行以及 VLA 重新摆位（re-staging）上移到规划器层，同时将冻结的 VLA 保留用于局部富接触阶段，Harness VLA 在**不进行微调**的情况下将预训练 VLA 扩展到了其原始轨迹分布之外。

在受扰动的桌面操作、家庭厨房操作以及从干净到随机化（clean-to-randomized）的双臂操作基准上，Harness VLA 在 **LIBERO-Pro** 和 **RoboCasa365** 上分别比最强的相关基线提升了 **38.6** 和 **27.1** 个百分点，并在 **RoboTwin C2R** 上达到了 **58.4%**。在双臂 Franka 机器人上的真机演示进一步展示了使用同一个冻结 VLA 实现目标重定向（target redirection）、抓取恢复（grasp recovery）以及新任务组合的能力。代码已开源于 https://github.com/RLinf/RPent。

> **图 1**：**Harness VLA 系统总览。** 给定任务描述、RGB-D 观测与机器人状态，智能体规划器（agentic planner）从一个固定的原语库中选择结构化调用，而不是直接输出底层动作。该原语库将冻结的 VLA 暴露为 `vla_act` 以承担富接触行为，并使用 `move_to`、`rotate` 与 `set_gripper` 等解析原语进行基于感知条件的摆位、搬运、姿态调整与释放。任务专属记忆（Task Specific Memory）保存来自参考种子探索的成功命令轨迹，用于少样本重绑定（few-shot re-grounding）；全局记忆（Global Memory）保存可复用的成功规则与失败模型。右侧面板汇总了基准评测结果，命令条带展示了 VLA 调用与解析控制的交错执行。底部行对比了双臂 Franka 机器人上冻结 VLA 的放篮子行为与 Harness VLA 实现的目标重定向、视觉分拣、抓取恢复以及有序放置。

---

## 1 引言（Introduction）

机器人操作的一个长期目标是构建一个能够跨变化的物体、布局和本体（embodiments）可靠执行自由形式自然语言指令的系统。两种主流范式从相反的方向逼近这一目标：端到端视觉-语言-动作（VLA）模型直接从机器人轨迹中学习富接触视觉运动控制；而 LLM 编程智能体利用语言模型推理来组合显式的感知与控制 API。这两种范式各自都很强大，但都给错误的组件分配了过重的责任：单体 VLA 必须在单一策略内部同时吸收语言绑定、长程组合与底层控制；而编程智能体必须通过手工设计或智能体生成的 API 来实现物理上精细的交互。图 2 可视化了我们的应对方式：使用解析原语穿越部署扰动，并且仅在 VLA 训练分布具有信息量的局部富接触区域内调用它。

端到端 VLA 模型发展迅速，从通用机器人策略 [6, 31] 演进至流匹配（flow-matching）和动作推理架构 [5, 53, 27, 32]。它们的优势在于局部、图像条件的接触控制：抓取不规则物体、以紧公差放置，或者操作那些对于解析控制器而言非常脆弱的固定装置。它们的弱点则在于在其训练轨迹分布之外进行部署。一个在同分布任务轨迹上训练出来的模型或许知道如何抓取牛奶盒或拧开水龙头，但在语义目标被重定向、目标谓词被重绑定、物体布局发生偏移或需要把短技能组合成更长流程时，却可能会失败。在此类部署扰动下，即使指令或场景绑定已经改变，该策略仍可能重复某种熟悉的训练期行为 [31, 53, 65]；单次不稳定的接触失败也可能让整条单体 rollout 彻底脱轨。

LLM 编程智能体与约束框架（harnesses）提供了互补的语义与组合推理能力。Code as Policies 和 ProgPrompt 等系统在精心策划的感知与控制 API 之上合成可执行程序 [36, 59]，近期的多模态或智能体变体则通过更丰富的感知、工具使用、反馈以及持久执行状态扩展了这一思路 [21, 56, 15, 75]。更广泛地说，编程智能体约束框架将模型输出包裹在带有工具接口、记忆、验证器、执行循环和反馈通道的结构化运行时中，使智能体能够修正决策、将成功轨迹或失败诊断写回记忆，并在统一控制面下编排异构工具 [67, 71, 68, 47]。然而在机器人操作中，扩展此类系统往往仍意味着不断扩充原语或技能库，而纯粹的解析原语——确定性的运动学或基于模型的控制器，如 IK 搬运、腕部旋转、底盘运动、夹爪开合和释放——仍然不适用于不规则抓取、受限放置和铰接物体操作。

Harness VLA 将这一编程智能体约束框架视角实例化到机器人操作领域：保持原语库固定且精简，让智能体学习如何编排它。规划器将解析原语组合用于非接触结构，例如目标绑定（target grounding）、自由空间搬运、姿态调整、移动摆位、失败后的重新摆位以及释放。对于富接触阶段，它通过单一的学习型原语 `vla_act` 调用冻结的 VLA。这将 VLA 从一个单体轨迹策略转换为可复用的接触专家，从而在不进行微调或部署期原语扩展的情况下将其泛化至原始轨迹分布之外的任务。

> **图 2**：**原语组合将冻结的 VLA 扩展到其轨迹分布之外。** 部署扰动将可能的任务配置扩展到了冻结 VLA 所覆盖的同分布轨迹之外。直接运行 VLA rollout 可能会试图跨越受扰动空间，并在到达目标前失败。Harness VLA 转而将任务分解为局部富接触 VLA 调用与解析原语控制：解析原语感知当前目标、重绑定任务关联，并将机器人移动到与 VLA 兼容的局部区域之间；而 `vla_act` 仅在这些区域内的富接触阶段被调用。

关键不仅在于暴露 `vla_act`，更在于学习**何时以及如何使用它**。Harness VLA 将 VLA 执行视为一次可重试的局部尝试：规划器可以将机器人摆位到有利的局部观测中，调用 VLA，检查接触结果，并在需要时重新摆位。两个记忆模块在智能体约束框架内支持这一过程 [67, 71, 64]：任务专属轨迹存储成功的原语组合以用于少样本重绑定，而全局记忆存储可复用的成功规则与失败模型。该框架不去添加更多技能，而是教会规划器每个固定原语的工作范围：哪些子问题应以解析方式处理，何时适合调用 `vla_act`，以及失败的接触尝试应如何重新摆位。我们的核心贡献如下：

- **一个将冻结 VLA 用作原语的记忆增强智能体框架。** Harness VLA 将 `vla_act` 与固定的解析原语组合起来，在不微调 VLA 且不在部署期扩充原语词汇表的前提下，将预训练 VLA 从局部富接触控制扩展至长程、受扰动的操作任务。
- **一项解释为何当规划器学会如何使用时，小型固定原语库即足够的实证分析。** 重复的、由规划器摆位的调用可以重塑脆弱的 VLA 尝试，而解析原语则解决了每个富接触阶段周围的大部分非接触结构。
- **在标准及受扰动桌面操作、家庭厨房操作以及从干净到随机化迁移上的强劲基准结果。** Harness VLA 保持了有竞争力的标准 LIBERO 性能，在 LIBERO-Pro 和 RoboCasa365 上分别超越最强相关基线 38.6 和 27.1 个百分点，并在 RoboTwin C2R 上达到 58.4%。我们进一步在双臂 Franka 机器人上开展了真机实验，以展示 Harness VLA 的工作机制。

---

## 2 Harness VLA 框架（The Harness VLA Framework）

我们面向语言条件操作的智能体框架遵循图 1 所示的系统视图。任务描述、RGB-D 观测和机器人状态被输入智能体规划器（agentic planner），规划器在一个固定原语库上进行推理，并从任务专属记忆（Task Specific Memory）和全局记忆（Global Memory）中检索上下文。智能体约束框架（第 2.2 节）通过 JSON 序列化的原语接口将该规划器与仿真器耦合，驱动基于回合制的执行循环，并将成功的探索轨迹写入任务专属记忆，同时将泛化后的启发式知识提交到全局记忆。原语库（第 2.3 节）定义了规划器唯一允许调用的操作：一小组解析原语，外加一个在结构上特殊的 VLA 原语——它封装了用于富接触交互的预训练视觉运动策略。第 2.1 节首先形式化任务定义及构建上述组件所依赖的迭代执行循环。

### 2.1 问题形式化与智能体执行循环（Problem Formulation and Agentic Execution Loop）

**任务设定。** 我们考虑在由刚体物理引擎（例如基于 Robosuite 的 MuJoCo）驱动的环境 $\mathcal{E}$ 中进行语言条件的机器人操作。在每个时间步 $t$，环境暴露一个多模态观测元组 $o_t = (I_t^{\text{rgb}}, I_t^{\text{d}}, q_t)$，包含智能体视角（agent-view）RGB 图像 $I_t^{\text{rgb}}$、配准的度量深度图（co-aligned metric depth map）$I_t^{\text{d}}$ 以及机器人本体感觉状态 $q_t$（拼接了末端执行器位姿和夹爪状态）。一个任务由自然语言描述 $\ell$ 以及二元完成谓词（binary completion predicate）$\mathcal{G}$ 定义；$\mathcal{G}$ 仅在回合终止时作为稀疏成功信号暴露。

**智能体执行循环。** 如图 1 的 rollout 条带所示，一次任务 rollout 被形式化为高层智能体规划器 $\Pi$ 与底层物理引擎之间自回归的、回合制（turn-based）的交互。我们不再将视觉运动策略视为一个独立的层级，而是将所有底层控制机制——包括冻结的预训练 VLA $f_\theta$ 和所有确定性操作空间控制器——统一纳入一个预定义的原语库 $\mathcal{P}$ 中。

在每个执行回合 $t$，规划器 $\Pi$ 处理当前多模态观测 $o_t$、任务描述 $\ell$，以及从任务专属记忆与全局记忆中检索到的上下文。作为唯一的认知编排器，$\Pi$ 为所选原语 $c_t \in \mathcal{P}$ 发出一条结构化 JSON 调用。物理引擎直接接收该调用，并在仿真器中执行相应的物理运动，直到满足该原语的内部后置条件（internal post-condition）。原语终止后，引擎返回下一个观测 $o_{t+1}$ 以及更新后的机器人状态 $q_{t+1}$。该“环境—规划器”循环持续迭代，直到目标谓词 $\mathcal{G}$ 得到满足或最大步数预算耗尽。

### 2.2 Harness VLA 架构（The Harness VLA Architecture）

受近期编程智能体通过受约束的“执行—反馈”循环使模型决策可执行的启发 [67, 71, 68]，Harness VLA 将机器人操作封装为同样的 REPL 风格形式。该约束框架（harness）是规划器与环境之间的运行时契约：它暴露原语模式（schemas），将决策序列化为 JSON 命令，执行原语，刷新 RGB-D 和本体感觉观测，记录轨迹，检索任务专属记忆与全局记忆，强制执行重置（reset）与预算策略，并通过基准谓词检查进度 [47]。附录 A 详述了 REPL 协议，附录 E 规定了智能体提示词（prompts）。

由于该约束框架将所有精细执行委派给了原语库，智能体规划器 $\Pi$ 得以完全专注于组合推理。为此，它高度依赖多模态观测通道：RGB 图像支持定性的场景推理（例如杂乱程度、语义身份），而配准的深度图与本体感觉则为精确定位提供度量空间数据。

我们将智能体在该约束框架内的生命周期划分为两个截然不同的阶段：**自举探索阶段（exploratory bootstrapping phase）**和**严格的部署评测阶段（rigorous deployment evaluation phase）**。

**自举探索阶段（Exploratory Bootstrapping Phase）。** 在任务的一个参考实例上运行时，智能体自主与环境交互以发现可行的解决方案。在此阶段，规划器 $\Pi$ 独家获准访问 `reset` 原语，并在宽松的墙钟时间预算下运行。由于原语词汇表是固定的，探索完全聚焦于迭代组合：发现学习型 VLA 原语与确定性解析原语的优化编排方式。规划器 $\Pi$ 反复尝试不同的摆位顺序、预接触位姿、`vla_act` 调用时机以及早停终止阈值。它观察每次原语调用的物理效果，并在失败后修正路径。

成功完成任务后，智能体系统地将其经验抽象到图 1 所示的两个记忆模块中。首先，经过验证的原语调用序列被序列化为 JSONL 格式。该文件显式记录了逐步成功的原语调用，并通过将具体空间坐标替换为符号化的感知查询来对其进行参数化，从而使该序列能够跨不同的空间布局复用。这条参数化的 JSONL 轨迹被存储在任务专属记忆中，作为后续泛化测试的结构先验。其次，智能体从探索过程中提炼出泛化启发式知识，并将其提交到持久化的全局记忆中。这个共享仓库显式汇集了成功规则（例如利用完整任务指令的最优提示策略），同时记录了关键失败模型（包括空抓执行和假成功检测的识别）。这种汇总确保了规划器在不同任务中避免重蹈历史覆辙。

**部署评测阶段（Deployment Evaluation Phase）。** 在面对未见过的环境变化（包括位置交换、指令重定向以及跨多个初始状态种子的测试）进行正式评测期间，约束框架会施加严格的执行制度：`reset` 原语被完全禁用，运行步数预算大幅缩短。为了求解受扰动任务，规划器 $\Pi$ 从任务专属记忆中检索预先计算好的 JSONL 轨迹，并利用实时 RGB-D 观测对其动态重绑定。通过参考全局记忆中积累的成功规则与失败模型，智能体确定性地执行轨迹。这一严格阶段所取得的成绩直接构成了我们报告的基准结果，验证了 Harness VLA 框架的整体有效性。

### 2.3 统一原语接口（Unified Primitive Interface）

> **表 1**：**原语词汇表。** 全文使用相同的原语名称；RoboCasa365 额外使用移动底盘原语以支持厨房尺度的摆位。

| 原语（Primitive）  | 类型（Type）        | 作用（Role）                                     |
| :------------- | :-------------- | :------------------------------------------- |
| `move_to`      | 复合（Composite）   | 使用环境内置求解器将末端执行器移动至世界系笛卡尔目标位置。                |
| `move_pose`    | 复合（Composite）   | 在协同变化位姿变量（如俯仰角 pitch）的同时移动末端执行器，适用于可达性受限的配置。 |
| `rotate_wrist` | 原子（Atomic）      | 保持当前空间位置不变，施加腕部偏航角（wrist-yaw）设定点。            |
| `rotate_pitch` | 原子（Atomic）      | 保持当前空间位置不变，施加腕部俯仰角（wrist-pitch）设定点。          |
| `set_gripper`  | 原子（Atomic）      | 将夹爪驱动至张开或闭合设定点，持续固定步数。                       |
| `release`      | 原子（Atomic）      | 在释放后置条件下张开夹爪。                                |
| `vla_act`      | VLA             | 以短爆发（short bursts）方式执行冻结的 VLA，用于局部富接触交互。     |
| `navigate_to`  | 复合（RoboCasa365） | 将移动底盘驱动至世界系位置，用于厨房尺度的摆位。                     |
| `move_base`    | 原子（RoboCasa365） | 施加开环局部底盘速度设定点，用于精细重定位。                       |

原语库 $\mathcal{P}$ 是暴露给规划器的唯一动作接口。每个原语通过单个 JSON 对象调用，在环境内部执行直至满足内部后置条件，随后连同刷新后的观测一起交回控制权。本小节末尾展示了 JSON 调用示例。因此，规划器从不直接发出底层力矩、关节目标或动作块（action chunks）；它而是选择一个原语，并从语言、RGB-D 观测、本体感觉和记忆中绑定其参数。

我们将 $\mathcal{P}$ 组织为两个操作族。**解析原语（analytic primitives）**是从机器人运动学指定的确定性、基于模型的控制器，无需训练数据。它们进一步分为**复合原语**（接收世界系空间目标并运行内置求解器协调多个自由度）和**原子原语**（将腕部姿态、夹爪状态或底盘速度等单一内在通道驱动至参数化设定点）。**VLA 原语** `vla_act` 是一种学习型策略调用，它将提示词和实时相机画面映射为用于局部富接触行为的动作块。探索用的 `reset` 工具仅在自举阶段使用，不计入操作原语。

表 1 给出了全文使用的原语词汇表。共享操作接口包含六个解析原语和一个 VLA 原语；RoboCasa365 额外使用两个移动底盘原语 `navigate_to` 和 `move_base` 来完成厨房尺度的摆位。RoboTwin 双臂执行的细节见附录 B。关键在于，原语词汇表在评测前即已固定；规划器不能在部署期发明新原语。

下面的紧凑 JSON 契约展示了共享接口；附录 B 使用相同的原语名称给出了基准相关的可用性与实现说明。

```json
{"action": "move_to", "xyz": [<x>,<y>,<z>], ...}
{"action": "move_pose", "xyz": [<x>,<y>,<z>], "pose": <orientation>, ...}
{"action": "rotate_wrist","target_yaw": <float>, ...}
{"action": "rotate_pitch","target_pitch": <float>, ...}
{"action": "set_gripper", "gripper": <open|close>, ...}
{"action": "release", ...}
{"action": "navigate_to", "xy": [<x>,<y>], ...}
{"action": "move_base", "forward": <float>, "lateral": <float>, "turn": <float>, ...}
{"action": "vla_act", "prompt": <str>, "max_chunks": <int>,
 "stop": <predicate>}
```

**VLA 支撑的接触原语（VLA-backed contact primitive）。** `vla_act` 是用于富接触交互的学习型原语。在各个基准上，`vla_act` 覆盖了抓取、受限放置、固定装置致动、按按钮、抽屉或门操作、插入以及特定于本体的接触行为。规划器提供任务条件的提示词与早停谓词 $\tau$。随后，冻结的 VLA $f_\theta$ 会持续发出动作块，直到满足 $\tau$ 或耗尽动作块预算（chunk budget）。这使得 VLA 始终作为局部接触专家，而语义绑定、空间重绑定、导航、重新摆位和长程组合则保留在规划器控制之下。

---

## 3 实验

我们将实验研究组织为两种部署设定和三项机制分析。在少样本（few-shot）设定下，Harness VLA 遵循第 2.2 节中基于记忆的工作流：智能体在一个参考种子上执行任务级自举探索，将成功的原语轨迹存入任务专属记忆（Task Specific Memory），并在新种子或扰动下对该轨迹进行重定位。在零样本（zero-shot）设定下，智能体必须在无法检索目标设定的任务专属记忆或全局记忆（Global Memory）的情况下完成任务，以检验在线规划器推理与冻结原语接口在缺少任务专属约束框架（harness）记忆时的泛化边界。第 3.1 节介绍实验配置，第 3.2 节展示少样本与零样本基准性能，第 3.3 节分析性能增益背后的机制。此外，我们还评估了以 GPT-6 Astra 作为规划器骨干的 Harness VLA；相关结果见附录 H。

### 3.1 实验设置

我们在四个基准家族上评估 Harness VLA。桌面操作套件为 LIBERO [38] 和 LIBERO-Pro [79]；家庭场景与双臂操作套件分别为 RoboCasa365 [46] 和 RoboTwin C2R [44]。各基准具体的任务划分与种子协议见附录 C，此处聚焦于主要实验结果。在所有评估中，规划器均在相同的冻结原语词表 $\mathcal{P}$（第 2.3 节）上运行，且部署阶段不允许引入新原语。VLA 原语在保持统一 `vla_act` 接口的同时，针对不同基准实例化为特定的冻结策略：在 LIBERO 和 LIBERO-Pro 上使用 RLinf 发布的 `pi05_libero130_fullshot` $\pi_{0.5}$-SFT 检查点，记为 $\pi_{\mathrm{RLinf}}$ [73]；在 RoboCasa365 上使用冻结的 RLDX-1 RoboCasa 检查点 [30]；在 RoboTwin C2R 上使用我们后训练得到的 LingBot-VLA 检查点 [70]。在下文表格中，Harness VLA (Codex) 和 Harness VLA (CC) 分别表示使用 Codex 和 Claude Code 规划器实例化的同一约束框架（harness）；CC 为 Claude Code（CC）的缩写。$\pi_{\mathrm{RLinf}}$、RLDX-1 和 LingBot-VLA 行分别作为各自对应基准上的直接冻结 VLA 基线。VLA 实例化的详细信息见附录 D。

### 3.2 总体基准性能

#### 使用任务专属记忆的少样本评估

我们首先在任务级自举探索填充了任务专属记忆（Task Specific Memory）后评估 Harness VLA。该设定检验约束框架（harness）能否复用在参考种子上发现的原语组织结构，同时从当前观测中重定位所有空间参数。我们评估这一基于记忆的执行方式是否能够在标准 LIBERO 上保持出色的分布内操作性能，在 LIBERO-Pro 的指令重定向（T）与位置交换（S）扰动下保持鲁棒性，并将同一原语接口扩展至 RoboCasa365 的家庭厨房操作任务。

**标准 LIBERO。** 表 2 报告了四个标准 LIBERO 套件上的结果。Harness VLA (CC) 取得了 **96.0%**（384/400）的综合成功率，其中在 Object 上达到 100.0%，在 LIBERO-10 上达到 93.0%。与 `vla_act` 内部使用的冻结 $\pi_{\mathrm{RLinf}}$ 检查点（综合成功率 95.3%）相比，Harness VLA 不仅保持了具有竞争力的标准套件性能，同时还通过可控的原语接口暴露了同一策略，以用于下文的扰动评估。

**表 2**：标准 LIBERO 上的成功率（%）。$\pi_{\mathrm{RLinf}}$ [73] 与 Harness VLA (CC) 由我们在每个套件 100 次试验（10 个任务 $\times$ 10 个种子）上评估得出。Harness VLA 在 `vla_act` 内部使用同一 RLinf 发布的 `pi05_libero130_fullshot` $\pi_{0.5}$-SFT 检查点。加粗标示每个套件列或总体列中的最佳方法。

| 方法 | Spatial | Object | Goal | LIBERO-10 | Overall |
| --- | --- | --- | --- | --- | --- |
| OpenVLA [31] | 84.7 | 88.4 | 79.2 | 53.7 | 76.5 |
| NORA [27] | 85.6 | 89.4 | 80.0 | 63.0 | 79.5 |
| $\pi_{0}$ [5] | 96.8 | 98.8 | 95.8 | 85.2 | 94.2 |
| $\pi_{\mathrm{RLinf}}$ | **99.0** | 96.0 | 97.0 | 89.0 | 95.3 |
| AtomVLA [60] | 96.4 | 99.6 | **97.6** | 94.4 | **97.0** |
| Harness VLA (CC) | 97.0 | **100.0** | 94.0 | 93.0 | 96.0 |

**表 3**：LIBERO-Pro 在 Spatial、Object、Goal 和 LIBERO-10 上于指令重定向（T）与位置交换（S）扰动下的汇总成功率（%）。每个单元格汇总了 100 次试验（10 个任务 $\times$ 10 个种子）；“/” 表示对应单元格不可用或未报告。Cap-X 和 RATS 仅报告了六个非 LIBERO-10 单元格，因此其 Overall 值仅对已报告单元格求平均。$\pi_{\mathrm{RLinf}}$ 和 Harness VLA 由我们使用 RLinf 发布的 `pi05_libero130_fullshot` $\pi_{0.5}$-SFT 检查点 [73] 评估得出；Harness VLA 通过 `vla_act` 原语暴露该冻结检查点。加粗标示每个评估单元格或总体列中的最佳已报告方法。*（注：原文表格文本未包含加粗标记，此处按原文保留。）*

| 方法 | Spat-T | Spat-S | Obj-T | Obj-S | Goal-T | Goal-S | L10-T | L10-S | Overall |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OpenVLA [31] | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| $\pi_{0}$ [5] | 0.0 | 0.0 | 0.0 | 2.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.3 |
| $\pi_{0.5}$ [53] | 1.0 | 20.0 | 1.0 | 17.0 | 2.0 | 38.0 | 1.0 | 8.0 | 11.0 |
| MolmoAct [32] | 0.0 | 0.0 | 0.0 | 6.0 | 0.0 | 0.0 | 6.0 | 0.0 | 1.5 |
| NORA [27] | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| X-VLA [78] | 0.0 | 0.0 | 8.0 | 2.0 | 9.0 | 1.0 | 10.0 | 0.0 | 3.8 |
| AtomVLA [60] | 1.0 | 16.0 | 0.0 | 10.0 | 11.0 | 2.0 | 9.0 | 1.0 | 6.3 |
| Cap-X [15] | 14.0 | 12.0 | 18.0 | 22.0 | 17.0 | 26.0 | / | / | 18.2 |
| RATS [75] | 31.0 | 29.0 | 63.0 | 61.0 | 36.0 | 43.0 | / | / | 43.8 |
| $\pi_{\mathrm{RLinf}}$ | 42.0 | 59.0 | 71.0 | 78.0 | 45.0 | 42.0 | 49.0 | 14.0 | 50.0 |
| Harness VLA (Codex) | 81.0 | 69.0 | 94.0 | 91.0 | 75.0 | 66.0 | 52.0 | 49.0 | 72.1 |
| Harness VLA (CC) | 94.0 | 80.0 | 88.0 | 90.0 | 87.0 | 87.0 | 71.0 | 62.0 | 82.4 |

**LIBERO-Pro。** 表 3 报告了 LIBERO-Pro 在 Spatial、Object、Goal 和 LIBERO-10 上于指令重定向（T）与位置交换（S）扰动下的汇总结果。现有的端到端 VLA 模型在这些分布偏移下性能急剧退化，此前已报告的最强基线 RATS 在其报告的单元格上的综合成功率为 43.8%。Harness VLA 使用 Codex 达到了 72.1%，使用 CC 达到了 82.4%，在核心对比中较 RATS 提升了 38.6 个百分点。在我们的评估协议下，直接运行的 $\pi_{\mathrm{RLinf}}$ 基线综合成功率为 50.0%，这表明性能增益并非仅仅来自冻结的 VLA 骨干。在指令重定向和位置交换两类设定上的普遍提升表明，少样本约束框架（harness）已在固定原语库上学会了可复用的分工机制：规划器负责对目标进行重绑定，使用解析原语重新摆位场景并处理非接触执行，且仅在局部富接触操作阶段调用 VLA。

**RoboCasa365。** RoboCasa365 将评估范围从桌面操作扩展到包含移动摆位、铰接装置和更长复合流程的家庭厨房任务。表 4 将 Harness VLA 与此前 RoboCasa365 论文报告的结果以及用于核心对比的 RLDX-1 基线进行了比较。RLDX-1 的综合成功率为 30.0%，而 Harness VLA 使用 Codex 达到 57.1%，使用 CC 达到 48.6%；因此 Codex 实例化版本较 RLDX-1 提升了 27.1 个百分点*（注：原文此处正文为 57.1% 和 48.6%，而表 4 中对应值为 57.2% 和 48.8%，此处按原文原样保留，未作静默修改）*。这些增益与预期的任务分解一致：规划器负责导航、摆位以及局部失败后的重新摆位，而冻结的 VLA 则继续作为局部富接触原语使用。

**表 4**：RoboCasa365 成功率（%）。分隔线上方的基线行为对应此前论文在 Atomic-Seen、Composite-Seen 和 Composite-Unseen 上报告的结果，其中 RLDX-1 在我们的协议下作为直接冻结 VLA 基线进行评估。Harness VLA 仅使用一个参考种子进行自举探索；报告的评估结果在全部三个划分中每个任务使用五个留出种子 $s_{1}$–$s_{5}$，总计 250 次 rollout。加粗标示每个划分中的最佳方法。

| 方法 | Atomic-Seen | Composite-Seen | Composite-Unseen | Overall |
| --- | --- | --- | --- | --- |
| RLDX-1 [30] | 60.0 | 21.3 | 5.0 | 30.0 |
| WorldDreamer [66] | 66.3 | 26.7 | 9.0 | 35.3 |
| $\pi_{0.5}$ [53] | 39.6 | 7.1 | 1.2 | 16.9 |
| $\pi_{0}$ [5] | 34.6 | 6.1 | 1.1 | 14.8 |
| Harness VLA (Codex) | **92.2** | **61.3** | 13.8 | **57.2** |
| Harness VLA (CC) | 80.0 | 47.5 | **15.0** | 48.8 |

#### 无自举约束框架记忆的零样本评估

**LIBERO-Pro Goal。** 为了将在线规划器推理与自举探索获得的约束框架（harness）记忆区分开来，我们在严格的零样本设定下评估 LIBERO-Pro Goal，在此设定下智能体不检索目标设定的任务专属记忆（Task Specific Memory）或对应的全局记忆（Global Memory）。表 5 显示，零样本 Harness VLA (CC) 在两种扰动机制下均优于 Cap-X，在位置交换（Pos-S）上达到 31.0%，在指令重定向（Task-T）上达到 79.0%，而 Cap-X 分别为 25.6% 和 16.8%。与表 3 中的少样本 Goal 单元格对比，可以清晰地揭示自举探索记忆的贡献：没有该记忆时，规划器在指令重定向下仍保留了大部分语义重绑定能力（Goal-T 上零样本为 79.0%，少样本为 87.0%），但在位置交换下显著下降（Goal-S 上零样本为 31.0%，少样本为 87.0%）。这一差距表明，受空间扰动的操作强烈受益于探索过程中发现的任务专属原语组织方式：解析原语在富接触阶段周围提供定位、摆位、传输和释放，而 `vla_act` 则在学到的交互点处被调用，并可在失败后重新摆位。

**表 5**：LIBERO-Pro Goal 上的逐任务成功率（%）：零样本 Harness VLA (CC)（无任务专属记忆检索，每任务 10 个种子）对比 Cap-X [15]。Pos = 位置交换（S），Task = 指令重定向（T）。加粗标示每个设定下各任务列或平均列中的胜出者。

| 设定 | 方法 | Task 0 | Task 1 | Task 2 | Task 3 | Task 4 | Task 5 | Task 6 | Task 7 | Task 8 | Task 9 | Average |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Pos (S) | Cap-X | 0.0 | 4.0 | 0.0 | **36.0** | 22.0 | **60.0** | 4.0 | 2.0 | 62.0 | **66.0** | 25.6 |
|  | Harness VLA (CC) | 0.0 | **10.0** | 0.0 | 20.0 | **90.0** | 0.0 | **10.0** | **80.0** | **100.0** | 0.0 | **31.0** |
| Task (T) | Cap-X | 0.0 | 0.0 | 10.0 | 38.0 | 12.0 | 4.0 | 34.0 | 12.0 | 40.0 | 18.0 | 16.8 |
|  | Harness VLA (CC) | **10.0** | **100.0** | **90.0** | **100.0** | **20.0** | **80.0** | **90.0** | **100.0** | **100.0** | **100.0** | **79.0** |

**RoboTwin C2R。** RoboTwin C2R 评估零样本的“清洁到随机化”（clean-to-randomized）迁移：智能体从清洁设定中获取一条任务专属记忆轨迹，并将其直接迁移至随机化任务实例，期间不进行随机化设定下的自举探索、额外的任务级探索或 VLA 微调。此处的 `vla_act` 后端为 LingBot-VLA，即我们针对 RoboTwin 专门训练的 VLA 检查点；在后训练完成后，它对直接 VLA 基线和 Harness VLA 评估均保持冻结。表 6 将 C2R 成功率与代表性 VLA 基线进行了对比。直接运行的 LingBot-VLA 达到 50.4%，而 Harness VLA 在同一冻结后端上将其提升至 58.0%（Codex）和 58.4%（CC）。表中同时报告了外部 VLA 基线作为参考。

**表 6**：RoboTwin C2R 成功率（%）。LingBot-VLA 是我们后训练得到的 RoboTwin VLA 检查点，在无智能体级任务分解的情况下直接评估，同时也是 Harness VLA 使用的冻结 `vla_act` 后端。其他 VLA 行为代表性外部基线。Harness VLA 在 50 个任务上评估，每个任务使用 5 个随机化种子。加粗标示最佳方法。

| 基准 | GR00T-N1.7 [4] | $\pi_{0.5}$ [53] | StarVLA [12] | LingBot-VLA [70] | Harness VLA (Codex) | Harness VLA (CC) |
| --- | --- | --- | --- | --- | --- | --- |
| RoboTwin C2R | 20.7 | 47.9 | 10.6 | 50.4 | 58.0 | **58.4** |

### 3.3 实验分析

| Obj Std | Obj-T $\pi_{\mathrm{RLinf}}$ | Obj-T Ours | Goal Std | Goal-S $\pi_{\mathrm{RLinf}}$ | Goal-S Ours |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

> **图 3**：两个 LIBERO-Pro 单元格的终止状态帧。第一组三联图对比了 $\pi_{\mathrm{RLinf}}$ 在标准 Object 任务上、$\pi_{\mathrm{RLinf}}$ 在任务扰动的 Object-Pro 变体上，以及 Harness VLA 在同一扰动任务上的表现；当任务描述重定向了目标而视觉场景保持相似时，$\pi_{\mathrm{RLinf}}$ 会重复标准行为，而不是遵循新指令。第二组三联图展示了位置交换扰动的 Goal-Pro 任务的类似对比；布局变化后，$\pi_{\mathrm{RLinf}}$ 盲目地将物体移向训练时的区域，而 Harness VLA 通过智能体规划器 $\Pi$ 对目标进行重定位，使用解析原语进行摆位，并调用 `vla_act` 执行局部富接触操作。

我们通过三项核心发现分析这些结果背后的机制。关键发现 1 聚焦于规划器的语义与场景重定位；关键发现 2 研究由规划器摆位触发的 `vla_act` 调用与重试；关键发现 3 研究解析原语如何将非接触执行与富接触控制隔离开来。除非另有说明，以下分析不失一般性地以 Harness VLA (CC) 作为代表性实例化：Codex 和 CC 共享相同的约束框架（harness）、记忆接口、原语库、冻结 VLA 接口及评估协议，仅在规划器骨干上有所不同。LIBERO 家族分析使用与主评估相同的 $\pi_{\mathrm{RLinf}}$ 检查点，而非 LIBERO 分析使用各自基准特定的冻结 VLA 原语。

#### 关键发现 1：规划器级的语义重定位恢复了任务条件化行为

表 3 中 Harness VLA 与端到端 VLA 之间的巨大差距是在未修改视觉运动骨干的情况下取得的。$\pi_{\mathrm{RLinf}}$ 已经能够解决这些任务的标准变体，但图 3 显示其行为对任务描述和当前场景绑定的条件依赖较弱。在任务扰动的 Object-Pro 案例中，视觉场景保持相似而指令重定向了目标，但 $\pi_{\mathrm{RLinf}}$ 仍重复标准行为，而非遵循新任务描述。在位置交换扰动的 Goal-Pro 案例中，物体布局发生了变化，但 $\pi_{\mathrm{RLinf}}$ 仍然将物体移向训练时的区域。Harness VLA 在规划器层面将语义重定位显式化：规划器 $\Pi$ 解析任务描述，从实时 RGB-D 观测中确定当前接触目标，使用解析原语进行摆位和重新定位，且仅在局部富接触阶段调用或重新调用 `vla_act`（关键发现 2）。因此，语义与场景级推理由规划器承担，而冻结的 VLA 仅负责在规划器提供的绑定关系下执行富接触操作。

#### 关键发现 2：规划器摆位的 VLA 调用提升了冻结策略的可靠性

在 Harness VLA 中，规划器并不将 VLA 当作一次性黑盒调用。尽管 VLA 是稀疏调用而非连续控制器，但每次调用都是一次由规划器选择的局部富接触尝试，其摆位可能直接决定冻结策略能否成功。因此，规划器 $\Pi$ 将 `vla_act` 视为一种可重新摆位和重试的局部富接触原语。给定目标接触对象（待操作的物体、装置或局部交互区域），规划器使用解析原语将机器人置于可行的接触前构型，调用 VLA，观测产生的接触状态，然后决定下一步是继续推进任务还是重新组织局部尝试。

- (a) LIBERO-Pro
- (b) RoboCasa365
- (c) RoboTwin C2R

> **图 4**：自适应 VLA 调用在各基准上提升成功率。每个子图绘制了累积任务成功率随每回合允许的最大 VLA 原语调用次数的变化曲线。蓝色虚线标示对应的冻结策略基线，灰色虚线标示使用全部规划器所选调用的完整 Harness VLA 性能。在 LIBERO-Pro、RoboCasa365 和 RoboTwin C2R 上，成功率在最初几次 VLA 调用后迅速上升，随后向完整约束框架（harness）结果饱和，表明重复的规划器摆位调用既有效又保持稀疏。

**第一，摆位恢复了与 VLA 兼容的局部状态。** 在语义重定位和空间布局偏移等部署扰动下，原始的 VLA 视角或接触前位姿可能无法再以熟悉的构型暴露出正确的接触目标。通过在当前场景周围对机器人进行重新摆位，智能体规划器 $\Pi$ 在保持正确语义绑定的同时，将目标带回与 VLA 兼容的局部观测范围内。这一机制解释了为何约束框架（harness）能够在不改变参数的情况下提升冻结 VLA：它学会了 VLA 应当在何处开始动作，而非要求策略独自吸收全部的分布偏移。

**第二，重试将接触失败局部化。** 由于 VLA 执行具有随机性且短时域接触在物理上十分脆弱，单次失败尝试无需终止整个 rollout。Harness VLA 将此类错误局部化到当前的富接触子任务中：规划器可以观测到不完整或不稳定的结果，重新摆位机器人并再次调用 `vla_act`，而不是让瞬时失败在单体式长时域策略中不断传播。因此，重复的 VLA 调用并非连续的底层控制，而是稀疏的、由规划器选择的尝试，使富接触执行变得可恢复。

> **图 5**：自适应 VLA 调用的代表性 rollout 帧。上行：LIBERO-Pro Object 任务 4 上的一个 Harness VLA rollout。在中间的抓取或放置尝试将物体留在篮子外部或仅部分放入篮中后，规划器围绕牛奶盒重复调用 `vla_act`；经重新摆位末端执行器并重试局部富接触操作后，牛奶盒最终稳定放入篮内。下行：RoboCasa365 PreSoakPan 任务的 rollout。规划器调整移动底盘和机械臂在平底锅周围的位姿，重试 `vla_act` 直至获得稳定抓取，将平底锅放入水槽，随后再次调用 `vla_act` 操作水龙头。这些案例表明，重复的 VLA 调用并非连续控制，而是嵌入解析导航、摆位与验证流程中的规划器选定接触尝试。

图 4 通过限制每回合允许的最大 VLA 原语调用次数，为这一效应提供了汇总证据。少量的规划器选定调用即已超过对应的冻结策略基线，而额外的调用进一步提升了更长或更偏重接触任务的成功率。图 5 展示了该曲线背后的代表性案例研究：规划器观测到不完整或不稳定的接触结果，重新摆位机器人或底盘，并再次调用 `vla_act` 进行下一次局部接触尝试。综合来看，这些结果表明 VLA 的使用是稀疏的，但能够对其重新摆位并再次调用是约束框架（harness）鲁棒性的核心所在。

#### 关键发现 3：解析原语将非接触执行与富接触控制隔离开来

解析原语并不在富接触操作上替代 VLA。相反，它们负责处理任务周围的非接触结构：自由空间传输、接触前摆位、腕部或底盘重新定向、撤离以及接触后重新定位。这使得规划器可以将 `vla_act` 专门保留给需要学习型视觉运动控制的局部富接触阶段，包括抓取、受约束放置、按键、拧水龙头、抽屉操作和咖啡机操作。

一旦机器人与目标建立了稳定接触，规划器 $\Pi$ 便可使用解析原语移动、旋转或导航机器人前往下一个相关区域，同时在下一个富接触阶段开始时再次调用 VLA。附录 F 报告了原语使用统计数据。因此，解析原语词表本身并不解决富接触操作，但它拓展了同一冻结 VLA 可被复用的条件。通过处理每次局部交互周围的非接触上下文，规划器避免了由 VLA 独自承担长时域组合、场景级重定位以及 rollout 中每一个中间运动。

> **图 6**：跨基准的任务完成归因。柱状图展示了在成功 rollout 中，最终基准完成谓词在解析原语（蓝色）或 VLA 原语（橙色）之后触发的比例。LIBERO-Pro 系列任务大多在 VLA 建立稳定接触后由解析原语完成，而 RoboCasa365 和 RoboTwin C2R 包含更多终端富接触操作，例如装置致动、受约束放置或双臂物体交互。

图 6 根据触发最终基准完成谓词的原语类别对成功 rollout 进行区分，为这种分工机制提供了汇总归因。在 LIBERO-Pro 系列任务中，一旦建立接触，任务通常在解析传输、释放或重新定位之后完成。在 RoboCasa365 和 RoboTwin C2R 中，最终谓词往往直接依赖于富接触操作，因此成功的 rollout 更频繁地在 VLA 原语内部完成。图 7 展示了代表性示例：解析原语将执行局部化，暴露出失败或不完整的接触，并将机器人移回可再次调用 `vla_act` 的构型。综合证据支持同一分工模式：解析原语围绕富接触阶段组织任务，而 VLA 继续负责需要学习型视觉运动控制的阶段。

> **图 7**：围绕富接触阶段进行解析分解的代表性 rollout 帧。上行：在 LIBERO-10-Pro 位置交换任务上，智能体首先调用 `vla_act` 并开始向篮子移动，随后在 `move_to` 期间检测到 VLA 实际上并未抓牢奶油奶酪盒。规划器退回并重试 `vla_act`，在成功抓取后使用 `move_to` 和 `release` 完成该子任务。下行：在 RoboCasa SteamInMicrowave composite-seen 任务上，智能体使用 `vla_act` 成功抓取碗，通过搜索与重新定位找到微波炉，调用 `vla_act` 将碗放入炉内，用 `move_to` 将其推入，关上门，最后使用 `move_to` 和 `navigate_to` 按下开关。

---

## 4 Flash 模式与真机部署

Harness VLA 将记忆引导的原语接口扩展至两种部署场景：Flash 模式在无在线智能体规划的情况下执行预置流程，而真机部署则沿用冻结接触技能与任务级协调之间的相同解耦方式。

### 4.1 Flash 模式

Flash 模式通过任务卡片（task card）复用成功的原语序列，卡片中记录了动作顺序、VLA 提示词（prompts）以及非空间参数。空间路径点则相对于任务相关的物体或目标位置进行存储。部署时，VLM 在 RGB 图像中识别这些目标；系统利用对应的深度信息与相机标定参数，将目标的图像位置反投影为三维坐标。随后系统更新路径点并按顺序调用已记录的原语，全程无需在线智能体规划。抓取检查与有限次数的重试均预先定义在流程中。

对于每个任务，我们将所有可用的成功智能体运行轨迹编译为候选卡片，具体方法是提取其中的原语序列并识别每个动作所使用的物体与目标位置。我们对候选卡片进行回放，并保留观测成功率最高的卡片，记为 `Flash Mode (max)`，并在该任务的所有随机种子上统一使用同一张卡片。Flash 模式目前面向具有固定子目标顺序且物体可直接定位的简单任务。它能够回放较长的固定例程，但新子目标、动作重排或未预料到的错误恢复仍需要在线规划。附录 G 详细介绍了在用于报告结果的相同随机种子上进行卡片生成与选择的流程。

> **图 8（Figure 8）：从习得例程到在线自适应。** 每一行均从左至右推进。面板标签：上排为 `VLA fullshot`（全样本端到端），下四排为 `Harness VLA (online planning)`（在线规划）。顶行（VLA 全样本端到端）：抓取一个碗，进行双手交接，然后放入篮子中。其余四行 Harness VLA 分别展示：将碗预定位（stage）到盒子上方，调用放置动作，再放置第二个碗；预定位绿色盘子，继续操作蓝色盘子，在语义重定位（re-grounding）后将其放置；检查带标记的碗，将其预定位到篮子上方，并将无标记的碗分流至盒子；抓取失败后重新张开夹爪，重试并在交接前确认物体已被抬起。

**成功率与执行时间。** 表 7 在 LIBERO-Pro 上对比了 Flash 模式与 Codex 在高推理（reasoning high）和无推理（no reasoning）两种设置下的表现。Flash 模式达到了 72.63% 的成功率（581/800），介于两种 Codex 设置之间。其耗时统计衡量的是所选源轨迹中的工具执行时长，而 Codex 耗时衡量的是规划器时长；因此这些数值并不构成端到端加速比的直接证明。

> **表 7（Table 7）：RPent Flash 对比实验中 LIBERO-Pro 上的成功率（%）与执行时间。** T/S 分别表示指令重定向（instruction-redirection）与位置交换（position-swap）扰动；每个套件包含 100 个回合。$\dagger$ Flash 时间取所选源轨迹的工具执行时长平均值；Codex 时间取规划器时长平均值。附录 G 给出了计时协议以及基于相同随机种子的最优卡片（max-card）选择细节。缺失卡片计为失败。

| Method | Spat-T | Spat-S | Obj-T | Obj-S | Goal-T | Goal-S | L10-T | L10-S | Overall | Time (s) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Codex (reasoning high) | 88.0 | 88.0 | 95.0 | 98.0 | 77.0 | 56.0 | 68.0 | 58.0 | 78.50 | 529.23 |
| Codex (no reasoning) | 86.0 | 67.0 | 94.0 | 92.0 | 15.0 | 64.0 | 43.0 | 39.0 | 62.50 | 344.17 |
| Flash Mode (max) | 79.0 | 70.0 | 86.0 | 93.0 | 74.0 | 65.0 | 60.0 | 54.0 | 72.63 | $56.17^{\dagger}$ |

**真机部署。** 我们在两套双臂 Franka 实验平台上展示了在线执行与 Flash 执行。在线设置中，底座相机与腕部相机提供策略观测，一台经过标定的 RealSense D455 提供度量级定位。搭载 GPT-5.5 的 Codex 调用冻结的 $\pi_{0.5}$ 桌面清理策略完成抓取、交接与放置，并使用分阶段停止条件。遵循第 2.3 节的设计，解析原语负责接触前预定位（pre-contact staging）、自由空间搬运与姿态调整，而 `vla_act` 负责执行局部富接触阶段。这种分工直接复用了同一策略而无需微调。

**重置与奖励。** 真机场景的重置与成功判定需要人在回路（human in the loop）。重置场景时，操作员将物体恢复至初始摆放状态，并确认可以开始新的尝试；在单次评估尝试期间不会重置物体。仅当操作员检查当前场景并确认任务目标已达成后，才会记录为任务成功。其余执行与记忆工作流遵循第 2 节。

**定性对比。** 图 8 将在线 Harness VLA 与冻结桌面清理策略的全样本端到端（fullshot）执行进行了对比。顶行展示了策略习得的“抓取—交接—放入篮子”例程。其余各行展示了 Harness VLA 将碗重定向至盒子、按指定顺序转移盘子、根据可见的脏污标记将碗分配至不同目标位置，以及从漏抓中恢复的能力。

图 9 将全样本端到端（fullshot）VLA 执行与两种 Flash 流程进行了对比。全样本端到端基线抓取容器、进行交接并放入垃圾箱。而 Flash 演示则改为将钢珠倒入接收碗中，以及用海绵擦拭手持的盘子后再将物体收纳。两种流程均直接依据任务卡片（task card）执行，无需在线规划。

综上所述，这些案例直观印证了第 3.3 节分析的机制。在线规划将目标位置选择与动作顺序从习得例程中解耦出来，而局部重试机制则支持从漏抓中恢复（关键发现 1 与关键发现 2）。Flash 模式展示了如何通过解析搬运与姿态调整，将相同的接触技能组合成全新的双臂操作流程（关键发现 3）。这种能力扩展源于语义重定位（semantic re-grounding）与原语组合，全程未改变 VLA 权重。这些录像仅提供定性演示，不构成对比性的成功率估计。

> **图 9（Figure 9）：从习得例程到 Flash 组合。** 每一行均从左至右推进。面板标签：顶行为 `VLA fullshot`（全样本端到端），下两行为 `Harness VLA (Flash Mode)`（Flash 模式）。顶行（VLA 全样本端到端）：抓取容器，进行交接，然后放入垃圾箱。中行（Flash）：持住容器，获取接收碗，并倾斜容器倒入钢珠。底行（Flash）：在手持盘子的同时获取海绵，擦拭盘子，放下海绵后将盘子收纳。两种 Flash 流程均在无在线智能体规划的情况下执行。

## 5 相关工作

Harness VLA 处于三条研究脉络的交汇点：端到端机器人基础策略、多模态 LLM 智能体以及程序化机器人控制系统。我们从各自为学习策略与显式控制所分配的角色出发，对这三个方向进行梳理。这一视角阐明了我们的定位：我们既不通过微调构建更强的 VLA，也不扩展原语库，而是研究记忆引导的智能体如何将一个冻结的 VLA 转化为可控的富接触原语，并将其与固定的解析控制器进行组合。

**VLA 模型。** 端到端视觉-语言-动作（VLA）模型通过在预训练视觉-语言主干网络上扩展动作头（action head），将自然语言指令与视觉观测直接映射为底层机器人动作。由 RT-1 [7] 与 Octo [48] 开启、经 RT-2 [6] 与 Open X-Embodiment 发布 [49] 扩展的通用策略路线，确立了将大型 VLM 与跨本体机器人演示数据联合训练的范式。OpenVLA [31] 通过结合 Prismatic 风格的 VLM [29] 与 Llama-2 动作分词器将该范式推向开源，而基于流匹配的 $\pi_{0}$ [5] 与 $\pi_{0.5}$ [53] 模型则报告称，通过与异构数据及分布外语言联合训练取得了显著增益。近期的大规模系统如 GR00T [4] 与 Gemini Robotics [16] 持续将这一模式扩展至人形与通用机器人本体，同时还有 3D 感知 VLA [77, 14]、基于 VLM 的模仿学习 [35, 22] 以及 CLIP 条件控制器 [58, 11, 76] 等相关路线。然而从经验上看，这些模型表现出显著的非对称性：它们在富接触视觉运动阶段最强——尤其是面对解析控制器难以处理的不规则物体抓取与夹具操控时——但在指令遵循、长程组合以及分布外场景上却急剧退化 [31, 53, 65]。这种非对称性启发了一种解耦分解方式：将规划器选定的富接触操作委托给 VLA，同时由更高层的控制器承担语言理解、目标定位、搬运、姿态调整、导航与释放等职责。

**LLM 驱动的多模态智能体。** 前沿多模态大语言模型在密集感知、空间推理以及长程工具使用方面迅速缩小了差距。近期发布的 GPT-5.2 [52]、Gemini 3 [54]、Qwen3-VL [3]、Claude 4 系列（Sonnet 4.5 与 Opus 4.7 [2]）以及 Llama 4 [42] 等模型，展现出比 GPT-4o [50] / Gemini 1.5 [17] 一代在物理场景接地（physical-scene grounding）上质的飞跃；与此同时，Molmo [13] 与 Qwen3-VL [3] 等开源权重模型使这些能力得以广泛获取。专项空间基准测试 [8] 与工具增强浏览智能体 [51, 20, 69, 18, 26, 28, 33] 进一步表明，只要给定闭环接口，这些主干网络便能够在丰富且部分可观测的环境中维持多跳感知与决策。这些进展使得将语义定位与确定性操作阶段——包括语言解析、目标定位、搬运规划、姿态调整、导航以及释放时机控制——委托给位于智能体栈顶层的前沿 VLM 变得愈发可行 [16, 62, 64]。我们基于这一前提展开研究，但并非让 VLM 端到端地直接驱动机器人，而是将其置于智能体约束框架（harness）之内，使其输出结构化的原语调用、观测执行反馈并持续迭代——仅将直接动作预测保留给规划器选定的富接触阶段。

**程序化与工具调用型机器人智能体。** Code-as-policies 类系统将机器人控制重构为程序合成：模型编写用于协调感知与运动 API 的可执行程序，从而在保留底层控制确定性的同时利用 LLM 的组合泛化能力。从 Code-as-Policies [36]、ProgPrompt [59]、Instruct2Act [23] 和 ChatGPT-for-Robotics [63] 起步，该范式已进一步扩展到多模态程序合成（RoboCodeX [43]、ViperGPT [61]、VisProg [21]）、3D 价值图生成 [24]、VLM 监督装配 [19] 以及长程智能体框架 [34, 56]。Harness VLA 与该类文献共享同一目标，即通过显式感知与控制接口使语言模型推理变得可执行，但两者在动作表征上存在本质区别：我们的智能体规划器并不合成可执行代码或新的控制程序，而是在闭环约束框架（harness）内输出结构化 JSON 原语调用，在每条原语执行后观测结果，并依据当前 RGB-D 证据与记忆对下一条原语的参数进行重绑定（re-bind）。近期工作也探讨了智能体如何自行扩充可复用技能库：ASPIRE [39] 利用细粒度执行轨迹诊断失败、合成经过验证的修复方案，并将所获得的定位、导航、运动、抓取与调试模式纳入持续扩展的技能库。该方向与我们的工作互为补充：ASPIRE 致力于扩展智能体的可复用技能，而 Harness VLA 则刻意保持原语词汇表固定，研究记忆引导的组合如何在部署期不扩展原语的前提下延展冻结 VLA 的能力。第二条脉络源自软件工程智能体：实验表明可执行代码是 LLM 智能体的强大动作表征 [67]，SWE-agent [71] 与 OpenHands [68] 等系统形式化了面向迭代编辑、执行与反馈的约束框架（harness）。我们借鉴的是约束框架的核心原则——结构化接口、持久化状态、执行反馈与记忆——而非要求动作必须以代码形式表示。此外，自我修正 [57, 40, 9] 与跨步骤持久化符号状态 [72] 进一步提升了系统可靠性；LLM 驱动的规划器 [1, 25, 45, 74, 37, 10, 55, 41] 则证明了 LLM 能够编排预训练原语或模块、对 3D 场景进行定位并从失败中恢复。然而，该文献中反复出现两个局限性。第一，任务专属执行轨迹很少被表征为可在新空间布局下重新定位的可参数化记忆。第二，失败知识鲜少被蒸馏进全局记忆（Global Memory），以防止规划器重复已知的空抓、伪成功或不稳定的预定位选择。Voyager [64] 证明了持久化记忆可以在数字沙箱中提升具身智能体的表现，但这种以记忆为中心的设计尚未在物理操作场景中与基于 VLA 的富接触原语相结合。我们的框架将二者耦合起来：冻结的 VLA 作为通过单一原语接口调用的富接触专家，成功的原语序列存储于任务专属记忆（Task Specific Memory）中，而可复用的成功规则与失败模式则被蒸馏进全局记忆（Global Memory）。这两项设计选择——将富接触操作委托给 VLA，其余环节采用记忆增强的原语组合——共同使单个记忆引导的智能体规划器能够覆盖给定环境所暴露的完整任务分布，包括那些足以击败语言通道已大面积退化（vestigial）的单体式 VLA 的改写指令与重定向自然语言指令 [31, 53]。

## 6 结论与局限性

我们提出了 Harness VLA，一种非对称分层框架，它将冻结的 VLA 封装为 LLM 驱动智能体中的单一富接触原语接口，同时将搬运、姿态、导航与释放阶段委托给规划器。从智能体约束框架工程（agent harness engineering）的视角来看，Harness VLA 表明可靠的操作不仅可以通过训练更强的策略获得，还可以通过在冻结策略周围构建可审计的执行循环、固定原语契约、记忆、反馈与任务级验证来实现。在标准基准与强扰动基准上的评估证实，Harness VLA 取得了最先进的鲁棒性。这些结果表明，预训练 VLA 在被隔离至富接触视觉运动控制领域时最为有效；将语义与空间绑定抽象到 VLA 之外，能够避免单体式部署中频发的灾难性失败。

**局限性与未来工作。** 我们当前框架受限于高层规划器与底层 VLA 之间的开环反馈链路。此外，系统缺乏利用环境奖励与人类偏好进行的联合微调——这一问题需要未来引入高样本效率的强化学习（例如 GRPO）予以解决。最后，缺少细粒度图像描述（image captioning）限制了系统在高度杂乱的长程任务中的结构推理能力。一个互补的未来方向是将我们固定原语词汇表的组合策略与 ASPIRE [39] 等自动技能发现系统相结合：当重复出现的原语组合暴露出缺失的抽象时，智能体可以提出、验证并接纳新的可复用技能，同时保留本文所研究的可审计原语接口以及基于 VLA 的富接触专精化分工。

---

## 参考文献（References）

- **[1]** M. Ahn, A. Brohan, N. Brown, Y. Chebotar, O. Cortes, B. David, C. Finn, C. Fu, K. Gopalakrishnan, K. Hausman, A. Herzog, D. Ho, J. Hsu, J. Ibarz, B. Ichter, A. Irpan, E. Jang, R. Jauregui Ruano, K. Jeffrey, S. Jesmonth, N. Joshi, R. Julian, D. Kalashnikov, Y. Kuang, K. Lee, S. Levine, Y. Lu, L. Luu, C. Parada, P. Pastor, J. Quiambao, K. Rao, J. Reymann, M. Ryoo, G. Salazar, P. Sanketi, K. Sayed, J. Singh, S. Sontakke, A. Stone, C. Tan, H. Tran, V. Vanhoucke, S. Vega, Q. Vuong, C. Watkins, S. Welker, P. Wohlhart, J. Wu, F. Xia, T. Xiao, P. Xu, S. Xu, M. Yan, A. Zeng, and Y. Zheng (2022) Do as I can, not as I say: grounding language in robotic affordances. In Conference on Robot Learning (CoRL),
- **[2]** Anthropic (2025) Introducing Claude Sonnet 4.5. Online.
- **[3]** S. Bai, Y. Cai, R. Chen, K. Chen, X. Chen, Z. Cheng, L. Deng, W. Ding, C. Gao, C. Ge, W. Ge, Z. Guo, Q. Huang, J. Huang, F. Huang, B. Hui, et al. (2025) Qwen3-vl technical report. arXiv preprint arXiv:2511.21631.
- **[4]** J. Bjorck, F. Castañeda, N. Cherniadev, X. Da, R. Ding, L. Fan, Y. Fang, D. Fox, F. Hu, S. Huang, et al. (2025) Gr00t n1: an open foundation model for generalist humanoid robots. arXiv preprint arXiv:2503.14734.
- **[5]** K. Black, N. Brown, D. Driess, A. Esmail, M. Equi, C. Finn, N. Fusai, L. Groom, K. Hausman, B. Ichter, et al. (2025) \pi_{0} : A vision-language-action flow model for general robot control. In Robotics: Science and Systems (RSS),
- **[6]** A. Brohan, N. Brown, J. Carbajal, Y. Chebotar, X. Chen, K. Choromanski, T. Ding, D. Driess, A. Dubey, C. Finn, et al. (2023) RT-2: vision-language-action models transfer web knowledge to robotic control. In Conference on Robot Learning (CoRL),
- **[7]** A. Brohan, N. Brown, J. Carbajal, Y. Chebotar, J. Dabis, C. Finn, K. Gopalakrishnan, K. Hausman, A. Herzog, J. Hsu, et al. (2022) Rt-1: robotics transformer for real-world control at scale. arXiv preprint arXiv:2212.06817.
- **[8]** B. Chen, Z. Xu, S. Kirmani, B. Ichter, D. Sadigh, L. Guibas, and F. Xia (2024) SpatialVLM: endowing vision-language models with spatial reasoning capabilities. In IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR),
- **[9]** X. Chen, M. Lin, N. Schärli, and D. Zhou (2024) Teaching large language models to self-debug. In International Conference on Learning Representations (ICLR),
- **[10]** Y. Chen, J. Arkin, C. Dawson, Y. Zhang, N. Roy, and C. Fan (2024) AutoTAMP: autoregressive task and motion planning with LLMs as translators and checkers. In IEEE International Conference on Robotics and Automation (ICRA),
- **[11]** C. Chi, S. Feng, Y. Du, Z. Xu, E. Cousineau, B. Burchfiel, and S. Song (2023) Diffusion policy: visuomotor policy learning via action diffusion. In Robotics: Science and Systems (RSS),
- **[12]** S. Community (2026) StarVLA: a lego-like codebase for vision-language-action model developing. arXiv preprint arXiv:2604.05014.
- **[13]** M. Deitke, C. Clark, S. Lee, R. Tripathi, Y. Yang, J. S. Park, M. Salehi, N. Muennighoff, K. Lo, L. Soldaini, et al. (2025) Molmo and pixmo: open weights and open data for state-of-the-art vision-language models. In IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR),
- **[14]** D. Driess, F. Xia, M. S. M. Sajjadi, C. Lynch, A. Chowdhery, B. Ichter, A. Wahid, J. Tompson, Q. Vuong, T. Yu, W. Huang, Y. Chebotar, P. Sermanet, D. Duckworth, S. Levine, V. Vanhoucke, K. Hausman, M. Toussaint, K. Greff, A. Zeng, I. Mordatch, and P. Florence (2023) PaLM-E: an embodied multimodal language model. In International Conference on Machine Learning (ICML),
- **[15]** M. Fu, J. Yu, K. El-Refai, E. Kou, H. Xue, H. Huang, W. Xiao, G. Wang, F. Li, G. Shi, et al. (2026) CaP-X: a framework for benchmarking and improving coding agents for robot manipulation. arXiv preprint arXiv:2603.22435.
- **[16]** Gemini Robotics Team, S. Abeyruwan, J. Ainslie, J. Alayrac, M. G. Arenas, T. Armstrong, A. Balakrishna, R. Baruch, M. Bauza, M. Blokzijl, et al. (2025) Gemini robotics: bringing ai into the physical world. arXiv preprint arXiv:2503.20020.
- **[17]** Gemini Team, R. Anil, S. Borgeaud, J. Alayrac, J. Yu, R. Soricut, J. Schalkwyk, A. M. Dai, A. Hauth, K. Millican, et al. (2023) Gemini: a family of highly capable multimodal models. arXiv preprint arXiv:2312.11805.
- **[18]** X. Geng, P. Xia, Z. Zhang, X. Wang, Q. Wang, R. Ding, C. Wang, J. Wu, Y. Zhao, K. Li, et al. (2025) Webwatcher: breaking new frontier of vision-language deep research agent. arXiv preprint arXiv:2508.05748.
- **[19]** A. Goldberg, K. Kondap, T. Qiu, Z. Ma, L. Fu, J. Kerr, H. Huang, K. Chen, K. Fang, and K. Goldberg (2025) Blox-net: generative design-for-robot-assembly using VLM supervision, physics simulation, and a robot with reset. In IEEE International Conference on Robotics and Automation (ICRA),
- **[20]** Google (2024) Gemini Deep Research. Google Blog.
- **[21]** T. Gupta and A. Kembhavi (2023) Visual programming: compositional visual reasoning without training. In IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR),
- **[22]** J. Huang, S. Yong, X. Ma, X. Linghu, P. Li, Y. Wang, Q. Li, S. Zhu, B. Jia, and S. Huang (2024) An embodied generalist agent in 3d world. In International Conference on Machine Learning (ICML),
- **[23]** S. Huang, Z. Jiang, H. Dong, Y. Qiao, P. Gao, and H. Li (2023) Instruct2Act: mapping multi-modality instructions to robotic actions with large language model. arXiv preprint arXiv:2305.11176.
- **[24]** W. Huang, C. Wang, R. Zhang, Y. Li, J. Wu, and L. Fei-Fei (2023) Voxposer: composable 3d value maps for robotic manipulation with language models. arXiv preprint arXiv:2307.05973.
- **[25]** W. Huang, F. Xia, T. Xiao, H. Chan, J. Liang, P. Florence, A. Zeng, J. Tompson, I. Mordatch, Y. Chebotar, et al. (2022) Inner monologue: embodied reasoning through planning with language models. arXiv preprint arXiv:2207.05608.
- **[26]** W. Huang, Y. Zeng, Q. Wang, Z. Fang, S. Cao, Z. Chu, Q. Yin, S. Chen, Z. Yin, L. Chen, et al. (2026) Vision-deepresearch: incentivizing deepresearch capability in multimodal large language models. arXiv preprint arXiv:2601.22060.
- **[27]** C. Hung, Q. Sun, P. Hong, A. Zadeh, C. Li, U. Tan, N. Majumder, S. Poria, et al. (2025) NORA: a small open-sourced generalist vision language action model for embodied tasks. arXiv preprint arXiv:2504.19854.
- **[28]** B. Jin, H. Zeng, Z. Yue, J. Yoon, S. Arik, D. Wang, H. Zamani, and J. Han (2025) Search-r1: training llms to reason and leverage search engines with reinforcement learning. arXiv preprint arXiv:2503.09516.
- **[29]** S. Karamcheti, S. Nair, A. Balakrishna, P. Liang, T. Kollar, and D. Sadigh (2024) Prismatic vlms: investigating the design space of visually-conditioned language models. arXiv preprint arXiv:2402.07865.
- **[30]** D. Kim, H. Jang, M. Koo, S. Jang, T. Kim, B. Kim, B. Yoon, C. Jang, D. Choi, D. Han, et al. (2026) Rldx-1 technical report. arXiv preprint arXiv:2605.03269.
- **[31]** M. J. Kim, K. Pertsch, S. Karamcheti, T. Xiao, A. Balakrishna, S. Nair, R. Rafailov, E. Foster, G. Lam, P. Sanketi, et al. (2024) OpenVLA: an open-source vision-language-action model. arXiv preprint arXiv:2406.09246.
- **[32]** J. Lee, J. Duan, H. Fang, Y. Deng, S. Liu, B. Li, B. Fang, J. Zhang, Y. R. Wang, S. Lee, W. Han, W. Pumacay, A. Wu, R. Hendrix, K. Farley, E. VanderBilt, A. Farhadi, D. Fox, and R. Krishna (2025) MolmoAct: action reasoning models that can reason in space. arXiv preprint arXiv:2508.07917.
- **[33]** K. Li, Z. Zhang, H. Yin, L. Zhang, L. Ou, J. Wu, W. Yin, B. Li, Z. Tao, X. Wang, et al. (2025) WebSailor: navigating super-human reasoning for web agent. arXiv preprint arXiv:2507.02592.
- **[34]** R. Li, Y. Zhou, Y. Zhu, K. Chen, J. Wang, S. Wang, K. Hu, M. Yu, B. Jiang, Z. Su, J. Ma, X. He, Y. Shen, Y. Yang, G. Ren, M. Yao, W. Wang, and Y. Mu (2026) RoboClaw: an agentic framework for scalable long-horizon robotic tasks. arXiv preprint arXiv:2603.11558.
- **[35]** X. Li, M. Liu, H. Zhang, C. Yu, J. Xu, H. Wu, H. Dong, H. Hu, W. Zhan, H. Wu, Y. Han, and T. Kong (2024) Vision-language foundation models as effective robot imitators. In International Conference on Learning Representations (ICLR),
- **[36]** J. Liang, W. Huang, F. Xia, P. Xu, K. Hausman, B. Ichter, P. Florence, and A. Zeng (2023) Code as policies: language model programs for embodied control. In IEEE International Conference on Robotics and Automation (ICRA),
- **[37]** B. Liu, Y. Jiang, X. Zhang, Q. Liu, S. Zhang, J. Biswas, and P. Stone (2023) LLM+P: empowering large language models with optimal planning proficiency. arXiv preprint arXiv:2304.11477.
- **[38]** B. Liu, Y. Zhu, C. Gao, Y. Feng, Q. Liu, Y. Zhu, and P. Stone (2023) LIBERO: benchmarking knowledge transfer for lifelong robot learning. Advances in Neural Information Processing Systems (NeurIPS) 36.
- **[39]** R. Lu, Y. Wu, E. Kou, L. Fu, W. Xiao, A. Mandlekar, Y. Xu, G. Shi, K. Goldberg, A. Chen, et al. (2026) ASPIRE: agentic/skills discovery for robotics. arXiv preprint arXiv:2607.00272.
- **[40]** A. Madaan, N. Tandon, P. Gupta, S. Hallinan, L. Gao, S. Wiegreffe, U. Alon, N. Dziri, S. Prabhumoye, Y. Yang, et al. (2023) Self-refine: iterative refinement with self-feedback. In Advances in Neural Information Processing Systems (NeurIPS), Vol. 36.
- **[41]** Z. Mandi, S. Jain, and S. Song (2024) RoCo: dialectic multi-robot collaboration with large language models. In IEEE International Conference on Robotics and Automation (ICRA),
- **[42]** Meta (2025) Llama 4 Herd. Meta Blog.
- **[43]** Y. Mu, J. Chen, Q. Zhang, S. Chen, Q. Yu, C. Ge, R. Chen, Z. Liang, M. Hu, C. Tao, P. Sun, H. Yu, C. Yang, W. Shao, W. Wang, J. Dai, Y. Qiao, M. Ding, and P. Luo (2024) RoboCodeX: multimodal code generation for robotic behavior synthesis. arXiv preprint arXiv:2402.16117.
- **[44]** Y. Mu, T. Chen, Z. Chen, S. Peng, Z. Lan, Z. Gao, Z. Liang, Q. Yu, Y. Zou, M. Xu, et al. (2025) RoboTwin: dual-arm robot benchmark with generative digital twins. In IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR),
- **[45]** Y. Mu, Q. Zhang, M. Hu, W. Wang, M. Ding, J. Jin, B. Wang, J. Dai, Y. Qiao, and P. Luo (2023) EmbodiedGPT: vision-language pre-training via embodied chain of thought. In Advances in Neural Information Processing Systems (NeurIPS), Vol. 36.
- **[46]** S. Nasiriany, S. Nasiriany, A. Maddukuri, and Y. Zhu (2026) RoboCasa365: a large-scale simulation framework for training and benchmarking generalist robots. arXiv preprint arXiv:2603.04356.
- **[47]** X. Ning, K. Tieu, D. Fu, T. Wei, Z. Li, Y. Bei, J. Zou, M. Ai, Z. Liu, T. Li, et al. (2026) Code as agent harness. arXiv preprint arXiv:2605.18747.
- **[48]** Octo Model Team, D. Ghosh, H. Walke, K. Pertsch, K. Black, O. Mees, S. Dasari, J. Hejna, C. Xu, J. Luo, T. Kreiman, Y. L. Tan, D. Sadigh, C. Finn, and S. Levine (2023) Octo: an open-source generalist robot policy. Online.
- **[49]** Open X-Embodiment Collaboration (2023) Open X-Embodiment: robotic learning datasets and RT-X models. Online.
- **[50]** OpenAI (2024) GPT-4o system card. arXiv preprint arXiv:2410.21276.
- **[51]** OpenAI (2025) Introducing deep research. OpenAI Blog.
- **[52]** OpenAI (2025) Introducing GPT-5.2. Online.
- **[53]** Physical Intelligence, K. Black, N. Brown, J. Darpinian, K. Dhabalia, D. Driess, A. Esmail, M. Equi, C. Finn, N. Fusai, M. Y. Galliker, D. Ghosh, L. Groom, K. Hausman, B. Ichter, S. Jakubczak, T. Jones, L. Ke, D. LeBlanc, S. Levine, A. Li-Bell, M. Mothukuri, S. Nair, K. Pertsch, A. Z. Ren, L. X. Shi, L. Smith, J. T. Springenberg, K. Stachowicz, J. Tanner, Q. Vuong, H. Walke, A. Walling, H. Wang, L. Yu, and U. Zhilinsky (2025) \pi_{0.5} : A vision-language-action model with open-world generalization. arXiv preprint arXiv:2504.16054.
- **[54]** S. Pichai, D. Hassabis, and K. Kavukcuoglu (2025) A new era of intelligence with Gemini 3. Google Blog.
- **[55]** K. Rana, J. Haviland, S. Garg, J. Abou-Chakra, I. Reid, and N. Suenderhauf (2023) SayPlan: grounding large language models using 3D scene graphs for scalable task planning. In Conference on Robot Learning (CoRL),
- **[56]** J. Shi, R. Yang, K. Chao, B. S. Wan, Y. S. Shao, J. Lei, J. Qian, L. Le, P. Chaudhari, K. Daniilidis, et al. (2025) Maestro: orchestrating robotics modules with vision-language models for zero-shot generalist robots. In NeurIPS 2025 Workshop on Space in Vision, Language, and Embodied AI,
- **[57]** N. Shinn, F. Cassano, E. Berman, A. Gopinath, K. Narasimhan, and S. Yao (2023) Reflexion: language agents with verbal reinforcement learning. In Advances in Neural Information Processing Systems (NeurIPS), Vol. 36.
- **[58]** M. Shridhar, L. Manuelli, and D. Fox (2022) Cliport: what and where pathways for robotic manipulation. In Conference on Robot Learning (CoRL),
- **[59]** I. Singh, V. Blukis, A. Mousavian, A. Goyal, D. Xu, J. Tremblay, D. Fox, J. Thomason, and A. Garg (2023) ProgPrompt: generating situated robot task plans using large language models. In IEEE International Conference on Robotics and Automation (ICRA),
- **[60]** X. Sun, Z. Xu, C. Cao, Z. Liu, Y. Sun, J. Pang, R. Zhang, Z. Yang, K. Pang, D. He, et al. (2026) AtomVLA: scalable post-training for robotic manipulation via predictive latent world models. arXiv preprint arXiv:2603.08519.
- **[61]** D. Surís, S. Menon, and C. Vondrick (2023) ViperGPT: visual inference via Python execution for reasoning. In IEEE/CVF International Conference on Computer Vision (ICCV),
- **[62]** G. R. Team, A. Abdolmaleki, S. Abeyruwan, J. Ainslie, J. Alayrac, M. G. Arenas, A. Balakrishna, N. Batchelor, A. Bewley, J. Bingham, et al. (2025) Gemini robotics 1.5: pushing the frontier of generalist robots with advanced embodied reasoning, thinking, and motion transfer. arXiv preprint arXiv:2510.03342.
- **[63]** S. Vemprala, R. Bonatti, A. Bucker, and A. Kapoor (2023) ChatGPT for robotics: design principles and model abilities. arXiv preprint arXiv:2306.17582.
- **[64]** G. Wang, Y. Xie, Y. Jiang, A. Mandlekar, C. Xiao, Y. Zhu, L. Fan, and A. Anandkumar (2023) Voyager: an open-ended embodied agent with large language models. arXiv preprint arXiv:2305.16291.
- **[65]** J. Wang, M. Leonard, K. Daniilidis, D. Jayaraman, and E. S. Hu (2025) Evaluating \pi_{0} in the wild: strengths, problems, and the future of generalist robot policies. Online.
- **[66]** X. Wang, Z. Zhu, G. Huang, B. Wang, X. Chen, and J. Lu (2024) Worlddreamer: towards general world models for video generation via predicting masked tokens. arXiv preprint arXiv:2401.09985.
- **[67]** X. Wang, Y. Chen, L. Yuan, Y. Zhang, Y. Li, H. Peng, and H. Ji (2024) Executable code actions elicit better LLM agents. In International Conference on Machine Learning (ICML),
- **[68]** X. Wang, B. Li, Y. Song, F. F. Xu, X. Tang, M. Zhuge, J. Pan, Y. Song, B. Li, J. Singh, H. H. Tran, F. Li, R. Ma, M. Zheng, B. Qian, Y. Shao, N. Muennighoff, Y. Zhang, B. Hui, J. Lin, R. Brennan, H. Peng, H. Ji, and G. Neubig (2025) OpenHands: an open platform for AI software developers as generalist agents. In International Conference on Learning Representations (ICLR),
- **[69]** J. Wu, Z. Deng, W. Li, Y. Liu, B. You, B. Li, Z. Ma, and Z. Liu (2025) MMSearch-r1: incentivizing lmms to search. arXiv preprint arXiv:2506.20670.
- **[70]** W. Wu, F. Lu, Y. Wang, S. Yang, S. Liu, F. Wang, Q. Zhu, H. Sun, Y. Wang, S. Ma, et al. (2026) A pragmatic VLA foundation model. arXiv preprint arXiv:2601.18692.
- **[71]** J. Yang, C. E. Jimenez, A. Wettig, K. Lieret, S. Yao, K. R. Narasimhan, and O. Press (2024) SWE-agent: agent-computer interfaces enable automated software engineering. In Advances in Neural Information Processing Systems (NeurIPS),
- **[72]** T. Yoneda, J. Fang, P. Li, H. Zhang, T. Jiang, S. Lin, B. Picker, D. Yunis, H. Mei, and M. R. Walter (2024) Statler: state-maintaining language models for embodied reasoning and planning. In IEEE International Conference on Robotics and Automation (ICRA),
- **[73]** C. Yu, Y. Wang, Z. Guo, H. Lin, S. Xu, H. Zang, Q. Zhang, Y. Wu, C. Zhu, J. Hu, et al. (2025) RLinf: flexible and efficient large-scale reinforcement learning via macro-to-micro flow transformation. arXiv preprint arXiv:2509.15965.
- **[74]** A. Zeng, M. Attarian, B. Ichter, K. Choromanski, A. Wong, S. Welker, F. Tombari, A. Purohit, M. Ryoo, V. Sindhwani, J. Lee, V. Vanhoucke, and P. Florence (2023) Socratic models: composing zero-shot multimodal reasoning with language. In International Conference on Learning Representations (ICLR),
- **[75]** J. Zhang, J. Ge, H. Yoo, L. Fu, Z. Yang, Y. Liu, R. Saravanan, S. Yin, J. Yu, D. Niu, et al. (2026) Playful agentic robot learning. arXiv preprint arXiv:2606.19419.
- **[76]** T. Z. Zhao, V. Kumar, S. Levine, and C. Finn (2023) Learning fine-grained bimanual manipulation with low-cost hardware. In Robotics: Science and Systems (RSS),
- **[77]** H. Zhen, X. Qiu, P. Chen, J. Yang, X. Yan, Y. Du, Y. Hong, and C. Gan (2024) 3D-vla: 3d vision-language-action generative world model. arXiv preprint arXiv:2403.09631.
- **[78]** J. Zheng, J. Li, Z. Wang, D. Liu, X. Kang, Y. Feng, et al. (2025) X-VLA: soft-prompted transformer as scalable cross-embodiment vision-language-action model. arXiv preprint arXiv:2510.10274.
- **[79]** Y. Zhou et al. (2025) LIBERO-Pro: towards realistic robotic manipulation benchmarks via systematic perturbations. arXiv preprint arXiv:2510.03827.

---

## 附录 A 基于文件介质的 REPL 协议（File-Mediated REPL Protocol）

第 2.2 节所述的约束框架（harness）将第 2.1 节的执行循环实现为一个同步的、基于文件介质的“读取-求值-输出”循环（Read-Eval-Print Loop, REPL）。一个长期运行的环境工作进程（environment worker）持有实时仿真器状态，而规划器 $\Pi$ 仅通过序列化的原语调用和持久化的观测结果与其交互。规划器不会访问仿真器的特权状态、物体位姿或控制器内部信息。

在第 $t$ 轮（turn $t$），规划器读取当前观测 $o_{t}$、任务语言指令 $\ell$，以及从任务专属记忆（Task Specific Memory）和全局记忆（Global Memory）中检索到的上下文。随后，它通过向 `command.json` 写入一个 JSON 对象来发出一条原语调用 $c_{t}\in\mathcal{P}$。该对象在 `action` 字段中包含原语名称，并附带相应的关键字参数。工作进程读取该文件，在实时环境中执行所选原语，并写入下一个带索引的观测 $o_{t+1}$ 以及轻量级执行记录。规划器会等待这些文件就绪后，再选择下一条原语。因此，每一次物理动作之后都会先进行观测与诊断，然后再继续推进 rollout。表 8 列出了该 REPL 交互所使用的全部文件。

**表 8：** 基于文件介质的 REPL 所使用的文件。正文将观测抽象为 RGB-D 与机器人状态；本附录同时列出了用于同步与可审计性的诊断记录。

| 文件或产物 | 作用 |
| --- | --- |
| `command.json` | 规划器发出的原语调用 $c_{t}$。 |
| `state_NN.json` | 按步索引的任务语言指令、机器人本体感受状态以及基准测试成功信号。 |
| RGB-D / world-map files | 特定于基准测试的感知证据，用于语义识别与度量空间重接地（metric re-grounding）。 |
| `log_NN.json` | 诊断记录，包含已接收的命令、原语状态、步数统计以及可用时的失败信息。 |
| `done_NN.flag` or terminal file | 同步信号，用于指示工作进程已完成当前原语的执行。 |
| 任务专属记忆（Task Specific Memory）轨迹 | 针对单个任务的仅追加（append-only）JSONL 过程性记忆；每行对应一条原语命令。 |
| 任务专属记忆（Task Specific Memory）摘要 | JSON 格式的语义记忆，用于总结执行结果、策略、恢复决策与失败模式。 |
| 全局记忆（Global Memory） | 用于使用原语库的跨任务成功规则与失效模型。 |

索引 `NN` 单调递增。初始观测写入于 `NN=00`；每执行一条原语，都会生成下一个带索引的状态文件、感知文件与诊断日志。这些记录使整个 rollout 过程具备可审计性，同时不会向规划器暴露真实（oracle）物体坐标。

**任务专属记忆（Task Specific Memory）。** 任务专属记忆（Task Specific Memory）保存已解决任务实例中可复用的结构。它包含一份过程性的 JSONL 轨迹文件与一份语义化的 JSON 摘要文件。轨迹记录了发出了哪些原语调用；摘要记录了该策略为何有效以及应当避免什么。一份简化后的摘要示例如下：

```json
{"task":"put the black bowl on the wooden tray",
"success":true,
"trace_file":"task_specific_memory_put_black_bowl_on_tray_s0.jsonl",
"strategy":"use VLA for grasping, then analytic transport and release",
"avoid":["do not reuse reference xyz values",
"verify placement with the benchmark success signal"]}
```

*注：上述示例记录的任务为“将黑碗放到木托盘上（put the black bowl on the wooden tray）”，策略为“使用 VLA 完成抓取，再使用解析原语进行搬运与释放”，避免事项包括“不要复用参考场景中的 xyz 数值”以及“使用基准测试的成功信号来校验放置结果”。*

与之配对的过程性轨迹保存了原语的执行顺序：

```json
{"action":"vla_act","prompt":"grasp the black bowl","max_chunks":2}
{"action":"move_to","xyz":[0.12,-0.08,0.92],"gripper":null}
{"action":"release"}
```

该轨迹是一个任务级的求解骨架（solution skeleton），而非开环轨迹（open-loop trajectory）。它记录了解析原语与基于 VLA 的原语的排列顺序、VLA 调用的安插位置，以及富接触执行、搬运、释放和校验之间的过渡节点。所存储轨迹中的空间参数仅被视为参考场景绑定（reference-scene bindings）。在部署阶段，规划器会复用该记忆结构，但会依据当前观测重新对物体、固定装置（fixtures）、支撑表面和目标位姿进行接地（re-grounding）。

**全局记忆（Global Memory）。** 全局记忆（Global Memory）存储面向原语库的、与具体任务无关的操作知识；在重试之前先进行诊断（diagnose before retrying）。一个精简示例如下：

> **成功规则（Success rule）：**
> 对不规则抓取或固定装置交互等富接触阶段使用 VLA 原语。形成稳定抓取后，在长距离搬运与精确放置阶段优先采用解析运动。
>
> **失效模型（Failure model）：**
> 若夹爪闭合但物体并未随末端执行器移动，则将此次尝试视为抓空（empty grasp）。在重试之前，先重新定位物体并重新进行阶段布位（re-stage）。
>
> **失效模型（Failure model）：**
> 不要仅凭视觉上的接近程度就终止任务。应检查基准测试成功信号以及最新的执行记录。

**迭代式记忆构建。** 记忆是在交互过程中逐步构建的，而非仅在 rollout 结束后写入。每执行完一条原语，规划器都会读取新的观测与诊断记录，并将结果分类为进展（progress）、可恢复失败（recoverable failure）或不可恢复失败（unrecoverable failure）。成功的 rollout 会被保存为任务专属记忆（Task Specific Memory）。可恢复失败会保留在轨迹中并在语义摘要里加以解释，从而使后续步骤能够记录下纠偏过程。失败的尝试同样会作为负向证据（negative evidence）保留，并可能向全局记忆（Global Memory）贡献新的失效模型。

在多次尝试之间，记忆是被精炼（refined）而非简单累积的。如果后续某次尝试给出了更短或更可靠的求解方案，它可以替换原有的过程性轨迹，而早期的失败观测则依然可以作为未来规划的约束条件。这种分离机制使得 Harness VLA 能够迁移“应当如何解决任务”，而不会机械重放“参考场景中物体当时恰好位于何处”。

---

## 附录 B 原语词汇表与特定环境扩展（Primitive Vocabulary and Environment-Specific Extensions）

本附录扩展了第 2.3 节中的原语词汇表。我们在所有基准测试中使用相同的原语名称。不同环境之间的差异仅通过可用性、手臂绑定（arm binding）以及底层实现后端来体现；除非具身本体暴露了新的自由度，否则不会将其视为新的原语名称。

**表 9：** 三种基准测试具身本体上的原语可用性。探索性重置工具（exploratory reset utility）仅用于冷启动引导（bootstrapping），不计入操作原语。

| 原语（Primitive） | LIBERO | RoboCasa365 | RoboTwin C2R |
| --- | --- | --- | --- |
| `move_to` | yes | yes | yes |
| `move_pose` | yes | 通过组合实现（via composition） | – |
| `rotate_wrist` | yes | – | yes |
| `rotate_pitch` | yes | yes | – |
| `set_gripper` | yes | yes | yes |
| `release` | yes | yes | yes |
| `vla_act` | yes | yes | yes |
| `navigate_to` | – | yes | – |
| `move_base` | – | yes | – |
| 手臂绑定（arm binding） | – | – | yes |

**通用解析原语。** `move_to` 是共享的末端执行器搬运原语：它接收世界坐标系下的笛卡尔目标位置，并将其委派给当前环境中可用的求解器。内部后端可以是操作空间伺服（operational-space servo）、基于雅可比矩阵的控制器，或逆运动学（IK）规划器，但对外暴露的原语语义完全一致。`move_pose` 在 `move_to` 的基础上增加了位置与姿态分量（如俯仰角 pitch）的协同变化；当环境未直接暴露该原语时，同样的行为会通过 `rotate_pitch` 与 `move_to` 的简短组合来表达。`rotate_wrist` 和 `rotate_pitch` 在保持当前空间位置不变的情况下分别施加偏航角（yaw）和俯仰角（pitch）设定点。`set_gripper` 驱动夹爪进入张开或闭合状态，`release` 则是带有释放后置条件的对应张开夹爪原语。特定于环境的夹爪约定均被隐藏在原语接口之后。

**移动底盘与双臂细节。** RoboCasa365 增加了两个移动底盘原语，因为厨房尺度的任务需要在固定机械臂工作空间之外进行阶段布位（staging）。`navigate_to` 是一个复合原语，用于驱动底盘驶向世界坐标系下的平面目标点；`move_base` 是一个原子原语，用于施加局部底盘速度设定点以进行精细重定位。RoboTwin C2R 没有新增任何操作原语名称；相反，每条原语都可以通过 `arm` 参数绑定到左臂、右臂或双臂任务模式。因此，交接（handover）类任务被表示为在该手臂绑定下由 `vla_act`、解析搬运和 `release` 组成的复合动作，而非单独的原语。

**`vla_act`。** `vla_act` 是词汇表中唯一的学习型原语。它绑定到当前基准测试所使用的冻结 VLA 模型，并基于文本提示（prompt）与实时观测执行动作块（action chunks）。规划器会配置一个停止谓词 $\tau$，它可能对应于抓起提升条件（lift-and-grasp condition）、接触状态条件、基准测试谓词，或动作块预算（chunk budget）。因此，同一原语即可覆盖抓取、放置、固定装置操纵、插入以及双臂接触等任务，同时仍由规划器负责语义接地、空间重绑定、导航与重新阶段布位（re-staging）。

**JSON 调用示例。** 所有原语共用一套紧凑的 JSON 命令格式。典型调用示例如下：

```json
{"action": "move_to", "xyz": [-0.101, 0.202, 1.05],
"arm": "auto", "gripper": "open", "tol": 0.012, "max_steps": 80}
{"action": "navigate_to", "xy": [1.20, -0.35], "tol": 0.05}
{"action": "move_base", "forward": 0.10, "lateral": 0.00,
"turn": -0.15, "steps": 12}
{"action": "vla_act", "prompt": "grasp the black bowl",
"arm": "auto", "max_chunks": 30, "stop": "object_lifted"}
```

具体的数值容差和停止谓词因基准测试而异，但规划器始终通过这些原语名称进行交互。

---

## 附录 C 评测基准详情（Details about the Evaluation Benchmark）

本附录记录了评测中所使用的基准测试组成、任务划分、rollout 协议与成功判定标准。图 10 展示了四个基准测试家族。

> **图 10：** 本文评测中四个基准测试家族的代表性环境概览。每个基准测试对应一种不同的操作设定：结构化桌面操作（LIBERO）、分布偏移下的鲁棒性（LIBERO-Pro）、长程厨房操作（RoboCasa365）以及 clean-to-randomized 设定下的双臂操作（RoboTwin C2R）。

我们在四个基准测试家族上进行评测：LIBERO、LIBERO-Pro、RoboCasa365 和 RoboTwin C2R。LIBERO、LIBERO-Pro 和 RoboCasa365 采用少样本（few-shot）协议，其中每个任务的种子 $s_{0}$（seed 0）仅作为用于构建任务专属记忆（Task Specific Memory）的探索性参考种子。在该种子上，智能体搜索一条成功的原语序列，并将生成的审计摘要与 JSONL 命令轨迹保存为任务专属记忆（Task Specific Memory）。种子 $s_{0}$ 不计入报告的评测结果。报告的评测 rollout 在留出（held-out）种子上运行，这些种子会在新的初始状态下检索并重新接地对应的任务专属记忆（Task Specific Memory）。RoboTwin C2R 则采用一套独立的零样本（zero-shot）clean-to-randomized 协议。

在所有基准测试中，任务成功与否均由基准测试提供的二元完成谓词（completion predicate）决定。若在 episode 时域（horizon）或最大步数预算耗尽之前满足了任务完成谓词，则该次 rollout 计为成功。原语级的后置条件（例如 `vla_act` 或 `release` 的返回条件）仅决定单条原语何时将控制权交还给规划器，不用作最终任务成功谓词的替代。

### C.1 LIBERO 评测基准

LIBERO `[38]` 是一个由多个任务套件组织的语言条件操作基准测试。我们在四个标准套件上进行评测：LIBERO-Spatial、LIBERO-Object、LIBERO-Goal 和 LIBERO-10。LIBERO-Spatial 包含改变空间关系的任务，LIBERO-Object 改变目标物体身份，LIBERO-Goal 在相关场景下改变目标谓词，LIBERO-10 则包含更长程的组合式操作任务。

每个套件包含 10 个语言条件任务。对于每个任务，种子 $s_{0}$（seed 0）仅用于探索任务并构建任务专属记忆（Task Specific Memory）。报告的评测使用十个留出种子，记为 $s_{1}$–$s_{10}$，它们会检索该任务专属记忆（Task Specific Memory）并在新的初始状态下重新接地。因此，每个 LIBERO 套件包含 $10 \text{ 个任务} \times 10 \text{ 个评测种子} = 100$ 次报告的 rollout，四个套件共包含 400 次报告的 rollout（表 10）。

**表 10：** LIBERO 评测协议。

| 套件（Suite） | 任务数 | 每任务评测种子数 | 报告 rollout 数 |
| --- | --- | --- | --- |
| LIBERO-Spatial | 10 | 10 | 100 |
| LIBERO-Object | 10 | 10 | 100 |
| LIBERO-Goal | 10 | 10 | 100 |
| LIBERO-10 | 10 | 10 | 100 |
| 合计（Total） | 40 | – | 400 |

成功率依据本附录开头定义的基于完成谓词的规则计算。

### C.2 LIBERO-Pro 评测基准

LIBERO-Pro `[79]` 通过受控扰动扩展了 LIBERO 任务家族。我们评测四个任务家族：Spatial、Object、Goal 和 LIBERO-10。每个任务家族在两种扰动设定下进行评测，分别记为 T 和 S。T 指任务或指令重定向设定（task or instruction-redirection setting），其中指令被重定向至另一个有效的目标物体或目标条件。S 指交换或位置交换设定（swap or position-swap setting），其中指令保持不变，而物体的初始位置被交换或重新排列。

我们评测八个 LIBERO-Pro 单元：Spatial-T、Spatial-S、Object-T、Object-S、Goal-T、Goal-S、LIBERO-10-T 和 LIBERO-10-S。每个单元包含 10 个任务。与 LIBERO 相同，种子 $s_{0}$（seed 0）仅用于探索任务并构建任务专属记忆（Task Specific Memory）；报告的评测使用种子 $s_{1}$–$s_{10}$，它们会检索所保存的任务专属记忆（Task Specific Memory）并在新的初始状态下进行接地。因此，每个单元包含 $10 \text{ 个任务} \times 10 \text{ 个评测种子} = 100$ 次报告的 rollout，总计 800 次报告的 rollout。

**表 11：** LIBERO-Pro 评测协议。

| 评测单元（Evaluation cell） | 任务数 | 每任务评测种子数 | 报告 rollout 数 |
| --- | --- | --- | --- |
| Spatial-T | 10 | 10 | 100 |
| Spatial-S | 10 | 10 | 100 |
| Object-T | 10 | 10 | 100 |
| Object-S | 10 | 10 | 100 |
| Goal-T | 10 | 10 | 100 |
| Goal-S | 10 | 10 | 100 |
| LIBERO-10-T | 10 | 10 | 100 |
| LIBERO-10-S | 10 | 10 | 100 |
| 合计（Total） | 80 | – | 800 |

表 11 汇总了该评测矩阵。成功率依据本附录开头定义的基于完成谓词的规则计算。

### C.3 RoboCasa 评测基准

RoboCasa365 将评测扩展到了厨房家居操作场景。我们使用 RoboCasa365 的 `target50` 划分，该划分包含三个任务组：Atomic-Seen、Composite-Seen 和 Composite-Unseen。Atomic-Seen 包含 18 个原子任务，对应短程厨房操作。Composite-Seen 包含 16 个组合任务，其任务模板也出现在预训练集中。Composite-Unseen 包含 16 个组合任务，其任务模板被留出未进入预训练集，仅出现在目标评测中。此处的“seen”和“unseen”指的是任务模板是否出现在预训练集中，而非具体的 episode、轨迹或场景是否曾被观测到。

RoboCasa365 对全部三个划分中的每个任务使用五个留出评测种子 $s_{1}$–$s_{5}$。种子 $s_{0}$（seed 0）仅用于探索和构建任务专属记忆（Task Specific Memory），不计入评测。这为 Atomic-Seen 带来 $18 \times 5 = 90$ 次 rollout，为两个组合划分各带来 $16 \times 5 = 80$ 次 rollout，50 个任务总计 250 次 rollout（表 12）。全部三个规划器——GPT-5.5、Opus-4.7 和 GPT-6 Astra——均使用该协议。总体成功率给予每个任务相同的权重；由于所有任务均具有五个评测种子，因此该指标等于在全部 250 次 rollout 上汇总计算的成功率。

**表 12：** RoboCasa365 评测协议。

| 划分（Split） | 任务数 | 每任务评测种子数 | 报告 rollout 数 |
| --- | --- | --- | --- |
| Atomic-Seen | 18 | 5 | 90 |
| Composite-Seen | 16 | 5 | 80 |
| Composite-Unseen | 16 | 5 | 80 |
| 合计（Total） | 50 | 5 | 250 |

成功率依据本附录开头定义的基于完成谓词的规则计算。

### C.4 RoboTwin Clean-to-Randomized 评测基准

RoboTwin C2R 是一个包含 50 个任务的双臂操作基准测试。任务集涵盖抓取与放置、堆叠、排序、交接、双臂搬运、铰接物体交互、按压与点击、旋转、扫描以及容器放置等行为。

RoboTwin C2R 采用独立的 Clean-to-Randomized 协议。对于每个任务，任务专属记忆（Task Specific Memory）轨迹获取自 `demo_clean` 设定下的一个经官方脚本化专家验证的种子。随后，评测直接在官方 `demo_randomized` 设定下使用五个经脚本化专家验证的随机化种子执行。专家验证步骤仅用于确保采样得到的任务实例在官方任务定义下是可行的；该步骤独立于我们的方法，且不会使用 Harness VLA 的 rollout 来筛选种子。在随机化设定下不进行任何额外的轨迹搜索、微调或任务级适配。该协议评测的是从 clean 设定轨迹向随机化任务实例的零样本（zero-shot）迁移能力。

我们评测了全部 50 个 RoboTwin C2R 任务。每个任务在 `demo_randomized` 设定下使用 5 个种子进行评测，共计产生 $50 \times 5 = 250$ 次报告的 rollout（表 13）。

**表 13：** RoboTwin clean-to-randomized 评测协议。

| 协议（Protocol） | 任务数 | 每任务评测种子数 | 报告 rollout 数 |
| --- | --- | --- | --- |
| RoboTwin C2R | 50 | 5 | 250 |

成功率依据本附录开头定义的基于完成谓词的规则计算，其中的完成谓词由官方 RoboTwin C2R 特定任务评测器提供。

### C.5 评测基准汇总

表 14 汇总了各个评测基准的规模。LIBERO 和 LIBERO-Pro 仅使用种子 $s_{0}$（seed 0）构建任务专属记忆（Task Specific Memory），并在每个任务的十个留出种子 $s_{1}$–$s_{10}$ 上报告评测结果。RoboCasa365 采用相同的参考种子约定，并在全部三个划分上对每个任务使用五个留出种子 $s_{1}$–$s_{5}$ 进行评测。RoboTwin C2R 采用 clean-to-randomized 评测，其中任务专属记忆（Task Specific Memory）获取自一个经专家验证的 `demo_clean` 种子，并在经专家验证的 `demo_randomized` 种子上进行评测。

**表 14：** 评测基准汇总。

| 基准测试（Benchmark） | 任务数 | 每任务试验次数（Trials/task） | 报告 rollout 数 |
| --- | --- | --- | --- |
| LIBERO | 40 | 10 | 400 |
| LIBERO-Pro | 80 | 10 | 800 |
| RoboCasa365 | 50 | 5 | 250 |
| RoboTwin C2R | 50 | 5 | 250 |

---

## 附录 D VLA 模型实例化（VLA Model Instantiations）

我们在不同基准测试中实例化了不同的视觉-语言-动作（VLA）模型，并在 Harness VLA 约束框架（harness）内将它们统一抽象为单一的富接触原语 `vla_act`。

### D.1 $\pi_{\mathrm{RLinf}}$：RLinf 发布的 LIBERO 检查点

在 LIBERO 与 LIBERO-Pro 上，我们使用 RLinf 发布的 `pi05_libero130_fullshot` 检查点（记为 $\pi_{\mathrm{RLinf}}$）作为冻结的视觉-语言-动作策略。该模型基于 $\pi_{0.5}$ 架构，我们在 Harness VLA 约束框架（harness）内直接采用这一官方 $\pi_{0.5}$-SFT 检查点作为冻结的 `vla_act` 富接触执行原语。

**架构（Architecture）。**
$\pi_{\mathrm{RLinf}}$ 遵循 $\pi_{0.5}$ 视觉-语言-动作架构，将包括视觉观测 $I_{t}$、语言指令 $\ell$ 和机器人状态 $q_{t}$ 在内的多模态输入编码为统一的 Transformer 表征。该模型从预训练的视觉-语言主干网络初始化，并通过监督学习对齐到机器人动作空间。与 $\pi_{0.5}$ 一致，$\pi_{\mathrm{RLinf}}$ 支持层级化推理，即在单一策略内对高层语义子任务预测与底层动作生成进行联合建模。

**动作建模（Action Modeling）。**
$\pi_{\mathrm{RLinf}}$ 采用 $\pi_{0.5}$ 引入的两阶段推理范式。给定观测与语言指令后，模型首先预测高层子任务 $\hat{\ell}$（例如 “pick up the plate”，即“拿起盘子”），随后以此为条件生成底层动作。底层策略输出连续动作块（action chunks） $a_{t:t+H}$，该动作块既可通过 FAST 分词（tokenization）表示，也可通过基于流的连续建模表示，从而实现稳定的富接触操作。

**训练（Training）。**
该模型遵循 $\pi_{0.5}$ 训练协议在 LIBERO-130 数据集上进行监督微调（SFT），得到官方 $\pi_{0.5}$-SFT 检查点。在本工作中，未进行任何额外训练或自适应调整，评测期间该模型以完全冻结的方式使用。

**性能（Performance）。**
在 LIBERO 基准测试上，$\pi_{\mathrm{RLinf}}$ 取得了 95.3% 的成功率，展现出很强的分布内（in-distribution）操作能力。在引入指令扰动与组合变化的 LIBERO-Pro 上，性能下降至 50.0%，表明其对分布偏移具有敏感性。

**在本工作中的作用（Role in This Work）。**
在本文中，$\pi_{\mathrm{RLinf}}$ 在 Harness VLA 约束框架（harness）内作为冻结的底层执行模块，充当 LIBERO 与 LIBERO-Pro 任务的富接触操作原语。

### D.2 RLDX-1

RLDX-1 用于 RoboCasa365 中的厨房操作任务。它是一个大规模视觉-语言-动作（VLA）基础模型，旨在面向多种机器人本体（embodiment）实现通用灵巧操作。在本工作中，我们直接使用官方 RLDX-1 检查点并在评测期间保持模型完全冻结，将其视为 Harness VLA 约束框架（harness）中的 `vla_act` 富接触执行原语。

**架构（Architecture）。**
RLDX-1 采用多流动作 Transformer（Multi-Stream Action Transformer，MSAT）作为其核心动作建模架构。系统首先使用基于 Qwen3-VL 8B 的视觉-语言模型（VLM）编码多帧视频观测与语言指令，并通过认知 token（cognition tokens）提取与动作相关的表征。此外，模型引入了记忆模块以聚合历史认知特征，生成历史感知表征。动作模型构建在 MSAT 之上，解耦认知流与动作流，并在物理信号可用时可选地引入物理流。这些流通过跨流自注意力（cross-stream self-attention）进行联合建模，从而实现视觉、语言、状态与物理信号的统一处理。

**动作建模（Action Modeling）。**
RLDX-1 使用流匹配扩散 Transformer（flow-matching diffusion transformer）进行连续动作预测。模型学习一个将噪声动作轨迹映射到干净动作序列的速度场（velocity field），并通过迭代去噪生成未来动作。在推理阶段，模型以分块方式生成动作块（action chunks），并按顺序执行部分动作块以实现稳定的闭环控制。当物理信号可用时，模型还会对其联合建模，从而提升富接触操作能力。

**训练（Training）。**
本工作直接使用官方 RLDX-1 检查点，在评测期间冻结全部参数，不进行任何额外训练或微调。该模型在其原始流水线中已完成多阶段训练，此处作为统一的执行策略使用。

**性能（Performance）。**
在 RoboCasa365 基准测试上，RLDX-1 在 Atomic-Seen 任务上取得 60.0%、在 Composite-Seen 任务上取得 21.3%、在 Composite-Unseen 任务上取得 5.0%，整体加权成功率为 30.0%。这些结果表明其在原子级富接触操作任务上表现强劲，但在组合式与分布外（out-of-distribution）设置下性能显著退化。

**在本工作中的作用（Role in This Work）。**
在本文中，RLDX-1 在 Harness VLA 约束框架（harness）内作为冻结的底层执行模块，充当 RoboCasa365 厨房操作任务的富接触操作原语。

### D.3 LingBot-VLA

LingBot-VLA [70] 是我们用于双臂操作的 RoboTwin 后端背后的视觉-语言-动作模型。它是一个大规模 VLA 基础模型，旨在实现跨多种真实世界机器人本体的连续控制。在本工作中，我们将经过 RoboTwin 后训练（post-trained）的 LingBot-VLA 检查点作为 Harness VLA 约束框架（harness）内的冻结底层执行模块。

**架构（Architecture）。**
该模型构建在预训练的 Qwen2.5-VL 视觉-语言主干之上，并扩展了混合 Transformer（Mixture-of-Transformers，MoT）架构，将视觉-语言推理与动作生成分离至各自的专用 Transformer 通路中。这些通路通过共享自注意力进行耦合，在缓解跨模态干扰的同时实现统一的多模态序列建模。此外，模型引入动作专家模块（action expert module），以多模态嵌入为条件预测连续控制信号。

**动作建模（Action Modeling）。**
LingBot-VLA 采用流匹配（flow-matching）形式进行连续动作预测。为提高长程操作的时间一致性，它采用分块动作解码（chunked action decoding），在单次前向传播中自回归地预测固定长度的动作序列。动作块大小设为 $T=50$，从而实现稳定且时间连贯的控制。

**训练（Training）。**
模型首先在横跨 9 种机器人本体采集的大规模真实世界双臂遥操作数据上进行预训练，以获得广泛的跨本体泛化能力。随后在 RoboTwin 操作轨迹上进一步进行监督微调（SFT），以专门适应双臂操作任务。完成这一后训练阶段后，该检查点在所有直接 VLA 与 Harness VLA 评测中均保持冻结。

**训练配置（Training Configuration）。**
我们在表 15 中汇总了控制后训练的关键超参数。这些参数对应本工作中报告的全部 LingBot-VLA 后训练实验所使用的配置。

**表 15：LingBot-VLA 在 RoboTwin 上的后训练配置。**

| 类别 | 参数 | 配置 |
| :--- | :--- | :--- |
| 优化（Optimization） | 优化器（Optimizer） | AdamW |
| 优化（Optimization） | 学习率（Learning rate） | $1\times 10^{-4}$ |
| 优化（Optimization） | 视觉编码器学习率（Vision encoder LR） | $1\times 10^{-6}$ |
| 优化（Optimization） | 权重衰减（Weight decay） | 0 |
| 优化（Optimization） | 损失函数（Loss function） | L1 流匹配（`L1_FM`） |
| 序列建模（Sequence Modeling） | 动作块大小（Chunk size） | 50 |
| 序列建模（Sequence Modeling） | 最大序列长度（Max sequence length） | 2048 |
| 序列建模（Sequence Modeling） | 流步数（Flow steps） | 10 |
| 序列建模（Sequence Modeling） | 最大动作维度（Max action dimension） | 75 |
| 序列建模（Sequence Modeling） | 最大状态维度（Max state dimension） | 75 |
| 训练设置（Training Setup） | 全局批大小（Global batch size） | 256 |
| 训练设置（Training Setup） | 图像分辨率（Image resolution） | $224\times 224$ |
| 训练设置（Training Setup） | 相机视角（Camera views） | top + wrist left + wrist right |
| 系统（System） | 精度（Precision） | 混合精度（`bf16/fp32`） |
| 系统（System） | 分布式训练（Distributed training） | `FSDP2` |

**性能（Performance）。**
在 RoboTwin 随机化评测设置下，LingBot-VLA 在直接冻结智能体配置（即作为不带智能体级分解或外部规划的独立策略）中取得 50.4% 的成功率。该直接基线不同于主表中的外部 $\pi_{0.5}$ 对比：LingBot-VLA 是 Harness VLA 使用的面向 RoboTwin 专化的冻结 VLA 后端，而 $\pi_{0.5}$ 是代表性的外部 VLA 基线。这一结果表明，在进行智能体级分解之前，LingBot-VLA 已具备强大且稳定的富接触操作能力。

**在本工作中的作用（Role in This Work）。**
在本文中，LingBot-VLA 在 Harness VLA 内作为冻结的执行模块，充当 RoboTwin 双臂控制的底层富接触操作原语。

### D.4 统一抽象（Unified Abstraction）

在所有基准测试中，异构的视觉-语言-动作模型被统一抽象为可互换的富接触执行原语。LLM 规划器负责语义落地（semantic grounding）、空间分解与长程任务规划，而每个 VLA 仅在当前观测条件下被调用，以执行局部交互操作。

---

## 附录 E 智能体提示词规范（Agent Prompt Specification）

本附录规定了 Harness VLA 中 LLM 规划器所使用的任务提示词。该提示词不仅仅是自然语言任务指令，更是每次 rollout 前交给智能体的操作手册：它定义了文件介导的交互协议、可用于感知的观测文件、允许的原语词汇表、冻结 VLA 原语的接口、任务专属记忆（Task Specific Memory）的使用方式，以及为确保可复现性而必须写入的输出产物。

所有基准测试的提示词均遵循共享核心（shared-core）设计。单一的基准无关提示词模板定义智能体的职责，每个基准测试再填充与成功谓词、机器人本体、相机文件、原语模式（primitive schemas）、VLA 后端、任务专属记忆（Task Specific Memory）路径以及已知恢复规则相对应的槽位。这种共享结构十分重要，因为论文中的实证对比在 LIBERO / LIBERO-Pro、RoboCasa365 和 RoboTwin C2R 上评测的是同一个智能体约束框架（harness），而非为每个环境手工编写互不相关的控制器。

### E.1 共享提示词核心（Shared Prompt Core）

共享提示词采用第二人称书写，因为它直接面向智能体发出指令。其首段定义了智能体角色：

```text
You are an LLM-in-the-loop hybrid manipulation agent for {BENCHMARK}.
A benchmark driver is already running and waiting for your commands.
Your job is to complete the task by reading the task state, localizing
objects from perception, choosing and executing available primitives,
invoking the VLA when contact-rich behavior is needed, and writing a
reproducible audit.
```

> **中文译文：**
> 你是面向 `{BENCHMARK}` 的 LLM 在环（LLM-in-the-loop）混合操作智能体。基准测试驱动程序已在运行中，正在等待你的指令。你的职责是：读取任务状态、基于感知定位物体、选择并执行可用原语、在需要富接触行为时调用 VLA，并撰写可复现的审计记录，从而完成任务。

共享提示词的其余部分按表 16 汇总的模块组织。每个模块均出现在所有基准提示词中，而面向具体基准的提示词则填入具体字段，例如 `state.libero_terminated`、`state.success`、`eval_success`、相机名称以及原语模式。

**表 16：智能体任务提示词中的共享模块。每个基准专属提示词均保留该结构并填入环境专属细节。**

| 提示词模块（Prompt module） | 提供给智能体的信息（Information given to the agent） |
| :--- | :--- |
| 角色与成功信号（Role and success signal） | 闭环控制；优化基准测试谓词，而非视觉猜测。 |
| 感知隔离（Perception isolation） | 禁止访问真值位姿或仿真器内部信息；通过 RGB-D 与世界坐标图（world maps）进行定位。 |
| 基于文件的 REPL（File-based REPL） | 写入一条 JSON 指令，等待执行完成，读取更新后的产物，然后继续迭代。 |
| 原语词汇表（Primitive vocabulary） | 允许的原语模式与控制器语义，包括夹爪、机械臂及步长约定。 |
| VLA 分工（VLA division of labor） | VLA 负责富接触阶段；解析原语负责定位（grounding）、预置就位（staging）、搬运、释放与恢复。 |
| 任务语言（Task language） | 状态文件中的任务语言具有权威性；不得从文件名或索引推断任务。 |
| Seed 0 任务专属记忆（Seed 0 Task Specific Memory） | JSON 审计文件用于策略与失败模式；JSONL 轨迹用于原语执行顺序。 |
| 全局记忆（Global Memory） | 可复用的成功规则与失败观测，在 seed 0 任务专属记忆（Task Specific Memory）之外提供额外上下文。 |
| 闭环恢复（Closed-loop recovery） | 每执行一个原语后均核验状态、日志、RGB 与几何信息；先诊断再重试。 |
| 预算与重置策略（Budget and reset policy） | 跟踪预算与重置策略；严格评测中禁用重置。 |
| 输出规范（Output discipline） | 无论 rollout 成功或失败，均须写入审计文件与指令轨迹。 |

### E.2 感知与文件介导控制（Perception and File-Mediated Control）

共享提示词明确规定了感知隔离，明令禁止访问特权信息（例如物体真值位姿或仿真器内部状态），以强制执行真实的部分可观测设置，并防止决策过程中任何对 oracle 级环境访问的依赖。智能体从状态文件接收物体名称与本体感觉信息，但不会得到物体坐标。它必须通过在 RGB 图像中选择像素并索引对应的预计算世界坐标图来定位实体，从而将所有空间推理建立在感知输入之上，而非隐藏状态变量之上。通用的定位指令如下：

```text
1. Identify the relevant object, fixture, target surface, or relation
   landmark from RGB.
2. Pick pixels on the visible surface of that entity.
3. Index the matching precomputed world map at those pixels.
4. Sample multiple stable pixels and use a robust statistic, typically
   the median.
5. Avoid rims, object edges, table gaps, holes, reflections, and
   background pixels.
6. Re-localize whenever the robot, camera, object, base, fixture, or
   grasp state changes.
```

> **中文译文：**
> 1. 从 RGB 图像中识别相关物体、固定装置（fixture）、目标表面或关系地标。
> 2. 在该实体的可见表面上选取像素。
> 3. 在这些像素位置索引对应的预计算世界坐标图（world map）。
> 4. 采样多个稳定像素并使用稳健统计量（通常为中位数）。
> 5. 避开边缘轮廓、物体边界、桌面缝隙、孔洞、反光及背景像素。
> 6. 每当机器人、相机、物体、底座、固定装置或抓取状态发生变化时，均须重新定位。

该感知规则与全篇论文一致的 REPL 风格执行契约配对使用：

```text
1. Write one JSON command to {WORKDIR}/command.json.
2. Wait until the driver finishes that primitive, typically via
   done_NN.flag, log_NN.json, or a benchmark-specific terminal file.
3. Read the new state_NN.json, log_NN.json, images, depth maps, and
   world maps.
4. Decide the next command from the new evidence.
```

> **中文译文：**
> 1. 向 `{WORKDIR}/command.json` 写入一条 JSON 指令。
> 2. 等待驱动程序完成该原语的执行（通常通过 `done_NN.flag`、`log_NN.json` 或基准专属终止文件判定）。
> 3. 读取新的 `state_NN.json`、`log_NN.json`、图像、深度图以及世界坐标图。
> 4. 根据新观测到的证据决定下一条指令。

因此，该提示词强制执行了与约束框架（harness）描述中相同的闭环行为：每一次原语调用都被视为一次实验，必须在发出下一条指令之前观测其结果。

### E.3 Seed 0 任务专属记忆（Seed 0 Task Specific Memory）

提示词中与记忆最相关的部分是关于如何使用 seed 0 任务专属记忆（Task Specific Memory）的指令。任务专属记忆（Task Specific Memory）并非用于原样回放的普通演示，而是一种将语义策略与具体原语执行分离的结构化记忆对象。

在各个基准测试中，提示词指示智能体查找两个互补文件：

```text
{TASK}_s0.json (Task Specific Memory audit JSON)
{TASK}_s0.jsonl (Task Specific Memory command JSONL)
```

> **中文译文：**
> `{TASK}_s0.json`（任务专属记忆（Task Specific Memory）审计 JSON）
> `{TASK}_s0.jsonl`（任务专属记忆（Task Specific Memory）指令 JSONL）

JSON 文件是 seed 0 rollout 的审计与策略摘要。它记录参考运行的结果，并提供关于求解策略、有效原语选择、恢复决策以及探索期间观察到的失败模式的高层说明。它不会被作为动作轨迹回放；相反，智能体在查阅 JSONL 指令轨迹以获取具体原语顺序之前，先用它来理解参考解。视具体基准测试而定，该 JSON 包含 rollout 结果、成功状态、指令或步数统计、策略备注、失败观测以及最终状态摘要。

JSONL 文件是可执行指令轨迹。每一行存储一条智能体在参考 rollout 期间发出的 JSON 原语。智能体读取该轨迹以恢复解决方案的程序化结构：原语调用顺序、解析动作与 VLA 动作之间的选择、VLA 调用的次数与位置，以及感知、预置就位、富接触执行、搬运、释放和验证之间的切换点。该轨迹被用作结构先验而非待回放的轨迹；所有空间参数在执行前都会根据当前观测重新接地（re-ground）。

提示词向智能体给出以下规则：

```text
Use the JSON audit to understand why the strategy worked and what to
avoid. Use the JSONL trace to understand what was executed and in what
order. Reuse the Task Specific Memory procedural structure, but never replay literal
coordinates. Previous xyz, xy, quat, pixel locations, base poses, and
fixture coordinates belong to the seed 0 scene. Re-localize every current
object, destination, support surface, relation landmark, and fixture from
the current images and world maps.
```

> **中文译文：**
> 使用 JSON 审计文件理解该策略为何有效以及应避免什么。使用 JSONL 轨迹理解执行了什么以及以何种顺序执行。复用任务专属记忆（Task Specific Memory）的程序化结构，但绝不要回放字面坐标。先前的 `xyz`、`xy`、`quat`、像素位置、底座位姿和固定装置坐标均属于 seed 0 场景。必须从当前图像与世界坐标图中重新定位当前的每一个物体、目的地、支撑表面、关系地标与固定装置。

该规则是第 2.2 节中任务专属记忆（Task Specific Memory）在提示词层面的实现。它使规划器能够迁移成功解的结构，同时将所有几何信息落地到当前 rollout 中。

### E.4 全局记忆（Global Memory）

全局记忆（Global Memory）补充了 seed 0 任务专属记忆（Task Specific Memory）。任务专属记忆（Task Specific Memory）是任务专属的程序化上下文：它记录单次参考 rollout 的 JSON 审计与 JSONL 指令轨迹。全局记忆（Global Memory）则是任务无关的。它存储面向固定原语库的可复用成功规则与失败模型，包括已知的 VLA 运行条件、空抓失败、虚假视觉成功、不稳定预置就位及恢复模式。它在闭环执行期间作为上下文指导使用，而非作为动作轨迹回放。

```text
Use Global Memory to check:
1. known success rules for VLA and analytic primitives;
2. known failure models before repeating or repairing an action;
3. empty grasps, wrong-object attempts, false visual success, and
   unstable staging;
```

> **中文译文：**
> 使用全局记忆（Global Memory）检查：
> 1. VLA 与解析原语的已知成功规则；
> 2. 在重复或修复某个动作前的已知失败模型；
> 3. 空抓、误抓错误物体、虚假视觉成功以及不稳定的预置就位；

### E.5 面向具体基准的提示词实例化（Benchmark-Specific Prompt Instantiations）

表 17 与表 18 汇总了共享提示词如何面向各基准测试进行实例化。我们将实例化拆分为接口级字段与环境上下文字段：前者指定成功谓词、冻结 VLA 入口点以及所需的审计产物；后者记录为每个基准测试特化共享提示词的本体与控制假设。

**表 17：各基准测试中的接口级提示词实例化。在正文中，异构的 VLA 原语名称被抽象为统一的 `vla_act` 接口。**

| 基准测试（Benchmark） | 成功信号（Success signal） | VLA 接口（VLA interface） | 输出产物（Output artifacts） |
| :--- | :--- | :--- | :--- |
| LIBERO / LIBERO-Pro | `libero_terminated` | `vla_act` | 指令 JSONL；审计 JSON |
| RoboCasa365 | `success` | `vla_act` | 指令 JSONL；审计 JSON |
| RoboTwin C2R | `eval_success` | `vla_act` | 指令 JSONL；审计 JSON |

**表 18：基准专属提示词提供的环境上下文。**

| 基准测试（Benchmark） | 环境专属提示词特化（Environment-specific prompt specialization） |
| :--- | :--- |
| LIBERO / LIBERO-Pro | 单臂桌面操作；固定 `agentview` 与移动腕部相机 RGB-D/世界坐标图观测；富接触步骤后由智能体端执行搬运、释放及视觉验证。 |
| RoboCasa365 | 移动厨房操作；可用底座运动以触及远处固定装置；底座移动后智能体需重新定位；面向固定装置的预置就位，以及对达到步数上限但仍在推进的接触尝试进行续跑，均作为操作策略的一部分。 |
| RoboTwin C2R | 双臂操作；手动运动指令绑定至指定机械臂；头部及左右腕部观测提供感知；手动原语支持观测刷新、非抓取运动、释放、终止以及围绕富接触尝试的恢复操作。 |

**LIBERO / LIBERO-Pro。**
标准 LIBERO 与 LIBERO-Pro 共享 LIBERO 系列提示词：

```text
You are an LLM-in-the-loop hybrid driver for the LIBERO PRO/LIBERO
benchmark.
This instantiation specializes the shared prompt for single-arm tabletop manipulation.
It defines the LIBERO observation files used for perception-based grounding, including
the fixed agentview RGB-D/world-map files and the moving wrist-camera files used for
close-range re-localization. The unified vla_act interface is used for
contact-rich steps, including grasping and closed-loop articulated-object, button, or knob
manipulation. After contact is established, the agent remains responsible for target
identification, scene re-localization, free-space transport, release, and progress
verification.
```

> **中文译文：**
> 你是面向 LIBERO PRO/LIBERO 基准测试的 LLM 在环混合驱动器。
> 该实例化面向单臂桌面操作特化了共享提示词。它定义了用于基于感知定位的 LIBERO 观测文件，包括固定的 `agentview` RGB-D/世界坐标图文件，以及用于近距离重新定位的移动腕部相机文件。统一的 `vla_act` 接口用于富接触步骤，包括抓取以及闭环的铰接物体、按钮或旋钮操作。接触建立后，智能体仍负责目标识别、场景重新定位、自由空间搬运、释放及进度验证。

**RoboCasa365。**
RoboCasa 提示词面向移动厨房操作实例化共享结构：

```text
You are an LLM-in-the-loop hybrid driver for the RoboCasa365 kitchen
benchmark.
This instantiation adds mobile-base staging to the shared manipulation loop. The agent
grounds objects and fixtures from RGB-D/world-map observations, uses
navigate_to for coarse base placement, and uses move_base for
small local corrections. Because base motion changes the robot viewpoint and the
relative arm workspace, the prompt emphasizes re-localization after navigation before
continuing manipulation.
The unified vla_act interface provides the contact-rich primitive. The VLA
instruction is the full task language, and the planner decides whether to invoke it
after local staging or during broader whole-body interaction. A capped but
still-progressing VLA call is handled as a continuation case rather than an immediate
failure, so the same VLA call can be
continued instead of being interrupted by manual commands.
```

> **中文译文：**
> 你是面向 RoboCasa365 厨房基准测试的 LLM 在环混合驱动器。
> 该实例化在共享操作循环中增加了移动底座预置就位。智能体根据 RGB-D/世界坐标图观测定位物体与固定装置，使用 `navigate_to` 进行粗略底座放置，并使用 `move_base` 进行小幅局部修正。由于底座移动会改变机器人视角与相对机械臂工作空间，提示词强调在导航后继续操作前须重新定位。
> 统一的 `vla_act` 接口提供富接触原语。VLA 指令为完整任务语言，规划器决定在局部预置就位之后还是在更广泛的全身交互期间调用它。达到步数上限但仍在推进的 VLA 调用被视为续跑情形而非立即失败，因此可以继续同一 VLA 调用，而不会被手动指令打断。

**RoboTwin C2R。**
RoboTwin 提示词面向双臂操作实例化共享核心：

```text
You are an LLM-in-the-loop hybrid manipulation agent for the RoboTwin
benchmark.
This instantiation specializes the prompt for a dual-arm setting. Manual motion
commands include explicit left/right arm binding, and the observation stream includes
head and left/right wrist views with corresponding depth and world-map files. The
driver reports the official RoboTwin success signal through eval_success and
writes a terminal final.json when the rollout exits.
The contact-rich interface is exposed as vla_act. This primitive is used
for grasp formation, re-grasping, handover grasps, bimanual grasp
formation, and other contact-rich phases. Manual primitives are used around these VLA
attempts for observation refresh, non-grasp motion, release, termination, and recovery.
RoboTwin additionally requires a diagnosis Markdown file for post-hoc analysis.
```

> **中文译文：**
> 你是面向 RoboTwin 基准测试的 LLM 在环混合操作智能体。
> 该实例化面向双臂设置特化了提示词。手动运动指令包含显式的左/右臂绑定，观测流包含头部与左/右腕部视角及其对应的深度图和世界坐标图文件。驱动程序通过 `eval_success` 报告 RoboTwin 官方成功信号，并在 rollout 退出时写入终止文件 `final.json`。
> 富接触接口以 `vla_act` 形式暴露。该原语用于抓取形成、重新抓取、交接抓取、双臂抓取形成以及其他富接触阶段。围绕这些 VLA 尝试，手动原语用于观测刷新、非抓取运动、释放、终止与恢复。RoboTwin 还额外要求生成一份诊断 Markdown 文件以供事后分析。

### E.6 精简提示词骨架（Compact Prompt Skeleton）

为完整起见，以下清单展示了支撑全部四个提示词文件的精简共享骨架。基准专属提示词将花括号中的槽位替换为上文所述的具体值。

```text
You are an LLM-in-the-loop hybrid manipulation agent for {BENCHMARK}.
The benchmark driver is already running in {WORKDIR}. Complete the task
by reading state and perception files, localizing task entities from RGB
and world maps, invoking only the allowed primitives, using the frozen VLA
for contact-rich behavior, and writing a reproducible audit.
1. ROLE AND SUCCESS SIGNAL
You are a closed-loop controller. Optimize {SUCCESS_SIGNAL}, not a visual
guess. Continue until success, budget exhaustion, or unrecoverability.
2. PERCEPTION ISOLATION
Do not query simulator object poses or hidden task initialization. Use
RGB for semantic identity and depth/world maps for metric localization.
Re-localize after every object, camera, robot, base, or grasp change.
3. FILE-BASED REPL
Write one JSON command to {WORKDIR}/command.json. Wait for the driver
result. Read state_NN.json, log_NN.json, images, depth maps, and world
maps. Then decide the next command.
4. PRIMITIVE VOCABULARY
Use only {PRIMITIVE_SCHEMAS}. Preserve exact syntax and controller
semantics, including gripper sign, arm binding, chunk budgets, and step
costs.
5. DIVISION OF LABOR BETWEEN YOU AND THE VLA
Use {VLA_PRIMITIVE} for grasping, re-grasping, articulated contact,
insertion, pressing, seating, and other contact-rich phases. Use analytic
primitives for grounding, staging, free-space transport, release,
verification, and recovery.
6. TASK LANGUAGE
Read task_language from the state file. It is authoritative. Do not infer
the task from filenames, object lists, task indices, or neighboring
Task Specific Memory files.
7. SEED 0 TASK SPECIFIC MEMORY AND GLOBAL MEMORY
Read the task-matched seed 0 Task Specific Memory audit JSON to understand
why the task-specific strategy worked and what failed. Read the seed 0
Task Specific Memory JSONL to recover what was executed and in what
order. Read Global Memory for cross-task success rules and failure models.
Use Task Specific Memory as the task-specific procedural skeleton, but use
Global Memory and current perception to decide when to re-ground, verify,
recover, or stop. Never replay literal coordinates.
8. CLOSED-LOOP VERIFICATION AND RECOVERY
After every command, inspect state, logs, RGB, and world maps. Diagnose
wrong-object selection, poor stance, VLA miss, short placement, hidden
predicate failure, or unrecoverable displacement before acting again.
9. BUDGET, RESET, AND TERMINATION
Track the benchmark budget and reset policy. Do not reset in strict
evaluation. Stop only on success, budget exhaustion, or unrecoverability.
10. OUTPUT DISCIPLINE
Write the required audit JSON and command-trace JSONL. The audit JSON
records the benchmark success status and the final outcome fields used
for evaluation and success-rate computation. The JSONL trace records the
agent’s executed primitive commands in order, enabling inspection and
analysis of the agent’s decision process.
11. OPERATING LOOP
Read prompt, state, task language, perception, Task Specific Memory, and
Global Memory. Localize entities. Execute one primitive. Observe. Recover.
Repeat. Write outputs.
```

> **中文译文：**
> 你是面向 `{BENCHMARK}` 的 LLM 在环混合操作智能体。基准测试驱动程序已在 `{WORKDIR}` 中运行。请通过读取状态与感知文件、从 RGB 和世界坐标图定位任务实体、仅调用允许的原语、使用冻结 VLA 处理富接触行为并撰写可复现的审计记录来完成任务。
>
> 1. **角色与成功信号**：你是一个闭环控制器。请优化 `{SUCCESS_SIGNAL}`，而非依赖视觉猜测。持续运行直至成功、预算耗尽或不可恢复。
> 2. **感知隔离**：不得查询仿真器物体位姿或隐藏的任务初始化信息。使用 RGB 进行语义识别，使用深度图/世界坐标图进行度量定位。在每一次物体、相机、机器人、底座或抓取发生变化后均须重新定位。
> 3. **基于文件的 REPL**：向 `{WORKDIR}/command.json` 写入一条 JSON 指令。等待驱动程序返回结果。读取 `state_NN.json`、`log_NN.json`、图像、深度图与世界坐标图，然后决定下一条指令。
> 4. **原语词汇表**：仅使用 `{PRIMITIVE_SCHEMAS}`。严格保持准确的语法与控制器语义，包括夹爪正负号、机械臂绑定、块预算（chunk budgets）及步数代价。
> 5. **你与 VLA 的分工**：使用 `{VLA_PRIMITIVE}` 执行抓取、重新抓取、铰接接触、插入、按压、落座（seating）以及其他富接触阶段。使用解析原语执行定位、预置就位、自由空间搬运、释放、验证与恢复。
> 6. **任务语言**：从状态文件读取 `task_language`，它是权威来源。不得从文件名、物体列表、任务索引或相邻的任务专属记忆（Task Specific Memory）文件推断任务。
> 7. **Seed 0 任务专属记忆（Task Specific Memory）与全局记忆（Global Memory）**：读取与任务匹配的 seed 0 任务专属记忆（Task Specific Memory）审计 JSON，以理解任务专属策略为何有效以及哪些地方失败了。读取 seed 0 任务专属记忆（Task Specific Memory）JSONL，以恢复执行了哪些原语及其顺序。读取全局记忆（Global Memory）以获取跨任务成功规则与失败模型。将任务专属记忆（Task Specific Memory）作为任务专属的程序化骨架，同时结合全局记忆（Global Memory）与当前感知来决定何时重新定位、验证、恢复或停止。绝不要回放字面坐标。
> 8. **闭环验证与恢复**：每条指令执行后，检查状态、日志、RGB 与世界坐标图。在再次行动前，诊断是否出现误选物体、站位不佳、VLA 未命中、放置过短、隐藏谓词失败或不可恢复的位移。
> 9. **预算、重置与终止**：跟踪基准测试预算与重置策略。在严格评测中禁止重置。仅在成功、预算耗尽或不可恢复时停止。
> 10. **输出规范**：写入所需的审计 JSON 与指令轨迹 JSONL。审计 JSON 记录基准测试成功状态及用于评测与成功率计算的最终结果字段。JSONL 轨迹按顺序记录智能体执行的原语指令，以便检查和分析智能体的决策过程。
> 11. **运行循环**：读取提示词、状态、任务语言、感知信息、任务专属记忆（Task Specific Memory）与全局记忆（Global Memory）。定位实体。执行一个原语。观测。恢复。重复。写入输出。

这种结构化提示词设计将通用的 Harness VLA 运行协议与面向具体基准的假设解耦，为在更多操作基准测试中构建智能体提示词提供了可复用的模板。

---

## 附录 F 原语使用统计（Primitive Usage Statistics）

表 19 汇总了 Harness VLA（CC）在 LIBERO Pro 系列、RoboTwin C2R 与 RoboCasa365 运行中所发出的原语调用。我们遵循表 9 中的分类法与可用性汇总来报告规范原语名称（canonical primitive names）：所有面向具体后端的 VLA 调用均合并至统一的 `vla_act` 原语，实现层面的运动宏被折叠至其对外暴露的解析原语，而渲染、重置、笔记与空操作（no-ops）等非操作辅助调用均已排除。百分比在各环境的操作原语总调用次数内计算。

使用模式支持了预期的非对称分解。在 LIBERO 中，解析原语占主导地位：仅 `move_to` 就占调用总数的 61.8%，而 `vla_act` 占 15.8%。这与任务的桌面结构相符：VLA 主要用于建立富接触抓取或固定装置交互，此后大部分 rollout 由解析搬运、夹爪控制和释放完成。RoboCasa365 的调用构成转向了移动预置就位与更长程的交互：`navigate_to` 与 `move_base` 合计占调用的 19.4%，而 `vla_act` 上升至 35.3%，因为厨房任务需要在更大场景中进行学习到的抓取、固定装置驱动及受约束放置。RoboTwin C2R 的 VLA 占比最高（47.4%），反映了双臂抓取与类交接接触，但解析原语在规划机械臂运动、释放及最终摆放方面仍略占多数。

表 20 在类别层面汇总了相同证据。在全部三种机器人本体上，冻结 VLA 均未被用作单体端到端控制器；而是在更大的解析脚手架（analytic scaffold）内作为富接触原语被调用。具体比例随本体与任务族变化，但定性分工保持稳定：解析原语处理可复现的几何与预置就位，而 `vla_act` 提供难以脚本化的学习型局部交互。

**表 19：各基准测试环境中的规范原语使用情况。每个单元格报告该环境内操作原语调用的次数与百分比。破折号（–）表示该原语未在对应环境中暴露。**

| 规范原语（Canonical primitive） | 类别（Kind） | LIBERO | RoboTwin C2R | RoboCasa365 |
| :--- | :--- | :---: | :---: | :---: |
| `move_to` | 解析复合（Analytic composite） | 6263 (61.8%) | 685 (40.9%) | 3004 (38.7%) |
| `move_pose` | 解析复合（Analytic composite） | 203 (2.0%) | – | – |
| `navigate_to` | 解析复合（Analytic composite） | – | – | 701 (9.0%) |
| `rotate_wrist` | 解析原子（Analytic atomic） | 44 (0.4%) | 1 (0.1%) | – |
| `rotate_pitch` | 解析原子（Analytic atomic） | 58 (0.6%) | – | 66 (0.8%) |
| `set_gripper` | 解析原子（Analytic atomic） | 1137 (11.2%) | 71 (4.2%) | 371 (4.8%) |
| `release` | 解析原子（Analytic atomic） | 831 (8.2%) | 124 (7.4%) | 76 (1.0%) |
| `move_base` | 解析原子（Analytic atomic） | – | – | 808 (10.4%) |
| `vla_act` | VLA | 1598 (15.8%) | 794 (47.4%) | 2746 (35.3%) |
| **总计（Total）** | | **10134 (100.0%)** | **1675 (100.0%)** | **7772 (100.0%)** |

**表 20：按类别分组的原语使用情况。解析原语同时包含复合目标到达控制器与原子设定点指令。**

| 原语类别（Primitive class） | LIBERO | RoboTwin C2R | RoboCasa365 |
| :--- | :---: | :---: | :---: |
| 解析原语（Analytic primitives） | 8536 (84.2%) | 881 (52.6%) | 5026 (64.7%) |
| VLA 原语，`vla_act` | 1598 (15.8%) | 794 (47.4%) | 2746 (35.3%) |

---

## 附录 G Flash 模式：生成与选择（Flash Mode: Generation and Selection）

**候选生成（Candidate generation）。**
对于每个任务，我们从每一条可用的成功智能体轨迹中编译一张卡片（card）。编译器核验基准测试成功标志，并按 suite、task 和 seed 匹配审计文件与指令轨迹。它将指令解析为物体关系，将其与有序的获取、释放和铰接物体交互对齐，并保留原语序列、策略提示词及非空间参数。保存的分割观测提供参考锚点（reference anchors）；缺失的锚点则根据任务关系与操作事务重构。每个候选卡片由一个动作计划与一个锚点规范组成。编译每次处理一条轨迹；候选评测是独立阶段。

**空间绑定与回放（Spatial binding and replay）。**
在 LIBERO 后端中，水平面内距离某个锚点 0.20 m 以内的 `move_to` 或 `move_pose` 路点（waypoint）可以相对于该锚点存储。对于参考路点 $\mathbf{x}^{\mathrm{ref}}_{i}\in\mathbb{R}^{2}$ 和锚点 $\mathbf{a}^{\mathrm{ref}}_{j(i)}$，回放使用

$$
\Delta\mathbf{x}_{i}=\mathbf{x}^{\mathrm{ref}}_{i}-\mathbf{a}^{\mathrm{ref}}_{j(i)},\qquad\mathbf{x}^{\mathrm{run}}_{i}=\widehat{\mathbf{a}}_{j(i)}+\Delta\mathbf{x}_{i}, \tag{1}
$$

其中 $\widehat{\mathbf{a}}_{j(i)}$ 通过 VLM 在 RGB 图像中识别该锚点，并利用深度与相机标定将其图像位置反投影得到。记录的高度与非空间参数均予保留；未锚定的路点保留其原坐标。当腕部图像与手持物体偏移修正可用时，可从腕部图像进一步细化定位。执行最多允许三次抓取尝试；若抓取未确认则跳过依赖的搬运步骤；若必需锚点无法定位则停止。rollout 期间不发生场景重置。上述绑定与重试规则描述的是 LIBERO 实现；真机流程使用相应的机器人接口。

**适用任务（Applicable tasks）。**
Flash 模式假设子目标顺序固定、物体与目的地可直接定位，且失败可通过预定义的检查与重试恢复。仅凭序列长度无法决定适用性：长程固定例程可以回放，而即使很短的任务，只要需要新的语义决策或未预料到的恢复，就需要在线规划。

**最优卡片选择（max-card selection）。**
设 $\mathcal{C}_{\tau}$ 为从任务 $\tau$ 的全部成功运行中编译得到的卡片集合，$\mathcal{S}_{\tau}$ 为其十种子批次。对于基准测试结果 $Y(c,s)\in\{0,1\}$，我们选择

$$
\widehat{p}_{\tau}(c)=\frac{1}{|\mathcal{S}_{\tau}|}\sum_{s\in\mathcal{S}_{\tau}}Y(c,s),\qquad c^{\star}_{\tau}\in\operatorname*{arg\,max}_{c\in\mathcal{C}_{\tau}}\widehat{p}_{\tau}(c). \tag{2}
$$

单一卡片 $c^{\star}_{\tau}$ 在任务 $\tau$ 的所有种子上保持固定。选择与报告使用同一批种子：因此 Flash Mode (max) 是一个事后回顾的最优卡片结果，而非独立的留出集评测，相对于全新布局可能偏乐观。在 LIBERO-Pro 的 80 个任务标识中，有 78 个拥有卡片；`goal_swap_t0` 与 `10_swap_t9` 没有成功的源轨迹，贡献 `0/10`。汇总全部 800 个 episode 得到 581 次成功（72.63%）。编译与选择均在冻结 VLA 权重下离线完成。

**对比与计时协议（Comparison and timing protocol）。**
表 7 汇总了公开的 RPent Flash 对比记录，其 Codex 运行批次独立于表 3。三项成功率均基于 800 个 episode。Codex 时间是对 80 个任务的十种子平均规划器耗时求平均：带高强度推理（high reasoning）时为 529.23 s，不带推理（without reasoning）时为 344.17 s。Flash 时间对 78 个非空源 episode 的工具耗时条目求平均，得到 56.17 s；两条已发布的零值条目被保留，另外两个缺失计划无计时条目。上述时间均不含模型与服务启动时间。

---

## 附录 H 补充规划器结果：GPT-6 Astra（Additional Planner Results: GPT-6 Astra）

我们遵循第 3.1 节的实验设置，在 LIBERO-Pro 与 RoboCasa365 上以低推理强度（low reasoning effort）将 GPT-6 Astra 作为 Codex 规划器。表 21 与表 22 报告了这些补充结果，并列入正文中的规划器结果以供参考。

**LIBERO-Pro。**
表 21 报告了 GPT-6 Astra 取得 92.63% 的整体成功率（741/800）。

**表 21：使用 GPT-6 Astra 的 LIBERO-Pro 成功率（%），遵循表 3 的协议与记号。粗体标出每列最佳方法。**

| 规划器（Planner） | Spat-T | Spat-S | Obj-T | Obj-S | Goal-T | Goal-S | L10-T | L10-S | Overall |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Codex (GPT-5.5) | 81.0 | 69.0 | 94.0 | 91.0 | 75.0 | 66.0 | 52.0 | 49.0 | 72.1 |
| Claude Code (Opus-4.7) | 94.0 | 80.0 | 88.0 | 90.0 | 87.0 | 87.0 | 71.0 | 62.0 | 82.4 |
| Codex (GPT-6 Astra) | **100.0** | **98.0** | **100.0** | **99.0** | **88.0** | **99.0** | **85.0** | **72.0** | **92.63** |

**RoboCasa365。**
表 22 报告了 GPT-6 Astra 取得 59.20% 的整体成功率（148/250），其中包括在 Composite-Unseen 上取得的 42.50%。

**表 22：使用 GPT-6 Astra 的 RoboCasa365 成功率（%），遵循表 4 的协议。Overall 为各任务的平均值。粗体标出每列最佳方法。**

| 规划器（Planner） | Atomic-Seen | Composite-Seen | Composite-Unseen | Overall |
| :--- | :---: | :---: | :---: | :---: |
| Codex (GPT-5.5) | **92.2** | **61.3** | 13.8 | 57.2 |
| Claude Code (Opus-4.7) | 80.0 | 47.5 | 15.0 | 48.8 |
| Codex (GPT-6 Astra) | 87.78 | 43.75 | **42.50** | **59.20** |
