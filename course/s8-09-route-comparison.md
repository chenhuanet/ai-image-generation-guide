---
id: s8-09-route-comparison
kind: lesson
stage: 8
order: 9
title_zh: 路线对比：开放模型、闭源平台与混合流程的商业取舍
title_en: 'Route Comparison: Commercial Trade-offs of Open Models, Closed Platforms and Hybrid Flows'
dek_zh: 同一个商业需求，开放模型、闭源平台与混合流程在质量、可控、成本、合规与协作上各有取舍；按场景组合最务实。
dek_en: 'For one commercial brief, open models, closed platforms and hybrid flows trade off quality, control, cost, compliance and collaboration; combining them by scenario is most practical.'
objectives_zh:
  - 用五维对比（质量适配、控制与复现、成本、合规、协作）分析三条路线
  - 识别混合流程的常见分工与交接风险
  - 为你的主要业务场景写出一条默认路线与备选路线
objectives_en:
  - 'Compare three routes on quality fit, control and reproducibility, cost, compliance and collaboration'
  - 'Identify common division of labour and handoff risks in hybrid flows'
  - 'Write a default and backup route for your main business scenario'
practice_zh:
  - 选一个你熟悉或想接的商业场景（如电商详情、品牌社媒、绘本、课程封面），画一张三路线对比表并给出默认路线、备选路线与一个混合流程示意。
practice_en:
  - 'Pick a commercial scenario such as e-commerce, brand social media, picture books or course covers, build a three-route table and state default, backup and one hybrid flow.'
checklist_zh:
  - 我知道开放模型强在可控、复现、批量与本地数据，闭源平台强在语言理解、排版与少配置
  - 我的对比表包含成本（含返工与时间）与合规两项，不只看画面
  - 我写出混合流程中的交接点（参考图、角色卡、风格规范、参数日志）
  - 我为不同风险准备了备选路线，避免单点依赖
checklist_en:
  - 'I know open models win on control, reproducibility, batches and local data, while closed platforms win on language, layout and low setup'
  - 'My table includes cost with rework and time, and compliance, not just visuals'
  - 'I define handoff points in hybrid flows: references, character cards, style guides and logs'
  - 'I prepare backup routes to avoid single-point dependency'
entries: [sd-vs-flux-vs-closed, model-compare-map, platform-compare, tool-choice, local-vs-cloud]
prereq: [s8-08-commercial-checklist]
image: /assets/diagrams/ai-compare-sd-vs-flux-vs-closed.svg
image_alt_zh: 开放扩散、新架构与闭源平台三路线对比示意图
image_alt_en: 'Diagram comparing open diffusion, new architecture and closed platform routes'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

把第 5、6 阶段的模型与工具选型放到真实商业约束下重新比较：不只是「哪张图更好看」，而是质量、控制、成本、合规与协作的整体账。

### 先修与准备

- 回顾你的模型选型表与工具栈（第 5、6 阶段结业）。
- 选一个具体商业场景与你关心的三项指标。

### 核心讲解

**三条路线**：开放模型本地/云算力路线（SD 系、Flux 系等）、闭源平台路线（对话式、网页与 API 平台）、混合流程（多个环节分别用最合适的工具）。

| 维度 | 开放模型 | 闭源平台 | 混合流程要点 |
|---|---|---|---|
| 质量适配 | 取决于底模与 LoRA，角色/风格一致性强 | 语言理解与文字排版强，风格多变 | 闭源做概念与文字，开放做一致成图 |
| 控制与复现 | 种子、控制网、局部重绘、LoRA 齐全 | 底层参数少、平台更新会变 | 固定参考图、角色卡、风格规范与参数日志 |
| 成本 | 硬件/云端时间 + 维护；量大时边际成本低 | 按次/订阅；量大时成本上升 | 先低费试探，再在需要的环节付费 |
| 合规 | 许可逐项自查，可本地控数据 | 受平台条款与内容政策约束，需标注 | 明确每个环节的责任、素材授权与披露 |
| 协作 | 需要环境与流程文档 | 链接共享快、门槛低 | 交接点标准化，避免口头传参 |

**混合流程的典型分工**：① 概念与文案阶段用对话式平台快速探索；② 角色设定或品牌风格用开放模型 + 参考图/LoRA 固化；③ 成图生产用本地或 ComfyUI 批量；④ 文字排版、校色在后期设计软件完成；⑤ 发布前走五栏合规清单。**交接风险**：参考图授权不清、风格规范没写成文字、参数日志不完整、平台输出被当作可复现资产。对策是每个交接点都落成文件。最后，不要单点依赖：主平台政策变化或模型下架时，备选路线让你能继续交付。

### 上手步骤

1. 选定场景，写清交付物、数量、质量要求、预算与期限。
2. 画三路线对比表，每格写判断与一句理由。
3. 给出默认路线和备选路线。
4. 画混合流程图，标出至少三个交接文件（角色卡、风格规范、参数表）。
5. 写一条风险预案：若主平台涨价或限制，切换到哪里。

### 示例

> 场景：独立书店的月度书单海报，每月 4 张，需中文标题，非大预算。
> 对比：开放模型可控但排版文字弱、需人工修字；闭源对话平台文字与版式好、上手快，但系列风格一致性需参考图与规范约束。
> 默认路线：混合——开放模型生成统一风格的插画底图（固定风格规范与种子组），后期设计软件统一排版中文标题；闭源平台用于快速方案比较。
> 交接文件：`brand_style_v1.md`、`seed_list.md`、`checklist.md`。备选：闭源平台全套，当本地硬件故障时使用。

### 常见错误与判断

- **只比画面效果**：忽略返工时间、学习成本与合规；商业项目看的是总成本与可交付性。
- **开放模型不写风格规范**：换人接手就做不出同一套；规范与日志是团队资产。
- **把闭源输出当稳定素材**：平台更新后难复现；重要成图存档原图、提示词与日期。

### 练习任务

完成三路线对比表、混合流程图（标三个交接点）与默认/备选路线结论。写一句话：如果预算减半，你会先砍掉哪一环、为什么。

### 自检与小结

模型和平台是手段，商业场景是约束；开放模型与闭源平台各有主场，混合流程用规范与日志把交接做稳。下一课是第 8 阶段结业：写一份标准作业流程（SOP），把一条真实生产流程跑通并交付成果。

### 来源

- A 级：各模型家族与平台官方文档的能力、许可与计费说明
- B 级：站内词条「SD vs Flux vs 闭源」「模型对比图」「平台对比」「工具选择」「本地 vs 云端」

### 延伸讲解

学习「路线对比：开放模型、闭源平台与混合流程的商业取舍」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「路线对比：开放模型、闭源平台与混合流程的商业取舍」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「路线对比：开放模型、闭源平台与混合流程的商业取舍」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「路线对比：开放模型、闭源平台与混合流程的商业取舍」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

## English

### Objectives

Re-compare Stage 5 and 6 choices under real commercial constraints: quality, control, cost, compliance and collaboration as one account, not only which image looks better.

### The idea

Three routes: open models locally or on cloud, closed platforms including conversational, web and APIs, and hybrid flows using the best tool per step.

On quality fit, open models depend on base and LoRA and shine at characters and style consistency; closed platforms lead at language and layout with varied styles; hybrids use closed tools for concepts and text and open models for consistent finals. On control and reproducibility, open tools expose seeds, control nets, inpainting and LoRA while closed tools hide low-level settings and change with updates; hybrids fix references, character cards, style guides and logs. On cost, open means hardware or cloud time plus maintenance with low marginal cost at volume; closed charges per use or subscription, rising at volume; hybrids probe cheaply then pay where needed. On compliance, open licences need checking item by item and local data control; closed terms and content policies apply with labels; hybrids assign responsibility, material rights and disclosure per step. On collaboration, open needs environments and process docs; closed shares links easily; hybrids standardize handoffs.

Typical hybrid division: conversational platform for concept and copy, open model with references or LoRA to fix character and style, local or ComfyUI batch production, design software for typography and grading, five-column compliance before publishing. Handoff risks include unclear reference rights, style guides never written down, incomplete logs and treating closed outputs as reproducible assets; turn every handoff into files. Avoid single-point dependence with a backup route.

### Steps

1. Pick a scenario and state deliverables, count, quality, budget and deadline.
2. Fill the three-route table with a verdict and reason per cell.
3. Name default and backup routes.
4. Draw the hybrid flow with at least three handoff files.
5. Write a contingency if your main platform raises prices or restricts use.

### Pitfalls

- Comparing only visuals and ignoring rework, learning and compliance.
- Keeping style only in your head; write guides and logs for teammates.
- Treating closed outputs as stable assets; archive originals, prompts and dates.

### Practice and self-check

Complete the table, hybrid diagram and default/backup conclusion, and answer which step you would cut first if the budget halved and why. Next, the Stage 8 capstone: write and run an SOP.

<!-- auto-expanded-20261217 -->
