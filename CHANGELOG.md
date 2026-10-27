# 변경 이력

## v27.26102701 - 2026-10-27

- 문서 정비: README와 `docs/branding/README.md`의 문체를 평서문 단정형(합니다)으로 통일했습니다.
- 문서 정비: README를 개요, 요구 사항, 설치, 사용법, 설정, 문제 해결, 변경 이력 순서로 재구성하고 현재 명세와 SDK 기준으로 갱신했습니다.
- 버전 표기 통일: README에 `v27.26102701` 버전 배지를 추가했습니다. `packages/sdk/package.json`의 `version`과 명세의 `info.version`은 변경하지 않았습니다.
- 기존 누적 변경 사항(첫 커밋 이후):
  - OpenAPI 3.1 계약 `spec/zuku-api-v1.yaml`과 TypeScript SDK 골격을 추가했습니다.
  - README를 OpenAPI 계약 기준으로 정리하고 CI에서 명세를 파싱·검증하도록 했습니다(#1).
  - 승인된 ZUKU 로고와 한국어·영어 브랜드 안내(`docs/branding/`)를 추가했습니다.
  - SDK를 명세 기반 클라이언트로 구현했습니다. 명세에서 타입과 검증기를 생성하고, 자격 증명을 사용하지 않는 게임 브리지를 추가했습니다(#2).
  - SDK가 네이티브 요청 변형과 정확한 응답 계약을 강제하도록 수정했습니다.
  - `spec/operation-matrix.json`에 작업별 구현 상태와 재시도 정책을 기록했습니다.
  - 명세 YAML을 기존 yamllint 규칙에 맞게 정리했습니다.
