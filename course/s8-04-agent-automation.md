---
id: s8-04-agent-automation
kind: lesson
stage: 8
order: 4
title_zh: Agent 协作与自动化：把流程交给系统，把判断留给人
title_en: 'Agent Collaboration and Automation: Give Flow to the System, Judgment to People'
dek_zh: 生成类 Agent 可以理解目标、拆解任务、调用工具与检查结果；靠谱的做法是限定权限、保留检查点、失败可见并有人工验收。
dek_en: 'Generative agents can understand goals, split tasks, call tools and check results. Reliable use means limited permissions, checkpoints, visible failures and human acceptance.'
objectives_zh:
  - 说出生成 Agent 的典型能力与边界（会规划与调工具，但可能误解与幻觉）
  - 设计人机分工：哪些步骤自动化、哪些必须人工确认
  - 为 Agent 任务写清目标、素材、输出规格与验收标准
objectives_en:
  - 'State typical abilities and limits of generative agents: they plan and call tools but can misread and hallucinate'
  - 'Design human-machine division: what to automate and what must be confirmed'
  - 'Write clear goals, materials, output specs and acceptance criteria for agent tasks'
practice_zh:
  - 选一个多步骤小任务（例如「把 5 段文字主题做成 5 张统一风格配图并整理文件」），写出任务说明、步骤拆分、工具清单、人工检查点与失败处理，然后手动或借助工具试跑。
practice_en:
  - 'Take a multi-step task such as five matching illustrations for five text topics with organised files, write the brief, step split, tool list, human checkpoints and failure handling, then run it manually or with tools.'
checklist_zh:
  - 我给 Agent 的任务包含目标、素材来源、输出规格与明确的验收标准
  - 我限定了它能使用的工具与操作范围，不把密钥或敏感数据交给不信任的工具
  - 我在批量生成、发布与付费操作前设置了人工确认
  - 我要求日志与失败记录，出现错误能定位到步骤并回退
checklist_en:
  - 'My agent brief contains goal, materials, output specs and explicit acceptance criteria'
  - 'I limit tools and scope and do not hand keys or sensitive data to untrusted tools'
  - 'I set human confirmation before batch generation, publishing and paid actions'
  - 'I require logs and failure records so errors can be traced and rolled back'
entries: [agent-basics, agent-workflow, agent-ecosystem, api-access]
prereq: [s8-03-batch-production]
image: /assets/diagrams/ai-course-api-automation.svg
image_alt_zh: API 与自动化三要点示意图：何时用、最小可靠结构、人的位置
image_alt_en: 'Diagram of automation: when to use, reliable structure, the human role'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

理解「Agent 工作流」在创作生产中的真实作用：它擅长把散落的工具、文件和步骤编排起来；它也可能过度自信、误解需求或调用错工具。设计好边界，它才是帮手。

### 先修与准备

- 已掌握批量生产与 API 基础概念。
- 有一个多步骤小任务可用来练习：例如给 5 个主题做统一风格配图并输出带命名与清单的文件夹。

### 核心讲解

**生成 Agent 能做什么**：读需求、拆步骤、写提示词、调用生成工具或本地工作流、整理输出文件、根据反馈迭代。**不能盲目信任什么**：它可能把模糊需求当真、漏掉风格一致性、失败后不承认、或在没有检查时说「完成」。因此任务说明要写成可验收的形式。

**任务说明五要素**：① 目标与受众；② 素材（可用参考图/角色卡/风格规范，以及禁止使用的素材）；③ 输出规格（数量、尺寸、格式、命名、目录结构）；④ 验收标准（主体、风格一致性、无乱码、合规标注）；⑤ 限制与权限（可用工具、预算上限、不得自动发布、不得外传数据）。

**人机分工原则**：规划与批量执行可交给系统；**目标定义、风格定调、抽样审图、合规确认与最终发布**由人负责。流程中设置检查点：先出 1–2 张草稿确认方向，再跑批量；批量后自动检查加人工抽检；发现偏差回退检查点，而不是一路跑到底。任何涉及付费、对外发布、删除文件的操作都保留人工确认。日志里要能看到每一步用了什么提示词、什么工具、输出在哪里。

### 上手步骤

1. 写五要素任务说明，越具体越好。
2. 把任务拆成：理解需求 → 确认风格样例 → 批量生成 → 质检 → 整理交付。
3. 标出三个检查点：风格样例确认、批量后抽检、发布前确认。
4. 试跑任务，记录 Agent/工具失败或误解的地方，补进任务说明或限制。
5. 整理输出目录与一份变更记录。

### 示例

> 任务：为 5 篇「城市里的老手艺」文章各配 1 张统一风格的横版图（16:9），非商用。
> 素材：站内风格规范「晨雾院落」；不使用任何未授权照片。
> 输出：`articles/cover_01.jpg`…`cover_05.jpg`，1600×900，附一份 `manifest.md` 记录每张提示词与种子。
> 检查点：先出「修伞」草稿确认风格 → 确认后批量 5 张 → 抽检 3 张发现第 4 张手部异常，返工 1 张 → 人工确认后交付。
> 记录：Agent 自动整理了命名与清单；风格确认与最终交付由我完成。

### 常见错误与判断

- **只给一句「帮我做套图」**：结果随机且难验收；任务说明必须含规格与标准。
- **让 Agent 自动发布或自动付费**：风险高；保留人工确认。
- **不看日志只看最终话术**：Agent 说完成不等于符合标准；验收看文件与抽检。

### 练习任务

完成一份 Agent 任务说明与试跑记录，写下你设了哪些检查点、实际哪里出了问题、下次会怎样改说明。再写一句「哪些步骤我永远不会交给自动化」。

### 自检与小结

Agent 负责编排与执行，人负责目标、审美与责任。把任务说明写清楚、检查点设好，自动化才是放大器。下一课看一个具体的连接方式：ComfyUI 与外部助手协作。

### 来源

- A 级：通用 Agent 与工作流工具的官方文档中关于工具调用、权限与日志的说明
- B 级：站内词条「Agent 基础」「Agent 工作流」「Agent 生态」「API 访问」

### 延伸讲解

学习「Agent 协作与自动化：把流程交给系统，把判断留给人」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「Agent 协作与自动化：把流程交给系统，把判断留给人」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「Agent 协作与自动化：把流程交给系统，把判断留给人」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「Agent 协作与自动化：把流程交给系统，把判断留给人」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「Agent 协作与自动化：把流程交给系统，把判断留给人」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

Understand what agent workflows really do in creative production: they orchestrate scattered tools, files and steps, and can also be overconfident, misread needs or call the wrong tool. Clear boundaries make them useful.

### The idea

Agents read briefs, split steps, write prompts, call generators or local workflows, organise outputs and iterate on feedback. Do not trust blindly: they may treat vague requests as settled, miss style consistency, hide failure or claim done without checks. Write acceptance-ready briefs.

Five brief elements: goal and audience; materials such as references, character cards and style guides, plus forbidden materials; output specs of count, size, format, naming and folder structure; acceptance criteria for subject, style consistency, no garbled text and compliance labels; limits and permissions for tools, budget, no auto-publish and no data leaks.

Division: planning and batch execution can go to the system; goal definition, style direction, sampling review, compliance confirmation and final publishing stay human. Set checkpoints: one or two drafts to confirm direction before batch; auto checks plus spot checks after; if drift, roll back to the checkpoint instead of running to the end. Paid actions, external publishing and file deletion keep human confirmation. Logs should show prompts, tools and output locations for each step.

### Steps

1. Write the five-element brief.
2. Split into understand, confirm style sample, batch generate, QC, deliver.
3. Mark three checkpoints: style sample, post-batch spot check, pre-publish.
4. Run and record failures or misreadings, refining the brief or limits.
5. Organise outputs and a change record.

### Pitfalls

- One-line "make me a set"; results are random and hard to accept.
- Letting agents auto-publish or auto-pay.
- Reading only the final message instead of files and checks.

### Practice and self-check

Complete a brief and trial run, note checkpoints, problems and brief improvements, and write what you will never hand to automation. Next, ComfyUI and assistant collaboration.

<!-- auto-expanded-20261217 -->
