---
id: s4-05-img2img-denoise
kind: lesson
stage: 4
order: 5
title_zh: 图生图与重绘幅度：保留与改变之间的刻度
title_en: 'Img2img and Denoise Strength: The Dial Between Keeping and Changing'
dek_zh: 图生图以一张图作为起点，重绘幅度决定保留多少、改变多少；它是改造已定稿画面最有效的入口。
dek_en: 'Img2img starts from an existing image. Denoise strength decides how much is kept and how much changes, making it the most useful entry for revising a settled composition.'
objectives_zh:
  - 区分「参考图」与「图生图起点」两种用法
  - 根据目标选择重绘幅度区间（轻改、中改、重画）
  - 在图生图里用提示词描述最终想要的结果，而不是原图的样子
objectives_en:
  - 'Distinguish a reference image from an img2img starting point'
  - 'Choose a denoise range by goal: light edit, medium change, repaint'
  - 'Describe the desired final result in the prompt, not the original image'
practice_zh:
  - 找一张自己生成的好构图，分别用 0.3、0.5、0.75 的重绘幅度，配同一段改季节或改材质的提示词各出 1 张，填写「保留了什么 / 改变了什么」。
practice_en:
  - 'Take one good composition you generated and run denoise at 0.3, 0.5 and 0.75 with one prompt changing season or material; record what was kept and what changed.'
checklist_zh:
  - 我能说出重绘幅度 0.2–0.4、0.4–0.6、0.7 以上各自适合做什么
  - 我知道重绘幅度越高越接近文生图，原图结构越留不住
  - 我会在提示词里写「目标状态」，而不是重新描述原图
  - 我能解释为什么图生图不是「修图软件」，而是一次重新去噪
checklist_en:
  - 'I can state what denoise 0.2–0.4, 0.4–0.6 and above 0.7 are each good for'
  - 'I know higher denoise approaches text-to-image and loses original structure'
  - 'I describe the target state in the prompt instead of re-describing the original'
  - 'I can explain that img2img is another denoising run, not a retouching tool'
entries: [img2img, denoise-strength, seed]
prereq: [s4-04-size-resolution]
image: /assets/diagrams/ai-course-img2img.svg
image_alt_zh: 图生图三个重绘幅度区间：轻改、中改、重画示意图
image_alt_en: 'Diagram of three img2img denoise ranges: light edit, medium change and repaint'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

学会把一张已有图当作起点，用重绘幅度控制「像原图多少」，从而做改材质、改季节、换风格、换光线等改造。

### 先修与准备

- 手里有一张构图满意、但光线或材质想改的图。
- 清楚图生图入口与「风格参考/IP-Adapter」的区别：后者是把图当提示，前者是把图当起点。

### 核心讲解

图生图（img2img）不是把原图放进滤镜，而是先把原图加噪到某个程度，再用提示词重新去噪。**重绘幅度（Denoise）** 决定加噪多少，也决定原图保留多少：

- **0.2–0.4 轻改**：保留轮廓与构图，只改材质、局部光影、干净度，适合精修。
- **0.4–0.6 中改**：保留大结构，允许换季节、换色调、换风格，是最常用的区间。
- **0.7–1.0 重画**：只借一点色彩或布局，主体可能被替换，基本等于重新创作。

写提示词时要写**最终想要什么**。原图是「夏天的绿树」，你想改成秋天，就写「金黄的银杏叶、清冷秋光、地面落叶」，不要把原图里的「绿树」接着写进去，否则模型会两头为难。种子在图生图里影响变小，但固定它仍能减少随机波动。

### 上手步骤

1. 选一张构图好的图，读它的尺寸，图生图时保持相同比例。
2. 写改后的提示词：主体不变的部分照写，要变的部分用新词替换。
3. 从 0.4 开始试，生成后看「主体还在不在」「大结构偏没偏」。
4. 不够变就升到 0.5–0.55；变得太多就降回 0.3。
5. 记录最终使用的幅度，并保存这一版成图。

### 示例

> 原图：石阶尽头的小屋，夏天，午后强光。
> 提示词：石阶尽头的小屋，深秋，薄雾与暖橙色落叶，柔和的下午侧光，安静。
> 幅度 0.3：只是颜色变暖，屋子与石阶位置完全保留，像加了暖色滤镜。
> 幅度 0.5：季节感和光线都改到位，屋子仍在小屋原来的位置。
> 幅度 0.8：构图被重排，小屋变成别的建筑，只能算重新创作。

### 常见错误与判断

- **提示词还在描述旧图**：写秋天就不要再写夏天元素，避免新旧冲突。
- **幅度一步拉太高**：从 0.3 直接跳到 0.9，会丢掉好不容易定下的构图。
- **拿图生图当修手工具**：修手、修脸应该用局部重绘，图生图会连整张图一起重画。

### 练习任务

完成 0.3 / 0.5 / 0.75 三档对照，在日志里写明每档保留与改变的内容。再试一次「提示词不写原图旧元素」与「写了旧元素」的对照，观察哪个更听话。

### 自检与小结

图生图是「带原图记忆的重新生成」，幅度是记忆强弱。能用幅度定住构图，再用提示词换季节、换材质，你就掌握了改造已定稿画面的主力工具。下一课看更精确的局部修改：局部重绘与扩图。

### 来源

- A 级：开源生成工具官方文档中关于 img2img 与 denoising strength 的说明
- B 级：站内词条「图生图」「重绘幅度」「种子」

### 延伸讲解

学习「图生图与重绘幅度：保留与改变之间的刻度」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「图生图与重绘幅度：保留与改变之间的刻度」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「图生图与重绘幅度：保留与改变之间的刻度」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「图生图与重绘幅度：保留与改变之间的刻度」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「图生图与重绘幅度：保留与改变之间的刻度」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「图生图与重绘幅度：保留与改变之间的刻度」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「图生图与重绘幅度：保留与改变之间的刻度」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

Use an existing image as a starting point and control how much is kept with denoise strength, to change materials, seasons, styles or lighting.

### The idea

Img2img adds noise to the source image up to a chosen level, then denoises it again under a new prompt. Denoise strength controls how much is added: 0.2–0.4 keeps contours and composition for light edits; 0.4–0.6 keeps the big structure while allowing season, colour or style changes; 0.7–1.0 barely keeps the layout and is close to a new creation.

Describe the target, not the original. If a summer tree should become autumn, write golden ginkgo leaves and cold autumn light, not green trees. Keep the same aspect ratio, start near 0.4, and raise or lower in small steps.

### Steps

1. Choose a well-composed image and keep its aspect ratio.
2. Write the target prompt, replacing the elements that should change.
3. Start at 0.4 and check whether the subject and structure remain.
4. Raise to about 0.5–0.55 if too little changes, lower to about 0.3 if too much.
5. Log the final strength and save the result.

### Pitfalls

- Keeping old elements in the new prompt and confusing the model.
- Jumping straight to high denoise and losing the composition.
- Using img2img to fix a hand; use inpainting instead.

### Practice and self-check

Run 0.3, 0.5 and 0.75 on one image and log what each keeps and changes. If you can pick a strength by goal and write only the target state, you are ready for inpainting and outpainting.

<!-- auto-expanded-20261217 -->
