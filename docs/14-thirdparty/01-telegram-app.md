---
version: "1.1"
created: "2026-05-26"
updated: "2026-05-26"
author: "arahansa"
---

# 텔레그램 미니앱(Telegram Mini App) 개발 가이드

다른 Next.js + React 프로젝트에서 텔레그램 미니앱을 개발할 때 참고하는 실전 가이드입니다.
이 문서 하나로 **봇 셋업 → SDK 처리 → CSR 렌더링 → 사용자 인증 → 백엔드 보안 검증**까지 진행할 수 있습니다.

> 기존 구현 참고: `coinheim-front/packages/next-telebot` (특히 `src/components/IndexCompo.tsx`)

---

## 1. 개요

**텔레그램 미니앱(Mini App, 구 TWA — Telegram Web App)** 은 텔레그램 클라이언트(모바일/데스크톱) 안의
내장 웹뷰에서 실행되는 웹 애플리케이션입니다. 일반 웹앱과 가장 큰 차이는 다음과 같습니다.

| 구분 | 일반 웹앱 | 텔레그램 미니앱 |
| --- | --- | --- |
| 실행 환경 | 일반 브라우저 | 텔레그램 클라이언트 내장 웹뷰 |
| 사용자 신원 | 별도 로그인 필요 | 텔레그램이 `initData`로 사용자 정보를 주입 |
| 진입 경로 | URL 직접 접속 | 봇 메뉴 버튼 / 인라인 버튼 / `t.me/<bot>/<app>` |
| HTTPS | 권장 | **필수** (텔레그램이 HTTPS만 허용) |

미니앱이 로드되면 텔레그램은 웹뷰의 전역 객체 `window.Telegram.WebApp`을 통해
사용자 정보·테마·뷰포트 등을 전달합니다. 우리는 보통 이를 래핑한 SDK(`@twa-dev/sdk`)로 접근합니다.

---

## 2. 환경 셋업

### 2.1 BotFather로 봇 & 미니앱 생성

1. 텔레그램에서 [@BotFather](https://t.me/BotFather)와 대화 시작
2. `/newbot` → 봇 이름·username 입력 → **봇 토큰** 발급 (백엔드 검증에 사용하므로 안전히 보관)
3. `/newapp` → 봇 선택 → 미니앱 정보 입력
   - **Web App URL**: 미니앱이 호스팅될 HTTPS URL (개발 시엔 터널 URL, 운영 시엔 실제 도메인)
4. 진입점 설정(택1 또는 병행)
   - **메뉴 버튼**: `/setmenubutton` → 채팅 하단 버튼으로 미니앱 열기
   - **직접 링크**: `https://t.me/<botname>/<appname>`

> 봇 토큰은 절대 프론트엔드에 노출하지 마세요. **백엔드 환경 변수**로만 보관합니다.

### 2.2 로컬 개발: HTTPS 터널

텔레그램은 `http://localhost`를 미니앱 URL로 허용하지 않습니다. 로컬 개발 시 HTTPS 터널이 필요합니다.

```bash
# 예: ngrok (또는 cloudflared, localtunnel 등)
pnpm dev            # Next.js 로컬 서버 (예: http://localhost:3000)
ngrok http 3000     # https://xxxx.ngrok-free.app 발급
```

발급된 HTTPS URL을 BotFather의 Web App URL에 (임시로) 등록하면, 텔레그램 클라이언트에서
로컬 개발 서버를 그대로 테스트할 수 있습니다.

### 2.3 텔레그램 안에서 테스트하는 법

- **데스크톱 클라이언트** 사용 시 웹뷰에 개발자 도구를 띄울 수 있어 디버깅이 편합니다.
  - 텔레그램 데스크톱 설정에서 실험적 기능(WebView Inspecting)을 켜면 `우클릭 → Inspect` 사용 가능
- `initData`가 비어 있으면(브라우저에서 직접 열면) 사용자 정보가 들어오지 않습니다.
  반드시 **텔레그램 클라이언트 안에서 봇을 통해** 미니앱을 열어 테스트하세요.

### 2.4 환경 변수

운영/개발 환경을 구분하기 위한 변수를 둡니다. (Next.js에서 클라이언트 노출이 필요하면 `NEXT_PUBLIC_` 접두사)

```bash
# .env
NEXT_PUBLIC_ENV_NAME=development      # development | production
NEXT_PUBLIC_API_BASE_URL=https://api.example.com
# 백엔드 전용 (프론트에 노출 금지)
TELEGRAM_BOT_TOKEN=123456:ABC-...     # initData 검증용
```

---

## 3. 핵심 개념: WebApp & initData

### 3.1 SDK 설치 및 초기화

```bash
pnpm add @twa-dev/sdk
# 타입이 필요하면
pnpm add -D @twa-dev/types
```

미니앱 진입 시 `WebApp.ready()`를 호출해 텔레그램에 "준비됨"을 알립니다.
(호출 전까지 텔레그램은 로딩 스플래시를 유지합니다.)

```ts
import WebApp from '@twa-dev/sdk';

WebApp.ready();           // 텔레그램에 준비 완료 통지
WebApp.expand();          // (선택) 뷰포트를 최대 높이로 확장
```

> `@twa-dev/sdk`는 import 시점에 `window.Telegram.WebApp`에 접근하므로
> **서버(SSR) 환경에서 평가되면 에러**가 납니다. → 4장 CSR 처리 참고.

### 3.2 `initDataUnsafe` vs `initData` — 가장 중요한 보안 개념

텔레그램은 두 가지 형태로 같은 데이터를 줍니다.

| 항목 | `WebApp.initDataUnsafe` | `WebApp.initData` |
| --- | --- | --- |
| 형태 | **파싱된 객체** (`{ user, start_param, ... }`) | **raw query string** (서명 포함) |
| 검증 | 안 됨 (이름 그대로 *unsafe*) | 서버에서 HMAC 검증 가능 |
| 용도 | **프론트 화면 표시용** (이름, 아바타 등) | **서버 인증/신원 검증용** |
| 신뢰 | ❌ 신뢰 금지 (조작 가능) | ✅ 검증 후 신뢰 |

**핵심 원칙**
- 프론트엔드는 `initDataUnsafe`로 사용자 이름 등을 **표시**만 합니다.
- 사용자 신원을 근거로 한 **권한 부여/로그인은 반드시 서버가 `initData`(raw)를 검증**한 뒤 수행합니다.
- `initDataUnsafe.user.id`를 그대로 믿고 인증 토큰을 발급하면 위조에 취약합니다.

### 3.3 주요 필드

```ts
WebApp.initDataUnsafe.user;          // { id, first_name, last_name?, username?, language_code?, ... }
WebApp.initDataUnsafe.start_param;   // 딥링크 파라미터 (초대코드 등)에 자주 사용
WebApp.initData;                     // raw string (서버 검증용으로 그대로 전달)
```

- `start_param`: `https://t.me/<bot>/<app>?startapp=<value>` 형태로 들어온 값. **초대코드** 전달에 흔히 사용.

### 3.4 WebAppUser 타입 상세

`initDataUnsafe.user`(및 서버 검증 후 `initData`의 `user`)는 다음 필드를 가집니다.
대부분 **Optional**이므로, 코드에서 `username`·`last_name` 등에 접근할 때는 항상 존재 여부를 확인하세요.
(출처: [Telegram Bots — WebApp 공식 문서 / WebAppUser](https://core.telegram.org/bots/webapps#webappuser))

| 필드 | 타입 | Optional | 설명 |
| --- | --- | --- | --- |
| `id` | Integer | ❌ | 사용자/봇의 고유 식별자. **32비트를 초과**할 수 있으나 64비트 정수 또는 배정밀도(double) 부동소수점으로 안전하게 표현 가능 |
| `is_bot` | Boolean | ✅ | 이 사용자가 봇이면 `true`. (receiver 필드에서만 반환) |
| `first_name` | String | ❌ | 사용자/봇의 이름(given name) |
| `last_name` | String | ✅ | 사용자/봇의 성(last name) |
| `username` | String | ✅ | `@handle` 식별자 |
| `language_code` | String | ✅ | 사용자 언어의 IETF 언어 태그(예: `ko`, `en`). (user 필드에서만 반환) |
| `is_premium` | Boolean | ✅ | 텔레그램 프리미엄 구독 여부 |
| `added_to_attachment_menu` | Boolean | ✅ | 사용자가 이 봇을 첨부 메뉴(attachment menu)에 추가했는지 여부 |
| `allows_write_to_pm` | Boolean | ✅ | 사용자가 봇의 다이렉트 메시지 전송을 허용했는지 여부 |
| `photo_url` | String | ✅ | 사용자 프로필 사진 URL (`.jpeg` 또는 `.svg`) |

> `@twa-dev/types`의 `WebAppUser` 타입이 위 필드들을 반영합니다.
> 필수 필드는 `id`, `first_name` 둘뿐이며 나머지는 환경/권한에 따라 누락될 수 있습니다.

TypeScript에서 직접 타입을 명시한다면 다음과 같습니다.

```ts
interface WebAppUser {
  id: number;                        // 필수 — 64비트 정수 안전
  first_name: string;                // 필수
  is_bot?: boolean;
  last_name?: string;
  username?: string;
  language_code?: string;            // 예: 'ko', 'en'
  is_premium?: boolean;
  added_to_attachment_menu?: boolean;
  allows_write_to_pm?: boolean;
  photo_url?: string;
}
```

---

## 4. CSR(클라이언트 사이드 렌더링) 처리

### 4.1 왜 SSR이 안 되는가

`window.Telegram.WebApp`은 **브라우저 웹뷰에만 존재**합니다. Next.js의 서버 렌더링 단계(Node.js)에는
`window`가 없으므로, `@twa-dev/sdk`를 서버에서 평가하면 `ReferenceError: window is not defined` 류의
에러가 발생합니다. 따라서 텔레그램 관련 코드는 **클라이언트에서만** 실행되어야 합니다.

### 4.2 패턴 A — `useEffect` 내부에서 초기화 (권장, 기존 프로젝트 방식)

`initData`는 마운트 이후에만 접근하면 됩니다. `useEffect`는 브라우저에서만 실행되므로 안전합니다.

```tsx
'use client'; // App Router일 경우 클라이언트 컴포넌트 선언

import { useEffect, useState } from 'react';
import WebApp from '@twa-dev/sdk';
import type { WebAppUser } from '@twa-dev/types';

export function useTelegramUser() {
  const [user, setUser] = useState<WebAppUser | null>(null);

  useEffect(() => {
    WebApp.ready();
    const tgUser = WebApp.initDataUnsafe?.user;
    if (tgUser) setUser(tgUser);
  }, []);

  return user;
}
```

### 4.3 패턴 B — `dynamic import` 로 SSR 비활성화

컴포넌트 모듈 최상단에서 SDK를 import해야 하는 경우, 해당 컴포넌트 자체를 SSR에서 제외합니다.

```tsx
// pages/index.tsx (Pages Router) 또는 상위 페이지
import dynamic from 'next/dynamic';

const TelegramApp = dynamic(() => import('~/components/TelegramApp'), {
  ssr: false,
  loading: () => <p>Loading…</p>,
});

export default function Page() {
  return <TelegramApp />;
}
```

> 둘을 병행해도 좋습니다. 보통은 **A(useEffect 초기화)** 만으로 충분합니다.

---

## 5. 사용자 초기화 + 백엔드 로그인 플로우

기존 `IndexCompo.tsx`의 흐름을 인프라 의존성(redux/react-query/사내 fetcher) 없이 일반화한 패턴입니다.

### 5.1 전체 플로우

```
[마운트]
  → WebApp.ready()
  → initDataUnsafe.user 존재?
      ├─ 있음 → 백엔드 로그인 (initData raw + start_param 전달)
      │           → 서버가 initData 검증 → accessToken 발급
      │           → accessToken을 이후 API 요청 헤더에 설정
      │           → 사용자 정보를 Context/전역 상태에 주입
      └─ 없음 (개발 환경) → 더미 사용자로 fallback (production에서는 금지)
```

### 5.2 사용자 Context

```ts
// context/TelegramUserContext.ts
import { createContext, useContext } from 'react';
import type { WebAppUser } from '@twa-dev/types';

export const TelegramUserContext = createContext<WebAppUser | null>(null);
export const useTelegramUserContext = () => useContext(TelegramUserContext);
```

### 5.3 초기화 컴포넌트 (일반화)

```tsx
'use client';

import { useCallback, useEffect, useState } from 'react';
import WebApp from '@twa-dev/sdk';
import type { WebAppUser } from '@twa-dev/types';
import { TelegramUserContext } from '~/context/TelegramUserContext';

const API_BASE = process.env.NEXT_PUBLIC_API_BASE_URL!;
const IS_PRODUCTION = process.env.NEXT_PUBLIC_ENV_NAME === 'production';

// 개발 환경 전용 더미 사용자 (운영에서는 절대 사용되지 않도록 가드)
const DEV_FALLBACK_USER: WebAppUser = {
  id: 318600205,
  first_name: 'Lucas',
  last_name: 'Choi',
  username: 'arahansa',
  language_code: 'ko',
};

export function TelegramAppProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<WebAppUser | null>(null);
  const [loggedIn, setLoggedIn] = useState(false);

  // 백엔드 로그인: raw initData를 그대로 보내 서버가 검증하게 한다.
  const login = useCallback(
    async (rawInitData: string, startParam?: string) => {
      const res = await fetch(`${API_BASE}/users/login`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ initData: rawInitData, inviteCode: startParam }),
      });
      if (!res.ok) throw new Error(`login failed: ${res.status}`);

      const { accessToken, user: serverUser } = await res.json();
      // 이후 API 요청에 사용할 토큰 저장 (메모리/상태/스토어 등 프로젝트 방식에 맞게)
      sessionStorage.setItem('accessToken', accessToken);
      setUser(serverUser);
      setLoggedIn(true);
    },
    [],
  );

  useEffect(() => {
    WebApp.ready();

    const tgUser = WebApp.initDataUnsafe?.user;
    const startParam = WebApp.initDataUnsafe?.start_param;

    if (tgUser) {
      // 화면 표시는 unsafe로, 인증은 raw initData로
      setUser(tgUser);
      login(WebApp.initData, startParam).catch(console.error);
    } else if (!IS_PRODUCTION) {
      // 텔레그램 밖(브라우저)에서 열었을 때의 개발 편의 fallback
      setUser(DEV_FALLBACK_USER);
      setLoggedIn(true);
    }
  }, [login]);

  if (!loggedIn) return <div>로그인 중…</div>;

  return (
    <TelegramUserContext.Provider value={user}>
      {children}
    </TelegramUserContext.Provider>
  );
}
```

> 위 예시는 `fetch` + `sessionStorage`로 단순화했습니다. 실제 프로젝트에서는
> redux/zustand/react-query 등 기존 상태관리·네트워크 계층에 맞춰 교체하세요.
> 핵심은 **(1) raw initData를 서버로 보내고, (2) 받은 토큰을 이후 요청 헤더에 싣는다**는 것입니다.

---

## 6. 백엔드 보안 검증 (필수)

프론트는 `initDataUnsafe`를 신뢰하지 않습니다. 서버는 클라이언트가 보낸 **raw `initData`** 를
봇 토큰으로 검증해 위조 여부를 확인한 뒤에만 토큰을 발급해야 합니다.

### 6.1 검증 알고리즘 (텔레그램 공식)

1. `initData`(query string)를 파싱해 `hash` 필드를 분리한다.
2. 나머지 key=value 쌍을 **key 오름차순**으로 정렬하고 `\n`으로 이어 `data_check_string`을 만든다.
3. `secret_key = HMAC-SHA256(key="WebAppData", message=<BOT_TOKEN>)`
4. `computed_hash = HMAC-SHA256(key=secret_key, message=data_check_string)` 를 16진수로.
5. `computed_hash === hash` 이면 유효. (추가로 `auth_date`로 만료도 검사 권장)

### 6.2 Node.js 검증 예시

```ts
import crypto from 'node:crypto';

export function verifyTelegramInitData(
  initData: string,
  botToken: string,
  maxAgeSeconds = 86400, // 24h
): { ok: boolean; user?: unknown } {
  const params = new URLSearchParams(initData);
  const hash = params.get('hash');
  if (!hash) return { ok: false };
  params.delete('hash');

  // 1) data_check_string (key 정렬 후 join)
  const dataCheckString = [...params.entries()]
    .map(([k, v]) => `${k}=${v}`)
    .sort()
    .join('\n');

  // 2) secret_key = HMAC_SHA256("WebAppData" 키로 봇 토큰 서명)
  const secretKey = crypto
    .createHmac('sha256', 'WebAppData')
    .update(botToken)
    .digest();

  // 3) 계산된 해시
  const computedHash = crypto
    .createHmac('sha256', secretKey)
    .update(dataCheckString)
    .digest('hex');

  // 타이밍 공격 방지를 위해 timingSafeEqual 사용
  const valid =
    computedHash.length === hash.length &&
    crypto.timingSafeEqual(Buffer.from(computedHash), Buffer.from(hash));
  if (!valid) return { ok: false };

  // 4) auth_date 만료 검사 (선택이지만 권장)
  const authDate = Number(params.get('auth_date'));
  if (authDate && Date.now() / 1000 - authDate > maxAgeSeconds) {
    return { ok: false };
  }

  const userRaw = params.get('user');
  return { ok: true, user: userRaw ? JSON.parse(userRaw) : undefined };
}
```

검증을 통과한 `user.id`를 신원으로 삼아 accessToken을 발급합니다.
**검증 없이 `telegramUserId`만 받아 토큰을 내주는 구현은 위조에 취약하니 피하세요.**

> 봇 토큰은 백엔드 환경 변수(`TELEGRAM_BOT_TOKEN`)로만 보관합니다.

---

## 7. Provider 구성 (선택 — TON 지갑 연동 시)

TON 블록체인 지갑을 연동한다면 `@tonconnect/ui-react`의 Provider로 앱을 래핑합니다.
기존 `_app.tsx` 구조를 일반화하면 다음과 같습니다.

```tsx
// pages/_app.tsx (Pages Router 예시)
import type { AppProps } from 'next/app';
import { TonConnectUIProvider } from '@tonconnect/ui-react';
import { TelegramAppProvider } from '~/components/TelegramAppProvider';

const manifestUrl = 'https://<your-domain>/tonconnect-manifest.json';

export default function App({ Component, pageProps }: AppProps) {
  return (
    <TonConnectUIProvider manifestUrl={manifestUrl}>
      <TelegramAppProvider>
        <Component {...pageProps} />
      </TelegramAppProvider>
    </TonConnectUIProvider>
  );
}
```

지갑 연동이 필요 없다면 이 장은 건너뛰고 `TelegramAppProvider`만 사용하면 됩니다.

---

## 8. 개발 착수 체크리스트

- [ ] BotFather로 봇 생성, **봇 토큰**을 백엔드 환경 변수에 보관
- [ ] BotFather에 미니앱(Web App URL) 등록 (개발용 터널 URL / 운영 도메인)
- [ ] 로컬 개발용 HTTPS 터널(ngrok 등) 준비
- [ ] `@twa-dev/sdk` (+ `@twa-dev/types`) 설치
- [ ] 텔레그램 코드는 **CSR**에서만 실행 (`useEffect` 초기화 또는 `dynamic ssr:false`)
- [ ] 진입 시 `WebApp.ready()` 호출
- [ ] 화면 표시는 `initDataUnsafe`, 인증은 **raw `initData`** 사용
- [ ] 백엔드에서 `initData` **HMAC 검증** 후 토큰 발급
- [ ] 발급 토큰을 이후 API 요청 헤더(`Authorization: Bearer ...`)에 설정
- [ ] 개발 더미 사용자 fallback에 **production 가드** 적용
- [ ] `start_param`(초대코드 등) 처리 필요 여부 확인
- [ ] (지갑 연동 시) TonConnect Provider 및 manifest 설정

---

## 9. 흔한 함정 / Troubleshooting

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `initDataUnsafe.user`가 `undefined` | 브라우저에서 직접 열었거나 봇 진입이 아님 | 텔레그램 클라이언트 안에서 봇 메뉴/링크로 진입 |
| `ReferenceError: window is not defined` | SDK가 SSR에서 평가됨 | `useEffect` 안에서 접근 또는 `dynamic({ ssr:false })` |
| 텔레그램이 미니앱 URL을 거부 | HTTP(비암호화) 또는 잘못된 URL | HTTPS 필수, BotFather URL 재등록 |
| 로딩 스플래시가 안 사라짐 | `WebApp.ready()` 미호출 | 진입 시 `WebApp.ready()` 호출 |
| 백엔드 검증 실패(hash 불일치) | data_check_string 정렬/조립 오류, 잘못된 봇 토큰, hash 미제거 | 6장 알고리즘대로 `hash` 분리 → key 정렬 → join 확인 |
| 코드 수정이 반영 안 됨 | 텔레그램 웹뷰 캐싱 | 미니앱 재진입, 데스크톱 캐시 클리어, URL에 버전 쿼리 추가 |
| 사용자 신원 위조 우려 | `initDataUnsafe`만으로 인증 | 반드시 서버에서 raw `initData` 검증 후 토큰 발급 |

---

## 참고 링크

- 텔레그램 공식 Mini Apps 문서: https://core.telegram.org/bots/webapps
- WebAppUser 필드 정의: https://core.telegram.org/bots/webapps#webappuser
- `@twa-dev/sdk`: https://github.com/twa-dev/SDK
- TonConnect: https://docs.ton.org/develop/dapps/ton-connect/overview
