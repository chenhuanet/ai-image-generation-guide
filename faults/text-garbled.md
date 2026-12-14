---
id: text-garbled
kind: fault
title_zh: 文字渲染问题
title_en: Text Rendering Problems
dek_zh: 图内文字乱码、拼错、排版乱：模型选择、提示词写法与后期加字的组合解法。
dek_en: 'Garbled, misspelled, misaligned in-image text: model choice, prompt writing and post-added text combined.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-faults-text-garbled.svg
image_alt_zh: '图内文字'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 症状分级
| 级别 | 症状 | 解法 |
|---|---|---|
| 轻 | 个别字母错 | 重跑（同提示词多抽几张） |
| 中 | 整词拼错 | 换文字强模型（Ideogram/Flux/Nano Banana） |
| 重 | 全乱码 | 该模型文字能力弱 → 换模型或后期加字 |
| 排版乱 | 字的位置/大小不对 | 提示词写排版指令 + 后期加字 |

### 提示词写法（文字系模型）
- 要渲染的文字用引号：`a cafe sign that reads "OPEN"`；
- 文字内容越短越准（单词 > 短语 > 句子）；
- 排版指令具体化：`bold white letters, centered, on a wooden sign`；
- 中文文字：选中文文字渲染强的模型（Nano Banana、即梦）。

### 后期加字（最稳路线）
需要精确文字（品牌名、长标语、多语言）时，正确做法是「生成无字底图 + 设计软件加字」：模型画底图（留位置），文字用 Figma/PS 加——文字 100% 准确、可编辑、可复用。这是商用设计的标准做法。

### 误区
- 「新一代模型文字完美」：错，长句/多行/特殊字体仍错；
- 「文字错就换提示词硬磕」：错，文字弱模型磕不动，换模型或后期加字；
- 「AI 文字 = 设计文字」：错，AI 只画字符，排版设计仍靠人。

## English

### Symptom levels
| Level | Symptom | Fix |
|---|---|---|
| Light | Individual letters wrong | Rerun (draw several with the same prompt) |
| Medium | Whole words misspelled | Switch to text-strong models (Ideogram/Flux/Nano Banana) |
| Severe | All garbled | Model weak at text → switch model or add text in post |
| Layout messy | Text position/size wrong | Prompt layout instructions + post-added text |

### Prompt writing (text-family models)
- Quote text to render: `a cafe sign that reads "OPEN"`;
- Shorter text is more accurate (word > phrase > sentence);
- Make layout instructions specific: `bold white letters, centered, on a wooden sign`;
- Chinese text: choose models strong at Chinese text rendering (Nano Banana, Jimeng).

### Post-added text (most reliable route)
When precise text is needed (brand names, long slogans, multilingual), the right path is "generate a text-free base + add text in design software": the model draws the base (leaving space), text added in Figma/PS — 100% accurate, editable, reusable. This is the standard practice for commercial design.

### Misconceptions
- "New-generation text is perfect": wrong — long sentences/multi-line/special fonts still err;
- "Force it with prompts when text is wrong": wrong — weak-text models cannot be forced; switch model or add text in post;
- "AI text = designed text": wrong — AI draws characters; layout design still needs humans.