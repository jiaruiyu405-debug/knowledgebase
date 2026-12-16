---
title: harness/models.py — 大模型客户端与全套 Prompt 模板
date: 2026-12-16
tags: [embodied-ai, harness, code-walkthrough, layer-client]
---

# `harness/models.py` — 大模型客户端与全套 Prompt 模板

> **一句话定位**：统一封装三种大模型后端（`OpenAICompatibleModel`、`CodexCLIModel`、`ScriptedModel`），对外暴露一致的 `decide(context, images, out_dir) -> (decision_dict, usage_dict, elapsed_s)` 接口；同时集中管理 **6 种模式、10 套系统提示词与 JSON Schema**，并严格区分“配置错误立刻停机（`_fatal`）”与“限流/超时退避重试（`_error`）”。

## 上下游关系
- **谁调用它**：
  - [runner.py#run_one](./runner.md#run_one) — 调 `make_model(kind)` 实例化客户端
  - [run_matrix.py#main](../run_matrix.md#main) — 调 `model_identity(kind)` 冻结模型身份进 `declaration.json`
  - [Runtime._ask_model](./runtime.md#_ask_model) — 每步调 `model.decide(ctx, images, out_dir)`
  - [probe_localize.py](../probe_localize.md) — 离线探针直接调 `make_model` 做规划与选编号
- **它调用谁**：无内部模块依赖（仅标准库 `urllib / subprocess / json` + `PIL`）。

## 提示词路由表（`system_prompt(context)`）

| `context["mode"]` | 拼接的提示词                                                                                                                                                                                       | 适用模式与输出格式                                                                                           |
| :---------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------- |
| 默认（无 `mode`）      | `SYSTEM_PROMPT`（+ `HYBRID_ADDENDUM` 若含候选）                                                                                                                                                    | `direct` / `hybrid`：输出 `move_eef` / `accept_vla` / `give_up`                                        |
| `orchestrate`     | `ORCHESTRATOR_PROMPT` + 按开关叠加 3 段附加规则：<br>① `ORCHESTRATOR_FORCE_DECLARE_ADDENDUM`（组 B）<br>② `ORCHESTRATOR_EXPLICIT_CHECK_ADDENDUM`（组 C）<br>③ `ORCHESTRATOR_RELEASE_WRIST_ADDENDUM`（组 D 方式 A） | 编排模式：输出 `run_skill` / `declare_subgoal_done` / `finish` / `give_up`（组 C 必填 `active_subgoal_status`） |
| `route_plan`      | `PLAN_PROMPT`                                                                                                                                                                                | 路由拆子目标（标 6 类 `SUBGOAL_TYPES`）                                                                       |
| `route_point`     | `POINT_PROMPT`                                                                                                                                                                               | 定位探针点选像素 `(u, v)`                                                                                   |
| `route_pick`      | `PICK_PROMPT`                                                                                                                                                                                | 路由看总览图+放大拼图按编号选候选物体                                                                                 |
| `route_judge`     | `JUDGE_PROMPT`                                                                                                                                                                               | 路由验收子目标（支持附带 `wrist_after_release` 第 3 张图）                                                          |
| `route_select`    | `SELECT_PROMPT`                                                                                                                                                                              | `--router llm` 从允许列表中选执行方式                                                                          |
| `route_agent`     | `AGENT_PROMPT`                                                                                                                                                                               | `--router agent` 同时选执行方式 + 分配本次尝试预算                                                                 |

## 精简逻辑骨架

```python
FATAL_HTTP = (400, 401, 403, 404)   # 密钥/模型名/参数错 -> 绝不空等，返回 {"_fatal": msg} 立即停机
# 其余 429 / 5xx / 网络超时 -> 返回 {"_error": msg}，由 Runtime._ask_model 退避重试且不计入调用预算

class OpenAICompatibleModel:
    def decide(self, context, images, out_dir=None):
        # 1. 把 context 序列化成文本，把 images 每张转 PNG base64 拼成多模态 user 消息
        # 2. 发送 POST /chat/completions（强制 response_format=json_object, temperature=0.0）
        # 3. HTTP 400/401/403/404 -> {"_fatal": ...}；429/5xx/超时 -> {"_error": ...}
        # 4. 原始响应原样落盘 out_dir/model_raw.json；解析 JSON 失败 -> {"_parse_error": ...}
        return decision, usage, elapsed
```

## 核心类与函数详解

### `system_prompt`
> 按 `context["mode"]` 和我们的三个阶段三实验开关动态拼装系统提示词。注意：实验 5 组 D 的第 3 张手腕关键帧说明 `ORCHESTRATOR_RELEASE_WRIST_ADDENDUM` 就在这里按 `release_wrist_snapshot_enabled` 条件注入。

### `OpenAICompatibleModel`
> 通用 OpenAI 兼容接口（我们跑 `deepseek-flash` 用的就是它）。通过环境变量 `HARNESS_MODEL_BASE_URL`、`HARNESS_MODEL_NAME`、`HARNESS_MODEL_API_KEY` 配置，凭据绝不落盘。

### `CodexCLIModel`
> 课程作者复现环境用的 Codex CLI（`gpt-6-astra`），通过 `--output-schema` 强约束 JSON 输出、独立进程组超时 `SIGKILL`、每进程独立临时目录防多批并发写冲突。

### `ScriptedModel`
> 单元测试专用假模型：按预设列表依次吐出决策字典，零网络零费用。

### `make_model`
> 工厂函数：按 `"openai"` / `"codex"` 返回对应客户端实例。

### `model_identity`
> 在不创建网络对象的前提下，按环境变量计算模型身份字典，供 [run_matrix.py](../run_matrix.md#main) 写入冻结声明。
