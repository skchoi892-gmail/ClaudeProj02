# ClaudeProj02 — 피드메이커 3기 경제 블로그 홍보 페이지

## 프로젝트 개요
- 파일: `index.html` (단일 페이지)
- 스택: HTML + Tailwind CSS (CDN) + Vanilla JS
- 디자인: Apple 스타일 (미니멀, 다크 히어로, 글래스 네비)

## 알려진 이슈 및 해결법

### 그라디언트 텍스트 박스 렌더링 문제
- **증상**: `text-transparent bg-clip-text` Tailwind 클래스 조합이 일부 브라우저에서 텍스트 대신 파란 사각형 박스로 렌더링됨
- **원인**: Tailwind의 `bg-clip-text` 유틸리티가 브라우저에 따라 `-webkit-background-clip` 미적용
- **해결**: Tailwind 클래스 대신 인라인 스타일로 직접 지정

```html
<!-- 잘못된 방법 (박스로 보임) -->
<span class="text-transparent bg-clip-text"
      style="background: linear-gradient(...)">텍스트</span>

<!-- 올바른 방법 -->
<span style="background: linear-gradient(...);
             -webkit-background-clip: text;
             -webkit-text-fill-color: transparent;
             background-clip: text;">텍스트</span>
```

### blur 요소 렌더링 문제
- **증상**: `blur-3xl` + `rounded-full` + 반투명 배경색 조합이 블러 없이 사각형 박스로 표시됨
- **해결**: 해당 장식용 glow 요소 제거 (히어로 배경 그라디언트만으로 충분)
