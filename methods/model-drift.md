---
id: model-drift
kind: method
title_zh: 模型会变，配方也会过期
title_en: Models Drift, Recipes Expire
dek_zh: 同一段提示词在不同版本里会给出不同结果；可复现性要分级，而不是喊口号。
dek_en: The same prompt yields different results across versions; reproducibility
  must be graded, not declared.
date: '2026-12-02'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文
### 三种漂移
第一是模型版本漂移：服务端升级后，同一提示词的默认审美会变。第二是接口漂移：默认采样器、步数、分辨率上限会变。第三是数据漂移：负向词的含义可能被重新训练。三者都不以用户的意志为转移。

### 可复现性的四个等级
**逐像素可复现**：seed、采样器、步数、模型权重、分辨率全部记录，且服务端未变。**结构可复现**：提示词与约束足够清楚，换一次生成仍能得到同一类构图。**风格可复现**：只能保证大致气质，细节每次不同。**不可复现**：连提示词都没有留下。

### 本站的分级
第一批“尘与光”属于**部分可复现**：提示词、负向词、尺寸与模型族可查，但接口没有回传 seed、采样器与步数，因此不承诺逐像素一致。这是诚实的限制，不是配方失败。

### 怎样让配方更耐用
把“结果词”换成“条件词”：不写“电影感”，写“侧逆光、浅景深、低饱和”；不写“高级灰”，写“暖灰背景、深褐阴影”。条件词跨版本更稳定，也更容易在失败时定位。

## English
### Three kinds of drift
First, model-version drift: after a server upgrade, the default aesthetic of the same prompt changes. Second, interface drift: default sampler, steps and resolution caps change. Third, data drift: negative terms may be re-trained. None of these obey the user.

### Four levels of reproducibility
**Pixel-identical**: seed, sampler, steps, weights and resolution all recorded, and the server unchanged. **Structurally reproducible**: prompt and constraints clear enough to yield the same kind of composition on a rerun. **Stylistically reproducible**: only the general mood holds; details differ. **Not reproducible**: not even the prompt survives.

### This site's level
The first Dust and Light batch is **partially reproducible**: prompt, negative prompt, size and model family are recorded, but the interface did not return seed, sampler or steps, so pixel-identical output is not promised. That is an honest limit, not a failed recipe.

### Making recipes last
Replace outcome words with condition words: not “cinematic” but “backlit, shallow depth of field, low saturation”; not “high-end grey” but “warm grey ground, deep brown shadow.” Condition words survive versions better and are easier to debug.
