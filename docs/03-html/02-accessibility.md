---
version: "1.0"
created: "2026-05-26"
updated: "2026-05-26"
author: "arahansa"
---

# 웹 접근성 ⭐⭐⭐⭐⭐

이건 이제 "좋으면 하는 것"이 아니라 거의 기본 교양에 가까워졌습니다.

## 중요한 것들

- label 연결
- keyboard navigation
- focus 관리
- aria 최소 사용 원칙
- semantic 우선
- contrast
- screen reader flow

## 특히 중요한 철학: "ARIA보다 HTML이 우선"

초보들이 많이 쓰는 패턴:

```html
<div role="button">
```

가능하면:

```html
<button>
```

이 더 좋습니다. 브라우저 기본 접근성이 이미 들어있기 때문입니다.

시니어일수록 **"브라우저 기본 기능을 최대한 활용"** 하는 방향으로 갑니다.
