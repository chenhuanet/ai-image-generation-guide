---
id: reading-ai-images
kind: method
title_zh: 怎样读一张 AI 图
title_en: How to Read an AI Image
dek_zh: 从边缘、接触、反射、重复与文字五个位置入手，比“像不像照片”更可靠。
dek_en: 'Check edges, contact, reflection, repetition and text: more reliable than
  asking whether it looks like a photograph.'
date: '2026-12-02'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文
### 先看边缘，不看中心
中心通常是模型最用力经营的地方，边缘才是它放弃的地方。看物体与背景的交界：有没有一条过硬的抠图边？发丝、纸边、布边是否突然变成色块？边缘是判断“生成”还是“拍摄”的第一现场。

### 再看接触
两个物体放在一起，必须有接触阴影、压痕或遮挡关系。AI 图常见的破绽是“贴”而不是“放”：铁块压在纸上却没有压痕，叶子落在石上没有接触影，布盖住石头却像悬空。

### 反射是第二现场
镜面、玻璃、水面会暴露空间是否自洽。反射里的窗、光源、拍摄者位置，必须与画外空间对得上。很多图在反射里出现一个不存在的亮窗，或者反射角度与物体朝向矛盾。

### 重复与文字
模型擅长复制纹理，不擅长理解结构。看布褶、裂缝、锈斑、叶脉有没有同一段被复制两次；看画面里有没有“像文字但不是文字”的符号。出现伪文字，基本可以判定为生成图。

### 最后才看“像不像”
“像照片”不是证据。真实照片也有过曝、偏色、低分辨率；AI 图也可以在整体上非常可信。判断顺序应该是：边缘 → 接触 → 反射 → 重复 → 文字 → 元数据。前五步都过了，再看它声称自己是什么。

## English
### Edges before centres
The centre is where the model works hardest; the edge is where it gives up. Look at object-background boundaries: is there a hard cut-out line? Do hairs, paper edges or cloth hems suddenly become colour blocks? Edges are the first crime scene for “generated or photographed.”

### Then contact
Two objects placed together need contact shadow, compression or occlusion. A common AI failure is “pasted” rather than “placed”: iron on paper with no indentation, a leaf on stone with no contact shadow, cloth over a stone that seems to float.

### Reflection is the second scene
Mirrors, glass and water expose whether the space is coherent. The window, light source or photographer in a reflection must match the off-frame space. Many images show a bright window that does not exist, or a reflection angle that contradicts the object's orientation.

### Repetition and text
Models copy texture well and understand structure poorly. Check folds, cracks, rust and veins for a passage duplicated twice; check for “text-like” marks that are not text. Pseudo-text is close to proof of generation.

### Only then ask “does it look real?”
Looking like a photograph is not evidence. Real photographs can be overexposed, colour-shifted or low-resolution; AI images can be globally convincing. The order should be: edge → contact → reflection → repetition → text → metadata. Only after the first five should you ask what the image claims to be.
