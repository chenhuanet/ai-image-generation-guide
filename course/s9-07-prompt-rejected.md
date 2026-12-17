---
id: s9-07-prompt-rejected
kind: lesson
stage: 9
order: 7
title_zh: 提示词被拒：平台拦截、内容政策与敏感词
title_en: 'Rejected Prompts: Platform Blocks, Content Policies and Sensitive Terms'
dek_zh: 被拒不一定是你写错了：平台内容政策、敏感词、真实人物与品牌名、以及模型安全过滤都可能拦截；学会看提示、做安全改写与合规绕行（不是绕过规则）。
dek_en: 'A rejection is not always a mistake: platform policies, sensitive words, real people and brands, and safety filters all block prompts. Read the reason, rewrite safely and follow the rules rather than bypassing them.'
objectives_zh:
  - 区分四类被拒原因：内容政策、敏感词误伤、真实人物/品牌、安全过滤与参数错误
  - 用安全、具体、原创的提示词改写被误伤的正常需求
  - 理解举报与申诉边界：不试图绕过平台安全规则进行违规生成
objectives_en:
  - 'Separate four rejection causes: content policy, false-positive words, real people or brands, safety filters and setting errors'
  - 'Rewrite falsely blocked normal needs safely, concretely and originally'
  - 'Understand appeal boundaries and never try to bypass safety rules for prohibited content'
practice_zh:
  - 回忆或找一条被平台拒绝的正常提示词（例如含医疗、暴力误会词的普通场景），写出被拒提示与改写后的安全版本，比较两者并记录平台反馈。
practice_en:
  - 'Recall a normal prompt rejected by a platform, write the rejected text and a safe rewrite, compare them and record the platform feedback.'
checklist_zh:
  - 我知道平台有各自的内容政策，违规内容不应尝试生成或绕过
  - 我遇到疑似误伤时，先删掉可能触发误判的词并改写为具体、原创、非敏感描述
  - 我避免在提示词中写真实人物、名人、品牌名与受保护角色
  - 我不把「换说法绕过审核」用于生成违规内容；正常需求可换模型或换平台按规则申诉
checklist_en:
  - 'I know platforms have content policies and will not attempt prohibited content or bypasses'
  - 'For suspected false positives I remove trigger-like words and rewrite concretely, originally and safely'
  - 'I avoid real people, celebrities, brands and protected characters in prompts'
  - 'I never use rephrasing to bypass moderation for prohibited content; for normal needs I change tools or appeal within rules'
entries: [prompt-rejected, negative-prompt, prompt-weighting, style-and-consent]
prereq: [s9-06-reproducibility-fail]
image: /assets/diagrams/ai-course-negative-prompt.svg
image_alt_zh: 负面提示词与敏感内容改写示意图
image_alt_en: 'Diagram of negative prompts and sensitive content rewriting'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

提示词提交后被拒、报错或生成被拦截，是实际使用中很常见的摩擦。本课帮你分辨原因、处理正常需求的误伤，并明确安全边界。

### 先修与准备

- 回想一次被拒或收到警告的经历（或阅读你常用平台的内容政策摘要）。
- 准备一条可能被误判的正常提示词。

### 核心讲解

**四类常见原因**：

1. **内容政策违规**：涉及违法、暴力伤害、色情、仇恨、未成年人不当内容等，平台会拒绝。这类内容不应尝试生成，也不应通过换词绕过；本课不提供任何绕过方法。
2. **真实人物与品牌**：许多平台禁止生成真实公众人物、名人肖像或版权角色、品牌标识。处理是改为虚构原创人物或一般性外貌描述（第 8 阶段第 7 课），商业用途另查授权。
3. **敏感词误伤**：正常场景里可能出现被过滤器误判的词——如「手术灯」「古战场」「血红色嘴唇」「枪」等。平台反馈常比较笼统（「违反内容政策」）。处理：理解平台规则，把描述改成更具体、更日常、无歧义的表达（「医院走廊的冷白灯光」「秋日纪念碑」「深红色口红」），去掉可能引发误解的比喻与夸张。
4. **参数或格式错误**：提示词过长、特殊符号、不支持的参数、图片尺寸异常、输入文件违规，也会以报错形式出现。核对平台限制与报错文本，修正格式。

**遇到被拒怎么办**：先读反馈与平台政策；确认是否属于禁止内容——是，就放弃该方向；属于误伤，则做安全、具体、原创改写后重试；多次仍不行就换更合适的平台或模型，或在规则允许范围内申诉。记录「被拒提示 → 原因判断 → 安全改写结果」，形成自己的提示词规范。**伦理边界**：不嘲笑、不诋毁，不生成误导性内容，不规避平台安全机制。

### 上手步骤

1. 写下被拒提示词与用途，判断是否涉及禁止内容。
2. 若属于正常需求，列出可能触发误判的词与表达。
3. 改写：去真实人名品牌、去夸张刺激词、改具体日常描述、缩短句式。
4. 重新提交并记录结果；仍被拒则检查参数与格式或换平台。
5. 把安全版本记入个人词库，避免下次重复踩坑。

### 示例

> 被拒提示词：「古战场上的士兵，血流成河，手持长枪，黄昏」。
> 判断：正常历史插画需求，但含「血流成河」「长枪」等可能触发暴力词。
> 安全改写：「秋日黄昏的古战场遗址，远处一位披甲的古代士兵剪影，风中旗帜，荒草与残破石墙，苍凉历史插画」。
> 结果：生成成功，氛围仍符合需求，且没有不良内容。

### 常见错误与判断

- **把「绕过审核」当技巧**：用于违规内容既不可取也可能违规；正常需求只需安全改写。
- **完全不看平台政策就反复试**：浪费次数与时间；先读反馈与规则。
- **误伤时只删词不补画面**：删完提示词变空泛；用具体、日常、原创描述补位。

### 练习任务

完成一条被拒提示词的原因分析与安全改写，记录平台结果。再写三句你的「提示词安全守则」：不写什么、怎么写、被拒时先做什么。

### 自检与小结

被拒先分类：违规就停，真实人物品牌就换原创，误伤就做具体安全改写，格式错就改参数。守住边界，创作才长久。下一课看另一类实际问题：分辨率与比例导致的故障。

### 来源

- A 级：主流生成平台官方内容政策、安全使用指南与帮助中心说明
- B 级：站内词条「提示词被拒」「负面提示词」「提示词权重」「风格与同意」

### 延伸讲解

学习「提示词被拒：平台拦截、内容政策与敏感词」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「提示词被拒：平台拦截、内容政策与敏感词」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「提示词被拒：平台拦截、内容政策与敏感词」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「提示词被拒：平台拦截、内容政策与敏感词」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「提示词被拒：平台拦截、内容政策与敏感词」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

Rejected prompts, errors and blocked generations are common friction. Separate the causes, handle false positives on normal needs, and keep clear safety boundaries.

### The idea

Four causes. Content policy violations involving illegal, violent, sexual, hateful or child-inappropriate material are refused by platforms. Such content should not be generated or bypassed by rephrasing; this lesson offers no bypass. Real people and brands: many platforms block public figures, celebrity likenesses, copyrighted characters and logos. Use fictional original characters or general appearance description and check rights for commercial work. False positives on sensitive words: normal scenes may contain words filters misread, such as operating lights, ancient battlefield, blood-red lips or gun. Feedback is often vague, saying policy violation. Understand the rules and rewrite with concrete, everyday, unambiguous phrasing such as cold white hospital corridor light, autumn memorial or deep red lipstick, removing metaphors and exaggeration. Parameter or format errors include overly long prompts, special symbols, unsupported settings, odd image sizes or invalid input files; check limits and error text.

What to do: read feedback and policy; if it is prohibited, drop the direction; if a false positive, rewrite safely, concretely and originally and retry; if it persists, use a more suitable platform or model or appeal within the rules. Record rejected prompt, cause and safe rewrite as your prompt rules. Ethical boundary: do not mock, defame, mislead or evade safety systems.

### Steps

1. Write the rejected prompt and use, and judge whether it is prohibited.
2. For normal needs, list words that may trigger filters.
3. Rewrite: remove real names and brands, remove exaggerated or sensational words, use concrete everyday description and shorter sentences.
4. Resubmit and record; if still rejected, check format and settings or change platform.
5. Add the safe version to your word bank.

### Pitfalls

- Treating moderation bypass as a trick; never for prohibited content, and normal needs only need safe rewriting.
- Retrying without reading policies.
- Deleting trigger words without adding concrete detail, leaving a vague prompt.

### Practice and self-check

Complete one rejection analysis and safe rewrite with platform result, then write three safety rules: what not to write, how to write, and what to do first when rejected. Next, resolution and ratio faults.

<!-- auto-expanded-20261217 -->
