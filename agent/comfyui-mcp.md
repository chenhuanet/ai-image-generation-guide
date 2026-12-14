---
id: comfyui-mcp
kind: agent
title_zh: ComfyUI MCP 与 CLI
title_en: ComfyUI MCP and CLI
dek_zh: 让 Agent 通过 MCP/CLI 直接操作 ComfyUI：连本地或云端工作流。
dek_en: 'Letting agents operate ComfyUI directly via MCP/CLI: connect local or cloud workflows.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/agent-comfyui-mcp.jpg
image_alt_zh: 'File:Autonomous Mobile Robot AMR.png'
image_credit_zh: 'Rlistmedia · CC BY 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/8/8e/Autonomous_Mobile_Robot_AMR.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定位
ComfyUI 官方提供 MCP（Model Context Protocol）服务与 CLI 工具：Agent（对话助手、IDE、自动化脚本）可以通过它们直接提交工作流、取结果，无需手写 HTTP 调用。这是「Agent 操作生图引擎」的标准路径。

### MCP 方式
- ComfyUI MCP Server（托管或本地）暴露工具接口：提交工作流、查询状态、取结果；
- Agent 侧配置 MCP 连接（如 Claude、Codex、WorkBuddy 等支持 MCP 的助手）；
- 对话中说「生成一张 X」→ Agent 构造工作流 JSON → MCP 提交 → 返回图。

### CLI 方式
- `comfy generate` 等命令从终端提交任务（Comfy CLI，beta）；
- 适合脚本/批处理：shell 里循环跑提示词变体；
- 与 MCP 同属官方 Agent 工具链。

### 使用建议
1. 先有可运行的工作流（本地或 Comfy Cloud）；
2. 配 MCP/CLI 连接（官方文档有配置说明）；
3. 让 Agent 先跑简单任务（单图生成），验证链路；
4. 再扩展到批量/变体任务。

### 注意
- MCP/CLI 提交的是工作流，复杂工作流要 Agent 理解节点结构（给 Agent 工作流模板更高效）；
- 速率与费用：本地无限制，云端按量；
- Agent 生成的图同样要合规（标识、许可）。

## English

### Positioning
ComfyUI officially provides MCP (Model Context Protocol) services and CLI tools: agents (chat assistants, IDEs, automation scripts) can submit workflows and fetch results through them without hand-writing HTTP calls. This is the standard path for "agents operating the generation engine".

### MCP method
- ComfyUI MCP Server (hosted or local) exposes tool interfaces: submit workflow, query status, fetch result;
- Configure the MCP connection on the agent side (assistants supporting MCP, e.g. Claude, Codex, WorkBuddy);
- Say "generate an image of X" in chat → agent constructs workflow JSON → MCP submits → image returns.

### CLI method
- Commands like `comfy generate` submit tasks from the terminal (Comfy CLI, beta);
- Suited to scripts/batch: loop prompt variants in a shell;
- Same official agent toolchain as MCP.

### Recommendations
1. Have a runnable workflow first (local or Comfy Cloud);
2. Configure MCP/CLI connection (official docs have setup);
3. Have the agent run simple tasks first (single-image generation) to verify the chain;
4. Then extend to batch/variant tasks.

### Notes
- MCP/CLI submit workflows; complex workflows require the agent to understand node structure (giving the agent workflow templates is more efficient);
- Rate and cost: local unlimited, cloud usage-based;
- Agent-generated images still need compliance (labeling, licences).