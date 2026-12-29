# 决策记录（Decision Log）

> 每次讨论后在最上面加一条：**已定 / 已改 / 待处理 / 待你决定**。已定的事项要同步写进对应的 bible / framework 文件，这里只记「什么时候、为什么」。

---

## 2026-12-28 · 定位问卷答完

### 已定（你的决定）

- 46 题已答完，整理成 `framework/中心思想总结.md`，第 5 节 4 件事全部同意，已同步到各文档：新铁律、70 : 30、冷开场、知识分层、有争议的概念不做、`My note` → `One more thing`。

### 待处理（操作类，按 EP 需要的先后）

- [x] EP01 前：`@moss` Character Info 重新贴进 Flow（12-29 完成）
- [x] EP01 前：`tato-underground` 去影子 + 高清版（12-29 完成）
- [x] EP02 前：`kopitiam` 出高清版
- [x] EP03 前：`street-shophouse` 去风筝 + 出高清版（2026-12-29 定：去掉）
- [x] EP04 前：`sundry-shop` 出高清版
- [x] commit 前：6 张场景统一天空 / 云朵、去风筝、去影子（清单见 `prompts/google-flow.md` 第 3 节「母版统一修图」）
- [ ] 开号前：查 handle

### 待你决定

- [ ] EP06 / EP17 / EP19 的替补概念（#12 / #2 / #32，已填进 `bible/series-plan.md`）

---

## 2026-12-25 · 文档体检 + 流程升级

### 已定（你的决定）

| 项目 | 决定 | 写进了哪里 |
|---|---|---|
| 正片时长 | 约 **60 秒**（不含片头和片尾科普） | `framework/episode-template.md` |
| 每集工时 | **4 小时左右，最多 5 小时**（周更） | `framework/episode-template.md` 第 5 节 |
| 镜头节奏 | 4 秒一切太断层 → **8 秒长镜头 + 同一条里 punch-in**，一集 2–3 个地点，每个地点至少 15 秒 | `bible/visual-style.md`「长镜头 + 剪辑内切」 |
| 每集文档 | 只分两份：开拍前 `01_制作.md`、生成后 `02_后期与发布.md` | `framework/templates/` |
| 视频管理 | 本地 + Google Drive，不进 git | `.gitignore` |
| EP00 | 试跑，不上传 | `.gitignore` |
| 选题池脑洞 | 只是 brainstorm，可以为剧情改掉；选中做成一集时才核对 | `framework/production-workflow.md` 阶段 0 |
| 片尾 5 页 | **不缩短**：有兴趣的人会看完，没兴趣的看完故事就走，想深入的看笔记 | — |
| 故事 : 知识 | **约 70 : 30**，故事为主、知识穿插 | ⏳ 等定位问卷拍板后再统一改（文档目前还写 50/50） |
| 想要的篇章 | 火锅泡汤篇、海边度假篇、度假篇、跨岛（不同视角/文化）篇、别族节日篇、全岛大型聚会（夏日祭式、Open House） | `bible/series-plan.md`（草稿） |
| 想加的元素 | Kedah 稻田 kampung、新村、印度街景、东马高脚屋/长屋/水上屋、油棕园、mamak、atap 屋、香蕉叶美食、香料、摩托车 | `bible/world.md` 第 4 节 |
| 建议要有依据 | 关于做法的建议要有研究或文献支持，加上常见做法 | `framework/research-notes.md` |

### 已改（这次更新的文件）

- **修正过期信息**：片头/片尾/BGM 文件名、手稿路径（`.HEIC` → `手稿原图/*.jpeg`）、场景后缀 `.jpeg`；`prompts/google-flow.md` 里 v2 公寓时代的 room / classroom / apartment 全部换成现有 8 张场景；Moss 色号统一 `#74A857`（按 `moss-normal.jpg` 实测）；Tofu 身高统一 1.15×；角色资产体检表按磁盘现状重写。
- **流程**：`framework/production-workflow.md` 升到 v4（阶段 0–7，新增复盘）；`framework/episode-template.md` 升到 v4（文件结构、时长、预算、镜头表格式）。
- **新文件**：
  - `framework/templates/01_制作.md`、`framework/templates/02_后期与发布.md`：每集空白模板
  - `framework/research-notes.md`：刷视频习惯、留存、放松设计、角色讨喜度、剪辑节奏的研究依据
  - `bible/series-plan.md`：20 集篇章地图草稿
  - `framework/account-launch.md`：头像、简介、置顶、发布节奏
  - `bible/story-log.md` 新增常驻笑点 & 状态变量登记表
  - `bible/world.md` 新增大马生活元素、节日机制、多元文化取材原则、待做场景表

### 待处理（操作类）

- [x] 把 `prompts/google-flow.md` 里新的 `@moss` Character Info 重新贴进 Flow（色号改了）
- [x] 低分辨率母版重出：全部完成（12-29）
- [x] 风筝去留：去掉（12-29 完成）
- [ ] 去各平台查 handle 能不能注册

### 待你决定

- [ ] 回答 `framework/定位问卷.md`（46 题），之后整理成「中心思想 / 要什么 / 不要什么 / 待定」再拍板
- [ ] 冷开场（开头先放 1–2 秒剧情再进片头）要不要试
- [ ] 造云 / 挑水工作点长什么样；节日篇去哪个族群的节日
- [ ] `bible/characters.md` 写 Tofu「冬天冻成冻豆腐」，但世界观没有四季：改成别的还是删掉
- [ ] `bible/series-plan.md` 20 集草稿：哪些留、哪些换
