---
id: s4-07-controlnet
kind: lesson
stage: 4
order: 7
title_zh: ControlNet：用姿态、深度和线稿控制结构
title_en: 'ControlNet: Control Structure with Pose, Depth and Line Art'
dek_zh: ControlNet 用一张条件图（骨架、深度、边缘）约束画面结构；控制权重与起止步决定约束有多紧。
dek_en: 'ControlNet uses a condition image such as a pose skeleton, depth map or edge map to constrain structure. Control weight and start/end steps set how tight the constraint is.'
objectives_zh:
  - 说出姿态、深度、边缘/线稿几类 ControlNet 各适合控制什么
  - 用参考图提取条件图并应用到生成流程
  - 通过控制权重与起止步调节「紧贴结构」与「自由发挥」
objectives_en:
  - 'Explain what pose, depth and edge or line-art ControlNets are each suited to control'
  - 'Extract a condition image from a reference and apply it in a generation flow'
  - 'Adjust control weight and start/end steps between tight adherence and free interpretation'
practice_zh:
  - 找一张人物动作清楚的图，提取骨架或深度条件图，生成一张「同姿态不同人物」的图；再把控制权重调低 0.3 生成一张对照，记录姿态保留程度。
practice_en:
  - 'Take an image with a clear pose, extract a skeleton or depth condition, generate a different character in the same pose, then lower control weight by 0.3 and record how well the pose is kept.'
checklist_zh:
  - 我知道姿态控制骨架、深度控制空间层次、线稿控制轮廓与版式
  - 我会检查起始步与结束步的含义：起始越晚约束越松，结束越早后段越自由
  - 控制权重通常从 0.6–0.8 试起，不一开始就拉满
  - 条件图本身不进入最终画面，只提供结构约束
checklist_en:
  - 'I know pose controls skeletons, depth controls spatial layers and line art controls outlines and layout'
  - 'I understand start and end steps: a later start loosens the hold, an earlier end frees the finish'
  - 'I start control weight around 0.6–0.8 rather than maxing it'
  - 'I understand the condition image constrains structure and does not appear in the output'
entries: [controlnet, control-weight, structure-limbs, seed]
prereq: [s4-06-inpaint-outpaint]
image: /assets/diagrams/ai-course-controlnet.svg
image_alt_zh: ControlNet 四类控制条件与起止步示意图
image_alt_en: 'Diagram of four ControlNet condition types and start/end steps'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

当提示词已经说不清「手放哪、腿怎么站、房子什么透视」时，用 ControlNet 把结构条件直接喂给模型。

### 先修与准备

- 完成局部重绘与扩图，能判断画面哪里是结构问题。
- 准备一张动作或构图明确的参考图，并找到你所用工具的 ControlNet 入口。

### 核心讲解

提示词擅长描述「有什么」，不擅长描述「精确的位置与姿势」。ControlNet 的做法是先把参考图处理成一张条件图，再在生成时用它约束结构：

- **姿态（OpenPose 类）**：提取人体骨架，控制站姿、手势、转身角度，常用于角色设定与系列图。
- **深度（Depth 类）**：把画面变成前后景的深浅关系，适合控制场景层次、建筑透视和主体前后位置。
- **边缘 / 线稿（Canny、Lineart 类）**：保留轮廓与版式，适合把草图转成成图、保持既有构图重绘风格。
- 还有法线、语义分割等更细的条件类型，入门期掌握上面三类即可。

**控制权重** 决定约束强度：过低时画面不听结构，过高时人物僵直、画面像描摹条件图。**起止步** 决定约束在哪些去噪阶段生效：起始步越晚，前期越自由、只在中段对齐结构；结束步越早，后段越交给模型补细节。常见起点是权重 0.7、起始 0、结束 1，再按画面微调。

### 上手步骤

1. 选参考图，提取骨架或深度条件图，检查关键点是否清楚。
2. 写提示词描述「希望由什么主体来完成这个姿态」，人种、服装、场景都写清楚。
3. 设控制权重 0.7，生成第一张，看骨架是否被正确跟随。
4. 姿态僵直就降低权重到 0.5 或把结束步提前到 0.7；姿态不对就提高权重或检查条件图。
5. 对比一张低权重结果，记下「结构保留程度」的差别。

### 示例

> 目标：茶室窗边，一位穿浅灰长衫的女子侧身提壶。
> 参考图：模特侧身抬手倒水的照片，提取骨架。
> 权重 0.7、起止 0–1：手肘、肩膀与头部角度都对齐，换成了提示词里的长衫与茶室。
> 权重 0.4：人物更柔和自然，但手腕角度偏了，壶嘴没对准杯口。
> 结论：动作需要精确时保住 0.7，追求自然松弛时用 0.5 左右。

### 常见错误与判断

- **拿条件图当参考图用**：ControlNet 只借结构，不复制人物长相与颜色。
- **权重拉满追求「一模一样」**：容易得到僵硬、像描线的画面；可降低权重或提前结束步。
- **条件图本身质量差**：骨架丢关键点、深度图糊了，参数再调也救不回来，重新提取。

### 练习任务

做一组「同姿态换人物」练习：固定骨架生成两张不同服装与场景的图，并用控制权重 0.5 与 0.8 各生成一次，填写结构保留与自然度记录。

### 自检与小结

ControlNet 是给模型看的「结构蓝图」：条件图选对、权重不拉满、起止步用在恰当阶段，你就从「碰运气出姿势」进入「指定姿势」。

### 来源

- A 级：ControlNet 与开源生成工具的官方文档中关于条件类型、权重与起止步的说明
- B 级：站内词条「ControlNet」「控制权重」「肢体结构」

### 延伸讲解

学习「ControlNet：用姿态、深度和线稿控制结构」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「ControlNet：用姿态、深度和线稿控制结构」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「ControlNet：用姿态、深度和线稿控制结构」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「ControlNet：用姿态、深度和线稿控制结构」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「ControlNet：用姿态、深度和线稿控制结构」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「ControlNet：用姿态、深度和线稿控制结构」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「ControlNet：用姿态、深度和线稿控制结构」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

When prompts cannot specify exactly where hands, legs or perspectives go, feed structural conditions directly through ControlNet.

### The idea

Prompts describe what is present but not precise positions. ControlNet converts a reference into a condition image that constrains structure. Pose maps control skeletons and gestures; depth maps control foreground-background layers and architecture perspective; edge or line-art maps preserve outlines and layout. Further types exist, but these three cover most beginner work.

Control weight sets how strong the hold is: too low ignores the structure, too high looks stiff and traced. Start and end steps set when the constraint applies: a later start gives early freedom, an earlier end releases the finish. A common starting point is weight 0.7 with 0–1 steps.

### Steps

1. Pick a reference and extract a pose or depth map; check key points.
2. Write a prompt describing which subject should perform the pose, including clothes and scene.
3. Generate at weight 0.7 and check pose adherence.
4. Lower to 0.5 or end at 0.7 if stiff; raise or fix the map if it ignores the pose.
5. Compare against a low-weight version and record structure retention.

### Pitfalls

- Treating a condition map as a reference image; ControlNet transfers structure, not identity or colour.
- Maxing weight and getting a traced, rigid look.
- Using a messy condition map; re-extract it before tuning parameters.

### Practice and self-check

Generate the same pose with two different outfits and scenes, then compare weights 0.5 and 0.8, recording retention and naturalness. If you can choose the right condition type and avoid maxing the weight, you are ready for reference-image control with IP-Adapter.

<!-- auto-expanded-20261217 -->
