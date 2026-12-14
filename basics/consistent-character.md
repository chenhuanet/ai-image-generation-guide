---
id: consistent-character
kind: concept
title_zh: 角色一致性
title_en: Character Consistency
dek_zh: 同一角色在多张图里保持同一张脸：训练 LoRA、参考图（cref/IP-Adapter FaceID）、种子锁定三条路。
dek_en: 'Keeping the same character across images: train a LoRA, use references (cref/IP-Adapter FaceID), or lock the seed — three routes.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-consistent-character.jpg
image_alt_zh: 'File:INTEGRITY - CULTURE OF INTEGRITY FOR NATIONS PROSPERIT'
image_credit_zh: 'Shivajatayya Hiremath · CC0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/7/7a/INTEGRITY_-_CULTURE_OF_INTEGRITY_FOR_NATION%27S_PROSPERITY.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
角色一致性（character consistency）是让同一角色（同一张脸、同一特征）在多张生成图中保持一致的技术总称。它是「系列作品」「连续内容」的核心需求，也是生图模型的经典难点（扩散模型每次从噪声采样，天然不稳定）。

### 机制
三条主流路径：① 训练角色 LoRA——把角色特征学进 LoRA，最稳定（需训练）；② 参考图注入——Midjourney --cref（角色参考）、IP-Adapter FaceID、GPT Image 参考图、Gemini 多图参考（无需训练，但受参考图质量与模型能力限制）；③ 种子锁定 + 提示词精确描述——同种子同描述，适合「同场景微调」（见「种子锁定」）。三条路径可组合（LoRA + 参考图）。

### 关键参数
- LoRA 路径：数据集多样性（多角度）、触发词、权重；
- 参考图路径：参考图质量（清晰正脸）、参考强度；
- 种子路径：种子 + 完整参数快照；
- 组合：LoRA 管「特征基底」，参考图管「当次细节」。

### 失效条件与误区
「一张参考图就够」是误区：参考图角度/光照单一时，换角度会崩。角色 LoRA 过拟合：只复现训练角度。跨模型一致性：LoRA 绑定模型版本，换模型要重训。

### 跨平台别名
Character consistency、角色一致性、consistent character；Midjourney 用 --cref（Omni Reference 时代后有变化）。

## English

### Definition
Character consistency is the umbrella technique for keeping the same character (same face, same features) consistent across generated images. It is the core need for "series works" and "continuous content", and a classic difficulty for image models (diffusion samples from noise each time, inherently unstable).

### Mechanism
Three mainstream routes: ① train a character LoRA — learn features into a LoRA, most stable (needs training); ② reference injection — Midjourney --cref (character reference), IP-Adapter FaceID, GPT Image references, Gemini multi-image references (no training, limited by reference quality and model capability); ③ seed lock + precise prompt description — same seed and description, suits "same-scene refinement" (see Seed Lock). Routes can combine (LoRA + references).

### Key parameters
- LoRA route: dataset diversity (multiple angles), trigger word, weight;
- Reference route: reference quality (clear frontal face), reference strength;
- Seed route: seed + full parameter snapshot;
- Combination: LoRA for "feature base", references for "current details".

### Failure modes and misconceptions
"One reference is enough" is wrong: single-angle/lighting references break on angle change. Character-LoRA overfitting: reproduces only training angles. Cross-model consistency: LoRAs bind to model versions; retrain when changing models.

### Cross-platform aliases
Character consistency, consistent character; Midjourney uses --cref (changed in the Omni Reference era).