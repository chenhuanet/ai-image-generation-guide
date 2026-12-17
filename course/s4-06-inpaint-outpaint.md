---
id: s4-06-inpaint-outpaint
kind: lesson
stage: 4
order: 6
title_zh: 局部重绘与扩图：只改该改的地方
title_en: 'Inpainting and Outpainting: Change Only What Needs Changing'
dek_zh: 蒙版决定改哪里，上下文决定像不像；局部重绘修手修脸，扩图向画外延伸，接缝要单独检查。
dek_en: 'The mask decides where to change; context decides how convincing it looks. Inpainting fixes hands and faces, outpainting extends beyond the frame, and seams need their own check.'
objectives_zh:
  - 正确绘制蒙版并理解羽化、上下文与重绘幅度的关系
  - 用局部重绘替换物体、修复手部文字、消除多余元素
  - 用扩图扩展画幅，并用重叠区与提示词控制接缝
objectives_en:
  - 'Draw masks correctly and understand feathering, context and denoise'
  - 'Use inpainting to replace objects and repair hands or text and remove clutter'
  - 'Extend frames with outpainting and control seams through overlap and prompts'
practice_zh:
  - 选一张成图，做两次局部修复（一次修手或多余物，一次替换一个背景元素）；再对它做一次左右扩图，检查接缝并视需要再修一轮。
practice_en:
  - 'Take one finished image, do two inpaint repairs (a hand or clutter, and a background element), then outpaint one side, check the seam and repair once if needed.'
checklist_zh:
  - 我的蒙版只覆盖要改的区域，并在边缘留出少量羽化
  - 我只在提示词里描述蒙版内应该出现的内容
  - 局部重绘幅度通常从 0.45–0.65 起试，不直接拉满
  - 扩图时保留 10–20% 重叠区，并在提示词里描述新加入的内容
checklist_en:
  - 'My mask covers only the target area with slight feathering at the edge'
  - 'I describe only what should appear inside the mask'
  - 'I start inpaint denoise around 0.45–0.65 instead of maxing it out'
  - 'I keep a 10–20% overlap when outpainting and describe the newly added content'
entries: [inpainting, outpainting, inpaint-seam, adetailer]
prereq: [s4-05-img2img-denoise]
image: /assets/diagrams/ai-course-inpaint-outpaint.svg
image_alt_zh: 局部重绘、扩图与接缝检查三个要点示意图
image_alt_en: 'Diagram of three points: inpainting, outpainting and checking seams'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

从「整张重来」升级到「精准手术」：用局部重绘修局部问题，用扩图延展画面，并知道接缝为什么不自然、该怎么救。

### 先修与准备

- 有一张整体满意但局部有瑕疵的成图（例如一只手不对、背景多了一个路人）。
- 在工具里找到局部重绘与扩图（外绘）入口。

### 核心讲解

**局部重绘（Inpainting）** 只对蒙版覆盖的区域重新去噪，其余像素保留。效果取决于三件事：蒙版画得准不准、周围上下文够不够、重绘幅度合不合适。蒙版略大于问题并轻微羽化，让新旧边缘过渡；提示词只写蒙版里「应该是什么」，不用再描述整张图；幅度从 0.45–0.65 起试，太低改不动，太高会和周围脱节。修手、修脸可以配合专门的细节修复模型，但同样要控制幅度。

**扩图（Outpainting）** 是把画布向外延展后，对新增区域重新生成。它最怕接缝：两侧的透视、光源方向、地面纹理接不上。做法是留出 10–20% 的重叠区给模型参考，提示词写清「画外接着是什么」，例如「石板路继续向右延伸、右侧有低矮围墙」，一次只扩一侧或一档，扩完立刻检查接缝，不满意就缩小范围再修。

### 上手步骤

1. 打开要修的图，在局部重绘里放大到 200% 左右，谨慎涂出蒙版。
2. 写短提示词，只描述蒙版内目标；幅度设 0.5，生成并对比。
3. 不行就换角度：调整蒙版大小或幅度 ±0.15，别直接推倒重来。
4. 扩图：设置画布扩展方向与幅度，保留重叠区，提示词写新增内容。
5. 检查接缝：看光影方向、地平线、纹理是否连贯，必要时对缝再局部重绘。

### 示例

> 成图：茶馆门口的老人，右手手指粘连，背景右上有一截路人的衣袖。
> 修复一：用蒙版盖住右手，提示词「自然放松的右手，握着粗陶茶杯」，幅度 0.55，一次通过。
> 修复二：蒙版盖住衣袖并略扩到周围木门，提示词「半开的旧木门」，幅度 0.5，衣袖消失且门纹连续。
> 扩图：向右扩 20%，提示词「茶馆外继续的檐廊和一只竹凳」，重叠区 15%，接缝处阴影方向一致。

### 常见错误与判断

- **蒙版涂太大**：想修一根手指却把整只手都盖住，模型只能重画整只手，风险更大。
- **在局部重绘里写整张图的提示词**：容易把蒙版外的场景信息带进来，造成局部风格漂移。
- **扩图接缝发虚或重复**：先检查重叠区够不够、光源方向描述是否一致，再考虑把新增部分单独局部重绘。

### 练习任务

完成一次局部修复（手、脸或多余元素）和一次扩图，写三行复查记录：接缝是否自然、光影是否一致、是否出现重复纹理。再故意用过大蒙版修一次，对照效果。

### 自检与小结

局部重绘是「把修改范围缩到最小」，扩图是「让画面继续长出去」。掌握蒙版、上下文和幅度三者关系，你就能在不破坏好图的前提下做精确修改。下一课进入结构控制：ControlNet。

### 来源

- A 级：开源生成工具官方文档中关于 inpainting、outpainting 与 mask 的说明
- B 级：站内词条「局部重绘」「扩图」「重绘接缝」「细节修复」

### 延伸讲解

学习「局部重绘与扩图：只改该改的地方」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「局部重绘与扩图：只改该改的地方」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「局部重绘与扩图：只改该改的地方」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「局部重绘与扩图：只改该改的地方」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「局部重绘与扩图：只改该改的地方」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「局部重绘与扩图：只改该改的地方」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Move from regenerating whole images to precise surgery: repair local problems with inpainting, extend frames with outpainting and understand why seams fail.

### The idea

Inpainting re-denoises only the masked area; everything else stays. Results depend on an accurate mask, enough surrounding context and suitable denoise strength. Make the mask slightly larger than the problem with soft edges; describe only what should appear inside the mask; start around 0.45–0.65. Detail-fix models help with hands and faces but still need moderate strength.

Outpainting extends the canvas and generates the new area. Its risk is the seam: perspective, light direction and ground texture must connect. Keep 10–20% overlap as context, describe what continues beyond the frame, extend one side at a time, and inspect the seam immediately.

### Steps

1. Zoom in and paint the mask carefully.
2. Write a short prompt for the masked content only, set denoise to 0.5 and compare.
3. Adjust mask size or strength by about 0.15 before starting over.
4. For outpainting, set direction and extension with overlap, and describe the new content.
5. Check seam light, horizon and texture; repaint the seam if needed.

### Pitfalls

- Making the mask too large and forcing the model to redraw more than necessary.
- Writing a whole-scene prompt during inpainting and causing local style drift.
- A blurry or repeated outpaint seam: check overlap and light description first.

### Practice and self-check

Do one local repair and one outpainting extension, then record seam naturalness, light consistency and repeated texture. If you can keep edits minimal and seams convincing, you are ready for ControlNet.

<!-- auto-expanded-20261217 -->
