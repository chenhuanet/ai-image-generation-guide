---
id: ai-labeling
kind: concept
title_zh: AI 内容标识
title_en: AI Content Labeling
dek_zh: 给生成内容打「AI 生成」标记的义务：显式标识（可见水印/文字）+ 隐式标识（元数据）。
dek_en: 'The duty to mark generated content as "AI-generated": explicit labels (visible watermark/text) plus implicit labels (metadata).'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-basics-ai-labeling.svg
image_alt_zh: 'AI 自动打标流程'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 定义
AI 内容标识（AI labeling）指按法规与平台要求，给 AI 生成内容打上「这是 AI 生成」的标记。中国《人工智能生成合成内容标识办法》（2025-09-01 施行）要求：显式标识（用户可见的文字/水印/语音提示）与隐式标识（文件元数据里的生成合成标记）。

### 机制
显式标识：在内容上直接可见（图上加「AI 生成」角标、文字说明、平台发布时的 AI 声明）。隐式标识：在文件元数据（EXIF/扩展字段）写入「生成合成」标记，供平台与监管检测。平台侧（微信、抖音、小红书等）有各自的 AI 内容发布标注入口。

### 关键参数
- 显式标识位置：图内角标、图注、发布声明；
- 隐式标识字段：元数据中的生成标记（各平台/法规细则不同）；
- 场景义务：新闻、出版、电商、社交平台的义务强度不同。

### 失效条件与误区
「打了水印就合规」是误区：显式 + 隐式都要（法规要求）。把「AI 标识」当「版权标识」是误区：两者法律性质不同。标识不改变「内容是否侵权」的判断：标识只解决「是否告知」，不解决「是否授权」。

### 跨平台别名
AI labeling、AI 标识、生成合成标识、AI 水印；详见「合规与法务」板块。

## English

### Definition
AI content labeling means marking AI-generated content as "AI-generated" per regulations and platform requirements. China's Measures for Labeling AI-Generated Synthetic Content (effective 2025-09-01) require explicit labels (visible text/watermark/voice prompts) and implicit labels (metadata generation marks).

### Mechanism
Explicit labels: directly visible on content (corner mark "AI-generated" on images, captions, AI declaration at platform publication). Implicit labels: write "generation/synthesis" marks into file metadata (EXIF/extended fields) for platform and regulator detection. Platforms (WeChat, Douyin, Xiaohongshu, etc.) have their own AI-content publication tagging entries.

### Key parameters
- Explicit label placement: in-image corner mark, caption, publication declaration;
- Implicit label fields: generation marks in metadata (platform/regulation specifics differ);
- Scenario duties: obligation strength differs for news, publishing, e-commerce, social platforms.

### Failure modes and misconceptions
"A watermark means compliance" is wrong — explicit plus implicit are both required (regulation). Treating "AI labeling" as "copyright marking" is wrong — different legal natures. Labeling does not change "whether content infringes": labeling only solves "disclosure", not "authorisation".

### Cross-platform aliases
AI labeling, generation marks, AI watermark; see the Compliance section.