---
id: s8-05-comfyui-mcp
kind: lesson
stage: 8
order: 5
title_zh: ComfyUI 工作流协作与 MCP：让外部助手调用你的流程
title_en: 'ComfyUI Workflow Collaboration and MCP: Let External Assistants Call Your Flow'
dek_zh: 把整理好的 ComfyUI 工作流通过接口或 MCP 暴露给外部助手：先固定工作流与参数，再限定可调项、权限和审计记录。
dek_en: 'Expose a cleaned ComfyUI workflow to external assistants through an API or MCP: fix the workflow and settings first, then limit adjustable items, permissions and audit logs.'
objectives_zh:
  - 理解 MCP（模型上下文协议）一类连接方式的作用：把工具能力以标准接口提供给助手
  - 为外部调用准备一个参数清晰、可验证的 ComfyUI 工作流
  - 识别接入风险：权限过大、工作流含敏感路径、缺少日志与人工确认
objectives_en:
  - 'Understand what MCP-style connections do: expose tool capabilities to assistants through standard interfaces'
  - 'Prepare a ComfyUI workflow with clear parameters and validation for external calls'
  - 'Identify integration risks: excessive permissions, sensitive paths, missing logs and human confirmation'
practice_zh:
  - 选一个你的 ComfyUI 工作流，写一页接口说明：输入（哪些可调、范围与默认值）、输出（文件与清单）、失败返回、禁止项；不要求真的接入，但若工具支持可按文档试跑一次。
practice_en:
  - 'Pick a ComfyUI workflow and write a one-page interface note: inputs with adjustable fields, ranges and defaults, outputs and manifest, failure responses and prohibitions; actually connect if your tools support it.'
checklist_zh:
  - 我的工作流已固定模型与关键设置，只暴露少数必要参数供外部调整
  - 我写清了输入范围（尺寸、步数、权重上下限），超出范围直接拒绝
  - 我保留了每次调用的日志与输出清单，便于回溯
  - 我不在共享工作流中写入本机敏感路径、密钥或未授权素材
checklist_en:
  - 'My workflow fixes models and key settings and exposes only a few necessary parameters'
  - 'I define input ranges for size, steps and weights and reject out-of-range values'
  - 'Every call has logs and an output manifest for tracing'
  - 'Shared workflows contain no sensitive local paths, keys or unauthorised material'
entries: [comfyui-mcp, comfyui-workflow, agent-workflow, workflow]
prereq: [s8-04-agent-automation]
image: /assets/diagrams/ai-course-comfy-advanced.svg
image_alt_zh: ComfyUI 进阶工作流分支与外部协作示意图
image_alt_en: 'Diagram of advanced ComfyUI branches and external collaboration'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

你已经有可复用的 ComfyUI 工作流（第 6 阶段）和 Agent 协作意识（上一课）。本课看如何把两者接起来：让外部助手按需调用你的工作流，而不会乱改参数或泄露数据。

### 先修与准备

- 有一个稳定可跑的 ComfyUI 工作流（如文生图 + ControlNet + 放大）并保存为 JSON。
- 了解工具是否提供本地接口或 MCP（Model Context Protocol）类连接能力；没有也不影响学习接口设计。

### 核心讲解

**MCP 是什么**：一种让外部助手以统一方式了解并调用工具/资源的连接协议。对 ComfyUI 来说，常见形式是助手通过工作流接口提交参数，必要时查询任务状态并取回输出文件；也有工具把它包装成节点或 API 供调用。你不需要精通协议，关键是把工作流当作一个「函数」来设计：有明确输入、输出、错误返回与限制。

**工作流打包原则**：① 固定项——底模、LoRA、采样器、放大模型与大部分节点写死在工作流内；② 暴露项——只开放少量必要参数，如提示词、种子、尺寸（限定可选档位）、ControlNet 权重（0.4–0.9）、放大倍率（1–2）；③ 校验——对尺寸、步数、文件路径做范围检查，拒绝越界输入，防止把显存跑爆或读到工作流目录之外的文件；④ 输出——固定输出目录与命名，返回文件路径与一份清单（提示词、种子、参数、耗时）；⑤ 失败——返回明确错误（缺模型、显存不足、节点错误），不要静默返回空图。

**安全边界**：不要把含本机绝对路径、账号信息、密钥或未授权素材的工作流分享或暴露给不可信调用方；对外的接口最好只跑在本地或受控环境；涉及付费调用、批量发布与删除文件的操作保留人工确认；每次调用记日志，能回答「这张图是谁在什么时候用什么参数生成的」。

### 上手步骤

1. 选一个稳定工作流，复制一份作为「服务版」。
2. 梳理节点，标出固定项与可暴露参数，给可调项写范围与默认值。
3. 写一页接口说明：输入字段表、输出文件与清单格式、失败返回示例、禁止项。
4. 若工具支持，按文档接入一次测试调用，检查日志与输出清单。
5. 把接口说明与工作流 JSON 一起归档，标注版本与所需自定义节点。

### 示例

> 工作流「茶室封面服务 v1」：固定 SDXL 底模 + 茶室风格 LoRA 0.5 + 放大 1.5 倍。
> 暴露参数：`subject`（主题，字符串）、`seed`（整数）、`light`（枚举：晨光/雨夜/暖灯）、`cn_weight`（0.4–0.9，默认 0.7）。
> 输出：`outputs/service/tea_<编号>.png` + `manifest.json`（含提示词、种子、耗时）。
> 失败：模型缺失返回 `MODEL_MISSING`；显存不足返回 `OOM` 并建议降低尺寸档位。
> 记录：测试调用 3 次，其中一次传入一张尺寸档外的值被拒绝并返回范围提示，符合预期。

### 常见错误与判断

- **把整个工作流所有参数都开放**：外部调用容易误设导致崩溃；只暴露必要项并设范围。
- **共享工作流未清理路径与素材**：泄露本机信息或无权素材；分享前检查。
- **失败返回空图或模糊报错**：调用方无法判断；返回明确错误码与可读说明。

### 练习任务

完成接口说明一页与工作流服务版（复制件），列出至少三个输入范围与两个错误返回。写一句「我不会开放给外部的参数」，并说明原因。

### 自检与小结

把工作流当函数设计：固定内部、限制输入、明确输出、暴露失败、记录日志、保留人工。下一课转向现代创作无法回避的一环：合规总览。

### 来源

- A 级：ComfyUI 官方文档与 MCP 规范中关于接口与工具连接的说明
- B 级：站内词条「ComfyUI MCP」「ComfyUI 工作流」「Agent 工作流」「工作流」

### 延伸讲解

学习「ComfyUI 工作流协作与 MCP：让外部助手调用你的流程」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「ComfyUI 工作流协作与 MCP：让外部助手调用你的流程」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「ComfyUI 工作流协作与 MCP：让外部助手调用你的流程」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「ComfyUI 工作流协作与 MCP：让外部助手调用你的流程」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「ComfyUI 工作流协作与 MCP：让外部助手调用你的流程」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

You have reusable ComfyUI workflows and an understanding of agent collaboration. Now connect them: external assistants call your flow without changing settings at random or leaking data.

### The idea

MCP is a standard way for external assistants to discover and call tools and resources. For ComfyUI, common forms are submitting parameters through a workflow API, polling status and retrieving outputs, or wrapping it as nodes or an API. You do not need protocol mastery; treat the workflow as a function with inputs, outputs, errors and limits.

Packaging rules: fix the base, LoRA, sampler, upscale model and most nodes inside the workflow. Expose only needed parameters such as prompt, seed, size from allowed tiers, ControlNet weight within 0.4–0.9 and upscale 1–2. Validate ranges and paths to avoid memory blowups or reading outside directories. Fix output folder and naming, and return file paths plus a manifest of prompt, seed, settings and time. Return explicit errors such as missing model, out of memory or node error instead of an empty image.

Security: never share or expose workflows containing absolute paths, account data, keys or unauthorised material to untrusted callers. Prefer local or controlled environments, keep human confirmation for paid calls, batch publishing and deletion, and log every call so you can answer who generated which file, when and with what settings.

### Steps

1. Copy a stable workflow as a service version.
2. Mark fixed items and exposed parameters with ranges and defaults.
3. Write an interface note: input table, outputs and manifest, failure examples, prohibitions.
4. If supported, run one test call and inspect logs and manifest.
5. Archive note and JSON with version and custom node requirements.

### Pitfalls

- Exposing every setting and causing crashes; expose few with ranges.
- Sharing workflows without cleaning paths and materials.
- Returning empty images or vague errors.

### Practice and self-check

Write the interface note and service copy, listing at least three input ranges and two error responses, plus one parameter you will never expose and why. Next, compliance overview.

<!-- auto-expanded-20261217 -->
