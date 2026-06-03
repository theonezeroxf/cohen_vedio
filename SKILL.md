# cohen_vedio.skill

## Purpose

Use this skill to convert a novel, script, or chapter-based text into a continuous visual-video/comic production package. The workflow is designed for the process used in this conversation: extract the first several chapters, write a cinematic video description, generate key comic images, insert transition images between key images, and add Chinese narration/caption text.

This skill is especially suitable for dark fantasy, sci-fi, web novel, manhua, webtoon, and AI-video preproduction workflows.

## Core Workflow

### 1. Read and segment the source text

Input can be a `.txt`, `.md`, `.docx`, or pasted text.

Identify:

- chapter boundaries
- protagonist identity and appearance
- main setting changes
- emotional turning points
- action scenes
- magic / supernatural / technology elements
- recurring visual motifs

For chapter-based novels, prefer this structure:

```text
Chapter 0 / Prologue: origin, setup, character creation, world transition
Chapter 1: first awakening and immediate crisis
Chapter 2: discovery of rules, first power clue
Chapter 3: active planning and first major action
Chapter 4: arrival in new environment, recovery, knowledge search
Chapter 5+: continuation if requested
```

If the user asks for “前5章”, include prologue / chapter 0 when it functions as narrative setup.

---

### 2. Produce a 1000-character cinematic video image description

Write a cohesive Chinese visual description, not a summary. Focus on what the camera sees.

Include:

- opening image
- protagonist design
- major locations
- visual atmosphere
- lighting and color palette
- key props
- major action beats
- final transition into the next arc

Preferred style:

```text
画面从……开始。
镜头推进到……
随后画面切换到……
夜晚……
最终……
```

Do not over-explain plot mechanics. The goal is to provide material for video generation or storyboard work.

Output length target:

- around 800–1200 Chinese characters unless user specifies otherwise

---

### 3. Extract key comic scenes

Turn the video description into major visual nodes. For a five-chapter opening arc, 8–12 key scenes usually works well.

Recommended scene list format:

```text
01 游戏建角 / 黑光吞噬
02 工厂宿舍醒来 / 监工暴力
03 零件室劳作 / 身体濒临崩溃
04 偷听监工 / 蓝色魔力火焰
05 夜晚练习 / 首次魔法觉醒
06 装病与药烟 / 行动契机
07 潜入监工宿舍 / 电击制伏
08 夺取钥匙手枪 / 前往停车场
09 冲破工厂闸门 / 逃出生天
10 巴尔干都市 / 魔法近未来世界
11 旅馆恢复 / 药物副作用
12 图书馆研究 / 新生活开始
```

Each scene should be independent enough to become an illustration, but visually consistent with the rest.

---

### 4. Define a reusable visual bible

Before generating images, create a persistent visual bible. Reuse it in every image prompt.

Template:

```text
Visual style: high-quality full-color manga / webtoon illustration, cinematic lighting, clean line art, gritty texture, dramatic shadows, no speech bubbles unless specifically requested, suitable for later comic layout.

Protagonist: frail young man, messy black hair, very pale skin, hollow tired eyes, thin sickly build, dirty loose light-gray shirt or hospital-like clothes, gaunt face, calm but desperate expression.

Color palette: blue-black shadows, cold industrial lighting, occasional vivid blue magic, later warm orange sunset and neon-purple city glow.

World design: dark industrial factory, oppressive dormitory, grimy corridors, magic mixed with near-future technology, neon magical metropolis.
```

If the first generated image gives a good protagonist design, use it as a visual anchor for subsequent image prompts.

---

### 5. Generate key images

For each key scene, write a focused image prompt.

Prompt structure:

```text
Create a comic-ready illustration in a consistent dark fantasy sci-fi manga/webtoon style.
Preserve the recurring protagonist: [visual bible protagonist].
Scene: [specific scene].
Mood: [emotion].
Composition: [camera angle / foreground / background].
Important objects: [props].
Lighting: [blue magic / harsh industrial / neon city / sunset].
Restrictions: no speech bubbles, no captions, leave some negative space for later text.
```

When generating multiple images in sequence, use batch generation when available.

---

### 6. Insert transition images between key images

After the key images are generated, inspect the narrative gaps. Add bridging panels where movement, time passage, or emotional logic is missing.

Common transition types:

1. **World transition**
   - game room dissolves into prison dormitory

2. **Labor transition**
   - dormitory violence leads to forced factory labor

3. **Planning transition**
   - sleepless nights, route memorization, escape planning

4. **Power awakening transition**
   - blue lighter flame triggers magical perception

5. **Training transition**
   - hidden night practice, fake illness by day

6. **Action preparation transition**
   - drugged cigarette, sneaking, searching drawers, finding keys and gun

7. **Escape assembly transition**
   - keys, handgun, vehicle, underground parking

8. **Travel transition**
   - open road between factory and city

9. **Recovery transition**
   - hotel collapse, pain, then library entry

Bridge prompt template:

```text
Create a new vertical manga panel to be inserted between Image A and Image B.
Image A is [previous image]. Image B is [next image].
Match the same dark, cinematic, high-detail anime/manga style.
Preserve the protagonist: [visual bible protagonist].
This bridging panel should show [missing action or emotional transition].
Add small Chinese narration boxes in clean readable manga style.
Render exactly these lines: “[caption 1]” and “[caption 2]”.
```

---

### 7. Add Chinese narration / caption text

Use short, atmospheric Chinese captions. Avoid long exposition inside images.

Good caption qualities:

- short
- visual
- dramatic
- readable
- one idea per box

Examples:

```text
黑色光芒吞没了房间。
当他再次睁眼，迎接他的只有肮脏的牢房。

病弱的身体连站立都困难。
但在这座工厂里，他连倒下的资格都没有。

三天三夜未眠。
想活下去，就必须先摸清这座地狱的出口。

那簇蓝火，成了撬动命运的扳机。
魔力，终于在他体内苏醒。

白天装作濒死，夜晚拼命练习。
直到那根烟，把他推向行动的时刻。

钥匙、手枪、车辆。
逃离这座工厂的最后拼图终于凑齐。

冲出闸门之后，世界豁然展开。
远处，那座名为巴尔干的都市正在发光。

在旅馆里沉睡整整一天后。
他带着残破的身体，第一次走进寻找魔法知识的地方。
```

When text rendering quality is critical, prefer generating clean image panels without text first, then add text later with an image editor, Python/Pillow, Photoshop, Clip Studio Paint, Canva, or comic lettering software.

---

### 8. Recommended output order

When responding to the user, provide results in this order:

1. video image description
2. key-scene list
3. image prompts
4. transition image prompts
5. Chinese captions
6. optional final comic page order

For generated assets, name files clearly:

```text
01_character_creation.png
02_transition_to_factory.png
03_dormitory_overseer.png
04_forced_labor.png
05_escape_planning.png
06_blue_flame_awake.png
07_hidden_magic_training.png
08_drugged_cigarette.png
09_overseer_ambush.png
10_keys_gun_vehicle.png
11_factory_escape.png
12_road_to_balkan.png
13_balkan_city.png
14_hotel_recovery.png
15_library_magic_study.png
```

---

## Full Production Template

Use this template when starting a new project.

```text
请根据上传的小说文本，完成以下工作：

1. 提炼前 N 章主要剧情。
2. 写一段约 1000 字的视频画面文字描述。
3. 拆成 8–12 个漫画关键场景。
4. 为每个关键场景写 AI 绘图提示词。
5. 在关键场景之间补充过渡分镜。
6. 为每个过渡分镜配中文旁白。
7. 保持角色外貌、画风、色调、世界观一致。

画风要求：暗黑奇幻 + 近未来科幻 + 高质量漫画 / webtoon。
主角要求：苍白、病弱、黑色乱发、瘦削、眼神疲惫但冷静。
输出要求：中文，适合直接用于图像生成和漫画制作。
```

---

## Example Key Image Prompt

```text
Create a comic-ready illustration in a consistent dark fantasy sci-fi manga/webtoon style. Preserve the recurring protagonist: a frail young man with messy black hair, very pale skin, hollow tired eyes, thin sickly build, dirty loose light-gray shirt, and a calm but desperate expression. Scene: inside a filthy workers’ dormitory in the factory, the protagonist has just been kicked off his bunk by a huge brutal overseer. Other workers on metal bunks stare with numb hopeless expressions. A cracked mirror reflects the protagonist’s bruised face. Lighting is cold blue-gray, the floor is dirty and wet, the atmosphere is oppressive. No speech bubbles, no captions, leave clean negative space for later text.
```

---

## Example Transition Prompt With Captions

```text
Create a new vertical manga panel to be inserted between Image A and Image B. Image A is the game character creation scene. Image B is the factory dormitory awakening scene. Match the same dark, cinematic, high-detail anime/manga style. Preserve the same protagonist: frail young man, messy black hair, very pale skin, hollow tired eyes, thin sickly build, dirty loose light-gray shirt. This bridging panel should show the black loading light from the game spreading out of the monitor and swallowing the room, while the protagonist is pulled forward and fragmented into darkness; the darkness resolves into a filthy workers’ dormitory where he collapses onto a dirty bunk and opens his eyes in confusion. Add small Chinese narration boxes in clean readable manga style. Render exactly these lines: “黑色光芒吞没了房间。” and “当他再次睁眼，迎接他的只有肮脏的牢房。”
```

---

## Quality Checklist

Before finalizing, verify:

- The protagonist remains visually consistent.
- The story order is clear without needing extra explanation.
- Each image has one dominant dramatic action or emotion.
- Transition panels fill real narrative gaps.
- Captions are short and readable.
- The color palette stays consistent.
- Key symbols recur: blue magic, filthy factory, cigarettes, keys, handgun, vehicle, Balkan city, library magic sigils.
- If text in generated images is messy, provide the caption text separately for manual overlay.

---

## Notes

- AI image models may distort Chinese text. For professional comics, generate textless panels and add captions manually afterward.
- If the final target is video rather than comic, keep prompts more cinematic and specify camera movement, shot type, and duration.
- If the final target is comic, prefer panel layout, clear foreground/background, and caption-safe whitespace.
- For batch generation, first generate key scenes, then generate transition scenes after reviewing continuity.
