---
id: comfyui-workflow
kind: path
title_zh: ComfyUI 工作流
title_en: ComfyUI Workflow
dek_zh: 从节点图的第一个工作流开始，把参考图、ControlNet、局部重绘、放大与批量串成可复用的工作流。
dek_en: Start from the first node graph and string reference images, ControlNet, inpainting, upscaling and batching into reusable workflows.
lessons: [s2-01-choose-platform, s4-05-img2img-denoise, s4-07-controlnet, s6-07-webui-tools, s6-08-comfyui-basics, s6-09-comfyui-advanced, s6-10-api-automation, s8-03-batch-production, s8-05-comfyui-mcp]
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/learn-comfyui-workflow.jpg
image_alt_zh: '信号流图工作流'
image_credit_zh: 'Pierre5018 · CC BY-SA 4.0'
image_source: https://upload.wikimedia.org/wikipedia/commons/a/aa/Signal_flow_graph_with_two_interlocking_loops-step02a.svg
commercial_ok: true
---

## 中文

### 这条路解决什么问题
ComfyUI 的价值在于「把流程画出来，然后一遍遍复用」。这条路不按软件功能逐条讲，而按**工作流任务**串起来：先把图生图与 ControlNet 弄懂，再认识 WebUI 系工具与 ComfyUI 的节点图，然后把控制、放大与批量接进工作流，最后用 API 自动提交，并让 Agent 通过 MCP 协作。适合已经能读写提示词、想提高可控性与复用效率的人。

### 路线说明
从第 2 阶段选平台开始，接着是第 4 阶段的图生图与重绘幅度（4-5）、ControlNet（4-7）；然后进入第 6 阶段的 WebUI 系工具（6-7）、ComfyUI 入门（6-8）、ComfyUI 进阶（6-9）与 API 访问（6-10）；最后是第 8 阶段的批量生产（8-3）与 ComfyUI MCP 协作（8-5）。建议每学一个节点，就把上一次的工作流另存为新版本，形成自己的「工作流库」。

### 不覆盖什么
这条路不从头教安装、环境与硬件（在「本地部署」路线里），不教模型训练，也不涉及商用合规自查（见「商用生产」路线）。

## English

### What this path fixes
The value of ComfyUI is "draw the process once, reuse it many times". This route is organised by **workflow task**: understand img2img and ControlNet first, then WebUI-family tools and ComfyUI's node graph, then wire control, upscaling and batching into workflows, submit jobs via the API, and collaborate with agents through MCP. It suits people who can already read and write prompts and want more control and reuse.

### How the route is built
Starting from Stage 2's platform choice, it adds Stage 4's img2img and denoise strength (4-5) and ControlNet (4-7); then Stage 6's WebUI-family tools (6-7), ComfyUI basics (6-8), ComfyUI advanced (6-9) and API access (6-10); and ends with Stage 8's batch production (8-3) and ComfyUI MCP collaboration (8-5). For every node you learn, save the workflow as a new version — that is how your own workflow library forms.

### What this route does not cover
It does not teach installation, environment and hardware from scratch (see "Local deployment"), does not teach training, and does not cover the commercial compliance checklist (see "Commercial use").