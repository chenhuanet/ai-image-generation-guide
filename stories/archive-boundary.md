---
id: archive-boundary
kind: story
title_zh: 为什么把生成图单独放
title_en: Why the Generated Images Stay Apart
dek_zh: 不是歧视生成图，而是不让它污染历史记录的可追溯性。
dek_en: Not a judgement on generated images, but a way to keep historical records
  traceable.
year: 2026
created: '2026-12-02'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文
### 问题不在“真不真”
一张 AI 图可以非常像照片，也可以在细节上露出破绽；但“像不像”不是归档的分类标准。归档要回答的是：这张图从哪里来、经过谁的手、能不能被引用、引用时应该附带什么。生成图与历史照片在这四个问题上的答案不同，所以必须分开。

### 分开的代价
单独建库会增加维护成本：每张图要有模型、版本、提示词、负向词、日期、许可、可复现等级；每篇文章要说明它不是在冒充历史研究。但如果不分开，读者就无法判断一张图能不能作为“某年某地”的证据，而这种误判一旦进入写作与教学，很难撤回。

### 不是把生成图降级
AI 影像库不是“次等档案”。它有自己的一等对象：提示词结构、模型差异、失败模式、声明义务。把这些对象研究清楚，和整理一张历史照片的 provenance 一样需要耐心。区别只在于，生成图的 provenance 从接口和参数开始，而不是从摄影师与底片开始。

### 一条可执行的边界
生成图不进入摄影史、绘画史、图片库的历史序列；不挂在历史人物的名下；不用来补拍未发生的事件；不模仿在世艺术家的可识别风格并署其名。边界写进构建脚本与页面模板，而不是只写在编辑手册里，这样下一次构建也不会忘。

## English
### The question is not “real or fake”
An AI image can look very much like a photograph and can also betray itself in details; “does it look real” is not an archival category. Archiving asks: where did this come from, whose hands did it pass through, can it be cited, and what must accompany the citation? Generated images and historical photographs answer those four questions differently, so they must be kept apart.

### The cost of separation
A separate archive costs more to maintain: every image needs model, version, prompt, negative prompt, date, licence and reproducibility level; every essay must state that it is not impersonating historical research. But without separation, readers cannot tell whether an image can serve as evidence of a time and place, and that misreading is hard to undo once it enters writing and teaching.

### Not a demotion
The AI image archive is not a “second-class archive.” It has its own first-class objects: prompt structure, model differences, failure modes, disclosure duties. Studying these with care is as demanding as documenting a historical photograph's provenance. The difference is that a generated image's provenance begins with an interface and parameters, not a photographer and a negative.

### An executable boundary
Generated images do not enter the photography, painting or image-library historical sequences; they are not attributed to historical people; they are not used to reconstruct events that did not happen; they do not imitate a living artist's recognisable style and carry that artist's name. The boundary lives in the build script and page templates, not only in an editorial handbook, so the next build cannot forget it.
