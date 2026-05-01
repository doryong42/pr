# AI 브랜딩 랜딩페이지

AI 생산성 코치를 위한 모바일 퍼스트 개인 브랜딩 랜딩페이지입니다.

## 미리보기

| 섹션 | 설명 |
|------|------|
| Hero | 프로필 아바타, 이름, 직함, 태그라인 |
| 콘텐츠 카드 | 핵심 주제 3개 (스크롤 Fade-in) |
| CTA 버튼 | 커피챗 구글 폼 연결 |

## 파일 구조

```
pr/
└── index.html   # HTML + CSS + JS 단일 파일
```

## 실행 방법

별도 서버나 빌드 과정이 필요 없습니다. `index.html` 파일을 브라우저에서 바로 열면 됩니다.

```bash
# Windows
start index.html

# macOS
open index.html
```

## 커스터마이징

### 이름 · 직함 변경

`index.html` 내 Hero 섹션에서 아래 두 곳을 수정합니다.

```html
<!-- 아바타 이니셜 -->
<div class="avatar">홍길</div>

<!-- 이름 & 직함 -->
<h1 class="hero-name">홍길동</h1>
<span class="hero-title">AI 생산성 코치</span>
```

### 커피챗 URL 변경

CTA 버튼의 `href` 값을 구글 폼 링크로 교체합니다.

```html
<a class="cta-btn" href="https://forms.gle/UdxtqeheYsGfyCTKA" ...>
```

### 포인트 컬러 변경

CSS 변수 한 곳만 수정하면 전체 색상이 바뀝니다.

```css
:root {
  --purple: #7C3AED;       /* 메인 포인트 컬러 */
  --purple-light: #EDE9FE; /* 배경 · 뱃지 색상 */
}
```

## 디자인 스펙

| 항목 | 값 |
|------|----|
| 최대 너비 | 430px (모바일 퍼스트) |
| 폰트 | Noto Sans KR (Google Fonts) |
| 메인 컬러 | `#7C3AED` |
| 배경 컬러 | `#EDE9FE` |
| 애니메이션 | 스크롤 Fade-in (IntersectionObserver) |
| 외부 의존성 | Google Fonts 외 없음 (CDN) |
