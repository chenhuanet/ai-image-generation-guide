---
id: sref
kind: concept
title_zh: 风格参考（sref）
title_en: Style Reference (sref)
dek_zh: 用参考图匹配「风格」而非内容；Midjourney 的 --sref 是代表，各平台机制不同。
dek_en: Match "style" not content from a reference image; Midjourney's --sref is the representative, mechanisms differ per platform.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-basics-sref.svg
image_alt_zh: '风格参考'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 定义
风格参考（style reference，sref）是让生成图「匹配参考图的风格」而不带其内容的机制：给一张参考图，生成图取其色调、笔触、构图气质，但画的是提示词里的内容。Midjourney 的 `--sref <url>` 是产品化代表。

### 机制
风格参考与内容参考（image prompt / --cref / IP-Adapter）不同：内容参考注入「图里有什么」，风格参考注入「图长什么样」。Midjourney 用图像编码提取风格特征（色调、纹理、构图倾向）注入生成；本地生态用 IP-Adapter Plus（风格变体）实现类似效果。`--sw`（style weight）控制参考强度。

### 关键参数
- 参考图：单张或多张（多张时混合风格）；
- 风格权重：Midjourney --sw（0–100 常见）；本地 IP-Adapter weight；
- 与内容参考的组合：可叠加（sref 管风格 + cref/IP-Adapter 管内容）。

### 失效条件与误区
「sref 会带内容」是误区：好 sref 只取风格；但参考图风格太强时可能「渗入」内容元素。多张参考图风格冲突：结果混乱。把 sref 当「精确复制风格」是误区：它是「气质匹配」，不是像素级复刻。

### 跨平台别名
sref、style reference、风格参考、--sref；Midjourney 用 --sref/--sw；本地生态用 IP-Adapter Plus；SD 无原生 sref（需 IP-Adapter）。

### 来源
- 见「IP-Adapter」条目（本地实现）。

## English

### Definition
Style reference (sref) makes a generation "match the reference image's style" without its content: give a reference image, the generation takes its tone, brushwork and compositional feel, but draws the prompt's content. Midjourney's `--sref <url>` is the productised representative.

### Mechanism
Style reference differs from content reference (image prompt / --cref / IP-Adapter): content reference injects "what is in the image", style reference injects "what the image looks like". Midjourney extracts style features (tone, texture, compositional tendency) via image encoding and injects them; the local ecosystem achieves similar effects with IP-Adapter Plus (style variant). `--sw` (style weight) controls reference strength.

### Key parameters
- Reference image: single or multiple (multiple mix styles);
- Style weight: Midjourney --sw (0–100 common); local IP-Adapter weight;
- Combined with content reference: stackable (sref for style + cref/IP-Adapter for content).

### Failure modes and misconceptions
"sref brings content" is wrong: good sref takes only style; but a very strong reference style may "leak" content elements. Multiple references with clashing styles: chaotic results. Treating sref as "exact style copy" is wrong — it is "feel matching", not pixel-level replication.

### Cross-platform aliases
sref, style reference, --sref; Midjourney uses --sref/--sw; local ecosystem uses IP-Adapter Plus; SD has no native sref (needs IP-Adapter).

### Sources
- See the IP-Adapter entry (local implementation).