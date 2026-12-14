---
id: controlnet
kind: concept
title_zh: ControlNet
title_en: ControlNet
dek_zh: 用边缘图、姿态图、深度图等「条件图」约束构图；比提示词更精确地控制结构。
dek_en: Constrain composition with condition maps (edges, poses, depth); more precise structural control than prompts.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-controlnet.jpg
image_alt_zh: 'File:Fig1 net tcp.jpg'
image_credit_zh: 'Gopalpaliwal at English Wikibooks · CC BY-SA 2.5'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/4/40/Fig1_net_tcp.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
ControlNet 是给扩散模型加「结构条件」的网络：输入一张条件图（Canny 边缘、OpenPose 姿态、深度图、线稿、语义分割等），让生成图严格遵循这个结构。提示词管「画什么、什么风格」，ControlNet 管「画面结构长什么样」。

### 机制
ControlNet 复制一份模型编码器作为可训练分支，把条件图编码后注入去噪过程。训练时冻结原模型、只训 ControlNet 分支，所以加 ControlNet 不改变原模型行为。常用条件图类型：Canny（边缘）、Lineart（线稿）、OpenPose（人体姿态）、Depth（深度）、Seg（语义分割）、Tile（放大补细节）。

### 关键参数
- 条件图类型：决定控制什么结构；
- 条件强度（control weight）：0–1+，越高结构约束越强，过高会「死板」；
- 引导起始/结束步（starting/ending step）：控制条件只在去噪的某段生效；
- 多条件组合：多个 ControlNet 可叠加（如姿态 + 边缘），各管一层。

### 失效条件与误区
条件图质量差（模糊、噪点多）：结构约束失效。条件强度过高：画面「贴」条件图，失去自然感。条件图与提示词矛盾（如深度图是室内、提示词写海滩）：结果混乱。ControlNet 不能凭空创造结构——它只能跟随条件图。

### 跨平台别名
ControlNet、条件控制、结构控制；ComfyUI 用 ControlNet Apply 节点；A1111 用 ControlNet 扩展。

### 来源
- Zhang, Agrawala. Adding Conditional Control to Text-to-Image Diffusion Models. arXiv:2302.05543.

## English

### Definition
ControlNet adds a "structural condition" to diffusion models: feed a condition map (Canny edges, OpenPose, depth, lineart, segmentation, etc.) and the generation strictly follows that structure. The prompt decides "what and what style"; ControlNet decides "what the structure looks like".

### Mechanism
ControlNet copies the model encoder as a trainable branch, encodes the condition map and injects it into denoising. Training freezes the original model and trains only the ControlNet branch, so adding ControlNet does not change original behaviour. Common condition types: Canny (edges), Lineart (lineart), OpenPose (body pose), Depth, Seg (segmentation), Tile (upscaling detail).

### Key parameters
- Condition type: decides which structure is controlled;
- Control weight: 0–1+, higher = stronger structural constraint, too high looks "stiff";
- Starting/ending step: apply the condition only during part of denoising;
- Multi-condition stacking: several ControlNets can combine (pose + edges), each controlling a layer.

### Failure modes and misconceptions
Poor condition maps (blurry, noisy): structure constraint fails. Too-high weight: the image "glues" to the map, losing naturalness. Condition contradicting the prompt (depth map indoors, prompt says beach): chaotic results. ControlNet cannot invent structure — it only follows the map.

### Cross-platform aliases
ControlNet, structural control; ComfyUI uses ControlNet Apply nodes; A1111 uses the ControlNet extension.

### Sources
- Zhang, Agrawala. Adding Conditional Control to Text-to-Image Diffusion Models. arXiv:2302.05543.