---
id: s5-08-model-license
kind: lesson
stage: 5
order: 8
title_zh: 模型许可与商用边界：三张清单一起看
title_en: 'Model Licences and Commercial Boundaries: Read Three Lists Together'
dek_zh: 开源不等于无条件可用；模型许可、输出内容、素材与使用方式三方面共同决定一次生成能不能商用。
dek_en: 'Open source is not unconditional use. Model licence, output content, source materials and how the image is used jointly decide commercial usability.'
objectives_zh:
  - 区分模型许可、平台条款与输出内容权利三件不同的事
  - 读懂常见开放模型许可中的商用、署名与再分发要求
  - 建立发布前的三栏自查表，避免侵权与误导风险
objectives_en:
  - 'Distinguish model licences, platform terms and rights in outputs'
  - 'Read common open-model terms on commercial use, attribution and redistribution'
  - 'Build a three-column pre-publish check to avoid infringement and misleading use'
practice_zh:
  - 查你近期用过的两个模型或平台，各写出三条关键许可/条款要点；再挑一张准备公开的成图，按「模型—素材—内容」三栏自查并写结论。
practice_en:
  - 'Check two models or platforms you recently used and list three key licence points each; then run a three-column check (model, materials, content) on one image you plan to publish.'
checklist_zh:
  - 我知道「开源权重」不代表没有使用限制
  - 我会保留使用的模型名、版本与许可来源记录
  - 我不用生成图冒充真实照片或伪造他人代言
  - 涉及真实人物、商标、在世艺术家风格与敏感主题时，我会额外谨慎并咨询专业意见
checklist_en:
  - 'I know open weights do not mean unlimited use'
  - 'I keep records of model names, versions and licence sources'
  - 'I do not pass generated images off as real photos or fabricate endorsements'
  - 'I take extra care and seek professional advice on real people, trademarks, living artists'' styles and sensitive topics'
entries: [license-compare, commercial-use, open-vs-closed, style-and-consent]
prereq: [s5-07-model-sourcing-merging]
image: /assets/diagrams/ai-course-license-matrix.svg
image_alt_zh: 模型许可、输出素材与使用方式三栏商用判断示意图
image_alt_en: 'Diagram of three commercial checks: model licence, materials and output use'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

这一课不讲「如何用模型画出好看的图」，而是回答一个更现实的问题：这张图能不能拿去做生意、发广告、印在产品上？这里只作一般性知识说明，不构成法律意见；重要商业项目请咨询专业人士。

### 先修与准备

- 做过模型评估卡，知道自己常用的模型来源。
- 准备一张你近期满意并可能公开的成图。

### 核心讲解

商用判断要看三份互相独立的清单：

**一、模型许可**。开放模型通常附有 LICENSE，常见要点包括：是否允许商业使用、是否要求署名或保留版权声明、是否允许再分发微调后的权重、是否对某些用途设限。有的模型分社区版与商业版，条款不同；有的要求衍生模型沿用相同许可。模型库页面写的「可商用」只是摘要，最终以 LICENSE 原文为准。

**二、平台条款**。闭源平台与在线工具的用户协议通常规定：输出的归属、平台是否可将你的输入用于改进服务、是否允许将输出用于商业、是否需要标注 AI 生成。平台可能随时更新条款，保留你发布当时的版本记录。

**三、输出内容与素材**。即便许可与平台都允许，以下风险仍由使用者承担：使用未授权的参考图或他人作品做风格模仿；生成与真实人物高度相似且未获许可的肖像；出现他人商标、角色形象；在没有标注的情况下让人误以为是真实照片或新闻现场；复制在世艺术家的独特风格用于商业销售。

### 上手步骤

1. 找出你常用的两个模型或平台的许可/条款页面，各摘录三条与商用、署名、再分发有关的要点。
2. 对你选定的成图做三栏自查：模型许可是否允许、素材是否有授权、内容是否有肖像/商标/误导风险。
3. 若任何一栏不确定，标红并考虑替换模型、重新生成或不用这张图。
4. 把模型名、版本、许可链接、生成日期记入项目档案。

### 示例

> 成图：咖啡馆新品海报，参考了某张网上的水彩插画做风格参考。
> 模型栏：开放的 SDXL 系模型，许可允许商用，无额外署名要求——通过。
> 素材栏：风格参考图来源不明，无法确认授权——标红；改为只写风格词并重做——通过。
> 内容栏：画面无真实人物、无商标、文字为自创——通过；发布时按平台要求标注 AI 生成。

### 常见错误与判断

- **「模型是开源的，所以随便用」**：许可可能限制商用、要求署名或限制再分发。
- **把风格参考当风格词**：直接拿在世艺术家作品做参考并商用，风险高；改用流派、媒介与特征描述。
- **生成图不标注**：很多平台要求标注 AI 生成，也容易造成误导；按平台与法规要求披露。

### 练习任务

完成两个模型/平台的许可摘要和三栏自查表。再写一条你以后发布时的固定检查语：「模型：___；许可：___；素材：___；内容风险：___；披露：___」。

### 自检与小结

商用合规 = 模型许可 + 平台条款 + 素材授权 + 内容风险 + 适当披露。它不能保证你赚钱，但能避免大多数低级踩坑。下一课用一场模型选择练习把第 5 阶段收束：同一个需求，如何挑一个「够好且合规」的模型组合。

### 来源

- A 级：相关模型官方 LICENSE 与各平台用户协议原文
- B 级：站内词条「许可对比」「商业使用」「开放 vs 闭源」「风格与同意」

### 延伸讲解

学习「模型许可与商用边界：三张清单一起看」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「模型许可与商用边界：三张清单一起看」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「模型许可与商用边界：三张清单一起看」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「模型许可与商用边界：三张清单一起看」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「模型许可与商用边界：三张清单一起看」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

This lesson is not about making prettier images but a practical question: can this image be sold, advertised or printed? It is general knowledge, not legal advice; consult a professional for major commercial projects.

### The idea

Check three independent lists. First, the model licence: open models usually ship a LICENSE covering commercial use, attribution or copyright notices, redistribution of fine-tuned weights and restricted uses. Some have community and commercial editions; some require derivatives to keep the same licence. "Commercial use allowed" on a library page is a summary; the LICENSE text is authoritative.

Second, platform terms: closed platforms and online tools specify who owns outputs, whether inputs may improve the service, whether outputs may be commercial and whether AI disclosure is required. Terms change; keep a record of the version when you published.

Third, output content and source materials. Even when licences and terms allow use, the user bears risks for unauthorised references or imitating others' works, likenesses of real people without consent, trademarks or characters, passing images off as real photos or news, and commercially copying a living artist's distinctive style.

### Steps

1. Pick two models or platforms you use and list three points each on commercial use, attribution and redistribution.
2. Run the three-column check on one image: model licence, material rights, content risks.
3. Flag any uncertain column and consider another model, a new generation or dropping the image.
4. Record model name, version, licence link and date in your project file.

### Pitfalls

- Assuming open source means unrestricted use.
- Treating a living artist's work as a style reference for commercial output; use movement, medium and traits instead.
- Omitting AI disclosure where platforms or law require it.

### Practice and self-check

Finish the licence summaries and three-column table, then write your standard publish line: model, licence, materials, content risk, disclosure. If every column is checked before publishing, you are ready for the model-choice practice.

<!-- auto-expanded-20261217 -->
