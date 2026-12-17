---
id: s8-06-compliance-overview
kind: lesson
stage: 8
order: 6
title_zh: 合规总览：AI 图像商业使用的四道关
title_en: 'Compliance Overview: Four Gates for Commercial AI Images'
dek_zh: AI 图像能不能用、怎么用、要不要标注，取决于模型许可、素材与肖像、内容真实性、披露与用途四道关。
dek_en: 'Whether and how an AI image can be used depends on four gates: model licence, materials and likeness, content truthfulness, and disclosure and use.'
objectives_zh:
  - 说出 AI 图像合规的四道关及各自检查要点
  - 区分法律要求、平台规则与商业伦理三层约束
  - 形成「先查后做」的习惯，而不是做完再补
objectives_en:
  - 'Name the four compliance gates and their checks'
  - 'Distinguish legal requirements, platform rules and business ethics'
  - 'Build a check-before-making habit rather than fixing afterwards'
practice_zh:
  - 选一个你计划发布的 AI 图像用途（公众号配图、商品详情、活动海报等），按四道关逐项写检查结论与证据链接/截图位置；不确定项标红并写替代方案。
practice_en:
  - 'Pick a planned use such as an article image, product detail or event poster, write a verdict and evidence for each gate, flag uncertainties in red and note alternatives.'
checklist_zh:
  - 我检查了模型许可（是否允许商用、署名、再分发）
  - 我确认素材与肖像授权，没有未许可的真实人物、商标或他人作品
  - 我不让 AI 图像误导为真实照片、新闻现场或他人代言
  - 我按平台规则与适用法规做了 AI 生成披露与记录留存
checklist_en:
  - 'I checked the model licence for commercial use, attribution and redistribution'
  - 'I confirmed material and likeness rights: no unauthorised real people, trademarks or others'' works'
  - 'I do not let AI images mislead as real photos, news scenes or endorsements'
  - 'I disclose AI generation where rules or law require and keep records'
entries: [compliance-checklist, commercial-use, license-compare, disclosure]
prereq: [s8-05-comfyui-mcp]
image: /assets/diagrams/ai-course-compliance-checklist.svg
image_alt_zh: 合规与商业发布清单示意图：许可条款、素材内容与发布标注
image_alt_en: 'Diagram of commercial publishing checklist: licence, materials and content, publishing labels'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

建立合规全局观。本课与后续课程是一般性知识整理，不构成法律意见；具体商业项目请按所在地法规与专业律师意见执行。

### 先修与准备

- 已完成第 5 阶段模型许可与第 4 阶段来源标注练习。
- 挑一个你真实计划发布或已经发布的 AI 图像项目。

### 核心讲解

**第一关：模型与平台许可**。你用的底模、LoRA、放大模型各自有许可；在线平台有用户协议。核对：是否允许商业使用、是否要求署名或保留声明、是否限制再分发、平台是否允许输出用于你的具体用途。保留许可链接与版本日期。

**第二关：素材与肖像**。参考图、风格参考、训练数据是否授权？是否出现真实人物（尤其未获同意的肖像）、名人、私人个体？是否包含他人商标、品牌标识、受保护角色形象？真实建筑与艺术品也可能有额外权利。原则：没有明确授权的真实人物和他人作品，不进商业链路。

**第三关：内容真实性**。是否可能让人误以为是真实照片、新闻现场、官方文件或他人代言？AI 图像用于广告与宣传时，不得虚假宣传或冒充真人实拍；涉及产品功能、医疗、金融等高风险领域要格外谨慎，必要时标注「示意图 / AI 生成」。

**第四关：披露、用途与记录**。很多平台要求标注 AI 生成内容；部分地区法规对深度合成内容有标识要求；行业与客户合同也可能有披露条款。保存生成记录（模型、提示词、日期、版本）便于回应质疑。合规不是一个人一次的打勾，而是流程：**立项前查许可与素材，生成中留记录，发布前做四关检查，发布后保留证据**。

### 上手步骤

1. 写清用途：给谁看、发在哪、是否商业推广、是否涉及真实人物或品牌。
2. 逐关填写检查表：通过 / 风险 / 不确定。
3. 不确定项标红，列出替代方案（换模型、换素材、改用原创、加标注或不用）。
4. 记录证据位置与检查日期，发布前复核一次。

### 示例

> 用途：咖啡馆新品海报，发在门店公众号与店内屏幕。
> 第一关：底模许可允许商用，在线工具条款允许商业输出并建议标注 AI 生成——通过。
> 第二关：无真实人物，无竞品商标，画面中英文招牌为自创——通过。
> 第三关：海报为艺术化场景图，不宣称实拍——通过。
> 第四关：公众号文末注明「配图由 AI 生成并经后期排版」；生成记录与许可链接归档——通过。

### 常见错误与判断

- **「网上很多人在用」不等于合规**：别人的做法不能转移你的风险。
- **只查模型许可，忽略平台条款与素材**：四关缺一不可。
- **生成记录不留**：被质疑时无法证明来源与授权；从项目开始就归档。

### 练习任务

完成你的四道关检查表，写清每一项证据与不确定项。再找一份你欣赏的商业 AI 海报，用四关框架分析它可能的合规要点（仅分析，不下法律结论）。

### 自检与小结

合规四关：模型与平台许可 → 素材与肖像 → 内容真实性 → 披露与记录。先查再做，比事后补救便宜得多。下一课深入第二关：肖像权、商标与风格模仿的边界。

### 来源

- A 级：相关模型许可、平台条款与官方监管指引中关于 AI 生成内容标识与商业宣传的说明
- B 级：站内词条「合规清单」「商业使用」「许可对比」「披露」

### 延伸讲解

学习「合规总览：AI 图像商业使用的四道关」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「合规总览：AI 图像商业使用的四道关」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「合规总览：AI 图像商业使用的四道关」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「合规总览：AI 图像商业使用的四道关」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「合规总览：AI 图像商业使用的四道关」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

Build a global view of compliance. This and following lessons are general information, not legal advice; follow local law and professional counsel for specific commercial projects.

### The idea

Gate one: model and platform licences. Base models, LoRAs and upscalers each have licences; online platforms have terms. Check commercial use, attribution, redistribution and whether your specific use is allowed. Keep links and version dates.

Gate two: materials and likeness. Are references, style references and training data authorised? Do real people appear, especially without consent, including celebrities and private individuals? Are there trademarks, logos or protected characters? Real buildings and artworks may carry extra rights. Without clear authorisation, keep real people and others' works out of commercial pipelines.

Gate three: truthfulness. Could the image be mistaken for a real photo, news scene, official document or endorsement? In advertising, do not falsely claim real photography or misrepresent product functions; be extra careful in health, finance and similar high-risk fields and label as illustrative or AI-generated where needed.

Gate four: disclosure, use and records. Many platforms require AI labels; some jurisdictions require labels for synthetic media; client contracts may require disclosure. Keep generation records with model, prompt, date and version. Compliance is a process: check licences and materials before starting, log during generation, run the four gates before publishing and keep evidence afterwards.

### Steps

1. State the use: audience, channel, commercial or not, real people or brands involved.
2. Fill each gate as pass, risk or uncertain.
3. Flag uncertain gates and list alternatives: another model, another source, original work, labelling or dropping it.
4. Record evidence and date and recheck before publishing.

### Pitfalls

- "Many people online do this" is not compliance; it does not transfer your risk.
- Checking only model licences and missing platform terms and materials.
- No generation records, so you cannot prove origin later.

### Practice and self-check

Complete your four-gate table with evidence and uncertainties, then analyse a commercial AI poster you like through the same gates without giving legal conclusions. Next, likeness, trademarks and style boundaries.

<!-- auto-expanded-20261217 -->
