# Solutions Migration Plan

최종 업데이트: 2026-04-26

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `da4497e9d5fb27031985794d88458636dbe0eb0f` (`da4497e` `feat: 남은 demo 콘텐츠를 MDX canonical route로 이관 (#41)`)
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

관련 문서:
- [[querypie-com-Migration-Inventory-and-Execution-Plan]]
- [[querypie-com-Content-Migration-Comparison-Table]]
- [[404-Prevention-Redirect-Rules]]
- [[Permalink-and-Redirect-Exact-Mapping-Plan]]

## 이번 재작성의 핵심

이 문서는 더 이상 “Solutions를 어떻게 새로 만들 것인가”를 설명하는 사전 계획 문서가 아닙니다.
latest `origin/main` 기준으로 Solutions canonical route와 file-based content migration은 이미 main에 반영되어 있습니다.

따라서 현재 이 문서의 목적은 두 가지입니다.
1. latest main에 실제 반영된 Solutions migration 결과를 기준선으로 정리
2. 아직 남아 있는 cutover 관점 후속 과제를 정리

가장 중요한 결론부터 적으면:
- Solutions는 더 이상 `corp-web-v2`의 최대 미구현 parity gap이 아닙니다.
- canonical `solutions/*` public route family가 latest main에 실제 존재합니다.
- navigation/footer의 placeholder 링크도 canonical Solutions 경로로 교체되어 있습니다.
- 남은 일은 “Solutions를 구현하는 것”보다 “이미 반영된 Solutions를 replacement 기준으로 검증하고 continuity를 닫는 것”에 가깝습니다.

## latest main에서 확인된 현재 상태

latest `origin/main` 기준으로 확인되는 사실:
- `src/app/[locale]/solutions/[[...slug]]/page.tsx`가 존재합니다.
- `src/features/solutions/routes.ts`에 legacy canonical scope `11`개가 모두 등록되어 있습니다.
- `src/constants/navigation.ts`는 `getSolutionHref()`를 사용해 GNB/footer Solutions 링크를 생성합니다.
- `src/content/solutions/**` 아래에 locale별 `content.mdx` / `meta.json` 세트가 존재합니다.
- `public/solutions/**` 아래에 route-aligned 자산이 존재합니다.

즉, 예전 계획 문서의 다음 진술은 latest main 기준으로 더 이상 맞지 않습니다.
- “실제 `solutions/*` public route는 아직 없다”
- “navigation이 여전히 placeholder route를 사용한다”
- “Solutions는 comparison table 기준 0 대응 상태다”

## 반영된 canonical scope

latest main의 canonical Solutions scope는 legacy public 기준 `11`개입니다.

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

## 구현 방식 요약

latest main의 Solutions migration은 “전부 bespoke static page로 개별 구현”보다,
하나의 canonical route 계층 위에 file-based MDX content를 올리는 방식으로 정리되어 있습니다.

### 1. canonical route entrypoint
- `src/app/[locale]/solutions/[[...slug]]/page.tsx`

역할:
- locale 검증
- slug → canonical solution entry lookup
- metadata 로드
- MDX source 로드
- solution 전용 MDX component layer로 렌더링

### 2. canonical route registry
- `src/features/solutions/routes.ts`

역할:
- `11`개 canonical solution entry 정의
- slug lookup
- locale-aware href 생성

### 3. 파일 기반 콘텐츠 로더
- `src/features/solutions/loader.ts`

역할:
- `src/content/solutions/**/<locale>/content.mdx`
- `src/content/solutions/**/<locale>/meta.json`
를 읽습니다.

중요한 구현 포인트:
- locale 파일이 없을 때만 `en` fallback
- `ENOENT`가 아닌 파일 시스템 오류는 그대로 throw

### 4. solution 전용 MDX component layer
- `src/features/solutions/mdxComponents.tsx`

역할:
- legacy Solutions MDX 블록을 `corp-web-v2` 렌더링 계층에 연결
- locale-aware internal link 처리
- integrations / category 성격 UI 흡수

### 5. route-aligned assets
- `public/solutions/aip/**`
- `public/solutions/acp/**`

## 콘텐츠 / locale 상태

latest main에서 확인한 결과:
- Solutions slug 수: `11`
- 각 slug마다 `en / ko / ja`의 `content.mdx + meta.json` 세트가 존재합니다.
- 총 `33`개 locale content 세트와 `33`개 meta 세트가 존재합니다.

즉, Solutions family는 latest main 기준으로
- canonical route
- locale content
- metadata
- 자산 경로
가 모두 한 번에 갖춰진 상태입니다.

이 때문에 loader fallback은 현재 “실제 locale gap을 메우는 임시 대책”이라기보다,
예외 상황에서 안정적으로 동작하게 만드는 방어 로직에 가깝습니다.

## navigation / IA 측면에서 달라진 점

latest main에서는 다음이 확인됩니다.
- GNB Solutions submenu가 canonical Solutions 페이지로 연결됩니다.
- Footer Solutions 링크도 canonical Solutions 페이지로 연결됩니다.
- placeholder `*-not-found`를 canonical target처럼 쓰는 구조는 current navigation source 기준 제거되었습니다.

이 의미는 큽니다.
- 이제 Solutions는 “없던 IA”가 아니라 “실제 public surface가 있는 family”입니다.
- whole-site replacement readiness 관점에서 Solutions는 신규 구현 항목이 아니라 검증/연속성 정리 항목으로 이동했습니다.

## 이 문서 기준 현재 판단

### 이미 완료된 것

1. canonical route 복원
- `11`개 canonical `solutions/*` 경로가 latest main에 존재합니다.

2. public content parity의 기본 골격 반영
- legacy Solutions 본문이 `src/content/solutions/**`로 이관되었습니다.
- locale별 metadata/body 파일이 존재합니다.
- route-aligned assets가 `public/solutions/**`로 정리되었습니다.

3. navigation placeholder 제거
- GNB / footer가 canonical Solutions 링크를 사용합니다.

4. Solutions family의 main-branch 기준 구현 blocker 해소
- 현재 남은 일은 “페이지를 만들기”보다 “만들어진 페이지를 cutover 기준으로 검증하기”입니다.

### 아직 남아 있는 것

1. legacy alias / redirect continuity
- canonical Solutions 페이지가 main에 있다고 해서, legacy `product/*`, `platform/*`, `security/*` 계열 alias까지 모두 정리된 것은 아닙니다.
- 이 부분은 redirect 계획 문서와 함께 계속 다뤄야 합니다.

2. stage / public E2E 검증
- latest main 코드상 route와 콘텐츠는 존재합니다.
- 하지만 실제 stage 동작, locale 전환, asset 로드, CTA 동작, 브라우저 렌더링 검증은 별도로 남아 있습니다.

3. metadata / internal-link / canonical 확인
- canonical/alternate 출력
- locale 간 연결
- 본문 내부 링크
- image / animation 자산 경로
를 실제 브라우저 기준으로 확인할 필요가 있습니다.

4. replacement-wide blocker와의 연결
- Solutions 자체는 큰 진전이 있었지만,
  `/search` 부재와 exact redirect matrix 부재는 여전히 별도 축입니다.

## 권장 후속 작업

### P0

1. Solutions stage 검증
- 대표 경로 smoke test
  - `/solutions/aip`
  - `/solutions/aip/fde-services`
  - `/solutions/acp`
  - `/solutions/acp/database-access-controller`
  - `/ko/solutions/acp`
  - `/ja/solutions/aip/integrations`
- locale 전환, asset 로드, 브라우저 오류 여부 확인

2. Solutions 관련 redirect exact mapping 정리
- legacy alias 중 실제 유입이 있는 경로를 canonical Solutions target으로 매핑
- `plans?acp` 같은 임시 fallback 성격이 남아 있는지 함께 재점검

3. metadata / internal-link continuity 검증
- canonical / alternate가 의도대로 출력되는지 확인
- 내부 cross-link 중 여전히 legacy path나 placeholder를 참조하는 곳이 없는지 확인

### P1

1. visual / content QA
- MDX로 이관된 Solutions가 실제 stakeholder-facing 품질 기준을 충족하는지 검토
- locale별 copy, 이미지 품질, animation/asset 경로 확인

2. split wiki 문서 sync
- hub 문서와 row-level 문서에서 Solutions를 더 이상 미구현 영역으로 설명하지 않도록 정렬

## whole-site replacement 관점에서의 의미

Solutions는 이전에는 “없어서 막히는 영역”이었습니다.
latest main 이후에는 성격이 바뀌었습니다.

이제 Solutions는:
- 구현 미완 blocker라기보다
- main에 merge된 parity 결과를 검증하고
- redirect / SEO / 운영 연속성으로 연결해야 하는 family입니다.

즉, Solutions 관련 우선순위는
- “새 페이지를 만들어라”에서
- “반영된 canonical Solutions를 cutover 기준으로 다듬어라”로 이동했습니다.

## 결론

latest `origin/main` 기준으로 Solutions migration의 1차 구현 목표는 사실상 달성되었습니다.

핵심 변화는 다음과 같습니다.
- canonical `solutions/*` route family 존재
- navigation/footer placeholder 제거
- legacy scope `11`개 페이지 이관
- locale별 content/meta 세트 완비
- route-aligned asset 정리

따라서 이 문서의 최신 결론은 다음 한 줄로 정리할 수 있습니다.

- Solutions는 더 이상 `corp-web-v2`의 최대 미구현 parity gap이 아니다.
- 남은 핵심 일은 Solutions “구현”보다 Solutions “검증과 연속성 정리”다.
