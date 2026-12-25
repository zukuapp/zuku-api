<!-- BEGIN ZUKU OFFICIAL BRAND -->
<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <a href="https://zuku.kr/">
    <picture>
      <source media="(prefers-color-scheme: dark)"
        srcset="docs/branding/zuku-logo-dark.png">
      <img src="docs/branding/zuku-logo-light.png"
        alt="ZUKU" width="320">
    </picture>
  </a>
</p>
<p align="center">ZUKU - 내가 불러 일으키는 새로운 창작.</p>
<!-- markdownlint-enable MD033 MD041 -->
<!-- END ZUKU OFFICIAL BRAND -->

<!-- markdownlint-disable MD013 MD033 -->
<p align="center">
  <a href="https://zuku.kr/w/updates"><img alt="ZUKU 엔진 Shizuku III" src="https://img.shields.io/badge/ZUKU-Shizuku%20III-00BCF2"></a>
  <img alt="CoreEngine XP" src="https://img.shields.io/badge/CoreEngine-XP-EC008C">
  <a href="CHANGELOG.md"><img alt="버전 v27.26102701" src="https://img.shields.io/badge/version-v27.26102701-FFD600"></a>
</p>
<p align="center">
  <a href="https://zuku.kr/">ZUKU</a> ·
  <a href="https://docs.zuzunza.com/">개발 문서</a> ·
  <a href="https://zuku.kr/w/updates">업데이트</a> ·
  <a href="https://github.com/zukuapp/.github/blob/main/docs/repository-map.md">저장소 지도</a>
</p>
<!-- markdownlint-enable MD013 MD033 -->

# zuku-api: 공개 API 계약

## 개요

이 저장소는 ZUKU 플랫폼의 OpenAPI 3.1 계약과 TypeScript SDK(`@zuku/sdk`)를 보관합니다. 경로, 요청, 응답 모델의 기준은 [`spec/zuku-api-v1.yaml`](spec/zuku-api-v1.yaml)입니다.

| 경로 | 용도 |
| --- | --- |
| [`spec/zuku-api-v1.yaml`](spec/zuku-api-v1.yaml) | 공개 REST 계약. 경로, 보안 스키마, 데이터 모델을 정의합니다. |
| [`spec/operation-matrix.json`](spec/operation-matrix.json) | 작업별 구현 상태(`implemented`, `alias`, `unsupported`)와 재시도 정책을 기록합니다. |
| [`packages/sdk`](packages/sdk) | 명세에서 생성한 타입과 검증기를 사용하는 API 클라이언트(`ZukuClient`)와 게임 브리지(`ZukuGameBridge`)입니다. |

### 서버

| URL | 상태 |
| --- | --- |
| `https://www.zuzunza.com/api/v1` | 운영 API 기준 주소입니다. SDK 기본값입니다. |
| `https://zuku.kr/api/v1` | 서비스 도메인 `zuku.kr`의 API 주소입니다. 사용하려면 `baseUrl`로 지정합니다. |
| `https://api.zuzunza.com/v1` | 레거시 호스트 이름입니다. 요청 주소로 사용하지 않습니다. |

### 인증

명세는 다음 보안 스키마를 선언합니다.

| 스키마 | 위치 | 설명 |
| --- | --- | --- |
| `BearerAuth` | `Authorization: Bearer` 헤더 | 계정 액세스 토큰 또는 범위가 지정된 Game CLI 토큰(지원하는 작업에 한함) |
| `ApiKeyAuth` | `X-API-Key` 헤더 | Developer Console에서 발급한 API 키 |
| `BrowserSession` | `zuku_session` 쿠키 | 명시적 same-origin 브라우저 세션 전용. 네이티브 Game CLI OAuth는 쿠키를 거부합니다. |

### 주요 경로

| 영역 | 경로 예시 |
| --- | --- |
| 인증 | `/auth/register`, `/auth/login`, `/auth/me` |
| 피드 | `/feeds`, `/feeds/hype`, `/feeds/swipe`, `/feeds/jump` |
| 콘텐츠 | `/contents`, `/contents/{id}` |
| 게임 | `/jump/games`, `/jump/games/{id}` |
| 창작자 | `/creators/{handle}` |
| 클라우드 | `/cloud/projects`, `/cloud/functions`, `/cloud/vm` |

목록 요청의 페이지 매개변수는 작업마다 다릅니다(`page`, `cursor`, `limit`/`offset`). `PaginationMeta`는 `total`, `limit`, `offset`, `has_more`를 정의합니다. 응답 형식은 작업마다 다르므로 각 작업의 `responses`를 기준으로 합니다.

## 요구 사항

| 항목 | 버전 |
| --- | --- |
| Node.js | 18 이상 (`packages/sdk/package.json`의 `engines`) |

## 설치

SDK 의존성을 설치하고 타입 검사를 실행합니다.

```sh
git clone https://github.com/zukuapp/zuku-api.git
cd zuku-api/packages/sdk
npm install
npm run typecheck
```

## 사용법

SDK는 명세의 `operationId`마다 `client.operations`에 메서드를 제공합니다. 요청과 응답은 명세 스키마로 검증합니다.

```ts
import { ZukuClient } from '@zuku/sdk';

const client = new ZukuClient({ token: process.env.ZUKU_TOKEN });
const me = await client.operations.getCurrentUser();
```

샌드박스 게임은 `@zuku/sdk/game-bridge`의 `ZukuGameBridge`를 사용합니다. 게임 브리지는 ZUKU 호스트와 메시지로 통신하므로 계정 토큰이 필요 없습니다.

### SDK 스크립트

`packages/sdk`에서 실행합니다.

| 명령 | 동작 |
| --- | --- |
| `npm run generate` | 명세에서 `src/generated.ts`를 생성합니다. |
| `npm run generate:check` | `src/generated.ts`가 명세와 일치하는지 검사합니다. |
| `npm run typecheck` | 생성 파일을 검사하고 `tsc --noEmit`을 실행합니다. |
| `npm run build` | 생성 후 `dist/`로 컴파일합니다. |
| `npm test` | 빌드 후 `tests/*.test.mjs`를 실행합니다. |
| `npm run test:packed` | `npm pack` 결과물을 별도 소비자 프로젝트에 설치해 검사합니다. |

명세를 변경하면 `npm run generate`로 `src/generated.ts`를 다시 생성합니다. 명세 변경과 SDK 변경은 같은 변경에서 검토합니다.

## 설정

`ZukuClient` 생성자 옵션입니다.

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `baseUrl` | `https://www.zuzunza.com/api/v1` | API 기준 주소. `http:`는 `localhost`, `127.0.0.1`, `[::1]`에서만 허용합니다. |
| `token` | 없음 | `Authorization: Bearer` 헤더로 보내는 토큰 |
| `getToken` | 없음 | 요청마다 토큰을 반환하는 함수. 지정하면 `token`보다 우선합니다. |
| `apiKey` | 없음 | `X-API-Key` 헤더 값 |
| `fetch` | `globalThis.fetch` | 사용할 `fetch` 구현 |
| `headers` | 없음 | 모든 요청에 추가하는 헤더 |
| `timeoutMs` | `30000` | 요청 제한 시간(1–600000 ms) |
| `maxResponseBytes` | `8388608` | 최대 응답 크기(바이트) |
| `credentials` | `'omit'` | 브라우저 쿠키 정책(`'omit'` 또는 `'same-origin'`) |
| `readRetries` | `1` | `safe-read` 작업의 재시도 횟수(0–3) |
| `retryDelayMs` | `100` | 재시도 기본 지연(0–5000 ms) |

## 문제 해결

SDK는 모든 실패를 `ZukuApiError`로 던집니다. `kind` 필드로 원인을 구분합니다.

| `kind` | 의미 |
| --- | --- |
| `http` | 서버가 오류 상태 코드를 반환했습니다. |
| `network` | 요청을 완료하지 못했습니다. |
| `timeout` | `timeoutMs`를 초과했습니다. |
| `cancelled` | `signal`로 요청을 취소했습니다. |
| `contract` | 응답이 명세와 일치하지 않습니다. |
| `input` | 요청 또는 설정이 명세와 일치하지 않습니다. |
| `unsupported` | 계약이 지원하지 않는 작업입니다(`operation-matrix.json`의 `unsupported`). |

`outcome`이 `'unknown'`이면 SDK는 변경 요청의 서버 처리 여부를 판단하지 못한 상태입니다.

## 변경 이력

[CHANGELOG.md](CHANGELOG.md)에 기록합니다.

## 관련 공개 계약

- [Jump 패키지 스키마](https://github.com/zukuapp/zuku-engine-next2d/blob/main/schemas/jump-manifest.schema.json)
- [ZWF2 파일 형식](https://github.com/zukuapp/zwf/blob/main/SPEC.md)
- [ZUKU 개발자 허브](https://github.com/zukuapp/.github/blob/main/docs/README.md)
