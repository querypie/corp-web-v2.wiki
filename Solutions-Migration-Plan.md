# Solutions Migration Plan

최종 업데이트: 2026-04-26

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `e634bcfa51d10468bfd31b886d09ec16e264a372`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

관련 문서:
- [[querypie-com-Migration-Inventory-and-Execution-Plan]]
- [[querypie-com-Content-Migration-Comparison-Table]]
- [[404-Prevention-Redirect-Rules]]

## 왜 이 문서가 필요한가

Solutions는 현재 `corp-web-v2`의 가장 큰 public parity gap입니다.

latest `origin/main` 기준으로:
- navigation이 여전히 placeholder route를 사용합니다.
  - `/aip-not-found`
  - `/acp-not-found`
  - `/fdes-not-found`
- 실제 `solutions/*` public route는 없습니다.
- comparison table 기준으로 Solutions family는 `11`개 row 모두 `0 대응` 상태입니다.

즉, Solutions는 단순 redirect 문제가 아니라 실제 public page family를 다시 세워야 하는 영역입니다.

## legacy scope

comparison table 기준 canonical scope:
- `solutions/acp`
- `solutions/acp/database-access-controller`
- `solutions/acp/integrations`
- `solutions/acp/kubernetes-access-controller`
- `solutions/acp/system-access-controller`
- `solutions/acp/web-access-controller`
- `solutions/aip`
- `solutions/aip/fde-services`
- `solutions/aip/integrations`
- `solutions/aip/mcp-gateway`
- `solutions/aip/usage-based-llm`

legacy locale coverage 관찰 메모:
- 총 canonical route는 `11`
- locale gap이 일부 있습니다.
  - `acp/ko` 없음
  - `aip/integrations/ko` 없음
- 이 gap은 새 사이트에서 locale fallback 정책으로 흡수할지 명시해야 합니다.

## current state

latest `corp-web-v2` main 기준 사실:
- Solutions nav entry는 placeholder에 연결됨
- 솔루션 상세를 대체할 `solutions/*` route family 부재
- legacy product/platform/security alias를 받을 canonical target도 아직 없음
- 현재 redirect 문서의 product/platform/security 규칙은 `plans?acp` 같은 임시 fallback에 머물러 있음

이 상태에서는:
- IA parity가 깨져 있고
- SEO continuity target이 없고
- redirect도 임시 우회만 가능하며
- whole-site replacement readiness로 볼 수 없습니다.

## 목표

Solutions migration의 목표는 다음 4가지를 동시에 달성하는 것입니다.

1. 실제 public IA 복원
- placeholder 제거
- `solutions/*` 실경로 제공

2. legacy content parity 복원
- ACP / AIP / FDE 계열의 기존 public 설명 surface를 새 사이트에서 소화

3. canonical target 확보
- product/platform/security alias redirect의 목적지를 실제 solution page로 전환

4. locale / fallback 정책 명시
- legacy locale gap이 있는 row를 새 사이트에서 어떻게 처리할지 명확히 결정

## 권장 정보 구조

기본 방향:
- Solutions는 `정적 페이지` family로 구현
- 상세 문서를 MDX로 쪼개기보다, 제품 포지셔닝/CTA/section 설계가 중심인 public page family로 다룸

권장 canonical route:
- `/solutions/acp`
- `/solutions/acp/database-access-controller`
- `/solutions/acp/integrations`
- `/solutions/acp/kubernetes-access-controller`
- `/solutions/acp/system-access-controller`
- `/solutions/acp/web-access-controller`
- `/solutions/aip`
- `/solutions/aip/fde-services`
- `/solutions/aip/integrations`
- `/solutions/aip/mcp-gateway`
- `/solutions/aip/usage-based-llm`

이 route를 먼저 복원해야 이후 alias redirect를 안정적으로 설계할 수 있습니다.

## migration strategy

### 원칙 1. page-by-page parity를 기본값으로 둔다

초기에는 legacy 11개 canonical route를 그대로 복원하는 것을 기본값으로 둡니다.
이유:
- 이미 search / bookmark / external link continuity가 걸려 있을 가능성이 큼
- placeholder 상태에서 과도한 consolidation을 먼저 하면 parity 검증이 어려움
- redirect 목적지가 먼저 있어야 alias 정리가 쉬움

### 원칙 2. consolidation은 parity 확보 후 검토한다

예를 들어 아래는 2단계 검토 주제로 둡니다.
- 일부 ACP 하위 페이지를 overview 내부 section으로 합칠지
- FDE/usage-based/MCP를 AIP 하위 구조로 재배치할지
- 일부 legacy detail을 더 짧은 structure로 단순화할지

하지만 이것은 first release의 선행 조건이 아니라, parity 확보 후의 IA refinement로 보는 편이 안전합니다.

### 원칙 3. locale fallback을 명시적으로 설계한다

legacy에 비어 있는 locale는 암묵적으로 처리하지 말고 명시합니다.
권장 초기 규칙:
- locale 콘텐츠가 실제로 없으면 English fallback
- 단, route는 locale prefix를 유지
- 메타데이터와 hreflang 정책은 별도 검토

## 구현 단계

### Phase 1. canonical route 복원
- `solutions/*` route family 생성
- navigation placeholder 제거
- 최소한 legacy 11개 canonical path를 모두 받아야 함

### Phase 2. public content parity
- ACP/AIP 각 page의 hero, value prop, section, CTA parity 점검
- 필요한 public asset과 illustration continuity 점검
- locale별 content availability 정리

### Phase 3. alias redirect 전환
- `product/*`, `platform/security/*` 계열 임시 fallback을 실제 `solutions/*` canonical target으로 교체
- news/blog/docs 등 cross-link 안에 남아 있는 old target도 새 canonical로 정리

### Phase 4. SEO / analytics / QA
- canonical / alternate / sitemap 반영
- CTA/event tracking parity 점검
- 주요 legacy URL에서 target 도착 검증

## 우선순위

### P0
- `solutions/*` canonical route family 생성
- navigation placeholder 제거
- ACP / AIP overview page 생성
- 각 상세 canonical page 최소 parity 확보

### P1
- locale fallback 정리
- product/platform/security alias redirect 전환
- sitemap / metadata 정리

### P2
- parity 이후 consolidation 또는 IA 단순화 검토
- 필요 시 일부 detail page의 구조 재편

## 최소 완료 기준

다음을 모두 만족하면 Solutions migration의 1차 완료로 봅니다.

- `11`개 canonical route가 모두 public에서 응답함
- navigation이 더 이상 `*-not-found`로 연결되지 않음
- legacy alias가 `plans?acp` 임시 fallback이 아니라 실제 solution page로 감
- locale gap row의 fallback 정책이 문서화되어 있음
- 주요 CTA가 dead-end가 아님

## 구현 전 체크리스트

- legacy 11개 row별 owner/source 확인
- 필요한 asset source 목록화
- 각 route의 locale availability 표 작성
- overview/detail 각각의 CTA target 정의
- existing internal links 중 placeholder를 참조하는 곳 검색
- alias redirect table의 최종 target 초안 작성

## 후속 작업

Solutions route family가 생기면 바로 이어서 해야 하는 작업:
- [[Permalink-and-Redirect-Exact-Mapping-Plan]]의 product/platform/security alias 확정
- sitemap 및 metadata 반영
- top landing page / external link smoke test

## 결론

Solutions는 현재 `corp-web-v2` whole-site replacement의 최대 blocker입니다.

따라서 기본 전략은 다음과 같습니다.
- 먼저 `11`개 canonical `solutions/*` route를 복원한다.
- 그 다음 alias redirect를 실제 solution target으로 바꾼다.
- consolidation은 parity 확보 후 검토한다.
