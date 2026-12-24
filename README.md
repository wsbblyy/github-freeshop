# GitHub FreeShop

[中文](#中文) [English](#english) [日本語](#日本語) [한국어](#한국어) [Español](#español) [Français](#français)

## 中文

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

## English

GitHub FreeShop ([https://github.aiserng.com](https://github.aiserng.com)) is a store of real open-source projects. It automatically syncs and categorizes open-source projects on GitHub.

This repository contains only the public interface documentation: the API docs, the skill for AI assistants, and MCP.

- Site: https://github.aiserng.com
- API docs: https://github.aiserng.com/api.html
- Skill: https://github.aiserng.com/skill.md
- MCP: https://github.aiserng.com/mcp

Anyone can call these endpoints for free to search the open-source projects indexed by this site. No sign-up and no API key required. CORS is enabled, so browsers and scripts can call them directly.

## 1. Search projects

Both URLs below behave identically and return JSON:

```http
GET https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5
GET https://github.aiserng.com/api/projects?q=mcp&sort=stars&page_size=5
```

`/api/projects` is an alias of `/api/search`.

### Parameters

| Parameter | Description |
| --- | --- |
| `q` | Search keyword. Matches project name, description, README summary, programming language and topics. Omit to list all projects. |
| `category` | Filter by category, using the names returned by `/api/categories`, e.g. `Awesome 系列`, `AI 与大模型`, `金融`, `交易`. URL-encode it. |
| `source` | Filter by data source, e.g. `gharchive`, `awesome`. |
| `sort` | Sort order: `hot` = recent activity (default), `stars` = most stars, `recent` = project age (newest repositories first), `updated` = most recently updated first, `rank` = source ranking. |
| `page` | Page number, starting at 1. Default 1. |
| `page_size` | Results per page. Default 24, maximum 60. |
| `lang` | Description language: `zh`, `en`, `ja`, `ko`, `es`, `fr`. Returns translated descriptions when translation is enabled. |

### Response fields

| Parameter | Description |
| --- | --- |
| `items` | Array of projects. |
| `total` | Total number of matching projects. |
| `page / page_size / total_pages` | Current page, page size and total pages. |
| `items[].id` | Project id, used to fetch details. |
| `items[].full_name` | GitHub repository full name owner/repo. |
| `items[].description` | Project description; the README summary is used when the original description is empty. |
| `items[].html_url` | GitHub repository URL. |
| `items[].language / category / topics` | Programming language, category and topics. |
| `items[].stars / forks / open_issues` | Star, fork and issue counts. |
| `items[].license_name` | License. |
| `items[].sources` | List of sources the project was indexed from. |
| `items[].synced_at` | Time the project was synced into this site (UTC). |

### curl example

```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```

## 2. Project detail

Get one project by id. Awesome lists additionally return `awesome_items`: the projects listed in the list's README, in README order. Each item includes `position`, `full_name`, `project_id` (null if not indexed) and `html_url`.

```http
GET https://github.aiserng.com/api/projects/<id>?lang=zh
```

## 3. Categories and other endpoints

| Parameter | Description |
| --- | --- |
| `GET /api/categories` | Categories with project counts. Returns `{"categories": [{"name": "…", "count": 123}], "total": …}`. |
| `GET /api/languages` | Available UI and translation languages. |
| `GET /api/health` | Service status and total project count. |
| `GET /api/sync/status` | Sync status. |

## 4. Skill (for AI assistants)

If your AI assistant supports skills, give it the file below so it knows when and how to use this site's free search:

https://github.aiserng.com/skill.md

The skill name is `github-freeshop-search`. Below is the current live file:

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

MCP clients can connect over Streamable HTTP to the endpoint below (JSON-RPC 2.0 over POST). No key required:

```text
https://github.aiserng.com/mcp
```

Supported methods: `initialize`, `ping`, `tools/list`, `tools/call`.

### Tools

| Tool | Description |
| --- | --- |
| `search_projects` | Search projects. Same parameters as the search endpoint: `q`, `category`, `source`, `sort`, `page`, `page_size`, `lang`. |
| `get_project` | Get project details by `id`. Parameters: `id`, `lang`. |
| `list_categories` | List all categories with project counts. |

### Example call

```bash
curl -s https://github.aiserng.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"demo","version":"1.0"}}}'

curl -s https://github.aiserng.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_projects","arguments":{"q":"mcp","page_size":5}}}'
```

Please use responsibly and avoid very high request rates. Search results come from GitHub FreeShop's own index, not from the GitHub API.

## 日本語

GitHub FreeShop（[https://github.aiserng.com](https://github.aiserng.com)）は、本物のオープンソースプロジェクトストアです。GitHub 上のオープンソースプロジェクトを自動で同期し、分類して収録します。

このリポジトリには、API ドキュメント、AI アシスタント向けの skill、MCP といった公開インターフェースの説明だけを置いています。

- サイト：https://github.aiserng.com
- API ドキュメント：https://github.aiserng.com/api.html
- Skill：https://github.aiserng.com/skill.md
- MCP：https://github.aiserng.com/mcp

誰でも無料で、本サイトに収録されたオープンソースプロジェクトを API で検索できます。登録も API キーも不要です。CORS が有効なので、ブラウザやスクリプトから直接呼び出せます。

## 1. プロジェクト検索

以下の 2 つの URL は同じ動作で、JSON を返します：

```http
GET https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5
GET https://github.aiserng.com/api/projects?q=mcp&sort=stars&page_size=5
```

`/api/projects` は `/api/search` のエイリアスです。

### パラメータ

| パラメータ | 説明 |
| --- | --- |
| `q` | 検索キーワード。プロジェクト名、説明、README 要約、言語、トピックに一致します。省略すると全件を返します。 |
| `category` | `/api/categories` が返すカテゴリ名で絞り込みます。例：`Awesome 系列`、`AI 与大模型`、`金融`、`交易`。URL エンコードが必要です。 |
| `source` | データソースで絞り込みます。例：`gharchive`、`awesome`。 |
| `sort` | 並び順：`hot` 最近の人気（既定）、`stars` スター数順、`recent` プロジェクトの新しさ（新しいリポジトリが先）、`updated` 最終更新日時順、`rank` ソース順位。 |
| `page` | ページ番号。1 から始まり、既定は 1。 |
| `page_size` | 1 ページの件数。既定 24、最大 60。 |
| `lang` | 説明の言語：`zh`、`en`、`ja`、`ko`、`es`、`fr`。翻訳が有効な場合、その言語の説明を返します。 |

### レスポンスのフィールド

| パラメータ | 説明 |
| --- | --- |
| `items` | プロジェクトの配列。 |
| `total` | 一致したプロジェクトの総数。 |
| `page / page_size / total_pages` | 現在のページ、1 ページの件数、総ページ数。 |
| `items[].id` | プロジェクト id。詳細取得に使います。 |
| `items[].full_name` | GitHub リポジトリのフルネーム owner/repo。 |
| `items[].description` | プロジェクトの説明。元の説明が空の場合は README 要約を使います。 |
| `items[].html_url` | GitHub リポジトリの URL。 |
| `items[].language / category / topics` | 言語、カテゴリ、トピック。 |
| `items[].stars / forks / open_issues` | スター、フォーク、issue の数。 |
| `items[].license_name` | ライセンス。 |
| `items[].sources` | 収録元の一覧。 |
| `items[].synced_at` | 本サイトに同期された時刻（UTC）。 |

### curl の例

```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```

## 2. プロジェクト詳細

id で 1 件のプロジェクトを取得します。Awesome リストの場合は `awesome_items`（README に掲載されたプロジェクト、README の順序）も返します。 各項目には `position`、`full_name`、`project_id`（未収録の場合は null）、`html_url` が含まれます。

```http
GET https://github.aiserng.com/api/projects/<id>?lang=zh
```

## 3. カテゴリとその他のエンドポイント

| パラメータ | 説明 |
| --- | --- |
| `GET /api/categories` | カテゴリ一覧と各カテゴリの件数。返り値は `{"categories": [{"name": "…", "count": 123}], "total": …}`。 |
| `GET /api/languages` | 利用可能な UI と言語。 |
| `GET /api/health` | サービス状態と総プロジェクト数。 |
| `GET /api/sync/status` | 同期状態。 |

## 4. Skill（AI アシスタント向け）

skill に対応した AI アシスタントには、以下のファイルを渡すと、本サイトの無料検索をいつ、どう使うかがわかります：

https://github.aiserng.com/skill.md

skill の名前は `github-freeshop-search` です。以下は現在公開されているファイルの内容です：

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

MCP クライアントは Streamable HTTP で以下のエンドポイントに接続できます（POST による JSON-RPC 2.0）。キーは不要です：

```text
https://github.aiserng.com/mcp
```

対応メソッド：`initialize`、`ping`、`tools/list`、`tools/call`。

### ツール

| ツール | 説明 |
| --- | --- |
| `search_projects` | プロジェクト検索。パラメータは検索 API と同じ：`q`、`category`、`source`、`sort`、`page`、`page_size`、`lang`。 |
| `get_project` | `id` でプロジェクト詳細を取得。パラメータ：`id`、`lang`。 |
| `list_categories` | 全カテゴリと件数を一覧。 |

### 呼び出し例

```bash
curl -s https://github.aiserng.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"demo","version":"1.0"}}}'

curl -s https://github.aiserng.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_projects","arguments":{"q":"mcp","page_size":5}}}'
```

過度な頻度のリクエストはお控えください。検索結果は GitHub FreeShop 自身のインデックスから返され、GitHub API を直接呼び出したものではありません。

## 한국어

GitHub FreeShop([https://github.aiserng.com](https://github.aiserng.com))은 실제 오픈소스 프로젝트 스토어입니다. GitHub의 오픈소스 프로젝트를 자동으로 동기화하고 분류하여 수록합니다.

이 저장소에는 API 문서, AI 어시스턴트용 skill, MCP 등 공개 인터페이스 설명만 있습니다.

- 사이트: https://github.aiserng.com
- API 문서: https://github.aiserng.com/api.html
- Skill: https://github.aiserng.com/skill.md
- MCP: https://github.aiserng.com/mcp

누구나 무료로 이 사이트에 수록된 오픈소스 프로젝트를 API로 검색할 수 있습니다. 가입이나 API 키가 필요 없습니다. CORS가 활성화되어 있어 브라우저와 스크립트에서 바로 호출할 수 있습니다.

## 1. 프로젝트 검색

아래 두 주소는 동일하게 동작하며 JSON을 반환합니다:

```http
GET https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5
GET https://github.aiserng.com/api/projects?q=mcp&sort=stars&page_size=5
```

`/api/projects`는 `/api/search`의 별칭입니다.

### 파라미터

| 파라미터 | 설명 |
| --- | --- |
| `q` | 검색어. 프로젝트 이름, 설명, README 요약, 프로그래밍 언어, 토픽과 일치합니다. 생략하면 전체 프로젝트를 반환합니다. |
| `category` | `/api/categories`가 반환하는 카테고리 이름으로 필터링합니다. 예: `Awesome 系列`, `AI 与大模型`, `金融`, `交易`. URL 인코딩이 필요합니다. |
| `source` | 데이터 출처로 필터링합니다. 예: `gharchive`, `awesome`. |
| `sort` | 정렬: `hot` 최근 인기(기본), `stars` 스타 많은 순, `recent` 프로젝트 나이(최신 저장소 먼저), `updated` 최근 업데이트순, `rank` 출처 순위. |
| `page` | 페이지 번호. 1부터 시작하며 기본값은 1. |
| `page_size` | 페이지당 개수. 기본 24, 최대 60. |
| `lang` | 설명 언어: `zh`, `en`, `ja`, `ko`, `es`, `fr`. 번역이 켜져 있으면 해당 언어의 설명을 반환합니다. |

### 응답 필드

| 파라미터 | 설명 |
| --- | --- |
| `items` | 프로젝트 배열. |
| `total` | 일치하는 프로젝트 총수. |
| `page / page_size / total_pages` | 현재 페이지, 페이지 크기, 전체 페이지 수. |
| `items[].id` | 프로젝트 id. 상세 조회에 사용합니다. |
| `items[].full_name` | GitHub 저장소 전체 이름 owner/repo. |
| `items[].description` | 프로젝트 설명. 원래 설명이 비어 있으면 README 요약을 사용합니다. |
| `items[].html_url` | GitHub 저장소 주소. |
| `items[].language / category / topics` | 프로그래밍 언어, 카테고리, 토픽. |
| `items[].stars / forks / open_issues` | 스타, 포크, 이슈 수. |
| `items[].license_name` | 라이선스. |
| `items[].sources` | 수록 출처 목록. |
| `items[].synced_at` | 이 사이트에 동기화된 시각(UTC). |

### curl 예시

```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```

## 2. 프로젝트 상세

id로 프로젝트 하나를 조회합니다. Awesome 목록은 README에 수록된 프로젝트를 README 순서대로 담은 `awesome_items`를 추가로 반환합니다. 각 항목에는 `position`, `full_name`, `project_id`(수록되지 않은 경우 null), `html_url`이 포함됩니다.

```http
GET https://github.aiserng.com/api/projects/<id>?lang=zh
```

## 3. 카테고리 및 기타 엔드포인트

| 파라미터 | 설명 |
| --- | --- |
| `GET /api/categories` | 카테고리 목록과 각 카테고리의 프로젝트 수. 반환값: `{"categories": [{"name": "…", "count": 123}], "total": …}` |
| `GET /api/languages` | 사용 가능한 UI 및 번역 언어. |
| `GET /api/health` | 서비스 상태와 전체 프로젝트 수. |
| `GET /api/sync/status` | 동기화 상태. |

## 4. Skill (AI 어시스턴트용)

skill을 지원하는 AI 어시스턴트에 아래 파일을 알려 주면 이 사이트의 무료 검색을 언제 어떻게 사용할지 알 수 있습니다:

https://github.aiserng.com/skill.md

skill 이름은 `github-freeshop-search`입니다. 아래는 현재 공개된 파일의 내용입니다:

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

MCP 클라이언트는 Streamable HTTP로 아래 엔드포인트에 연결할 수 있습니다(POST 방식 JSON-RPC 2.0). 키가 필요 없습니다:

```text
https://github.aiserng.com/mcp
```

지원 메서드: `initialize`, `ping`, `tools/list`, `tools/call`.

### 도구

| 도구 | 설명 |
| --- | --- |
| `search_projects` | 프로젝트 검색. 파라미터는 검색 API와 동일: `q`, `category`, `source`, `sort`, `page`, `page_size`, `lang`. |
| `get_project` | id로 프로젝트 상세 조회. 파라미터: `id`, `lang`. |
| `list_categories` | 모든 카테고리와 프로젝트 수 목록. |

### 호출 예시

```bash
curl -s https://github.aiserng.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"demo","version":"1.0"}}}'

curl -s https://github.aiserng.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_projects","arguments":{"q":"mcp","page_size":5}}}'
```

과도한 빈도의 요청은 삼가 주세요. 검색 결과는 GitHub FreeShop 자체 인덱스에서 오며, GitHub API를 직접 호출한 것이 아닙니다.

## Español

GitHub FreeShop ([https://github.aiserng.com](https://github.aiserng.com)) es una tienda de proyectos open source reales. Sincroniza y clasifica automáticamente los proyectos open source de GitHub.

Este repositorio contiene solo la documentación de la interfaz pública: la documentación de la API, el skill para asistentes de IA y MCP.

- Sitio: https://github.aiserng.com
- Documentación de la API: https://github.aiserng.com/api.html
- Skill: https://github.aiserng.com/skill.md
- MCP: https://github.aiserng.com/mcp

Cualquiera puede usar estas API gratis para buscar los proyectos open source indexados en este sitio. No hace falta registrarse ni usar una clave API. CORS está habilitado, así que navegadores y scripts pueden llamarlas directamente.

## 1. Buscar proyectos

Las dos URL siguientes funcionan igual y devuelven JSON:

```http
GET https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5
GET https://github.aiserng.com/api/projects?q=mcp&sort=stars&page_size=5
```

`/api/projects` es un alias de `/api/search`.

### Parámetros

| Parámetro | Descripción |
| --- | --- |
| `q` | Palabra clave. Coincide con nombre, descripción, resumen del README, lenguaje de programación y temas. Si se omite, devuelve todos los proyectos. |
| `category` | Filtra por categoría, usando los nombres que devuelve `/api/categories`, p. ej. `Awesome 系列`, `AI 与大模型`, `金融`, `交易`. Hay que codificarlo en la URL. |
| `source` | Filtra por fuente de datos, p. ej. `gharchive`, `awesome`. |
| `sort` | Orden: `hot` = actividad reciente (por defecto), `stars` = más estrellas, `recent` = antigüedad del proyecto (repositorios más nuevos primero), `updated` = actualizados más recientemente primero, `rank` = ranking de fuente. |
| `page` | Número de página, desde 1. Por defecto 1. |
| `page_size` | Resultados por página. Por defecto 24, máximo 60. |
| `lang` | Idioma de la descripción: `zh`, `en`, `ja`, `ko`, `es`, `fr`. Devuelve descripciones traducidas cuando la traducción está activada. |

### Campos de la respuesta

| Parámetro | Descripción |
| --- | --- |
| `items` | Array de proyectos. |
| `total` | Total de proyectos coincidentes. |
| `page / page_size / total_pages` | Página actual, tamaño de página y total de páginas. |
| `items[].id` | Id del proyecto, usado para obtener el detalle. |
| `items[].full_name` | Nombre completo del repositorio owner/repo. |
| `items[].description` | Descripción del proyecto; si la original está vacía se usa el resumen del README. |
| `items[].html_url` | URL del repositorio en GitHub. |
| `items[].language / category / topics` | Lenguaje, categoría y temas. |
| `items[].stars / forks / open_issues` | Número de estrellas, forks e issues. |
| `items[].license_name` | Licencia. |
| `items[].sources` | Fuentes desde las que se indexó. |
| `items[].synced_at` | Momento de sincronización en este sitio (UTC). |

### Ejemplo con curl

```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```

## 2. Detalle del proyecto

Obtiene un proyecto por id. Las listas Awesome devuelven además `awesome_items`: los proyectos listados en el README de la lista, en el orden del README. Cada elemento incluye `position`, `full_name`, `project_id` (null si no está indexado) y `html_url`.

```http
GET https://github.aiserng.com/api/projects/<id>?lang=zh
```

## 3. Categorías y otros endpoints

| Parámetro | Descripción |
| --- | --- |
| `GET /api/categories` | Categorías con número de proyectos. Devuelve `{"categories": [{"name": "…", "count": 123}], "total": …}`. |
| `GET /api/languages` | Idiomas disponibles. |
| `GET /api/health` | Estado del servicio y total de proyectos. |
| `GET /api/sync/status` | Estado de sincronización. |

## 4. Skill (para asistentes de IA)

Si tu asistente de IA admite skills, dale el siguiente archivo para que sepa cuándo y cómo usar la búsqueda gratuita de este sitio:

https://github.aiserng.com/skill.md

El nombre del skill es `github-freeshop-search`. A continuación está el contenido actual del archivo publicado:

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

Los clientes MCP pueden conectarse por Streamable HTTP al endpoint siguiente (JSON-RPC 2.0 por POST). No requiere clave:

```text
https://github.aiserng.com/mcp
```

Métodos admitidos: `initialize`, `ping`, `tools/list`, `tools/call`.

### Herramientas

| Herramienta | Descripción |
| --- | --- |
| `search_projects` | Buscar proyectos. Mismos parámetros que el endpoint de búsqueda: `q`, `category`, `source`, `sort`, `page`, `page_size`, `lang`. |
| `get_project` | Detalle de un proyecto por `id`. Parámetros: `id`, `lang`. |
| `list_categories` | Lista todas las categorías con su número de proyectos. |

### Ejemplo de llamada

```bash
curl -s https://github.aiserng.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"demo","version":"1.0"}}}'

curl -s https://github.aiserng.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_projects","arguments":{"q":"mcp","page_size":5}}}'
```

Úsalo de forma responsable y evita frecuencias de petición muy altas. Los resultados de búsqueda proceden del índice propio de GitHub FreeShop, no de una llamada directa a la API de GitHub.

## Français

GitHub FreeShop ([https://github.aiserng.com](https://github.aiserng.com)) est une boutique de vrais projets open source. Elle synchronise et classe automatiquement les projets open source de GitHub.

Ce dépôt contient uniquement la documentation de l'interface publique : la documentation de l'API, le skill pour les assistants IA et MCP.

- Site : https://github.aiserng.com
- Documentation de l'API : https://github.aiserng.com/api.html
- Skill : https://github.aiserng.com/skill.md
- MCP : https://github.aiserng.com/mcp

Tout le monde peut appeler gratuitement ces API pour rechercher les projets open source indexés sur ce site. Aucune inscription ni clé API n'est nécessaire. CORS est activé, les navigateurs et scripts peuvent donc les appeler directement.

## 1. Rechercher des projets

Les deux URL ci-dessous fonctionnent de façon identique et renvoient du JSON :

```http
GET https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5
GET https://github.aiserng.com/api/projects?q=mcp&sort=stars&page_size=5
```

`/api/projects` est un alias de `/api/search`.

### Paramètres

| Paramètre | Description |
| --- | --- |
| `q` | Mot-clé. Correspond au nom, à la description, au résumé du README, au langage et aux topics. Omis, renvoie tous les projets. |
| `category` | Filtre par catégorie, avec les noms renvoyés par `/api/categories`, ex. `Awesome 系列`, `AI 与大模型`, `金融`, `交易`. Il faut l'encoder dans l'URL. |
| `source` | Filtre par source de données, ex. `gharchive`, `awesome`. |
| `sort` | Tri : `hot` = activité récente (défaut), `stars` = plus d'étoiles, `recent` = âge du projet (dépôts les plus récents d'abord), `updated` = mis à jour le plus récemment d'abord, `rank` = classement de source. |
| `page` | Numéro de page, à partir de 1. Défaut 1. |
| `page_size` | Résultats par page. Défaut 24, maximum 60. |
| `lang` | Langue de la description : `zh`, `en`, `ja`, `ko`, `es`, `fr`. Renvoie des descriptions traduites si la traduction est activée. |

### Champs de la réponse

| Paramètre | Description |
| --- | --- |
| `items` | Tableau de projets. |
| `total` | Nombre total de projets correspondants. |
| `page / page_size / total_pages` | Page courante, taille de page et nombre total de pages. |
| `items[].id` | Id du projet, utilisé pour le détail. |
| `items[].full_name` | Nom complet du dépôt owner/repo. |
| `items[].description` | Description du projet ; le résumé du README est utilisé si la description d'origine est vide. |
| `items[].html_url` | URL du dépôt GitHub. |
| `items[].language / category / topics` | Langage, catégorie et topics. |
| `items[].stars / forks / open_issues` | Nombre d'étoiles, de forks et d'issues. |
| `items[].license_name` | Licence. |
| `items[].sources` | Sources d'indexation. |
| `items[].synced_at` | Date de synchronisation sur ce site (UTC). |

### Exemple curl

```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```

## 2. Détail d'un projet

Récupère un projet par id. Les listes Awesome renvoient en plus `awesome_items` : les projets listés dans le README de la liste, dans l'ordre du README. Chaque élément contient `position`, `full_name`, `project_id` (null s'il n'est pas indexé) et `html_url`.

```http
GET https://github.aiserng.com/api/projects/<id>?lang=zh
```

## 3. Catégories et autres endpoints

| Paramètre | Description |
| --- | --- |
| `GET /api/categories` | Catégories avec le nombre de projets. Renvoie `{"categories": [{"name": "…", "count": 123}], "total": …}`. |
| `GET /api/languages` | Langues disponibles. |
| `GET /api/health` | État du service et nombre total de projets. |
| `GET /api/sync/status` | État de la synchronisation. |

## 4. Skill (pour assistants IA)

Si votre assistant IA prend en charge les skills, donnez-lui le fichier ci-dessous pour qu'il sache quand et comment utiliser la recherche gratuite de ce site :

https://github.aiserng.com/skill.md

Le nom du skill est `github-freeshop-search`. Voici le contenu actuel du fichier publié :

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

Les clients MCP peuvent se connecter en Streamable HTTP à l'endpoint ci-dessous (JSON-RPC 2.0 en POST). Aucune clé requise :

```text
https://github.aiserng.com/mcp
```

Méthodes prises en charge : `initialize`, `ping`, `tools/list`, `tools/call`.

### Outils

| Outil | Description |
| --- | --- |
| `search_projects` | Rechercher des projets. Mêmes paramètres que l'endpoint de recherche : `q`, `category`, `source`, `sort`, `page`, `page_size`, `lang`. |
| `get_project` | Détail d'un projet par `id`. Paramètres : `id`, `lang`. |
| `list_categories` | Liste toutes les catégories avec leur nombre de projets. |

### Exemple d'appel

```bash
curl -s https://github.aiserng.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"demo","version":"1.0"}}}'

curl -s https://github.aiserng.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_projects","arguments":{"q":"mcp","page_size":5}}}'
```

Merci d'utiliser ce service raisonnablement et d'éviter des fréquences de requêtes très élevées. Les résultats de recherche proviennent de l'index propre de GitHub FreeShop, et non d'un appel direct à l'API GitHub.
