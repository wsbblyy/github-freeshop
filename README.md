# GitHub FreeShop

真实开源项目商店，自动同步并分类收录 GitHub 上的开源项目。站点：[https://github.aiserng.com](https://github.aiserng.com)

[中文](#中文) · [English](#english) · [日本語](#日本語) · [한국어](#한국어) · [Español](#español) · [Français](#français)

## 中文

### 这是什么

GitHub FreeShop（[https://github.aiserng.com](https://github.aiserng.com)）是一个真实开源项目商店。它把 GitHub 上的开源项目同步到自己的目录中，自动归入分类，方便按主题浏览、搜索和比较。

收录数量会随同步变化。页头会显示当前已收录的项目数，以及正在同步或最近一次同步的状态。

### 主要功能

#### 浏览与搜索

首页用卡片展示项目。每张卡片包含项目名称、`owner/repo`、简介、编程语言和分类，并显示星标、Fork 和近期活跃情况，最多列出四个标签。

搜索框可以按项目名称、简介、编程语言或标签查找。点击卡片进入该项目的详情页；卡片上的「前往 GitHub 仓库」按钮会在新标签页打开对应的 GitHub 页面。列表支持分页。

#### 分类

首页上方是分类标签，每个标签显示该分类的项目数。选择「全部」可以查看所有分类。当前分类包括：

AI 与大模型、开发工具、数据与自动化、Web 与前端、效率与桌面、后端与基础设施、Awesome 系列、安全与网络、金融、多媒体与设计、游戏、物联网与硬件、学习与教程、社交与通讯、交易、商业与管理、操作系统与系统、科学与研究、其他开源。

#### 排序

列表可以按以下方式排序：

- 近期热度（默认）
- 星标最多
- 项目年龄
- 最近更新时间

#### 项目详情与 Awesome 清单

详情页显示项目名称、`owner/repo`、简介、分类、编程语言和许可证，以及星标、Fork、Open Issues 和近期活跃事件。页面提供「前往 GitHub 仓库」按钮；如果项目设置了主页，还会提供「访问项目主页」按钮。

Awesome 系列的清单如果已经解析出 README 内容，详情页会有「README 收录的项目」一节，按该清单 README 中的顺序列出其中的项目。已经收录进本站的项目可以点进本站详情，每一项也可以打开对应的 GitHub 页面。

#### 多语言

界面支持六种语言：中文、English、日本語、한국어、Español 和 Français。右上角可以切换语言，分类名称也会显示为对应语言。

项目简介可以按需翻译成当前界面语言。详情页在显示译文时会标注「已自动翻译」，并可以在译文和原文之间切换。

#### 持续同步

站点会定时从多个开源数据来源同步项目，并更新项目信息和分类。页头的收录数量和同步状态会随之更新。

浏览列表时，页面大约每 30 秒静默刷新一次。刷新会更新当前卡片里的信息，但不会插入新卡片，也不会移除或重排正在查看的卡片。更换搜索词、分类、排序、页码或语言时，列表会重新加载。

### 开始使用

1. 打开 [https://github.aiserng.com](https://github.aiserng.com)。
2. 在搜索框输入关键词，或点选一个分类。
3. 选择排序方式，浏览项目卡片。
4. 点击卡片查看详情。需要查看源码时，使用「前往 GitHub 仓库」。
5. 如果打开的是 Awesome 清单，可以在详情页的「README 收录的项目」中继续查看清单里的项目。
6. 需要其他界面语言时，在右上角切换。

### 开发者接入

除了网页，也可以通过免费的公开接口搜索本站已收录的项目。不需要注册，也不需要 API key。完整说明见 [API 说明页](https://github.aiserng.com/api.html)。

#### 免费搜索 API

搜索项目：

```http
GET https://github.aiserng.com/api/search
```

`GET https://github.aiserng.com/api/projects` 与它相同。

常用参数都可以省略：

| 参数 | 说明 |
| --- | --- |
| `q` | 关键词，匹配项目名称、简介、README 总结、编程语言和标签。 |
| `category` | 分类名，使用 `/api/categories` 返回的中文名称，需要 URL 编码。 |
| `sort` | `hot` 近期热度（默认）、`stars` 星标最多、`recent` 项目年龄（较新的项目在前）、`updated` 最近更新时间。 |
| `page` / `page_size` | 页码从 1 开始。每页默认 24 条，最大 60 条。 |
| `lang` | 简介语言：`zh`、`en`、`ja`、`ko`、`es`、`fr`。 |

```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```

项目详情：

```http
GET https://github.aiserng.com/api/projects/<id>
```

可以用 `lang` 指定简介语言。Awesome 清单的详情会额外返回 `awesome_items`，即该清单 README 中的项目，按 README 顺序排列。

其他接口：

| 接口 | 说明 |
| --- | --- |
| `GET /api/categories` | 分类列表及各分类的项目数。 |
| `GET /api/languages` | 可用语言。 |
| `GET /api/health` | 服务状态与项目总数。 |
| `GET /api/sync/status` | 同步状态。 |

接口支持跨域，浏览器和脚本都可以直接调用。搜索结果来自本站自己的索引，不是直接调用 GitHub API。请避免过高频率的请求。

#### Skill

支持 skill 的 AI 助手可以读取 [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)。这个 skill 的名称是 `github-freeshop-search`。它说明助手在什么情况下搜索本站，以及如何调用搜索、详情和分类。

#### MCP

支持 MCP 的客户端可以通过 Streamable HTTP 连接下面的地址。请求使用 JSON-RPC 2.0，以 POST 发送，不需要密钥。

```text
https://github.aiserng.com/mcp
```

提供三个工具：

| 工具 | 说明 |
| --- | --- |
| `search_projects` | 搜索项目，参数与搜索接口相同。 |
| `get_project` | 按 id 获取项目详情。`id` 必填，可以用 `lang` 指定简介语言。 |
| `list_categories` | 列出分类及各分类的项目数。 |

### 相关链接

- 站点：https://github.aiserng.com
- API 说明页：https://github.aiserng.com/api.html
- Skill：https://github.aiserng.com/skill.md
- MCP：https://github.aiserng.com/mcp


## English

### What it is

GitHub FreeShop ([https://github.aiserng.com](https://github.aiserng.com)) is a storefront for real open-source projects. It syncs open-source projects from GitHub into its own catalog and sorts them into categories, so you can browse, search, and compare them by topic.

The number of indexed projects changes as syncing continues. The header shows the current count, and whether a sync is running or when the last sync finished.

### Main features

#### Browsing and search

The home page lists projects as cards. Each card shows the project name, `owner/repo`, description, programming language, and category, along with stars, forks, and recent activity, and up to four topics.

The search box matches the project name, description, programming language, or topics. Clicking a card opens that project’s detail page. The “Open on GitHub” button on the card opens the GitHub repository in a new tab. The list is paginated.

#### Categories

Category pills sit above the list, and each pill shows how many projects it contains. Choose “All” to see every category. The current categories are:

AI & LLMs, Dev Tools, Data & Automation, Web & Frontend, Productivity & Desktop, Backend & Infra, Awesome Lists, Security & Networking, Finance, Media & Design, Games, IoT & Hardware, Learning & Tutorials, Social & Communication, Trading, Business & Management, OS & System, Science & Research, and Other Open Source.

#### Sorting

The list can be sorted by:

- Trending (default)
- Most Stars
- Project Age
- Recently Updated

#### Project details and Awesome lists

The detail page shows the project name, `owner/repo`, description, category, programming language, and license, plus stars, forks, open issues, and recent activity events. It has an “Open on GitHub” button, and a “Visit Homepage” button when the project has a homepage.

For an Awesome list whose README has been parsed, the detail page includes a “Projects listed in this README” section. It lists the projects from that README in the same order. Projects already indexed by this site link to their detail page here, and each entry can also open the corresponding GitHub page.

#### Languages

The interface is available in six languages: 中文, English, 日本語, 한국어, Español, and Français. You can switch languages in the top-right corner, and category names are shown in the selected language.

Project descriptions can be translated into the current interface language on demand. When a translation is shown, the detail page marks it as “Auto-translated” and lets you switch between the translation and the original.

#### Ongoing sync

The site periodically syncs projects from several open-source data sources and updates project information and categories. The indexed count and sync status in the header update as well.

While you browse the list, the page quietly refreshes about every 30 seconds. The refresh updates information inside the cards already on screen, but it does not insert new cards, and it does not remove or reorder the cards you are viewing. Changing the search, category, sort, page, or language reloads the list.

### Getting started

1. Open [https://github.aiserng.com](https://github.aiserng.com).
2. Type a keyword in the search box, or choose a category.
3. Pick a sort order and browse the cards.
4. Click a card to open its details. To see the source, use “Open on GitHub”.
5. If you opened an Awesome list, use “Projects listed in this README” on the detail page to continue through the projects in that list.
6. To use another interface language, switch it in the top-right corner.

### Developer access

Besides the website, you can search the indexed projects through a free public API. No sign-up and no API key are required. Full documentation is on the [API page](https://github.aiserng.com/api.html).

#### Free search API

Search projects:

```http
GET https://github.aiserng.com/api/search
```

`GET https://github.aiserng.com/api/projects` behaves the same way.

The common parameters are all optional:

| Parameter | Description |
| --- | --- |
| `q` | Keyword. Matches the project name, description, README summary, programming language, and topics. |
| `category` | Category name, using the Chinese name returned by `/api/categories`. URL-encode it. |
| `sort` | `hot` trending (default), `stars` most stars, `recent` project age (newer repositories first), `updated` most recently updated. |
| `page` / `page_size` | Page number starts at 1. Default page size is 24, maximum 60. |
| `lang` | Description language: `zh`, `en`, `ja`, `ko`, `es`, `fr`. |

```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```

Project detail:

```http
GET https://github.aiserng.com/api/projects/<id>
```

Use `lang` to choose the description language. For an Awesome list, the detail also returns `awesome_items`: the projects listed in that list’s README, in README order.

Other endpoints:

| Endpoint | Description |
| --- | --- |
| `GET /api/categories` | Categories and the number of projects in each. |
| `GET /api/languages` | Available languages. |
| `GET /api/health` | Service status and total project count. |
| `GET /api/sync/status` | Sync status. |

The API allows cross-origin requests, so browsers and scripts can call it directly. Results come from GitHub FreeShop’s own index, not from a direct call to the GitHub API. Please avoid very frequent requests.

#### Skill

AI assistants that support skills can read [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md). The skill is named `github-freeshop-search`. It explains when to search this site and how to call search, project details, and categories.

#### MCP

MCP clients can connect over Streamable HTTP to the address below. Requests use JSON-RPC 2.0, sent with POST, and no key is required.

```text
https://github.aiserng.com/mcp
```

Three tools are available:

| Tool | Description |
| --- | --- |
| `search_projects` | Search projects. The arguments are the same as the search endpoint. |
| `get_project` | Get one project by id. `id` is required, and `lang` can set the description language. |
| `list_categories` | List categories and the number of projects in each. |

### Links

- Site: https://github.aiserng.com
- API page: https://github.aiserng.com/api.html
- Skill: https://github.aiserng.com/skill.md
- MCP: https://github.aiserng.com/mcp


## 日本語

### これは何か

GitHub FreeShop（[https://github.aiserng.com](https://github.aiserng.com)）は、実在するオープンソースプロジェクトのストアです。GitHub 上のオープンソースプロジェクトを独自のカタログに同期し、自動でカテゴリに分類します。テーマごとに閲覧、検索、比較できます。

収録数は同期に合わせて変わります。ヘッダーには現在の収録数と、同期中かどうか、または直近の同期状況が表示されます。

### 主な機能

#### 閲覧と検索

トップページはプロジェクトをカードで表示します。各カードにはプロジェクト名、`owner/repo`、概要、プログラミング言語、カテゴリに加え、スター、Fork、最近のアクティビティが表示され、トピックは最大 4 件まで並びます。

検索欄では、プロジェクト名、概要、プログラミング言語、トピックで検索できます。カードをクリックすると詳細ページが開きます。カード上の「GitHub で見る」ボタンは、対応する GitHub ページを新しいタブで開きます。一覧はページ分割されています。

#### カテゴリ

一覧の上にカテゴリのタグがあり、各タグにそのカテゴリの件数が出ます。「すべて」を選ぶと全カテゴリを表示します。現在のカテゴリは次のとおりです。

AI・LLM、開発ツール、データ・自動化、Web・フロントエンド、生産性・デスクトップ、バックエンド・インフラ、Awesome リスト、セキュリティ・ネットワーク、金融、メディア・デザイン、ゲーム、IoT・ハードウェア、学習・チュートリアル、ソーシャル・通信、トレーディング、ビジネス・管理、OS・システム、科学・研究、その他 OSS。

#### 並び替え

一覧は次の方法で並び替えできます。

- 注目度順（デフォルト）
- スター数順
- プロジェクトの新しさ
- 最終更新日時順

#### プロジェクト詳細と Awesome リスト

詳細ページには、プロジェクト名、`owner/repo`、概要、カテゴリ、プログラミング言語、ライセンスに加え、スター、Fork、Open Issues、最近のアクティビティが表示されます。「GitHub で見る」ボタンがあり、プロジェクトにホームページが設定されている場合は、「公式サイトへ」ボタンも表示されます。

Awesome リストで README が解析済みの場合、詳細ページに「README に掲載されたプロジェクト」という節があり、その README に載っているプロジェクトが README と同じ順序で並びます。本サイトに収録済みのプロジェクトは本サイトの詳細へ進めます。各項目から対応する GitHub ページも開けます。

#### 多言語

画面は 6 言語に対応しています。中文、English、日本語、한국어、Español、Français です。右上で言語を切り替えられ、カテゴリ名も選んだ言語で表示されます。

プロジェクトの概要は、現在の画面言語へ必要に応じて翻訳されます。翻訳が表示されているとき、詳細ページには「自動翻訳」と示され、訳文と原文を切り替えられます。

#### 継続的な同期

サイトは複数のオープンソースデータソースから定期的にプロジェクトを同期し、プロジェクト情報とカテゴリを更新します。ヘッダーの収録数と同期状況も更新されます。

一覧を見ている間、ページは約 30 秒ごとに静かに更新されます。この更新は表示中のカード内の情報を書き換えますが、新しいカードを挿入したり、見ているカードを削除したり並べ替えたりはしません。検索語、カテゴリ、並び順、ページ、言語を変えたときは、一覧が読み込み直されます。

### 使い方

1. [https://github.aiserng.com](https://github.aiserng.com) を開きます。
2. 検索欄にキーワードを入れるか、カテゴリを選びます。
3. 並び順を選び、カードを見ます。
4. カードをクリックして詳細を開きます。ソースを見るときは「GitHub で見る」を使います。
5. Awesome リストを開いた場合は、詳細ページの「README に掲載されたプロジェクト」から、リスト内のプロジェクトを続けて確認できます。
6. 別の画面言語が必要なときは、右上で切り替えます。

### 開発者向け

Web ページのほかに、無料の公開 API で本サイトに収録されたプロジェクトを検索できます。登録も API key も不要です。詳しい説明は [API ページ](https://github.aiserng.com/api.html) にあります。

#### 無料検索 API

プロジェクト検索：

```http
GET https://github.aiserng.com/api/search
```

`GET https://github.aiserng.com/api/projects` も同じ動作です。

主なパラメータはすべて省略できます。

| パラメータ | 説明 |
| --- | --- |
| `q` | キーワード。プロジェクト名、概要、README の要約、プログラミング言語、トピックに一致します。 |
| `category` | カテゴリ名。`/api/categories` が返す中国語の名称を使います。URL エンコードしてください。 |
| `sort` | `hot` 注目度順（デフォルト）、`stars` スター数順、`recent` プロジェクトの新しさ（新しいリポジトリが先）、`updated` 最終更新日時順。 |
| `page` / `page_size` | ページ番号は 1 から始まります。1 ページの件数はデフォルト 24、最大 60 です。 |
| `lang` | 概要の言語：`zh`、`en`、`ja`、`ko`、`es`、`fr`。 |

```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```

プロジェクト詳細：

```http
GET https://github.aiserng.com/api/projects/<id>
```

`lang` で概要の言語を指定できます。Awesome リストの詳細では、そのリストの README に掲載されたプロジェクトが `awesome_items` として、README の順序で追加されます。

その他のエンドポイント：

| エンドポイント | 説明 |
| --- | --- |
| `GET /api/categories` | カテゴリ一覧と各カテゴリの件数。 |
| `GET /api/languages` | 利用できる言語。 |
| `GET /api/health` | サービス状態とプロジェクト総数。 |
| `GET /api/sync/status` | 同期状態。 |

API はクロスオリジンのリクエストを許可しているため、ブラウザやスクリプトから直接呼び出せます。結果は GitHub FreeShop 自身のインデックスから返り、GitHub API を直接呼び出すものではありません。過度に高い頻度のリクエストは避けてください。

#### Skill

skill に対応した AI アシスタントは、[https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md) を読めます。skill の名前は `github-freeshop-search` です。どのようなときに本サイトを検索するか、検索、詳細、カテゴリをどう呼び出すかが書かれています。

#### MCP

MCP クライアントは、Streamable HTTP で次のアドレスに接続できます。リクエストは JSON-RPC 2.0 で、POST で送ります。キーは不要です。

```text
https://github.aiserng.com/mcp
```

ツールは 3 つあります。

| ツール | 説明 |
| --- | --- |
| `search_projects` | プロジェクトを検索します。引数は検索 API と同じです。 |
| `get_project` | id でプロジェクト詳細を取得します。`id` は必須で、`lang` で概要の言語を指定できます。 |
| `list_categories` | カテゴリと各カテゴリの件数を一覧します。 |

### 関連リンク

- サイト：https://github.aiserng.com
- API ページ：https://github.aiserng.com/api.html
- Skill：https://github.aiserng.com/skill.md
- MCP：https://github.aiserng.com/mcp

このリポジトリには、この README だけがあります。

## 한국어

### 소개

GitHub FreeShop([https://github.aiserng.com](https://github.aiserng.com))은 실제 오픈 소스 프로젝트를 모아 보여 주는 스토어입니다. GitHub의 오픈 소스 프로젝트를 자체 목록으로 동기화하고 자동으로 분류하므로, 주제별로 둘러보고 검색하고 비교할 수 있습니다.

수록된 프로젝트 수는 동기화에 따라 바뀝니다. 헤더에는 현재 수록 수와 함께, 동기화 중인지 또는 최근 동기화 상태가 표시됩니다.

### 주요 기능

#### 둘러보기와 검색

홈페이지는 프로젝트를 카드로 보여 줍니다. 각 카드에는 프로젝트 이름, `owner/repo`, 설명, 프로그래밍 언어, 분류가 있고, 스타, Fork, 최근 활동도 표시됩니다. 토픽은 최대 4개까지 나옵니다.

검색창에서는 프로젝트 이름, 설명, 프로그래밍 언어, 토픽으로 찾을 수 있습니다. 카드를 누르면 해당 프로젝트의 상세 페이지로 이동합니다. 카드의 「GitHub에서 열기」 버튼은 해당 GitHub 페이지를 새 탭에서 엽니다. 목록은 페이지로 나뉩니다.

#### 분류

목록 위에 분류 태그가 있고, 각 태그에는 해당 분류의 프로젝트 수가 표시됩니다. 「전체」를 선택하면 모든 분류를 볼 수 있습니다. 현재 분류는 다음과 같습니다.

AI & LLM, 개발 도구, 데이터 & 자동화, 웹 & 프론트엔드, 생산성 & 데스크톱, 백엔드 & 인프라, Awesome 목록, 보안 & 네트워크, 금융, 미디어 & 디자인, 게임, IoT & 하드웨어, 학습 & 튜토리얼, 소셜 & 커뮤니케이션, 트레이딩, 비즈니스 & 관리, OS & 시스템, 과학 & 연구, 기타 오픈소스.

#### 정렬

목록은 다음 방식으로 정렬할 수 있습니다.

- 인기순(기본값)
- 스타순
- 프로젝트 연령
- 최근 업데이트순

#### 프로젝트 상세와 Awesome 목록

상세 페이지에는 프로젝트 이름, `owner/repo`, 설명, 분류, 프로그래밍 언어, 라이선스와 함께 스타, Fork, Open Issues, 최근 활동 이벤트가 표시됩니다. 「GitHub에서 열기」 버튼이 있으며, 프로젝트에 홈페이지가 있으면 「홈페이지 방문」 버튼도 있습니다.

Awesome 목록의 README가 이미 분석된 경우, 상세 페이지에 「README에 수록된 프로젝트」 섹션이 나타납니다. 그 README에 있는 프로젝트가 README와 같은 순서로 나열됩니다. 이 사이트에 이미 수록된 프로젝트는 이 사이트의 상세 페이지로 이동할 수 있고, 각 항목에서 해당 GitHub 페이지도 열 수 있습니다.

#### 다국어

인터페이스는 6개 언어를 지원합니다. 中文, English, 日本語, 한국어, Español, Français입니다. 오른쪽 위에서 언어를 바꿀 수 있고, 분류 이름도 선택한 언어로 표시됩니다.

프로젝트 설명은 현재 인터페이스 언어로 필요할 때 번역될 수 있습니다. 번역문이 표시되면 상세 페이지에 「자동 번역」이라고 표시하고, 번역문과 원문을 전환할 수 있습니다.

#### 지속적인 동기화

사이트는 여러 오픈 소스 데이터 출처에서 프로젝트를 주기적으로 동기화하고, 프로젝트 정보와 분류를 갱신합니다. 헤더의 수록 수와 동기화 상태도 함께 갱신됩니다.

목록을 보는 동안 페이지는 약 30초마다 조용히 새로고침됩니다. 이 새로고침은 화면에 있는 카드 안의 정보를 업데이트하지만, 새 카드를 넣거나 보고 있는 카드를 제거하거나 순서를 바꾸지는 않습니다. 검색어, 분류, 정렬, 페이지, 언어를 바꾸면 목록이 다시 로드됩니다.

### 시작하기

1. [https://github.aiserng.com](https://github.aiserng.com)을 엽니다.
2. 검색창에 키워드를 입력하거나 분류를 선택합니다.
3. 정렬 방식을 고르고 카드를 살펴봅니다.
4. 카드를 눌러 상세 정보를 봅니다. 소스를 보려면 「GitHub에서 열기」를 사용합니다.
5. Awesome 목록을 열었다면, 상세 페이지의 「README에 수록된 프로젝트」에서 목록 안의 프로젝트를 이어서 볼 수 있습니다.
6. 다른 인터페이스 언어가 필요하면 오른쪽 위에서 바꿉니다.

### 개발자 연동

웹페이지 외에도 무료 공개 API로 이 사이트에 수록된 프로젝트를 검색할 수 있습니다. 가입이나 API key가 필요 없습니다. 전체 설명은 [API 페이지](https://github.aiserng.com/api.html)에 있습니다.

#### 무료 검색 API

프로젝트 검색:

```http
GET https://github.aiserng.com/api/search
```

`GET https://github.aiserng.com/api/projects`도 동일하게 동작합니다.

주요 파라미터는 모두 생략할 수 있습니다.

| 파라미터 | 설명 |
| --- | --- |
| `q` | 키워드. 프로젝트 이름, 설명, README 요약, 프로그래밍 언어, 토픽과 일치합니다. |
| `category` | 분류 이름. `/api/categories`가 반환하는 중국어 이름을 사용합니다. URL 인코딩이 필요합니다. |
| `sort` | `hot` 인기순(기본값), `stars` 스타순, `recent` 프로젝트 연령(더 새로운 저장소가 앞), `updated` 최근 업데이트순. |
| `page` / `page_size` | 페이지 번호는 1부터 시작합니다. 페이지당 기본 24개, 최대 60개입니다. |
| `lang` | 설명 언어: `zh`, `en`, `ja`, `ko`, `es`, `fr`. |

```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```

프로젝트 상세:

```http
GET https://github.aiserng.com/api/projects/<id>
```

`lang`으로 설명 언어를 지정할 수 있습니다. Awesome 목록의 상세에는 해당 목록 README에 있는 프로젝트가 `awesome_items`로 추가되며, README 순서를 따릅니다.

기타 엔드포인트:

| 엔드포인트 | 설명 |
| --- | --- |
| `GET /api/categories` | 분류 목록과 각 분류의 프로젝트 수. |
| `GET /api/languages` | 사용 가능한 언어. |
| `GET /api/health` | 서비스 상태와 전체 프로젝트 수. |
| `GET /api/sync/status` | 동기화 상태. |

API는 교차 출처 요청을 허용하므로 브라우저와 스크립트에서 바로 호출할 수 있습니다. 결과는 GitHub FreeShop 자체 인덱스에서 오며, GitHub API를 직접 호출하지 않습니다. 지나치게 잦은 요청은 피해 주세요.

#### Skill

skill을 지원하는 AI 어시스턴트는 [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)를 읽을 수 있습니다. skill 이름은 `github-freeshop-search`입니다. 언제 이 사이트를 검색하는지, 검색·상세·분류를 어떻게 호출하는지가 설명되어 있습니다.

#### MCP

MCP 클라이언트는 Streamable HTTP로 아래 주소에 연결할 수 있습니다. 요청은 JSON-RPC 2.0이며 POST로 보냅니다. 키는 필요 없습니다.

```text
https://github.aiserng.com/mcp
```

도구는 세 가지입니다.

| 도구 | 설명 |
| --- | --- |
| `search_projects` | 프로젝트를 검색합니다. 인자는 검색 API와 같습니다. |
| `get_project` | id로 프로젝트 상세를 가져옵니다. `id`는 필수이며, `lang`으로 설명 언어를 지정할 수 있습니다. |
| `list_categories` | 분류와 각 분류의 프로젝트 수를 나열합니다. |

### 관련 링크

- 사이트: https://github.aiserng.com
- API 페이지: https://github.aiserng.com/api.html
- Skill: https://github.aiserng.com/skill.md
- MCP: https://github.aiserng.com/mcp

이 저장소에는 이 README만 있습니다.

## Español

### Qué es

GitHub FreeShop ([https://github.aiserng.com](https://github.aiserng.com)) es una tienda de proyectos open source reales. Sincroniza proyectos open source de GitHub en su propio catálogo y los agrupa automáticamente en categorías, para que puedas explorarlos, buscarlos y compararlos por tema.

El número de proyectos indexados cambia a medida que continúa la sincronización. La cabecera muestra el recuento actual y si hay una sincronización en curso o cuándo terminó la última.

### Funciones principales

#### Explorar y buscar

La página de inicio muestra los proyectos en tarjetas. Cada tarjeta incluye el nombre del proyecto, `owner/repo`, la descripción, el lenguaje de programación y la categoría, además de las estrellas, los forks y la actividad reciente, y hasta cuatro temas.

El cuadro de búsqueda coincide con el nombre del proyecto, la descripción, el lenguaje de programación o los temas. Al pulsar una tarjeta se abre la página de detalle de ese proyecto. El botón «Ver en GitHub» de la tarjeta abre la página de GitHub en una pestaña nueva. La lista está paginada.

#### Categorías

Encima de la lista hay etiquetas de categoría, y cada una muestra cuántos proyectos contiene. Elige «Todos» para ver todas las categorías. Las categorías actuales son:

IA y LLMs, Herramientas Dev, Datos y Automatización, Web y Frontend, Productividad y Escritorio, Backend e Infra, Listas Awesome, Seguridad y Redes, Finanzas, Multimedia y diseño, Juegos, IoT y hardware, Aprendizaje y tutoriales, Social y comunicación, Trading, Negocios y gestión, SO y sistema, Ciencia e investigación, y Otros Open Source.

#### Orden

La lista se puede ordenar por:

- Tendencias (predeterminado)
- Más estrellas
- Antigüedad
- Actualizado recientemente

#### Detalle del proyecto y listas Awesome

La página de detalle muestra el nombre del proyecto, `owner/repo`, la descripción, la categoría, el lenguaje de programación y la licencia, además de las estrellas, los forks, los issues abiertos y los eventos de actividad reciente. Tiene un botón «Ver en GitHub» y, si el proyecto tiene página de inicio, también el botón «Visitar sitio web».

Si una lista Awesome ya tiene el README analizado, la página de detalle incluye la sección «Proyectos incluidos en este README». Enumera los proyectos de ese README en el mismo orden. Los proyectos ya indexados en este sitio enlazan a su página de detalle aquí, y cada entrada también puede abrir la página correspondiente en GitHub.

#### Idiomas

La interfaz está disponible en seis idiomas: 中文, English, 日本語, 한국어, Español y Français. Puedes cambiar el idioma en la esquina superior derecha, y los nombres de las categorías se muestran en el idioma elegido.

Las descripciones de los proyectos pueden traducirse bajo demanda al idioma actual de la interfaz. Cuando se muestra una traducción, la página de detalle la marca como «Traducido automáticamente» y permite alternar entre la traducción y el original.

#### Sincronización continua

El sitio sincroniza periódicamente proyectos desde varias fuentes de datos open source y actualiza la información de los proyectos y las categorías. El recuento y el estado de sincronización de la cabecera también se actualizan.

Mientras consultas la lista, la página se actualiza en silencio aproximadamente cada 30 segundos. Esa actualización modifica la información dentro de las tarjetas que ya están en pantalla, pero no inserta tarjetas nuevas ni elimina o reordena las que estás viendo. Si cambias la búsqueda, la categoría, el orden, la página o el idioma, la lista se vuelve a cargar.

### Primeros pasos

1. Abre [https://github.aiserng.com](https://github.aiserng.com).
2. Escribe una palabra clave en el cuadro de búsqueda o elige una categoría.
3. Elige un orden y recorre las tarjetas.
4. Pulsa una tarjeta para ver el detalle. Para ver el código, usa «Ver en GitHub».
5. Si abriste una lista Awesome, usa «Proyectos incluidos en este README» en la página de detalle para seguir los proyectos de esa lista.
6. Si necesitas otro idioma de interfaz, cámbialo en la esquina superior derecha.

### Acceso para desarrolladores

Además del sitio web, puedes buscar los proyectos indexados mediante una API pública gratuita. No hace falta registrarse ni usar una API key. La documentación completa está en la [página de la API](https://github.aiserng.com/api.html).

#### API de búsqueda gratuita

Buscar proyectos:

```http
GET https://github.aiserng.com/api/search
```

`GET https://github.aiserng.com/api/projects` se comporta igual.

Los parámetros habituales son todos opcionales:

| Parámetro | Descripción |
| --- | --- |
| `q` | Palabra clave. Coincide con el nombre del proyecto, la descripción, el resumen del README, el lenguaje de programación y los temas. |
| `category` | Nombre de categoría, usando el nombre en chino que devuelve `/api/categories`. Hay que codificarlo para URL. |
| `sort` | `hot` tendencias (predeterminado), `stars` más estrellas, `recent` antigüedad (los repositorios más nuevos primero), `updated` actualizado recientemente. |
| `page` / `page_size` | El número de página empieza en 1. El tamaño predeterminado es 24 y el máximo es 60. |
| `lang` | Idioma de la descripción: `zh`, `en`, `ja`, `ko`, `es`, `fr`. |

```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```

Detalle del proyecto:

```http
GET https://github.aiserng.com/api/projects/<id>
```

Usa `lang` para elegir el idioma de la descripción. En una lista Awesome, el detalle también devuelve `awesome_items`: los proyectos incluidos en el README de esa lista, en el orden del README.

Otros endpoints:

| Endpoint | Descripción |
| --- | --- |
| `GET /api/categories` | Categorías y número de proyectos de cada una. |
| `GET /api/languages` | Idiomas disponibles. |
| `GET /api/health` | Estado del servicio y número total de proyectos. |
| `GET /api/sync/status` | Estado de sincronización. |

La API permite solicitudes de origen cruzado, así que los navegadores y los scripts pueden llamarla directamente. Los resultados proceden del índice propio de GitHub FreeShop, no de una llamada directa a la API de GitHub. Evita las solicitudes demasiado frecuentes.

#### Skill

Los asistentes de IA que admiten skills pueden leer [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md). El skill se llama `github-freeshop-search`. Explica cuándo buscar en este sitio y cómo llamar a la búsqueda, al detalle y a las categorías.

#### MCP

Los clientes MCP pueden conectarse por Streamable HTTP a la dirección siguiente. Las solicitudes usan JSON-RPC 2.0, se envían con POST y no requieren clave.

```text
https://github.aiserng.com/mcp
```

Hay tres herramientas:

| Herramienta | Descripción |
| --- | --- |
| `search_projects` | Busca proyectos. Los argumentos son los mismos que los del endpoint de búsqueda. |
| `get_project` | Obtiene un proyecto por id. `id` es obligatorio, y `lang` puede indicar el idioma de la descripción. |
| `list_categories` | Lista las categorías y el número de proyectos de cada una. |

### Enlaces

- Sitio: https://github.aiserng.com
- Página de la API: https://github.aiserng.com/api.html
- Skill: https://github.aiserng.com/skill.md
- MCP: https://github.aiserng.com/mcp

Este repositorio contiene solo este README.

## Français

### Présentation

GitHub FreeShop ([https://github.aiserng.com](https://github.aiserng.com)) est une boutique de vrais projets open source. Elle synchronise les projets open source de GitHub dans son propre catalogue et les range automatiquement par catégorie, afin de les parcourir, de les rechercher et de les comparer par thème.

Le nombre de projets indexés évolue au fil des synchronisations. L’en-tête affiche le nombre actuel, ainsi que l’état de la synchronisation en cours ou de la dernière synchronisation.

### Fonctionnalités principales

#### Parcourir et rechercher

La page d’accueil présente les projets sous forme de cartes. Chaque carte indique le nom du projet, `owner/repo`, la description, le langage de programmation et la catégorie, ainsi que les étoiles, les forks et l’activité récente, et jusqu’à quatre sujets.

Le champ de recherche porte sur le nom du projet, la description, le langage de programmation ou les sujets. Un clic sur une carte ouvre la page de détail de ce projet. Le bouton « Ouvrir sur GitHub » de la carte ouvre la page GitHub dans un nouvel onglet. La liste est paginée.

#### Catégories

Des pastilles de catégorie se trouvent au-dessus de la liste, et chacune indique le nombre de projets qu’elle contient. Choisissez « Tous » pour voir toutes les catégories. Les catégories actuelles sont :

IA & LLMs, Outils Dev, Données & Automatisation, Web & Frontend, Productivité & Bureau, Backend & Infra, Listes Awesome, Sécurité & Réseau, Finance, Médias et design, Jeux, IoT et matériel, Apprentissage et tutoriels, Social et communication, Trading, Entreprise et gestion, OS et système, Science et recherche, et Autres Open Source.

#### Tri

La liste peut être triée par :

- Tendances (par défaut)
- Plus d'étoiles
- Âge du projet
- Mis à jour récemment

#### Détail du projet et listes Awesome

La page de détail affiche le nom du projet, `owner/repo`, la description, la catégorie, le langage de programmation et la licence, ainsi que les étoiles, les forks, les issues ouvertes et les événements d’activité récente. Elle propose un bouton « Ouvrir sur GitHub » et, si le projet a une page d’accueil, le bouton « Visiter le site ».

Lorsqu’une liste Awesome a déjà son README analysé, la page de détail contient la section « Projets listés dans ce README ». Elle énumère les projets de ce README dans le même ordre. Les projets déjà indexés sur ce site renvoient vers leur page de détail ici, et chaque entrée peut aussi ouvrir la page GitHub correspondante.

#### Langues

L’interface est disponible en six langues : 中文, English, 日本語, 한국어, Español et Français. Vous pouvez changer de langue en haut à droite, et les noms de catégories s’affichent dans la langue choisie.

Les descriptions de projets peuvent être traduites à la demande dans la langue actuelle de l’interface. Lorsqu’une traduction est affichée, la page de détail indique « Traduit automatiquement » et permet de basculer entre la traduction et l’original.

#### Synchronisation continue

Le site synchronise périodiquement des projets depuis plusieurs sources de données open source, et met à jour les informations des projets et les catégories. Le nombre indexé et l’état de synchronisation dans l’en-tête sont également mis à jour.

Pendant que vous consultez la liste, la page s’actualise discrètement environ toutes les 30 secondes. Cette actualisation met à jour les informations à l’intérieur des cartes déjà affichées, mais elle n’ajoute pas de nouvelles cartes et ne retire ni ne réordonne celles que vous regardez. Changer la recherche, la catégorie, le tri, la page ou la langue recharge la liste.

### Pour commencer

1. Ouvrez [https://github.aiserng.com](https://github.aiserng.com).
2. Saisissez un mot-clé dans le champ de recherche, ou choisissez une catégorie.
3. Choisissez un tri et parcourez les cartes.
4. Cliquez sur une carte pour voir le détail. Pour consulter le code, utilisez « Ouvrir sur GitHub ».
5. Si vous avez ouvert une liste Awesome, utilisez « Projets listés dans ce README » sur la page de détail pour parcourir les projets de cette liste.
6. Pour une autre langue d’interface, changez-la en haut à droite.

### Accès développeur

En plus du site, vous pouvez rechercher les projets indexés grâce à une API publique gratuite. Aucune inscription ni clé API n’est nécessaire. La documentation complète se trouve sur la [page API](https://github.aiserng.com/api.html).

#### API de recherche gratuite

Rechercher des projets :

```http
GET https://github.aiserng.com/api/search
```

`GET https://github.aiserng.com/api/projects` se comporte de la même façon.

Les paramètres courants sont tous facultatifs :

| Paramètre | Description |
| --- | --- |
| `q` | Mot-clé. Correspond au nom du projet, à la description, au résumé du README, au langage de programmation et aux sujets. |
| `category` | Nom de catégorie, en utilisant le nom chinois renvoyé par `/api/categories`. À encoder pour l’URL. |
| `sort` | `hot` tendances (par défaut), `stars` plus d'étoiles, `recent` âge du projet (les dépôts les plus récents d’abord), `updated` mis à jour récemment. |
| `page` / `page_size` | Le numéro de page commence à 1. La taille par défaut est 24, le maximum est 60. |
| `lang` | Langue de la description : `zh`, `en`, `ja`, `ko`, `es`, `fr`. |

```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```

Détail du projet :

```http
GET https://github.aiserng.com/api/projects/<id>
```

Utilisez `lang` pour choisir la langue de la description. Pour une liste Awesome, le détail renvoie aussi `awesome_items` : les projets listés dans le README de cette liste, dans l’ordre du README.

Autres endpoints :

| Endpoint | Description |
| --- | --- |
| `GET /api/categories` | Catégories et nombre de projets dans chacune. |
| `GET /api/languages` | Langues disponibles. |
| `GET /api/health` | État du service et nombre total de projets. |
| `GET /api/sync/status` | État de la synchronisation. |

L’API autorise les requêtes cross-origin, donc les navigateurs et les scripts peuvent l’appeler directement. Les résultats viennent de l’index propre à GitHub FreeShop, et non d’un appel direct à l’API GitHub. Évitez les requêtes trop fréquentes.

#### Skill

Les assistants IA qui prennent en charge les skills peuvent lire [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md). Le skill s’appelle `github-freeshop-search`. Il explique quand rechercher sur ce site et comment appeler la recherche, le détail et les catégories.

#### MCP

Les clients MCP peuvent se connecter en Streamable HTTP à l’adresse ci-dessous. Les requêtes utilisent JSON-RPC 2.0, sont envoyées en POST et ne nécessitent pas de clé.

```text
https://github.aiserng.com/mcp
```

Trois outils sont disponibles :

| Outil | Description |
| --- | --- |
| `search_projects` | Recherche des projets. Les arguments sont les mêmes que ceux de l’endpoint de recherche. |
| `get_project` | Récupère un projet par id. `id` est obligatoire, et `lang` peut indiquer la langue de la description. |
| `list_categories` | Liste les catégories et le nombre de projets dans chacune. |

### Liens

- Site : https://github.aiserng.com
- Page API : https://github.aiserng.com/api.html
- Skill : https://github.aiserng.com/skill.md
- MCP : https://github.aiserng.com/mcp

Ce dépôt contient uniquement ce README.
