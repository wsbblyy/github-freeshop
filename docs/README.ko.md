# GitHub FreeShop

GitHub을 앱스토어처럼 둘러보세요 — **174만 개 이상**의 실제 오픈소스 프로젝트를 탐색하고 검색할 수 있습니다.

바로 가기: **[https://github.aiserng.com](https://github.aiserng.com)**

[中文](../README.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md) · [Français](README.fr.md)

---

## 화면 미리보기

### 홈 · 라이트 모드 (Material You)
![GitHub FreeShop 한국어 홈 라이트 모드](images/ko/home-light.png)

### 홈 · 다크 모드 (Material You)
![GitHub FreeShop 한국어 홈 다크 모드](images/ko/home-dark.png)

### 프로젝트 상세 및 데모 미리보기 (`mrdoob/three.js`)
![GitHub FreeShop 한국어 프로젝트 상세](images/ko/detail.png)

---

## 만든 이유

GitHub에는 훌륭한 오픈소스가 넘쳐나지만 가볍게 둘러보기는 의외로 번거롭습니다. 검색하려면 정확한 키워드를 맞춰야 하고, 영어 설명을 계속 훑는 것도 피곤하며, Awesome 저장소를 열면 끝없는 링크 목록만 펼쳐집니다.

**GitHub FreeShop**은 실제 GitHub 오픈소스 프로젝트를 지속적으로 수집해 깔끔하게 분류하고 미리보기 이미지까지 정리해, 앱스토어처럼 편하게 탐색할 수 있게 만든 공간입니다. 직접 찾아볼 때는 물론 AI 에이전트가 검색할 때도 유용합니다.

---

## 주요 기능

### 1. 실시간 카탈로그 및 20개 큐레이션 카테고리
- **1,747,000개 이상**의 실제 GitHub 저장소 색인 완료(누적 **1.68억+ Stars**, **2,680만+ Forks**), 다중 소스 기반 증분 동기화.
- **20개 카테고리**: AI & LLM(12.8만+), 개발 도구(12.8만+), 데이터 & 자동화(7.9만+), 생산성 & 데스크톱(5.7만+), 웹 & 프론트엔드(4.8만+), 백엔드 & 인프라(3.7만+), 보안 & 네트워크(2.2만+), 금융(1.6만+), Awesome 리스트(1.39만+), 게임, 미디어 & 디자인, 비즈니스 & 관리, 학습 & 튜토리얼, IoT & 하드웨어, 트레이딩, 소셜 & 커뮤니케이션, UI & 컴포넌트, OS & 시스템, 과학 & 연구 등.
- **인기순 / 스타순 / 프로젝트 연식 / 최근 업데이트순** 정렬 지원.

### 2. AI 스트리밍 스마트 검색
- 자연어로 검색하면 AI의 사고 과정(의도 분석, 핵심 키워드 추출, 확장 키워드 생성 및 관련도 정렬)을 실시간 스트리밍으로 보여줍니다.
- 정확한 저장소 이름 및 `owner/repo` 일치는 자동으로 최상단에 우선 노출됩니다.

### 3. 스마트 데모 및 미리보기 이미지 추출
- **53,700개 이상**의 프로젝트에 미리보기 이미지, 데모 영상, 라이브 데모 링크가 캐시되어 있습니다.
- README와 공식 웹사이트 양쪽에서 이미지를 추출하며 `og:image` / `twitter:image` 및 고해상도 `srcset`을 우선 선별하고, 경로 패턴 샘플링과 HTTP `Range` 헤더 크기 검사로 작은 아이콘이나 깨진 썸네일을 걸러냅니다.

### 4. Material 3 / Material You UI 및 마이크로 인터랙션
- **5가지 다이내믹 팔레트 + 방사형 파동 라이트/다크 전환**: Violet, Ocean Blue, Emerald, Rose, Monochrome 테마를 지원하며, 라이트/다크 전환 시 버튼 위치에서 화면 전체로 파동이 퍼집니다.
- **마그네틱 필 정렬 탭**: 스프링 물리 기반으로 부드럽게 따라오는 정렬 탭(키보드 방향키 지원).
- **다이내믹 노치 AI 검색 인디케이터**: AI 스트리밍 검색 진행 중 상단에 상태 캡슐이 나타나 진행 단계를 보여주고 완료 후 자동으로 접힙니다.
- **확대 가능한 글래스 라이트박스**: 카드 썸네일이나 상세 페이지 미리보기에서 전체 화면 라이트박스를 열어 100%–400% 확대/축소, 드래그 이동, 갤러리 전환, 원본 링크 복사를 할 수 있습니다.
- **인터랙티브 ASCII 푸터**: 전체 너비 `GITHUB FREESHOP` ASCII 배너가 마우스 오버 시 현재 테마 색상으로 물결치며 디코딩됩니다.

### 5. Awesome 리스트 카드화 · 이름 변경 중복 제거 · 무중단 갱신
- **Awesome 리스트 순서대로 보기**: **13,900개 이상**의 Awesome 저장소를 원본 README 순서 그대로 깔끔한 프로젝트 카드로 펼쳐 보여줍니다.
- **이름 변경/이전 저장소 자동 중복 제거**: `zeit/next.js` → `vercel/next.js`, `shadcn/ui` → `shadcn-ui/ui`, `comfyanonymous/ComfyUI` → `Comfy-Org/ComfyUI` 같은 이전 저장소를 별칭 매핑으로 자동 통합합니다.
- **6개 언어 지원 + 자동 번역**: 중국어, 영어, 일본어, 한국어, 스페인어, 프랑스어 UI와 자동 번역을 제공하며 원클릭으로 원문을 확인할 수 있습니다.
- **30초 백그라운드 무중단 갱신**: 목록을 보는 동안 뒤에서 조용히 데이터를 갱신해 카드 순서가 튀거나 스크롤이 방해받지 않습니다.

---

## 무료 공개 API · AI Skill · MCP (가입 불필요 · API 키 불필요)

스크립트, 워크플로, AI 에이전트에서 바로 연동할 수 있습니다:

### 공개 HTTP API (CORS 지원)
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
전체 검색·상세·카테고리·통계 엔드포인트는 **[API 문서](https://github.aiserng.com/api.html)**에서 확인하세요.

### AI Agent Skill
Skill을 지원하는 어시스턴트에 아래 URL을 전달하면 `github-freeshop-search`를 바로 사용할 수 있습니다:
```text
https://github.aiserng.com/skill.md
```

### MCP (Streamable HTTP, 키 불필요)
```text
https://github.aiserng.com/mcp
```
제공 도구 3종:
- `search_projects` — 키워드, 카테고리, 정렬 기준으로 프로젝트 검색
- `get_project` — 프로젝트 상세 정보, 지표 및 미리보기 조회
- `list_categories` — 전체 카테고리 및 프로젝트 수 조회

> 안내: API는 GitHub API 프록시가 아닌 본 사이트 자체 인덱스를 조회합니다. 일상적인 사용은 무료이며 부하 테스트 도구로 과도하게 호출하지 말아 주세요.

---

## 링크

- **웹사이트**: [https://github.aiserng.com](https://github.aiserng.com)
- **실시간 통계**: [https://github.aiserng.com/stats.html](https://github.aiserng.com/stats.html)
- **API 문서**: [https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- **Agent Skill**: [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- **MCP 엔드포인트**: `https://github.aiserng.com/mcp`
