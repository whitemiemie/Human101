# Human 101 Agent Guidelines & Upstream Notes Bridge

本文件在每次进入 `Human101` 工作区对话时自动加载，用于确保跨对话记忆一致。

---

## 1. 核心设定与制片工作流索引
- **世界观与角色**：`bible/world.md`（中性岛无金钱南洋乌托邦）、`bible/characters.md`（Tato / Tofu / Moss / 机制 NPC）、`bible/visual-style.md`（`tato-normal.jpg` 纯平涂 2D 零阴影 + 眼睛高光白名单 + 静态机位后期推镜）。
- **连续剧记忆与选题池**：每次策划新篇章或单集前，必读 `bible/story-log.md` 与 `bible/topic-pool.md`。
- **篇章地图**：`bible/series-plan.md`（未来 20 集草稿：篇章顺序、每集概念、世界观揭晓顺序）。
- **制片流程与模板**：`framework/production-workflow.md`（阶段 0 → 阶段 7）、`framework/episode-template.md`、`prompts/google-flow.md`；每集两份空白模板在 `framework/templates/`（`01_制作.md` 开拍前、`02_后期与发布.md` 生成后）。
- **做法依据**：`framework/research-notes.md`（刷视频习惯、留存、放松设计、角色讨喜度、剪辑节奏的研究与常见做法）。
- **开号**：`framework/account-launch.md`（头像、简介、置顶、发布节奏）。
- **决策记录**：`framework/decision-log.md`（每次讨论的已定 / 已改 / 待处理 / 待决定）；**定位问卷**：`framework/定位问卷.md`（答完后整理成中心思想总结再拍板）。
- **文件与视频管理**：每集文件夹只有两份文档 + `media/`；视频（`*.mp4`）不进 git，本地存 + 发布后备份到 Google Drive；`episodes/ep00-insight-learning/` 是试跑，不上传（见 `.gitignore`）。
- **单一出处原则**：角色数值只写在 `bible/characters.md`、画风与镜头规则在 `bible/visual-style.md`、Flow 文本在 `prompts/google-flow.md`；其他文件只引用，不复述，避免版本打架。

---

## 2. 上游公开学习笔记抓取桥（Stage 0 · Topic Pool 数据源）

当用户要求「抓笔记」「更新题 pool / 选题池」「核对课程知识点 / 实验 / 易混对比」时，直接从以下上游公开笔记源读取，无需再询问路径：

### A. 本地优先路径（速度最快，沙盒已直通）
- **中文公开笔记主稿**：`/Users/mac/workspace/whitemiemie.github.io/src/content/notes/`（例如 `psy111/` 下的各章 `.md`）
- **多语言译稿（`en` / `ms`，核对英文标准术语用）**：`/Users/mac/workspace/whitemiemie.github.io/src/content/note-translations/`

### B. 线上回退仓库（跨环境 / CI 抓取）
- **GitHub 公开仓库**：`https://github.com/whitemiemie/whitemiemie.github.io`（`main` 分支对应 `src/content/notes/` 与 `src/content/note-translations/`）

### C. 严格约束（铁律 · 必守）
1. **只读访问**：**绝对不要**修改、写入或删除 `whitemiemie.github.io` 仓库里的任何文件（这些公开稿由上游脚本自动生成覆盖）。
2. **严禁读取私人缓存**：**绝对不要**读取 `/Users/mac/workspace/whitemiemie.github.io/.cache/` 目录或其它非公开缓存（里面有未脱敏的私人原稿），**只允许读取**上述 `src/content/notes/` 和 `src/content/note-translations/` 目录。

---

## 3. 选题筛入与内容配比铁律
1. **7/3 配比**：**70–80% 实用共鸣型**（能直接用在生活里、解决日常痛点、理解自己或他人）+ **20–30% 现象解释型**（趣味日常现象轻科普）。
2. **学科边界**：**Biopsychology / Neuropsychology**（如纯神经元电位、突触递质、脑解剖结构章节）**绝不单独成集**，只提取为单集简介（Caption `Further Discussion`）或片尾笔记里的底层原理补充。
3. **剧情融合标准**：「故事拿掉概念也好看，但最好记的那个画面必须演出概念」；笑点和知识冲突时保留笑点、换讲法，只有画面本身演错概念才换概念；**有争议 / 复现不稳的概念不做**；提取时同步保留笔记中的**经典实验**、**易混对比（选择题陷阱区）**和**生活例子**，供片尾 5 页文字卡（尤其 `One more thing` 与 `Related topic`）及发布简介直接调用。
