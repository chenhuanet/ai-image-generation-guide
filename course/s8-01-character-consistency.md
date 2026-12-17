---
id: s8-01-character-consistency
kind: lesson
stage: 8
order: 1
title_zh: 角色一致性生产：从锚点到系列成图
title_en: 'Character Consistency at Production Scale: From Anchor to Series'
dek_zh: 用「锚点图 + 角色描述块 + 参考图/角色 LoRA + 固定种子 + 局部修复 + 漂移检查」组合，稳定产出同一角色的系列图。
dek_en: 'Combine anchor images, a fixed character paragraph, references or a character LoRA, fixed seeds, local repair and a drift checklist to produce consistent series.'
objectives_zh:
  - 设计一条可复用的角色生产管线，并明确每一步由哪种工具负责
  - 在参考图、角色 LoRA 与局部重绘之间按一致性强度与成本做选择
  - 建立漂移检查表与版本留档，避免系列中途角色变脸
objectives_en:
  - 'Design a reusable character pipeline and assign a tool to each step'
  - 'Choose among references, character LoRA and inpainting by consistency strength and cost'
  - 'Build a drift checklist and version archive to prevent mid-series face changes'
practice_zh:
  - 为同一角色做 4 张不同场景与动作的系列图（至少 2 张使用新场景），逐张用漂移检查表打分，保存角色描述块、LoRA/参考图设置与种子；写出你的生产流程。
practice_en:
  - 'Produce four series images of one character in different scenes and actions, score each with a drift checklist, save the character block, LoRA or reference settings and seeds, and write your pipeline.'
checklist_zh:
  - 我有一份逐字复用的角色描述块和至少三张锚点图
  - 我知道高一致性量产时角色 LoRA 更省力，偶尔几张用参考图即可
  - 我每张成图都过漂移检查表，不通过先局部修复而不是整张重来
  - 我给角色资产标了版本号，换 LoRA 或底模时知道会影响哪些图
checklist_en:
  - 'I have a verbatim character paragraph and at least three anchor images'
  - 'I know a character LoRA saves effort at scale while references suffice for occasional images'
  - 'Every output passes the drift checklist; failures are repaired locally first'
  - 'Character assets are versioned so swapping LoRA or base does not confuse earlier work'
entries: [consistent-character, consistency-model, lora-training, identity-drift]
prereq: [s7-10-stage-practice-lora]
image: /assets/diagrams/ai-course-character-pipeline.svg
image_alt_zh: 角色资产管线示意图：锚点、数据集、训练验证、生产与验收
image_alt_en: 'Diagram of the character asset pipeline: anchor, dataset, training, production and acceptance'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

第 4 阶段你学过用参考图和局部重绘维持角色，第 7 阶段学了训练角色 LoRA。现在把它们组合成一条生产管线：给绘本、连载、品牌 IP 等场景稳定地出系列图。

### 先修与准备

- 已有一个角色资产：锚点图、描述块，以及至少一种手段（角色 LoRA 或参考图流程）。
- 准备一个需要 4 张系列图的小需求（不同场景与动作）。

### 核心讲解

角色一致性管线分五步：**① 锚点与描述块**——正面、侧面、全身至少三张标准图，文字描述块列出不可变特征（发型、脸型、标志物、主色）。**② 生成方式选择**——偶尔几张用参考图/IP-Adapter（0.5–0.65）+ 固定描述块；系列超过 10 张或有复杂动作，用角色 LoRA（权重 0.6–0.85）配描述块。**③ 固定变量**——角色描述块逐字复用；LoRA 与底模版本固定；需要同构图对比时锁种子，跨场景则可换种子但保留其他。**④ 局部修复**——换场景后脸、手或标志物漂移，用局部重绘以锚点脸修回，不要整张重生成。**⑤ 漂移检查与归档**——逐张打勾（脸型眉眼、发型、肤色、服装主色、标志物、手与比例），通过才进终稿；资产标版本（如 `atan_v1`），换版本必须重跑一组验证。

**一致性来源优先级**：训练 LoRA（强，适合量产）> 参考图 + 描述块（中，灵活）> 纯提示词（弱，只适合草稿）。别把过多手段叠满（LoRA 高权重 + 参考图高强度 + 局部重绘反复修），容易僵硬或互相打架；通常一个主手段加检查修复就够。

### 上手步骤

1. 建立角色资产卡：描述块、三张锚点文件名、手段与版本。
2. 按需求决定用 LoRA 还是参考图，写固定提示词骨架。
3. 生成四张：两张常见场景、两张新场景，记录每张参数。
4. 逐张过漂移检查表；不通过的先局部重绘或调权重，再复测。
5. 输出最终四张与角色管线说明（一页）。

### 示例

> 角色「邮差阿炭」：LoRA 0.7 + 描述块 `teen boy, dark green cap, round face…`。
> 图一书店整理书架：通过；图二雨夜骑车：脸略瘦、邮件包颜色偏暗 → 局部重绘修脸幅度 0.45，通过；图三茶馆门口休息：通过；图四雪天远景全身：远处脸糊、比例缩短 → 以图一全身锚点重画下半身，通过。
> 归档：`atan_v1_character_pipeline.md`，含权重、种子、失败记录与修复动作。

### 常见错误与判断

- **每张图改一次角色描述**：文字变了人就变；描述块必须逐字复用。
- **只用提示词硬撑系列**：超过几张脸就漂；要么参考图，要么训练 LoRA。
- **发现漂移就整张重抽**：既浪费又会出新漂移；局部重绘修回锚点更稳。

### 练习任务

完成四张系列图、漂移检查表与一页管线说明。再写一条「升级条件」：什么情况下你会从参考图方案升级到训练 LoRA？

### 自检与小结

角色一致性的本质是：把锚点固定好、把主手段选对、用检查表守住底线。下一课把「一个角色」扩展到「一套风格与品牌视觉」。

### 来源

- A 级：主流生成工具与训练平台关于一致角色、参考图与 LoRA 的官方文档
- B 级：站内词条「角色一致性」「一致性模型」「LoRA 训练」「身份漂移」

### 延伸讲解

学习「角色一致性生产：从锚点到系列成图」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「角色一致性生产：从锚点到系列成图」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「角色一致性生产：从锚点到系列成图」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「角色一致性生产：从锚点到系列成图」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「角色一致性生产：从锚点到系列成图」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「角色一致性生产：从锚点到系列成图」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Stage 4 kept characters with references and inpainting; Stage 7 trained a character LoRA. Now combine them into a production pipeline for picture books, serials and brand IP.

### The idea

Five steps. Anchors and character paragraph: at least three standard views with an invariant list of hair, face, signature item and main colours. Method choice: for occasional images use references with IP-Adapter at 0.5–0.65 plus the paragraph; for more than ten images or complex poses use a character LoRA at 0.6–0.85 with the paragraph. Fixed variables: reuse the paragraph verbatim, lock LoRA and base versions, fix seed for same-composition comparisons while other scenes may vary seeds. Local repair: when faces, hands or signature items drift, inpaint back toward the anchor instead of regenerating everything. Drift check and archive: tick face and brows, hair, skin, outfit colour, signature item, hands and proportions each output; version assets such as atan_v1 and revalidate after any version change.

Consistency strength runs from trained LoRA (strong, for batches) to references plus paragraph (medium, flexible) to prompts alone (weak, drafts). Do not stack every method at maximum, which causes stiffness and conflicts; one primary method plus checks and repairs is enough.

### Steps

1. Create a character asset card with paragraph, anchors, method and version.
2. Choose LoRA or references by need and write a fixed prompt skeleton.
3. Generate four images, two common scenes and two new ones, logging settings.
4. Run the checklist; repair locally or adjust weights, then retest.
5. Deliver four images and a one-page pipeline note.

### Pitfalls

- Editing the character description each time; keep it verbatim.
- Relying on prompts alone for a series; use references or a LoRA.
- Rerolling whole images when drift appears; inpaint back to the anchor.

### Practice and self-check

Complete four images, the checklist and a one-page note, plus your upgrade condition from references to a trained LoRA. Next, extending to style and brand visuals.

<!-- auto-expanded-20261217 -->
