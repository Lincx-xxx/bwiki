# B 站冒险岛 Wiki 接口对接

站点：`https://wiki.biligame.com/maplestory/api.php`（MediaWiki 1.37.0）
已确认可用扩展：SemanticMediaWiki 4.0、SemanticResultFormats 3.2、CirrusSearch 6.5.4、Elastica 6.1.3、
PageForms、Widgets、Scribunto、Tabber、CategoryTree、DynamicPageList、ParserFunctions。

> 站点前置 EdgeOne WAF：必须携带浏览器 UA、`Referer: https://wiki.biligame.com/maplestory/首页`、
> `X-Requested-With: XMLHttpRequest`，否则返回 HTML 拦截页。`MediaWikiClient` 已内置这些头与 Cookie。

## 通用约定

- 全部接口 `POST`，`Content-Type: application/json`
- 请求成功返回 api.php 原始 JSON（`format=json&formatversion=2`）
- 失败返回 `400` + `{"success":false,"code":"...","message":"..."}`
- 多值参数用 `|` 分隔（如 `titles=A|B`）
- 写操作自动获取并缓存 `csrftoken`，失效时自动刷新重试一次

## 接口清单

| 接口 | 对应 action | 说明 |
|---|---|---|
| `POST /api/mw/siteinfo` | `query&meta=siteinfo` | 站点元数据、命名空间、扩展、用户组 |
| `POST /api/mw/tokens` | `query&meta=tokens` | csrf / login / patrol 令牌 |
| `POST /api/mw/query` | `query` | 通用查询，prop/list/meta/generator 任意组合 |
| `POST /api/mw/parse` | `parse` | 解析页面或 wikitext 为 HTML / 结构 |
| `POST /api/mw/page` | `query&prop=...` | 页面 wikitext 或全量元信息 |
| `POST /api/mw/search` | `query&list=search` | CirrusSearch 全文检索 |
| `POST /api/mw/opensearch` | `opensearch` | 标题前缀补全 |
| `POST /api/mw/image` | `query&prop=imageinfo` | 文件 URL、尺寸、MIME、元数据 |
| `POST /api/mw/category` | `query&list=categorymembers` | 分类成员 |
| `POST /api/mw/recent-changes` | `query&list=recentchanges` | 最近更改 |
| `POST /api/mw/compare` | `compare` | 版本差异 |
| `POST /api/mw/expand-templates` | `expandtemplates` | 展开模板与解析器函数 |
| `POST /api/mw/edit` | `edit` | 整页覆盖 / 追加 / 前置写入 |
| `POST /api/mw/delete` | `delete` | 删除页面 |
| `POST /api/mw/move` | `move` | 移动页面 |
| `POST /api/mw/upload` | `upload` | 上传文件（本地路径或 Base64） |
| `POST /api/mw/purge` | `purge` | 刷新页面缓存 |
| `POST /api/mw/smw/ask` | `ask` | SemanticMediaWiki 语义查询 |
| `POST /api/mw/smw/browse` | `smwbrowse` | 语义数据浏览 |
| `POST /api/mw/raw` | 任意 | 任意 action 透传 |

## 参数说明

### `/api/mw/query`

| 字段 | 类型 | 必填 | 说明 |
|---|---|:--:|---|
| titles | String | | 页面标题，`|` 分隔 |
| pageids | String | | 页面 ID |
| revids | String | | 版本 ID |
| prop | String | | `info|revisions|categories|images|imageinfo|links|linkshere|extlinks|templates|pageprops|categoryinfo` |
| list | String | | `search|allpages|categorymembers|recentchanges|logevents|allimages|allcategories|allusers|prefixsearch|random|embeddedin|imageusage|exturlusage|usercontribs|blocks|protectedtitles|tags` |
| meta | String | | `siteinfo|userinfo|tokens|filerepoinfo|languageinfo|allmessages` |
| generator | String | | `search|categorymembers|allpages` 等 |
| limit | Integer | | 条数上限 |
| redirects | Boolean | | 自动跟随重定向 |
| continueFrom | String | | 上一次返回的 `continue` 拼接串，用于翻页 |
| extra | Object | | 其余参数直接并入请求 |

### `/api/mw/parse`

| 字段 | 类型 | 必填 | 说明 |
|---|---|:--:|---|
| title | String | | 页面标题 |
| text | String | | 直接解析的 wikitext |
| revid / pageid | Long | | 指定版本 |
| section | String | | 段落序号 |
| prop | String | | `wikitext|text|sections|categories|links|images|templates|externallinks|displaytitle` |

### `/api/mw/edit`

| 字段 | 类型 | 必填 | 说明 |
|---|---|:--:|---|
| title | String | ✅ | 页面标题 |
| text | String | | 整页内容 |
| appendText | String | | 追加到末尾 |
| prependText | String | | 插入到开头 |
| section | String | | 段落序号，`new` 为新段落 |
| summary | String | | 编辑摘要 |
| minor / bot | Boolean | | 小编辑 / 机器人编辑 |
| baseRevId | Long | | 冲突检测基准版本 |

### `/api/mw/upload`

| 字段 | 类型 | 必填 | 说明 |
|---|---|:--:|---|
| filename | String | ✅ | 目标文件名 |
| localPath | String | | 本地文件绝对路径 |
| base64 | String | | 文件 Base64 内容（与 localPath 二选一） |
| text | String | | 文件描述页内容 |
| comment | String | | 上传摘要 |

### `/api/mw/smw/ask`

| 字段 | 类型 | 必填 | 说明 |
|---|---|:--:|---|
| query | String | ✅ | SMW 查询语句，如 `[[Category:技能]]|?技能名|limit=10` |
| limit / offset / sort / order / mainlabel | | | 自动拼进 query 串 |

## 示例

```bash
# 检索
curl -s -X POST http://127.0.0.1:10502/api/mw/search \
  -H 'Content-Type: application/json' \
  -d '{"search":"技能 系数","limit":5,"namespace":0}'

# 读页面 wikitext
curl -s -X POST http://127.0.0.1:10502/api/mw/page \
  -H 'Content-Type: application/json' \
  -d '{"title":"首页","contentOnly":true}'

# 追加内容
curl -s -X POST http://127.0.0.1:10502/api/mw/edit \
  -H 'Content-Type: application/json' \
  -d '{"title":"沙盒","appendText":"\n测试追加","summary":"agent 追加"}'

# 文件信息
curl -s -X POST http://127.0.0.1:10502/api/mw/image \
  -H 'Content-Type: application/json' \
  -d '{"title":"文件:0.1古迹.jpg","width":300}'

# 语义查询
curl -s -X POST http://127.0.0.1:10502/api/mw/smw/ask \
  -H 'Content-Type: application/json' \
  -d '{"query":"[[Category:技能]]|?技能名","limit":5}'
```

## 已验证行为

- `query`：`info`/`revisions`/`categories`/`categoryinfo`/`images`/`imageinfo`/`links`/`linkshere`/`extlinks`/`templates`/`pageprops` 均可用
- 未安装 `TextExtracts`：`prop=extracts` 不可用
- `prop=deletedrevisions` 需权限；`prop=contributors` 需 `pcgroup` 参数
- `list=search` 走 CirrusSearch，支持 `insource:`、`hastemplate:`、`intitle:`
- `action=ask` 仅认 `query`，其余参数会触发 `unrecognizedparams` 警告
