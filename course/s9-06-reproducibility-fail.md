---
id: s9-06-reproducibility-fail
kind: lesson
stage: 9
order: 6
title_zh: 复现失败：为什么同一张图再也回不来
title_en: 'Reproducibility Failures: Why You Can Never Get That Image Back'
dek_zh: 复现失败多半不是种子错了，而是模型版本、采样器、步数、尺寸、精度或平台更新中有一项变了；建立日志、快照与归档才能把好图留住。
dek_en: 'Reproducibility failures usually mean model version, sampler, steps, size, precision or platform changed, not a wrong seed. Logs, snapshots and archives keep good results.'
objectives_zh:
  - 列出导致复现失败的七项常见变量并逐项排查
  - 区分「完全可复现」「近似可复现」与「不可复现」并建立对应策略
  - 建立好图归档规范：原图、嵌入参数、日志、模型版本与提示词快照
objectives_en:
  - 'List seven common variables behind reproducibility failures and check them one by one'
  - 'Distinguish exact, approximate and non-reproducible results and set strategies for each'
  - 'Build an archive habit: original file, embedded parameters, log, model version and prompt snapshot'
practice_zh:
  - 从你的旧图里挑一张「想再要一次」的：查它的嵌入参数或日志，按清单逐项核对，尝试重生成一次；写一份这张图的复现档案（模型版本、采样器、步数、CFG、尺寸、种子、提示词、日期）。
practice_en:
  - 'Pick an old image you want again, check embedded parameters or logs against the checklist, regenerate once and write a reproduction file with model version, sampler, steps, CFG, size, seed, prompt and date.'
checklist_zh:
  - 我的参数日志包含：模型名与版本、采样器、步数、CFG、尺寸、种子、LoRA 权重与生成日期
  - 我知道换设备、换精度、模型更新、平台更新都会导致只能近似复现
  - 我把重要成图的原图文件（含元数据）与提示词快照单独归档
  - 对不可复现的闭源结果，我保存截图、提示词与日期并接受无法精确重现
checklist_en:
  - 'My log records model name and version, sampler, steps, CFG, size, seed, LoRA weights and date'
  - 'I know changing hardware, precision, model updates or platform updates gives only approximate results'
  - 'I archive original files with metadata and prompt snapshots for important outputs'
  - 'For non-reproducible closed results I save screenshots, prompt and date and accept inexact replay'
entries: [reproducibility-fail, seed-lock, model-drift, params-map]
prereq: [s9-05-inpaint-seam]
image: /assets/diagrams/ai-faults-reproducibility-fail.svg
image_alt_zh: 复现失败原因与排查要点示意图
image_alt_en: 'Diagram of reproducibility failure causes and checks'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

「上周那张特别好，现在怎么都出不来」是创作者最常遇到的挫败之一。本课给出复现排查清单与归档规范，让好图不再靠运气。

### 先修与准备

- 一张想重新得到的旧图（带元数据最好）与你的日志。
- 确认你现在用的模型、工具版本与当时是否相同。

### 核心讲解

**复现失败的七项常见变量**：① **模型版本或文件变了**——底模/LoRA/VAE 更新或换了同名不同文件；核对文件哈希或版本号。② **采样器**——换了采样器是复现失败最常见原因之一。③ **步数与 CFG**——记了种子却没记这两个。④ **尺寸与比例**——差几像素或换比例等于重新构图。⑤ **精度与量化**——半精度换 4 位、换硬件都可能改变细节。⑥ **平台或工具更新**——闭源平台静默更新模型，开源工具升级节点；所以要留快照。⑦ **LoRA 或附加模块**——权重、是否加载参考图、放大与细化步骤都会影响最终画面。**排查顺序**：先用图的嵌入元数据或日志还原全部参数；逐项核对；若只差一项改回再试；若环境已变（模型更新/换卡/平台升级），接受近似复现，不要浪费时间追求逐像素一致。

**归档规范**：重要成图立即保存：① 原图文件（PNG 常内嵌参数，不要只存压缩截图）；② 一份文本提示词快照（含负面词与参数）；③ 日志行（模型、LoRA、采样器、步数、CFG、尺寸、种子、日期）；④ 模型文件版本记录。闭源平台记录平台名、日期、提示词与截图，并标注「平台更新后可能不可复现」。对需要长期一致的项目，把风格/角色固化成 LoRA 或参考图规范（第 7、8 阶段），降低对平台变化的依赖。

### 上手步骤

1. 打开旧图，读取元数据或查日志，填七项清单。
2. 逐项和当前设置比对，圈出差异项。
3. 按差异项还原后重生成一次，记录结果「一致 / 近似 / 差异大」。
4. 写出复现档案并保存到项目文件夹；缺的项标记为下次必须记录。
5. 若已无法复现，把旧图、提示词与日期归档，并考虑是否值得重新设计而非追逐原图。

### 示例

> 旧图想复现：1024×1024、种子 2026、模型 SDXL 写实底模、LoRA 风格 0.5、DPM 系采样器、25 步、CFG 6。
> 核对：采样器被我换成了 Euler → 构图差很多；改回 DPM 系后场景接近。
> 仍有一处差异：模型上周更新过小版本，皮肤细节略有不同。
> 结论：近似复现，保留新结果并把模型版本写进日志；以后升级前先备份旧版文件。

### 常见错误与判断

- **只保存成图不保存参数**：永远无法精确重来；PNG 元数据与文本日志都留。
- **平台升级后还按旧说法「完全一样」**：闭源不可控；接受近似并归档原图。
- **换硬件后追求逐像素一致**：不同精度与实现本来就有细微差异；看关键特征是否一致即可。

### 练习任务

完成一次旧图复现尝试并写复现档案。再检查你最近三张满意成图：它们有日志与参数快照吗？缺什么补什么，并把「归档四件套」设为固定习惯。

### 自检与小结

复现不是玄学：种子之外，模型、采样器、步数、CFG、尺寸、精度、模块七项都要对；环境变了就接受近似。归档做在前面，才不用事后追悔。下一课处理另一类「被拒」问题：提示词被平台或模型拒绝。

### 来源

- A 级：主流生成工具官方文档中关于 seed、metadata 与 reproducibility 的说明
- B 级：站内词条「复现失败」「固定种子」「模型漂移」「参数图」

### 延伸讲解

学习「复现失败：为什么同一张图再也回不来」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「复现失败：为什么同一张图再也回不来」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「复现失败：为什么同一张图再也回不来」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「复现失败：为什么同一张图再也回不来」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「复现失败：为什么同一张图再也回不来」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

"Last week's image was great and now I cannot get it back" is a common frustration. Learn a checklist and archive habit so good results do not depend on luck.

### The idea

Seven variables: model version or file changed, including base, LoRA and VAE updates or same-name different files, so check versions or hashes; sampler changes; unreported steps and CFG; size and ratio where a few pixels or a new ratio recompose everything; precision and quantization changes from half to 4-bit or new hardware; platform or tool updates, which happen silently on closed platforms and through node upgrades locally, so keep snapshots; and LoRA or add-ons, including weights, references, upscaling and refining. Order: restore all parameters from embedded metadata or logs, compare item by item, revert one difference and retry. If the environment changed, accept approximate reproduction instead of chasing pixel identity.

Archive rules: save important outputs immediately as original files, PNG with metadata rather than screenshots; a text snapshot of prompt, negatives and settings; a log line of model, LoRA, sampler, steps, CFG, size, seed and date; and model version records. For closed platforms record name, date, prompt and screenshot and mark that updates may break reproduction. For long-term projects freeze style or character into a LoRA or reference guide to reduce platform dependence.

### Steps

1. Open the old image, read metadata or logs and fill the seven items.
2. Compare with current settings and circle differences.
3. Restore differences and regenerate once, recording exact, approximate or far off.
4. Write and save a reproduction file; mark missing items to record next time.
5. If no longer reproducible, archive image, prompt and date and decide whether redesigning is more valuable.

### Pitfalls

- Saving images without settings; keep metadata and text logs.
- Claiming identical output after platform updates; accept approximation and archive originals.
- Chasing pixel identity across hardware; check key features instead.

### Practice and self-check

Try reproducing one old image and write its file, then audit your last three good outputs for logs and prompt snapshots. Next, prompts rejected by platforms or models.

<!-- auto-expanded-20261217 -->
