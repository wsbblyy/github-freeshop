# GitHub FreeShop

GitHub をアプリストアのように眺める —— **174 万件以上** の実在するオープンソースプロジェクトを検索・発見できます。

サイトを開く：**[https://github.aiserng.com](https://github.aiserng.com)**

[中文](../README.md) · [English](README.en.md) · **日本語** · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md)

---

## スクリーンショット

### トップページ · ライトモード（Material You）
![GitHub FreeShop 日本語トップページ ライトモード](images/ja/home-light.png)

### トップページ · ダークモード（Material You）
![GitHub FreeShop 日本語トップページ ダークモード](images/ja/home-dark.png)

### プロジェクト詳細とデモプレビュー（`mrdoob/three.js`）
![GitHub FreeShop 日本語プロジェクト詳細](images/ja/detail.png)

---

## なぜ作ったのか

GitHub には素晴らしいプロジェクトが山ほどあるのに、気軽に見て回るのは意外と大変です。検索にはキーワード当てが必要で、英語の長い README を次々読むのも疲れ、Awesome リストを開くとリンクの壁がずらっと並びます。

**GitHub FreeShop** は、GitHub の実在するオープンソースプロジェクトを継続的に取り込み、カテゴリ分けとプレビュー画像抽出を行い、アプリストアのように直感的に探せる場所を目指しています。人間が眺めるのにも、AI アシスタントに検索させるのにも便利です。

---

## 主な特徴

### 1. リアルタイム収録規模と 20 カテゴリ
- **1,747,000 件以上** の実在する GitHub リポジトリを収録（合計 **1.68 億+ Stars**、**2,680 万+ Forks**）。複数ソースから継続的に差分同期しています。
- **20 のカテゴリ**：AI・LLM（12.8 万+）、開発ツール（12.8 万+）、データ・自動化（7.9 万+）、生産性・デスクトップ（5.7 万+）、Web・フロントエンド（4.8 万+）、バックエンド・インフラ（3.7 万+）、セキュリティ・ネットワーク（2.2 万+）、金融（1.6 万+）、Awesome リスト（1.39 万+）、ゲーム、メディア・デザイン、ビジネス・管理、学習・チュートリアル、IoT・ハードウェア、トレーディング、ソーシャル・通信、UI コンポーネント、OS・システム、科学・研究など。
- **注目度順 / スター数順 / プロジェクトの新しさ / 最終更新日時順** で並び替え可能。

### 2. AI ストリーミングスマート検索
- 自然言語でそのまま検索でき、AI の思考プロセス（意図解析・コア語抽出・キーワード拡張・関連度ランキング）をリアルタイムにストリーミング表示します。
- 正確なリポジトリ名や `owner/repo` の一致は優先的に上位へ表示されます。

### 3. スマートなデモ・プレビュー画像抽出
- **53,700 件以上** のプロジェクトで、プレビュー画像・デモ動画・オンラインデモリンクを抽出・キャッシュ済み。
- README と公式サイトの双方からプレビューを取得。`og:image` / `twitter:image` や高解像度 `srcset` を優先検出し、パスパターンごとのサンプリングと HTTP `Range` ヘッダーでのサイズ判定により、小さなアイコンやサムネイル群を賢くスキップします。

### 4. Material 3 / Material You UI と心地よいマイクロインタラクション
- **5 種類のダイナミック配色 + 波紋ライト/ダーク切替**：Violet / Ocean Blue / Emerald / Rose / Monochrome の 5 つの Material You テーマを搭載。明暗切替時にはボタン位置から画面全体へ波紋が広がります。
- **マグネティック・ピル並び替えバー**：ばね物理で滑らかに追従する並び替えタブ（キーボードの矢印キーにも対応）。
- **ダイナミック・ノッチ AI 検索インジケーター**：AI ストリーミング検索中に上部へ状態ピルが浮かび上がり、完了すると自動で収まります。
- **ズーム対応ガラスライトボックス**：カードのサムネイルや詳細ページのプレビュー画像から全画面ライトボックスを起動でき、100%〜400% ズーム、ドラッグ移動、複数画像切替、リンクコピーに対応。
- **インタラクティブ ASCII フッター**：全幅の `GITHUB FREESHOP` ASCII バナーが、ホバー時に現在のテーマカラーで波打つようにデコードされます。

### 5. Awesome リスト展開・リネーム重複排除・静かな自動更新
- **Awesome リストをカード化**：**13,900 件以上** の Awesome リポジトリを、元の README の順番そのままにカード一覧として展開。
- **リネーム・移行リポジトリの自動重複排除**：`zeit/next.js` → `vercel/next.js`、`shadcn/ui` → `shadcn-ui/ui`、`comfyanonymous/ComfyUI` → `Comfy-Org/ComfyUI` などの移行済みリポジトリを自動でエイリアス統合。
- **6 言語対応 + 自動翻訳**：中国語 / 英語 / 日本語 / 韓国語 / スペイン語 / フランス語に対応。説明文は自動翻訳され、ワンクリックで原文へ切り替え可能。
- **30 秒ごとの静かなインプレース更新**：閲覧中に裏側でデータを更新しても、カードの並び順が飛んだりスクロール位置がずれたりしません。

---

## 無料の公開 API・AI Skill・MCP（登録不要・API キー不要）

スクリプトや自動化ワークフロー、AI エージェントからそのまま利用できます：

### 公開 HTTP API（CORS 対応）
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
検索・詳細・カテゴリ・統計エンドポイントの仕様は **[API ドキュメント](https://github.aiserng.com/api.html)** をご覧ください。

### AI Agent Skill
Skill 対応アシスタントに以下を読み込ませるだけで `github-freeshop-search` が使えます：
```text
https://github.aiserng.com/skill.md
```

### MCP（Streamable HTTP・キー不要）
```text
https://github.aiserng.com/mcp
```
収録ツール（3 つ）：
- `search_projects`：キーワード・カテゴリ・並び順でプロジェクトを検索
- `get_project`：プロジェクトの詳細情報・指標・プレビューを取得
- `list_categories`：全カテゴリと収録件数を取得

> ご注意：これらの API は GitHub API のプロキシではなく本サイト独自のインデックスを検索します。日常利用は無料ですが、負荷テストツールでの大量アクセスはご遠慮ください。

---

## リンク

- **サイト**：[https://github.aiserng.com](https://github.aiserng.com)
- **リアルタイム統計**：[https://github.aiserng.com/stats.html](https://github.aiserng.com/stats.html)
- **API ドキュメント**：[https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- **Agent Skill**：[https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- **MCP エンドポイント**：`https://github.aiserng.com/mcp`
