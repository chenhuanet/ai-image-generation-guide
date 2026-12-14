---
id: prompt-grammar
kind: concept
title_zh: 提示词语法族
title_en: Prompt Grammar Families
dek_zh: 不同模型的提示词「语法」不同：SD 权重式、MJ 旗标式、自然语言式；混用会失效。
dek_en: 'Different models have different prompt "grammars": SD weighting, MJ flags, natural language; mixing them fails.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-basics-prompt-grammar.svg
image_alt_zh: '提示词语法'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 定义
提示词语法族（prompt grammar families）指不同模型/平台解析提示词的方式差异：同一意图（「加强这个词」「排除那个」）在各平台的写法完全不同。理解语法族是跨平台写作的基础。

### 机制
三大语法族：① 权重式（SD 系）——`(word:1.3)`、`((word))`、`[word]`、负面提示词槽位；② 旗标式（Midjourney）——`--ar`、`--sref`、`--stylize`、`::` 权重、`--no`；③ 自然语言式（GPT Image、Gemini/Nano Banana、Flux 部分场景）——无特殊语法，靠语序、描述强度、引号标注文字。跨平台写作时先判断目标模型属哪一族，再套对应语法。

### 关键参数
- 语法族判断：看模型文档/社区惯例；
- 权重语法：仅权重式族支持；
- 旗标语法：仅旗标式族支持；
- 引号文字：自然语言式族用引号标注要渲染的文字。

### 失效条件与误区
「语法通用」是误区：SD 的 `(word:1.3)` 在 MJ 无效，MJ 的 `--ar` 在 SD 无效。把「提示词」当「咒语集合」是误区：语法是「解析规则」，不是「有效词库」。

### 跨平台别名
Prompt grammar、语法族、prompt syntax；见「提示词」板块与「跨平台对照」板块。

## English

### Definition
Prompt grammar families refer to how different models/platforms parse prompts: the same intent ("strengthen this word", "exclude that") is written completely differently per platform. Understanding grammar families is the basis for cross-platform writing.

### Mechanism
Three grammar families: ① weighting (SD families) — `(word:1.3)`, `((word))`, `[word]`, negative-prompt slot; ② flags (Midjourney) — `--ar`, `--sref`, `--stylize`, `::` weights, `--no`; ③ natural language (GPT Image, Gemini/Nano Banana, Flux in some scenarios) — no special syntax; rely on word order, description strength, quotes for text. When writing cross-platform, first determine which family the target model belongs to, then apply its syntax.

### Key parameters
- Grammar-family determination: check model docs/community conventions;
- Weighting syntax: supported only by weighting families;
- Flag syntax: supported only by flag families;
- Quoted text: natural-language families use quotes for text to render.

### Failure modes and misconceptions
"Grammar is universal" is wrong: SD's `(word:1.3)` does nothing in MJ, MJ's `--ar` does nothing in SD. Treating "prompts" as "spell collections" is wrong — grammar is "parsing rules", not "valid word banks".

### Cross-platform aliases
Prompt grammar, prompt syntax; see the Prompt section and the Cross-platform section.