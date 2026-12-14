---
id: fault-decision-tree
kind: fault
title_zh: 排错决策树
title_en: Troubleshooting Decision Tree
dek_zh: 从「图不对」到「修哪里」：按症状分支的定位流程。
dek_en: 'From "the image is wrong" to "what to fix": a symptom-branch location flow.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/faults-fault-decision-tree.jpg
image_alt_zh: 'File:Decision Tree Depth 2.png'
image_credit_zh: 'CollaborativeGeneticist · CC BY-SA 4.0'
image_source: https://upload.wikimedia.org/wikipedia/commons/a/a8/Decision_Tree_Depth_2.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 第一步：分类症状
先问「哪里不对」，分五类：
1. **结构错**（手崩、脸崩、物体变形、比例怪）→ 见「结构与肢体」；
2. **内容错**（物件缺失/多余、场景不对）→ 见「内容与提示词」；
3. **风格错**（调性跑偏、风格词无效）→ 见「风格与质感」；
4. **质量错**（糊、噪点、过饱和、塑料感）→ 见「画质与参数」；
5. **跑不出图**（报错、黑图、OOM）→ 见「部署故障树」。

### 第二步：定位层级
每类症状按「提示词层 → 参数层 → 模型层」顺序排查：
- 提示词层：改描述（最常见，成本最低）；
- 参数层：改 CFG/步数/强度/分辨率（次常见）；
- 模型层：换模型/加 LoRA/换版本（最后动）。

### 第三步：最小改动验证
每次只改一个变量，同种子重跑对比；确认修复再进入下一个问题。

### 常见分支速查
- 手崩 → 负面词加 hand 类 + ADetailer/FaceDetailer + 换手部强的模型（Flux/MJ）；
- 文字乱码 → 换文字强模型（Ideogram/Flux/Nano Banana）或后期加字；
- 过饱和 → 降 CFG + 负面词加 oversaturated；
- 脸糊 → 提分辨率 + 放大 + ADetailer；
- 提示词被忽略 → 查 token 截断（CLIP 77）+ 前置关键描述。

## English

### Step one: classify the symptom
First ask "what is wrong", into five classes:
1. **Structural** (broken hands, broken faces, deformed objects, odd proportions) → see Structure and Limbs;
2. **Content** (missing/extra objects, wrong scene) → see Content and Prompt;
3. **Style** (tone drifted, style word ineffective) → see Style and Texture;
4. **Quality** (blurry, noisy, oversaturated, plastic look) → see Quality and Parameters;
5. **Cannot generate** (errors, black images, OOM) → see the Deployment Fault Tree.

### Step two: locate the layer
For each symptom class, debug in order "prompt layer → parameter layer → model layer":
- Prompt layer: change descriptions (most common, lowest cost);
- Parameter layer: change CFG/steps/strength/resolution (next most common);
- Model layer: switch model/add LoRA/change version (last resort).

### Step three: minimal-change verification
Change one variable at a time, rerun with the same seed and compare; confirm the fix before the next problem.

### Common branch quick-reference
- Broken hands → add hand-class negatives + ADetailer/FaceDetailer + switch to hand-strong models (Flux/MJ);
- Garbled text → switch to text-strong models (Ideogram/Flux/Nano Banana) or add text in post;
- Oversaturated → lower CFG + add oversaturated to negatives;
- Blurry face → raise resolution + upscale + ADetailer;
- Prompt ignored → check token truncation (CLIP 77) + front-place key descriptions.