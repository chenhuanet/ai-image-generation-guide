---
id: s4-08-ip-adapter-reference
kind: lesson
stage: 4
order: 8
title_zh: IP-Adapter 与参考图：用图片代替形容词
title_en: 'IP-Adapter and Reference Images: Replace Adjectives with Pictures'
dek_zh: 参考图能传递文字很难说清的长相、配色与笔触；参考强度决定它像不像，过高会变成照搬。
dek_en: 'Reference images carry faces, palettes and brushwork that words describe poorly. Reference strength decides resemblance; too high turns guidance into copying.'
objectives_zh:
  - 区分结构条件（ControlNet）与内容/风格参考（IP-Adapter、风格参考）的差别
  - 用内容参考锁定人物特征，用风格参考吸收配色与笔触
  - 调节参考强度，避免串脸、复制构图与风格压过提示词
objectives_en:
  - 'Distinguish structural conditions from content or style references'
  - 'Use content references to lock character features and style references to absorb palette and brushwork'
  - 'Tune reference strength to avoid face bleed, copied composition and style overriding the prompt'
practice_zh:
  - 用同一张人物参考图，生成两张不同场景与服装的图（参考强度分别 0.4 与 0.7）；再用一张画作做风格参考，生成一张不同题材但同画风的图。
practice_en:
  - 'With one character reference, generate two scenes and outfits at reference strength 0.4 and 0.7; then use a painting as a style reference to render a different subject in the same style.'
checklist_zh:
  - 我能说出 IP-Adapter 与 ControlNet 的差别：一个管长相/风格，一个管结构
  - 参考强度从 0.4–0.6 起试，一次只调一个方向
  - 用风格参考时，我仍会写清主体、构图与光线，不让参考图包办一切
  - 我避免直接使用未获授权或来源不明的真实人物与作品做商业参考
checklist_en:
  - 'I can explain the difference: IP-Adapter carries identity or style, ControlNet carries structure'
  - 'I start reference strength around 0.4–0.6 and tune one direction at a time'
  - 'With a style reference I still write subject, composition and light myself'
  - 'I avoid unauthorized or unknown-source real people and artworks as commercial references'
entries: [ip-adapter, sref, style-transfer, reference-map]
prereq: [s4-07-controlnet]
image: /assets/diagrams/ai-course-ip-adapter.svg
image_alt_zh: IP-Adapter 内容参考、风格参考与强度取舍示意图
image_alt_en: 'Diagram of IP-Adapter content reference, style reference and strength trade-off'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

学会把「参考图」当作一种提示词：它擅长传递文字说不清的长相、配色、笔触与版式气质，但要学会控制它占多大份量。

### 先修与准备

- 已完成 ControlNet 一课，能说清「结构条件」与「参考图」的差别。
- 准备一张人物图与一张风格清晰的画作，确认来源可用于你的练习或商业用途。

### 核心讲解

参考图有两种常见用法。**内容参考**（IP-Adapter 一类）把参考图的视觉特征注入生成，用来锁定人物的五官比例、发型、服装细节或某个物件的造型。**风格参考**（如风格参考参数与图像提示）偏向吸收笔触、配色与整体气质，而不照搬内容。它们与 ControlNet 可以叠加：ControlNet 管「站成什么样」，参考图管「长什么样、像谁的画」。

**参考强度** 是最重要的旋钮：太低时参考图几乎不起作用，人物变脸、画风回到默认；太高时会出现串脸（把参考图的脸硬贴过来）、复制原图构图、或风格压过提示词，主体与场景都跟着跑偏。人物参考从 0.4–0.6 起试，风格参考从 0.5–0.7 起试，每次只动一项。使用参考图时，提示词依然要写清主体、动作、场景与光线，参考图只是补充，不是替代。商业用途上，只使用你有权使用的参考图；真实人物肖像需获得许可，在世的艺术家作品不直接拿来当风格模板。

### 上手步骤

1. 打开参考图功能，上传人物参考图。
2. 写提示词，描述新的场景、服装与动作，不重复描述参考图里的背景。
3. 参考强度设 0.4，生成第一张；升到 0.7 生成第二张，对比「像不像」和「像不像照搬」。
4. 换一张画作作风格参考，写一个与原画不同题材的提示词，观察配色与笔触是否迁移。
5. 在日志里记录参考图文件名、参考类型与强度。

### 示例

> 人物参考：一位短发、圆框眼镜的年轻女性插画头像。
> 提示词：书店角落里正在整理书架的短发圆框眼镜女孩，浅灰毛衣，午后暖光。
> 强度 0.4：脸型与眼镜保留，动作与书架场景服从提示词，自然。
> 强度 0.7：脸更像参考图了，但背景也带出了参考图的纯色底，差点变成头像。
> 调整：强度回到 0.55，并在负面提示词里排除「纯色背景」，得到稳定结果。

### 常见错误与判断

- **参考图和提示词各说各的**：参考图是蓝调，提示词却写暖橙，画面会脏；先决定主轴。
- **拿参考图当版权免死金牌**：参考图只解决「像不像」，不解决授权；商用前先检查来源。
- **强度一次拉满**：直接 1.0 会得到近似复制，失去重新创作的意义。

### 练习任务

完成人物参考两档强度对照，以及一次风格参考迁移。写三句话结论：参考强度多少时最像、超过多少开始照搬、下次同类任务你会从哪个值起试。

### 自检与小结

参考图是「视觉形容词」：内容参考管身份，风格参考管气质，强度管分寸。会用参考图而不被参考图绑架，下一课我们把这项能力用到最难的主题——角色一致性。

### 来源

- A 级：IP-Adapter 与主流生成平台官方文档中关于 reference image、image prompt 与权重的说明
- B 级：站内词条「IP-Adapter」「风格参考」「风格迁移」「参考图」

## English

### Objectives

Treat reference images as visual prompts. They carry faces, palettes and brushwork that words describe poorly, and you must control how much weight they hold.

### The idea

There are two common uses. A content reference, such as IP-Adapter, injects visual features to lock facial proportions, hair or outfit details. A style reference absorbs brushwork, palette and mood without copying the content. Both can stack with ControlNet: ControlNet decides how the body is posed, the reference decides what it looks like or whose painting it resembles.

Reference strength is the key dial. Too low and faces drift back to default; too high causes face bleed, copied composition or the style overriding the prompt. Start around 0.4–0.6 for characters and 0.5–0.7 for style, changing one value at a time. Always write subject, action, scene and light yourself. For commercial use, only use references you have rights to; real people need permission and living artists' works should not be used as style templates.

### Steps

1. Upload a character reference.
2. Write a prompt with new scene, outfit and action.
3. Generate at 0.4 and 0.7 and compare resemblance versus copying.
4. Switch to a painting as style reference with a different subject and observe palette transfer.
5. Log reference file, type and strength.

### Pitfalls

- Conflicting colour moods between reference and prompt.
- Treating a reference as a copyright licence; check the source before commercial use.
- Maxing strength and getting near-copies instead of new work.

### Practice and self-check

Compare two character-reference strengths and one style transfer. State which value looks most alike, where copying starts and where you will start next time. If references serve your prompt without hijacking it, you are ready for character consistency.