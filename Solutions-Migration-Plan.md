# Solutions Migration Plan

최종 업데이트: 2026-04-27

## Source of truth

- `querypie/corp-web-v2` latest inspected `origin/main`: `9c65eafc5a4cdbfdb865e3cf4c1b7cfee46c692f`
- 참고 확인 대상:
  - `src/app/[locale]/solutions/[[...slug]]/page.tsx`
  - `src/features/solutions/routes.ts`
  - `src/features/solutions/loader.ts`
  - `src/constants/navigation.ts`
  - `src/content/solutions/**`
  - `public/solutions/**`

## 한 줄 결론

Solutions는 더 이상 `corp-web-v2`의 미구현 영역이 아닙니다.
latest `main` 기준으로 canonical Solutions route, content, navigation 연결은 이미 main에 반영되어 있습니다.
남은 일은 구현이 아니라 검증과 continuity 정리입니다.

## 현재 현황

| 항목 | latest main 상태 | 근거 |
| --- | --- | --- |
| Canonical public route | 구현됨 | `src/app/[locale]/solutions/[[...slug]]/page.tsx` 존재 |
| Canonical route registry | 구현됨 | `src/features/solutions/routes.ts`에 11개 entry 등록 |
| Solutions navigation/footer link | 구현됨 | `src/constants/navigation.ts`가 `getSolutionHref()` 사용 |
| Locale content | 구현됨 | `src/content/solutions/<slug>/<locale>/content.mdx` 구조로 11개 canonical slug 전체가 존재 |
| Locale metadata | 구현됨 | `src/content/solutions/<slug>/<locale>/meta.json` 구조로 11개 canonical slug 전체가 존재 |
| Route-aligned assets | 구현됨 | `public/solutions/aip/**`, `public/solutions/acp/**` 존재 |

## 구현 범위

latest main 기준 canonical Solutions scope는 아래 11개입니다.

- `/solutions/aip`
- `/solutions/aip/usage-based-llm`
- `/solutions/aip/mcp-gateway`
- `/solutions/aip/fde-services`
- `/solutions/aip/integrations`
- `/solutions/acp`
- `/solutions/acp/database-access-controller`
- `/solutions/acp/system-access-controller`
- `/solutions/acp/kubernetes-access-controller`
- `/solutions/acp/web-access-controller`
- `/solutions/acp/integrations`

## 남은 작업

### P0

- Stage E2E 검증
  - 대표 경로 열림 여부
  - locale 전환
  - asset 로드
  - 브라우저 콘솔 오류

- Redirect / continuity 정리
  - legacy alias 경로가 canonical Solutions로 어떻게 연결될지 확정
  - Solutions 관련 exact redirect 필요 경로 식별

- Metadata / internal link 검증
  - canonical / alternate 출력
  - 본문 내부 링크에 legacy 경로가 남아 있는지 점검
  - locale별 링크 연결 확인

### P1

- Visual QA
  - locale별 copy, 이미지, animation, spacing 확인

- Wiki / inventory sync
  - 다른 migration wiki에서 Solutions를 더 이상 미구현 영역으로 적지 않도록 정리

## 확인 메모

- 현재 구현은 catch-all route + file-based MDX/content loader 구조입니다.
- `loader.ts`에는 locale file 부재 시 `en` fallback이 있습니다.
- 현재 확인 결과 실제 content/meta는 11개 slug 모두 `en/ko/ja`가 존재하므로, fallback은 주 경로가 아니라 방어 로직에 가깝습니다.

## 결론

현재 main 기준으로 Solutions migration의 1차 목표는 달성되었습니다.
이 문서에서 중요한 현재 판단은 아래와 같습니다.

- Solutions는 이미 구현되어 있다.
- 남은 핵심 일은 stage 검증, redirect continuity, metadata/internal-link 점검이다.
- 따라서 Solutions는 “새로 만들 기능”이 아니라 “cutover readiness를 마무리할 영역”이다.
