# GitHub FreeShop

Browse GitHub like an app store — see project previews right away, and download installers straight from the card when a project has them.

Live site: **[https://github.aiserng.com](https://github.aiserng.com)**

[中文](../README.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md)

---

## What you can do here

### Cards show real previews and a Download button
![Cards show real previews and a Download button](images/en/browse-preview-download.png)

The homepage shows real product screenshots and demo previews on the cards, so you do not have to open each repository and dig through its README. Projects with release installers also get a **Download** button right on the card.

### Download installers by platform in one click
![Download installers by platform in one click](images/en/quick-download.png)

Click **Download** on a card and a quick-download window opens immediately. Installers are grouped by Windows / macOS / Linux, with architecture and file size, and each one is a direct download link.

### Project details with a visual preview and the key links
![Project details with a visual preview and the key links](images/en/detail-preview.png)

The detail page puts the preview image, Stars / Forks, live demos, and the GitHub and website links together, so you can see what a project looks like before you go further or download it.

---

## Why GitHub FreeShop

GitHub is full of great open-source projects, but browsing them is still awkward: search makes you guess keywords, English descriptions take time to skim, checking what a project looks like means opening its README, and finding an installer means hunting through Releases.

**GitHub FreeShop** indexes real open-source projects, sorts them into categories, and attaches previews. When a project can be downloaded, the card itself offers the download.

---

## Key features

### 1. See previews as soon as you open the site
- Cards and detail pages show real screenshots, demo videos, and live demo links, so you do not have to open repositories one by one.
- **53,900+** projects already have cached previews, demo videos, or live demo links.
- Previews are taken from the README and the project website, preferring clear share images and screenshots while skipping tiny icons and useless thumbnails.

### 2. Download installers directly from the card
- If a project has a usable Release, its card shows a **Download** button. You do not have to open the detail page first.
- The quick-download window groups files by **Windows / macOS / Linux** and lists direct links with architecture and file size.
- Projects without installers do not show the button.

### 3. AI semantic search
- Describe what you want in natural language. The search streams its progress: understanding the request, picking keywords, expanding related terms, and ranking results.
- Exact repository names and `owner/repo` matches are ranked first.
- Renamed or transferred duplicates are merged automatically, for example `zeit/next.js` → `vercel/next.js` and `shadcn/ui` → `shadcn-ui/ui`, so only the current repository remains.

### 4. Awesome lists, six languages, and a free API
- **13,900+** Awesome lists are unpacked into project cards, kept in the original README order.
- The interface is available in Chinese, English, Japanese, Korean, Spanish, and French. Descriptions are translated on demand, and you can switch back to the original text.
- **1,747,000+** real repositories are indexed (**169.2M+ Stars**, **26.9M+ Forks**) across 20 categories, sortable by trending, stars, project age, and recently updated.
- A free API, Agent Skill, and MCP endpoint let scripts and AI assistants search the same catalog.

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
