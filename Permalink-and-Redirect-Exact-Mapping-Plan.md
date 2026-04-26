# Permalink and Redirect Exact Mapping Plan

최종 업데이트: 2026-04-26

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `e634bcfa51d10468bfd31b886d09ec16e264a372`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

관련 문서:
- [[querypie-com-Migration-Inventory-and-Execution-Plan]]
- [[404-Prevention-Redirect-Rules]]
- [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- [[Solutions-Migration-Plan]]
- [[Search-Migration-Plan]]

## 왜 이 문서가 필요한가

redirect 규칙 문서는 family 단위 원칙을 설명합니다.
하지만 cutover readiness에는 그것만으로 부족합니다.

추가로 필요한 것은:
- old exact URL을 어느 new exact URL로 보낼지
- family fallback을 언제 쓰고 언제 exact mapping을 쓸지
- 어떤 family는 `308`, 어떤 family는 category fallback, 어떤 family는 `410`인지
를 row 수준으로 정리한 실행 문서입니다.

즉, 이 문서는 [[404-Prevention-Redirect-Rules]]의 구현용 companion 문서입니다.

## 목표

1. high-value legacy permalink를 exact mapping table로 정리
2. family pattern redirect와 exact redirect의 경계를 명확히 함
3. cutover 전에 우선 구현할 redirect batch를 row 수준으로 정리
4. 남겨야 할 404/410과 redirect할 URL을 구분

## 기본 원칙

1. exact content match가 있으면 `308` exact redirect 우선
2. exact content는 없지만 family landing은 있으면 category/list fallback
3. 새 canonical target이 아직 없으면 임시 fallback을 쓰되 후속 target replacement를 예약
4. scanner/probe/garbage path는 redirect하지 않음
5. search 결과와 redirect target은 항상 current canonical route를 사용

## mapping 대상 family

### P0 exact mapping family
- legacy blog slug -> new `/blog/:id/:slug`
- legacy white-paper path -> new `/white-paper/:id/:slug`
- old white-paper pseudo forms -> white-paper category fallback
- legacy demo/doc old exact permalink 중 이미 canonical target이 있는 것
- top landing page / top 404 sample 중 구조 변경이 큰 URL

### P0 family-level fallback
- `/resources/learn/documentation*`
- `/resources/learn/demo*`
- `/resources/learn/tutorials*`
- `/chat/publication/*`
- `/news/:slug`
- `/company/bounty-program`

### P1 target-upgrade family
- `product/*`
- `platform/security/*`

이 family는 현재 `plans?acp` 같은 임시 우회를 쓰고 있으므로,
[[Solutions-Migration-Plan]]이 진행되면 실제 `solutions/*` target으로 교체해야 합니다.

## 권장 mapping table schema

실제 작업표는 아래 column을 권장합니다.

| legacy path | locale | family | target type | new target | status code | source evidence | note |
| --- | --- | --- | --- | --- | --- | --- | --- |

설명:
- `target type`
  - `exact`
  - `family-fallback`
  - `temporary-fallback`
  - `410`
  - `keep-404`
- `source evidence`
  - comparison table
  - GSC top page
  - runtime 404 sample
  - manual business rule

## family별 실행 가이드

### 1. Blog

입력 형태:
- `/blog/:slug`
- `/blog/:slug/amp`
- `/blog/author/:author`
- `/archives/tag/:tag`

권장 처리:
- article slug는 가능한 한 exact mapping
- `amp`는 canonical article 또는 blogs category fallback
- `author` / `tag`는 `features/documentation?category=blogs`
- old image asset은 migrated asset이 없으면 `410`

실행 우선순위:
1. exact article map 작성
2. amp variant 정리
3. author/tag fallback
4. orphan image path 정리

### 2. White Paper

입력 형태:
- `/features/documentation/white-paper`
- `/features/documentation/white-paper/:id/:slug?`
- `/features/documentation/white-paper/form-:n`
- `/features/documentation/white-paper/:legacy-slug-without-id`

권장 처리:
- `id` 기반이면 최대한 exact `white-paper/:id/:slug`
- root path는 `features/documentation?category=white-papers`
- `form-*`는 category fallback
- id 없이 old slug만 있는 경우 exact mapping 가능하면 exact, 아니면 category fallback

### 3. Demo / Documentation old aliases

입력 형태:
- `resources/learn/demo*`
- `resources/learn/documentation*`
- `resources/learn/tutorials*`
- old demo/doc direct permalink

권장 처리:
- direct canonical target이 있으면 exact
- 없으면 list/category fallback
- tutorials 계열은 manuals fallback을 기본으로 둠

### 4. chat/publication

입력 형태:
- `/chat/publication/:path*`
- `/:locale/chat/publication/:path*`

권장 처리:
- exact path preservation redirect
- target: `https://app.querypie.com/...`
- locale prefix 유지

### 5. News / Company

입력 형태:
- `/news/:slug`
- `/company/bounty-program`

권장 처리:
- news는 detail exact 우선, 없으면 company/news landing
- bounty program은 business rule에 따라 contact-us fallback

### 6. Product / Platform / Security

입력 형태:
- `/product/access-control`
- `/platform/security/database-access-controller`
- `/platform/security/system-access-controller`
- `/platform/security/kubernetes-access-controller`
- `/platform/security/web-access-controller`

권장 처리:
- Solutions 미구현 시점: temporary fallback
- Solutions 구현 후: exact solution target으로 승격

## 권장 batch 순서

### Batch 1
- `chat/publication`
- white-paper root + detail
- `resources/learn/documentation*`
- `resources/learn/tutorials*`
- `news/:slug`
- scanner/probe no-redirect

### Batch 2
- blog exact article map
- blog amp / author / tag
- white-paper slug-only oddballs
- demo/doc direct permalink exact map

### Batch 3
- product/platform/security temporary fallback
- Solutions 구현 후 exact target upgrade

## 검증 방법

각 batch마다 확인할 항목:
- destination이 실제 current canonical route인지
- status code가 의도대로 `308`/`307`/`410`/`404`인지
- locale prefix가 보존되는지
- query string/slug tail 보존 규칙이 기대와 맞는지
- fallback이 dead-end가 아닌지

## 구현 전 준비물

- blog exact mapping CSV 또는 table
- white-paper exact mapping CSV 또는 table
- demo/doc legacy permalink 샘플 목록
- top GSC landing page 목록
- recent runtime 404 sample 목록
- scanner/probe exclusion 목록

## 완료 기준

다음을 만족하면 redirect exact mapping의 1차 완료로 봅니다.

- P0 family별 exact/fallback/410 판단표 존재
- blog / white-paper 핵심 exact map 존재
- `chat/publication` exact redirect 규칙 존재
- `resources/learn*` fallback 규칙 존재
- product/platform/security 임시 target 또는 upgraded target 존재
- no-redirect family가 명시됨

## 결론

cutover readiness를 위해서는 redirect 원칙만으로는 부족합니다.
필요한 것은 family별 규칙 위에 올라가는 exact mapping 실행표입니다.

따라서 전략은 다음과 같습니다.
- rule 문서는 [[404-Prevention-Redirect-Rules]]에 둔다.
- exact row-level 실행 계획은 이 문서에서 관리한다.
- Solutions/Search 진행 상태에 따라 target을 점진적으로 승격한다.
