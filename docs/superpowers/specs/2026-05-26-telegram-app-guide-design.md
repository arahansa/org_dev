---
version: "1.0"
created: "2026-05-26"
updated: "2026-05-26"
author: "arahansa"
---

# 텔레그램 미니앱 개발 가이드 문서 설계

## 목적

다른 Next.js + React 프로젝트에서 텔레그램 미니앱(Telegram Mini App / TWA)을 개발할 때,
이 문서 하나만 보고 다음을 모두 진행할 수 있게 하는 **실전 가이드**를 작성한다.

- 텔레그램 봇/미니앱 환경 셋업
- `@twa-dev/sdk`를 통한 WebApp/initData 처리
- 클라이언트 사이드 렌더링(CSR) 처리
- 텔레그램 사용자 정보 기반 백엔드 로그인 플로우
- 백엔드 측 initData 보안 검증

## 산출물

- 대상 파일: `docs/14-thirdparty/01-telegram-app.md`
- 부속: `docs/14-thirdparty/README.md` (디렉터리 인덱스)

## 참고 코드 (기존 프로젝트)

- `coinheim-front/packages/next-telebot/src/components/IndexCompo.tsx`
  - `WebApp.initDataUnsafe.user` / `start_param` 처리
  - `useEffect` 기반 CSR 초기화
  - 백엔드 로그인 → accessToken 발급 → 인증 헤더 설정
  - 개발 환경 더미 사용자 fallback (production 가드)
- `coinheim-front/packages/next-telebot/src/components/context/UserInfoContext.ts`
  - `WebAppUser` Context 패턴
- `coinheim-front/packages/next-telebot/src/pages/_app.tsx`
  - TonConnect 등 Provider 구성

## 가정 (요구사항 확정)

- **대상 스택**: Next.js + React (기존 next-telebot과 동일)
- **백엔드 연동**: 보안 포함 상세히 (initData 검증, initDataUnsafe vs initData 차이)
- **문서 형태**: 실전 가이드 (개념 + 복붙 가능한 코드 + 체크리스트 + 함정)
- **환경 셋업**: 포함 (BotFather, Mini App URL 등록, HTTPS 터널, 텔레그램 내 테스트)

## 문서 구조

1. **개요** — Telegram Mini App이란, 일반 웹앱과 다른 점
2. **환경 셋업** — BotFather 봇 생성, Mini App 등록, 로컬 HTTPS 터널, 텔레그램 클라이언트 테스트, 환경 변수
3. **핵심 개념: WebApp & initData** — `@twa-dev/sdk`, `WebApp.ready()`, `initDataUnsafe` vs `initData`(보안 경고), 주요 필드(`user`, `start_param`)
4. **CSR 처리** — SSR 불가 이유, `useEffect` 초기화 / `dynamic import ssr:false` 패턴
5. **사용자 초기화 + 백엔드 로그인 플로우** — 일반화된 컴포넌트 패턴, 개발 더미 fallback
6. **백엔드 보안 검증** — initData HMAC-SHA256 검증, initDataUnsafe 신뢰 금지, 검증 예시 코드
7. **Provider 구성** — TonConnect 등 (선택 섹션)
8. **체크리스트** — 개발 착수 시 확인 항목
9. **흔한 함정 / Troubleshooting** — initData 비어있음, HTTPS 미적용, SSR 에러, 캐싱

## 코드 예시 방침

기존 `IndexCompo.tsx`의 특정 인프라 의존성(redux, react-query, 사내 fetcher 등)은 제거하고,
어느 Next.js 프로젝트에도 복붙 가능하도록 **일반화한 스니펫**으로 재작성한다.

## 메타데이터

글로벌 규칙에 따라 모든 `.md` 산출물 상단에 `version/created/updated/author` frontmatter를 추가한다.
