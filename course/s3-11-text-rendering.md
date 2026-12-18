---
id: s3-11-text-rendering
kind: lesson
stage: 3
order: 11
title_zh: 画面里的文字：标题、海报与招牌
title_en: 'Text in the Image: Titles, Posters and Signage'
dek_zh: 让 AI 把字写对：字数少、加引号、说清字体与位置；把长文案留给后期排版。
dek_en: 'Getting AI to spell it right: fewer characters, quotation marks, clear font and placement — and leave long copy to
  later layout work.'
objectives_zh:
- 说出让模型「写对字」的四条具体做法：加引号、控制字数、说明字体、指定位置
- 用一条提示词生成含 2–4 个字的标题或招牌，并逐字核对
- 判断哪些文字任务不该交给模型（长文案、小字、密集排版）
objectives_en:
- State four concrete ways to get text right: quote it, limit length, name the font, specify position
- Generate a 2–4 character title or sign from one prompt and check it character by character
- Judge which text jobs should not go to the model (long copy, small print, dense layout)
practice_zh:
- 写一条海报提示词，包含 2–4 个字的标题并指定字体、颜色、位置；出 2 张图，逐字核对文字正确率，记录错在哪里、下一轮怎么改。
practice_en:
- Write a poster prompt with a 2–4 character title, font, colour and position; generate two images, check character accuracy,
  and note what went wrong and how to fix it next round.
checklist_zh:
- 我的提示词里文字被引号括起来，且不超过 4 个字
- 我写明了字体风格、颜色与放在画面的哪个位置
- 我逐字核对了成图，并能说出文字出错时的三种补救办法
checklist_en:
- The text in my prompt is quoted and no longer than four characters
- I stated font style, colour and where it sits in the frame
- I checked the image character by character and can name three fixes when text fails
entries:
- text-rendering
- prompt-grammar
- style-words
prereq:
- s3-10-platform-parameters
image: /assets/diagrams/ai-course-text-rendering.svg
image_alt_zh: 画面文字渲染要点与出错补救示意图
image_alt_en: Diagram of key points for text rendering in images and fixes
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: https://creativecommons.org/licenses/by/4.0/
commercial_ok: true
---



## 中文

### 本课目标
AI 在图上写字进步很快，但仍常出错：多一个字母、少一笔、把汉字写得像又不像。这一课教你把文字任务控制在自己能验证的范围内：**短、引号、说清字体与位置、逐字核对**。

### 先修与准备
先修：3-10「平台参数」。准备：主平台、一条海报类提示词草稿。先确认你的平台对文字的支持：有些模型专门优化了文字渲染（如 Ideogram、GPT Image、Nano Banana 等），有些完全不擅长。选一个你主平台能画出字的题材。

### 核心讲解
**一、四条让文字更准的做法：**

1. **用引号把要写的字括起来。** 写：画面下方居中写着「山间咖啡」，用中文引号或英文双引号包住；而不是「一个写着山间咖啡的招牌」。引号告诉模型「这是要逐字复现的文本」。
2. **字数越少越稳。** 2–4 个字（或 1–2 个英文单词）是较稳的区间。超过 8 个汉字或一个长句，出错率陡增。
3. **说清字体、颜色、位置。** 「粗体无衬线」「手写毛笔字」「复古衬线体」；「白色字」「金色字」；「放在画面上方三分之一居中」「印在招牌上」。
4. **只安排一处文字。** 一张图里同时要标题 + 副标题 + 正文 + logo，容易全部错乱。需要多段文字时，先只生成主标题，其余用后期排版（第 4 阶段或设计工具）。

**二、常用句式：**

`[画面描述]……，[位置]写着「[文字]」，[字体风格]，[颜色]，字形清晰完整，拼写正确`

示例：「一张极简风咖啡店海报，深绿色背景，中央是一杯拿铁，画面上方居中写着「山间咖啡」，白色粗体无衬线字，字形清晰完整。」

**三、平台差异。**
- 专门优化文字的模型（Ideogram、GPT Image、Nano Banana 等）：长一点的文字也能试，但仍需核对。
- 通用绘画模型（部分 SD 系）：通常只能靠文字类 LoRA 或 ControlNet 辅助，纯提示词容易出乱码。
- 中文文字：国产平台对汉字更友好；英文底模写汉字容易缺笔或变形。

**四、核对与补救。** 出图后逐字核对：多字、少字、错字、笔画粘连、镜像。补救顺序：
1. 把文字改短（保留最关键的 2–4 字）；
2. 把文字移到引号里并放到提示词更靠前的位置；
3. 换更适合文字的模型，或生成无字底图后用设计工具/局部重绘加字。

### 上手步骤 / 示例
1. 定一个只含一处 2–4 字标题的海报主题，例如「秋日市集」。
2. 写提示词：主体、环境、风格、镜头（四层）+ 「画面上方居中写着「秋日市集」，暖橙色手写体，字形清晰完整」。
3. 出 2 张图，逐字核对：四个字是否都对？字体风格、颜色、位置是否符合？
4. 若有错：用补救顺序试一次（缩短 → 调整引号/位置 → 换模型或后期）。
5. 记录：平台 / 文字 / 正确率 2 张对几张 / 错误类型 / 下次怎么改。

### 常见错误与判断
- **错误一：文字不加引号。** 模型会把「写着欢迎光临」理解为场景描述，而不是要写的字。判断：要写的字有没有被引号包住？
- **错误二：把长文案交给模型。** 一段二十字的标语、一列表格、菜单价目，出错几乎是常态。判断：这段文字超过 8 个字吗？超过了就考虑后期排版。注意：不要生成带具体价格的菜单或虚假官方标识，这类内容还涉及合规问题。
- **错误三：多个位置同时放字。** 判断：你的提示词里有几处引号？超过一处就先减到一处。

### 练习任务
写一条海报提示词，包含 2–4 个字的标题并指定字体、颜色、位置；出 2 张图，逐字核对正确率，填表：平台 / 目标文字 / 正确字数 / 错误类型 / 补救办法 / 下一轮修改。最后写一句：我的平台写中文短标题的稳定度如何？

### 自检与小结
- 我的提示词里文字被引号括起来，且不超过 4 个字。
- 我写明了字体风格、颜色与放在画面的哪个位置。
- 我逐字核对了成图，并能说出文字出错时的三种补救办法。

上一课：3-10「平台参数」；下一课：3-12「提示词模板与个人词库」。

**依据来源**
- OpenAI Platform · Image generation guide（A 级，官方文档，文字渲染说明）：https://platform.openai.com/docs/guides/image-generation
- Ideogram 官方帮助中心（A 级，官方文档，文字渲染功能说明）：https://docs.ideogram.ai/
- 站内词条「文字渲染」（B 级，方法整理）：/basics/text-rendering.html

### 延伸讲解

学习「画面里的文字：标题、海报与招牌」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「画面里的文字：标题、海报与招牌」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「画面里的文字：标题、海报与招牌」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「画面里的文字：标题、海报与招牌」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

## English

### What you will learn
AI text in images has improved fast but still errs: an extra letter, a missing stroke, a Chinese character that looks almost right. This lesson keeps text jobs inside what you can verify: **short, quoted, font and position stated, character-by-character check**.

### Prerequisites and preparation
Prerequisite: 3-10 "Platform parameters". Prepare your main platform and a poster prompt draft. Check how well your platform handles text: some models optimise text rendering (Ideogram, GPT Image, Nano Banana and similar), others are poor at it. Pick a subject your platform can actually letter.

### Core explanation
**Four ways to make text more accurate:**

1. **Put the exact text in quotation marks.** Write: "centred at the bottom the words "Mountain Coffee" appear" — not "a sign that says mountain coffee". Quotes tell the model this is text to reproduce literally.
2. **Fewer characters are steadier.** Two to four characters (or one or two English words) is the stable zone. Beyond eight Chinese characters or a long sentence, error rates climb steeply.
3. **State font, colour and position.** "Bold sans-serif", "handwritten brush lettering", "retro serif"; "white text", "gold text"; "upper third, centred", "printed on the signboard".
4. **Only one text element per image.** A title + subtitle + body copy + logo on one image tends to scramble everything. For multiple text blocks, generate the main title only and lay out the rest later (Stage 4 or a design tool).

**2. Common pattern:**

`[scene description]..., [position] reads "[text]", [font style], [colour], clear complete letterforms, correct spelling`

Example: "A minimalist coffee shop poster, dark green background, a latte in the centre, at the upper centre the words "Mountain Coffee" appear, white bold sans-serif, clear complete letterforms."

**3. Platform differences.**
- Text-optimised models (Ideogram, GPT Image, Nano Banana and similar): longer strings can be tried, still verify.
- General painting models (some SD family): usually need text LoRAs or ControlNet; plain prompts often yield gibberish.
- Chinese text: domestic platforms handle hanzi better; English-base models often drop or distort strokes.

**4. Check and repair.** Verify character by character: extra, missing, wrong, merged strokes, mirroring. Repair order:
1. Shorten the text (keep the two to four key characters);
2. Move the quoted text earlier in the prompt;
3. Switch to a text-capable model, or generate a text-free base and add lettering with a design tool or inpainting.

### Steps / example
1. Choose a poster theme with one title of two to four characters, e.g. "Autumn Market".
2. Write the prompt: four layers + "at the upper centre the words \"Autumn Market\" appear, warm orange handwritten style, clear complete letterforms".
3. Generate two images and check character by character: all four right? font, colour, position as asked?
4. If wrong, try one repair in order: shorten → adjust quotes/position → switch model or add lettering later.
5. Record: platform / text / accuracy out of two / error type / next fix.

### Common mistakes and how to tell
- **Mistake 1: unquoted text.** "a sign saying welcome" is read as scene description, not lettering. Test: is the exact text inside quotes?
- **Mistake 2: handing long copy to the model.** A twenty-character slogan, a table, a price list — errors are the norm. Test: is the text longer than eight characters? Then plan for later layout. Note: avoid generating menus with specific prices or fake official logos; they also raise compliance issues.
- **Mistake 3: lettering in several places at once.** Test: how many pairs of quotes are in your prompt? More than one — cut to one first.

### Practice
Write a poster prompt with a two-to-four-character title plus font, colour and position; generate two images, check accuracy character by character, and fill a table: platform / target text / correct characters / error type / repair / next edit. Finish with: how reliable is my platform for short Chinese titles?

### Self-check and summary
- The text in my prompt is quoted and no longer than four characters.
- I stated font style, colour and where it sits in the frame.
- I checked the image character by character and can name three fixes when text fails.

Previous: 3-10 "Platform parameters"; Next: 3-12 "Prompt templates and a personal word bank".

**Sources**
- OpenAI Platform · Image generation guide (Grade A, official docs, text rendering): https://platform.openai.com/docs/guides/image-generation
- Ideogram Help Center (Grade A, official docs, text rendering): https://docs.ideogram.ai/
- Site entry "Text rendering" (Grade B, method notes): /en/basics/text-rendering.html

<!-- auto-expanded-20261217 -->
