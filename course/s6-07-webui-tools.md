---
id: s6-07-webui-tools
kind: lesson
stage: 6
order: 7
title_zh: WebUI 面板速览：四块工作区与高效操作
title_en: 'WebUI Panels at a Glance: Four Workspaces and Efficient Habits'
dek_zh: 文生图、图生图、局部重绘、放大细化四块面板的功能与联动方式；把常用参数、种子与提示词管理成自己的工作台。
dek_en: 'The four WebUI workspaces — text-to-image, img2img, inpaint, upscale and refine — and how they connect. Turn frequent settings, seeds and prompts into your own workbench.'
objectives_zh:
  - 在 WebUI 类工具中定位四块常用面板及核心控件
  - 使用提示词收藏、参数复用与「发送到」功能减少重复劳动
  - 建立自己的默认设置：常用尺寸、采样器与负面提示词
objectives_en:
  - 'Locate the four workspaces and core controls in a WebUI-style tool'
  - 'Use prompt favourites, parameter reuse and send-to functions to cut repetition'
  - 'Create your own defaults: common sizes, sampler and negative prompt'
practice_zh:
  - 在你的 WebUI 工具里配置一组默认设置（采样器、步数、尺寸、常用负面提示词），完成一次「文生图 → 发送到图生图 → 发送到局部重绘」的连续操作，记录最快的一条精修路径。
practice_en:
  - 'Configure defaults (sampler, steps, size, common negative prompt), then run one chain from text-to-image to img2img to inpaint and record your fastest refinement path.'
checklist_zh:
  - 我能不看教程找到文生图、图生图、局部重绘与放大入口
  - 我会用「发送到」把上一张图和参数带入下一个面板，而不是手动重填
  - 我保存了常用提示词或风格模板，并设置了合适的默认负面词
  - 我知道生成后可回看内嵌参数或在日志里复现，不在界面里盲调
checklist_en:
  - 'I can find text-to-image, img2img, inpaint and upscale without a tutorial'
  - 'I use send-to to carry image and parameters into the next panel instead of retyping'
  - 'I saved frequent prompts or style templates and set a suitable default negative prompt'
  - 'I can read embedded parameters or logs to reproduce images instead of guessing in the UI'
entries: [web-platforms, a1111, a1111-forge, fooocus-invokeai, sd-next-drawthings]
prereq: [s6-06-deploy-troubleshooting]
image: /assets/diagrams/ai-course-webui-panels.svg
image_alt_zh: WebUI 四块常用工作区示意图：文生图、图生图、局部重绘、放大与细化
image_alt_en: 'Diagram of four WebUI workspaces: text-to-image, img2img, inpaint, upscale and refine'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

工具会用了，接下来是用得快、用得稳。本课以 WebUI 类工具为例，把四块常用工作区和几个省时功能串起来；其他工具（Forge、InvokeAI、Drawing Things 等）理念相通，只是按钮名字不同。

### 先修与准备

- 本地工具可正常出图，已完成一次排错练习。
- 打开工具界面，准备一张想精修的旧图。

### 核心讲解

**四块工作区**：文生图负责从提示词起草图；图生图拿一张图做起点，用重绘幅度改材质、季节或风格；局部重绘涂蒙版修手、修脸或换元素；放大与细化负责提升尺寸和质感。它们不是孤立页面——用好「发送到」按钮，可以把当前图和参数直接送到下一个面板，形成「文生图定构图 → 图生图改造 → 局部重绘修瑕疵 → 放大收尾」的流水线。

**省时习惯**：把常用提示词存进收藏或风格模板；设置自己的默认尺寸、采样器、步数与负面提示词（简单通用的负面词即可，过长反而限制画面）；用缩略图网格与批量快速筛选；生成图像的元数据里通常保存了提示词、种子与模型，拖回工具或看图信息即可复现。

**多工具间的小差别**：Forge 等轻量分支的界面相似但更省显存；InvokeAI 提供画布式与统一工作区；Drawing Things 偏轻量与移动端。不要把某个按钮位置当成通用知识，掌握「输入、参数、输出、后处理」四个位置即可迁移。

### 上手步骤

1. 在设置里固定常用尺寸、采样器与负面提示词。
2. 文生图生成一张满意构图，点「发送到图生图」。
3. 只改目标提示词与重绘幅度，生成一版；不满意点「发送到局部重绘」。
4. 涂蒙版修一处细节，最后发送到放大面板处理一次。
5. 把这套流程写成三行自己的「精修路径」笔记。

### 示例

> 精修路径：文生图（种子 420、CFG 6）出一张茶馆门口构图 → 发送到图生图（幅度 0.5）改成雨夜 → 发现灯笼边缘糊涂，发送到局部重绘（幅度 0.55）重画灯笼 → 发送到放大（1.5 倍）并低幅度细化，检查无误后导出。

### 常见错误与判断

- **换面板时手动重填全部参数**：容易漏掉种子与尺寸，善用发送到与参数复用。
- **负面提示词越堆越长**：堆太多会把正常内容也排除，保持三到五项核心即可。
- **在界面里盲试却不看内嵌参数**：出好图先记下种子、模型与步数，再继续尝试。

### 练习任务

完成一次四面板连续操作，写下你的默认设置与精修路径。再试着用提示词收藏保存两条常用模板，下次直接调用。

### 自检与小结

四块工作区对应「起草、改造、修补、收尾」四种任务，发送到把它们连成流水线。下一课看更灵活的搭积木方式：ComfyUI 基础。

### 来源

- A 级：AUTOMATIC1111、Forge、InvokeAI、DrawThings 官方文档与界面说明
- B 级：站内词条「网页平台」「A1111」「A1111 Forge」「Fooocus / InvokeAI」「SD Next / DrawThings」

### 延伸讲解

学习「WebUI 面板速览：四块工作区与高效操作」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「WebUI 面板速览：四块工作区与高效操作」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「WebUI 面板速览：四块工作区与高效操作」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「WebUI 面板速览：四块工作区与高效操作」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「WebUI 面板速览：四块工作区与高效操作」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「WebUI 面板速览：四块工作区与高效操作」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「WebUI 面板速览：四块工作区与高效操作」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

Once tools run, the next step is speed and stability. Using WebUI-style tools as the example, connect four workspaces and a few time-saving features; Forge, InvokeAI and DrawThings follow the same ideas with different labels.

### The idea

Text-to-image drafts from a prompt; img2img starts from an image and uses denoise to change material, season or style; inpainting masks hands, faces or elements; upscale and refine raise size and texture. They are not isolated pages. Use send-to to carry the image and settings forward and form a pipeline: draft, transform, repair, finish. Save frequent prompts or style templates, set default size, sampler, steps and a short negative prompt, screen with grids and batches, and rely on embedded metadata or logs to reproduce images. Forge branches save memory, InvokeAI offers a canvas-style workspace, DrawThings is lighter and mobile-friendly. Learn the four positions of input, settings, output and post-processing rather than button locations.

### Steps

1. Fix defaults for size, sampler and negative prompt.
2. Generate a composition and send it to img2img.
3. Change only the target prompt and denoise strength, then send to inpaint.
4. Repair one detail with a mask and send to upscale.
5. Write your three-line refinement path.

### Pitfalls

- Retyping all settings between panels and losing the seed or size.
- Piling up negative prompts until normal content is excluded; keep three to five core items.
- Guessing in the UI without reading embedded parameters.

### Practice and self-check

Complete the four-panel chain and record defaults and path, then save two prompt templates. Next, ComfyUI basics.

<!-- auto-expanded-20261217 -->
