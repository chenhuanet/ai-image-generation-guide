---
id: api-access
kind: concept
title_zh: API 接入
title_en: API Access
dek_zh: 用接口调用生图模型：按次计费、可批量、可集成进应用；与网页/本地是三种用法。
dek_en: 'Calling image models via API: pay per call, batchable, integrable into apps; a third usage mode alongside web and local.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-api-access.jpg
image_alt_zh: 'File:Database management system diagram from 1978 workshop.p'
image_credit_zh: 'U.S. Department of Commerce, National Bu · Public domain'
image_source: https://upload.wikimedia.org/wikipedia/commons/4/41/Database_management_system_diagram_from_1978_workshop.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 定义
API 接入是通过程序接口调用生图模型的方式：发 HTTP 请求（提示词、参数）→ 返回图像（或任务 ID）。适合批量生产、集成进应用、无需本地硬件。与网页（交互式）、本地（完全控制）并列的三种用法。

### 机制
典型流程：申请密钥（API key）→ 构造请求（模型名、提示词、参数）→ 提交任务 → 轮询/回调取结果。常见接口形态：同步返回（慢请求）与异步任务（提交后轮询）。参数与本地工具基本同构（提示词、尺寸、步数、CFG、种子），但各平台命名不同（见「跨平台对照」）。

### 关键参数
- 认证：API key / token；
- 请求参数：模型、提示词、尺寸、数量、回调；
- 计费：按次/按量（价格随市场变化，本文不写具体数字）；
- 速率限制：QPS/并发上限。

### 失效条件与误区
「API 与网页能力相同」是误区：API 常缺网页的新功能（新参数滞后）。把 API 当「免费」是误区：按量计费。API 输出与本地同参数不保证一致：平台可能做后处理。

### 跨平台别名
API、接口、REST、SDK；ComfyUI 也有 API 模式（工作流导出为 JSON 调用）。

## English

### Definition
API access is calling image models via a programmatic interface: send an HTTP request (prompt, parameters) → receive an image (or task ID). Suited to batch production, app integration, no local hardware. A third usage mode alongside web (interactive) and local (full control).

### Mechanism
Typical flow: apply for an API key → build a request (model name, prompt, parameters) → submit task → poll/callback for results. Common interface forms: synchronous return (slow requests) and async tasks (submit then poll). Parameters mostly mirror local tools (prompt, size, steps, CFG, seed), but naming differs per platform (see Cross-platform).

### Key parameters
- Auth: API key / token;
- Request parameters: model, prompt, size, count, callback;
- Billing: per-call/per-usage (prices change with the market; no specific figures here);
- Rate limits: QPS/concurrency caps.

### Failure modes and misconceptions
"API equals web capability" is wrong — APIs often lack new web features (new parameters lag). Treating APIs as "free" is wrong — usage billing. API output with identical parameters does not guarantee matching local output: platforms may post-process.

### Cross-platform aliases
API, interface, REST, SDK; ComfyUI also has API mode (workflows exported as JSON calls).