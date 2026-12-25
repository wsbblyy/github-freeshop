# GitHub FreeShop

把 GitHub 当应用商店逛。

直接逛：[https://github.aiserng.com](https://github.aiserng.com)

[中文](#中文) · [English](#english) · [日本語](#日本語) · [한국어](#한국어) · [Español](#español) · [Français](#français)

## 中文

### 为什么做这个

GitHub 上好东西太多，但想随便逛逛其实挺费劲的：搜索要猜关键词，英文简介扫起来累，点进一个 Awesome 仓库又是一整面链接墙。

所以做了 **GitHub FreeShop**，把 GitHub 上的真实开源项目持续搬进来、分好类，打开就能像逛应用商店一样随便刷，想找工具、看新项目或者让自己的 AI 帮你搜，都省点事。

### 逛起来有什么不一样

- **按兴趣直接逛**：AI、开发工具、前端、自动化、安全、金融、交易、游戏、效率工具等近 20 个分类，支持按近期热度、Star 数、项目年龄、最近更新时间排序。
- **把 Awesome 清单拆开看**：点进 Awesome 类项目，详情页会把原 README 里收录的项目按顺序列出来，不用自己在一长串 Markdown 里翻。
- **多语言 + 自动翻译**：界面支持中 / 英 / 日 / 韩 / 西 / 法 6 种语言，英文简介看不惯可以直接看译文，想核对原意也能一键切回原文。
- **后台悄悄更新，不打扰你刷**：项目库一直在自动同步，你在翻列表的时候数据会静默刷新，不会突然插新卡片把你正在看的那条顶飞。

### 也给脚本和 AI 留了口子（免费、免注册、免 Key）

如果你写脚本、搭工作流，或者想让自己的 AI 助手直接来这儿搜开源项目，拿去用就行：

- **搜索 API**（支持跨域，直接调）：
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
  详细参数、详情接口和分类接口见 [API 说明页](https://github.aiserng.com/api.html)。

- **AI Skill**：直接丢给支持 Skill 的助手读 `https://github.aiserng.com/skill.md`（名称 `github-freeshop-search`）。

- **MCP（Streamable HTTP，免密钥）**：
```text
https://github.aiserng.com/mcp
```
  内置三个工具：`search_projects`（搜项目）、`get_project`（看详情）、`list_categories`（看分类）。

> 小提醒：接口查的是本站自己的索引，不是透传 GitHub API，日常随便用，别拿压测工具狂刷就行。

### 传送门

- 站点：[https://github.aiserng.com](https://github.aiserng.com)
- API 文档：[https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- Skill：[https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- MCP：`https://github.aiserng.com/mcp`

## English

### Why this exists

GitHub is packed with great stuff, but just browsing around is kind of a chore: search makes you guess the right keywords, English descriptions get tiring to skim, and opening an Awesome repo drops you in front of a wall of links.

So here's **GitHub FreeShop**. It keeps pulling real open-source projects from GitHub and sorting them into categories, so you can open it up and flip through them like an app store. Hunting for a tool, checking out what's new, or letting your AI do the searching — all a bit less hassle.

### What's different about browsing here

- **Jump straight to what you're into**: close to 20 categories, including AI, dev tools, frontend, automation, security, finance, trading, games, and productivity. Sort by recent trending, stars, project age, or last updated.
- **Awesome lists, unpacked**: open an Awesome project and its detail page lays out the projects from the original README, in order, so you don't have to dig through a long stretch of Markdown yourself.
- **Multiple languages + translation**: the interface comes in 6 languages — Chinese, English, Japanese, Korean, Spanish, and French. If an English description isn't doing it for you, read the translation, and flip back to the original anytime you want to check it.
- **Quiet updates that don't get in your way**: the catalog keeps syncing on its own. While you're scrolling the list, the data refreshes silently in the background — no new card suddenly popping in and shoving the one you're reading out of the way.

### There's a way in for scripts and AI too (free, no signup, no key)

If you write scripts, build workflows, or want your AI assistant to search open-source projects here directly, help yourself:

- **Search API** (CORS enabled, just call it):
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
  For parameters, the detail endpoint, and the categories endpoint, see the [API docs](https://github.aiserng.com/api.html).

- **AI Skill**: point any assistant that supports Skills at `https://github.aiserng.com/skill.md` (named `github-freeshop-search`).

- **MCP (Streamable HTTP, no key)**:
```text
https://github.aiserng.com/mcp
```
  Comes with three tools: `search_projects` (search projects), `get_project` (project details), and `list_categories` (list categories).

> Heads up: the API searches this site's own index rather than passing requests through to the GitHub API. Use it freely day to day, just please don't hammer it with a load-testing tool.

### Links

- Site: [https://github.aiserng.com](https://github.aiserng.com)
- API docs: [https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- Skill: [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- MCP: `https://github.aiserng.com/mcp`

## 日本語

### なぜ作ったのか

GitHub にはいいものが山ほどあるのに、なんとなく見て回るのは意外と大変です。検索するにはキーワードを当てにいかなきゃいけないし、英語の説明をざっと読むのも疲れるし、Awesome リポジトリを開くとリンクの壁がずらっと出てきます。

そこで作ったのが **GitHub FreeShop**。GitHub にある本物のオープンソースプロジェクトをどんどん取り込んで分類してあるので、開けばアプリストアみたいに気軽に眺められます。ツールを探したいときも、新しいプロジェクトをチェックしたいときも、自分の AI に探してもらいたいときも、ちょっと手間が減ります。

### 見て回ると何が違う？

- **興味のあるところからすぐ見られる**：AI、開発ツール、フロントエンド、自動化、セキュリティ、金融、トレーディング、ゲーム、生産性ツールなど、20 近いカテゴリがあります。最近の注目度、Star 数、プロジェクトの新しさ、最終更新日時で並び替えできます。
- **Awesome リストをばらして見られる**：Awesome 系のプロジェクトを開くと、詳細ページに元の README で紹介されているプロジェクトが順番どおりに並びます。長い Markdown を自分でたどる必要はありません。
- **多言語 + 自動翻訳**：画面は中国語 / 英語 / 日本語 / 韓国語 / スペイン語 / フランス語の 6 言語に対応。英語の説明が読みにくければ訳文を見て、原文を確かめたいときはワンクリックで戻せます。
- **裏でこっそり更新、見ている途中は邪魔しない**：プロジェクトは自動で同期され続けます。一覧を眺めているあいだ、データは静かに更新されるので、新しいカードが急に割り込んで、今見ているカードが押しのけられることはありません。

### スクリプトや AI 向けの入口もあります（無料・登録不要・Key 不要）

スクリプトを書いたり、ワークフローを組んだり、自分の AI アシスタントにここでオープンソースプロジェクトを探させたいなら、どうぞ自由に使ってください。

- **検索 API**（CORS 対応、そのまま呼べます）：
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
  詳しいパラメータ、詳細 API、カテゴリ API は [API 説明ページ](https://github.aiserng.com/api.html) を見てください。

- **AI Skill**：Skill に対応したアシスタントにそのまま読ませてください 👉 `https://github.aiserng.com/skill.md`（名前は `github-freeshop-search`）。

- **MCP（Streamable HTTP、キー不要）**：
```text
https://github.aiserng.com/mcp
```
  ツールは 3 つ：`search_projects`（プロジェクト検索）、`get_project`（詳細を見る）、`list_categories`（カテゴリ一覧）。

> ちょっとだけ注意：API が検索するのはこのサイト自身のインデックスで、GitHub API をそのまま中継しているわけではありません。普段使いはご自由にどうぞ。ただ、負荷テストツールで叩きまくるのはやめてくださいね。

### リンク

- サイト：[https://github.aiserng.com](https://github.aiserng.com)
- API ドキュメント：[https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- Skill：[https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- MCP：`https://github.aiserng.com/mcp`

## 한국어

### 왜 만들었냐면

GitHub에는 좋은 게 정말 많은데, 그냥 둘러보기는 은근히 번거롭습니다. 검색하려면 키워드를 잘 찍어야 하고, 영어 소개를 훑어보는 것도 피곤하고, Awesome 저장소를 열면 링크가 벽처럼 펼쳐지죠.

그래서 **GitHub FreeShop**을 만들었습니다. GitHub에 있는 실제 오픈소스 프로젝트를 계속 가져와서 분류해 두었으니, 열기만 하면 앱 스토어처럼 편하게 넘겨볼 수 있어요. 도구를 찾을 때나, 새 프로젝트를 볼 때나, 내 AI한테 검색을 맡길 때나 조금은 덜 수고스럽습니다.

### 둘러보면 뭐가 다를까

- **관심 있는 분야부터 바로 보기**: AI, 개발 도구, 프론트엔드, 자동화, 보안, 금융, 트레이딩, 게임, 생산성 도구 등 20개 가까운 분류가 있고, 최근 인기, Star 수, 프로젝트 나이, 최근 업데이트 순으로 정렬할 수 있습니다.
- **Awesome 목록을 펼쳐서 보기**: Awesome 프로젝트를 열면 상세 페이지에서 원래 README에 실린 프로젝트를 순서대로 보여 줍니다. 긴 Markdown을 직접 뒤질 필요가 없어요.
- **다국어 + 자동 번역**: 화면은 중국어 / 영어 / 일본어 / 한국어 / 스페인어 / 프랑스어, 6개 언어를 지원합니다. 영어 소개가 눈에 잘 안 들어오면 번역본을 보면 되고, 원문을 확인하고 싶을 때는 한 번에 원문으로 돌아갈 수 있습니다.
- **뒤에서 조용히 업데이트, 보던 흐름은 그대로**: 프로젝트 목록은 계속 자동으로 동기화됩니다. 목록을 넘겨보는 동안 데이터는 조용히 새로고침되고, 새 카드가 갑자기 끼어들어 보고 있던 항목을 밀어내는 일은 없습니다.

### 스크립트와 AI를 위한 입구도 있어요 (무료, 가입 불필요, Key 불필요)

스크립트를 짜거나 워크플로를 만들거나, 내 AI 어시스턴트가 여기서 직접 오픈소스 프로젝트를 찾게 하고 싶다면 그냥 가져다 쓰세요.

- **검색 API** (CORS 지원, 바로 호출 가능):
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
  자세한 파라미터, 상세 조회 API, 분류 API는 [API 안내 페이지](https://github.aiserng.com/api.html)를 참고하세요.

- **AI Skill**: Skill을 지원하는 어시스턴트에게 그대로 읽히면 됩니다 👉 `https://github.aiserng.com/skill.md` (이름: `github-freeshop-search`).

- **MCP (Streamable HTTP, 키 불필요)**:
```text
https://github.aiserng.com/mcp
```
  도구는 세 가지입니다: `search_projects`(프로젝트 검색), `get_project`(상세 보기), `list_categories`(분류 목록).

> 참고로: API는 GitHub API를 그대로 전달하는 게 아니라 이 사이트 자체 인덱스를 검색합니다. 평소에는 편하게 쓰시되, 부하 테스트 도구로 마구 두드리지는 말아 주세요.

### 바로가기

- 사이트: [https://github.aiserng.com](https://github.aiserng.com)
- API 문서: [https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- Skill: [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- MCP: `https://github.aiserng.com/mcp`

## Español

### Por qué existe esto

En GitHub hay un montón de cosas buenas, pero pasearse sin más cuesta un poco: para buscar hay que adivinar la palabra clave, leer descripciones en inglés cansa, y si entras en un repositorio Awesome te encuentras con un muro de enlaces.

Así que hice **GitHub FreeShop**. Va trayendo proyectos open source reales de GitHub y los ordena por categorías, para que abras la página y los recorras como si fuera una tienda de apps. Si buscas una herramienta, quieres ver proyectos nuevos o prefieres que tu IA busque por ti, te ahorras un buen rato.

### Qué cambia al pasear por aquí

- **Ve directo a lo que te interesa**: casi 20 categorías, como IA, herramientas de desarrollo, frontend, automatización, seguridad, finanzas, trading, juegos y productividad. Puedes ordenar por tendencia reciente, número de estrellas, antigüedad del proyecto o última actualización.
- **Las listas Awesome, desglosadas**: si abres un proyecto Awesome, la página de detalle muestra los proyectos que aparecen en el README original, en el mismo orden, sin que tengas que rebuscar en un Markdown larguísimo.
- **Varios idiomas + traducción**: la interfaz está disponible en 6 idiomas: chino, inglés, japonés, coreano, español y francés. Si una descripción en inglés no te apetece, lee la traducción, y vuelve al original con un clic cuando quieras comprobarla.
- **Se actualiza en segundo plano sin molestarte**: el catálogo se sigue sincronizando solo. Mientras recorres la lista, los datos se refrescan en silencio, sin meter de golpe una tarjeta nueva que empuje la que estás leyendo.

### También hay una puerta para scripts e IA (gratis, sin registro, sin clave)

Si escribes scripts, montas flujos de trabajo o quieres que tu asistente de IA busque proyectos open source aquí directamente, adelante:

- **API de búsqueda** (con CORS, llámala directamente):
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
  Los parámetros, el endpoint de detalle y el de categorías están en la [página de la API](https://github.aiserng.com/api.html).

- **Skill para IA**: pásaselo a cualquier asistente que admita Skills 👉 `https://github.aiserng.com/skill.md` (se llama `github-freeshop-search`).

- **MCP (Streamable HTTP, sin clave)**:
```text
https://github.aiserng.com/mcp
```
  Trae tres herramientas: `search_projects` (buscar proyectos), `get_project` (ver el detalle) y `list_categories` (ver las categorías).

> Un detalle: la API busca en el índice propio del sitio, no reenvía las consultas a la API de GitHub. Úsala con libertad en el día a día, solo te pedimos que no la machaques con herramientas de pruebas de carga.

### Enlaces

- Sitio: [https://github.aiserng.com](https://github.aiserng.com)
- Documentación de la API: [https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- Skill: [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- MCP: `https://github.aiserng.com/mcp`

## Français

### Pourquoi ce projet

GitHub regorge de bonnes choses, mais s'y balader au hasard, c'est un peu pénible : pour chercher, il faut deviner les bons mots-clés, parcourir des descriptions en anglais, ça fatigue, et ouvrir un dépôt Awesome, c'est se retrouver face à un mur de liens.

Du coup, j'ai fait **GitHub FreeShop**. Il récupère en continu de vrais projets open source sur GitHub et les range par catégorie, pour que vous puissiez l'ouvrir et les feuilleter comme un magasin d'applications. Chercher un outil, voir les nouveaux projets ou laisser votre IA chercher à votre place : un peu moins de prise de tête.

### Ce qui change quand on s'y balade

- **Allez droit à ce qui vous intéresse** : près de 20 catégories, dont l'IA, les outils de développement, le frontend, l'automatisation, la sécurité, la finance, le trading, les jeux et la productivité. Vous pouvez trier par tendance récente, nombre d'étoiles, âge du projet ou dernière mise à jour.
- **Les listes Awesome, dépliées** : ouvrez un projet Awesome, et sa page de détail affiche les projets listés dans le README d'origine, dans l'ordre, sans avoir à fouiller vous-même un long Markdown.
- **Plusieurs langues + traduction** : l'interface existe en 6 langues : chinois, anglais, japonais, coréen, espagnol et français. Si une description en anglais ne vous parle pas, lisez la traduction, et revenez à l'original en un clic pour vérifier.
- **Ça se met à jour en douce, sans vous déranger** : le catalogue continue de se synchroniser tout seul. Pendant que vous parcourez la liste, les données se rafraîchissent en silence, sans insérer soudain une nouvelle carte qui pousserait celle que vous êtes en train de lire.

### Il y a aussi une entrée pour les scripts et l'IA (gratuit, sans inscription, sans clé)

Si vous écrivez des scripts, montez des workflows ou voulez que votre assistant IA vienne chercher des projets open source ici directement, servez-vous :

- **API de recherche** (CORS activé, appelez-la directement) :
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
  Les paramètres, l'endpoint de détail et celui des catégories sont sur la [page de l'API](https://github.aiserng.com/api.html).

- **Skill pour IA** : donnez-le à lire à n'importe quel assistant qui prend en charge les Skills 👉 `https://github.aiserng.com/skill.md` (nom : `github-freeshop-search`).

- **MCP (Streamable HTTP, sans clé)** :
```text
https://github.aiserng.com/mcp
```
  Trois outils intégrés : `search_projects` (chercher des projets), `get_project` (voir le détail) et `list_categories` (voir les catégories).

> Petit rappel : l'API interroge l'index du site lui-même, elle ne relaie pas l'API GitHub. Utilisez-la librement au quotidien, évitez simplement de la bombarder avec un outil de test de charge.

### Liens

- Site : [https://github.aiserng.com](https://github.aiserng.com)
- Documentation de l'API : [https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- Skill : [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- MCP : `https://github.aiserng.com/mcp`
