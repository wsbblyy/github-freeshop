# GitHub FreeShop

GitHub FreeShop（[https://github.aiserng.com](https://github.aiserng.com)）是一个真实开源项目商店，自动同步并分类收录 GitHub 上的开源项目。

本仓库只放公开接口说明，包括 API 文档、给 AI 助手用的 skill，以及 MCP。

- 站点：https://github.aiserng.com
- API 说明页：https://github.aiserng.com/api.html
- Skill：https://github.aiserng.com/skill.md
- MCP：https://github.aiserng.com/mcp

任何人都可以免费调用这些接口搜索本站已收录的开源项目，不需要注册，也不需要 API key。接口支持跨域（CORS），浏览器和脚本都可以直接调用。

## 1. 搜索项目

下面两个地址行为完全一致，返回 JSON：

```http
GET https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5
GET https://github.aiserng.com/api/projects?q=mcp&sort=stars&page_size=5
```

`/api/projects` 是 `/api/search` 的别名。

### 参数

| 参数 | 说明 |
| --- | --- |
| `q` | 搜索关键词，匹配项目名称、简介、README 总结、编程语言和标签。不填则返回全部项目。 |
| `category` | 按分类筛选，使用 `/api/categories` 返回的分类名，例如 `Awesome 系列`、`AI 与大模型`、`金融`、`交易`。需要 URL 编码。 |
| `source` | 按数据来源筛选，例如 `gharchive`、`awesome`。 |
| `sort` | 排序：`hot` 近期热度（默认）、`stars` 星标最多、`recent` 项目年龄（新项目在前）、`updated` 最近更新时间（最近更新的在前）、`rank` 来源排名。 |
| `page` | 页码，从 1 开始，默认 1。 |
| `page_size` | 每页数量，默认 24，最大 60。 |
| `lang` | 简介语言：`zh`、`en`、`ja`、`ko`、`es`、`fr`。开启翻译时返回对应语言的简介。 |

### 返回字段

| 字段 | 说明 |
| --- | --- |
| `items` | 项目数组。 |
| `total` | 匹配的项目总数。 |
| `page` / `page_size` / `total_pages` | 当前页、每页数量、总页数。 |
| `items[].id` | 项目 id，用于获取详情。 |
| `items[].full_name` | GitHub 仓库全名 `owner/repo`。 |
| `items[].description` | 项目简介；原简介为空时使用 README 总结。 |
| `items[].html_url` | GitHub 仓库地址。 |
| `items[].language` / `category` / `topics` | 编程语言、分类、标签。 |
| `items[].stars` / `forks` / `open_issues` | 星标、fork、issue 数。 |
| `items[].license_name` | 许可证。 |
| `items[].sources` | 收录来源列表。 |
| `items[].synced_at` | 同步进本站的时间（UTC）。 |

### curl 示例

```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```

## 2. 项目详情

按 id 获取单个项目。Awesome 系列项目会额外返回 `awesome_items`，即该清单 README 中收录的项目，按 README 顺序排列。每一项包含 `position`、`full_name`、`project_id`（未收录时为 null）和 `html_url`。

```http
GET https://github.aiserng.com/api/projects/<id>?lang=zh
```

## 3. 分类与其他接口

| 接口 | 说明 |
| --- | --- |
| `GET /api/categories` | 分类列表及每个分类的项目数。返回 `{"categories": [{"name": "…", "count": 123}], "total": …}`。 |
| `GET /api/languages` | 可用的界面与翻译语言。 |
| `GET /api/health` | 服务状态与项目总数。 |
| `GET /api/sync/status` | 同步状态。 |

## 4. Skill（给 AI 助手使用）

如果你的 AI 助手支持 skill，可以把下面这个文件交给它，它就知道什么时候、怎样调用本站的免费搜索：

https://github.aiserng.com/skill.md

skill 名称是 `github-freeshop-search`。下面是当前线上文件的内容：

````markdown
---
name: github-freeshop-search
description: Search open-source GitHub projects indexed by GitHub FreeShop (https://github.aiserng.com) through its free public API, with no API key. Use when the user wants to find open-source projects, libraries, tools, Awesome lists, or projects in a category such as AI, finance or trading, or asks about projects listed on GitHub FreeShop.
---

# GitHub FreeShop Search

GitHub FreeShop (https://github.aiserng.com) is a catalog of real open-source GitHub projects, synced automatically and grouped into categories. It offers a free public search API. No sign-up, no API key, no authentication headers.

- API docs: https://github.aiserng.com/api.html
- This skill: https://github.aiserng.com/skill.md
- MCP endpoint (Streamable HTTP, JSON-RPC 2.0): https://github.aiserng.com/mcp

## When to use

- The user asks to find open-source projects, libraries, frameworks, tools or Awesome lists.
- The user asks what projects GitHub FreeShop has in a category (for example AI, finance, trading, developer tools).
- The user wants details of a project listed on GitHub FreeShop, or the projects contained in an Awesome list.

## Search projects

```
GET https://github.aiserng.com/api/search
```

`GET https://github.aiserng.com/api/projects` behaves identically.

Example:

```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```

### Parameters (all optional)

| Parameter | Description |
| --- | --- |
| `q` | Keyword. Matches repository name, description, README summary, programming language and topics. |
| `category` | Category name exactly as returned by `/api/categories` (Chinese names, e.g. `Awesome 系列`, `AI 与大模型`, `金融`, `交易`, `开发工具`). URL-encode it. |
| `source` | Data source filter, e.g. `gharchive`, `awesome`. |
| `sort` | `hot` recent activity (default), `stars` most stars, `recent` project age (newest repositories first), `updated` most recently updated first, `rank` source ranking. |
| `page` | Page number from 1 (default 1). |
| `page_size` | Results per page, default 24, max 60. |
| `lang` | Description language: `zh`, `en`, `ja`, `ko`, `es`, `fr`. |

### Response

```json
{
  "items": [
    {
      "id": 56,
      "full_name": "owner/repo",
      "description": "…",
      "html_url": "https://github.com/owner/repo",
      "language": "Rust",
      "category": "开发工具",
      "topics": ["…"],
      "stars": 611,
      "forks": 645,
      "license_name": "MIT",
      "sources": ["gharchive"]
    }
  ],
  "total": 1556,
  "page": 1,
  "page_size": 5,
  "total_pages": 312
}
```

Use `items[].id` to fetch details, and `items[].html_url` to link the user to GitHub.

## Project details

```
GET https://github.aiserng.com/api/projects/{id}?lang=zh
```

Returns one project. For Awesome lists it also returns `awesome_items`: the projects listed in that list's README, in README order, each with `position`, `full_name`, `project_id` (null if not indexed) and `html_url`.

## Categories

```
GET https://github.aiserng.com/api/categories
```

Returns `{"categories": [{"name": "…", "count": 123}], "total": …}`.

## MCP

If your client supports MCP, connect to `https://github.aiserng.com/mcp` over Streamable HTTP (POST JSON-RPC 2.0, no key). Tools:

- `search_projects` — arguments `q`, `category`, `source`, `sort`, `page`, `page_size`, `lang` (same meaning as above).
- `get_project` — arguments `id` (required), `lang`.
- `list_categories` — no arguments.

```bash
curl -s https://github.aiserng.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_projects","arguments":{"q":"trading","sort":"stars","page_size":5}}}'
```

## Notes

- Results come from GitHub FreeShop's own index, not from the GitHub API.
- Please keep request rates reasonable.
````

## 5. MCP

支持 MCP 的客户端可以通过 Streamable HTTP 连接下面的地址（JSON-RPC 2.0，POST 请求），无需密钥：

```text
https://github.aiserng.com/mcp
```

支持的方法：`initialize`、`ping`、`tools/list`、`tools/call`。

### 工具

| 工具 | 说明 |
| --- | --- |
| `search_projects` | 搜索项目，参数与搜索接口相同：`q`、`category`、`source`、`sort`、`page`、`page_size`、`lang`。 |
| `get_project` | 按 id 获取项目详情，参数 `id`、`lang`。 |
| `list_categories` | 列出所有分类及项目数。 |

### 调用示例

```bash
curl -s https://github.aiserng.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"demo","version":"1.0"}}}'

curl -s https://github.aiserng.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_projects","arguments":{"q":"mcp","page_size":5}}}'
```

请合理使用，避免过高频率的请求。搜索结果来自 GitHub FreeShop 自己的索引，不是直接调用 GitHub API。
