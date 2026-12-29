# 角色设定（v4 手稿定稿版 · 2026-12-11）

> **版本说明**：本版基于手绘原稿（`asserts/characters/手稿原图/*.jpeg`）全面重构，彻底取代旧版 v2「食物几何块加五官」与 v3 早期试稿。
> 核心确立：**同物种体型基底 + 角色专属细节剪影 +「日常紧凑无鼻脸 / 通用沙雕脸」双轨表情系统**。

---

## 1. 物种基底与体型比例（参照 `手稿原图/角色之间比例 Large.jpeg`）

- **同物种基底（Tato、Tofu、全镇 NPC）**：
  - 全部采用「大圆头 + 小短身」的二头身幼态结构（头与身体分界清晰，头身比约 `1.1 : 1`～`1.2 : 1`，四肢为短短的小圆柱）。
  - 放弃直接把方块豆腐或土豆画上脸的做法，改靠**头顶生长物、脸颊轮廓质感、配色与专属五官记号**拉开剪影辨识度。
- **跨角色比例（Inter-character）**：
  - **Tofu（略高）**：总高约为 Tato 的 **1.15 倍**，大圆头配略修长一点的小身子。
  - **Tato & NPC（中等偏矮圆）**：Tato 头型更宽圆，下半身更敦实圆滚；NPC 与 Tato 身高相近，头型呈光滑横椭圆。
  - **Moss（最小，另一种生物）**：头身合一的迷你苔藓毛球，宽度约为 Tato 头宽的 **1/3～1/2**，总高（含孢子柄）约为 Tato 的 **1/3**，刚好能稳坐在 Tato 头顶两朵土豆花之间。

---

## 2. 双轨表情系统（全剧核心视觉记忆点）

### 轨道一：日常正常表情（方案 A：无鼻子 + 五官紧凑版）

日常剧情使用，主打软萌幼态感与角色个性区分：

- **全员铁律**：
  1. **日常一律不画鼻子**（去掉眼间鼻点，既避免 AI 在中远景和开口说话时把鼻点与镜架/嘴巴糊成一团，又能给沙雕脸留出最强反差）。
  2. **五官紧凑排布**：嘴巴小巧，上提至两眼（或眼镜框）底缘水平线附近，聚拢在脸部中下方。
  3. **统一高光眼画法**：凡是露出眼睛时（Tofu、Moss、以及情绪强烈时的 Tato），统一画成**深色饱满眼眶 + 1 个大圆白高光 + 2～3 个小气泡白高光**的水汪汪手绘质感。
- **五官占比与 X/Y 轴落位**（以头顶轮廓 = `0%`、下巴/头身交界 = `100%` 计）：

| 角色 | X 轴（水平）落位与占比 | Y 轴（垂直）落位 | 留白说明 |
|---|---|---|---|
| **Tato / Tofu** | 居中（50%）；五官总宽（含眼镜外缘/腮红/印第安纹）占头宽 **50%–58%** | 眼睛/眼镜中心线在 **Y = 55%–60%**（中线略偏下）；嘴与腮红在 **65%–72%** | 两侧各留 20%+ 肉感脸颊（给 Tofu 毛绒脸颊留空间）；上方留 40%–45% 饱满额头 |
| **Moss** | 居中（50%）；横向豆子眼总宽占球体宽 **60%–65%** | 眼睛中心线在球高 **Y = 50%–55%**；嘴与酒窝在 **65%–70%** | 体型极小，五官占比略放大保证远景可读；底部留空间接小短腿 |
| **NPC（路人/机制）** | 居中（50%）；极简豆豆眼总宽占头宽 **35%–42%** | 豆豆眼落在头高正中 **Y = 48%–52%** | 居中极简小点眼，一眼与主角团「偏下大眼」拉开主配角层级 |

### 轨道二：通用沙雕表情（参照 `手稿原图/沙雕表情 Large.jpeg`）

搞笑剧情、吐槽定格、无语或强烈反差时使用：

- **造型语法**：横向扁椭圆眼白 + 极小黑点瞳孔（死鱼眼、斜视、翻白眼、瞪眼、半眯眼）+ **突然凭空长出的写实 L 型高鼻梁 + 两侧八字法令纹** + 12 款夸张嘴型（龅牙、一字抿嘴、`3` 字嘴、咬牙、歪嘴坏笑、惊讶 `O` 嘴等）。
- **反差比例**：故意打破日常幼态比例，**纵向拉长占满脸部中轴**——横向占头宽 **55%–65%**，纵向占头高 **45%–55%**（眼睛上移至 `Y = 42%–48%`，L 型长鼻与法令纹一路拉到 `75%–80%`）。「平时无鼻软萌小脸 → 突然绷满整张脸的写实高鼻法令纹」本身就是核心笑点。
- **角色特征叠加规则**：
  - **Tato 沙雕脸**：默认**把圆眼镜框简化成相连的单线透明圆圈（`O-O`）直接框住沙雕死鱼眼** + 镜框外下方保留 `||` 腮红。
    - *为什么默认保留简化圆镜框最稳妥*：① 完美契合 Tato「平时镜片反光不露眼，情绪/反差强烈时透过镜片露眼」的核心设定；② 镜头硬切时不会出现「上一秒有眼镜、下一秒眼镜凭空消失」的穿帮；③ 在 Google Flow 里用日常戴眼镜定稿图当参考图时，保留圆框轮廓不会跟参考图打架。只有当剧情动作本身是「震惊到眼镜飞出去 / 摘下眼镜擦汗」时，才画无眼镜版。
  - **Tofu 沙雕脸**：通用沙雕脸 + 两侧保留双短弧线**印第安纹**（以及脸颊两侧原本的毛绒轮廓）。
  - **Moss 沙雕脸**：通用沙雕脸 + 下脸颊两侧保留两个小黑点**酒窝**。
  - **NPC 沙雕脸**：只画纯通用沙雕表情，**不加任何角色脸部特征**。

---

## 3. 辨识度总表与三人组分工

三人组共有四种互动组合（A+B、B+C、A+C、三人同框），喜剧分工明确。温情点在于：Moss 的毒舌吐槽本身就是"懂你"，Tofu 的拥抱永远兜底。*(制作注意：大多数镜头同框不超过两个角色，AI 最稳定。)*

| 维度 | Tato（装傻/日常小倒霉担当） | Tofu（外向搅局担当） | Moss（萌贱吐槽担当） |
|---|---|---|---|
| **材质原型** | 土豆 | 毛豆腐 / 嫩豆腐（毛 Tofu） | 一团苔藓 |
| **头部与身体特征** | 无动物耳朵；头顶**左白右紫两朵土豆花**（像头发一样会长长）；圆滚浅褐色身体；**不定时沾泥土** | 头顶一对**小尖圆凸耳** + 右上**豆腐缺口波浪线条**；**左右下脸颊有毛绒感**；奶白 QQ 弹身体 | 全身**毛绒轮廓**；头顶两根**绿色圆头孢子柄**；两侧上方一对**小凸耳**；迷你小短手脚 |
| **日常专属五官** | **圆框眼镜遮眼**（镜片留白，情绪强烈时透过镜片露出水汪汪气泡大眼）+ `||` 短竖线腮红 | **大大圆圆的水灵多气泡高光黑眼**（带下眼睑线，表情极丰富）+ 双短弧线**印第安纹** | **Bean-shape（横向豆子形）多气泡高光眼**（坏笑斜压或弯成月牙配 `w` 嘴）+ 两点**酒窝** |
| **标志声音** | 稚嫩小孩音，句子极短（常只有 `"...mm."`），与呆板外表反差 | 开朗、语速快的年轻音，偶尔说混词（malapropism），晃动有 `"boing"` 音效 | 低沉、沙哑、略疲惫的中年大叔音，叹气时喷出一小团孢子 |
| **标志行为** | 不知所措往土里或被子里钻；拖延太久头上的土豆花会像头发一样疯长 | 见谁都抱，抱完染上对方的"味道"和颜色；冬天冻成冻豆腐爱拉人泡澡 | 最常坐在 Tato 头顶两朵花之间；累或无语时干瘪变小，喷水 `"噗"` 地蓬回来 |
| **身份小心结** | 总被误会高冷严肃（尤其眼镜反光看不见眼神），其实内心是个怕生小孩 | 豆腐本身味道淡，偷偷担心自己"没有自己的味道"（可切入自我概念/从众） | 外表最迷你可爱，其实是最古老的陆地植物之一，是个看透一切的"老灵魂" |

---

## 4. 角色详细档案

### Tato（主角 · 火锅族）

- **配色与质感**：浅褐色/暖土豆皮色（`#E3C9A0`），没有任何动物元素。
- **土豆花"头发"**：头顶左右两侧直接长出五瓣圆润的土豆花（花芯浅黄）——**左边（观众视角左侧）是白色，右边是紫色**，不戴发箍。换角度时按 Tato **自己**的左右算：白花长在它自己的右侧，所以朝画面右时白花在前、朝画面左时紫花在前、背面看是**左紫右白**；Tato 不能镜像翻转（详见 `bible/visual-style.md`「角色朝向与镜像禁令」）。这两朵花就像人类的头发一样**会随时间长长**（宅家摆烂没打理时花茎会长长垂下来，平时需要修剪打理）。
- **眼镜与眼神机制**：
  - **常态**：戴着深棕色双圈感圆框眼镜，镜片呈纯白/浅反光不透明状，看起来没有表情或很严肃、呆呆的，情绪靠镜框上方的小眉毛和镜框底缘间的一字小嘴/微弯嘴传达。
  - **情绪爆发态**：情绪强烈（委屈、感动、大哭、震惊）时，镜片内会直接透出**水汪汪的大黑眼（带大圆白高光与小气泡高光）**。
- **性格、优缺点与爱好**：
  - **外冷内暖、熟人话痨**：其实只是害羞、不怎么爱说话；表面看起来性格淡淡的、爱摆烂，但遇到自己想完成的事或朋友的事会非常努力；跟 Tofu、Moss 在一起时话会变得很多也很幽默。
  - **责任心与韧性**：内心敏感细腻，责任心很强、很有爱心，经常默默帮忙维持世界运转（比如去造云、挑水）。运气不是很好、很普通，但心态韧性很好。
  - **核心弱点**：**不太会表达**（要不要、喜不喜欢、想要什么），内心有想法但说不出来。
  - **爱好与日常**：喜欢小猫（家里到处是小猫元素）、喜欢种花、喜欢吃甜食（吃了娘惹糕/甜点心情会变好）、喜欢晒太阳。
- **居住环境**：
  - **地上 + 地下双层结构**：露出地面的房子是**马来西亚特色红砖房 + 红瓦片房顶**（门口种着花、常有小猫晃悠）；平时很喜欢待在**地下室**，因为大马天气炎热，地下很凉快。
  - **邻居互动**：隔壁阴暗潮湿的土壤里住着 **Moss**，每次 Tato 自己一个人在地下室默默 emo 的时候，就会被钻过来的 Moss 吐槽打断。
- **脸部记号与泥土**：镜框下方外侧各有两道短竖线腮红 `||`。脸上或身上会**随剧情不定时沾上一小块泥土**（比如刚种花、钻地下室或出门帮忙挑水摔倒时；日常干净定稿图不画死泥巴，按需调用沾泥状态图）。
- **土豆特殊形态**（优先做前 3 个，其余按单集剧情解锁）：

| 形态 | 触发时机 | 视觉表现 |
|---|---|---|
| 普通圆滚态 | 日常默认 | 圆框眼镜 + 左白右紫土豆花 |
| 土豆泥态 | 累瘫、受挫卡住、大热天晒化 | 整个人塌成一滩扁扁的浅褐色土豆泥饼，圆眼镜和两朵小花还趴在泥顶上 |
| 土豆电池灯泡 | 顿悟（Aha!）时刻 | 头上连出两根细电线点亮一颗小灯泡（致敬土豆电池科学实验） |
| 薯片僵直态 | 在陌生居民面前极度紧张说不出话 | 身体绷得又薄又硬又脆 |
| 花朵疯长态 | 窝在地下摆烂太久没出门 | 头顶的左白右紫土豆花像没剪的头发一样长长乱翘（融合土豆发芽梗） |

### Tofu（朋友 · 火锅族 · 热情仗义担当）

- **配色与质感**：奶白色（`#FBF6EA`），身体**软软的，干不了重活**；结合嫩豆腐的 Q 弹感与**毛豆腐（毛 Tofu）**的茸毛特征。
- **头部三大特征**：
  1. 头顶左右各有一只**小尖圆凸耳**；
  2. 头顶右上方有一道**不规则波浪手绘线条**（同底色纯线条，不填异色，营造豆腐块边缘自然微缺口的手工质感）；
  3. **左右下脸颊两侧各有 2～3 撮软软的毛绒凸起**（剪影上一眼区分于光滑的 Tato 和 NPC）。
- **五官与表情**：大大圆圆的深色水灵眼睛（1 大 + 2～3 小气泡白高光 + 下眼睑托线），无鼻，小嘴紧凑排在两眼底缘之间，两侧固定有**双短弧线印第安纹**。表情极其丰富。
- **性格、优缺点与习惯**：
  - **炭治郎式热情与聪明**：对谁都很友好，跟谁都可以聊起来；看起来没心没肺，但实际很聪明、很仗义。因为身体软干不了重活，所以会用陪伴、跑腿、串门帮忙等方式去照顾别的居民。
  - **核心缺点与成长点**：偶尔会**过度热情显得很急**，尤其面对不善表达的 Tato 时会忍不住一直说话；但自己很快就能察觉到这个毛病，会**及时真诚道歉，然后安静下来好好倾听**。
  - **怕热但爱泡汤**：弱点是**怕大马太热的天气**（但泡在温水汤池里却非常舒服），所以大热天经常跑去 Tato 的地下室，和土豆、Moss 一起窝着避暑。
  - **材质笑点与台词**：百搭吸味（抱谁或跟谁待久了容易染上对方情绪/颜色）；说话开朗语速快，偶尔说混词（每集最多一句）。
- **居住环境**：
  - 家是**马来西亚特色传统高脚屋**（木头架空支柱 + 红瓦尖顶 + 弧形小台阶，通风凉爽）。

### Moss（朋友 · 火锅族/植物邻族 · 吐槽与最仗义担当）

- **配色与质感**：苔藓绿（`#74A857`，以 `moss-normal.jpg` 实测为准）配浅绿绒毛边（`#8DB96A`），**体积很小，脸看起来很可爱**。
- **身体结构**（参照 `手稿原图/角色之间比例 Large.jpeg`）：
  1. 浑身轮廓呈蓬松不规则的**毛绒感**圆球；
  2. 头顶长着两根细细的**绿色圆头孢子柄**；
  3. 球体两侧偏上方有一对**迷你小凸起耳朵**；
  4. 下方有两只短短的小绒毛手和两只小短脚。
- **五官与表情**：横向微弯的 **Bean-shape（豆子形）** 深色大眼（1 大 + 多小气泡白高光 + 下眼睑弧线），无鼻，紧凑小嘴，下脸颊两侧对称点着**两个小黑点酒窝**。
- **性格、优缺点与习惯**：
  - **“活人微死”吐槽役 & 三人团最仗义**：平时行为很摆烂，觉得每天就这样过活差不多了，自带淡淡的“活人微死”疲惫感；但实际还是会默默努力，极其为朋友着想，是**三人团里最仗义的**。
  - **沙雕幽默灵魂**：存在感看似很低，但生活里没了他就变得枯燥；实际性格很沙雕、很神经，说话幽默一针见血。
  - **万金油小帮手**：没有什么单一特长，但什么都会一点；因为体积小巧灵活，哪里需要帮忙就钻去哪里搭把手。
  - **核心弱点**：跟 Tofu 一样**怕热**（太晒太热会脱水干瘪变黄缩小，喷点水就 `"噗"` 地蓬回来）。
- **居住环境**：
  - 住在 Tato 家旁边**阴暗潮湿的土壤里**，具体的家就在**一个铁皮信箱下面那一片铁线与泥土之间**——空间虽小但布置得非常温馨，也刚好容得下 Tofu 和 Tato 偶尔挤进来做客玩耍。

---

## 5. NPC 设计规则（普通路人 NPC & 机制 NPC）

全镇居民与主角团属于同一画风生态，不再使用纯几何方块/圆球：

1. **基础素体（参照 `手稿原图/角色之间比例 Large.jpeg` 右侧 `NPC`）**：
   - 与 Tato/Tofu 同物种的二头身小生物，头型为横向略宽的**光滑圆椭圆头**，无耳朵、无毛绒、无花朵、无任何脸部记号。肤色采用低饱和浅暖灰白/米灰色（如 `#EAE6DF`），避免抢主角团视觉焦点。
2. **默认五官**：
   - **极简豆豆眼**：两个简单的实心小黑点（无高光气泡、无鼻子，平时不说话可不画嘴或只画极短小线），**位置和占比都在脸部正居中（Y 轴约 50%）**。
   - 出现沙雕反应时，直接套用**通用沙雕表情**，脸上**不加任何角色专属记号**。
3. **两类 NPC 区分**：
   - **普通路人 NPC**（同学、店员、澡堂老板、医生）：素体 + 可佩戴日常职业小配件（如医生戴额镜）。
   - **机制 NPC**（某个心理机制的拟人化居民，单集出场并用知识卡片介绍）：**同款素体豆豆眼小生物 + 头顶把代表该机制的符号元素当帽子戴**！
     - 示例 1 — **The Bell（经典条件反射）**：头上把一只黄铜**摇铃当毛线帽**戴着的小生物，一晃脑袋铃就响，大家就开始流口水。
     - 示例 2 — **Habit（习惯）**：头上戴着**印有循环箭头的邮差帽**、每天分秒不差走同一条路线的邮差小生物。

---

## 6. AI 生成用的固定英文描述词（v4 标准版）

> 每次在 Google Flow 生图或生视频时，优先通过 `@` 挂载角色定稿参考图（Ingredients），并在文本提示词中配合以下固定锚点词。完整用法见 `prompts/01-character-design.md` 与 `prompts/google-flow.md`。

```text
TATO (Normal): Tato, a chubby small potato-colored creature in warm light brown (#E3C9A0) with a smooth big round head and a plump short body (about 2 heads tall), short stubby arms and legs, no animal ears. Directly growing from the upper sides of its head like hair are two small rounded five-petal potato flowers with yellow centers: the left flower is white (#FFFFFF) and the right flower is purple (#9B7EDE), with no headband. Compact facial features placed slightly below the vertical center of the head with no nose: thick round dark-brown glasses frames with opaque white lenses hiding its eyes, tiny expressive eyebrows above the frames, a tiny short flat line mouth tucked compactly right between the bottom rims of the glasses, and two short vertical pink blush lines (||) under the outer edges of the glasses.

TATO (Intense Emotion): Same Tato design, except huge watery dark-brown eyes packed with one large round white highlight and two tiny bubble highlights are now clearly visible shining through the round glasses lenses, with teardrops below.

TOFU (Normal): Tofu, a cute creamy-white (#FBF6EA) small creature slightly taller than Tato (about 1.15x), with a big round head on a small soft body, short stubby arms and legs. Two small pointed-round nub ears on top of the head, a single irregular wavy hand-drawn line across the upper-right crown of the head suggesting a subtle tofu-block notch (same cream color, line only), and 2-3 soft fluffy fur tufts sticking out on both lower cheeks. Compact facial features placed slightly below the vertical center of the head with no nose: huge round dark-brown watery eyes filled with one large round white highlight and two tiny white bubble highlights plus subtle curved lower-eyelid lines, a tiny expressive mouth tucked compactly between the lower edges of the eyes, and a pair of short curved diagonal cheek marks (Indian dimple lines //) below the outer corners of both eyes.

MOSS (Normal): Moss, a tiny round fluffy moss-ball sprite about one-third of Tato's height (small enough to sit on Tato's head between the two flowers), moss green (#74A857) with lighter green fluffy tufts (#8DB96A). Fluffy jagged contour, two thin green spore stalks with small round caps on top of its head, two tiny round nub ears on its upper sides, and tiny stubby hands and feet at the bottom. Compact facial features in the middle-lower area with no nose: wide horizontal curved bean-shaped dark eyes filled with one large round white highlight and tiny white bubble highlights, a tiny cheeky "w" or smirk mouth tucked right under the inner corners of the bean eyes, and two small dark dimple dots placed symmetrically on its lower outer cheeks.

NPC (Base / Mechanism): A plain smooth-headed small creature of the same 2-head-tall species as Tato, pale warm grey-cream (#EAE6DF), with a slightly wide smooth oval head, short stubby arms and legs, no ears, no fluff, no cheek marks, and two simple tiny solid black dot eyes centered right in the middle of its face with no nose. [For Mechanism NPCs, add a symbolic hat on top of its head, e.g., wearing a golden handbell like a beanie hat].

MEME FACE OVERRIDE (Silly/Deadpan Gag Mode): Replace the cute compact face with an exaggerated deadpan manga gag face occupying the center of the head: horizontal white oval sclera eyes with tiny black dot pupils, a prominent vertical L-shaped hook nose in the center flanked by two long diagonal nasolabial fold lines (/ \), and a goofy deadpan mouth. Keep character cheek features: Tato keeps simplified thin single-line connected round glasses rings framing the deadpan eyes plus (||) blush lines; Tofu keeps its (//) outer cheek marks; Moss keeps its two lower-cheek dimple dots; NPCs have no extra cheek marks.
```
