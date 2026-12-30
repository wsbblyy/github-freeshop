# GitHub FreeShop

GitHub을 앱스토어처럼 둘러보세요 — 열자마자 프로젝트 미리보기를 볼 수 있고, 설치 파일이 있는 프로젝트는 카드에서 바로 다운로드할 수 있습니다.

바로 가기: **[https://github.aiserng.com](https://github.aiserng.com)**

[中文](../README.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md) · [Français](README.fr.md)

---

## 바로 쓸 수 있는 기능

### 카드에 미리보기 이미지와 「다운로드」 버튼
![카드에 미리보기 이미지와 「다운로드」 버튼](images/ko/browse-preview-download.png)

홈 화면 카드에서 실제 스크린샷과 데모 미리보기를 바로 볼 수 있습니다. 저장소를 하나씩 열어 README를 뒤질 필요가 없습니다. Release 설치 파일이 있는 프로젝트는 카드에 「다운로드」 버튼이 함께 표시됩니다.

### 한 번의 클릭으로 운영체제별 설치 파일 바로 다운로드
![한 번의 클릭으로 운영체제별 설치 파일 바로 다운로드](images/ko/quick-download.png)

카드의 「다운로드」를 누르면 빠른 다운로드 창이 바로 열립니다. 설치 파일은 Windows / macOS / Linux로 나뉘고, 아키텍처와 파일 크기가 표시된 직접 링크로 받을 수 있습니다.

### 프로젝트 상세 페이지에서 미리보기와 정보를 한눈에
![프로젝트 상세 페이지에서 미리보기와 정보를 한눈에](images/ko/detail-preview.png)

상세 페이지에는 미리보기 이미지, Stars / Forks, 온라인 데모, GitHub 저장소와 공식 사이트 링크가 모여 있습니다. 모습을 확인한 뒤 더 살펴볼지, 다운로드할지 정할 수 있습니다.

---

## 만든 이유

GitHub에는 훌륭한 오픈소스가 많지만, 가볍게 둘러보기는 번거롭습니다. 검색은 정확한 키워드를 맞춰야 하고, 프로젝트가 어떻게 생겼는지 보려면 README를 열어야 하며, 설치하려면 Release를 직접 찾아야 합니다.

**GitHub FreeShop**은 실제 오픈소스 프로젝트를 모아 분류하고 미리보기를 붙입니다. 다운로드할 수 있는 프로젝트는 카드에서 바로 받을 수 있습니다.

---

## 핵심 특징

### 1. 열자마자 미리보기
- 카드와 상세 페이지에 실제 스크린샷, 데모 영상, 온라인 Demo 링크를 보여 줍니다.
- **53,900개 이상**의 프로젝트에 미리보기 이미지, 데모 영상, 온라인 데모 링크가 캐시되어 있습니다.
- 미리보기는 README와 공식 사이트에서 가져오며, 선명한 공유 이미지와 스크린샷을 우선하고 작은 아이콘이나 쓸모없는 썸네일은 걸러 냅니다.

### 2. 카드에서 설치 파일 바로 다운로드
- 사용 가능한 Release가 있으면 카드에 「다운로드」 버튼이 표시됩니다. 상세 페이지까지 들어가지 않아도 됩니다.
- 빠른 다운로드 창은 **Windows / macOS / Linux**별로 나누고, 아키텍처와 파일 크기가 있는 직접 링크를 보여 줍니다.
- 설치 파일이 없는 프로젝트에는 이 버튼이 나오지 않습니다.

### 3. AI 의미 검색
- 찾고 싶은 것을 자연어로 적으면, 의도 파악, 핵심어 추출, 관련어 확장, 재정렬 과정이 실시간으로 표시됩니다.
- 정확한 저장소 이름과 `owner/repo`는 앞쪽에 우선 배치됩니다.
- 이름이 바뀌거나 이전된 중복 저장소는 자동으로 합쳐집니다. 예: `zeit/next.js` → `vercel/next.js`, `shadcn/ui` → `shadcn-ui/ui`. 검색 결과에는 현재 대표 저장소만 남습니다.

### 4. Awesome 목록, 6개 언어, 무료 API
- **13,900개 이상**의 Awesome 목록을 풀어, 상세 페이지에서 원래 README 순서대로 카드로 보여 줍니다.
- 화면은 中文 / English / 日本語 / 한국어 / Español / Français를 지원하며, 설명은 필요할 때 번역되고 원문으로 바로 되돌릴 수 있습니다.
- **174만 개 이상**의 실제 저장소를 수록했습니다(누적 **1.69억+ Stars**, **2,690만+ Forks**). 20개 분류가 있고, 인기, 스타, 프로젝트 연령, 최근 업데이트로 정렬할 수 있습니다.
- 무료 API, Agent Skill, MCP로 스크립트와 AI 도우미도 같은 목록을 검색할 수 있습니다.

---

## 무료 공개 API, AI Skill, MCP (가입 없음, API 키 없음)

스크립트, 자동화, AI 에이전트가 바로 연결할 수 있습니다.

### 공개 HTTP API (CORS 지원)
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
검색, 상세, 분류, 통계 인터페이스는 **[API 문서](https://github.aiserng.com/api.html)** 를 참고하세요.

### AI Agent Skill
Skill을 지원하는 도우미에 아래 주소를 지정하면 `github-freeshop-search`를 사용할 수 있습니다.
```text
https://github.aiserng.com/skill.md
```

### MCP (Streamable HTTP, 키 불필요)
```text
https://github.aiserng.com/mcp
```
도구 3개가 있습니다.
- `search_projects`: 키워드, 분류, 정렬 방식으로 오픈소스 프로젝트 검색
- `get_project`: 지정한 프로젝트의 상세 정보, 지표, 미리보기 가져오기
- `list_categories`: 전체 분류와 프로젝트 수 가져오기

> 안내: 이 인터페이스는 GitHub FreeShop 자체 색인을 조회하며 GitHub API를 그대로 전달하지 않습니다. 일상적인 사용은 무료입니다. 부하 테스트 도구로 과도하게 호출하지 말아 주세요.

---

## 바로가기

- **사이트**: [https://github.aiserng.com](https://github.aiserng.com)
- **실시간 통계**: [https://github.aiserng.com/stats.html](https://github.aiserng.com/stats.html)
- **API 문서**: [https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- **Agent Skill**: [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- **MCP Endpoint**: `https://github.aiserng.com/mcp`
