---
id: clip-skip
kind: concept
title_zh: CLIP Skip（截断控制）
title_en: CLIP Skip
dek_zh: 忽略提示词前 N 个 token 再编码；SD1.5 的「风格词前置」技巧，SDXL 起已不需要。
dek_en: Ignore the first N tokens before encoding; an SD1.5 "style-word-first" trick, unnecessary from SDXL on.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-clip-skip.jpg
image_alt_zh: 'File:Poly-clip System iffa2019.jpg'
image_credit_zh: 'Doris-at-Poly-clip-System · CC BY-SA 3.0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/4/4f/Poly-clip_System_iffa2019.jpg/1280px-Poly-clip_System_iffa2019.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
CLIP Skip 是 SD1.5 时代的一个技巧：CLIP 文本编码器对提示词「前几个 token」的编码质量与后面不同（训练数据里前缀 token 常是风格描述），所以有人把前 1–2 个 token 跳过（clip skip 1/2），让风格词从中间开始生效。SDXL 起文本编码器更强，此技巧不再必要。

### 机制
CLIP 编码器有 77 token 上限，且前部 token 的注意力分布与后部不同（社区经验：前 1–2 个 token 编码质量差）。clip skip 就是「跳过前 N 个 token 再编码」：clip skip 1 跳过第 1 个，clip skip 2 跳过前 2 个。配合「风格词放最前」的写法，让风格描述从第 3 个 token 开始，避开劣质前缀。

### 关键参数
- clip skip 值：1 或 2（SD1.5 常用 1–2）；
- 与提示词写法配合：风格词前置 + clip skip 的组合技巧；
- 现代模型：SDXL/SD3/Flux 的编码器（T5 等）无前缀问题，无需 clip skip。

### 失效条件与误区
「clip skip  universally 有效」是误区：它只对 SD1.5 系有效，SDXL 起无意义。把 clip skip 当「必设参数」是误区——现代模型设了也无效。它与「token 上限」是两回事：上限是 77 截断，clip skip 是前缀跳过。

### 跨平台别名
CLIP skip、clip skip 1/2、skip 前缀；A1111 有 clip skip 设置；ComfyUI 通过 CLIP Set Last Layer 节点实现。

### 来源
- 社区经验总结（SD1.5 时代），无官方论文；原理见 CLIP 编码器结构（Radford et al. arXiv:2103.00020）。

## English

### Definition
CLIP Skip is an SD1.5-era trick: the CLIP text encoder encodes the first few tokens differently from later ones (prefix tokens in training data are often style descriptions), so some skip the first 1–2 tokens (clip skip 1/2), letting style words take effect from the middle. From SDXL on, stronger encoders make this unnecessary.

### Mechanism
CLIP has a 77-token limit, and early tokens' attention distribution differs from later ones (community experience: the first 1–2 tokens encode poorly). Clip skip means "skip the first N tokens before encoding": clip skip 1 skips the first, clip skip 2 skips the first two. Combined with "style words first", style descriptions start from token 3, avoiding poor prefixes.

### Key parameters
- Clip skip value: 1 or 2 (SD1.5 commonly 1–2);
- Combined with prompt writing: style-words-first + clip skip;
- Modern models: SDXL/SD3/Flux encoders (T5 etc.) have no prefix issue; no clip skip needed.

### Failure modes and misconceptions
"Clip skip always works" is wrong: it only works for SD1.5-family models, meaningless from SDXL. Treating it as "must set" is wrong: modern models ignore it. It differs from the token limit: the limit is 77-token truncation, clip skip is prefix skipping.

### Cross-platform aliases
CLIP skip, clip skip 1/2, skip prefix; A1111 has a clip skip setting; ComfyUI implements it via the CLIP Set Last Layer node.

### Sources
- Community experience (SD1.5 era), no official paper; principle from CLIP encoder structure (Radford et al. arXiv:2103.00020).