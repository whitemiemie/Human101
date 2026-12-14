# EP01 逐镜头分镜与 Google Flow 提示词（v3 风筝顿悟学习 · 12 镜 4 秒版）

> **核心制片铁律（每镜必守）**：
> 1. **锁背景两步法（常驻场景必用）**：先用 Flow **Image** 模式生成首帧静图（确认人物比例、位置与背景 100% 没跑偏）→ 再放进 **Frames to Video → Start Frame** 动起来。
> 2. **单镜头 4 秒 + 最多 1 人开口**：防 2D 线条漂移、防串音。
> 3. **背景微动态**：每镜保留 1～2 个环境小动态（电扇/吊扇转、风筝晃、云飘、热气升）。
> 4. **走路不生成脚步声**：留干净环境音，剪映后期手动卡点。

---

## 第一幕【起】：地下室死磕做风筝 + 背景朋友来了又走 + 背后吐槽（Shot 01–04）

### Shot 01 — Day 1：Tato 在地下室卡壳拼风筝，Tofu 背景路过（4s，无台词）
- **挂载**：`tato-underground.jpeg` + `@tato` + `@tofu`
- **建议**：先出 **Image 首帧** 锁死地下室布局与木桌遮挡，再进 **Start Frame** 动起来！
```text
Generate a 4-second 9:16 vertical 2D flat cartoon video inside the attached underground burrow background (preserve exact earthen arch, wooden ladder, blue sofa, mint standing fan, and round wooden table, ZERO blur).
Scale & Overlap: In the foreground, @tato sits intently behind the round wooden table (tabletop overlaps Tato's lower body), trying to assemble a small unfinished colorful diamond kite made of crossed wooden sticks and pastel paper. In the midground behind Tato, @tofu (1.15x taller) casually walks past holding a plate of kuih, waves briefly, and exits out of frame.
Action: @tato carefully balances two kite sticks together, only for the sticks to suddenly spring apart and flop flat on the table; @tato freezes with tiny furrowed eyebrows and opaque white glasses.
Living Background Motion: The mint standing electric fan blades spin and oscillate gently; tiny ceiling plant roots sway slightly.
Camera: Static eye-level medium shot, 9:16 vertical.
Audio: Soft electric fan hum and a tiny wooden clatter "clack-flop" when the kite sticks fall apart. NO footsteps, no dialogue, no text.
```

### Shot 02 — Day 2–3：昼夜交替时间流逝！Tato 死磕风筝不动（6–8s，无台词）
- **关键操作（防背景跑偏！）**：**不要用 `Video → Ingredients`**（会把整个房间重画！）。直接切到 **`Frames to Video` → 把 Shot 01 的首帧静图放进 `Start Frame`**，时长选 **8s**，直接动画化！
- **昼夜巧思**：不新增挂钟或天窗，直接利用首帧图**左上角原本就开着的圆形木活板门**里的那块天空（蓝天 → 黄昏橘 → 星空月夜 → 蓝天）带动整个地下室平涂色调循环。
```text
Animate from this EXACT Start Frame into an 8-second 9:16 vertical 2D flat cartoon time-lapse video. STRICTLY lock the exact underground burrow room, camera angle, and every piece of existing furniture from the Start Frame (keep the exact round wooden ceiling hatch & ladder on the upper-left, mint standing fan, blue sofa with sleeping cat, cat doodles, pink watering can shelf, rattan basket, Moss's moss-framed tunnel on the lower-right, cat-shaped floor rug, round wooden table with the 3-tier tiffin carrier and cat mug, and red/yellow plastic stools — DO NOT redesign the room, DO NOT add new wall clocks or windows, ZERO blur, 100% flat 2D cel style with #3B2F2F outlines).

Day-to-Night Time-Lapse Cycle (using the EXISTING upper-left round ceiling hatch):
- 0:00–0:02 (Day 1): @tofu holding the kuih plate walks away and exits out of frame, while @tato (opaque off-white round glasses, left-white/right-purple flowers) stays glued behind the round wooden table stubbornly poking the unfinished diamond kite sticks.
- 0:02–0:04 (Sunset → Night 1): The sky visible through the existing round ceiling hatch shifts smoothly from bright daytime blue → warm sunset peach → dark starry night blue with a tiny crescent moon; the entire burrow smoothly shifts into a calm, dim flat pastel night-blue palette. @tato NEVER leaves the table, still hunched over the kite as a few small crumpled pastel paper scraps appear around the table and stools.
- 0:04–0:06 (Day 2): The sky in the round hatch brightens back to sunny daytime blue and the room returns to warm daytime colors. @tato is STILL stuck in the same hunched pose poking the crooked kite sticks, with a few more crumpled paper scraps on the table.
- 0:06–0:08 (Night 2 → Day 3): One quick second shift to starry night blue and back to bright morning light; @tato finally stops, slumps its shoulders with a tiny cartoon sweat drop, and lets out a tired sigh.

Living Background Motion: The mint standing electric fan blades spin quickly in time-lapse rhythm; the sleeping cat on the blue sofa curls gently.
Camera: 100% locked static camera (zero zoom, zero pan), 9:16 vertical.
Audio: Gentle fast time-lapse breeze/fan hum with soft day-to-night chimes and a tiny tired sigh at the end. NO dialogue, no text, no subtitles.
```

### Shot 03 — Kopitiam 背后吐槽 A：Tofu 一脸疑惑发问（4s，Tofu 开口）
- **挂载**：`kopitiam.jpeg` + `@tofu` + `@moss` + Tofu 的 `@Voice`
- **建议**：先出 **Image 首帧** 锁死 Kopitiam 完整地砖、`WELCOME` 镜子和桌面遮挡！
```text
Generate a 4-second 9:16 vertical 2D flat cartoon video inside the attached kopitiam background (preserve exact complete mint-white checkered tiles, red WELCOME mirror, wood counter, ZERO bokeh blur).
Scale & Overlap: @tofu stands firmly on the floor behind the round marble table (tabletop overlaps Tofu's lower body). Tiny @moss (half the height of the kopitiam coffee cup, muted pastel sage-green with #3B2F2F outlines) sits right on the marble tabletop beside the folded newspaper and kuih plate.
Action: @tofu rests its fluffy cheeks on its stubby hands looking genuinely puzzled and curious, tilts its head toward @moss, and speaks using @Voice in a bright, bouncy, cheerful anime-style cartoon voice: "What is Tato even making?"
Living Background Motion: Overhead white ceiling fan blades spin steadily; gentle flat white steam rises from the kopitiam coffee cup.
Camera: Static eye-level medium shot, 9:16 vertical.
Audio: Cozy quiet kopitiam room tone and @tofu's curious upbeat voice. No subtitles, no text.
```

### Shot 04 — Kopitiam 背后吐槽 B：Moss 猫咪先生风毒舌吐槽（4s，Moss 开口）
- **挂载**：`kopitiam.jpeg` + `@moss`（或直接用 Shot 03 的首帧图推进特写！）
```text
Generate a 4-second 9:16 vertical 2D flat cartoon eye-level close-up on the round marble table inside the attached kopitiam background (preserve exact flat 2D cel style, ZERO bokeh blur).
Scale & Style: Tiny @moss sits firmly planted on the marble tabletop next to the thick kopitiam coffee cup and pink-and-green kuih plate, matching the warm #3B2F2F dark-brown outlines and muted pastel sage-moss green.
Action: Tiny @moss narrows its bean-shaped eyes into a deadpan side-eye, waves one tiny stubby paw dismissively with a cheeky grumpy smirk, and speaks in a raspy, cheeky, theatrical middle-aged anime uncle voice—lively brisk pace, snarky playful comic sass (NOT slow, NOT gloomy): "Three days straight. He's lost it."
Living Background Motion: Gentle flat white steam wisps curl up from the coffee cup beside @moss; overhead ceiling fan turns softly in the upper background.
Camera: Static eye-level close-up on the tabletop, 9:16 vertical.
Audio: Quiet kopitiam room tone and @moss's lively gruff comic uncle voice. No subtitles, no text.
```

---

## 第二幕【承】：彻底卡壳，塌成土豆泥（Shot 05–06）

### Shot 05 — 风筝再次散架，Tato 塌成土豆泥（4s，无台词）
- **挂载**：`tato-underground.jpeg` + `@tato`（可同步参考 `tato-state.jpg` 里的土豆泥形态）
```text
Generate a 4-second 9:16 vertical 2D flat cartoon video inside the attached underground burrow background (preserve exact layout, ZERO blur).
Action: Standing on the cream cat-shaped floor rug beside the wooden table covered in messy kite sticks, @tato sighs dramatically and comically melts completely flat into a soft light-brown mashed-potato pancake puddle on the rug, with its round opaque glasses and left-white/right-purple flowers resting neatly on top of the flat puddle.
Living Background Motion: The mint standing electric fan spins gently in the background.
Camera: Static eye-level medium shot, 9:16 vertical.
Audio: A soft cartoonish deflating "pfffft" sigh sound and faint electric fan hum. No dialogue, no text.
```

### Shot 06 — 硬切沙雕石化特写（剪映裁成 2 秒，无台词）
- **挂载**：`tato-meme.jpg`（从 `02-Meme-And-State` 拖入）+ `tato-underground.jpeg`
```text
Generate a 4-second 9:16 vertical 2D flat cartoon smash-cut reaction shot using the attached deadpan meme face of Tato (thin connected round glasses rings framing horizontal white-sclera dot-pupil eyes, prominent L-shaped nose, nasolabial folds, and || blush lines) inside the attached underground burrow background (ZERO blur).
Action: Tato stays completely frozen like a defeated statue in tight close-up for two seconds, then blinks its deadpan eyes once slowly.
Living Background Motion: Only the mint fan blades keep spinning behind frozen Tato for comedic contrast.
Camera: Static tight close-up, 9:16 vertical.
Audio: Complete comedic silence, then one dry blink "plink" sound. No dialogue, no text.
```

---

## 第三幕【转】：Tofu 拍肩 → 顿悟亮灯 → 一次拼好飞上天！（Shot 07–09）

### Shot 07 — Tofu 温柔拍肩安慰（4s，Tofu 开口）
- **挂载**：`tato-underground.jpeg` + `@tato` + `@tofu` + Tofu 的 `@Voice`
- **建议**：先出 **Image 首帧** 锁死身高差（Tofu 高 1.15x）与桌面遮挡！
```text
Generate a 4-second 9:16 vertical 2D flat cartoon video inside the attached underground burrow background (preserve exact layout, ZERO blur).
Scale & Overlap: Both @tofu (left, 1.15x taller) and @tato (right, sitting slumped behind the wooden table with the unfinished kite sticks in front of it) share the exact flat 2D cel style.
Action: @tofu steps up kindly beside slumped @tato, gently pats @tato's shoulder twice with its soft stubby hand with a warm comforting smile, and speaks using @Voice in a warm, gentle, friendly anime-style cartoon voice: "Take a little break?"
Living Background Motion: The mint standing electric fan spins and oscillates gently in the background.
Camera: Static eye-level medium shot, 9:16 vertical.
Audio: Soft cozy burrow room tone, two gentle soft pat sounds, and @tofu's warm voice. No subtitles, no text.
```

### Shot 08 — 顿悟 Aha! 瞬间：土豆电池亮灯，一次拼好风筝！（4s，无台词）
- **挂载**：`tato-underground.jpeg` + `@tato`
```text
Generate a 4-second 9:16 vertical 2D flat cartoon medium close-up of @tato behind the round wooden table inside the attached underground burrow background (ZERO blur).
Action: Right after being patted, @tato freezes in sudden realization—two thin dark-brown cartoon wires pop up between its white and purple flowers, lighting up a bright flat yellow lightbulb above its head with coral-red (#FF7A6B) comic spark lines! Instantly, @tato's eyes shine with excitement as it quickly snaps the two wooden sticks into a clean cross and holds up a finished, colorful pastel diamond kite!
Living Background Motion: The mint electric fan spins behind @tato.
Camera: Static eye-level medium close-up, 9:16 vertical.
Audio: A crisp bright cartoon lightbulb "DING!" chime followed by a quick cheerful "snap-ta-da!" sound. No dialogue, no text.
```

### Shot 09 — 骑楼大街风筝起飞（4s，无台词；后期定格加 `Insight Learning` 便利贴卡）
- **挂载**：`stree-shophouse.jpeg` + `@tato`
```text
Generate a 4-second 9:16 vertical 2D flat cartoon video on the foreground sidewalk of the attached Malaysian shophouse street (preserve exact mint/cream shophouses, parked scooter, sleeping cat, and bright sunny sky, ZERO blur).
Scale & Overlap: @tato stands happily on the foreground sidewalk holding a kite string spool with both stubby hands, looking proudly up toward the sky where the finished colorful pastel diamond kite flies high and steady in the sunny breeze.
Living Background Motion: The colorful diamond kite bobs and dances smoothly in the sunny sky, fluffy white clouds drift slowly, banana leaves sway gently, and the little sidewalk cat twitches its tail.
Camera: Static wide eye-level shot showing both @tato on the sidewalk and the flying kite in the upper sky, 9:16 vertical.
Audio: Cheerful gentle tropical breeze and soft kite string flutter. No dialogue, no text.
```

---

## 第四幕【合】：热血脑补 vs 猫咪先生拆穿（Shot 10–12）

### Shot 10 — Tato 感动泪眼问：“是朋友给了我力量吗？”（4s，Tato 开口）
- **挂载**：`tato-cry.jpg`（从 `02-Meme-And-State` 拖入，情绪爆发露水汪汪大眼！）+ `stree-shophouse.jpeg` + Tato 的 `@Voice`
```text
Generate a 4-second 9:16 vertical 2D flat cartoon medium close-up of Tato (matching the attached crying/emotional character image: huge watery dark-brown eyes with white bubble highlights clearly shining through its round glasses lenses, left white flower, right purple flower, || pink blush lines, no nose) standing on the attached sunny Malaysian shophouse street (ZERO blur).
Action: Holding the kite spool to its chest, Tato trembles happily with shimmering emotional eyes, looks gratefully off-screen toward Tofu, and speaks using @Voice pitched higher into a tiny, soft, squeaky-cute cartoon mascot voice—deeply moved and earnest: "Did... friendship give me power?"
Living Background Motion: Fluffy white clouds drift gently and the kite bobs in the sunny blue sky behind Tato.
Camera: Static eye-level medium close-up, 9:16 vertical.
Audio: Gentle tropical breeze and Tato's tiny, deeply moved squeaky-cute voice. No subtitles, no text.
```

### Shot 11 — Moss 猫咪先生无情拆穿（4s，Moss 开口）
- **挂载**：`stree-shophouse.jpeg` + `@moss`
```text
Generate a 4-second 9:16 vertical 2D flat cartoon close-up of tiny @moss perched lazily on the handlebar/seat of the cute pastel scooter parked on the attached Malaysian shophouse street (preserve exact shophouse street style, warm #3B2F2F outlines, muted pastel sage-moss green, ZERO blur).
Action: Tiny @moss rolls its bean-shaped eyes dramatically with a smug deadpan smirk, waves one stubby little paw dismissively, and speaks in a raspy, cheeky, theatrical middle-aged anime uncle voice—lively brisk pace, dry comedic sass (NOT slow, NOT gloomy): "Nope. Just insight learning."
Living Background Motion: Banana leaves sway lightly and the kite bobs in the sunny sky behind Moss.
Camera: Static eye-level close-up, 9:16 vertical.
Audio: Gentle tropical breeze and @moss's brisk gruff comic uncle voice. No subtitles, no text.
```

### Shot 12 — 温情拥抱收尾（4s，无台词；随后切入片尾横线纸「学生笔记」）
- **挂载**：`stree-shophouse.jpeg` + `@tato` + `@tofu` + `@moss`（建议先出 **Image 首帧** 锁死三人比例！）
```text
Generate a 4-second 9:16 vertical 2D flat cartoon video on the foreground sidewalk of the attached Malaysian shophouse street (preserve exact layout, ZERO blur).
Scale & Overlap: @tofu (1.15x taller) warmly wraps @tato in a big happy squishy hug on the sidewalk while tiny @moss sits perched smugly right on top of @tato's head between the white and purple flowers. High above them, the colorful diamond kite floats peacefully in the sunny sky.
Action: @tofu sways gently while hugging shy smiling @tato; tiny @moss blinks smugly on Tato's head.
Living Background Motion: The diamond kite gently dances in the breezy sky, clouds drift slowly, and banana leaves sway softly.
Camera: Static eye-level medium full shot, 9:16 vertical.
Audio: Warm cheerful tropical breeze and a tiny happy giggle. No dialogue, no text.
```
