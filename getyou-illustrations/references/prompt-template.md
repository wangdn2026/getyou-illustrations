# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

```
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Pure white background. Minimalist dark charcoal gray (#3D405B) hand-drawn line art. Slightly wobbly pen lines. Lots of empty white space. Sparse terracotta warm orange (#E07A5F) and sky blue (#7BA7BC) handwritten Chinese annotations. Clean warm product-sketch feeling with a touch of cleverness. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required:
冬妮 (Dongni), a small woman with fluffy blue-green curly hair, black-framed glasses, wearing a warm orange loose top. She is focused, earnest, sometimes with a small satisfied look. Hand-drawn style with slightly uneven outlines. 冬妮 must perform the core conceptual action, not decorate the scene. Make 冬妮 earnest, grounded, and slightly clever — warm but not cute, practical but not boring.

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：冬妮在哪里、正在做什么、主要物件是什么、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
Dark charcoal gray #3D405B for main line art and 冬妮. Terracotta warm orange #E07A5F for main flow/path/arrows and key highlights. Sky blue #7BA7BC only for secondary notes, AI/automation hints, or system state.

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short handwritten Chinese labels. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Do not copy prior examples or reuse known case compositions unless explicitly requested; invent a fresh visual metaphor for this specific article. It should be warm and clever, clear but not instructional, interesting but not bizarre.
```

## 图像编辑提示

去掉左上角标题：

```
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: characters, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

增强存在感：

```
Regenerate this illustration with the same core meaning and simple layout, but make 冬妮 more central to the conceptual action. 冬妮 should be doing the practical work that explains the idea, not standing beside the diagram. Keep it clean, sparse, hand-drawn, and warm.
```
