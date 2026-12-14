---
id: sampler
kind: concept
title_zh: 采样器
title_en: Sampler
dek_zh: 决定「每一步怎么去噪」的算法；DPM、Euler、UniPC 等，选错会慢、糊或结构乱。
dek_en: The algorithm deciding how each denoising step is taken; DPM, Euler, UniPC etc. — wrong choice means slow, blurry or broken results.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-sampler.jpg
image_alt_zh: 'File:A probe or passive diffusion sampler (14530254926).jpg'
image_credit_zh: 'USEPA Environmental-Protection-Agency · Public domain'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/2/2a/A_probe_or_passive_diffusion_sampler_%2814530254926%29.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
采样器是扩散模型里执行去噪迭代的算法：给定当前带噪状态，它决定下一步往哪走、走多远。同一个模型配不同采样器，出图风格、速度、稳定性都会变。

### 机制
扩散模型的去噪是一个常微分方程（ODE）或随机微分方程（SDE）的求解过程。采样器就是这个方程的数值求解器：Euler 是一阶方法（简单快），DPM 系列（如 DPM++ 2M、DPM++ 2S a）用多步历史加速收敛，UniPC 用 predictor-corrector 提高精度。采样器决定「精度 vs 速度」的平衡点。

### 关键参数
- 采样器类型：Euler、Euler a、DPM++ 2M、DPM++ 2S a、DPM++ SDE、UniPC、DDIM 等；
- 步数：与采样器强相关——Euler a 20 步够，DPM++ 2M 通常 20–30 步，蒸馏模型 4–8 步；
- 调度器（scheduler）：配合采样器的噪声调度（karras、normal、exponential），karras 更平滑。

### 失效条件与误区
采样器与模型/步数不匹配：给蒸馏模型用高步数采样器会过处理；给 SD1.5 用 4 步会结构崩。「采样器决定风格」是误解——它主要影响收敛方式与细节质感，风格主要由模型与提示词决定。

### 跨平台别名
sampler、sampling method；ComfyUI 里是 KSampler 节点的 sampler_name；A1111 里叫 Sampling method。

### 来源
- Song et al. Denoising Diffusion Implicit Models (DDIM). arXiv:2010.02502.
- Wang et al. DPM-Solver. arXiv:2206.00927 / 2211.01095.

## English

### Definition
A sampler is the algorithm that runs the denoising iterations in a diffusion model: given the current noisy state it decides the next step and its size. The same model with different samplers changes style, speed and stability.

### Mechanism
Diffusion denoising solves an ODE or SDE. The sampler is the numerical solver: Euler is first-order (simple, fast); DPM families (DPM++ 2M, DPM++ 2S a) use step history to accelerate convergence; UniPC uses predictor-corrector for accuracy. The sampler sets the accuracy-vs-speed balance.

### Key parameters
- Sampler type: Euler, Euler a, DPM++ 2M, DPM++ 2S a, DPM++ SDE, UniPC, DDIM, etc.;
- Steps: strongly sampler-dependent — Euler a needs ~20, DPM++ 2M ~20–30, distilled models 4–8;
- Scheduler: the noise schedule paired with the sampler (karras, normal, exponential); karras is smoother.

### Failure modes and misconceptions
Sampler/model/steps mismatch: high steps with a distilled sampler over-processes; 4 steps on SD1.5 breaks structure. "Samplers decide style" is a misconception — they affect convergence and texture; style comes mainly from the model and prompt.

### Cross-platform aliases
sampler, sampling method; ComfyUI uses the KSampler node's sampler_name; A1111 calls it Sampling method.

### Sources
- Song et al. Denoising Diffusion Implicit Models (DDIM). arXiv:2010.02502.
- Wang et al. DPM-Solver. arXiv:2206.00927 / 2211.01095.