---
id: agent-basics
kind: agent
title_zh: Agent 生图入门
title_en: Agent Image Generation Basics
dek_zh: 让 AI Agent 直接调用生图能力：MCP、CLI、API 三种接入方式与分工边界。
dek_en: 'Letting AI agents call image generation directly: MCP, CLI and API integration and division of labour.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/agent-agent-basics.jpg
image_alt_zh: 'File:Artificial Intelligent Agent.png'
image_credit_zh: 'Tcharon · CC0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/a/af/Artificial_Intelligent_Agent.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 什么是 Agent 生图
Agent 生图指让 AI Agent（如对话助手、自动化脚本、工作流编排器）直接调用生图能力：Agent 理解任务 → 构造提示词/参数 → 调用生图接口 → 拿到图 → 继续任务（判断、修改、组合）。它是「生图从工具变成能力」的形态。

### 三种接入方式
| 方式 | 形态 | 适合 |
|---|---|---|
| MCP | Agent 通过 MCP 协议连生图服务（ComfyUI MCP 等） | 对话助手/IDE 内生图 |
| CLI | 命令行调用（comfy generate 等） | 脚本/批处理 |
| API | HTTP 接口调用（各平台 API） | 应用集成 |

### 分工边界
- **Agent 擅长**：任务理解、提示词构造、批量执行、结果初筛；
- **人擅长**：审美判断、最终选择、合规把关；
- 边界原则：Agent 跑量，人定质；Agent 生成候选，人挑终稿。

### 典型场景
- 内容生产流水线：Agent 按主题批量生成候选图 → 人筛选；
- 设计辅助：Agent 生成多版方案 → 人定稿；
- 自动化测试：Agent 跑提示词变体 → 对比评估。

### 注意
- Agent 调用有速率与费用（API 按量）；
- Agent 生成的图同样要合规（标识、许可）；
- 复杂审美判断仍靠人，Agent 不能替代「挑图」的品味。

## English

### What is agent image generation
Agent image generation means letting AI agents (chat assistants, automation scripts, workflow orchestrators) call image generation directly: the agent understands the task → constructs prompts/parameters → calls the generation interface → gets the image → continues the task (judge, revise, combine). It is the form where "generation becomes a capability instead of a tool".

### Three integration methods
| Method | Form | Suited to |
|---|---|---|
| MCP | Agent connects to generation services via MCP protocol (ComfyUI MCP, etc.) | Chat assistants/IDE-internal generation |
| CLI | Command-line invocation (comfy generate, etc.) | Scripts/batch processing |
| API | HTTP interface calls (platform APIs) | App integration |

### Division of labour
- **Agents excel at**: task understanding, prompt construction, batch execution, initial screening;
- **Humans excel at**: aesthetic judgment, final selection, compliance gatekeeping;
- Principle: agents run volume, humans set quality; agents generate candidates, humans pick finals.

### Typical scenarios
- Content production pipelines: agents batch-generate candidates by topic → humans screen;
- Design assistance: agents generate multiple proposals → humans finalise;
- Automated testing: agents run prompt variants → comparative evaluation.

### Notes
- Agent calls have rate and cost limits (API usage-based);
- Agent-generated images still need compliance (labeling, licences);
- Complex aesthetic judgment still relies on humans; agents cannot replace the "picking" taste.