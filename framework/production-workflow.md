# 《Human 101》实践版制片工作流（v4 · 2026-12-25 · 8 秒长镜头 + 两份文档 + 复盘）

> 覆盖 **阶段 0：选题 → 阶段 7：复盘**。EP00（Insight Learning）已作为技术试跑跑完全程，不发布。
> 核心铁律：**单集秒懂（1 句胶水卡交代现状、解决 1 个当下小麻烦 + 讲透 1 个概念）+ 长线追剧（3–4 集共用中性岛大事件 + 道具/笑点 Callback）+ 故事与知识 50/50。**
> 硬指标：**正片约 60 秒**；**每集 4–5 小时**（预算表见 `framework/episode-template.md` 第 5 节）。
> 每集只有两份文档：`01_制作.md`（开拍前）和 `02_后期与发布.md`（生成后），模板在 `framework/templates/`。

---

## 阶段 0：上课 → 记笔记 → 选题缓冲池（`bible/topic-pool.md`）

1. **上游笔记自动抓取桥（只读）**：
   - **本地读取路径**：中文主稿 `/Users/mac/workspace/whitemiemie.github.io/src/content/notes/`（如 `psy111/`）与多语译稿 `/Users/mac/workspace/whitemiemie.github.io/src/content/note-translations/`；线上回退 `https://github.com/whitemiemie/whitemiemie.github.io`（`main` 分支）。
   - **安全铁律**：① **严格只读**，绝不修改/写入/删除 `whitemiemie.github.io` 内任何文件；② **严禁读取** `/Users/mac/workspace/whitemiemie.github.io/.cache/`（含未脱敏私人原稿），仅限读取上述两个公开内容目录。
   - **提炼要素**：从公开笔记提取核心概念、经典实验卡、「易混对比」陷阱点与生活例子，填进 `bible/topic-pool.md`（规则亦固化于根目录 `AGENTS.md`）。
2. **7/3 内容配比**：
   - **70–80% 实用共鸣型**：能直接用在生活里、理解自己或身边人（如 Operant Conditioning、Heuristics、Retrieval Failure、Encoding Specificity）。
   - **20–30% 现象解释型**：纯解释日常现象的轻趣味选题（如 Insight Learning、Cocktail Party Effect、Afterimages）。
3. **学科边界**：主力做 Social / Cognitive & Learning / Personality / Developmental / Positive / Cross-Cultural；**Biopsychology / Neuropsychology**（如 PSY111 L10–L11）不单独成集，只放到简介或笔记里做底层补充。
4. **选题池里的「中性岛脑洞」只是 brainstorm**：可以为剧情改掉或整个换掉，平时不用逐条核对。

---

## 阶段 1：定 3–4 集小篇章（Mini-Arc）& 概念配对（写进 `01_制作.md` 第 1 节）

1. **读连续剧记忆**：开工前先读 `bible/story-log.md`（已播出内容 + 常驻笑点登记表）、`bible/series-plan.md`（篇章地图）和 `bible/topic-pool.md`。
2. **故事主线先行**：先定 3–4 集的中性岛大事件（如火锅泡汤聚会筹备），设计节奏起伏（起手埋梗 → 支线升级 → 小高潮/情绪转折 → 温情收束 + Callback）。
3. **精准配对概念**：从选题池挑最贴合每集冲突的心理学概念融入剧情，确保「拿掉概念，笑点不成立」；英文台词 ≤ 8 词/句，每条 ≤ 1 人开口。
4. **脑洞落地检查（选中做成一集时才做）**：① 笑点有没有和概念本身打架（例：味觉厌恶的笑点不能落在视觉线索上）；② 概念有没有复现争议，有就按 `framework/episode-template.md` 第 3 节挂标签。
5. **角色检查**（依据见 `framework/research-notes.md` 第 5 节）：主角至少做 1 个改变结果的选择；倒霉最多持续 1 拍就接搞笑反应或行动；不向观众讨同情。

---

## 阶段 2：空间统筹表（Stage Map）与镜头表（写进 `01_制作.md` 第 2–3 节）

1. **3 行 Stage Map 锁坐标**：每个地点开写前定死左/中/右的固定道具与人物位置，同时间空间的连续镜头严格遵守同一份坐标。
2. **节奏规则（v6）**：正片约 60 秒 = **7–9 条 8 秒长镜头**；一集最多 **2–3 个地点**，每个地点至少 15 秒；一条 = 铺垫 → 动作/台词 → 反应（按 0–3s / 3–6s / 6–8s 写三拍）。详见 `bible/visual-style.md`「长镜头 + 剪辑内切」。
3. **机位卡（每个地点一张，写在 Stage Map 下面）**：① 本场用到哪些机位（`A 母版 / A裁左 / A裁右 / OTS / B 反打`）；② 每个角色的站位与视线（如 `Tato 左 → 看右 · Tofu 右 ← 看左`，整场不变）；③ 对应俯视图 `asserts/scene/机位/<场景名>-plan.jpg`（第一次用到该场景时手绘拍照）。规则见 `bible/visual-style.md`「多机位与空间连贯」。
4. **镜头表**：每条标注「段落内容 / 台词 / 景别 / 机位 / 角色朝向 / 剪辑内切 / 后期运镜 / 成片用时」（格式见 `framework/episode-template.md` 第 6 节）。台词和卡片文字**只在这张表里写一次**。

---

## 阶段 3：Google Flow 生成「起帧图（Start Frame）」（锁构图 + 洗光影）

1. **造“上帝视角”防空间割裂**：开放空间先跑 1 张全景母版图（机位 A），后续近景/特写直接从全景母版裁切/放大作为起帧参考——**按机位卡裁角色身后那一块**（`A裁左 / A裁右`），裁完用 Flow Image 重绘回 9:16 全分辨率（prompt 见 `prompts/google-flow.md` 第 6 节）；实在没在全景画的角色，用 180° 反打视角（机位 B）或遮挡物后探头入场。
2. **母版分辨率**：用来裁切和推镜的母版必须是 1530×2720；`tato-underground`、`kopitiam`、`street-shophouse`、`sundry-shop` 目前只有 756×1344，先重出/放大再用。
3. **纯平涂洗光影（高光白名单法）**：禁止身体、道具、地面、墙面出现一切阴影、渐变、边缘光和高光，**明确白名单仅允许眼睛里的白点高光**；避开 `sunlit / bright sunlight / warm lighting / glossy` 等光源词，改用色彩词 `cheerful bright pastel daytime palette`。
4. **省 token 铁律**：起帧图小瑕疵优先用 Flow 的**局部对话修改（Edit）**，不盲目整张重抽。
5. **转身图前置检查**：镜头表里有过肩 / 侧身 / 背面镜头时，先确认 `asserts/characters/转身图/` 里有该角色对应朝向的图（Tato 朝左、朝右分别生成，**不可镜像**）；缺了就先按 `prompts/google-flow.md` 第 6 节补齐再开拍。只补这一集要用的，不一次做全。

---

## 阶段 4：Google Flow 生成「8 秒视频（Frames to Video）」（锁动作 + 锁声线）

1. **Start Frame 与 Audio 冲突解法**：
   - **精细表情/复杂道具镜头（主力）**：用**纯 Start Frame**（不挂 Audio、绝不挂默认 Character 头像以免冲掉表情）+ Prompt 写死固定嗓音锚点 + 后期剪映给 Moss 音轨套固定 `-2` 半音预设。
   - **极简站桩特写**：可试 `Reference` 同时挂起帧图与 Audio（不当作字面首帧），须先验收画面是否被微调。
2. **同机位连续动作**：优先截上一条满意视频的**最后一帧**当下一条 Start Frame，零跳变。
3. **一条一段落**：用 `prompts/google-flow.md` 第 5 节的 8 秒模板，按镜头表的三拍填 0–3s / 3–6s / 6–8s；最后 1 秒保持基本静止，方便剪辑落点。8 秒比 4 秒更容易漂移，所以一条只放 1 个主要动作。
4. **锁时间速率 & 纯干声**：写明背景云朵/道具基本静止；结尾固定加 `Clean dry dialogue audio only, no background music, no footsteps, no subtitles.`

---

## 阶段 5：5 维严苛导演验收闭环 & 归档

每次验收严格输出闭环：**① 缺陷坐标 → ② 局部修改 vs 重跑判断 → ③ 带防回归锁（修 A 不炸 B）的精准指令**。每次重跑都在 `02_后期与发布.md` 的返工记录里记一个原因标签。

| 维度 | 验收标准 |
|---|---|
| 1. 物理逻辑（Affordance） | 接触点正确、绳线不断、家具车辆不穿模不瞬移 |
| 2. 5 大深度与遮挡 | 比例准确（Tofu ≈ 1.15× Tato；Moss ≈ 1/3 Tato）、脚踩地面不悬浮、桌椅遮挡正确、背景浅色差不虚化 |
| 3. 纯平涂与洗光影 | 除眼睛白点高光外，零阴影/高光/渐变/3D 质感，色彩融合不贴纸感 |
| 4. 角色与空间连续性 | 花朵**按朝向**正确（正面左白右紫 · 背面左紫右白 · 朝右白花在前 · 朝左紫花在前）、眼镜逻辑正确、上下镜头坐标与时间变化无割裂；角色左右不跳轴、视线方向与机位卡一致、裁切近景的背景与母版一致 |
| 5. 声音与节奏 | 口型对齐、单人发声、跨镜头音色稳定、无杂音无乱入 BGM |

验收通过后归档到 `episodes/epXX-<concept-slug>/`（结构见 `framework/episode-template.md` 第 0 节）：
- 文档：`01_制作.md`、`02_后期与发布.md`
- 素材：`media/C01.mp4`～`C09.mp4`、`media/frames/`、成片 `media/EPXX-<concept-slug>.mp4`
- **视频不进 git**：本地存；发布后把整个 `media/` 拖进 Google Drive「Human101/epXX」备份。
- 同步更新 `bible/story-log.md`（集数档案 + 常驻笑点登记表）。

---

## 阶段 6：剪辑与上架（EP00 试跑已验证）

1. **剪映母版工程 `Human101_Master_Template`**：EP00 导出后复制工程，只删本集镜头和文字，保留片头/片尾底卡、胶水卡样式、字幕字体字号位置、轨道音量与 Iris Out。每集复制母版 → 拖入 `C01…C09` → 换文字 → 导出。
2. **6 轨规划**（EP00 定下的，母版里已固化）：
   - V2 文字层（片头标题、知识便利贴、英文字幕、片尾 5 页；圆润无衬线字体，深棕 `#3B2F2F`）
   - V1 主视频轨（9:16 填满）
   - A1 对白/环境原声（约 0 dB）
   - A2 Moss 专属轨（固定 `-2` 半音）
   - A3 BGM（正片压到 `-18～-20 dB`，喜剧死寂帧**完全切断**）
   - A4 音效（`-8～-12 dB`：啵、翻纸、whoosh、叮）
3. **剪辑内切 + 后期运镜**：照镜头表「剪辑内切」「后期运镜」两栏逐条做：同一条里分割、后半段 punch-in；缓推 / 甩推 / punch-in 用「缩放 + 位置」关键帧（参数见 `bible/visual-style.md`「后期运镜三件套」），甩推同时在 A4 补一声 whoosh。放大不超过 `150–160%`。对白用 J-cut。
4. **安全区**：所有文字/贴纸保持在**顶部 10% 以下、底部 25% 以上、右侧 12% 以左**。导出 1080×1920 / 30fps 后**传到手机实看一遍**再发。
5. **发布**：caption 从 `02_后期与发布.md` 直接复制；打开平台的 AI 生成内容标签（见 `framework/account-launch.md`）。
6. **EP00 教训**：剪辑清单预估 1:23，实际成片 1:42。镜头表的「成片用时」一栏按实际剪完的秒数回填，下次估得更准。

---

## 阶段 7：复盘（5 分钟，写在 `02_后期与发布.md` 最后）

只记 3 件事：
1. **各阶段实际分钟**（对照 `framework/episode-template.md` 第 5 节的计划）；
2. **返工清单**：哪条重跑了几次、原因标签（如 `花朵反了 / 背景被重画 / 比例错 / 串音 / 口型 / 线条闪`）；
3. **下次改哪条规则**（一句话；真改了就同步到对应的 bible / framework 文件）。

发布 48 小时后再补 3 个数字：3 秒留存或平均观看时长、完播率、分享（sends）数。
