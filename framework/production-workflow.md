# 《Human 101》实践版制片工作流（v3 · 故事与知识 50/50 版）

> 覆盖 **「阶段 0：上课与笔记积累 → 阶段 5：素材验收与归档」**（阶段 6「剪辑与上架」待 EP01 实测后补完）。
> 核心铁律：**单集秒懂（1 句胶水卡交代现状、解决 1 个当下小麻烦 + 讲透 1 个概念）+ 长线追剧（3–4 集共用中性岛大事件 + 道具/笑点 Callback）+ 故事与知识 50/50。**

---

## 阶段 0：上课 → 记笔记 → 选题缓冲池（`bible/topic-pool.md`）

1. **平时积累**：上课记录核心概念、经典实验、自身直觉误区与生活例子，填进 `bible/topic-pool.md`。
2. **7/3 内容配比**：
   - **70–80% 实用共鸣型**：能直接用在生活里、理解自己或身边人（如 Operant Conditioning、Heuristics、Retrieval Failure、Spotlight Effect）。
   - **20–30% 现象解释型**：纯解释日常现象的轻趣味选题（如 Insight Learning）。
3. **学科边界**：主力做 Social / Cognitive & Learning / Personality / Developmental / Positive / Cross-Cultural；**Biopsychology / Neuropsychology** 不单独成集，只放到简介或笔记里做底层补充。

---

## 阶段 1：定 3–4 集小篇章（Mini-Arc）& 概念配对（`outline.md`）

1. **读连续剧记忆**：开工前先读 `bible/story-log.md` + `bible/topic-pool.md`，接上前面的道具、角色关系与伏笔。
2. **故事主线先行**：先定 3–4 集的中性岛大事件（如火锅节筹备、合力修老茶室招牌），设计节奏起伏（起手埋梗 → 支线升级 → 小高潮/情绪转折 → 温情收束 + Callback）。
3. **精准配对概念**：从选题池挑最贴合每集冲突的心理学概念融入剧情，确保「拿掉概念，笑点不成立」；英文台词 ≤ 8 词/句，每镜 ≤ 1 人开口。

---

## 阶段 2：空间统筹表（Stage Map）与分镜脚本（`storyboard.md`）

1. **3 行 Stage Map 锁坐标**：每个场景开写前定死左/中/右的固定道具与人物位置，同时间空间的连续镜头严格遵守同一份坐标。
2. **双时长标注**：分镜表同时标注「**成片目标时长 / Flow 生成档位**」（例如 `目标 2.0s / 生成 4s`，并在 Prompt 里让多出来的后 2 秒保持静止方便一刀裁切）。
3. **机位卡（每个场景一张，写在 Stage Map 下面）**：① 本场用到哪些机位（`A 母版 / A裁左 / A裁右 / OTS / B 反打`）；② 每个角色的站位与视线（如 `Tato 左 → 看右 · Tofu 右 ← 看左`，整场不变）；③ 对应俯视图 `asserts/scene/机位/<场景名>-plan.jpg`（第一次用到该场景时手绘拍照）。规则见 `bible/visual-style.md`「多机位与空间连贯」。
4. **分镜表加镜头语言栏**：每镜标注「**景别 / 机位 / 角色朝向 / 生成运镜 / 后期运镜**」（格式见 `framework/episode-template.md` 第 6 节）。生成运镜默认 `Static`；后期运镜写 `无 / 缓推 / 甩推 / punch-in`，剪辑时照栏执行。

---

## 阶段 3：Google Flow 生成「起帧图（Start Frame）」（锁构图 + 洗光影）

1. **造“上帝视角”防空间割裂**：开放空间先跑 1 张全景母版图（机位 A），后续近景/特写直接从全景母版裁切/放大作为起帧参考——**按机位卡裁角色身后那一块**（`A裁左 / A裁右`），裁完用 Flow Image 重绘回 9:16 全分辨率（prompt 见 `prompts/google-flow.md` 第 6 节）；实在没在全景画的角色，用 180° 反打视角（机位 B）或遮挡物后探头入场。
2. **纯平涂洗光影（高光白名单法）**：禁止身体、道具、地面、墙面出现一切阴影、渐变、边缘光和高光，**明确白名单仅允许眼睛里的白点高光**；避开 `sunlit / bright sunlight / warm lighting / glossy` 等光源词，改用色彩词 `cheerful bright pastel daytime palette`。
3. **省 token 铁律**：起帧图小瑕疵优先用 Flow 的**局部对话修改（Edit）**，不盲目整张重抽。
4. **转身图前置检查**：分镜里有过肩 / 侧身 / 背面镜头时，先确认 `asserts/characters/转身图/` 里有该角色对应朝向的图（Tato 朝左、朝右分别生成，**不可镜像**）；缺了就先按 `prompts/google-flow.md` 第 6 节补齐再开拍。

---

## 阶段 4：Google Flow 生成「4 秒视频（Frames to Video）」（锁动作 + 锁声线）

1. **Start Frame 与 Audio 冲突解法**：
   - **精细表情/复杂道具镜头（主力）**：用**纯 Start Frame**（不挂 Audio、绝不挂默认 Character 头像以免冲掉表情）+ Prompt 写死固定嗓音锚点 + 后期剪映给 Moss 音轨套固定 `-2` 半音预设。
   - **极简站桩特写**：可试 `Reference` 同时挂起帧图与 Audio（不当作字面首帧），须先验收画面是否被微调。
2. **同机位连续动作**：优先截上一条满意视频的**最后一帧**当下一条 Start Frame，零跳变。
3. **锁时间速率 & 纯干声**：写明 4 秒内背景云朵/道具基本静止；结尾固定加 `Clean dry dialogue audio only, no background music, no footsteps, no subtitles.`

---

## 阶段 5：5 维严苛导演验收闭环 & 归档

每次验收严格输出闭环：**① 缺陷坐标 → ② 局部修改 vs 重跑判断 → ③ 带防回归锁（修 A 不炸 B）的精准指令**。

| 维度 | 验收标准 |
|---|---|
| 1. 物理逻辑（Affordance） | 接触点正确、绳线不断、家具车辆不穿模不瞬移 |
| 2. 5 大深度与遮挡 | 比例准确（Tofu ≈ 1.15× Tato；Moss ≈ 1/3 Tato）、脚踩地面不悬浮、桌椅遮挡正确、背景浅色差不虚化 |
| 3. 纯平涂与洗光影 | 除眼睛白点高光外，零阴影/高光/渐变/3D 质感，色彩融合不贴纸感 |
| 4. 角色与空间连续性 | 花朵**按朝向**正确（正面左白右紫 · 背面左紫右白 · 朝右白花在前 · 朝左紫花在前）、眼镜逻辑正确、上下镜头坐标与时间变化无割裂；角色左右不跳轴、视线方向与机位卡一致、裁切近景的背景与母版一致 |
| 5. 声音与节奏 | 口型对齐、单人发声、跨镜头音色稳定、无杂音无乱入 BGM |

验收通过后按统一规范归档至 `episodes/epXX-concept-name/`，并同步更新 `bible/story-log.md`：
- 文档置顶：`00_outline.md`、`00_storyboard.md`、`00_caption.md`、`00_edit-sheet.md`
- 顺序素材（两位补零防乱序）：`Shot00_intro.mp4` → `Shot00.5_glue.jpg` → `Shot01.mp4`～`Shot12.mp4`（中间插胶水卡用小数点如 `Shot09.5_glue.jpg`）→ `Shot99_outro.mp4`
- 最终导出成片：`EPXX-concept-name.mp4`

---

## 阶段 6：剪辑与上架（EP01 试跑中）
- 推荐路线：**剪映固定母版工程（`Human101_Master_Template`）**（6 轨规划 + A2 Moss `-2` 半音固定轨 + Iris Out 退场 + 翻页片尾），按序号批量拖入，15–20 分钟出片；进阶可用本地脚本（FFmpeg / Remotion）+ `episode.json` 自动粗剪。
- **后期运镜**：素材拖进 V1 后，照分镜「后期运镜」栏逐镜加「缩放 + 位置」关键帧（缓推 / 甩推 / punch-in，参数见 `bible/visual-style.md`「后期运镜三件套」）；甩推同时在 A4 补一声 whoosh。放大不超过 `150–160%`。
