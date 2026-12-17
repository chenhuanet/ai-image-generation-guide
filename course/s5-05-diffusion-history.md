---
id: s5-05-diffusion-history
kind: lesson
stage: 5
order: 5
title_zh: 扩散模型简史：每一次进展解决了什么瓶颈
title_en: 'A Short History of Diffusion Models: Which Bottleneck Each Step Solved'
dek_zh: 从去噪扩散的想法、潜空间扩散到 DiT 与流匹配，按「解决什么问题」来读历史，而不是背版本号。
dek_en: 'From denoising diffusion to latent diffusion, DiT and flow matching, read history by the bottleneck each solved rather than memorizing version numbers.'
objectives_zh:
  - 按时间线说出扩散模型发展的四个关键转折
  - 解释潜空间扩散为什么让消费级硬件可用
  - 说明开放权重与 LoRA 对创作生态的影响
objectives_en:
  - 'Name four key turning points in diffusion model development'
  - 'Explain why latent diffusion made consumer hardware practical'
  - 'Describe how open weights and LoRA shaped the creative ecosystem'
practice_zh:
  - 用 150 字写一份自己的「扩散简史」：每个转折写「之前卡在哪 → 之后解决了什么」，不写年份也可以，但事件顺序要对。
practice_en:
  - 'Write a short history in five sentences: for each turning point write the bottleneck before and what it solved after, in correct order even without dates.'
checklist_zh:
  - 我能说出扩散的核心思想是「从噪声逐步去噪」
  - 我知道潜空间扩散把计算放在压缩后的潜空间里，大幅降低了算力需求
  - 我了解开放权重、LoRA 与 ControlNet 等让创作者能微调与控制
  - 我能解释 DiT 与流匹配为什么是最近一代的重要变化
checklist_en:
  - 'I can state that diffusion means gradually denoising from noise'
  - 'I know latent diffusion works in a compressed latent space, greatly lowering compute'
  - 'I understand how open weights, LoRA and ControlNet enabled fine-tuning and control'
  - 'I can explain why DiT and flow matching are recent turning points'
entries: [diffusion-history, diffusion-model, latent-space, unet-vs-dit]
prereq: [s5-04-domestic-models]
image: /assets/diagrams/ai-course-diffusion-timeline.svg
image_alt_zh: 扩散模型发展四个阶段的简要时间线示意图
image_alt_en: 'Brief timeline diagram of four stages in diffusion model development'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

模型名单很容易过时，但技术脉络不会。理解扩散模型一路解决了哪些瓶颈，你就能判断新模型宣传语里哪些是真正的进步。

### 先修与准备

- 了解 SD 家族与 Flux 家族的基本定位。
- 回想第 1 阶段的「图像如何被生成」，把扩散过程记在脑子里。

### 核心讲解

**第一转折：把「生成」变成「逐步去噪」**。早期生成模型直接学一步出图，训练很难稳定。扩散模型改为先学习「如何把加过噪的图还原」，生成时从纯噪声开始一步步去噪。训练目标简单了，画质跨过了一个台阶。

**第二转折：潜空间扩散**。直接在像素上做扩散计算量巨大。把图像先用变分自编码器压缩到较小的潜空间里做扩散、最后再解码回像素，算力需求大幅下降，这才让消费级显卡上的开源模型成为可能，也直接催生了 SD 系生态。

**第三转折：开放权重与低门槛微调**。当模型权重公开、社区可以微调时，LoRA 让人用少量图就能固定角色或画风，ControlNet 等条件控制把结构交给参考图，插件与工作流迅速标准化。AI 画图从「抽盲盒」变成可控制、可分享的创作流程。

**第四转折：架构更替**。UNet 卷积主干逐步让位于 DiT（Transformer 主干），训练与生成路径从经典扩散转向流匹配，带来更好的长提示词理解、文本渲染与少步出图能力，也提高了硬件门槛，催生量化与蒸馏版本。

### 上手步骤

1. 画出四栏笔记：转折 / 之前瓶颈 / 解决方式 / 对创作者的影响。
2. 每一项用自己的话填一句，不要抄术语堆砌。
3. 打开你现在用的模型卡，判断它属于哪条技术路线（UNet 扩散、DiT 流匹配、或闭源平台）。
4. 把结论写进你的参数日志首页，作为选型参照。

### 示例

> 转折二「潜空间扩散」：之前——像素级扩散算力高、出张图很慢；之后——压缩后的小空间去噪，显存与时间都大降；对创作者——家用显卡可跑，才有大量微调与插件。

### 常见错误与判断

- **把历史当成升级打怪**：新架构不是在所有任务都赢，旧模型在插件与低显存上仍有优势。
- **迷信年份与版本号**：营销名常改，真正要看的是架构、训练数据和模型卡。
- **忽略生态因素**：技术好但没人做插件，工作流会受限；理解生态与技术同样重要。

### 练习任务

写一份 150 字以内的「我的扩散简史」，每个转折包含「之前 / 之后 / 影响」三要素。再给一个刚入门的朋友口头讲一遍，如果能讲清说明你懂了。

### 自检与小结

记住主线：去噪让训练可行，潜空间让算力可行，开放与微调让创作可行，DiT 与流匹配让理解与文字更强。下一课从宏观回到硬盘：认识模型文件与组件。

### 来源

- A 级：扩散模型与潜空间扩散的原始论文摘要及主流项目官方文档
- B 级：站内词条「扩散历史」「扩散模型」「潜空间」「Unet vs DiT」

### 延伸讲解

学习「扩散模型简史：每一次进展解决了什么瓶颈」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「扩散模型简史：每一次进展解决了什么瓶颈」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「扩散模型简史：每一次进展解决了什么瓶颈」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「扩散模型简史：每一次进展解决了什么瓶颈」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「扩散模型简史：每一次进展解决了什么瓶颈」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「扩散模型简史：每一次进展解决了什么瓶颈」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Model names age quickly; the technical thread does not. Knowing which bottleneck each step solved helps you judge what is genuinely new.

### The idea

First, generation became gradual denoising. Early generative models learned one-step output and were hard to train; diffusion learns to restore noisy images and generates by denoising from pure noise step by step. Then latent diffusion compressed images into a smaller latent space for diffusion and decoded back to pixels, greatly cutting compute and making consumer-GPU open models practical.

Third, open weights and low-barrier fine-tuning changed creation: LoRA lets users fix characters or styles from a few images, ControlNet hands structure to reference images, and plugins and workflows standardized. Fourth, architecture shifted from convolutional UNet to DiT Transformers and from classic diffusion to flow matching, improving long-prompt understanding, text rendering and low-step generation while raising hardware demands and encouraging quantized and distilled versions.

### Steps

1. Make a four-column note: turning point, bottleneck before, solution, impact on creators.
2. Fill each in your own words.
3. Check which route your current model follows: UNet diffusion, DiT flow matching or closed platform.
4. Put the conclusion at the front of your parameter log.

### Pitfalls

- Treating history as a strict upgrade ladder; older models still win on plugins and low VRAM.
- Trusting marketing names and years over architecture and model cards.
- Ignoring ecosystem: good technology without plugins limits workflows.

### Practice and self-check

Write a concise history with bottleneck, solution and impact for each turning point and explain it aloud to a beginner. Remember: denoising made training workable, latents made compute workable, openness made creation workable, DiT and flow matching strengthened understanding and text. Next, model files.

<!-- auto-expanded-20261217 -->
