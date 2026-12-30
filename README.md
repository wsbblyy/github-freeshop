# GitHub FreeShop

把 GitHub 当应用商店逛 —— 浏览、搜索并发现 **174 万+** 真实开源项目。

在线访问：**[https://github.aiserng.com](https://github.aiserng.com)**

**中文** · [English](docs/README.en.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md) · [Español](docs/README.es.md) · [Français](docs/README.fr.md)

---

## 界面预览

### 首页 · 浅色模式（Material You）
![GitHub FreeShop 中文首页浅色模式](docs/images/zh/home-light.png)

### 首页 · 深色模式（Material You）
![GitHub FreeShop 中文首页深色模式](docs/images/zh/home-dark.png)

### 项目详情页与官网/README 效果预览（`mrdoob/three.js`）
![GitHub FreeShop 中文项目详情页](docs/images/zh/detail.png)

---

## 为什么做这个

GitHub 上好东西太多，但想随便逛逛其实挺费劲：搜索要猜关键词，英文简介扫起来累，点进一个 Awesome 仓库又是一整面链接墙。

**GitHub FreeShop** 把 GitHub 上的真实开源项目持续同步进来、分好类、配好预览图，打开就能像逛应用商店一样随手刷；无论你想找工具、追热点，还是让自己的 AI 助手直接来搜，都顺手得多。

---

## 核心特性

### 1. 实时收录规模与 20 大精选分类
- 已索引 **1,747,000+** 真实开源仓库（累计 **1.68 亿+ Stars**、**2,680 万+ Forks**），多源持续增量同步。
- 覆盖 **20 个细分分类**：AI 与大模型（12.8 万+）、开发工具（12.8 万+）、数据与自动化（7.9 万+）、效率与桌面（5.7 万+）、Web 与前端（4.8 万+）、后端与基础设施（3.7 万+）、安全与网络（2.2 万+）、金融（1.6 万+）、Awesome 系列（1.39 万+）、游戏、多媒体与设计、商业与管理、学习与教程、物联网与硬件、交易、社交与通讯、UI 组件、操作系统与系统、科学与研究等。
- 支持按 **近期热度 / 星标最多 / 项目年龄 / 最近更新时间** 四种维度排序。

### 2. AI 流式智能搜索
- 支持自然语言直接提问，实时流式展示 AI 思考过程（解析意图、提炼核心词、扩展相关关键词与相关性重排）。
- 同时对精确仓库名与 `owner/repo` 全称进行优先提权，搜具体项目一步到位。

### 3. 智能 Demo 与官网预览图提取
- 已为 **53,700+** 个项目提取并缓存可预览的效果图、演示视频与在线 Demo 链接。
- 支持从项目 README 与官网双渠道提取预览图，自动识别 `og:image` / `twitter:image`、`srcset` 高清图，结合路径模式分组抽样与 HTTP `Range` 文件头尺寸探测，过滤小图标与无效缩略图。

### 4. Material 3 / Material You 现代界面与细腻交互
- **5 套动态配色 + 深浅色波纹切换**：内置 Violet、Ocean Blue、Emerald、Rose、Monochrome 五套 Material You tonal 配色，切换明暗模式时从按钮位置发散全屏径向波纹。
- **磁吸排序条**：排序选项卡采用双边弹簧物理磁吸胶囊，滑动跟手、支持键盘方向键导航。
- **灵动岛 AI 搜索态**：AI 流式搜索进行时顶部浮现灵动岛状态胶囊，实时展示阶段进度，完成后自动收起。
- **可缩放毛玻璃灯箱**：卡片缩略图与详情页 Demo 图悬停弹出毛玻璃胶囊工具条，点击进入全屏灯箱，支持 100%–400% 滚轮/双击缩放、拖拽平移、多图切换与原图链接复制。
- **交互式 ASCII 字符页脚**：全宽 `GITHUB FREESHOP` ASCII 大字，鼠标划过时以当前主题色动态扰动解码。

### 5. Awesome 清单拆解、改名去重与无感刷新
- **Awesome 系列按序卡片化**：已拆解 **13,900+** 个 Awesome 清单，详情页按原 README 顺序展示收录项目卡片，告别在长篇 Markdown 链接墙里翻找。
- **改名/迁移仓库自动去重**：内置仓库别名映射与跳转核验，自动合并 `zeit/next.js` → `vercel/next.js`、`shadcn/ui` → `shadcn-ui/ui`、`comfyanonymous/ComfyUI` → `Comfy-Org/ComfyUI` 等历史迁移重复项。
- **6 语言界面 + 按需翻译**：原生支持 中文 / English / 日本語 / 한국어 / Español / Français，简介自动翻译且支持一键切换查看原文。
- **30 秒静默原地刷新**：浏览列表时后台自动更新数据，不重排卡片、不打断阅读位置。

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
