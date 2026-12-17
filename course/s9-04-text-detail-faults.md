---
id: s9-04-text-detail-faults
kind: lesson
stage: 9
order: 4
title_zh: 文字与细节故障：乱码、错字与小物件融化
title_en: 'Text and Detail Faults: Garbled Writing, Wrong Characters and Melting Objects'
dek_zh: 文字乱码先分清是模型能力问题还是提示方式问题：缩短字数、加引号、单一文字元素、换擅长文字的模型，正式物料用后期排版兜底。
dek_en: 'Separate model capability from prompting when text garbles: shorten, quote, use a single text element, switch to text-strong models, and finish official materials with typography in layout tools.'
objectives_zh:
  - 判断文字乱码的常见原因并选择修复顺序
  - 用引号、字数限制、字体颜色位置描述与单一文字元素提升正确率
  - 处理小物件融化、边缘毛糙与重复图案等细节故障
objectives_en:
  - 'Diagnose text garbling and choose a repair order'
  - 'Improve accuracy with quotes, short strings, font, colour, position and a single text element'
  - 'Handle melting small objects, rough edges and repeated patterns'
practice_zh:
  - 生成一张带 2 字中文标题的图（如「夜茶」），分别用不加引号与加引号、要求单一文字各试一次，记录正确率；若仍错，写一条后期排版替代方案。
practice_en:
  - 'Generate an image with a two-character title, testing with and without quotes and with a single text element, record accuracy, and write a layout-tool fallback if it still fails.'
checklist_zh:
  - 我知道文字越长越容易错，正式物料优先只生成 2–4 字或后期排版
  - 我用引号标出要生成的文字，并写清位置、颜色与字体倾向
  - 一张图只放一处主要文字，避免多处小字同时生成
  - 我能识别小物件融化与边缘毛糙，并知道放大、局部重绘或后期修补的先后
checklist_en:
  - 'I know longer text fails more and official work uses two to four characters or layout tools'
  - 'I quote the target text and state position, colour and font tendency'
  - 'One main text element per image, avoiding several small texts at once'
  - 'I recognize melting objects and rough edges and know whether to upscale, inpaint or fix in post'
entries: [text-garbled, text-rendering, inpainting, upscaling]
prereq: [s9-03-texture-style-faults]
image: /assets/diagrams/ai-faults-text-garbled.svg
image_alt_zh: 文字乱码故障与修复要点示意图
image_alt_en: 'Diagram of garbled text faults and repair points'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

文字和细节是「差一点就能用」的图最常见的拦路虎：标题变成火星文、远处招牌糊成色块、杯子把手融进桌面、栏杆扭曲成面条。学会用正确顺序处理，知道什么时候该停手交给后期。

### 先修与准备

- 回顾第 3 阶段文字渲染方法。
- 准备一条需要 2–4 字标题的提示词，并确认两个模型（一个文字强、一个普通）可用。

### 核心讲解

**文字乱码的排查顺序**：① **能力问题**——老一代或小模型本身不擅长文字，换擅长文字的模型（新一代或专门文字模型）比反复改词有效；② **字数与数量**——字数越多、文字元素越多，错率越高；先试 2–4 字、单一招牌或标题；③ **提示方式**——用引号标出目标文字，写清位置（左上、中央下方）、颜色、字体倾向（白色无衬线大字、手写毛笔），避免与场景描述混在一起；④ **随机性**——同提示词多生成几张挑一张，或固定种子微调；⑤ **兜底**——正式物料（海报、封面、包装）用后期设计软件排版文字是专业且稳定的做法，生成图只留出干净的文字区域。

**细节故障**：小物件（手指、杯柄、眼镜腿、远处招牌）融化、边缘毛糙、纹理重复。处理：先确认不是尺寸/景别问题（远景小脸小字像素不足，改中景）；放大能提升清晰度但会把错误也放大；局部重绘修问题处（幅度 0.45–0.6、蒙版略大并羽化）；最后用后期修图处理轻微边缘或污点。重复图案（地砖、窗格、人群）太规律时，调整提示词加入自然变化（「不均的旧砖」「半开半闭的窗」）或局部修改。

### 上手步骤

1. 写下文字问题（几个字、哪里错），判断是否需要换模型或后期兜底。
2. 用引号写目标文字，限定 2–4 字、位置、颜色与字体倾向，单一文字元素。
3. 同提示词生成 3–4 张，记录正确率；仍不行换文字强的模型再试。
4. 细节故障按「改景别 → 放大检查 → 局部重绘 → 后期」顺序处理。
5. 记录该文字在哪个模型上成功率最高，作为你的「文字任务路由」。

### 示例

> 目标：茶馆海报上方要有「夜茶」两字。
> 普通模型、不加引号、长句里写「牌匾上写着夜茶二字」→ 三次都乱码。
> 改引号、单独一行：「一块深色木牌，上面用白色无衬线大字写着「夜茶」，位于画面上方居中」→ 三张中两张正确。
> 仍不稳定的第三张：不再重抽，改用生成无字木牌 + 后期排版「夜茶」→ 稳定且可换字体。

### 常见错误与判断

- **为了一个字反复抽几十张**：时间成本太高；正式交付用后期排版。
- **多处文字同时生成**：错率成倍上升；一次一处。
- **靠放大修文字**：乱码放大后只是更清晰的乱码；必须重新生成或后期。

### 练习任务

完成文字正确率小对照（引号前后 / 单一元素），记录模型差异；再修一次小物件融化（局部重绘）并写出你的文字交付规则：何时用生成文字、何时用后期。

### 自检与小结

文字先换模型、缩字数、加引号、单元素，正式物料留后期；细节按景别、放大、局部修、后期顺序。下一课专讲最影响真实感的一类修补：重绘接缝。

### 来源

- A 级：主流生成模型文档中关于文字渲染与提示词格式的说明
- B 级：站内词条「文字乱码」「文字渲染」「局部重绘」「放大」

### 延伸讲解

学习「文字与细节故障：乱码、错字与小物件融化」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「文字与细节故障：乱码、错字与小物件融化」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「文字与细节故障：乱码、错字与小物件融化」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「文字与细节故障：乱码、错字与小物件融化」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「文字与细节故障：乱码、错字与小物件融化」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

Text and small details block "almost usable" images: titles turn to gibberish, far signs blur into blocks, cup handles melt into tables, railings twist into noodles. Learn the order and when to hand off to layout.

### The idea

Text diagnosis order. First capability: older or small models are poor at text, so switching to a text-strong or newer model beats rewording. Second length and count: more characters and more text elements raise error rates; test two to four characters in one sign or title. Third prompting: quote the target, state position, colour and font tendency such as white sans-serif large text or brush handwriting, and keep it separate from scene description. Fourth randomness: generate a few and pick, or fix seed and tweak. Fifth fallback: official posters, covers and packaging use layout software for text; leave the generated image a clean text area.

Detail faults: small objects melt, edges roughen, patterns repeat. First check whether it is a size or framing issue; distant small faces and text lack pixels, so go closer. Upscaling increases clarity but also magnifies mistakes. Inpaint the problem at 0.45–0.6 denoise with a slightly larger feathered mask, then fix minor edges in post. For overly regular tiles, window panes or crowds, add natural variation such as uneven old bricks or half-open shutters, or edit locally.

### Steps

1. Describe the text issue and decide between model switch and layout fallback.
2. Quote the target, limit to two to four characters, state position, colour, font tendency and single element.
3. Generate three or four and record accuracy; switch to a text-strong model if needed.
4. Handle details in order: framing, upscale check, inpaint, post.
5. Record which model wins this text task as your text routing rule.

### Pitfalls

- Rerolling dozens of times for one character; use layout tools for deliverables.
- Generating several texts at once; errors multiply.
- Upscaling garbled text; it only becomes sharper gibberish.

### Practice and self-check

Run the quote and single-element comparison, fix one melting object by inpainting and write your delivery rule for generated versus layout text. Next, the most realism-critical repair: seams.

<!-- auto-expanded-20261217 -->
