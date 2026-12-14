---
id: dalle-gpt-image
kind: concept
title_zh: DALL·E 与 GPT Image
title_en: DALL·E and GPT Image
dek_zh: OpenAI 的生图线：DALL·E 3 → GPT Image 系列；自然语言提示、对话式编辑、文字渲染强。
dek_en: 'OpenAIs image line: DALL·E 3 → GPT Image series; natural-language prompts, conversational editing, strong text rendering.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-dalle-gpt-image.jpg
image_alt_zh: 'File:DALL-E sample.png'
image_credit_zh: 'DALL E artificial intelligence · Public domain'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/a/a3/DALL-E_sample.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
DALL·E 与 GPT Image 是 OpenAI 的文生图产品线：DALL·E 2（2021）、DALL·E 3（2023，ChatGPT 内集成）、GPT Image 系列（2025 起，API 形态）。它们代表「自然语言优先」路线：不需要复杂参数，用日常语言描述即可，支持对话式连续编辑。

### 机制
DALL·E 3 特点：提示词改写（模型自动扩写用户提示）、ChatGPT 内自然语言交互、文字渲染（相对 SD 系强）。GPT Image 系列：API 形态（gpt-image 模型名）、支持多轮编辑、参考图、任意宽高比。底层架构官方未完全公开（外界推测自回归/扩散混合），使用上以 API/ChatGPT 为准。

### 关键参数
- 入口：ChatGPT（对话式）与 API（gpt-image 系列）；
- 提示词：自然语言，无需权重语法；
- 编辑：对话式多轮编辑（「把背景换成…」「加一只猫」）；
- 尺寸/比例：API 支持多种宽高比。

### 失效条件与误区
「DALL·E 3 = GPT Image」是误区：两者是不同代产品，能力与入口不同。自然语言路线的代价：精确控制（局部重绘、结构约束）弱于本地工作流。风格一致性（同角色多图）靠对话记忆，跨对话不稳。

### 跨平台别名
DALL·E、GPT Image、OpenAI image；与 Gemini/Nano Banana、Ideogram 并列的自然语言系。

## English

### Definition
DALL·E and GPT Image are OpenAI's text-to-image product lines: DALL·E 2 (2021), DALL·E 3 (2023, integrated in ChatGPT), GPT Image series (from 2025, API form). They represent the "natural-language-first" route: no complex parameters, describe in everyday language, with conversational continuous editing.

### Mechanism
DALL·E 3 features: prompt rewriting (the model auto-expands user prompts), natural-language interaction inside ChatGPT, text rendering (stronger than SD families). GPT Image series: API form (gpt-image model names), multi-round editing, reference images, arbitrary aspect ratios. Underlying architecture is not fully public (external speculation: autoregressive/diffusion hybrid); use via API/ChatGPT.

### Key parameters
- Entrances: ChatGPT (conversational) and API (gpt-image series);
- Prompt: natural language, no weighting syntax;
- Editing: conversational multi-round editing ("change the background to...", "add a cat");
- Size/ratio: API supports multiple aspect ratios.

### Failure modes and misconceptions
"DALL·E 3 = GPT Image" is wrong — different generations with different capabilities and entrances. The cost of the natural-language route: precise control (inpainting, structural constraints) trails local workflows. Style consistency (same character across images) relies on conversation memory, unstable across conversations.

### Cross-platform aliases
DALL·E, GPT Image, OpenAI image; alongside Gemini/Nano Banana and Ideogram as natural-language families.