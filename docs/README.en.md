# GitHub FreeShop

Browse GitHub like an app store — explore, search, and discover **1.74M+** real open-source projects.

Live site: **[https://github.aiserng.com](https://github.aiserng.com)**

[中文](../README.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md)

---

## Screenshots

### Homepage · Light Mode (Material You)
![GitHub FreeShop English Homepage Light Mode](images/en/home-light.png)

### Homepage · Dark Mode (Material You)
![GitHub FreeShop English Homepage Dark Mode](images/en/home-dark.png)

### Project Detail & Smart Demo Preview (`mrdoob/three.js`)
![GitHub FreeShop English Project Detail](images/en/detail.png)

---

## Why GitHub FreeShop

GitHub is packed with incredible open-source projects, yet casual discovery is still surprisingly clunky: search forces you to guess exact keywords, skimming endless READMEs takes time, and opening an Awesome list drops you in front of a massive wall of raw links.

**GitHub FreeShop** continuously indexes real GitHub repositories, organizes them into clear categories, extracts visual previews, and wraps everything in a fast, browsable storefront — built for both humans and AI assistants.

---

## Key Features

### 1. Live Catalog & 20 Curated Categories
- **1,747,000+** real GitHub repositories indexed (**168.7M+ Stars**, **26.8M+ Forks**), kept fresh via continuous multi-source incremental sync.
- **20 curated categories**: AI & LLMs (128k+), Dev Tools (128k+), Data & Automation (79k+), Productivity & Desktop (57k+), Web & Frontend (48k+), Backend & Infra (37k+), Security & Networking (22k+), Finance (16k+), Awesome Lists (13.9k+), Games, Media & Design, Business & Management, Learning & Tutorials, IoT & Hardware, Trading, Social & Communication, UI & Components, OS & System, Science & Research, and Other Open Source.
- Sort by **Trending**, **Most Stars**, **Project Age**, or **Recently Updated**.

### 2. AI Smart Streaming Search
- Ask in natural language and watch the AI search pipeline stream in real time — parsing intent, extracting anchor terms, expanding keywords, and ranking results.
- Exact repository names and `owner/repo` matches are boosted to the top automatically.

### 3. Smart Demo & Preview Extraction
- **53,700+** projects come with cached visual previews, demo videos, and live links.
- Extracts preview images from both READMEs and official project websites — recognizing `og:image` / `twitter:image` and high-res `srcset` candidates, sampling by path pattern to skip tiny thumbnail grids, and probing image dimensions via HTTP `Range` headers.

### 4. Material 3 / Material You UI & Micro-Interactions
- **5 Dynamic Palettes + Radial-Wave Day/Night Switch**: Violet, Ocean Blue, Emerald, Rose, and Monochrome Material You themes with a full-screen radial-wave light/dark transition.
- **Magnetic Pill Sort Tabs**: Spring-physics magnetic highlight pill with keyboard navigation.
- **Dynamic Notch AI Indicator**: A floating activity pill below the header tracks live AI streaming search stages and collapses automatically once done.
- **Zoomable Pill Hover Lightbox**: Hover any card or detail preview to reveal quick actions; click to open a fullscreen lightbox supporting 100%–400% zoom, drag-to-pan, gallery navigation, and one-click link copy.
- **Interactive ASCII Wordmark Footer**: Full-width `GITHUB FREESHOP` ASCII banner that ripples and decodes on hover in your active theme color.

### 5. Unpacked Awesome Lists, Repo Deduplication & Silent Refresh
- **Awesome Lists as Cards**: **13,900+** Awesome repositories unpacked into clean project cards in their original README order.
- **Renamed/Transferred Repo Deduplication**: Automatic alias mapping merges migrated repos cleanly (e.g., `zeit/next.js` → `vercel/next.js`, `shadcn/ui` → `shadcn-ui/ui`, `comfyanonymous/ComfyUI` → `Comfy-Org/ComfyUI`).
- **6 Languages + On-Demand Translation**: Full UI localization in Chinese, English, Japanese, Korean, Spanish, and French, with automatic description translation and one-click toggle back to the original text.
- **30-Second Silent In-Place Refresh**: Background polling refreshes metrics without reshuffling cards or interrupting your scroll position.

---

## Free Public API, AI Skill & MCP (No Signup, No API Key)

Ready for scripts, workflows, and AI agents out of the box:

### Public HTTP API (CORS Enabled)
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
See all endpoints (search, project detail, categories, stats) in the **[API Documentation](https://github.aiserng.com/api.html)**.

### AI Agent Skill
Point any Skill-capable assistant to:
```text
https://github.aiserng.com/skill.md
```
(Skill name: `github-freeshop-search`)

### MCP (Streamable HTTP, No Key Required)
```text
https://github.aiserng.com/mcp
```
Includes 3 tools:
- `search_projects` — search open-source projects by query, category, and sort order
- `get_project` — fetch full project details, metrics, and demo previews
- `list_categories` — list all categories and project counts

> Note: All endpoints query GitHub FreeShop's own index rather than proxying the GitHub API. Free for normal daily use — please avoid hammering it with load-testing tools.

---

## Links

- **Website**: [https://github.aiserng.com](https://github.aiserng.com)
- **Live Stats**: [https://github.aiserng.com/stats.html](https://github.aiserng.com/stats.html)
- **API Docs**: [https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- **Agent Skill**: [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- **MCP Endpoint**: `https://github.aiserng.com/mcp`
