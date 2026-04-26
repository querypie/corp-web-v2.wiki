# querypie.com 통합 이관 계획

최종 업데이트: 2026-04-26

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `da4497e9d5fb27031985794d88458636dbe0eb0f` (`da4497e` `feat: 남은 demo 콘텐츠를 MDX canonical route로 이관 (#41)`)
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

이전 버전 문서들은 크게 두 가지 오래된 전제를 일부 포함하고 있었습니다.

1. Solutions는 아직 main에 없거나 placeholder 중심이다.
2. Demo는 latest main 기준으로 ACP만 short canonical route가 있고, AIP / Use Cases / Webinars는 아직 current-main에 없다.

latest `origin/main` `da4497e` 기준으로는 이 두 전제가 모두 더 이상 맞지 않습니다.

현재 main에서 확인되는 핵심 변화:
- `src/app/[locale]/solutions/[[...slug]]/page.tsx`가 존재합니다.
- `src/features/solutions/routes.ts`에 legacy canonical Solutions `11`개 scope가 등록되어 있습니다.
- `src/app/[locale]/demo/acp/[id]/[[...rest]]/page.tsx`
- `src/app/[locale]/demo/aip/[id]/[[...rest]]/page.tsx`
- `src/app/[locale]/demo/use-cases/[id]/[[...rest]]/page.tsx`
- `src/app/[locale]/webinars/[id]/[[...rest]]/page.tsx`
  가 모두 존재합니다.
- `src/features/demo/catalog.ts` 기준 demo canonical detail entry는 `82`개이며, legacy `corp-web-contents`의 detail count와 일치합니다.

따라서 latest main 기준 전체 readiness 문서는 이제
- “Solutions / Demo가 main에 들어왔는가?”가 아니라
- “들어온 canonical surface를 whole-site replacement 수준으로 닫았는가?”
를 중심으로 읽어야 합니다.

## 핵심 결론

짧게 말하면 현재 상태는 다음과 같습니다.

- `corp-web-v2`의 public 콘텐츠/라우팅 기반은 이전 문서 시점보다 분명히 더 완성되었습니다. 다만 `/features/**`는 legacy로 간주합니다.
- Solutions는 더 이상 최상위 미구현 blocker가 아닙니다.
- Demo도 더 이상 “ACP만 current-main 구현” 상태가 아닙니다.
- 하지만 아직 `querypie.com` 전체 replacement readiness 상태는 아닙니다.
- latest main 기준 남은 최상위 blocker는 주로 Search, exact redirect/permalink continuity, analytics/observability parity, stage/public E2E 검증 쪽입니다.

즉, 지금 목표는 여전히 domain cutover가 아니라
`latest-main 기준 P0 parity closure`입니다.

## 범위 원칙

이관의 기본 원칙은 유지합니다.

- `corp-web-v2`는 `querypie.com` 전체 replacement target으로 본다.
- 구조 변화의 핵심 축은 두 가지다.
  1. `corp-web-app` + `corp-web-contents` 분리 구조를 하나의 앱/레포로 통합
  2. 디자인 개편 적용
- 이 두 축을 제외한 public surface는 기본값을 “축소”가 아니라 “이관”으로 둔다.
- 다만 latest main에 실제 merge된 상태와, 아직 위키/계획 문서에서만 논의된 목표 상태는 엄격히 분리한다.

## 1. 콘텐츠 관점

## 1-1. latest main에서 확인된 public 콘텐츠 기반

### 핵심 정적 콘텐츠
- `/`
- `/plans`
- `/company/about-us`
- `/company/certifications`
- `/company/contact-us`
- `/company/news`

참고:
- `/features/demo`와 `/features/documentation`는 current-main/stage에서 보이더라도 legacy 경로로만 간주합니다.
- 별도 non-legacy list URI가 생기기 전까지 Demo list와 Documentation family는 구현 완료로 세지 않습니다.

### Demo MDX canonical detail
latest main 기준 실제 canonical detail route family:
- `/demo/acp/:id/:slug`
- `/demo/aip/:id/:slug`
- `/demo/use-cases/:id/:slug`
- `/webinars/:id/:slug`

확인 근거:
- `src/app/[locale]/demo/acp/[id]/[[...rest]]/page.tsx`
- `src/app/[locale]/demo/aip/[id]/[[...rest]]/page.tsx`
- `src/app/[locale]/demo/use-cases/[id]/[[...rest]]/page.tsx`
- `src/app/[locale]/webinars/[id]/[[...rest]]/page.tsx`
- `src/features/demo/catalog.ts`

확인된 current-main detail entry 수:
- ACP: `26`
- AIP: `1`
- Use Cases: `29`
- Webinars: `26`
- 합계: `82`

이 수치는 legacy `corp-web-contents/pages/features/demo/**`의 detail count와 일치합니다.

### Documentation
current-main에서 실제 보이는 경로는 아직 아래 legacy surface에 머뭅니다.
- `/features/documentation`
- `/features/documentation/[slug]`
- `/features/documentation/[slug]/download`

이 보고서 기준에서는 위 경로들만으로는 구현 완료로 보지 않습니다.
현재 허브 문서에서 직접 추적하는 대표 legacy row는 다음 4개입니다.
- `acp-introduction-download`
- `aip-introduction-download`
- `glossary-items`
- `querypie-install-guide`

이 중 latest main에서 현재도 미확인인 대표 row는 `acp-introduction-download`입니다.

### Blog / White Paper
current-main 기준 file-based MDX detail route:
- `/blog/[id]/[[...rest]]`
- `/white-paper/[id]/[[...rest]]`

확인된 current-main content id 수:
- Blog: `27`
- White Paper: `29`

이는 현재 local latest-main snapshot과 legacy `corp-web-contents`의 source directory count가 일치합니다.

### Solutions
current-main 기준 canonical route:
- `/solutions/[[...slug]]`

확인된 canonical scope:
- `11`개 slug
- `33`개 locale content/meta 세트 (`11 * 3`)

### Search / Community License
- `/community-license`는 존재합니다.
- `/search` public route는 latest main에도 존재하지 않습니다.

### Legal
current-main 기준 public route surface:
- `/privacy-policy`
- `/privacy-policy/[version]`
- `/terms-of-service`
- `/eula`
- `/cookie-preference`

확인된 legal source 상태:
- privacy policy EN HTML versions: `17`
- privacy policy KO HTML versions: `17`
- JA는 route level에서 EN 기반 fallback 성격으로 해석해야 합니다.

## 1-2. 콘텐츠 관점 현재 판단

### 이미 크게 닫힌 영역
- core/static public surface(legacy `/features/**` 제외)
- Demo canonical detail route family
- Solutions canonical route + content
- legal route family

### 아직 남은 영역
1. Search
- 콘텐츠 문제가 아니라 public capability 자체 부재입니다.

2. Documentation non-legacy exposure
- 일반 documentation family는 아직 `/features/documentation/**`로만 보입니다.
- 대표 managed documentation row 중 일부는 current-main 대응 경로가 비어 있고, 나머지도 non-legacy public URI가 없습니다.

3. Demo list non-legacy exposure
- Demo detail canonical route는 존재하지만 Demo list는 아직 `/features/demo`에 머뭅니다.

4. Blog / White Paper permalink continuity
- detail route와 content id는 존재하지만, legacy URL continuity가 닫혔다고 보기는 아직 이릅니다.

4. Demo / Documentation / Solutions의 stage/public 품질 검증
- canonical route가 있다고 해서 실제 asset, metadata, locale UX, CTA 동작까지 모두 검증된 것은 아닙니다.

## 2. 기능 관점

## 2-1. latest main에서 확인된 대표 public route surface

현재 확인되는 대표 route family:
- `/`
- `/plans`
- `/company/about-us`
- `/company/certifications`
- `/company/contact-us`
- `/company/news`
- `/company/news/[slug]`
- `/features/demo` (legacy)
- `/features/demo/[slug]` (legacy)
- `/features/demo/[slug]/download` (legacy)
- `/features/documentation` (legacy)
- `/features/documentation/[slug]` (legacy)
- `/features/documentation/[slug]/download` (legacy)
- `/demo/acp/[id]/[[...rest]]`
- `/demo/aip/[id]/[[...rest]]`
- `/demo/use-cases/[id]/[[...rest]]`
- `/webinars/[id]/[[...rest]]`
- `/blog/[id]/[[...rest]]`
- `/white-paper/[id]/[[...rest]]`
- `/solutions/[[...slug]]`
- `/community-license`
- `/privacy-policy`
- `/privacy-policy/[version]`
- `/terms-of-service`
- `/eula`
- `/cookie-preference`

current-main에서 확인되지 않는 대표 public capability:
- `/search`

## 2-2. 현재 readiness를 끌어내리는 기능 blocker

### 1. Public Search 부재
- legacy에는 `/search`가 존재합니다.
- latest main에는 real public `/search` route가 없습니다.
- whole-site replacement 기준으로 여전히 top-tier blocker입니다.

### 2. Legacy permalink / redirect continuity 미완
canonical page가 있어도 exact redirect matrix가 없으면 cutover readiness는 아닙니다.
특히 영향이 큰 family:
- blog old path
- white-paper old path 및 download alias
- `resources/learn/*`
- `chat/publication/*`
- old demo / documentation alias
- Solutions와 연결되는 `product/*`, `platform/*`, `security/*` 성격 alias

### 3. Analytics / event / observability parity 미완
latest main은 public page/content parity가 빠르게 올라왔지만, cutover 관점에서 필요한 운영 계층 parity는 별도 정리가 필요합니다.
- pageview / CTA / form / download event continuity
- 404 / 500 관측성
- 운영 검증 리포트

### 4. End-to-end parity 검증 부족
현재 기반은 존재합니다.
- contact-us
- content lead / download
- community-license
- demo canonical routes
- solutions pages

하지만 whole-site replacement 기준에서는 다음 검증이 더 필요합니다.
- locale 전환 UX
- asset 로드
- metadata / canonical / alternate
- funnel parity
- redirect 포함 end-to-end UX

## 2-3. 기능 관점 상태 분류

| 기능 family | 현재 상태 | 판단 |
| --- | --- | --- |
| Corporate pages / plans / legal | 구현됨 | P0 유지 + parity 검증 |
| Demo canonical detail routes | current-main 구현됨 | 경로 구현 blocker 해소, 이제 continuity/QA 단계 |
| Documentation public list/detail/download skeleton | 구현됨 | continuity 정리 필요 |
| Blog / White Paper detail routes | 구현됨 | permalink continuity 필요 |
| Solutions canonical route/content | 구현됨 | 구현 blocker 해소, 이제 continuity/QA 단계 |
| Community License | 구현됨 | funnel parity 검증 필요 |
| Search | 미구현 | P0 blocker |
| Legacy redirects / aliases | 미완 | P0 blocker |
| Analytics / observability | 미완 | P0 blocker |
| CMS / release maturity | 부분 구현 | P1 |

## 3. 통합 우선순위

### P0 — whole-site replacement를 위해 먼저 닫아야 하는 영역
1. Search
- `/search` public capability 복원
- 세부 계획: [[Search-Migration-Plan]]

2. Legacy permalink continuity
- blog / white-paper / resources/learn / chat/publication / old demo/doc alias / Solutions alias 정리
- 세부 계획: [[Permalink-and-Redirect-Exact-Mapping-Plan]]
- 규칙 문서: [[404-Prevention-Redirect-Rules]]

3. Documentation continuity closure
- current-main 대표 미대응 row 정리
- detail/download alias와 exact mapping 정리

4. Analytics / event / observability parity
- pageview / CTA / form / download 흐름 확인
- cutover 후 모니터링 기준 확정

5. Stage / public E2E verification
- Demo / Solutions / Blog / White Paper / Legal / Contact flow를 실제 브라우저 기준으로 확인

### P1 — 운영 완결성을 높이는 영역
- CMS coverage 및 운영 가이드
- SEO persistence
- release / rollback workflow
- family별 content QA 기준
- split wiki pages row-level sync

### P2 — 사용자 리뷰가 필요한 영역
- archive / author / tag / AMP 성격 legacy surface
- docs/wiki/public utility surface의 이관 여부
- redirect만 둘지, 별도 page로 유지할지, retire할지 판단이 필요한 family

### P3 — 이관 제외 가능성이 높은 영역
- scanner / probe traffic
- malformed URL
- public value가 없는 garbage path

## 4. 실행 단계

### Phase 1. latest-main 기준 위키 정합성 복구
목표:
- stale wiki 전제를 제거
- Solutions와 Demo가 이미 main에 들어온 상태를 기준으로 다시 서술

이번 재작성 범위:
- [[querypie-com-Migration-Inventory-and-Execution-Plan]]
- [[Solutions-Migration-Plan]]
- [[querypie-com-Content-Migration-Comparison-Table]]

### Phase 2. P0 blocker closure
우선순위:
1. Search
2. exact redirect / permalink mapping
3. Documentation continuity closure
4. analytics / observability parity
5. stage/public E2E verification

### Phase 3. 운영 parity 강화
우선순위:
1. funnel / event parity
2. redirect 포함 end-to-end QA
3. SEO / release / rollback workflow 보강

### Phase 4. review-needed 영역 확정
목표:
- P2/P3 family를 redirect / retire / keep 중 하나로 정리

## 5. 현재 판단

latest `origin/main` `da4497e` 기준 현재 판단은 다음과 같습니다.

- Solutions는 더 이상 최대 공백이 아닙니다.
- Demo도 더 이상 current-main route 공백 family가 아닙니다.
- `corp-web-v2`는 public canonical surface 측면에서 분명히 진전했습니다.
- 하지만 아직 whole-site replacement readiness는 아닙니다.

지금 기준 핵심 blocker는 다음 네 가지입니다.
- Search 부재
- permalink / redirect continuity 미완
- analytics / observability parity 미완
- stage/public E2E 검증 부족

따라서 다음 milestone은 여전히 domain cutover가 아니라
`latest-main 기준 P0 content + function parity closure`입니다.

## 6. 함께 읽을 문서

- [[Solutions-Migration-Plan]]
  - latest main에 이미 반영된 Solutions migration 결과와 후속 QA 과제
- [[Search-Migration-Plan]]
  - `/search` capability 구현 계획
- [[Permalink-and-Redirect-Exact-Mapping-Plan]]
  - exact redirect 실행 계획
- [[404-Prevention-Redirect-Rules]]
  - cutover 전에 필요한 redirect / 404 방지 규칙
- [[querypie-com-Content-Migration-Comparison-Table]]
  - latest-main 기준 콘텐츠 허브 요약
- [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- [[querypie-com-Legal-Content-Migration-Comparison-Table]]

## 진행 상태

이번 재작성에서 반영한 것:
- 기준 commit을 `da4497e`로 갱신
- Solutions 미구현 전제 제거
- Demo current-main mismatch 전제 제거
- current canonical blockers를 Search / redirect continuity / analytics parity / E2E 검증 중심으로 재정렬
- latest main에 실제 존재하는 route family와 content count를 근거로 서술 교체

다음 큰 단계:
- Search 구현 tracking 연결
- exact redirect row table 실제 작성
- Documentation continuity gap 정리
- stage/public E2E 검증 결과 연결
