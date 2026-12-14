# 角色设计 v4：手稿转 Google Flow 标准资产实操手册

> **全剧画风总标尺（2026-12-11 已锁定）**：
> 全剧所有角色、新状态、新 NPC 与道具，一律以 **`asserts/characters/日常资产/tato-normal.jpg`** 为唯一最高画风锚点——**纯平面手绘 2D 风（深棕圆头均匀勾线 `#3B2F2F` + 100% 纯色块平涂 + 零明暗阴影 + 零渐变 + 零头顶高光 + 纯线条腮红无喷枪红晕）**。

---

## 0. 当前已生成角色资产体检表（进度归档）

| 分类 | 文件 | 当前状态与检查结论 |
|---|---|---|
| **日常资产** | `tato-normal.jpg` | ✅ **完美（全剧画风总标尺）**：线条、纯平涂色块、左白右紫土豆花、圆框白片眼镜、`||` 线条腮红完全到位 |
| **日常资产** | `tofu-normal.jpg` | ✅ **完美**：纯平涂零阴影、小凸耳、头顶右上豆腐缺口波浪线、脸颊毛绒感、无鼻水灵大眼、`//` 印第安纹与 `tato-normal` 画风 100% 统一 |
| **日常资产** | `moss-normal.jpg` | ⚠️ **画风完美，但需裁切单只**：目前图里是 2×2 四格拼图！请裁出单只（左上坏笑款或右上 `w` 嘴款）存为 `moss-normal.jpg`，原四格图改名 `moss-expression.jpg` 移入状态文件夹，否则喂给视频会一次冒出 4 只 Moss |
| **日常资产** | `npc-base.jpg` / `npc-bell.jpg` | ✅ **完美**：纯平涂光滑素体 + 正居中黑点豆豆眼 + 倒扣黄铜摇铃毛线帽，画风完全一致 |
| **日常资产** | `trio-lineup.jpg` | ✅ **完美**：三人身高比例标准（注：状态文件夹里有一张完全重复的 `trio-lineup.jpg` 可删掉） |
| **状态与反差** | `tato-meme.jpg` / `tofu-meme.jpg` / `moss-meme.jpg` | ✅ **完美**：纯平涂手绘 2D 风，简化单线圆镜框/`||` 腮红、`//` 印第安纹、酒窝黑点与 L 鼻法令纹全部准确 |
| **状态与反差** | `nps-meme.jpg` | ✅ **画面完美，改个文件名**：顺手重命名为 `npc-meme.jpg` 即可 |
| **状态与反差** | `tofu-expression.jpg` | ✅ **完美（多格参考表）**：6 格纯平涂表情，拍视频若需特定表情可单格裁出使用 |
| **状态与反差** | `tato-cry.jpg` | ⚠️ **可用，有轻微画风偏差**：脸颊与鼻梁多了柔和喷枪渐变粉红晕，且右紫花贴近竖屏裁切边缘；若想 100% 对齐 `tato-normal` 纯平涂，可用下方 **F1 指令**一键洗掉柔边红晕 |
| **状态与反差** | `tato-state.jpg` | ⚠️ **多格参考表（用时需单格裁出）**：中间「花朵疯长+沾泥」很棒；最右「土豆泥态」带了立体高光白条和体积阴影，若要用土豆泥镜头，建议用下方 **F2 指令**压回纯平涂 |

> **文件夹命名整理小贴士**：
> Mac 访达里带斜杠的名称 `反差/状态资产` 在底层系统里会被存成 `反差:状态资产`，建议改名为不含斜杠的 **`反差与状态资产`**；根目录的 8 张手绘 `.jpeg` 可收进新建的 **`手稿原图`** 子文件夹，保持清爽。

---

## 通用纯平涂 2D 画风前缀（对齐 `tato-normal.jpg`）

以后每次补画新表情、新状态、新机制 NPC 或单集道具时，**把 `日常资产/tato-normal.jpg` 作为第 1 张参考图传上去锁画风**，并在最前面放这段前缀：

```text
Pure flat 2D hand-drawn cartoon illustration strictly matching the exact line and coloring style of tato-normal.jpg: clean, rounded, medium-thick dark-brown outlines (#3B2F2F), 100% solid flat pastel color fills with ZERO shading, ZERO cast shadows, ZERO gradients, ZERO airbrushed blush glow, and ZERO glossy 3D highlights. Plain light blue background (#DCEBF5), no white sticker border, no text, no labels, no watermark.
```

---

## F 步：对齐 `tato-normal` 画风的微调与新资产扩展模板

### F1.（可选）洗掉 `tato-cry.jpg` 的喷枪红晕并留足画布边距

- **上传参考图（2 张）**：第 1 张放 `日常资产/tato-normal.jpg`（锁纯平涂画风与边距），第 2 张放 `tato-cry.jpg`

```text
Match the exact 100% flat 2D hand-drawn coloring style, framing, and proportions of the first image (tato-normal.jpg), while keeping the crying pose and expression from the second image. Make three clean fixes:
(1) Remove all soft airbrushed pink blush glow on the cheeks and remove the tiny lines on the nose bridge — keep ONLY the two clean flat pink short vertical blush lines (||) under the outer edges of the glasses just like the first image;
(2) Keep the huge watery dark-brown eyes with white bubble highlights shining clearly inside the round glasses lenses and flat light-blue cartoon teardrops;
(3) Center the full-body character comfortably on a 16:9 plain light blue background (#DCEBF5) with plenty of empty margin around both the left white flower and right purple flower. No shadows, no gradients, no text.
```

### F2.（可选）单独生成纯平涂版「土豆泥瘫倒态」（存为 `tato-mashed.jpg`）

- **上传参考图（1 张）**：`日常资产/tato-normal.jpg`

```text
Keep the exact 100% flat 2D hand-drawn style, line weight, and completely flat solid colors of the attached character (ZERO 3D ridges, ZERO glossy white shine streaks, ZERO shading or gradients). Plain light blue background (#DCEBF5), no text.

Show this exact character collapsed into a flat, soft, pancake-like puddle of warm light-brown (#E3C9A0) mashed potato on the ground. Keep its opaque white-lens dark-brown round glasses, tiny worried eyebrows, flat "-" mouth, two clean flat pink blush ticks (||), and the white five-petal flower on the left and purple five-petal flower on the right resting cleanly on top of the flat puddle.
```

### F3. 单集新「机制 NPC」生成万能模板（随用随生）

以后每集出现新的心理学机制 NPC（例如讲「习惯 Habit」的循环箭头邮差帽 NPC、讲「确认偏误」的放大镜帽 NPC），直接复制下面模板：

- **上传参考图（2 张）**：`日常资产/tato-normal.jpg`（锁画风）+ `日常资产/npc-base.jpg`（锁素体）

```text
Match the exact 100% flat 2D hand-drawn line and solid flat coloring style of the attached images (ZERO shading, ZERO gradients, ZERO highlights). Plain light blue background (#DCEBF5), no text, no labels.

Keep the exact smooth-headed pale warm grey-cream (#EAE6DF) NPC creature from the second attached image (same wide smooth oval head, 2-head-tall stubby body, simple centered solid black dot eyes, tiny flat line mouth, no nose, no blush). Place <填入代表该心理机制的帽子配件，例如：a simple flat pastel blue postman cap on top of its head featuring a clean hand-drawn circular loop arrow symbol (no letters)>. Full-body front view.
```

### F4. 单集新道具生成万能模板（如 EP01 的土豆电池灯泡、惊喜蛋糕）

- **上传参考图（1 张）**：`日常资产/tato-normal.jpg`（只借用它的线条粗细与纯平涂色感）

```text
Use the attached image ONLY as the exact 2D hand-drawn line weight (#3B2F2F) and 100% flat pastel coloring style reference — do NOT draw the character unless specified. ZERO 3D shading, ZERO gradients, ZERO realistic textures. Plain light blue background (#DCEBF5), no text, no numbers, no watermark.

Draw a cute minimal flat 2D <填入道具英文描述，例如：small pastel strawberry birthday cake on a simple round plate, with one unlit candle on top>.
```

---

## 附：首轮建角基础提示词归档（A–E 步记录，均已完成）

<details>
<summary>点击展开 A–E 步原始生图指令记录（已按 tato-normal 纯平涂标准去除暗部词）</summary>

### A 步：Tofu（`tofu-normal.jpg` & `tofu-expression.jpg`）
```text
Pure flat 2D hand-drawn cartoon illustration: clean rounded dark-brown outlines (#3B2F2F), 100% solid flat color fills with ZERO shading, ZERO shadows, ZERO gradients, ZERO head gloss. Plain light blue background (#DCEBF5), no text.
Full-body front-facing character reference of Tofu: cute 2-head-tall creature in solid creamy-white (#FBF6EA), two small pointed-round nub ears on top, one irregular wavy dark-brown line across the upper-right crown suggesting a subtle tofu notch (same cream fill), 2-3 soft fluffy fur tufts on both lower cheeks. Compact face placed at 55%-60% vertical height with NO nose: huge round watery dark-brown eyes with one large and two tiny white bubble highlights plus lower-lid curves, tiny cheerful mouth tucked between the lower edges of the eyes, and clean flat pink diagonal cheek ticks (//) below the outer corners of both eyes.
```

### B 步：Tato（`tato-normal.jpg` & `tato-state.jpg`）
```text
Pure flat 2D hand-drawn cartoon illustration: clean rounded dark-brown outlines (#3B2F2F), 100% solid flat color fills with ZERO shading, ZERO gradients, ZERO gloss. Plain light blue background (#DCEBF5), no text.
Full-body front-facing character reference of Tato: chubby 2-head-tall creature slightly shorter and rounder than Tofu, solid warm light potato-brown (#E3C9A0), no animal ears. Growing directly from the upper sides of its head with NO headband are two small five-petal potato flowers with yellow centers: left flower white (#FFFFFF), right flower soft purple (#9B7EDE). Compact face at 55%-60% height with NO nose: thick double-rimmed dark-brown round glasses with opaque off-white lenses hiding its eyes, tiny eyebrows above frames, tiny flat straight mouth between the bottom rims, and two clean flat pink short vertical blush lines (||) under the outer edges of the lenses.
```

### C 步：Moss（`moss-normal.jpg` & `moss-expression.jpg`）
```text
Pure flat 2D hand-drawn cartoon illustration: clean rounded dark-brown outlines (#3B2F2F), 100% solid flat color fills with ZERO shading, ZERO gradients, ZERO gloss. Plain light blue background (#DCEBF5), no text.
Character reference of Moss: tiny round fluffy moss-ball creature in solid moss green (#74A857) with jagged furry contour, two thin green spore stalks ending in small round caps on top, two tiny round nub ears on the upper sides, tiny stubby hands and feet. Compact face with NO nose: wide horizontal curved bean-shaped dark-brown eyes with white bubble highlights, tiny cheeky smirk or "w" mouth tucked under the inner eye corners, and two small dark dimple dots on the lower outer cheeks.
```

### D 步：NPC 与身高合照（`npc-base.jpg`、`npc-bell.jpg`、`trio-lineup.jpg`）
- 素体 NPC：`#EAE6DF` 光滑横椭圆头二头身，无耳无毛绒无鼻无腮红，Y=50% 正居中两个纯黑小点豆豆眼 + 极短平线小嘴；机制 NPC `npc-bell.jpg` 头顶倒扣黄铜摇铃当毛线帽。
- 身高比例：Tofu 最高（约 Tato 的 1.1–1.15 倍），Tato 圆滚中等，Moss 宽约 Tato 头宽 1/3～1/2 坐在 Tato 头顶白花与紫花之间。

### E 步：通用沙雕表情卡（`tato-meme.jpg`、`tofu-meme.jpg`、`moss-meme.jpg`、`npc-meme.jpg`）
- 统一换上占脸部中轴 50% 的横向眼白小黑瞳死鱼眼 + 写实 L 型高鼻梁 + 八字法令纹 `/ \`；Tato 用简化相连单线透明圆圈框住死鱼眼并保留 `||` 腮红，Tofu 保留 `//` 印第安纹，Moss 保留两点黑酒窝，NPC 无附加记号。

</details>
