# GitHub FreeShop

GitHub をアプリストアのように眺める —— 開いた瞬間にプロジェクトのプレビューが見られ、インストーラーがあるものはカードから直接ダウンロードできます。

サイトを開く：**[https://github.aiserng.com](https://github.aiserng.com)**

[中文](../README.md) · [English](README.en.md) · **日本語** · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md)

---

## ここでできること

### カードにプレビュー画像と「ダウンロード」ボタン
![カードにプレビュー画像と「ダウンロード」ボタン](images/ja/browse-preview-download.png)

トップページのカードに、実際のスクリーンショットやデモのプレビューが表示されます。リポジトリを一つずつ開いて README を探す必要はありません。Release のインストーラーがあるプロジェクトには、カード上に「ダウンロード」ボタンが出ます。

### ワンクリックで OS 別のインストールパッケージを直接ダウンロード
![ワンクリックで OS 別のインストールパッケージを直接ダウンロード](images/ja/quick-download.png)

カードの「ダウンロード」を押すと、その場でクイックダウンロード画面が開きます。Windows / macOS / Linux ごとに分かれ、アーキテクチャとファイルサイズ付きの直接リンクからすぐ保存できます。

### プロジェクト詳細ページでプレビューと情報をまとめて確認
![プロジェクト詳細ページでプレビューと情報をまとめて確認](images/ja/detail-preview.png)

詳細ページでは、プレビュー画像、Stars / Forks、オンラインデモ、GitHub リポジトリと公式サイトへのリンクがまとまっています。見た目を確認してから、詳しく見るかダウンロードするかを決められます。

---

## なぜ作ったのか

GitHub には素晴らしいプロジェクトが山ほどあるのに、気軽に見て回るのは意外と大変です。検索にはキーワード当てが必要で、見た目を確かめるには README を開く必要があり、インストールしたいときは Release を自分で探すことになります。

**GitHub FreeShop** は実在するオープンソースプロジェクトを取り込み、カテゴリ分けし、プレビューを付けます。ダウンロードできるものは、カードから直接入手できます。

---

## 主な特徴

### 1. 開いたらすぐプレビューが見られる
- カードと詳細ページに、実際のスクリーンショット、デモ動画、オンライン Demo を表示します。
- **53,900 件以上** のプロジェクトで、プレビュー画像・デモ動画・オンラインデモリンクをキャッシュ済みです。
- プレビューは README と公式サイトから取得し、鮮明な共有画像やスクリーンショットを優先して、小さなアイコンや使えないサムネイルは除外します。

### 2. カードからインストールパッケージを直接ダウンロード
- 利用できる Release があるプロジェクトは、カードに「ダウンロード」ボタンが表示されます。詳細ページまで進む必要はありません。
- クイックダウンロード画面では **Windows / macOS / Linux** ごとに分類し、アーキテクチャとファイルサイズ付きの直接リンクを並べます。
- インストーラーがないプロジェクトには、このボタンは表示されません。

### 3. AI による意味検索
- 探したいものを自然な言葉で書くと、意図の解析、キーワード抽出、関連語の拡張、並べ替えまでをリアルタイムに表示します。
- 正確なリポジトリ名や `owner/repo` は優先して上位に出ます。
- 名前変更や移管で重複したリポジトリは自動で統合されます。例：`zeit/next.js` → `vercel/next.js`、`shadcn/ui` → `shadcn-ui/ui`。検索結果には現在の本体だけが残ります。

### 4. Awesome リスト、6 言語、無料 API
- **13,900 件以上** の Awesome リストを分解し、詳細ページでは元の README の順番どおりカードで表示します。
- 画面は中文 / English / 日本語 / 한국어 / Español / Français に対応し、説明文は必要に応じて翻訳され、原文へもワンクリックで戻せます。
- **174 万件以上** の実在リポジトリを収録（合計 **1.69 億+ Stars**、**2,690 万+ Forks**）。20 カテゴリがあり、注目度、スター数、新しさ、最終更新で並べ替えできます。
- 無料の API、Agent Skill、MCP から、スクリプトや AI アシスタントも同じカタログを検索できます。

---

## 無料公開 API、AI Skill、MCP（登録不要・API キー不要）

スクリプト、自動化、AI エージェントからそのまま使えます。

### 公開 HTTP API（CORS 対応）
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
検索、詳細、カテゴリ、統計の一覧は **[API ドキュメント](https://github.aiserng.com/api.html)** を参照してください。

### AI Agent Skill
Skill 対応のアシスタントに次の URL を指定すると `github-freeshop-search` を使えます。
```text
https://github.aiserng.com/skill.md
```

### MCP（Streamable HTTP、キー不要）
```text
https://github.aiserng.com/mcp
```
3 つのツールがあります。
- `search_projects`：キーワード、カテゴリ、並び順でオープンソースプロジェクトを検索
- `get_project`：指定プロジェクトの詳細、指標、プレビュー情報を取得
- `list_categories`：全カテゴリと件数を取得

> 注：これらの API は GitHub FreeShop 独自のインデックスを検索するもので、GitHub API を中継するものではありません。通常利用は無料です。負荷試験ツールでの高頻度アクセスはご遠慮ください。

---

## リンク

- **サイト**：[https://github.aiserng.com](https://github.aiserng.com)
- **リアルタイム統計**：[https://github.aiserng.com/stats.html](https://github.aiserng.com/stats.html)
- **API ドキュメント**：[https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- **Agent Skill**：[https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- **MCP Endpoint**：`https://github.aiserng.com/mcp`
