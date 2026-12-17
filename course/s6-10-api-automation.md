---
id: s6-10-api-automation
kind: lesson
stage: 6
order: 10
title_zh: API 与自动化：让重复任务自己跑
title_en: 'APIs and Automation: Let Repetitive Work Run Itself'
dek_zh: API 让程序调用生成能力；把流程拆成任务队列、参数留档、失败重试与人工验收，自动化才可靠。
dek_en: 'APIs let programs call generation. Only with a task queue, archived parameters, retries and human acceptance does automation become reliable.'
objectives_zh:
  - 理解本地工具 API 与云端 API 的常见调用方式与差异
  - 设计一条最小可靠自动化流程：输入表 → 任务队列 → 生成 → 验收
  - 识别自动化风险：静默失败、参数不可追溯、内容与版权失控
objectives_en:
  - 'Understand common call patterns and differences between local tool APIs and cloud APIs'
  - 'Design a minimum reliable automation flow: input table, queue, generation, acceptance'
  - 'Identify automation risks: silent failure, untraceable parameters, content and rights loss of control'
practice_zh:
  - 不写代码也可以：用表格设计一个 10 张图的批量任务清单（每行含提示词、种子、尺寸、输出文件名），画出一张流程图并标出重试与人工抽检节点；有编程基础者可用本地 API 跑通其中 2 条。
practice_en:
  - 'Without code: design a ten-row batch sheet with prompt, seed, size and output filename, and draw a flow marking retries and human checks; with coding experience, run two rows through a local API.'
checklist_zh:
  - 我知道本地工具常提供本地 HTTP 接口或脚本调用，云端 API 需要密钥与计费
  - 我的自动化流程每一步都有日志与输出文件命名，失败会明确报错而不是静默跳过
  - 每条任务的提示词、种子、模型与参数都被保存，可单独复现
  - 我保留了人工验收与异常接管环节，不让机器自动发布未经检查的内容
checklist_en:
  - 'I know local tools often expose local HTTP or script calls while cloud APIs need keys and billing'
  - 'Every automation step logs and names outputs, and failures raise errors rather than skip silently'
  - 'Each task stores prompt, seed, model and settings for individual reproduction'
  - 'I keep human acceptance and exception handling instead of auto-publishing unchecked content'
entries: [api-access, comfyui-mcp, agent-workflow, agent-basics]
prereq: [s6-09-comfyui-advanced]
image: /assets/diagrams/ai-course-api-automation.svg
image_alt_zh: API 与自动化三要点示意图：何时用、最小可靠结构、人的位置
image_alt_en: 'Diagram of API automation: when to use, minimum reliable structure, the human role'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

理解「自动化」不是让 AI 替你做决定，而是把重复、确定的步骤交给脚本，把你留在目标设定、质量验收与例外处理上。

### 先修与准备

- 已有可复用的工作流或参数模板。
- 了解基本概念即可：请求、响应、任务队列、日志（不需要会写复杂程序）。

### 核心讲解

生成能力有两种常见程序入口：**本地工具 API**（很多本地工具启动后会在本机开启一个接口，脚本提交提示词与参数，工具返回图片或任务状态；ComfyUI 也可通过工作流接口提交整张节点图）与**云端 API**（平台提供密钥、计费与调用限额，按请求返回结果）。前者数据留在本地、无按次费用但依赖硬件；后者免运维、能弹性扩展但有成本与数据合规考虑。

**最小可靠自动化结构**：① 输入表——每行一条任务，含提示词、种子、尺寸、模型与输出文件名；② 任务队列——逐条提交并记录状态；③ 生成——保存原始图与参数；④ 验收——自动检查（文件存在、尺寸正确、非空图）加人工抽检（构图、文字、合规）。关键原则：**失败必须发出明确错误**，不能悄悄跳过；**参数必须随结果留档**；**批量后要抽样复核**，尤其是文字、手部与敏感内容；**自动生成不等于自动发布**，发布前保留人工确认。使用第三方自动化工具或代理连接时，只授权你信任的范围，不要暴露密钥。

### 上手步骤

1. 列出你要自动化的重复任务（例如 20 张系列配图或 10 个风格变体）。
2. 在表格里写好每行任务与输出命名规则。
3. 画出流程图：输入 → 队列 → 生成 → 日志 → 自动检查 → 人工抽检。
4. 若会编程，用本地 API 跑通前 2 行并检查日志；不会也可以先用手动+脚本半自动执行表格。
5. 写一句「失败怎么办」：重试次数、通知方式、谁来接管。

### 示例

> 批量任务：为同一系列文章生成 8 张封面，统一水彩风格，每篇主题不同。
> 输入表：8 行，每行主题词、固定风格段落、固定种子组、尺寸 16:9、输出名 `cover-01`…`cover-08`。
> 流程：脚本逐行提交本地接口 → 输出到 `batch/` → 自动检查文件大小与尺寸 → 人工看 8 张缩略图挑出 2 张重生成 → 最终确认后交付。日志记录了每张的种子与参数。

### 常见错误与判断

- **把密钥写进公开脚本**：密钥泄露会造成费用与安全问题；使用环境变量或本地配置。
- **自动化跑完不检查**：机器可能生成空图、错图或违规图；必须人工抽检。
- **没保存参数的批量结果**：想修改某一张时无法复现，只能整批重来。

### 练习任务

完成一张批量任务表与流程图，标出至少两个人工节点（抽检与发布确认）。有编程条件者跑通 2 条并保存日志样例。

### 自检与小结

自动化 = 明确输入 + 可靠队列 + 可追溯日志 + 自动检查 + 人工验收。下一课回到最实用的选择：面对具体场景，到底用本地工具、ComfyUI 工作流、API 还是平台？

### 来源

- A 级：ComfyUI、AUTOMATIC1111 等本地工具与主流云平台的官方 API 文档
- B 级：站内词条「API 访问」「ComfyUI MCP」「Agent 工作流」「Agent 基础」

### 延伸讲解

学习「API 与自动化：让重复任务自己跑」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「API 与自动化：让重复任务自己跑」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「API 与自动化：让重复任务自己跑」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「API 与自动化：让重复任务自己跑」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「API 与自动化：让重复任务自己跑」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「API 与自动化：让重复任务自己跑」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Understand that automation does not let AI decide for you; it hands repetitive, deterministic steps to scripts and keeps you at goal setting, quality acceptance and exceptions.

### The idea

There are two program entry points. Local tool APIs: many local tools open a local interface after launch; scripts submit prompts and settings and receive images or task status; ComfyUI can accept a whole workflow graph. Cloud APIs: platforms issue keys, bill per request and return results; they need no hardware but carry cost and data considerations. Local keeps data on your machine and has no per-call fee, but depends on hardware.

A minimum reliable flow: an input table with one row per task containing prompt, seed, size, model and filename; a queue submitting rows and recording status; generation saving originals and settings; acceptance with automatic checks for file existence, dimensions and non-empty output plus human spot checks for composition, text and compliance. Failures must raise clear errors rather than skip silently. Settings must be archived with results. Batch outputs need sampling review, especially text, hands and sensitive content. Generation is not publishing; keep human confirmation. When using third-party automation, grant only trusted scope and never expose keys.

### Steps

1. List repetitive tasks, such as 20 series illustrations or 10 style variants.
2. Write rows and output naming rules in a sheet.
3. Draw the flow: input, queue, generation, log, auto check, human check.
4. If you code, run the first two rows through a local API and inspect logs; otherwise semi-automate with the sheet.
5. Define failure handling: retries, notification and who takes over.

### Pitfalls

- Putting keys in public scripts; use environment variables or local config.
- Skipping inspection after automation; empty, wrong or unsafe images slip through.
- Not archiving settings, so one revision means rerunning the batch.

### Practice and self-check

Complete a batch task sheet and flow diagram marking at least two human nodes, spot check and publish approval, and run two rows if you code. Next, choosing among local tools, ComfyUI, APIs and platforms.

<!-- auto-expanded-20261217 -->
