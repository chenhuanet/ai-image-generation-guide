---
id: s5-04-domestic-models
kind: lesson
stage: 5
order: 4
title_zh: 国内模型与中文提示词：母语不是劣势
title_en: 'Domestic Models and Chinese Prompts: Your Native Language Is Not a Disadvantage'
dek_zh: 国产模型对中文语义与本土审美更熟悉；写好中文提示词同样需要结构清晰、词义具体，而不是堆砌辞藻。
dek_en: 'Domestic models understand Chinese semantics and local aesthetics better; good Chinese prompts still need clear structure and concrete words rather than piled-up decoration.'
objectives_zh:
  - 说出国产模型在中文理解、本土风格与访问便利上的常见优势
  - 用「四层结构」写出具体、少歧义的中文提示词
  - 知道中英提示词混用时的注意点与平台选择原则
objectives_en:
  - 'State common strengths of domestic models in Chinese understanding, local aesthetics and access'
  - 'Write concrete, unambiguous Chinese prompts with the four-layer structure'
  - 'Know how to mix Chinese and English prompt terms and how to choose a platform'
practice_zh:
  - 把第 3 阶段的一条中文提示词用「主体细节 + 场景 + 光线 + 风格/镜头」重写并去掉空泛形容词，生成两版对比；再尝试少量英文术语（如景深、逆光）混用是否更好。
practice_en:
  - 'Rewrite one Chinese prompt with concrete subject detail, scene, light, style and lens, removing vague adjectives, generate two versions, then test whether a few English terms help.'
checklist_zh:
  - 我的中文提示词包含主体、动作、位置、材质、光线、构图与风格，且没有「好看」「高级」这类空词
  - 我知道中文句子可以自然表达关系，但一次仍只聚焦一个主要画面
  - 我会先用母语把想法写清楚，再决定是否翻译成英文给英文模型用
  - 我使用国内平台前确认其商用与内容条款
checklist_en:
  - 'My Chinese prompt covers subject, action, position, material, light, composition and style without vague words like beautiful or premium'
  - 'I know Chinese sentences express relationships naturally but still focus on one main picture'
  - 'I write the idea clearly in my native language first, then decide whether to translate for an English-centric model'
  - 'I confirm commercial and content terms before using a domestic platform'
entries: [domestic-models, jimeng-kling, chinese-prompts, web-platforms]
prereq: [s5-03-closed-models]
image: /assets/diagrams/ai-course-model-landscape.svg
image_alt_zh: 开放扩散、新架构与闭源平台三类模型地图示意图
image_alt_en: 'Diagram of three model groups: open diffusion, new architecture and closed platforms'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

用好母语。很多人以为 AI 画图必须写英文，其实关键不在语言，而在「描述是否具体、结构是否清楚」。本课同时认识国内模型生态。

### 先修与准备

- 完成前一课闭源平台练习，准备好一条中文提示词草稿。
- 选一个支持中文提示词的国内平台或开放模型。

### 核心讲解

国产模型（对话式平台、视频/图像生成平台以及开源模型）在三个方面常有优势：**中文语义理解**（成语、节气、器物与生活方式不需翻译）、**本土视觉经验**（茶馆、汉服、山水、街景等题材更少文化误读）、**访问与合规便利**。不同平台也各有偏向，有的擅长写实人像，有的擅长插画、海报或电商图。

写好中文提示词和英文遵循同一套四层结构，只是换成自然中文表达：

- **主体层**：谁/什么、数量、位置、动作、材质与细节——「一位戴圆框眼镜的老人，坐在竹椅上剥橘子，粗布外套」。
- **场景层**：地点、时间、天气、前后景——「江南小镇的清晨，身后是白墙黑瓦与一条湿石板路」。
- **光线与色彩层**：方向、软硬、色温——「柔和侧逆光，冷青色阴影与暖黄晨光」。
- **风格与镜头层**：媒介、画法、镜头感——「纪实感、中景、轻微景深」。

避免空词：「好看」「高级」「氛围感」没有指向性，模型只能猜。中文可以自然写关系句（「老人把橘子递给站在左侧的小女孩」），但一次仍只讲一个主要画面，不要塞进太多事件。中英混用时要谨慎：同一个词没必要两种语言重复；英文参数或专业术语（如 `--ar`、景深）只在平台支持时使用，写进句子里可能被当普通文字。最后，国内平台同样要读商用条款与内容规则。

### 上手步骤

1. 找出你之前一条平淡的中文提示词。
2. 按四层逐项补全，删掉全部空泛形容词。
3. 用同一个平台分别生成「原句」与「重写句」两张对比。
4. 再加一个英文术语（如浅景深）测试平台是否理解良好，记下结论。

### 示例

> 原句：「一个很美的古风女孩，高级感，仙气」。
> 重写：「清晨的竹林里，一位穿素白交领汉服的年轻女子立在石阶旁，低头整理袖口；柔和的侧光穿过竹叶，背景虚化；工笔插画风格，中景。」
> 对比：原句容易得到泛化的仙侠网红脸与乱背景；重写后人物动作、服饰结构、竹林层次与光向都更稳定。

### 常见错误与判断

- **堆砌唯美词**：辞藻不增加画面信息，反而稀释主体；用看得见的细节替代。
- **中英混杂重复**：同一词写「红色 red」不会更好，只会增加噪声或误触发。
- **盲目相信「母语一定更好」**：中文模型表现好不代表所有平台都一样，仍要按任务试。

### 练习任务

完成原句与重写句对比，并写一句自己的中文提示词模板（四层各一句）。再把同一段中文翻译成英文，在两个模型上对比效果，记下你是否需要两种语言各维护一套。

### 自检与小结

语言的本质是「传递画面的信噪比」。中文写清主体、空间与光，母语就是优势。下一课暂时离开模型，回看历史：扩散模型是怎么走到今天的。

### 来源

- A 级：国内主流生成平台官方帮助中心与模型卡
- B 级：站内词条「国内模型」「即梦 / 可灵」「中文提示词」「网页平台」

### 延伸讲解

学习「国内模型与中文提示词：母语不是劣势」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「国内模型与中文提示词：母语不是劣势」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「国内模型与中文提示词：母语不是劣势」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「国内模型与中文提示词：母语不是劣势」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「国内模型与中文提示词：母语不是劣势」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

Use your native language well. Prompts do not need English as much as they need concrete detail and clear structure. This lesson also introduces domestic model platforms.

### The idea

Domestic models and platforms often excel at Chinese semantics, local visual culture such as teahouses, tea and traditional clothing without cross-cultural misreading, and convenient access. Each platform still has its own bias: realism, illustration, posters or e-commerce images.

Chinese prompts follow the same four layers in natural Mandarin: subject and detail, scene and time, light and colour, style and lens. Avoid empty words like beautiful or premium; they point to nothing. Chinese can express relationships naturally, such as an old man handing an orange to a girl on the left, but still focus on one main picture. Mixing English terms only helps when the platform recognizes them; parameter flags belong in dedicated fields, not in prose. Read commercial and content terms for domestic platforms too.

### Steps

1. Find an earlier plain Chinese prompt.
2. Complete it layer by layer and remove vague adjectives.
3. Generate the original and rewritten versions on one platform.
4. Add one English term such as shallow depth of field and keep the result in your notes.

### Pitfalls

- Piling up poetic words that dilute the subject.
- Duplicating a word in Chinese and English.
- Assuming every Chinese platform handles Chinese equally well; test by task.

### Practice and self-check

Complete the comparison and write a four-sentence Chinese template. Translate it into English and compare across two models to decide whether you need two language versions. Next we briefly look at how diffusion models reached today.

<!-- auto-expanded-20261217 -->
