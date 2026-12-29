# Google Flow 2D 动画、角色库与固定音色全指南（v4 · `tato-normal` 画风锁定版）

> 提示词正文全部用英文（模型理解最稳定），操作说明用中文。
> 目前你的角色图已全部生成完毕（见 `asserts/characters/`），本文指导你如何在 Google Flow 里建角色库、锁音色、管理场景库，以及开拍每一集。

---

## 0. Google Flow 界面实操解答：Characters vs Library vs Tools

### 1. 创建角色到底去 `Characters` 还是 `Library → Collection`？

**结论：两个地方分工完全不同——「锁角色外貌与声音」必须去左侧导航栏的 `Characters`；`Library` 里的 `Collection` 只是收纳素材用的文件夹！最顺手的组合方式如下：**

#### A. 在左侧 `Characters` 创建 3 个核心主角（用于 `@` 一键召唤 + 锁一致性）
- **路径**：项目左侧导航栏点 **`Characters`** → 点 **`New Character`** → 上传单人参考图 + 填简短描述 → 生成保存。
- **建角避坑铁律**：
  1. **只传单人全身图，绝不传多格拼图！** `moss-normal.jpg` 现在已是单只；以后任何多格设定表（如 `moss-expression.jpg`）都要先裁成单只再传，否则视频里会同时冒出多只角色。
  2. **不要把「日常无鼻脸」和「L 鼻沙雕脸」塞进同一个 Character 里！** 一个 Character 是为了让 AI 锁定一套固定五官；把没鼻子和有大鼻子的图混在一起会让 AI 精神分裂。
  3. **推荐建立的 Characters 清单**：
     - `@Tato`：传 `日常资产/tato-normal.jpg`
     - `@Tofu`：传 `日常资产/tofu-normal.jpg`
     - `@Moss`：传 `日常资产/moss-normal.jpg`（已是单只）
     - *(可选)* 如果沙雕硬切镜头用得极频繁，也可以单独建 `@Tato_Meme`、`@Tofu_Meme`、`@Moss_Meme`；如果每集只出现一两次，不用建进 Characters，放进下面的 Collection 随拖随用即可。

#### B. 在 `Library` 建立 3 个 `Collections`（当素材收纳夹用）
- **路径**：项目右上角点 **`Add → Create Collection`**（或直接把一张素材卡片叠拖到另一张上面自动建夹）。`Library` 支持自然语言搜图，分类归档后找分镜素材极快。
- **推荐建这 3 个 Collection**：
  1. `01-Cast-And-NPCs`：放 `npc-base.jpg`、`npc-bell.jpg` 等单集配角图；
  2. `02-Meme-And-States`：放 `tato-meme.jpg`、`tofu-meme.jpg`、`moss-meme.jpg`、`npc-meme.jpg`、`tato-cry.jpg`（拍反差特写镜头时，直接从这里拖一张进 `Ingredients`）；
  3. `03-Scenes`：放第 3 节的常驻空场景图（目前 8 张：`tato-underground`、`tato-house-exterior`、`tofu-stilt-house`、`street-shophouse`、`kopitiam`、`sundry-shop`、`hotpot-onsen`、`white-cliffs`），以及 `asserts/scene/机位/` 里的裁切图与反打图。

---

### 2. `Tools` 下面的 `Community / Templates` 有什么可以用的？

Flow 里的 **`Tools`** 是用自然语言封装的**内置 AI 微工具（Mini-Apps）**——`Templates` 是官方与合作艺术家的预置工具模板，`Community` 是社区创作者分享的工具（可以点进去直接使用或 Fork 改造）。

- **非常适合《Human 101》拿来提效的 3 类工具**：
  1. **字幕、竖屏裁切与封面排版工具**（例如官方模板里的 *CaptionCast* 字幕工具、*ThumbnailForge* 封面工具，或社区里的 `9:16` 裁切/标题卡工具）：适合视频导出后快速加短句英文字幕、做单集封面。
  2. **环境音效与配乐氛围工具**（例如 *Mondo Sónico* 或 SFX 音效匹配工具）：给没有台词的纯动作镜头（如澡堂冒热气、沙雕脸硬切死寂后的音效）补声音细节。
  3. **高阶省力玩法——自己用一句话建一个私人专属 Tool！**
     如果你有 Pro / Ultra 订阅，可以在 `Tools` 里用自然语言新建一个小工具：*"把输入的道具名称配合固定的 `tato-normal.jpg` 纯平涂 2D 手绘风格词，一键生成淡蓝底 `#DCEBF5` 的 2D 道具或头戴机制帽的 NPC"*。建好后每集加新道具（蛋糕、日历、灯泡）只需填一个词，不用每次复制长提示词！
- **千万别踩的 1 个坑**：
  - **不要用 `Community / Templates` 里的光影滤镜、电影感调色、3D 质感或复杂运镜模板去跑你的角色正片镜头！** 你的核心辨识度就是 `tato-normal.jpg` 那种干干净净、零阴影零渐变的纯平面手绘 2D 风，套社区渲染模板会把角色重新染上立体阴影甚至 3D 塑料感。正片镜头直接在标准提示框用 `Video → Ingredients` 最干净！

---

### 3. 在 Flow 里为角色「绑定固定音色」（Voices）与切沙雕脸

1. **锁音色路径**：
   - 在项目底部提示框，点击**模型名称** → 选 **Omni Flash**（官方支持多模态 Ingredients + Voices 锁音色的主力模型）→ 选 **Video → Ingredients** → 点击输入框下方的 **Add (+)** → 选 **Voices**。
   - 悬停点 **Play** 试听 10 秒样音，为三人挑定专属音色（Tato 小孩音、Moss 沙哑疲惫大叔音、Tofu 活力年轻音）。
   - **防串音铁律**：**一个 8 秒镜头只让一个角色开口、只挂一个 `@Voice`**，台词放在英文双引号 `"..."` 内且不超过 8 个词。多人对话拆成单人正反打镜头剪辑拼接。
2. **切沙雕脸的两种做法**：
   - **硬切特写（90% 推荐）**：前镜头用 `@Tato` 演日常 → 下镜头切近景特写，把 `Ingredients` 换成单张 `tato-meme.jpg`，让它定格 2 秒慢眨一下死鱼眼。
   - **同镜头石化变脸（Frames to Video）**：先在 `Image` 模式出同背景同姿势的两张静态图（首帧日常脸、尾帧沙雕脸），切到 **Frames to Video** 放入 Start Frame 和 End Frame 自动生成变脸过渡。

---

## 1. v4.1 通用视觉风格前缀（严格对齐 `tato-normal.jpg` 纯平涂 + 彻底洗光影白名单版）

```text
Pure flat 2D hand-drawn cartoon animation strictly matching the clean flat cel-color style of tato-normal.jpg: rounded medium-thick dark-brown outlines (#3B2F2F), 100% solid uniform flat pastel color fills, even flat daytime lighting with ZERO shading, ZERO cast shadows, ZERO ambient occlusion, ZERO gradients, ZERO airbrushed blush glow, ZERO rim light, and ZERO glossy specular highlights anywhere on bodies, props, floors, or walls—the ONLY white highlights allowed in the entire frame are the tiny white bubble catchlight dots inside characters' dark eyes. Crisp flat 2D outlines in background, NO bokeh blur. Characters have big round heads on small 2-head-tall stubby bodies, no noses in normal mode, clean flat pink line marks. No on-screen text, no subtitles, no letters, no watermark.
```

---

## 2. v4.1 角色速查锚点词 & 嗓音锚点

- **Tato（日常态，召唤 `@Tato`）**：
  `Tato (the chubby flat warm light-brown creature with a white five-petal flower on the upper-left of its head and a purple five-petal flower on the upper-right as seen from the front, opaque off-white round glasses hiding its eyes, two flat pink || blush lines, and no nose)`
- **Tato（哭脸露眼态，拖入 `tato-cry.jpg`）**：
  `Tato (the chubby flat light-brown creature with left-white and right-purple flowers as seen from the front, huge watery dark-brown eyes with white bubble highlights clearly visible inside its round glasses lenses, teardrops, || blush lines, and no nose)`
- **Tofu（日常态，召唤 `@Tofu`）**：
  `Tofu (the flat creamy-white creature slightly taller than Tato, with small nub ears, an upper-right wavy line on its head, fluffy fur tufts on both lower cheeks, huge round watery dark eyes with white bubble highlights, flat pink // cheek marks, and no nose)`
- **Moss（日常态，召唤单只 `@Moss`）**：
  `Moss (the tiny flat green fluffy moss-ball creature with two thin round-capped green spore stalks on top, tiny side nub ears, wide curved bean-shaped watery dark eyes, two dark lower-cheek dimple dots, and no nose)`
- **沙雕态后缀（拖入对应 `*-meme.jpg` 时用）**：
  `wearing the flat 2D deadpan gag face with horizontal white-sclera dot-pupil eyes, a prominent vertical L-shaped nose, and diagonal nasolabial fold lines`
- **NPC（拖入 `npc-base.jpg` 或 `npc-bell.jpg`）**：
  `the smooth-headed flat pale cream-grey creature with simple centered solid black dot eyes and no nose [wearing an upside-down yellow-gold handbell on its head like a beanie hat]`

### 固定嗓音文本锚点（视频生成必带 + 禁 BGM/脚步声）

- **Tato**：`tiny, soft, squeaky-cute cartoon mascot voice—very gentle, shy, soft-spoken`
- **Moss**：`deep, gravelly, raspy middle-aged anime uncle voice (consistent low baritone pitch, lively brisk comic pace, cheeky playful deadpan sass—NEVER high-pitched, NEVER childlike, NEVER slow, NEVER gloomy)`
- **Tofu**：`bright, bouncy, cheerful anime-style cartoon voice—warm, upbeat, slightly fast-talking`
- **视频音频通用尾缀**：`Clean dry dialogue audio only, no background music, no footsteps, no subtitles.`

---

## 2.5 Google Flow 角色信息直填版（Character Info + Project Memory）

> **用法**：点左侧 **`Characters`** → 点进每个角色 → 把下面对应的整段英文粘贴进它的 **Character Info / Description** 里保存。
> 顺手也可以把最后那段 **Project Memory** 贴进右侧 **`Agent settings → Memory → + Add new`**，以后在 Agent 对话框里做任何镜头都会自动记住整部剧的画风、洗光影白名单和空间连贯性！

### `@tato` Character Info（直接复制填入）
```text
Name: Tato (Hotpot Tribe, main protagonist).
Visual Design (100% Flat 2D): A chubby 2-head-tall warm light-brown potato creature (#E3C9A0) with rounded medium-thick dark-brown outlines (#3B2F2F), 100% solid flat color fills, ZERO shading, ZERO gradients, ZERO body highlights, and no animal ears. Two five-petal potato flowers with yellow centers grow directly from the upper sides of its head like hair: seen from the front, the LEFT flower is white (#FFFFFF) and the RIGHT flower is purple (#9B7EDE); the white flower grows on Tato's own right side, so from behind the purple flower is on the left and the white one on the right; no headband. Compact face slightly below vertical center with NO nose: thick round dark-brown glasses with opaque off-white lenses hiding its eyes normally, tiny expressive eyebrows above the frames, a tiny flat mouth tucked between the bottom rims, and two flat pink vertical blush lines (||) under the outer edges. Only during intense emotion (crying, moved, shocked) do huge watery dark eyes with white bubble highlights shine through the lenses.
Personality & Quirks: Looks deadpan or serious on the outside, actually very shy, gentle, sensitive, and hard-working for friends and the community; struggles to express feelings aloud, talks more and gets funny only around best friends Tofu and Moss. Loves cats, gardening flowers, eating sweet kuih, and sunbathing, though often hangs out in its cool underground burrow to escape the tropical heat.
Voice & Movement: Tiny, soft, squeaky-cute cartoon mascot voice—very gentle, shy, soft-spoken, short quiet sentences. Small hesitant bouncy steps, fidgets with stubby hands.
```

### `@tofu` Character Info（直接复制填入）
```text
Name: Tofu (Hotpot Tribe, warm-hearted best friend).
Visual Design (100% Flat 2D): A cute creamy-white (#FBF6EA) soft tofu creature slightly taller than Tato (about 1.15x), 2-head-tall proportions with rounded medium-thick dark-brown outlines (#3B2F2F), 100% solid flat fills, ZERO shading, ZERO gradients, ZERO body highlights. Two small pointed-round nub ears on top, one irregular wavy hand-drawn line on the upper-right crown suggesting a subtle tofu edge, and 2-3 soft fluffy fur tufts on both lower cheeks. Compact face slightly below vertical center with NO nose: huge round watery dark-brown eyes filled with one large white highlight and 2-3 tiny white bubble highlights plus curved lower-eyelid lines, a tiny expressive mouth between the lower edges of the eyes, and flat pink diagonal cheek marks (//) under the outer corners.
Personality & Quirks: Soft-bodied and cannot lift heavy things, so helps neighbors through kindness and company. Warm, friendly, clever, and fiercely loyal; occasionally gets overly enthusiastic and talks too fast around quiet Tato, then notices, sincerely apologizes, and listens patiently. Dislikes hot weather (hangs out in Tato's cool underground burrow) but loves soaking in warm hotpot-tribe spa pools. Lives in a Malaysian wooden stilt house.
Voice & Movement: Bright, bouncy, cheerful anime-style cartoon voice—warm, upbeat, energetic, slightly fast-talking. Bouncy, soft, expressive gestures with a gentle squishy wobble.
```

### `@moss` Character Info（直接复制填入）
```text
Name: Moss (Hotpot Tribe / Plant neighbor, deadpan comic relief & most loyal friend).
Visual Design (100% Flat 2D): A tiny round fluffy moss-green moss-ball sprite (#74A857 with lighter green tufts #8DB96A), about one-third of Tato's height (small enough to sit on Tato's head between the two flowers, or half the height of a 3-tier tiffin carrier), with rounded medium-thick warm dark-brown outlines (#3B2F2F), 100% solid flat fills, ZERO shading, ZERO gradients, ZERO body highlights. Fluffy jagged contour, two thin green spore stalks with round caps on top, two tiny nub ears on the upper sides, and tiny stubby hands and feet. Compact face with NO nose: wide horizontal curved bean-shaped watery dark eyes with white bubble highlights, a tiny cheeky "w" or smirk mouth, and two small dark dimple dots symmetrically on the lower outer cheeks.
Personality & Quirks: Lazy, unbothered, mildly deadpan "barely alive" vibe on the surface, yet secretly the most loyal friend in the trio. Sharp-tongued, hilariously sarcastic, and goofy; no single specialty, but knows a little of everything and squeezes in to help wherever needed because of its tiny size. Dislikes tropical heat (wilts slightly when too hot, puffs back up with water). Lives in a tiny cozy damp soil burrow under a metal mailbox next door to Tato, often popping through the tunnel to interrupt Tato's gloomy moods.
Voice & Movement: Deep, gravelly, raspy middle-aged anime uncle voice (consistent low baritone pitch, lively brisk comic pace, cheeky playful grumpy-cute sass—NEVER high-pitched, NEVER childlike, NEVER slow or gloomy). Expressive tiny posture shifts, smug side-eyes, lively little gestures.
```

### Project Memory（粘贴到 `Agent settings → Memory → + Add new`）
```text
Project Style, Perspective & World Rules (Human 101):
1. Unified 100% Flat 2D Cel Style & Highlight Whitelist: Always maintain 100% pure flat 2D hand-drawn Chiikawa-style cartoon animation matching tato-normal: rounded medium-thick warm dark-brown outlines (#3B2F2F), solid uniform flat pastel fills, even flat lighting, ZERO shading, ZERO cast shadows, ZERO rim light, ZERO gradients, ZERO 3D lighting, ZERO photographic bokeh blur. The ONLY white highlights allowed in the entire frame are the small white catchlight dots inside characters' dark eyes. Characters and background must share the exact same flat 2D cel look and harmonious pastel saturation. Default vertical 9:16 aspect ratio.
2. Depth, Scale & Spatial Continuity Rules (CRITICAL):
   - Relative Size: Tofu is ~1.15x TALLER than Tato; Moss is TINY (~1/3 of Tato's height, about half the height of a 3-tier tiffin carrier). Always scale characters realistically to nearby furniture/props.
   - Linear Perspective & Grounding: Match camera eye-level to the background horizon; plant characters' feet firmly on the floor/tabletop plane.
   - Overlap & Spatial Continuity: Respect foreground/midground occlusion and NEVER teleport props or vehicles across the street/room between consecutive shots of the same scene.
   - Atmospheric Perspective: Create depth using slightly lower-contrast, softer-pastel distant backgrounds—NEVER blurry out-of-focus bokeh.
   - Motion Parallax: Keep static camera by default; keep background clouds and props virtually static throughout each 8-second clip.
3. Living Background Motion & Consistency: Keep the attached background layout faithful without redesigning furniture (always use Image → Start Frame for key shots). Always add 1-2 subtle ambient background motions so scenes feel alive (e.g., spinning ceiling/standing fan, rising hot coffee steam, gently swaying banana leaves). Skies are one flat solid light blue (#9FD2F3) with pure white clouds that have a complete dark-brown outline; NEVER add kites.
4. Character Face & Audio Rule: Normal mode has NO noses and compact features (Tato's opaque white glasses hide its eyes normally unless intense emotion). Only use deadpan L-shaped nose gag faces when explicitly attaching a *-meme asset. Max 1 speaking character per clip; clean dry dialogue audio only (no background music, no footsteps); no subtitles or on-screen text.
5. World Setting: Sunny, peaceful, moneyless Malaysian/Southeast Asian utopian island ("Neutral Island") with shophouses, kopitiam, sundry shops, stilt houses, and cozy underground burrows.
6. Camera, Axis & Facing Continuity: Generate every clip with a static camera (no zoom, no pan; push-ins are added later in editing). Within one scene keep each character on the same side of the frame across consecutive shots (180-degree rule) and keep their looking direction consistent. Close-ups reuse the same background as the scene's master wide shot. Tato's white flower grows on its own right side: front view = white on the viewer's left; facing screen-right = white flower in front; facing screen-left = purple flower in front; back view = purple on the viewer's left, white on the viewer's right. Never mirror Tato.
```

---

## 3. 场景库：「中性岛」吉伊卡哇极简南洋空场景（8 张已生成 + 新场景模板）

> **当前状态（2026-12-29 核对）**：下面 8 张都已生成并存在 `asserts/scene/`：
> - 2026-12-29：8 张母版全部是 1530×2720，天空、云朵、影子已统一，风筝已去掉。
> - 新场景清单（稻田 kampung、mamak、新村、长屋等）见 `bible/world.md` 第 4 节「待做场景」，用本节末尾的「新场景万能模板」生成。

> **⚠️ 极简提取铁律（把复杂南洋实景翻译成吉伊卡哇式极简 2D）**：
> 1. **永远只挂 `日常资产/tato-normal.jpg` 当画风参考图**，**不要直接把 `asserts/scene/参考图/` 里的复杂实景照片喂进生图**（否则 AI 会把密密麻麻的花砖、电线、货架、木雕全部画进去，瞬间毁掉极简感）。
> 2. **70% 大面积纯色留白 + 每张图只保留 1～2 个最具大马灵魂的标志符号**：懂马来西亚的人一眼会心一笑，不懂的人只觉得清爽可爱不突兀。
> 3. **100% 纯平涂零阴影 + 无任何文字招牌**，画幅统一选 **9:16 竖屏**，跑完存到本地 `asserts/scene/` 并放进 Flow 的 `03-Scenes` Collection。

### 母版统一修图（2026-12-29 · 在 Flow 打开该图 → 编辑 → 贴 prompt → 下载 2K）

> 标准见 `bible/visual-style.md`「天空与云朵统一标准」。`tato-underground` 已修好；`white-cliffs` 是云朵标准图，不用改。

- [x] `tato-house-exterior.jpg`（EP01）
```text
Edit this exact image. Remove the kite and its string completely. Make the whole sky one flat solid light blue (#9FD2F3) with no gradient. Keep the sun and both clouds unchanged. Remove all cast shadows and shading on the house, roof, flower pots, mailbox and grass. Keep everything else exactly the same: composition, objects, positions, colors and outlines. 100% flat 2D fills, no gradients, no shadows, no new objects, no text.
```

- [x] `kopitiam.jpeg`（EP02）
```text
Edit this exact image. Remove all cast shadows and shading under the tables, stools, chairs, counter, sign and ceiling fan, and on the walls. Replace them with the flat solid color of the surface. Keep the WELCOME lettering exactly as it is. Keep everything else exactly the same: composition, objects, positions, colors and outlines. 100% flat 2D fills, no gradients, no shadows, no new objects, no text.
```

- [x] `street-shophouse.jpeg`（EP03）
```text
Edit this exact image. Remove the kite and its string completely. Make the whole sky one flat solid light blue (#9FD2F3) with no gradient. Keep the sun, both clouds, the scooter and the sleeping cat unchanged. Remove all cast shadows and shading under the arches, on the walls and on the pavement. Keep everything else exactly the same: composition, objects, positions, colors and outlines. 100% flat 2D fills, no gradients, no shadows, no new objects, no text.
```

- [x] `sundry-shop.jpeg`（EP04）
```text
Edit this exact image. Make the whole sky one flat solid light blue (#9FD2F3) with no gradient. Redraw both clouds in the same places: pure flat white with a complete dark-brown outline (#3B2F2F) around the entire edge including the bottom, plus one small curved line inside. Remove all cast shadows and shading under the awning, inside the shop, and under the gumball machines, toy car, crate and plant pots. Keep everything else exactly the same: composition, objects, positions, colors and outlines. 100% flat 2D fills, no gradients, no shadows, no new objects, no text.
```

- [x] `hotpot-onsen.jpg`（EP07）
```text
Edit this exact image. Make the whole sky one flat solid light blue (#9FD2F3) with no gradient. Redraw both clouds in the same places: pure flat white with a complete dark-brown outline (#3B2F2F) around the entire edge including the bottom, plus one small curved line inside. Keep the small steam puffs. Remove the white shine marks on the water and all cast shadows and shading on the pool, rocks, fence, leaves, stool, bucket and ground. Keep everything else exactly the same: composition, objects, positions, colors and outlines. 100% flat 2D fills, no gradients, no shadows, no new objects, no text.
```

- [x] `tofu-stilt-house.jpg`（用到时）
```text
Edit this exact image. Remove the kite and its string completely. Make the whole sky one flat solid light blue (#9FD2F3) with no gradient. Remove the pale band below the clouds. Redraw both clouds in the same places: pure flat white with a complete dark-brown outline (#3B2F2F) around the entire edge including the bottom, plus one small curved line inside. Keep the sun unchanged. Remove all cast shadows and shading on the house and on the sand under it. Keep everything else exactly the same: composition, objects, positions, colors and outlines. 100% flat 2D fills, no gradients, no shadows, no new objects, no text.
```

### 场景 1：中性岛商区骑楼街道（`street-shophouse.jpg` · 核心外景）

- **上传参考图**：`日常资产/tato-normal.jpg`
- **提取重点**：留「薄荷绿/米白骑楼圆拱 + 蓝色简约百叶窗 + 1 辆小摩托 + 极简 4 叶香蕉树」；丢「电线、斑驳墙皮、招牌字、满地花砖」。

```text
Use the attached image ONLY as the exact 2D line-art and 100% flat solid coloring style reference (same medium-thick rounded #3B2F2F dark-brown outlines, completely flat solid pastel fills, ZERO shading, ZERO gradients, ZERO 3D lighting) — do NOT include the character anywhere in this image.

Empty background scene only, NO characters, vertical 9:16 aspect ratio, ultra-minimalist Chiikawa-style cozy picture-book layout with 70% clean open breathing space. A sunny quiet Southeast Asian Malaysian shophouse street on a peaceful island: two simple rounded pastel-mint and cream shophouse arches along the back with clean flat pastel-blue wooden shutters, one tiny cute simplified scooter parked beside a pillar, and a minimalist tropical banana plant with only 4 big flat green leaves on the side. Wide clean flat light-grey pavement in the lower foreground leaving plenty of empty room for characters to walk, and a cheerful bright sunny tropical sky (#9AD0F5) filling the upper third with big fluffy hand-drawn flat white cumulus clouds (soft rounded dark-brown outlines) and a small warm-yellow sun peeking behind a cloud. Extremely simple rounded shapes, zero clutter, zero electric wires, zero wall textures, absolutely no text, no letters, no signs.
```

### 场景 2：南洋传统茶室 Kopitiam（`kopitiam.jpg` · 日常高频据点）

- **上传参考图**：`日常资产/tato-normal.jpg`
- **提取重点**：留「三叶白吊扇 + 带红色粗体 **WELCOME** 字样的大木框墙镜 + **铺满全地面的浅薄荷蓝白棋盘小方砖** + 矮白瓷砖墙裙 + 后方简约木柜台与玻璃糕点柜 + 白大理石圆桌配红/蓝矮塑料凳（桌上放厚瓷杯、娘惹糕、折好的报纸和一副眼镜）」；丢「杂乱电线、密麻菜单价目表、立体阴影」。

```text
Use the attached image ONLY as the exact 2D line-art and 100% flat solid coloring style reference (same medium-thick rounded #3B2F2F dark-brown outlines, completely flat solid pastel fills, ZERO shading, ZERO gradients, ZERO 3D lighting) — do NOT include the character anywhere in this image.

Empty background scene only, NO characters, vertical 9:16 aspect ratio, cozy Chiikawa-style 2D picture-book interior with clean, inviting lived-in Malaysian Kopitiam charm (balanced detail without visual clutter). A traditional Malaysian Kopitiam coffee shop interior:
- Floor: a COMPLETE, continuous, neat grid of flat pale-mint and off-white checkered square floor tiles covering the ENTIRE floor seamlessly from edge to edge (soft low-contrast pastel colors so it feels airy and tidy, leaving open floor space in the lower foreground for characters to stand).
- Walls & Ceiling: clean flat cream-white upper wall with a neat pale-white tiled lower half-wall wainscoting, a simple white three-blade ceiling fan hanging near the top center, and one large classic dark-wood framed rectangular mirror mounted on the back wall featuring bold red retro block lettering "WELCOME" printed cleanly across the upper part of the mirror glass.
- Furniture & Background: a cozy simple warm-wood drink counter and a small glass kuih display case tucked along the left back wall, plus a second small round table with a stool further back for depth.
- Foreground Table & Props: in the mid-foreground stands a classic round white marble kopitiam table with two cute flat pastel-red and pastel-blue low plastic stools; neatly arranged on the table are one thick vintage kopitiam coffee cup and saucer, a small saucer with two flat pink-and-green layered kuih squares, a neatly folded blank newspaper (simple flat lines, no tiny unreadable text), and a pair of small round reading glasses resting beside the newspaper.

Keep the upper third reasonably clean for future note cards. 100% flat solid pastel colors, clean rounded dark-brown hand-drawn outlines, ZERO shadows, ZERO gradients, no other text besides "WELCOME" on the mirror.
```

### 场景 3：Tato 家的地下避暑小窝（`tato-underground.jpg` · 三人避暑主据点）

- **上传参考图**：`日常资产/tato-normal.jpg`
- **提取重点**：留「圆拱土洞地下室 + 天花板垂下的可爱小树根与通往地面的木梯活板门 + 满满的 Tato 个人爱好（猫脸地毯/猫耳抱枕/小猫挂画、种花小架子与洒水壶、桌上的三层马卡龙铁饭盒与娘惹糕）+ 大马居家风（低矮沙发、彩色塑料凳、复古小电扇、藤编小篮）+ 右侧长满绿苔藓的邻居 Moss 迷你拱门通道」；丢「阴暗泥土噪点、复杂阴影、杂乱文字」。

```text
Use the attached image ONLY as the exact 2D line-art and 100% flat solid coloring style reference (same medium-thick rounded #3B2F2F dark-brown outlines, completely flat solid pastel fills, ZERO shading, ZERO gradients, ZERO 3D lighting) — do NOT include the character anywhere in this image.

Empty background scene only, NO characters, vertical 9:16 aspect ratio, cozy Chiikawa-style 2D picture-book interior with rich storybook charm and clean uncluttered flat shapes. Tato's cool underground burrow living room beneath a Malaysian house:
- Underground Burrow Structure: smooth rounded arched earthen burrow walls and ceiling in warm flat pastel beige and soft clay-brown tones (100% flat solid fills, no gritty texture), with a few cute delicate plant roots hanging gently from the top ceiling soil (from the garden above). On the upper-left side, a simple wooden ladder leads up to a small round wooden ceiling hatch to the surface.
- Cozy Malaysian & Tato Details: against the back wall sits a cozy low muted-blue sofa decorated with a cute cat-ear shaped cushion and a small cat plushie; above it hang two cute framed simple cat doodles and a tiny wooden shelf holding potted little flowers and a pastel watering can. Beside the sofa stands a cute retro pastel-mint standing desk fan and a woven rattan basket.
- Center Table & Seating: a low round wooden table with two colorful flat pastel-red and pastel-yellow Malaysian plastic stools tucked nearby; on the table sit a cute 3-tier pastel tiffin carrier (tingkat), a small saucer with pink-and-green layered kuih, and a tiny cat-shaped mug.
- Neighbor Moss's Tunnel: on the lower-right earthen wall is a charming tiny rounded arched tunnel doorway framed by lush flat green moss tufts and two tiny mushrooms (neighbor Moss's secret entrance).
- Foreground Floor: a cute flat cream cat-shaped round woven rug in the lower foreground leaving plenty of clean open space for characters to sit and hang out.

100% flat solid pastel colors, clean rounded #3B2F2F dark-brown hand-drawn outlines, ZERO cast shadows, ZERO gradients, ZERO text, no letters.
```

### 场景 4：Tato 地上红砖红瓦屋 & 邻居 Moss 的铁皮信箱（`tato-house-exterior.jpg` · 生活区外景）

- **上传参考图**：`日常资产/tato-normal.jpg`
- **提取重点**：留「圆润极简马来西亚红砖小红瓦屋 + 门口两盆小花 + 门边一根立柱**铁皮信箱**（底座草丛湿土即 Moss 入口）」；丢「密麻砖缝、复杂瓦片、栅栏铁丝网」。

```text
Use the attached image ONLY as the exact 2D line-art and 100% flat solid coloring style reference (same medium-thick rounded #3B2F2F dark-brown outlines, completely flat solid pastel fills, ZERO shading, ZERO gradients, ZERO 3D lighting) — do NOT include the character anywhere in this image.

Empty background scene only, NO characters, vertical 9:16 aspect ratio, ultra-minimalist Chiikawa-style cozy exterior with 70% clean open breathing space. A cute Malaysian-inspired small cottage in a sunny neighborhood: a simple rounded warm terracotta-red brick house (pure flat solid terracotta color with only 3 or 4 tiny hand-drawn brick dashes, not a busy brick grid) topped with a smooth flat red-tiled pitched roof, a tiny wooden door, and two small potted flowers outside. Standing in the grassy patch on the right side is one simple retro metal mailbox on a slim post, with a tiny cozy patch of soft green moss and two tiny arched wire loops tucked underneath its base. Wide open flat path in the lower foreground and a bright sunny Malaysian sky (#9AD0F5) in the upper third featuring big fluffy rounded flat white cumulus clouds, a cheerful simplified warm-yellow sun peeking behind a cloud, and two tiny distant birds. Zero text, no house numbers, no letters.
```

### 场景 5：Tofu 的马来高脚屋（`tofu-stilt-house.jpg` · 生活区标志建筑）

- **上传参考图**：`日常资产/tato-normal.jpg`
- **提取重点**：留「架空木支柱 + 红瓦尖顶 + 对称弧形白小台阶 + 屋旁几片大芭蕉叶」；丢「繁复木雕镂空、浓密热带丛林」。

```text
Use the attached image ONLY as the exact 2D line-art and 100% flat solid coloring style reference (same medium-thick rounded #3B2F2F dark-brown outlines, completely flat solid pastel fills, ZERO shading, ZERO gradients, ZERO 3D lighting) — do NOT include the character anywhere in this image.

Empty background scene only, NO characters, vertical 9:16 aspect ratio, ultra-minimalist Chiikawa-style cozy exterior with 70% clean open breathing space. A cute simplified traditional Malaysian wooden stilt house (kampung house): a warm flat light-brown wooden house elevated on four clean straight wooden stilts, topped with a simple flat terracotta-red pitched roof, and a charming symmetrical curved white-step front staircase leading up to a small porch. Flanked by just 3 or 4 big flat green tropical banana leaves on the sides, with wide open flat sandy-cream yard space in the lower foreground and a vibrant cheerful tropical sky (#9AD0F5) in the upper third filled with big puffy hand-drawn flat white cumulus clouds. Ultra-clean rounded shapes, zero intricate carvings, zero clutter, no text.
```

### 场景 6：复古杂货铺门口（`sundry-shop.jpg` · 商区打卡点）

- **上传参考图**：`日常资产/tato-normal.jpg`
- **提取重点**：留「怀旧遮阳篷门面 + 天花板垂下的**橙红色塑料收银/交换吊桶** + 店内整齐排列的**复古方形带窗饼干铁桶与透明玻璃零食罐** + 门楣垂挂的一串彩色小零食袋 + 门口左侧双层**明黄/粉色方形怀旧扭蛋机** + 右侧圆滚滚的**复古小摇摇车**与一小箱水果」；丢「杂乱价格签、密麻品牌字、脏旧杂物、立体阴影」。

```text
Use the attached image ONLY as the exact 2D line-art and 100% flat solid coloring style reference (same medium-thick rounded #3B2F2F dark-brown outlines, completely flat solid pastel fills, ZERO shading, ZERO gradients, ZERO 3D lighting) — do NOT include the character anywhere in this image.

Empty background scene only, NO characters, vertical 9:16 aspect ratio, cozy Chiikawa-style 2D picture-book illustration with rich, joyful nostalgic Malaysian sundry shop (Kedai Runcit) charm and clean uncluttered flat shapes:
- Storefront & Awning: a charming open-front traditional Malaysian neighborhood sundry shop with a cute flat pastel-mint and cream striped awning overhead, a clean uncluttered upper wall above the awning, and a small string of colorful flat pastel mini snack pouches hanging neatly along the top of the open doorway (simple geometric shapes, zero text).
- Inside the Shop: warm wooden shelves neatly lined with iconic retro square metal biscuit tins (pastel yellow, sage green, soft coral, with little square front windows showing flat biscuit shapes) and a row of round clear glass snack jars with pastel lids along the wooden counter. Hanging prominently from the ceiling above the counter on a thin vertical string is an iconic cheerful bright-orange plastic shop bucket (Malaysian hanging cash/exchange bucket).
- Outside Doorway Highlights: stacked neatly on the left side of the entrance are two classic Malaysian retro square gachapon capsule machines (bright yellow and pastel pink, stacked on a slim black stand, filled with colorful flat pastel capsule balls). On the right side of the entrance sits a super cute, chubby pastel-blue retro kiddie rocking ride car (摇摇车) next to a small wooden crate of flat bright-orange mangoes/oranges.
- Foreground: wide clean flat light-grey five-foot-way sidewalk pavement in the lower foreground leaving plenty of open space for characters to stand and browse.

100% flat solid pastel colors, clean rounded #3B2F2F dark-brown hand-drawn outlines, ZERO cast shadows, ZERO gradients, ZERO text, no labels, no prices, no letters.
```

### 场景 7：火锅族露天温水泡汤池（`hotpot-onsen.jpg` · 跨族聚会据点）

- **上传参考图**：`日常资产/tato-normal.jpg`
- **提取重点**：留「大圆浅木/浅石露天温水池 + 平涂小白水汽 + 池边两片热带绿叶 + 淡蓝天空」；严禁画成金属烹饪锅。

```text
Use the attached image ONLY as the exact 2D line-art and 100% flat solid coloring style reference (same medium-thick rounded #3B2F2F dark-brown outlines, completely flat solid pastel fills, ZERO shading, ZERO gradients, ZERO 3D lighting) — do NOT include the character anywhere in this image.

Empty background scene only, NO characters, vertical 9:16 aspect ratio, ultra-minimalist Chiikawa-style outdoor scene with 70% clean open breathing space. A cozy peaceful outdoor tropical warm-water soaking pool for cute creatures to relax together: a large round smooth light-wood and pale-stone soaking tub set into the lower half, filled with calm flat pale-aqua warm water, with two or three tiny flat white cloud-like steam puffs rising gently. A small wooden stool beside the pool, 3 big flat green tropical leaves peeking from the side fence, and a bright sunny tropical sky (#9AD0F5) in the upper third with big fluffy rounded flat white cumulus clouds drifting lazily overhead. Must clearly look like a relaxing outdoor spa pool, NEVER a cooking pot or metal cauldron. Zero text, no signs.
```

### 场景 8：放空区白崖（`white-cliffs.jpg` · 心理学放空打卡点）

- **上传参考图**：`日常资产/tato-normal.jpg`
- **提取重点**：留「纯白圆润白崖 + 平整淡绿草坡 + 淡蓝海天大片留白 + 路边一个极简小检测拱门」；丢「岩石肌理、海浪细纹」。

```text
Use the attached image ONLY as the exact 2D line-art and 100% flat solid coloring style reference (same medium-thick rounded #3B2F2F dark-brown outlines, completely flat solid pastel fills, ZERO shading, ZERO gradients, ZERO 3D lighting) — do NOT include the character anywhere in this image.

Empty background scene only, NO characters, vertical 9:16 aspect ratio, ultra-minimalist Chiikawa-style landscape with 80% pure open breathing space. A serene seaside cliff meadow inspired by the White Cliffs: a gentle flat soft-green grassy hilltop in the lower foreground sloping smoothly to a clean flat pure-white chalk cliff edge on the side, overlooking a calm flat pale-aqua sea and a gorgeous expansive bright sunny sky (#9AD0F5) with big dreamy fluffy hand-drawn flat white cumulus clouds layered near the horizon and three tiny curved minimalist seabirds gliding in the sea breeze. Near the left edge of the grass path stands one tiny cute minimalist pastel-white rounded arch checkpoint gate with a simple blank little sign (no text). Ultra-peaceful, zero rock textures, zero clutter, no text, no letters.
```

### 新场景万能模板（从 `bible/world.md`「待做场景」表里抄「留」的那一格填进来）

- **上传参考图**：`日常资产/tato-normal.jpg`（只锁画风）。**不要**上传 `参考图/` 里的实景照片。
- 生成后存 `asserts/scene/<英文场景名>.jpg`（1530×2720），放进 Flow 的 `03-Scenes`，并把 `bible/world.md` 待做表里那一行标成 ✅。

```text
Use the attached image ONLY as the exact 2D line-art and 100% flat solid coloring style reference (same medium-thick rounded #3B2F2F dark-brown outlines, completely flat solid pastel fills, ZERO shading, ZERO gradients, ZERO 3D lighting) — do NOT include the character anywhere in this image.

Empty background scene only, NO characters, vertical 9:16 aspect ratio, ultra-minimalist Chiikawa-style cozy picture-book layout with 70% clean open breathing space. <一句话场景：例 A sunny Malaysian kampung beside wide paddy fields>: <「留」里的 2–4 个标志元素，逐个写清形状和颜色>. Wide clean flat open ground in the lower foreground leaving plenty of empty room for characters. <天空 / 室内顶部：例 a bright sunny tropical sky (#9AD0F5) with big fluffy flat white cumulus clouds>. Extremely simple rounded shapes, zero clutter, zero textures, <「丢」里最容易被 AI 画进去的 2–3 样东西，写成 zero ...>, absolutely no text, no letters, no signs.
```

---

## 4. 开拍前一致性测试（6 条 8 秒视频实测）

场景图备好、3 个主角建进 `Characters`并选好 `Voices` 后，用 **Omni Flash → Video → Ingredients（9:16 竖屏）** 跑这 6 条测试：

```text
# 测试 1：单人走路（检验 tato-normal 纯平涂与左白右紫花朵稳定性）
# 挂载：@Tato + street-shophouse.jpeg
[v4.1 通用视觉风格前缀]
Scene: Using the attached street background.
Action: @Tato walks from left to right with tiny bouncy steps, its white left flower and purple right flower bobbing gently, then stops in the center and tilts its head shyly. Keep 100% flat solid colors with zero shading.
Camera: Static camera, medium full shot, 9:16 vertical.
Audio: Soft pattering footsteps, gentle breeze. No dialogue.
```

```text
# 测试 2：双人同框互动（检验身高差与毛 Tofu 绒毛脸颊稳定性）
# 挂载：@Tato + @Tofu + tato-underground.jpeg
[v4.1 通用视觉风格前缀]
Scene: Inside the attached underground burrow background.
Action: @Tofu bounces slightly with excitement, fluffy lower cheeks jiggling, and hands a tiny flat pastel mug to @Tato. @Tato takes the mug carefully with both stubby hands.
Camera: Static camera, medium shot, 9:16 vertical.
Audio: Cozy room tone, a tiny cute "boing" bounce sound, soft cup clink. No dialogue.
```

```text
# 测试 3：Tato 情绪爆发透过眼镜露眼
# 挂载：tato-cry.jpg + tato-underground.jpeg
[v4.1 通用视觉风格前缀]
Scene: Inside the attached underground burrow background.
Action: Tato (from the attached crying character image) trembles slightly, huge watery dark eyes with white bubble highlights shining clearly inside its round glasses lenses as flat light-blue cartoon teardrops roll down, sniffing pitifully.
Camera: Static camera, medium close-up, 9:16 vertical.
Audio: A tiny soft sniffle sound. No dialogue.
```

```text
# 测试 4：Moss 大叔音锁音色测试（跑 2 次对比嗓音是否完全一致！）
# 挂载：@Moss + tato-underground.jpeg + Moss 的专属 Voice
[v4.1 通用视觉风格前缀]
Scene: Inside the attached underground burrow, close-up on the sofa armrest.
Action: @Moss sits lazily on the sofa arm with half-lidded bean-shaped eyes and lower-cheek dimple dots, lets out a tiny sigh, and speaks using @Voice in a deep, gravelly, tired middle-aged man's voice: "You forgot your keys. Again."
Camera: Static camera, close-up, 9:16 vertical.
Audio: A dry tired sigh followed by the spoken line. No subtitles.
```

```text
# 测试 5：Tato 小孩音反差口型测试
# 挂载：@Tato + tato-underground.jpeg + Tato 的专属 Voice
[v4.1 通用视觉风格前缀]
Scene: Inside the attached underground burrow.
Action: @Tato stands stiffly on the rug with opaque round glasses, pauses for one beat, then speaks using @Voice in a small, shy, high-pitched young child's voice: "...I did not." Followed by one full second of awkward silence.
Camera: Static camera, medium shot, 9:16 vertical.
Audio: Quiet room tone and the spoken line. No subtitles.
```

```text
# 测试 6：硬切沙雕脸反应特写测试
# 挂载：tato-meme.jpg + tato-underground.jpeg
[v4.1 通用视觉风格前缀]
Scene: Inside the attached underground burrow.
Action: Smash-cut reaction shot of Tato wearing the exact deadpan gag face from the attached character image (thin connected round glasses rings framing horizontal white-sclera dot-pupil eyes, prominent L-shaped nose, nasolabial folds, and || blush lines). Tato stays completely frozen like a statue for two seconds, then blinks its deadpan eyes once slowly.
Camera: Static camera, tight close-up, 9:16 vertical.
Audio: Complete comedic silence, then one dry single blink "plink" sound. No dialogue.
```

---

## 5. 正片单条 8 秒长镜头万能模板（每集直接复制填空）

> **v6 节奏（2026-12-25）**：一条 = 一个完整小段落（铺垫 → 动作 → 反应），默认生成 **8 秒**。剪辑时在同一条里用 punch-in 切出「近景」，不再每 4 秒换一次生成。规则见 `bible/visual-style.md`「长镜头 + 剪辑内切」。

```text
[v4.1 通用视觉风格前缀]
Scene: Using the attached <tato-underground / kopitiam / street-shophouse / sundry-shop / ...> background <master wide / left-side crop / right-side crop>.
Characters & Action (8 seconds, one continuous beat): 0–3s <铺垫：角色在做什么>; 3–6s <动作或台词>; 6–8s <反应，并在最后 1 秒保持基本静止，方便剪辑落点或接下一条 Start Frame>. Keep 100% flat 2D solid colors with zero shading.
Facing: <@Tato faces screen-right (white flower in front) / faces screen-left (purple flower in front) / faces the camera / has its back to the camera (purple flower on the viewer's left, white on the right)>.
Camera: Static camera, <wide shot / medium shot / close-up / over-the-shoulder>, 9:16 vertical. No zoom, no pan.
Dialogue: <无台词写 "No dialogue."；有台词只让一人说：@角色 speaks using @Voice in <固定嗓音锚点>: "<≤8 个英文词>".>
Audio: <环境音与动作音效>.
No subtitles, no on-screen text.
```

> **对照镜头表填空**（`01_制作.md`）：`Scene` 的母版 / 裁切对应「机位」栏，`Facing` 对应「角色朝向」栏（不涉及 Tato 时可删掉这一行），0–3s / 3–6s / 6–8s 对应「段落内容」栏。「剪辑内切」和「后期运镜」**不写进 prompt**：生成永远静态，推镜和 punch-in 在剪映里加。过肩 / 侧身 / 背面镜头先按第 6 节备好转身图和裁切底图。
>
> **一条里有两人对话时**：仍然只让一人开口。做法是同一个机位生成两条 8 秒（A 说 + B 听、B 说 + A 听），剪辑时交替切，再配 punch-in 做出正反打的感觉。

---

## 6. 转身图 & 多机位起帧（v5 · 推镜 / 切机位配套）

> 规则总览见 `bible/visual-style.md`「镜头语言」。全部在 Flow **Image** 模式生成；多格转身表出图后**先裁成单张**再存进 `asserts/characters/转身图/`（与 Moss 单只裁切同理，否则视频里会冒出多只角色）。

### 6.1 Tato 转身图（朝右一套 + 朝左一套，不可镜像）

- **挂载**：`日常资产/tato-normal.jpg`
- **朝右套**（出 4 格：正面 / 3/4 朝右 / 侧面朝右 / 背面）→ 裁出 `tato-3q-right.jpg`、`tato-side-right.jpg`、`tato-back.jpg`

```text
Use the attached image as the EXACT character design and flat 2D style reference.
Character turnaround sheet of this same character: 4 full-body views in one row on a plain flat light-blue background (#DCEBF5), same size, same ground line: (1) front view, (2) three-quarter view facing screen-right, (3) side profile facing screen-right, (4) back view.
Keep every design detail identical: chubby 2-head-tall warm light-brown body (#E3C9A0), rounded medium-thick #3B2F2F outlines, thick round dark-brown glasses with opaque off-white lenses, no nose, no ears, || pink blush lines.
Flower placement (critical): the WHITE flower grows from the character's own RIGHT side of the head, the PURPLE flower from its own LEFT side. Front view: white on the viewer's left. Facing screen-right: the white flower is in front, the purple one mostly hidden behind the head. Back view: no face visible, just the smooth round back of the head, with the PURPLE flower on the viewer's left and the WHITE flower on the viewer's right.
100% flat solid fills, ZERO shading, ZERO gradients, ZERO highlights, no text, no labels.
```

- **朝左套**（出 2 格）→ 裁出 `tato-3q-left.jpg`、`tato-side-left.jpg`

```text
Use the attached image as the EXACT character design and flat 2D style reference.
Character turnaround sheet of this same character: 2 full-body views in one row on a plain flat light-blue background (#DCEBF5), same size, same ground line: (1) three-quarter view facing screen-left, (2) side profile facing screen-left.
Keep every design detail identical: chubby 2-head-tall warm light-brown body (#E3C9A0), rounded medium-thick #3B2F2F outlines, thick round dark-brown glasses with opaque off-white lenses, no nose, no ears, || pink blush lines.
Flower placement (critical): the WHITE flower grows from the character's own RIGHT side of the head, the PURPLE flower from its own LEFT side. Facing screen-left: the PURPLE flower is in front, the white one mostly hidden behind the head. Do NOT simply mirror a right-facing view.
100% flat solid fills, ZERO shading, ZERO gradients, ZERO highlights, no text, no labels.
```

### 6.2 Tofu 转身图

- **挂载**：`日常资产/tofu-normal.jpg`；朝右套用下面这条，朝左套把 `screen-right` 改成 `screen-left` 只出 3/4 和侧面两格（波浪线在 Tofu 自己的左侧，所以朝左时波浪线一侧朝向观众）。

```text
Use the attached image as the EXACT character design and flat 2D style reference.
Character turnaround sheet of this same character: 4 full-body views in one row on a plain flat light-blue background (#DCEBF5), same size, same ground line: (1) front view, (2) three-quarter view facing screen-right, (3) side profile facing screen-right, (4) back view.
Keep every design detail identical: creamy-white (#FBF6EA) body, rounded medium-thick #3B2F2F outlines, two small pointed-round nub ears, fluffy fur tufts on both lower cheeks, huge round watery dark eyes, // cheek marks, no nose.
Wavy notch line (critical): the single wavy tofu-notch line sits on the character's own LEFT upper crown, which is the viewer's upper-right in front view and the viewer's upper-left in back view. Back view: no face visible, just the smooth round back of the head with both nub ears.
100% flat solid fills, ZERO shading, ZERO gradients, ZERO highlights except the white catchlight dots inside the eyes, no text, no labels.
```

### 6.3 Moss 转身图（对称，另一侧可镜像）

- **挂载**：单只裁切后的 `日常资产/moss-normal.jpg` → 裁出 `moss-3q.jpg`、`moss-side.jpg`、`moss-back.jpg`

```text
Use the attached image as the EXACT character design and flat 2D style reference.
Character turnaround sheet of this same character: 4 full-body views in one row on a plain flat light-blue background (#DCEBF5), same size, same ground line: (1) front view, (2) three-quarter view facing screen-right, (3) side profile facing screen-right, (4) back view.
Keep every design detail identical: tiny round fluffy moss-green moss-ball (#74A857 with lighter tufts #8DB96A), jagged fluffy contour, rounded medium-thick #3B2F2F outlines, two thin green spore stalks with round caps on top, two tiny round nub ears on the upper sides, tiny stubby hands and feet, wide bean-shaped dark eyes, two dark lower-cheek dimple dots, no nose. Back view: no face visible, just the fluffy round back with both spore stalks and nub ears.
100% flat solid fills, ZERO shading, ZERO gradients, ZERO highlights except the white catchlight dots inside the eyes, no text, no labels.
```

### 6.4 母版裁切重绘（机位 `A裁左` / `A裁右`）

1. 按机位卡在 Mac「预览」里从母版裁出角色身后那一块：框保持 **9:16 比例**，约为母版的 55–65% 大小。
2. Flow Image 挂裁好的图，跑下面这条重绘回全分辨率，存为 `asserts/scene/机位/<场景名>-A-left.jpg` / `-A-right.jpg`。

```text
Use the attached cropped background as the EXACT layout: redraw it as a clean full-resolution 9:16 vertical image. Keep every object, its position, size and color exactly as attached; do not add, remove or move anything. Crisp rounded #3B2F2F outlines, 100% flat solid pastel fills, ZERO shading, ZERO gradients, ZERO blur, no characters, no text.
```

### 6.5 过肩镜头起帧（OTS）

- **挂载**：听话一方背后的裁切底图（例：`tato-underground-A-right.jpg`）+ `转身图/tato-back.jpg` + `@Tofu`
- 出图验收后放进 **Frames to Video → Start Frame** 再动起来。

```text
[v4.1 通用视觉风格前缀]
Over-the-shoulder shot inside the attached background crop (keep its furniture exactly as attached).
Foreground LEFT: the back of Tato's head and shoulder from the attached tato-back image, large and cut off by the left frame edge; seen from behind, its PURPLE flower is on the viewer's left and the WHITE flower on the viewer's right.
Midground RIGHT: @Tofu faces the camera in three-quarter view, looking toward Tato.
Camera: Static eye-level over-the-shoulder medium close-up, 9:16 vertical. No zoom, no pan.
```

### 6.6 反打底图（机位 B，仅在剧情需要时）

- **挂载**：该场景母版图 + 俯视图；**先在俯视图上设计好那面没出现过的墙**，再把 `< >` 填完。
- 预期要用 Edit 修几轮（左右对调最容易错）。

```text
Use the attached background as the EXACT room, style and furniture reference. Generate the REVERSE ANGLE of this same room: the camera has turned 180 degrees and now stands in front of <母版里正对镜头的那面墙/家具，例：the blue sofa>, looking back toward the side of the room that was behind the original camera.
Left-right swap (critical): objects that were on the LEFT of the attached image now appear on the RIGHT, and vice versa; objects that were in the foreground are now further away. <按俯视图逐项写，例：the wooden ladder and round ceiling hatch now on the RIGHT, Moss's moss-framed tunnel on the LEFT, the round wooden table, stools and cat-shaped rug now in the midground.>
The newly visible wall shows: <你对那面墙的设计>.
Empty background only, NO characters, vertical 9:16, same flat 2D cel style: rounded #3B2F2F outlines, 100% flat solid pastel fills, ZERO shading, ZERO gradients, ZERO blur, no text.
```
