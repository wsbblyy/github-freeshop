# GitHub FreeShop

把 GitHub 当应用商店逛 —— 打开就能看项目预览图，有安装包的项目还能在卡片上直接下载。

在线访问：**[https://github.aiserng.com](https://github.aiserng.com)**

**中文** · [English](docs/README.en.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md) · [Español](docs/README.es.md) · [Français](docs/README.fr.md)

---

## 你能直接用到的

### 卡片自带预览图与「下载」按钮
![卡片自带预览图与「下载」按钮](docs/images/zh/browse-preview-download.png)

打开首页就能看到项目的真实截图和效果预览，不用逐个点进仓库翻 README。有 Release 安装包的项目，卡片上会直接出现「下载」按钮。

### 一键分平台直接下载安装包
![一键分平台直接下载安装包](docs/images/zh/quick-download.png)

点卡片上的「下载」，当场弹出快捷下载窗口。安装包按 Windows / macOS / Linux 分好类，带架构和文件大小，点一下就能直链下载。

### 项目详情页可视化预览与信息聚合
![项目详情页可视化预览与信息聚合](docs/images/zh/detail-preview.png)

详情页把大图预览、Stars / Forks、在线演示，以及 GitHub 仓库和官网链接放在一起，看完效果就能决定要不要继续了解或下载。

---

## 为什么做这个

GitHub 上好东西太多，但想随便逛逛其实挺费劲：搜索要猜关键词，英文简介扫起来累，想确认项目长什么样还得点进仓库翻 README，想装软件又要自己找 Release。

**GitHub FreeShop** 把真实开源项目同步进来、分好类、配好预览图。能下载的项目，主卡片上直接给出下载入口。

---

## 核心特点

### 1. 打开就能看预览图
- 卡片和详情页直接展示真实产品截图、演示视频和在线 Demo，不用逐个点进仓库翻 README。
- 已为 **53,900+** 个项目提取并缓存预览图、演示视频与在线 Demo 链接。
- 预览图来自项目 README 和官网，会优先采用清晰的分享图和截图，并过滤小图标、无效缩略图。

### 2. 主卡片一键直接下载安装包
- 有可用 Release 的项目，主卡片直接显示「下载」按钮，不用先跳进详情页再找安装包。
- 点击后弹出快捷下载窗口，按 **Windows / macOS / Linux** 分类列出直链，并标明架构和文件大小。
- 没有安装包的项目不会显示这个按钮，避免点进去却下不到东西。

### 3. AI 智能语义搜索
- 用自然语言描述你想找的项目，搜索过程会实时流式展示：解析意图、提炼关键词、扩展相关词并重新排序。
- 精确仓库名和 `owner/repo` 会优先排到前面。
- 改名或迁移过的重复仓库会自动合并，例如 `zeit/next.js` → `vercel/next.js`、`shadcn/ui` → `shadcn-ui/ui`，搜索结果里只保留当前主仓库。

### 4. Awesome 清单、多语言与免费接口
- 已拆解 **13,900+** 个 Awesome 清单，详情页按原 README 顺序把收录项目展示成卡片。
- 界面支持中文 / English / 日本語 / 한국어 / Español / Français，简介会按需翻译，也可以一键切回原文。
- 已索引 **1,747,000+** 真实开源仓库（累计 **1.69 亿+ Stars**、**2,690 万+ Forks**），覆盖 20 个分类，可按近期热度、星标、项目年龄和最近更新排序。
- 免费开放 API、Agent Skill 和 MCP，脚本和 AI 助手可以直接来搜。

---

## 免费开放接口（免注册、免 API Key）

欢迎脚本、自动化工作流与各类 AI Agent 直接接入：

### 公开 HTTP API（支持 CORS）
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
完整搜索、详情、分类与统计接口文档见 **[API 说明页](https://github.aiserng.com/api.html)**。

### AI Agent Skill
将支持 Skill 的助手直接指向以下地址即可启用 `github-freeshop-search`：
```text
https://github.aiserng.com/skill.md
```

### MCP（Streamable HTTP，免密钥）
```text
https://github.aiserng.com/mcp
```
内置 3 个工具：
- `search_projects`：按关键词、分类、排序方式搜索开源项目
- `get_project`：获取指定项目详情、指标与预览信息
- `list_categories`：获取全部分类与项目数量

> 提示：接口查询的是本站自有索引，并非透传 GitHub API，日常使用完全免费，请勿使用压测工具高频刷接口。

---

## 快速传送门

- **主站**：[https://github.aiserng.com](https://github.aiserng.com)
- **实时统计**：[https://github.aiserng.com/stats.html](https://github.aiserng.com/stats.html)
- **API 文档**：[https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- **Agent Skill**：[https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- **MCP Endpoint**：`https://github.aiserng.com/mcp`
