# querypie.com 통합 이관 계획

최종 업데이트: 2026-04-26

이 문서는 기존 아래 3개 문서의 역할을 하나로 통합한 기준 문서입니다.
- `querypie-com-Migration-Inventory-and-Execution-Plan`
- `querypie-com-Full-Migration-Scope-and-Priorities`
- `corp-web-v2-Replacement-Readiness-Audit`

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `e634bcfa51d10468bfd31b886d09ec16e264a372`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

함께 참고한 비교 문서:
- [[querypie-com-Content-Migration-Comparison-Table]]
- [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- [[querypie-com-Legal-Content-Migration-Comparison-Table]]
- [[querypie-com-Content-Migration-Type-Strategy]]
- [[404-Prevention-Redirect-Rules]]

함께 읽을 실행 계획 문서:
- [[Solutions-Migration-Plan]]
- [[Search-Migration-Plan]]
- [[Permalink-and-Redirect-Exact-Mapping-Plan]]

## 이 문서의 목적

이 문서는 `querypie.com` 전체를 `corp-web-v2`로 이관하는 작업을 두 관점으로 정리합니다.

1. 콘텐츠 관점
- legacy public 콘텐츠가 현재 어디까지 대응되었는지
- 어떤 family가 `정적 페이지`인지, 어떤 family가 `MDX`인지
- 어떤 family가 이미 상당 부분 닫혔고, 어떤 family가 아직 migration gap이 큰지

2. 기능 관점
- 현재 `corp-web-v2`가 whole-site replacement로 보기 위해 어떤 public 기능을 이미 갖췄는지
- 어떤 기능/라우팅/관측/전환 흐름이 아직 blocker인지
- 어떤 순서로 parity를 닫아야 하는지

## 핵심 결론

짧게 말하면 현재 상태는 다음과 같습니다.

- `corp-web-v2`는 이미 강한 기반을 갖춘 상태입니다.
- 하지만 아직 `querypie.com` 전체 replacement readiness 상태는 아닙니다.
- 콘텐츠 관점에서는 Blog / White Paper / Legal은 많이 닫혀 있고, Solutions / Search / 일부 Documentation / Demo main 반영 상태가 핵심 gap입니다.
- 기능 관점에서는 Solutions, Search, legacy permalink continuity, analytics/observability parity가 핵심 blocker입니다.
- 따라서 지금의 기본 목표는 domain cutover가 아니라 `P0 parity closure`입니다.

## 범위 원칙

이관의 기본 원칙은 다음과 같습니다.

- `corp-web-v2`는 `querypie.com` 전체 replacement target으로 본다.
- 핵심 전략 개선 축은 두 가지다.
  1. `corp-web-app` + `corp-web-contents` 분리 구조를 하나의 앱/레포로 통합
  2. 디자인 개편 적용
- 이 두 가지를 제외한 영역에서는 기본값을 "축소"가 아니라 "이관"으로 둔다.
- 제외/폐기 판단은 inventory를 본 뒤 사용자 리뷰로 결정한다.

## 현재 상태를 읽는 방법

이 문서는 source of truth를 두 층으로 나눠 해석합니다.

1. 구현/기능 현황의 source of truth
- latest `querypie/corp-web-v2` `origin/main` (`e634bcf`)

2. 콘텐츠 migration inventory의 source of truth
- 위키의 비교표 문서들
- 다만 일부 비교표는 `origin/main`이 아니라 진행 중 Draft PR 기준까지 반영되어 있을 수 있으므로, 이 문서에서 그 차이를 명시한다.

중요한 현재 차이:
- latest `origin/main`에는 ACP demo short route (`/demo/acp/:id/:slug`)만 merge되어 있습니다.
- Demo 비교표 문서는 Draft PR `#41` 기준으로 AIP / Use Case / Webinar short route까지 반영되어 있습니다.
- 따라서 콘텐츠 계획 관점에서는 Demo family의 최종 목표를 볼 수 있지만, 기능 readiness 관점에서는 아직 main 반영 전 상태로 해석해야 합니다.

## 1. 콘텐츠 관점

콘텐츠 관점에서는 [[querypie-com-Content-Migration-Comparison-Table]] 및 family별 상세 비교표를 기준으로 봅니다.

### 1-1. 이관 형식 원칙

[[querypie-com-Content-Migration-Type-Strategy]] 기준으로 legacy public 콘텐츠는 두 형식으로 정리합니다.

- `정적 페이지`
  - home, company, plans, solutions, search, community-license, list/index, 기능성 landing
- `MDX`
  - demo detail, documentation detail, blog, white paper, legal 문서형 콘텐츠

즉, 콘텐츠 상위 전략은 이미 정리되어 있습니다.
문제는 형식 결정이 아니라 family별 actual parity closure입니다.

### 1-2. 콘텐츠 family별 현황 요약

| 콘텐츠 family | 비교표 기준 행 수 | 추천 이관 유형 | 비교표 기준 현재 상태 | latest main 해석 | 계획상 의미 |
| --- | --- | --- | --- | --- | --- |
| 핵심 정적 콘텐츠 (Home / Company / Demo list / Documentation list / Plans) | 8 | 정적 페이지 | 8개 모두 대응 확인 | main에서도 public route 존재 | 기반 완료, parity 검증/정제 단계 |
| Demo | 83 | MDX | 비교표 기준 82/83 MDX 이관 완료, 1 미확인 | main에는 ACP short route만 merge, 나머지 short route는 아직 미반영 | 콘텐츠 계획은 거의 닫혔지만 main 반영과 canonical route 정리가 남음 |
| Documentation | 4 | MDX | 3 대응, 1 미확인 | main에 `/features/documentation/[slug]` family 존재 | 남은 article/content gap과 category parity 확인 필요 |
| Blog | 29 | MDX | 27 대응, 2 미확인 | main에 `/blog/[id]/[[...rest]]` 존재 | 거의 닫혔지만 누락 2건과 legacy permalink continuity가 남음 |
| White Paper | 33 | MDX | 31 대응, 2 미확인 | main에 `/white-paper/[id]/[[...rest]]` 존재 | 거의 닫혔지만 누락 2건과 root/download continuity 정리 필요 |
| Solutions | 11 | 정적 페이지 | 0 대응 | main에 실제 `solutions/*` public route 없음 | 콘텐츠 측면 최대 gap |
| Search / Community License | 2 | 정적 페이지 | Community License만 대응, Search 미대응 | main에 `/community-license` 존재, `/search` 없음 | Search는 콘텐츠 문제가 아니라 기능/라우팅 blocker |
| Legal | 40 | 정적 페이지 1 / MDX 39 | 40 모두 대응 | main에서도 route 존재 | family 차원 migration 완료로 간주 가능 |

### 1-3. 콘텐츠 관점 핵심 판단

#### 이미 많이 닫힌 family
- Blog
- White Paper
- Legal
- 핵심 정적 corporate pages

이 영역들은 이제 "있느냐 없느냐"보다 다음을 보는 단계입니다.
- 누락 row closure
- old permalink continuity
- locale/path normalization
- 운영/배포 관점의 안정화

#### 아직 migration gap이 큰 family
- Solutions
- Search
- Documentation 잔여분
- Demo main 반영 및 canonical 정리

#### 특히 주의할 점
- Demo 비교표는 현재 목표 상태를 보여주지만, merged main의 readiness를 그대로 뜻하지는 않습니다.
- Blog / White Paper는 detail MDX route가 있어도 old public permalink continuity 없이는 실제 replacement가 아닙니다.
- Solutions는 비교표상 `0 대응`이므로, 단순 redirect로 닫히는 문제가 아니라 실제 public content migration 계획이 필요한 영역입니다.

### 1-4. 콘텐츠 기준 우선순위

#### 콘텐츠 P0
- Solutions public content family
- Documentation 잔여 article/dataset gap
- Blog/White Paper 누락 row closure
- Demo MDX migration 결과의 `origin/main` 반영 완료
- legacy permalink / download continuity 정리

#### 콘텐츠 P1
- active family별 authoring / QA / release workflow 정리
- CMS가 실제 운영 대상 family를 충분히 커버하는지 검증
- locale fallback / asset continuity 정리

#### 콘텐츠 P2
- historical archive, author, tag, older discoverability structure
- redirect로 흡수할지, 별도 유지할지, retire할지 사용자 리뷰 필요

## 2. 기능 관점

기능 관점에서는 latest `corp-web-v2` `origin/main` (`e634bcf`) 기준 public route 및 구현 surface를 봅니다.

### 2-1. latest main에서 확인된 public route surface

현재 public route로 확인된 대표 family:
- `/`
- `/plans`
- `/company/about-us`
- `/company/certifications`
- `/company/contact-us`
- `/company/news`
- `/company/news/[slug]`
- `/features/demo`
- `/features/demo/[slug]`
- `/features/demo/[slug]/download`
- `/features/documentation`
- `/features/documentation/[slug]`
- `/features/documentation/[slug]/download`
- `/blog/[id]/[[...rest]]`
- `/white-paper/[id]/[[...rest]]`
- `/community-license`
- `/privacy-policy`
- `/privacy-policy/[version]`
- `/terms-of-service`
- `/eula`
- `/cookie-preference`
- `/demo/acp/[id]/[[...rest]]`

placeholder 성격 route:
- `/aip-not-found`
- `/acp-not-found`
- `/fdes-not-found`

### 2-2. 현재 readiness를 끌어내리는 기능 blocker

#### 1. Solutions parity 미구현
현재 navigation/constants에는 여전히 placeholder route가 남아 있습니다.
- `aip-not-found`
- `acp-not-found`
- `fdes-not-found`

의미:
- 콘텐츠 gap이면서 동시에 public IA gap입니다.
- whole-site replacement 기준에서는 top-tier blocker입니다.
- 세부 실행 계획은 [[Solutions-Migration-Plan]]에서 다룹니다.

#### 2. Public Search 부재
- legacy에는 `/search`가 존재합니다.
- latest main에는 real public `/search` route가 없습니다.

의미:
- 이건 콘텐츠 미이관이 아니라 기능 미복원에 가깝습니다.
- search UX / backend / indexing scope를 포함한 기능 설계가 필요합니다.
- 세부 실행 계획은 [[Search-Migration-Plan]]에서 다룹니다.

#### 3. Legacy permalink continuity 미완
현재 main은 새 canonical route 일부를 갖췄지만, whole-site replacement에 필요한 old path continuity는 충분히 닫히지 않았습니다.
특히 영향이 큰 family:
- blog old path
- white-paper old path 및 download alias
- `resources/learn/*`
- `chat/publication/*`
- legacy demo/documentation aliases
- company/news/product/platform/security older aliases

의미:
- detail route가 있어도 redirect matrix가 없으면 cutover readiness가 아닙니다.
- 세부 실행 계획은 [[Permalink-and-Redirect-Exact-Mapping-Plan]]에서 다룹니다.

#### 4. Demo canonical route migration의 main 반영 미완
현재 main에서 merge된 short route는 ACP만 확인됩니다.
AIP / Use Case / Webinar short route는 비교표/진행 브랜치 기준으로는 계획과 결과가 있으나, latest main 기준 readiness에는 아직 포함시키기 어렵습니다.

#### 5. Tracking / analytics / observability parity 미완
legacy app shell에는 다음 성격의 운영 기능 신호가 있습니다.
- GA / analytics
- Hotjar
- reporting / Google integration
- public utility / search-related integration

현재 `corp-web-v2`는 public page parity 대비 이 기능 parity가 약합니다.

의미:
- cutover 후 pageview / CTA / form / download continuity
- 404/500 관측
- 운영 지표 확인
이 모두 불완전해질 수 있습니다.

#### 6. 전환 기능의 end-to-end parity 검증 부족
현재 기반은 존재합니다.
- contact-us
- content lead/download
- community-license

하지만 whole-site replacement 기준에서는 다음 검증이 더 필요합니다.
- legacy 대비 funnel parity
- 파일 전달 및 gated flow parity
- 이벤트 측정 parity
- locale/redirect 포함 end-to-end UX 검증

### 2-3. 기능 관점 상태 분류

| 기능 family | 현재 상태 | 판단 |
| --- | --- | --- |
| Corporate pages / plans / legal | 구현됨 | P0 유지 + parity 검증 |
| Demo / Documentation public list-detail-download skeleton | 구현됨 | P0 유지 + content closure 필요 |
| Blog / White Paper detail route | 구현됨 | P0 유지 + permalink continuity 필요 |
| Community License | 구현됨 | P0 유지 + funnel parity 검증 |
| ACP short demo route | 일부 구현 완료 | Demo canonical migration의 시작점 |
| Solutions | 미구현 | P0 blocker |
| Search | 미구현 | P0 blocker |
| Legacy redirects / aliases | 미완 | P0 blocker |
| Analytics / event tracking / observability | 미완 | P0 blocker |
| CMS / release maturity | 부분 구현 | P1 |

## 3. 통합 우선순위

이제 콘텐츠와 기능 관점을 합쳐 우선순위를 잡으면 다음과 같습니다.

### P0 — whole-site replacement를 위해 먼저 닫아야 하는 영역

1. Solutions
- 실제 `solutions/*` public page 구현 또는 명확한 consolidation 구조 확정
- navigation placeholder 제거
- 필요한 legacy alias/redirect 설계
- 세부 계획: [[Solutions-Migration-Plan]]

2. Search
- `/search` public capability 복원
- 콘텐츠/탐색 UX와 기술 구조를 함께 정의
- 세부 계획: [[Search-Migration-Plan]]

3. Legacy permalink continuity
- blog / white-paper / resources/learn / chat/publication / old demo/doc alias 정리
- [[404-Prevention-Redirect-Rules]]와 연결해 rule + exact redirect map 정리
- 세부 계획: [[Permalink-and-Redirect-Exact-Mapping-Plan]]

4. Demo / Documentation / Blog / White Paper 잔여 migration closure
- Demo의 main merge closure
- Documentation 남은 detail gap closure
- Blog/White Paper 누락 row closure

5. Conversion / analytics / observability parity
- form / download / CTA funnel 확인
- pageview / event tracking parity
- cutover 후 404/500 모니터링 기준 정리

### P1 — P0 직후 운영 완결성을 높이는 영역

- CMS coverage 및 운영 가이드
- SEO persistence
- release / rollback workflow
- family별 content QA 기준
- visual / IA normalization

### P2 — 사용자 리뷰가 필요한 영역

- archive / author / tag / AMP 성격 legacy surface
- docs/wiki/public utility surface의 이관 여부
- older discoverability structure (`resources/discover/*`, `resources/learn/*` 일부)
- redirect만 둘지, 별도 page로 유지할지, retire할지 판단이 필요한 family

### P3 — 이관 제외 가능성이 높은 영역

- scanner / probe traffic
- malformed URL
- public value가 없는 garbage path

이 영역은 실제 page migration 대상이 아니라 404/410 유지 대상입니다.

## 4. 실행 단계

### Phase 1. 기준 surface 고정
목표:
- 이 문서를 canonical plan으로 사용
- 콘텐츠/기능 두 관점의 기준을 분리해 혼동을 줄임

산출물:
- 이 문서
- superseded 처리된 기존 중복 문서
- 세부 implementation plan 3종
  - [[Solutions-Migration-Plan]]
  - [[Search-Migration-Plan]]
  - [[Permalink-and-Redirect-Exact-Mapping-Plan]]

### Phase 2. 콘텐츠 parity closure
목표:
- comparison table 기준 미완 row를 실제로 닫음
- Demo main 반영 상태와 plan 상태를 일치시킴

우선순위:
1. Solutions 계획 수립
2. Demo main merge closure
3. Documentation 잔여 gap
4. Blog/White Paper 누락 row
5. asset/download continuity

### Phase 3. 기능 parity closure
목표:
- whole-site replacement에 필요한 public 기능을 복원

우선순위:
1. Solutions route + page family
2. Search
3. redirect/permalink matrix
4. funnel/event/observability parity

### Phase 4. 운영 maturity
목표:
- cutover 가능한 운영 상태로 정리

우선순위:
1. CMS/release/SEO workflow
2. QA checklist
3. post-cutover monitoring

### Phase 5. review-needed 영역 확정
목표:
- P2/P3 family를 사용자와 함께 확정
- redirect / retire / keep 중 하나로 결정

## 5. 현재 판단

현재 시점의 판단은 다음과 같습니다.

- foundation은 강하다.
- 콘텐츠 전략도 이미 어느 정도 정리되어 있다.
- 그러나 아직 whole-site replacement readiness는 아니다.

가장 큰 이유는 다음 네 가지입니다.
- Solutions 부재
- Search 부재
- permalink/redirect continuity 미완
- analytics/observability parity 미완

따라서 다음 milestone은 domain cutover가 아니라,
`P0 content + function parity closure`입니다.

## 6. 함께 읽을 문서

- [[Solutions-Migration-Plan]]
  - Solutions family 구현 계획
- [[Search-Migration-Plan]]
  - `/search` capability 구현 계획
- [[Permalink-and-Redirect-Exact-Mapping-Plan]]
  - row-level redirect 실행 계획
- [[404-Prevention-Redirect-Rules]]
  - cutover 전에 필요한 redirect / 404 방지 규칙
- [[querypie-com-Content-Migration-Comparison-Table]]
  - 콘텐츠 inventory 허브
- [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- [[querypie-com-Legal-Content-Migration-Comparison-Table]]

## 진행 상태

이번 정리에서 완료:
- 중복되던 3개 계획/진단 문서의 역할 통합
- 콘텐츠 관점 / 기능 관점 이중 구조로 재정리
- latest main 기준 기능 현황 반영
- comparison table 기반 콘텐츠 현황 요약 반영
- Demo 비교표와 merged main 사이의 해석 차이 명시
- Solutions / Search / exact redirect 세부 계획 문서 신설

다음 큰 단계:
- Solutions 구현 tracking 연결
- Search 구현 tracking 연결
- exact redirect row table 실제 작성
- P0 family별 implementation tracking 연결
