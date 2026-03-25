# NUGABOX 웹 퍼블리싱 (템플릿 프로젝트)

## 개요

NUGABOX의 웹 퍼블리싱을 위한 보일러플레이트 코드입니다. 
새 프로젝트 시작 시 이 템플릿을 사용하여 시작합니다.

## 📁 디렉토리 구조

```
web-publish-{site}/
├── assets/
│   ├── css/
│   │   ├── bootstrap.min.css         ← Bootstrap 5
│   │   ├── bootstrap-icons.min.css   ← Bootstrap Icons
│   │   └── style.css                 ← 전역 공통 스타일
│   ├── js/
│   │   ├── bootstrap.bundle.min.js   ← Bootstrap JS + Popper
│   │   ├── script.js                 ← 전역 공통 스크립트
│   │   ├── main.js                   ← main 전용 스크립트
│   │   └── sub.js                    ← sub 전용 스크립트
│   ├── images/
│   └── fonts/
│       └── bootstrap-icons/
├── include/
│   ├── header.html
│   └── footer.html
├── index.html                        ← main 페이지 HTML
├── sub.html                          ← sub 페이지 HTML
├── scripts/
│   └── setup.js                      ← Bootstrap 로컬 복사 스크립트
├── package.json
├── .gitignore
└── README.md
```

---

## 시작하기

### 1. 의존성 설치 및 Bootstrap 로컬 파일 복사

```bash
npm install
npm run setup
```

`npm run setup`은 `node_modules`에서 Bootstrap CSS/JS/아이콘 폰트를
`assets/` 폴더로 복사합니다. Git에는 `node_modules`를 올리지 않으므로
클론 후 반드시 실행해야 합니다.

### 2. 로컬 웹서버 실행

```bash
npm run dev
# 또는
npm start
```

브라우저가 자동으로 열리며, HTML/CSS/JS 파일 저장 시 자동 새로고침됩니다.
기본 주소: `http://localhost:3000`

### 3. 새 프로젝트 생성

```bash
# GitHub 현재 레포지토리에서 'Use this template'하여 새 레포지토리 생성 후
git clone web-publish-{site}
cd web-publish-{site}
npm install
npm run setup
```

---

## CMS 연동

이 보일러플레이트는 CMS의 파일 구조에 맞게 설계되었습니다.

| 로컬 파일 | CMS 등록 위치 | 내용 |
|---|---|---|
| `assets/css/style.css` | CSS 항목 | 파일 전체 내용 붙여넣기 (전역 공통) |
| `assets/js/script.js` | JS 항목 | 파일 전체 내용 붙여넣기 (전역 공통) |
| `include/header.html` | header 영역 | 파일 전체 내용 붙여넣기 |
| `include/footer.html` | footer 영역 | 파일 전체 내용 붙여넣기 |
| `index.html` → `<main>` 내부 | main 영역 | `<main>` 태그 내부 내용만 붙여넣기 |

> 페이지별 스크립트(`main.js`, `sub.js` 등)는 CMS JS 항목이 아닌, 해당 페이지의 `<main>` 하단에 `<script src="...">` 태그로 포함합니다.

### CMS 등록 순서

1. **CSS 등록**: `style.css` 전체 내용 → CMS CSS 항목 (전역 공통)
2. **JS 등록**: `script.js` 전체 내용 → CMS JS 항목 (전역 공통)
3. **헤더 등록**: `include/header.html` 전체 → CMS header 영역
4. **푸터 등록**: `include/footer.html` 전체 → CMS footer 영역
5. **메인 등록**: `index.html`의 `<main id="main-content">` 내부 내용 → CMS main 영역
   - 페이지 전용 스크립트가 있으면 `<main>` 내부 하단에 `<script src="assets/js/main.js">` 포함

### CMS 환경에서 include 처리

로컬 개발 시 header/footer는 `data-include` 속성으로 동적 로드됩니다.
CMS에 등록할 때는 `index.html`에서 아래 부분을 제거하고:

```html
<!-- 제거 -->
<div data-include="include/header.html"></div>
<div data-include="include/footer.html"></div>
```

CMS의 header/footer 영역에 직접 각 HTML 파일 내용을 붙여넣으세요.

### Bootstrap, 이미지 등 정적 파일 경로

CMS에 붙여넣은 HTML에서 Bootstrap CSS/JS를 참조하는 경우,
CMS의 실제 CDN 경로 또는 CMS에 업로드된 파일 경로로 수정하세요.
`style.css`와 `script.js`는 CMS가 직접 제공하므로 별도 경로 참조 불필요합니다.

---

## 📐 코딩 컨벤션

### CSS/JS 작성 원칙

- **`style.css`**: 전역 공통 스타일. Bootstrap 유틸리티 클래스를 최대한 활용하고, 커스텀 클래스는 이 파일에 작성. CMS CSS 항목에 등록됨
- **`script.js`**: 전역 공통 스크립트. 모든 페이지에서 동작해야 하는 코드만 작성. CMS JS 항목에 등록됨
- **`main.js` / `sub.js` 등**: 페이지 단위 스크립트. 해당 페이지(`index.html`, `sub.html` 등)에서만 로드
- CSS 변수(`:root`)를 통해 컬러/간격을 일관되게 관리

```css
/* style.css에서 브랜드 컬러 변경 예시 */
:root {
  --color-primary: #e63946;   /* 브랜드 메인 컬러 */
  --color-accent: #457b9d;    /* 포인트 컬러 */
}
```

```html
<!-- index.html: 전역 script.js 로드 후 페이지 전용 main.js 추가 로드 -->
<script src="assets/js/script.js"></script>
<script src="assets/js/main.js"></script>

<!-- sub.html: 전역 script.js 로드 후 페이지 전용 sub.js 추가 로드 -->
<script src="assets/js/script.js"></script>
<script src="assets/js/sub.js"></script>
```

### 섹션 구조 패턴

```html
<section class="section">
  <div class="container">
    <div class="text-center mb-5">
      <h2 class="section-title">섹션 제목</h2>
      <p class="section-subtitle">섹션 설명</p>
    </div>
    <!-- 콘텐츠 -->
  </div>
</section>
```

### 새 페이지 추가

`index.html`을 복사하여 새 파일명으로 저장 후 `<main>` 내부만 수정하세요.
header/footer는 그대로 유지됩니다.

---

## 🤖 AI 디자인 프롬프트 가이드

이 보일러플레이트 구조에 맞게 AI에게 디자인을 요청할 때 사용하는 프롬프트입니다.

---

### ✅ 기본 컨텍스트 프롬프트 (모든 요청 앞에 붙여 사용)

```
아래는 내가 사용하는 HTML 퍼블리싱 보일러플레이트 구조야. 
이 구조에 맞게 디자인을 작업해줘.

[보일러플레이트 구조]
- Bootstrap 5.3 기반 (로컬 파일 사용, CDN 아님)
- Bootstrap Icons 아이콘 사용 가능 (<i class="bi bi-{아이콘명}">)
- 전역 CSS: assets/css/style.css (이미 기본 변수와 유틸리티 클래스 포함)
- 전역 JS: assets/js/script.js
- 페이지별 JS: assets/js/main.js (index.html), assets/js/sub.js (sub.html) 등
- 헤더: include/header.html (id="site-header" 포함)
- 푸터: include/footer.html (id="site-footer" 포함)
- 메인 페이지: index.html

[style.css에 정의된 주요 CSS 변수]
--color-primary: #0d6efd
--color-text: #212529
--color-bg: #ffffff
--color-bg-soft: #f8f9fa
--color-bg-dark: #212529
--spacing-section: 80px
--font-base: "Pretendard", "Apple SD Gothic Neo", "Noto Sans KR", sans-serif
--radius-md: 8px
--transition-base: 0.2s ease

[style.css에 정의된 주요 유틸리티 클래스]
.section          → 상하 padding: var(--spacing-section)
.section-sm       → 상하 padding 절반
.section-soft     → 배경색 var(--color-bg-soft)
.section-dark     → 배경색 var(--color-bg-dark), 텍스트 밝게
.section-title    → 섹션 h2 제목 스타일
.section-subtitle → 섹션 설명 텍스트 스타일

[작업 규칙]
1. Bootstrap 유틸리티 클래스를 최대한 활용해
2. 스타일을 추가하거나 수정할 때는 <style> 태그나 인라인 스타일을 사용하지 말고 반드시 css 폴더 아래에 CSS 블록으로 제공해줘
3. CDN 링크는 절대 사용하지 마. Bootstrap, Bootstrap Icons는 이미 로컬에 있어
4. 외부 폰트(Google Fonts 등)가 필요하면 별도로 알려줘
5. 외부 JS 라이브러리가 필요하면 npm 설치 방법과 함께 알려줘
6. CMS에 붙여넣을 수 있도록 <main> 태그 내부 HTML만 결과물로 줘
   (header, footer, <head>는 별도 파일이라 수정 불필요)
7. 페이지 전용 JS가 필요하면 script.js가 아닌 해당 페이지명의 JS 파일(예: main.js, sub.js)에 작성해줘
```

---

### 📄 페이지 디자인 요청 프롬프트

```
[기본 컨텍스트 프롬프트 붙여넣기]

다음 조건으로 {페이지명} 페이지의 <main> 내부 HTML을 작성해줘.

- 페이지 목적: {ex. 회사 소개, 서비스 안내, 포트폴리오 목록 등}
- 주요 섹션: {ex. 히어로, 회사 연혁, 팀 소개, CTA}
- 분위기/톤: {ex. 신뢰감 있는, 젊고 활기찬, 고급스러운, 친근한}
- 색상 방향: {ex. 기존 변수 그대로, 또는 메인 컬러를 #00C4A7으로 변경}
- 특이사항: {ex. 애니메이션 있었으면 좋겠음, 카드 레이아웃 3열, 모바일 우선}
```

---

### 🎨 컴포넌트 단위 요청 프롬프트

```
[기본 컨텍스트 프롬프트 붙여넣기]

다음 컴포넌트 HTML 코드를 작성해줘.

- 컴포넌트: {ex. 히어로 배너, 카드 리스트, 탭 메뉴, 모달, 폼}
- 내용: {ex. 배경 이미지 위에 텍스트, 버튼 2개}
- 스타일 방향: {ex. 미니멀, 풍성한, 텍스트 중심}
- 반응형: 필요함 / 불필요 (기본: 필요함)
```

---

### 🔧 CSS 수정 요청 프롬프트

```
[기본 컨텍스트 프롬프트 붙여넣기]

아래 CSS를 style.css에 추가/수정해줘.

현재 style.css 관련 내용:
{수정이 필요한 클래스 또는 변수 코드 붙여넣기}

요청 사항:
{ex. 버튼 hover 색상 변경, 섹션 간격 줄이기, 카드 그림자 강조}
```

---

### 🖥 header/footer 수정 요청 프롬프트

```
[기본 컨텍스트 프롬프트 붙여넣기]

아래는 현재 {header.html / footer.html} 파일 내용이야.
다음과 같이 수정해줘.

현재 파일 내용:
{파일 내용 붙여넣기}

수정 요청:
{ex. 네비게이션 항목 추가, 드롭다운 메뉴 추가, 로고 이미지 태그로 변경}
```

---

## 📦 사용 패키지

| 패키지 | 버전 | 용도 |
|---|---|---|
| bootstrap | ^5.3.3 | CSS/JS 프레임워크 |
| bootstrap-icons | ^1.11.3 | 아이콘 |
| browser-sync | ^3.0.3 | 개발 서버 + 라이브 리로드 |

---

## ⚡ 자주 쓰는 명령어

```bash
# 최초 설치 (새 프로젝트 시작 시)
npm install && npm run setup

# 개발 서버 시작
npm run dev

# Bootstrap 파일만 다시 복사 (버전 업그레이드 후)
npm run setup

# Bootstrap 버전 업그레이드
npm install bootstrap@latest bootstrap-icons@latest
npm run setup
```