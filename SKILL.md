# cohen_vedio.skill

## Purpose

Use this skill to convert a novel, script, or chapter-based text into a complete comic episode and an optional comic video episode. The workflow is designed around the requested production process: for every chapter, write one cinematic video-picture text description; use that description to call `img-gen` and create several comic images; insert bridging images between adjacent images to make the comic flow continuously; add matching Chinese narration/captions and assemble a full episode; then, when video output is requested, use the comic content and video-picture descriptions to create a 2–8 minute video plan, split it into one-minute HyperFrame subvideos, and merge the subvideos into the final comic video.

This skill is especially suitable for dark fantasy, sci-fi, web novels, manhua, webtoon, short-form comic episodes, and AI-image-based comic preproduction.

## Core Workflow

### 0. Confirm the requested output mode before execution

Before starting any project execution, ask the user which output mode they want.

Required question:

```text
请确认本次要生成哪种成品？
1. 漫画 + 漫画视频（默认）
2. 仅生成漫画
3. 仅生成漫画视频（需要已有漫画内容、图片列表或分镜）
```

Mode rules:

- **Default mode:** if the user does not specify a mode, generate both the comic episode and the comic video episode.
- **Comic-only mode:** if the user explicitly asks to generate only the comic / 指定生成漫画, stop after the final complete comic episode order and do not create the HyperFrame video plan.
- **Video-only mode:** only use this when the user already provides finished comic content, ordered image filenames, or sufficient storyboard data. If those are missing, first request the missing comic inputs.
- If the user says “都要”, “默认”, “完整流程”, or gives no preference, treat it as comic + comic video.

Execution by mode:

```text
Mode: comic + comic video
Run steps 1–8.

Mode: comic only
Run steps 1–7 only.

Mode: comic video only
Use existing comic assets, then run step 8 only.
```

---

### 1. Read and segment the source text by chapter

Input can be a `.txt`, `.md`, `.docx`, or pasted text.

Identify:

- chapter boundaries
- protagonist identity and appearance
- main setting changes
- emotional turning points
- action scenes
- magic / supernatural / technology elements
- recurring visual motifs
- chapter-ending hooks

For chapter-based novels, keep every chapter as its own production unit. If the user asks for “前5章”, include prologue / chapter 0 when it functions as narrative setup.

Recommended chapter worksheet:

```text
Chapter title / number:
Main location:
Main visible characters:
Core visual conflict:
Required props or symbols:
Ending image / hook:
```

---

### 2. Write one video-picture text description for each chapter

For each chapter, produce one cohesive Chinese visual description. This is not a plot summary; it should describe what the camera sees and provide enough detail for image generation.

Include:

- opening image
- protagonist design and emotional state
- major locations in the chapter
- visual atmosphere
- lighting and color palette
- key props
- action beats
- ending image that leads into the next chapter or next panel sequence

Preferred style:

```text
第X章画面从……开始。
镜头推进到……
随后画面切换到……
夜晚……
最终……
```

Output length target:

- around 500–900 Chinese characters per chapter unless the user specifies otherwise
- keep the description visual and concrete, so it can be split into image prompts

---

### 3. Build a reusable visual bible before image generation

Before calling `img-gen`, create a persistent visual bible and reuse it in every image prompt to keep the comic consistent.

Template:

```text
Visual style: high-quality full-color manga / webtoon illustration, cinematic lighting, clean line art, gritty texture, dramatic shadows, no speech bubbles unless specifically requested, suitable for later comic layout.

Protagonist: [age, body type, hair, skin, eyes, clothing, expression, signature pose or item].

Color palette: [dominant shadows], [accent color], [location-specific palette].

World design: [main genre], [architecture], [technology / magic / supernatural rules], [recurring visual motifs].

Panel rules: keep character design consistent, avoid random costume changes, leave safe negative space for later captions, no watermarks, no unreadable pseudo-text.
```

If the first generated image gives a good protagonist design, use it as a visual anchor/reference for subsequent `img-gen` calls when available.

---

### 4. Generate several key images for each chapter with `img-gen`

For every chapter description, extract 3–8 key visual nodes depending on chapter length and requested episode size. Each node should become one comic image.

Recommended scene list format:

```text
Chapter 01
01_01 opening_environment
01_02 protagonist_first_reaction
01_03 conflict_appears
01_04 key_action
01_05 chapter_hook
```

Prompt structure for each `img-gen` image:

```text
Create a comic-ready illustration in a consistent [genre] manga/webtoon style.
Use the visual bible: [short visual bible summary].
Chapter: [chapter number and title].
Scene: [specific visual node].
Mood: [emotion].
Composition: [camera angle / foreground / background].
Important objects: [props].
Lighting: [lighting and color].
Text policy: no speech bubbles, no captions, leave negative space for later Chinese narration.
```

Batch generation is preferred when the image-generation tool supports it, but each prompt must remain specific enough to produce a distinct image.

Recommended filenames:

```text
ch01_01_opening_environment.png
ch01_02_protagonist_reaction.png
ch01_03_conflict_appears.png
ch01_04_key_action.png
ch01_05_chapter_hook.png
```

---

### 5. Insert bridging images between adjacent images

After the key images are generated, inspect every adjacent pair. Add bridging images wherever the movement, time passage, emotional logic, or spatial continuity feels abrupt.

Common transition types:

1. **Location transition** — hallway to room, city street to interior, battlefield to refuge
2. **Time transition** — day to night, immediate aftermath to recovery, waiting montage
3. **Action transition** — reaching for a weapon, opening a door, turning a corner, falling, running
4. **Emotion transition** — shock to decision, fear to anger, exhaustion to resolve
5. **Power transition** — visual buildup before magic / technology / supernatural release
6. **Information transition** — discovering a note, reading a screen, noticing a clue
7. **Chapter transition** — final image of one chapter leading into the first image of the next

Bridge prompt template:

```text
Create a new vertical manga/webtoon panel to be inserted between [previous image filename] and [next image filename].
Match the same visual bible and character design.
Previous image shows: [short description].
Next image shows: [short description].
This bridging panel should show: [missing action, time passage, or emotional transition].
Composition: [camera direction and panel focus].
Lighting: [continuity lighting].
Text policy: no speech bubbles, no captions yet, leave negative space for later Chinese narration.
```

Name bridging files with sortable decimals or transition labels:

```text
ch01_02a_bridge_turning_corner.png
ch01_03a_bridge_reaching_for_key.png
ch01_05a_bridge_to_ch02.png
```

---

### 6. Add matching Chinese narration / caption text to every image

Once the final image order is set, write short Chinese captions for each image. Captions should support the image, not explain the whole plot.

Good caption qualities:

- short
- visual
- dramatic
- readable
- one idea per box
- consistent tone across the episode

Caption template:

```text
Image: ch01_01_opening_environment.png
Caption 1: ……
Caption 2: ……
Placement: upper-left / lower-right / empty sky area / dark wall area
```

Example captions:

```text
黑色光芒吞没了房间。
当他再次睁眼，迎接他的只有肮脏的牢房。

病弱的身体连站立都困难。
但在这座工厂里，他连倒下的资格都没有。

三天三夜未眠。
想活下去，就必须先摸清这座地狱的出口。
```

When text rendering quality is critical, prefer generating clean image panels first, then add text later with an image editor, Python/Pillow, Photoshop, Clip Studio Paint, Canva, or comic lettering software. If text must be rendered by `img-gen`, keep captions very short and explicitly request clean readable Chinese narration boxes.

---

### 7. Assemble one complete comic episode

Create a final ordered production list that includes key images, bridging images, captions, and any notes needed for layout.

Recommended output format:

```text
Episode title:
Visual bible:

Chapter 01 video-picture description:
Chapter 01 key image prompts:
Chapter 01 generated image list:
Chapter 01 bridging image prompts:
Chapter 01 captions:

Chapter 02 video-picture description:
...

Final episode order:
01 ch01_01_opening_environment.png — Caption: ……
02 ch01_02_protagonist_reaction.png — Caption: ……
03 ch01_02a_bridge_turning_corner.png — Caption: ……
04 ch01_03_conflict_appears.png — Caption: ……
...
```

The final episode should read as one continuous comic, not as disconnected illustrations.


---

### 8. Generate one comic video episode from the comic content

When the user wants a video version, convert the finished comic episode into a complete comic video episode. Decide the total runtime from the comic content, chapter video-picture descriptions, number of panels, emotional density, action complexity, and narration length.

Runtime rules:

- the final video must be **2–8 minutes**
- choose the shortest runtime that still lets the story read clearly
- calm / dialogue-heavy / atmospheric chapters can use fewer seconds per panel
- action, reveal, horror, emotional climax, or complex world-building panels need more seconds
- reserve time for opening hook, chapter transitions, and ending hook

Suggested runtime estimate:

```text
Total panels: [key images + bridging images]
Narration length: [Chinese characters or spoken-word estimate]
Story density: low / medium / high
Recommended runtime: [2–8 minutes]
Reason: [why this duration fits the comic]
```

Because HyperFrame produces its best result at about one minute, never request one long video directly. Split the episode into minute-level subvideos first, then merge them.

HyperFrame splitting rules:

- split the final runtime into `video_01`, `video_02`, etc.
- each subvideo should target about 60 seconds
- the final subvideo may be shorter or longer only when needed, but should still remain close to one minute
- each subvideo must include a self-contained visual arc: setup, movement, micro-climax, transition
- repeat the same visual bible, character design, aspect ratio, motion style, and caption/narration tone in every subvideo prompt
- use the final frame of one subvideo as continuity guidance for the first frame of the next subvideo when available

Subvideo planning template:

```text
Final comic video title:
Total runtime: [2–8 minutes]
Target subvideos: [N one-minute HyperFrame clips]
Aspect ratio: [9:16 vertical / 16:9 horizontal / user requested]
Motion style: slow cinematic pan, panel-to-panel parallax, subtle character motion, dramatic light movement, comic page transitions.
Audio plan: Chinese narration, optional sound effects, optional background music mood.

Subvideo 01 / 00:00–01:00
Covered comic images: [filenames]
Narration beats: [caption or voiceover lines]
Visual motion: [camera moves, panel reveals, zooms, parallax]
HyperFrame prompt: [one-minute prompt]
End frame / handoff: [visual continuity note]

Subvideo 02 / 01:00–02:00
...
```

HyperFrame prompt structure:

```text
Create a one-minute comic video segment in a consistent [genre] manga/webtoon cinematic style.
Use these comic images as source panels: [ordered filenames].
Use the video-picture description: [chapter or section description].
Visual bible: [short visual bible summary].
Runtime: about 60 seconds.
Motion: [panel reveal, slow push-in, parallax, light movement, character micro-motion, transition style].
Narration / captions: [Chinese text lines in order].
Continuity: starts from [previous handoff] and ends on [next handoff].
Restrictions: preserve panel order, preserve character design, avoid random new scenes, avoid unreadable text, keep the comic-video feeling.
```

Final merge plan:

```text
01 video_01_00-01min.mp4
02 video_02_01-02min.mp4
03 video_03_02-03min.mp4
...
Final output: episode_01_full_comic_video.mp4
Merge note: concatenate subvideos in order, normalize audio loudness, keep transitions smooth, and verify there are no duplicate or missing narration lines.
```

Before final delivery, verify:

- total runtime is between 2 and 8 minutes
- every comic image appears in the intended order or is intentionally skipped
- every subvideo is close to one minute for HyperFrame quality
- narration/captions match the images they accompany
- subvideo handoffs are visually continuous
- final merged video has one clear opening hook and one clear ending hook

---

## Recommended response order

When responding to the user, first confirm or state the selected output mode, then provide results in this order:

0. selected output mode: comic + comic video by default, comic-only when explicitly requested, or video-only when valid comic assets already exist
1. chapter-by-chapter video-picture text descriptions
2. reusable visual bible
3. key image prompts for `img-gen`
4. generated-image filename plan
5. transition / bridging image prompts
6. Chinese captions for every image
7. final complete comic episode order
8. if the selected mode includes video output: 2–8 minute runtime decision, one-minute HyperFrame subvideo prompts, and final merge plan
