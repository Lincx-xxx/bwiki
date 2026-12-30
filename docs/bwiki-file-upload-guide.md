# 冒险岛 BWIKI 文件上传规范

> **规范总纲优先（2026-12-30）**：本稿保留原文收录；与 [规范总纲](规范总纲.md) 冲突时以总纲为准（总纲汇总最新规则与勘误）。

> 适用范围：冒险岛 BWIKI（国服正式服 CMS）全部资源导出、批量上传、页面嵌入与自动化维护人员及 AI 助手。
> 依据来源：BWIKI 线上 `siteinfo` 实测、`.agents/rules/wiki-design.md`、`.agents/rules/mcp-first.md`、后端导出/发布实现（`WzGifHandler.java`、`GifUtil.java`、`McvVideoExporter.java`、`WikiWzContentPublisher.java`、`WorldMapV2Publisher.java`、`MediaWikiService.java`）。

---

## 一、站点硬限制（线上实测）

| 限制项 | 规范值 / 要求 | 说明 |
| --- | --- | --- |
| **单文件体积上限** | `8,388,608` 字节（**8 MB**） | BWIKI `siteinfo.general.maxuploadsize` 实测值 |
| **后端 GIF 安全红线** | `7,800,000` 字节（**7.8 MB**） | `McvVideoExporter.MAX_GIF_BYTES`，留出头部与边界余量 |
| **截图识别入库上限** | `8,388,608` 字节（**8 MB**） | `shot.max-image-bytes`（详见 `docs/shot.md`） |
| **允许上传扩展名** | `png`、`gif`、`jpg`、`jpeg`、`tiff`、`bmp`、`svg` | **不支持**直接上传 `apng`、`webm`、`webp`、`mp4`、`mp3` |
| **非法字符限制** | 禁止 `[`、`]` 等 MediaWiki 非法标题字符 | WZ 节点路径中的 `/` 导出文件名时统一替换为 `.` |

---

## 二、素材来源与内容红线

1. **禁止使用 AI 自绘图片**：Banner、背景、图标、立绘、插画等全部视觉素材，一律使用国服官网原图、CMS 客户端 WZ 解包素材或 BWIKI 站内现有真实素材。
2. **仅做国服正式服（CMS）**：不上传外服（KMS / GMS / JMS / TMS / MSEA）对比图或怀旧服专属素材。
3. **过滤空白占位帧**：WZ 导出 PNG/GIF 帧时，自动跳过宽高 `≤ 1px` 的空画布，严禁上传 `1×1` 空白图或无效占位图。

---

## 三、GIF 动图导出与体积压缩规范

### 3.1 底色与透明通道规则

| 场景 | 是否透明底 | 实现要求 |
| --- | :---: | --- |
| **技能光效、灵魂头顶悬浮、MCV 视频转 GIF 等（默认）** | **否（纯白不透明 `#FFFFFF`）** | 统一 `AlphaComposite.SrcOver` 合成到纯白底，禁止使用透明通道，避免 1-bit 透明黑边、锯齿及品红键色泄露 |
| **MOB / NPC 的 `stand`、`move`（例外）** | 是（浅灰透明键 `#F5F5F5`） | `WzGifHandler.TRANSPARENT_LIFE_ACTIONS`；使用 `alphaThreshold=88`，低透明像素置为 `#F5F5F5`，半透明边缘向浅灰过渡，主体撞色时微调为 `#F4F4F4` |

### 3.2 超大 GIF 压缩策略（绝不抽帧）

- **严禁抽帧**：保留原始帧率与完整动画连贯性，不通过丢帧缩小体积。
- **分辨率 + 调色板阶梯压缩**：仅按以下阶梯从高到低依次编码，直至文件体积 `≤ 7.8 MB`：

```text
960px / 256色 → 860px / 256色 → 800px / 256色 → 720px / 256色 → 640px / 256色
→ 560px / 256色 → 480px / 256色 → 420px / 192色 → 360px / 160色 → 320px / 128色
```

- **MCV0 视频双产出**：除压缩后的全帧预览 `GIF`（用于站内画廊直显）外，同步保留原画高清 `MP4`（H.264 / `yuv420p` / CRF 20 / `+faststart`）与第 30% 帧高清 `PNG` 封面，供 B 站投稿挂载使用。

---

## 四、全站文件命名规范总表

| 模块 / 素材类型 | 文件命名规则 | 示例 | 对应实现 / 文档 |
| --- | --- | --- | --- |
| **技能图标** | `<skillCode>.icon.png`（多形态 `icon2`/`icon3`） | `80011261.icon.png` | `SkillExportFromWzHandler.java` |
| **技能动图** | `<skillCode>.<节点路径点分>.gif` | `121002007.effect.gif` | `SkillExportFromWzHandler.java` |
| **怪物封面 / 动图** | `<mobCode>.mob.icon.png` / `MOB.<mobCode>.<action>.gif` | `8645200.mob.icon.png`、`MOB.8645200.stand.gif` | `MobExportFromWzHandler.java` |
| **NPC 封面 / 动图** | `<npcCode>.npc.png` / `NPC.<npcCode>.<action>.gif` | `3005001.npc.png`、`NPC.3005001.stand.gif` | `NpcExportFromWzHandler.java` |
| **NPC 立绘 / 表情 / 世界档案** | `NPC.<imgCode>.illustration.png`、`NPC.<imgCode>.face.<i>.png`、`NPC.<imgCode>.wa.png` | `NPC.3005001.illustration.png` | `WikiWzContentPublisher.java` |
| **装备 / 图腾 / 勋章称号** | `Item<code8>.icon.png`；图腾 `Totem.<code8>.img.info.icon.png`；勋章/称号/奖励道具 `<codeNoZero>.png` | `Item01402268.icon.png`、`Totem.01202193.img.info.icon.png` | `EquServiceImpl.java`、`WikiWzContentPublisher.java` |
| **小地图 / 标记点位** | `<mapCode>.miniMap.png`、`Mark.<mark>.png`、`Dot<type>.png` | `410003000.miniMap.png`、`Dot1.png` | `WorldMapV2Publisher.java` |
| **世界地图 / 区域连接图** | `WorldMap <世界地图名>.png`、`WorldMapLink (<当前>)-(<目标>).png` | `WorldMap 亚克斯旅馆.png` | `WorldMapV2Publisher.java` |
| **伤害皮肤** | `DamageSkin_Sample_<id>.png`、`DamageSkin_Atlas_<id>.png`、`DamageSkin_Dummy_9305650_stand.png` / `_hit.png` | `DamageSkin_Sample_123.png` | `WikiWzContentPublisher.java` |
| **自定义背景 / 角色选择窗主题** | `CustomBg_<id>.png` / `_icon.png`、`LoginTheme_<id>.png` / `_icon.png` | `CustomBg_1.png` | `WikiWzContentPublisher.java` |
| **世界档案 / 幻影戒指 / 索尔赫卡忒** | `WorldArchive_World_<wid>.png`、`WorldArchive_Region_<wid>_<rid>.png`、`WorldArchive_Reward_<itemId>.png`、`WorldArchive_Supplement.png`、`IllusionRing_Look_<code>.png`、`SolHekate.skin<sid>[.c<cid>].icon.png` / `.preview.png` | `WorldArchive_Region_1_2.png` | `WikiWzContentPublisher.java` |
| **全站版本 Banner** | `Banner_v<版本号>.jpg` | `Banner_v230.jpg` | `docs/bwiki-style-and-authoring-guide.md` |
| **历史公告配图** | `MV<版本号>-ann-<公告编号>-<两位序号>.jpg` | `MV228-ann-392875-01.jpg` | `.agents/skills/maplestory-history-announcement/公告样式优化SKILL.md` |

---

## 五、上传通道、增量去重与缓存刷新规范

### 5.1 通道优先级
1. **默认一律走后端 MCP `wiki_upload`**：
   - 入参：`filename`（必填）、`localPath` 或 `base64`、`comment`、`text`。
   - 行为：默认 `ignorewarnings=1` 允许同名覆盖，自动推断 MIME、`csrftoken` 失效自动刷新重试，并自动回查正式 CDN URL（见 `MediaWikiService.java`）。
2. **直连 `api.php` 例外通道**：
   - 仅在后端 MCP 不可用且用户确认后使用 `POST multipart/form-data`（`action=upload`）。
   - 必须携带常见浏览器 `User-Agent`、合并响应头 `Set-Cookie`（防止 `badtoken`），批量操作控制频率（每批查询 `≤ 30~40` 个标题，批间 `sleep`，遇 HTTP 567 / `SSLEOFError` 退避重试）。详见 `docs/local-bwiki-publish-guide.md`。
   - Cookie 仅保存在本地或环境变量中，严禁提交到 Git 仓库。

### 5.2 先查后传（增量去重）
- 批量上传前，先通过 `action=query&prop=imageinfo&titles=File:...`（每批 `≤ 30~40` 个）或本地 `wiki_image_url` 表判断是否已存在；已存在且尺寸未变化则直接跳过（见 `ConnectWiki.java`）。
- 上传接口若返回 `fileexists-no-change`，说明线上内容与本地完全一致，视为幂等成功跳过。
- 图集（如 `DamageSkin_Atlas_*`）需同时比对宽高，宽度变化时必须重新上传覆盖。

### 5.3 上传后缓存刷新
- 补图或同名覆盖后，必须对引用页调用 `action=purge&forcelinkupdate=1`（MCP `wiki_purge`）。
- 检查相关页面不再出现在 `分类:含有受损文件链接的页面`，确认无红链破图。

---

## 六、页面嵌入展示红线（与上传强绑定）

1. **GIF 严禁使用 `|xxxpx|` 缩略图参数**：
   - MediaWiki `/thumb/` 缩略图器会对 GIF 做服务端重压缩，注入透明通道标记（`gce_trans=1`），导致蓝边/黑边锯齿、丢帧为静态图，首帧空白的技能动图还会卡死白屏。
   - **正确写法**：一律原图嵌入，例如 `[[文件:XXX.gif|link=]]` 或 `[[File:MOB.8645200.stand.gif|link=MOB/8645200|沙刃掠夺者]]`，并通过 CSS（`max-width` / `max-height` / `object-fit: contain`）控制展示尺寸。
   - 通用实体展示（含 Stand 动图与悬浮提示）直接复用 `{{NPCStand展示}}` / `{{MobStand展示}}`（详见 `.agents/skills/maplestory-entity-hover/SKILL.md`）。
2. **历史公告纯图片嵌入**：
   - 禁止旧版 `thumb|none|600px`，统一使用：
     ```wikitext
     [[文件:MV228-ann-392875-01.jpg|center|frameless|link=文件:MV228-ann-392875-01.jpg|公告配图 1]]
     ```
3. **小图标清晰度**：PNG 像素图标建议使用 `image-rendering: pixelated; object-fit: contain;`，避免拉伸模糊。

---

## 七、上传前自检清单

- [ ] 素材来源为国服官网原图、CMS WZ 解包或站内真实素材，无 AI 自绘图、无外服对比图。
- [ ] 文件扩展名属于白名单（`png`/`gif`/`jpg`/`jpeg`/`tiff`/`bmp`/`svg`），文件名不含 `[`、`]` 或 `/`。
- [ ] 单文件体积 `≤ 8 MB`（GIF 目标 `≤ 7.8 MB`）；无 `1×1` 空白帧或无效占位图。
- [ ] 技能光效 / 视频转 GIF 为**纯白不透明底（`#FFFFFF`）**；仅 MOB/NPC 的 `stand`、`move` 允许浅灰透明键透明底。
- [ ] 超大 GIF **未抽帧**，仅按分辨率与色数阶梯压缩。
- [ ] 命名完全符合对应模块规范（如 `<skillCode>.icon.png`、`MOB.<code>.<action>.gif`、`MV<版本>-ann-<编号>-<序号>.jpg`）。
- [ ] 上传前已做增量去重（`prop=imageinfo` / `wiki_image_url`），上传后已对引用页执行 `purge` 且无破图分类残留。
- [ ] Wiki 页面中嵌入 GIF 时**未使用 `|xxxpx|` 缩略图参数**，已通过 CSS 控制尺寸。
