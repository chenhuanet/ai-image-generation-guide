---
id: model-runs-coal-steel
kind: compare
title_zh: 同一条提示词，三次模型运行
title_en: One Prompt, Three Model Runs
dek_zh: 用同一段“煤与钢”提示词跑 4.5、5.0 Flash 与 5.5，比较尺度、对比与材质，而不是排名。
dek_en: 'The same coal-and-steel prompt run through 4.5, 5.0 Flash and 5.5: comparing
  scale, contrast and material, not ranking.'
year: 2026
created: '2026-12-02'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/compare-model-runs-coal-steel.jpg
image_alt_zh: 'File:Sole of foot of an infant held between the middle finge'
image_credit_zh: 'Basile Morin · CC BY-SA 4.0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/5/52/Sole_of_foot_of_an_infant_held_between_the_middle_finger_and_the_ring_finger_of_an_adult_hand_for_size_comparison.jpg/1280px-Sole_of_foot_of_an_infant_held_between_the_middle_finger_and_the_ring_finger_of_an_adult_hand_for_size_comparison.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文
### 这不是 benchmark
三次运行使用同一段提示词、同一画幅、同一负向词，但模型版本不同。它们不是公开 benchmark，也不是“哪个模型更好”的判决；样本只有一张图，随机性没有控制。这里比较的是可见差异，以及这些差异对“静物”这一类型意味着什么。

### 尺度
4.5 把煤块放在画面中央偏小，钢板占据大面积，煤像被展示的标本。5.0 Flash 把煤块放大，几乎顶到画面上缘，钢板退为台面，压迫感更强。5.5 的煤块最小，位置偏右，钢板的分层边缘进入画面，静物更像一个空间片段而不是产品。

### 对比与材质
4.5 的对比最强，煤的黑与钢的亮几乎切成两块，阴影硬，适合强调“物”的轮廓，但钢的拉丝被压成均匀灰面。5.0 Flash 保留了更多煤的裂纹与钢的细纹，但右下角的钢板接缝过于抢眼，像产品摄影的台面。5.5 的对比最克制，煤的哑光与钢的反射都在，背景出现可解释的景深，代价是煤块细节最少。

### 可复现性
三次运行都没有回传 seed、采样器与步数，因此不能把差异全部归因于模型版本；同一版本重跑也可能得到不同尺度。可复现的是提示词结构与比较维度，不可复现的是这一次的随机结果。配方页给出完整提示词，读者可以自行重跑，但不应把单次结果当作模型能力的定论。

### 怎么看这三张图
先看煤块占画面的比例，再看钢板接缝是否进入构图，最后看阴影的边缘。三张图都能用，但用途不同：4.5 适合讲轮廓，5.0 Flash 适合讲材质，5.5 适合讲空间。没有“最佳”，只有“这张图把什么放在了前面”。


<figure><img src="/assets/img/coal-steel-4-5.jpg" alt="4.5 运行的煤与钢" loading="lazy"><figcaption>4.5 · 煤块偏小，钢板占大面积，对比最硬。</figcaption></figure>
<figure><img src="/assets/img/coal-steel-5-0-flash.jpg" alt="5.0 Flash 运行的煤与钢" loading="lazy"><figcaption>5.0 Flash · 煤块放大，材质更丰富，右下接缝抢眼。</figcaption></figure>
<figure><img src="/assets/img/coal-steel-5-5.jpg" alt="5.5 运行的煤与钢" loading="lazy"><figcaption>5.5 · 煤块最小，空间最深，细节最克制。</figcaption></figure>

## English
### This is not a benchmark
The three runs use the same prompt, frame and negative prompt, but different model versions. They are not a public benchmark or a verdict on “which model is better”; there is one image per model and randomness is uncontrolled. What is compared is visible difference and what it means for the genre of still life.

### Scale
4.5 places a relatively small coal at centre, lets the steel plate occupy the field, and makes the coal a specimen on display. 5.0 Flash enlarges the coal until it nearly touches the top edge, pushes the plate back into a tabletop, and increases pressure. 5.5 keeps the coal smallest, shifts it right, and lets the layered edge of the plate enter the frame; the still life becomes a spatial fragment rather than a product.

### Contrast and material
4.5 has the hardest contrast: coal black and steel highlight divide the image into two blocks, shadows are hard, and the object's outline is emphasised, but the brushed grain flattens into even grey. 5.0 Flash keeps more coal cracks and steel grain, but the plate seam at lower right becomes too prominent, like a product-photography table. 5.5 is the most restrained: matte coal and steel reflection both remain, the background gains explicable depth, and the cost is the least coal detail.

### Reproducibility
None of the runs returned seed, sampler or step count, so the differences cannot be attributed wholly to model version; rerunning the same version may also change scale. What is reproducible is the prompt structure and the comparison dimensions; what is not is this particular random draw. The recipe page gives the full prompt so readers can rerun it, but a single result should not be treated as a verdict on model capability.

### How to look at the three
Begin with the proportion of coal to frame, then whether the plate seam enters the composition, then the edge of the shadow. All three are usable, for different purposes: 4.5 for outline, 5.0 Flash for material, 5.5 for space. There is no “best,” only “what this image puts first.”
