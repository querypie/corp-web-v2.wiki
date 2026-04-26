# Search Migration Plan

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

Search는 콘텐츠 family라기보다 public capability입니다.

현재 상태:
- legacy `querypie.com`에는 `/search` surface가 존재합니다.
- `corp-web-contents`에도 `pages/search/en/content.mdx`가 존재합니다.
- 하지만 latest `corp-web-v2` main에는 real public `/search` route가 없습니다.
- legacy app shell에는 `src/app/api/search/route.ts`가 존재합니다.

즉, Search는 콘텐츠 비교표에서는 `정적 페이지` 1행처럼 보이지만, 실제 migration 관점에서는 다음 3가지를 함께 복원해야 합니다.
- public search page
- search backend / query capability
- 검색 결과가 가리키는 destination continuity

## 목표

Search migration의 목표는 단순히 `/search` URL을 살리는 것이 아닙니다.

필수 목표:
1. public `/search` route 복원
2. 실제 검색 가능한 결과 제공
3. 결과가 새 canonical route와 호환되도록 정리
4. cutover 이후 새 404를 만들지 않도록 permalink/redirect 정책과 연동

## current gap

latest main 기준 gap:
- `/search` route 부재
- legacy와 동등한 search UX 부재
- search result indexing scope 미정
- old content path와 new canonical path 간 mapping 고려 부재

이 상태에서는:
- 탐색성(discoverability)이 떨어지고
- legacy public capability 하나가 사라지며
- replacement readiness 기준을 충족하지 못합니다.

## search migration에서 먼저 결정할 질문

### 1. 무엇을 검색 대상으로 볼 것인가

최소 추천 대상:
- documentation
- demo
- blog
- white paper
- company/news
- solutions (구현 후 포함)
- legal은 필요 시 제한적으로 포함

초기에는 전체 사이트를 한 번에 다 넣기보다, 실제 public discoverability가 높은 family를 우선 index하는 편이 안전합니다.

### 2. search result의 canonical target은 무엇인가

검색 결과는 old path를 그대로 내보내면 안 됩니다.
권장 원칙:
- 결과 링크는 항상 current canonical route 사용
- old path는 search result가 아니라 redirect layer에서만 처리

### 3. search source of truth는 무엇인가

권장 방향:
- `corp-web-v2`의 현재 public content catalog를 source of truth로 사용
- MDX family는 MDX metadata/body 기반
- managed content family는 현재 published state 기반
- Solutions는 구현 후 포함

## 권장 구현 방향

### 방향 A. `corp-web-v2` 내부 catalog 기반 search

권장 기본안입니다.

이유:
- cutover 이후 운영 주체가 `corp-web-v2` 하나로 수렴해야 함
- legacy API를 계속 의존하면 whole-site replacement 구조와 맞지 않음
- 현재 비교표와 canonical route 구조를 직접 활용할 수 있음

필요 요소:
- public searchable catalog 정의
- route / title / summary / locale / category / keywords normalization
- page + API + ranking 기본 규칙

### 방향 B. legacy search를 temporary proxy로 유지

이 방식은 emergency bridge로만 고려합니다.

가능한 경우:
- cutover 직전 빠른 임시 복원이 필요할 때
- 새로운 catalog 구축보다 먼저 `/search` shell을 되살려야 할 때

하지만 단점:
- replacement 구조와 어긋남
- old/new route mismatch 가능성
- 운영 복잡도 증가

따라서 기본 전략으로는 권장하지 않습니다.

## 단계별 계획

### Phase 1. public `/search` route 복원
- `/search` page 생성
- locale prefix 동작 정의
- 빈 결과 / no query / no result 상태 정의

### Phase 2. search catalog 정의
- searchable family 1차 범위 확정
- 공통 search document schema 정의
  - locale
  - title
  - summary
  - category/family
  - canonical href
  - keywords/tags
- managed content와 MDX content를 같은 result schema로 정규화

### Phase 3. query API / ranking
- query endpoint 구현 또는 서버 검색 함수 구현
- title / slug / summary / keyword 중심 기본 ranking
- locale 우선 매칭 규칙 정의

### Phase 4. result quality / continuity
- 결과가 canonical route로 이동하는지 검증
- redirect 문서와 충돌 없는지 확인
- old path가 result에 노출되지 않는지 확인

### Phase 5. observability
- top query / zero-result query / clickthrough 추적
- cutover 이후 missing-result 이슈 triage 루프 마련

## 우선순위

### P0
- `/search` public page 복원
- documentation / demo / blog / white paper / news를 대상으로 한 1차 catalog
- canonical href 기반 result 제공

### P1
- Solutions 포함
- locale relevance 개선
- ranking 개선
- analytics 추가

### P2
- advanced filters
- search suggestions
- asset/document subtype refinement

## 최소 완료 기준

다음을 만족하면 1차 Search migration 완료로 봅니다.

- `/search` route가 public에서 응답함
- 최소 `documentation`, `demo`, `blog`, `white paper`, `news`는 검색 가능
- 결과 링크가 canonical route를 사용함
- no-result / locale mismatch / unpublished item 처리가 정의되어 있음
- cutover 후 관측 가능한 최소 search telemetry가 있음

## Search와 redirect 문서의 관계

Search는 redirect를 대체하지 않습니다.

원칙:
- search는 사용자가 찾게 하는 도구
- redirect는 old URL을 잃지 않게 하는 인프라

따라서 아래는 별개로 유지해야 합니다.
- `/search` 복원
- old permalink exact mapping
- resources/learn/blog/white-paper alias redirect

## 구현 전 체크리스트

- searchable family 1차 범위 확정
- 각 family의 source of truth 정리
- unpublished / hidden item 제외 규칙 정의
- locale fallback 규칙 정의
- canonical href 생성 규칙 정의
- zero-result telemetry 방식 정의

## 결론

Search는 `querypie.com`의 단순 보조 기능이 아니라 public discoverability capability입니다.

따라서 전략은 다음과 같습니다.
- 먼저 `/search`를 `corp-web-v2` 내부 capability로 복원한다.
- 결과는 항상 current canonical route를 사용한다.
- redirect/permalink continuity와는 분리하되 함께 설계한다.
