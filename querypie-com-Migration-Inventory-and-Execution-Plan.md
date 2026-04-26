# querypie.com 통합 이관 계획

최종 업데이트: 2026-04-26

이 문서는 기존 아래 3개 문서의 역할을 하나로 통합한 기준 문서입니다.
- `querypie-com-Migration-Inventory-and-Execution-Plan`
- `querypie-com-Full-Migration-Scope-and-Priorities`
- `corp-web-v2-Replacement-Readiness-Audit`

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `51ad0a6656b675202ea09e20e5cb58bbb4f2f792` (`51ad0a6` `feat: Solutions canonical 페이지 및 콘텐츠 이관 (#42)`)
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

## 이번 재작성의 핵심

이전 버전의 이 문서는 Solutions 미구현 상태를 전제로 정리되어 있었습니다.
하지만 latest `origin/main`에는 Solutions canonical 페이지 및 콘텐츠 이관이 이미 merge되어 있습니다.
따라서 현재 문서는 다음 기준으로 다시 읽어야 합니다.

1. 실제 readiness 판단의 source of truth
- latest `querypie/corp-web-v2` `origin/main` (`51ad0a6`)

2. row universe와 세부 inventory의 source of truth
- 기존 비교표 문서들
- 다만 일부 비교표는 Solutions 미구현 시점 또는 Demo follow-up branch 시점의 서술을 포함하고 있으므로, latest main readiness를 읽을 때는 그대로 믿지 말고 차이를 함께 해석해야 합니다.

특히 중요한 현재 차이:
- Solutions는 더 이상 “0 대응 / placeholder-only” 상태가 아닙니다.
- latest main에는 실제 `solutions/*` public route family가 존재합니다.
- 반대로 Demo split 문서는 여전히 short-route follow-up branch 기준 서술이 섞여 있어 latest main current-state 문서로는 직접 사용할 수 없습니다.

## 핵심 결론

짧게 말하면 현재 상태는 다음과 같습니다.

- `corp-web-v2`의 기반은 이전보다 한 단계 더 올라갔습니다.
- Solutions는 더 이상 최상위 미구현 blocker가 아닙니다.
- 하지만 아직 `querypie.com` 전체 replacement readiness 상태는 아닙니다.
- 이제 최상위 blocker는 주로 Search, exact redirect/permalink continuity, Demo current-main 정합성, analytics/observability parity 쪽에 남아 있습니다.
- 따라서 지금의 목표는 여전히 domain cutover가 아니라 `latest-main 기준 P0 parity closure`입니다.

## 범위 원칙

이관의 기본 원칙은 그대로 유지합니다.

- `corp-web-v2`는 `querypie.com` 전체 replacement target으로 본다.
- 핵심 구조 변화 축은 두 가지다.
  1. `corp-web-app` + `corp-web-contents` 분리 구조를 하나의 앱/레포로 통합
  2. 디자인 개편 적용
- 이 두 가지를 제외한 영역에서는 기본값을 “축소”가 아니라 “이관”으로 둔다.
- 다만 latest main 기준 실제 구현 여부와, 아직 계획/브랜치/위키에만 존재하는 목표 상태를 엄격히 구분한다.

## 현재 상태를 읽는 방법

이 문서는 source of truth를 세 층으로 나눠 해석합니다.

1. 구현/기능 현황
- latest `querypie/corp-web-v2` `origin/main` (`51ad0a6`)

2. legacy row universe
- 기존 비교표 문서들의 legacy path inventory

3. row-level current-state 해석
- 비교표 문서를 그대로 복사하지 않고 latest main 코드와 대조해서 읽음

이 구분이 중요한 이유:
- Solutions 관련 비교표/계획 문서에는 아직 “미구현 / placeholder-only” 서술이 남아 있습니다.
- Demo split 문서에는 short route follow-up branch 기준 결과가 섞여 있습니다.
- 따라서 지금은 “위키에 적힌 상태”보다 “latest main에 실제 merge된 상태”를 우선해야 합니다.

## 1. 콘텐츠 관점

콘텐츠 관점에서는 비교표 문서의 row universe를 유지하되, latest main 기준 해석으로 상태를 다시 정리합니다.

### 1-1. 이관 형식 원칙

[[querypie-com-Content-Migration-Type-Strategy]] 기준으로 legacy public 콘텐츠는 크게 두 형식으로 정리합니다.

- `정적 페이지`
  - home, company, plans, search, community-license, listing/index, 기능성 landing
- `MDX`
  - demo detail, documentation detail, blog, white paper, legal document형 콘텐츠

다만 Solutions는 이번 latest main에서 “canonical route + file-based MDX content + solutions 전용 component layer” 방식으로 구현되었습니다.
즉, 초기 분류 문서에서 Solutions를 정적 페이지 family로 보았더라도, actual implementation은 MDX 기반 content migration과 page-level route orchestration이 섞인 형태로 귀결되었습니다.

이 점은 “분류 원칙이 완전히 틀렸다”기보다, latest main에서 Solutions를 실제로 마감한 구현 방식이 계획보다 MDX 친화적으로 정리되었다는 뜻으로 보는 편이 정확합니다.

### 1-2. 콘텐츠 family별 latest main 해석

| 콘텐츠 family | latest main 해석 | 현재 판단 |
| --- | --- | --- |
| 핵심 정적 콘텐츠 (Home / Company / Demo list / Documentation list / Plans) | public route와 기본 surface가 유지됩니다. | 기반 완료 |
| Solutions | `src/app/[locale]/solutions/[[...slug]]/page.tsx`, `src/features/solutions/routes.ts`, `src/content/solutions/**`, `public/solutions/**`가 main에 존재합니다. legacy canonical `11`개 row가 실 route로 복원되었습니다. | 이전 문서의 최대 gap 상태는 해소됨 |
| Demo | latest main에는 기존 managed detail route(`/features/demo/[slug]`)와 ACP short route(`/demo/acp/:id/:slug`)가 공존합니다. AIP / Use Cases / Webinars short route는 latest main current-state로는 아직 확인되지 않습니다. | main 기준 정합성 재정리가 필요한 family |
| Documentation | `/features/documentation` list/detail/download skeleton이 존재합니다. row-level gap은 비교표와 함께 재검토가 필요합니다. | 부분 완료, 잔여 검증 필요 |
| Blog | `/blog/[id]/[[...rest]]` detail route가 존재합니다. row-level 누락과 old permalink continuity는 별도 과제입니다. | 거의 닫혔으나 continuity 과제 남음 |
| White Paper | `/white-paper/[id]/[[...rest]]` detail route가 존재합니다. row-level 누락과 root/download continuity는 별도 과제입니다. | 거의 닫혔으나 continuity 과제 남음 |
| Search / Community License | `/community-license`는 존재하지만 `/search`는 latest main에 없습니다. | Search가 여전히 blocker |
| Legal | privacy policy / terms / eula / cookie-preference route가 존재합니다. | family 단위로는 완료에 가깝다 |

### 1-3. 콘텐츠 관점에서 달라진 핵심 판단

#### 이전 문서 대비 가장 크게 달라진 점

- Solutions는 더 이상 “0 대응” family가 아닙니다.
- Solutions canonical `11`개 scope가 latest main에 실제 반영되었습니다.
- Solutions는 이제 신규 migration 대상이라기보다 main 반영 완료 후 QA/redirect continuity 대상입니다.

#### 아직 주의해서 봐야 하는 family

1. Demo
- split comparison table은 follow-up branch 기준 short route 결과를 담고 있습니다.
- latest main current-state는 그보다 보수적으로 읽어야 합니다.
- 특히 AIP / Use Cases / Webinars는 “위키 목표 상태”와 “main 반영 상태”를 분리해서 봐야 합니다.

2. Documentation / Blog / White Paper
- detail route가 있다는 것과 legacy permalink continuity가 닫혔다는 것은 같은 말이 아닙니다.
- 콘텐츠 자체가 들어왔어도 cutover readiness는 redirect/download alias continuity가 함께 닫혀야 합니다.

3. Search
- 이건 콘텐츠 누락이라기보다 기능 surface 자체의 부재입니다.

### 1-4. 콘텐츠 관점 우선순위

#### 콘텐츠 P0

1. Demo latest-main 정합성 정리
- main에 실제 merge된 canonical route와 위키/비교표 목표 상태를 분리 정리
- 필요한 follow-up merge 범위를 명확히 함

2. Documentation / Blog / White Paper row-level continuity 정리
- 누락 row closure
- old permalink / download alias continuity 정리

3. Search 대응 전략 확정
- 콘텐츠 문제가 아니라 public capability restoration 문제로 다룸

4. Solutions post-merge QA
- latest main 반영 결과가 stage/public에서 실제로 의도대로 동작하는지 확인

#### 콘텐츠 P1

- family별 authoring / QA / release workflow 정리
- locale fallback / asset continuity / metadata consistency 점검
- stale 위키 comparison 문서 동기화

## 2. 기능 관점

기능 관점에서는 latest `corp-web-v2` `origin/main` (`51ad0a6`) 기준 public route와 구현 surface를 봅니다.

### 2-1. latest main에서 확인된 대표 public route surface

현재 확인되는 대표 family:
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
- `/solutions/[[...slug]]`

중요한 변화:
- 이전 문서에서 placeholder로 묶이던 Solutions가 이제 실제 public route family로 승격되었습니다.
- `aip-not-found` / `acp-not-found` / `fdes-not-found`는 current navigation source 기준 더 이상 canonical target이 아닙니다.

### 2-2. 현재 readiness를 끌어내리는 기능 blocker

#### 1. Public Search 부재

- legacy에는 `/search`가 존재합니다.
- latest main에는 real public `/search` route가 없습니다.

의미:
- whole-site replacement 기준에서 여전히 top-tier blocker입니다.
- 세부 실행 계획은 [[Search-Migration-Plan]]에서 다룹니다.

#### 2. Legacy permalink / redirect continuity 미완

latest main에는 canonical route들이 꽤 늘었지만, whole-site replacement에 필요한 old path continuity는 아직 별도 정리 대상입니다.
특히 영향이 큰 family:
- blog old path
- white-paper old path 및 download alias
- `resources/learn/*`
- `chat/publication/*`
- legacy demo/documentation aliases
- Solutions와 연결되는 product/platform/security 계열 alias

의미:
- canonical 페이지가 있어도 exact redirect matrix가 없으면 cutover readiness가 아닙니다.
- 세부 실행 계획은 [[Permalink-and-Redirect-Exact-Mapping-Plan]]에서 다룹니다.

#### 3. Demo canonical route migration의 latest-main 정합성 미완

- latest main에서 short route로 확인되는 것은 ACP입니다.
- AIP / Use Cases / Webinars는 split comparison 문서의 목표 상태와 latest main current-state 사이에 차이가 있습니다.
- 따라서 Demo는 “위키상 완료처럼 보이는 항목”과 “main 반영 완료 항목”을 분리해서 다뤄야 합니다.

#### 4. Tracking / analytics / observability parity 미완

legacy app shell에는 다음 성격의 운영 기능 신호가 있습니다.
- GA / analytics
- Hotjar
- reporting / Google integration
- public utility / search-related integration

현재 `corp-web-v2`는 public page parity에 비해 이 운영 계층 parity가 약합니다.

의미:
- cutover 후 pageview / CTA / form / download continuity
- 404/500 관측
- 운영 지표 확인
이 모두 불완전해질 수 있습니다.

#### 5. 전환 기능의 end-to-end parity 검증 부족

현재 기반은 존재합니다.
- contact-us
- content lead/download
- community-license
- solutions pages

하지만 whole-site replacement 기준에서는 다음 검증이 더 필요합니다.
- legacy 대비 funnel parity
- 파일 전달 및 gated flow parity
- event 측정 parity
- locale/redirect 포함 end-to-end UX 검증

### 2-3. 기능 관점 상태 분류

| 기능 family | 현재 상태 | 판단 |
| --- | --- | --- |
| Corporate pages / plans / legal | 구현됨 | P0 유지 + parity 검증 |
| Demo / Documentation public list-detail-download skeleton | 구현됨 | P0 유지 + main-sync/continuity 정리 필요 |
| Blog / White Paper detail route | 구현됨 | P0 유지 + permalink continuity 필요 |
| Community License | 구현됨 | P0 유지 + funnel parity 검증 |
| Solutions canonical route/content | latest main에 구현됨 | 이전 blocker 해소, 이제 QA/continuity 단계 |
| ACP short demo route | 일부 구현 완료 | Demo canonical migration의 현재-main 확인 지점 |
| Search | 미구현 | P0 blocker |
| Legacy redirects / aliases | 미완 | P0 blocker |
| Analytics / event tracking / observability | 미완 | P0 blocker |
| CMS / release maturity | 부분 구현 | P1 |

## 3. 통합 우선순위

이제 콘텐츠와 기능 관점을 합쳐 우선순위를 다시 잡으면 다음과 같습니다.

### P0 — whole-site replacement를 위해 먼저 닫아야 하는 영역

1. Search
- `/search` public capability 복원
- 콘텐츠/탐색 UX와 기술 구조를 함께 정의
- 세부 계획: [[Search-Migration-Plan]]

2. Legacy permalink continuity
- blog / white-paper / resources/learn / chat/publication / old demo/doc alias 정리
- Solutions와 연결되는 legacy alias도 canonical target 기준으로 정리
- [[404-Prevention-Redirect-Rules]]와 연결해 rule + exact redirect map 정리
- 세부 계획: [[Permalink-and-Redirect-Exact-Mapping-Plan]]

3. Demo / Documentation / Blog / White Paper 잔여 latest-main closure
- Demo의 main 반영 상태와 위키 목표 상태 일치화
- Documentation 남은 detail gap closure
- Blog/White Paper 누락 row와 continuity 정리

4. Conversion / analytics / observability parity
- form / download / CTA funnel 확인
- pageview / event tracking parity
- cutover 후 404/500 모니터링 기준 정리

5. Solutions post-merge verification
- canonical Solutions가 live stage/public에서 의도대로 동작하는지 확인
- metadata / locale / asset / internal-link 품질 점검

### P1 — P0 직후 운영 완결성을 높이는 영역

- CMS coverage 및 운영 가이드
- SEO persistence
- release / rollback workflow
- family별 content QA 기준
- stale wiki inventory 동기화

### P2 — 사용자 리뷰가 필요한 영역

- archive / author / tag / AMP 성격 legacy surface
- docs/wiki/public utility surface의 이관 여부
- older discoverability structure 일부
- redirect만 둘지, 별도 page로 유지할지, retire할지 판단이 필요한 family

### P3 — 이관 제외 가능성이 높은 영역

- scanner / probe traffic
- malformed URL
- public value가 없는 garbage path

이 영역은 실제 page migration 대상이 아니라 404/410 유지 대상으로 봅니다.

## 4. 실행 단계

### Phase 1. latest-main 기준 문서 정합성 복구

목표:
- stale wiki 서술과 current main 상태를 다시 맞춤
- Solutions merge 이후 우선순위를 재정렬

산출물:
- 이 문서 재작성
- [[Solutions-Migration-Plan]] 재작성
- 이후 필요한 comparison table 동기화 작업 목록

### Phase 2. P0 blocker closure

목표:
- whole-site replacement를 막는 현재 blocker를 줄임

우선순위:
1. Search
2. exact redirect/permalink mapping
3. Demo latest-main 정합성 정리
4. Documentation / Blog / White Paper continuity closure
5. Solutions post-merge stage QA

### Phase 3. 운영/관측 parity 강화

목표:
- cutover 이후 운영 가능한 수준으로 parity를 끌어올림

우선순위:
1. analytics / event / observability parity
2. funnel / download / redirect end-to-end QA
3. SEO / release / rollback workflow 보강

### Phase 4. review-needed 영역 확정

목표:
- P2/P3 family를 사용자와 함께 확정
- redirect / retire / keep 중 하나로 결정

## 5. 현재 판단

현재 시점의 판단은 다음과 같습니다.

- foundation은 이전보다 더 강해졌습니다.
- Solutions canonical migration이 main에 들어오면서 가장 큰 구조적 공백 하나가 메워졌습니다.
- 하지만 아직 whole-site replacement readiness는 아닙니다.

지금 기준 핵심 이유는 다음 네 가지입니다.
- Search 부재
- permalink/redirect continuity 미완
- Demo latest-main 정합성 미완
- analytics/observability parity 미완

따라서 다음 milestone은 여전히 domain cutover가 아니라,
`latest-main 기준 P0 content + function parity closure`입니다.

## 6. 함께 읽을 문서

- [[Solutions-Migration-Plan]]
  - latest main에 반영된 Solutions migration 결과와 후속 QA 과제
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

이번 정리에서 반영한 것:
- latest main commit을 `51ad0a6` 기준으로 갱신
- Solutions가 이미 main에 merge된 상태라는 점 반영
- 기존 “Solutions 미구현 최대 blocker” 서술 제거
- current blocker를 Search / redirect continuity / Demo main-sync / analytics parity 중심으로 재정렬
- latest main current-state와 stale comparison/wiki 해석 차이를 명시

다음 큰 단계:
- Search 구현 tracking 연결
- exact redirect row table 실제 작성
- Demo latest-main 정합성 문서화
- Solutions stage/public E2E 검증 결과 연결
