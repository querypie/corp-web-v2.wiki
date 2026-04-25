# querypie.com 이관 inventory 및 실행 계획

최종 업데이트: 2026-04-25

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `ce3007a72dab1e259cd8d6d62f1a7178506aac29`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

운영 근거:
- Google Search Console 상위 landing page (90일)
- legacy production `www.querypie.com`의 Vercel Runtime Log 404 샘플 (최근 24시간)

## 진행 상태

### 작업 원칙

이 문서는 큰 단계가 끝날 때마다 업데이트하여, 진행 상황과 다음 단계가 위키에서 바로 보이도록 유지합니다.

### 현재 단계 스냅샷 (2026-04-25)

완료된 항목:
- `querypie.com` 전체 replacement 목표 재정의
- legacy repo/content/function surface 점검
- 현재 `corp-web-v2` public surface 점검
- search / 404 운영 근거 반영
- 초기 migration bucket과 실행 계획 정리
- 별도 404 redirect 규칙 문서 작성

다음 주요 단계:
- `querypie.com` page/function inventory를 row-by-row로 정리
- family별 owner, v2 parity, review bucket까지 표로 정리

## 미션 정의

`corp-web-v2`는 현재 `querypie.com` 웹사이트의 전체 replacement target으로 취급해야 합니다.

이관 작업의 핵심 개선 축은 두 가지입니다.

1. `corp-web-app` + `corp-web-contents`로 분리된 구현을 하나의 codebase / 운영 구조로 통합
2. 디자인 개편 적용

이 두 가지를 제외한 나머지 영역에서는 기본 원칙을 다음처럼 둡니다.
- 기존 페이지와 기능은 기본적으로 이관한다.
- public surface를 임의로 줄이지 않는다.
- 제외 판단은 전체 기능 목록 작성 후 리뷰로 결정한다.

## 요약 판단

현재 상태는 다음과 같습니다.
- `corp-web-v2`는 이미 사이트의 상당 부분을 구현했고 기반도 좋다.
- 하지만 아직 `querypie.com` 전체 replacement로 보기에는 부족하다.
- 가장 큰 gap은 Solutions, Search, historical permalink continuity, tracking/observability parity다.
- 따라서 이 작업은 “작은 redesign 사이트”가 아니라 “whole-site parity program”으로 관리해야 한다.

실무적으로는:
- 다음 milestone은 domain cutover가 아니다.
- 다음 milestone은 full inventory 작성과 P0 parity closure다.

## 레거시 구현 범위 현황

## 1. `corp-web-contents` 기준 legacy content surface

latest main 기준으로 관찰된 대표 family 규모:

- Blog: `29`
- Community License: `1`
- Company: `4`
- Cookie Preference: `1`
- EULA: `1`
- Features Demo: `84`
- Features Documentation: `5`개의 root/category family + 다수 article detail
- Plans: `1`
- Privacy: `35`
- Search: `1`
- Solutions: `11`
- Terms: `3`
- White Paper: `33`
- 기타 legacy content structure: `128`

locale coverage:
- en: `315`
- ja: `258`
- ko: `206`

대표 solution path 예시:
- `pages/solutions/acp`
- `pages/solutions/acp/database-access-controller`
- `pages/solutions/acp/integrations`
- `pages/solutions/acp/kubernetes-access-controller`
- `pages/solutions/acp/system-access-controller`
- `pages/solutions/acp/web-access-controller`
- `pages/solutions/aip`
- `pages/solutions/aip/fde-services`
- `pages/solutions/aip/integrations`
- `pages/solutions/aip/mcp-gateway`
- `pages/solutions/aip/usage-based-llm`

search path 예시:
- `pages/search`

## 2. `corp-web-app` 기준 legacy app shell / utility surface

관찰된 route surface:
- page route 수: `17`
- API / route-handler 수: `18`

대표 page route:
- `/`
- `plans`
- `pricing`
- `ja/plans`
- `ko/plans`
- `en/plans`
- `ja/key-values`
- `en/platform/ai/aip/integrations`
- `ko/platform/ai/aip/integrations`
- catch-all page route `[...slug]`

대표 API/handler route:
- `api/search`
- `api/cron/daily-report`
- `api/websub`
- `chat/publication/[[...path]]`
- `docs/[[...path]]`
- `wiki/[[...path]]`
- `public/[...pathname]`
- `sitemap.xml`
- `aip/sitemap.xml`

package/dependency 기준으로 확인되는 non-page 기능 신호:
- `@google-analytics/data`
- `@hotjar/browser`
- `@vercel/blob`
- `googleapis`
- `rrweb`

해석:
- replacement는 단순 page parity만으로 끝나지 않는다.
- tracking, file/content handling, operational reporting, public utility surface도 scope에 포함된다.

## 현재 `corp-web-v2` 구현 범위

latest main에서 관찰된 public locale route:
- `/`
- `plans`
- `company/about-us`
- `company/certifications`
- `company/contact-us`
- `company/news`
- `company/news/[slug]`
- `features/demo`
- `features/demo/[slug]`
- `features/demo/[slug]/download`
- `features/documentation`
- `features/documentation/[slug]`
- `features/documentation/[slug]/download`
- `blog/[id]/[[...rest]]`
- `white-paper/[id]/[[...rest]]`
- `community-license`
- `privacy-policy`
- `privacy-policy/[version]`
- `terms-of-service`
- `eula`
- `cookie-preference`

placeholder 성격이 강한 route:
- `aip-not-found`
- `acp-not-found`
- `fdes-not-found`

public locale route count:
- `25`

## 트래픽 / 운영 근거로 본 중요 포인트

## 1. Search Console 상위 landing page

대표 landing page 예시:
- `/`
- `/ja`
- `/features/documentation`
- `/ja/company/about-us`
- `/solutions/aip`
- `/api-docs.html`
- 여러 `/chat/publication/*`

의미:
- 현재 검색 유입은 이미 구현된 `corp-web-v2` page만으로 설명되지 않는다.
- Solutions와 chat/publication continuity는 필수 범위다.

## 2. Legacy production 404 family

대표 404 샘플:
- `/ko/chat/publication/...`
- `/en/resources/learn/tutorials/kac-form-2`
- `/features/documentation/white-paper/form-7`
- `/features/documentation/white-paper/10-qp-devsecops-pipeline`
- `/features/documentation/white-paper`
- `/blog/querypie-the-data-governance-platform-becomes-okta-integration-network-partner-in-korea`
- `/en/company/bounty-program`
- `/blog/author/brant`
- `/resources/learn/tutorials`
- `/features/demo/webinars/form-1`
- `/ja/docs/ja/administrator-manual`
- `/blog/the-zero-trust-cybersecurity-model-explained`
- `/archives/tag/*`
- `/resources/learn/documentation/ai-hub-introduction-download`

의미:
- historical permalink와 legacy alias를 migration scope로 다뤄야 한다.
- 이걸 빼면 디자인 개편 후에도 search / 외부 링크 / 북마크 유입 손실이 계속된다.

## Migration bucket별 정리

아래 분류는 “삭제 판단”이 아니라 “migration planning”을 위한 분류입니다.

## P0 — 실제 replacement를 위해 반드시 이관해야 하는 영역

## 1. 핵심 기업 / 마케팅 surface

상태:
- `corp-web-v2`에 상당 부분 존재

범위:
- home
- plans / pricing
- company/about-us
- company/certifications
- company/contact-us
- company/news + detail
- privacy / terms / eula / cookie preference

남은 일:
- 최종 parity 검증
- legacy alias redirect 정리
- tracking parity 적용

## 2. Demo / Documentation 핵심 family

상태:
- 구조는 이미 있음
- legacy 대비 migration volume은 아직 완결되지 않음

범위:
- demo list/detail/download
- documentation list/detail/download
- gated/download flow
- introduction / glossary / manuals / webinar-related category

남은 일:
- 남은 content migration 완료
- category/list parity 검증
- lead/download flow parity 검증

## 3. Blog / Whitepaper family

상태:
- route family는 존재
- legacy permalink continuity는 아직 불완전
- production 404에서도 old blog/whitepaper URL 수요가 보임

남은 일:
- full article inventory mapping
- old slug -> new ID route redirect table
- whitepaper root/list fallback rule
- legacy blog asset/media continuity

## 4. Solutions family

상태:
- 가장 큰 blocker
- latest `corp-web-v2` main nav가 아직 placeholder page를 사용

legacy scope:
- ACP overview + 다수 access-controller page
- AIP overview + integrations + MCP/fde/usage-based page

남은 일:
- real `solutions/*` public page 구현
- page-by-page migration 또는 명시적 consolidation 설계
- product/platform/security alias redirect 도입

이 영역은 이제 “후순위 개선”이 아니라 P0 blocker입니다.

## 5. Search

상태:
- legacy public search 존재
- current `corp-web-v2`에 real public search route 없음

남은 일:
- search UX / backend replacement 방식 결정
- `/search` public capability 복원

## 6. Public permalink / alias continuity

상태:
- 미완
- production 404가 실제 수요를 보여줌

남은 일:
- high-value historical URL exact redirect map
- blog / whitepaper / resources/learn / news alias / chat publication / product alias fallback rules
- locale-preserving redirect

## 7. Conversion / lead capture 기능

상태:
- 부분 구현
- Community License는 구현됨
- 전체 funnel parity는 아직 검증/보완 필요

범위:
- contact-us
- content lead/download
- demo-related conversion flow
- community-license
- file delivery

남은 일:
- legacy behavior 대비 end-to-end parity 검증
- 필요한 downstream parity 정리
- event tracking parity 연결

## 8. Tracking / analytics / observability parity

상태:
- 미완

legacy에서 관찰되는 영역:
- GA/analytics
- Hotjar
- reporting 관련 Google integration
- search/docs/wiki/public utility route

남은 일:
- pageview parity
- CTA / form / download event parity
- minimum operational observability parity
- cutover 후 404/500 추적 체계

## P1 — P0와 함께 또는 직후 강하게 권장되는 영역

## 1. CMS / editorial ownership 완성

필요 항목:
- active public family 전반에 대한 content-type coverage
- 필요한 admin support
- authoring / operations guide
- content QA workflow

## 2. SEO persistence / release workflow

필요 항목:
- server-side SEO persistence
- stage -> production release flow
- rollback-safe content promotion process

## 3. 디자인 시스템 / IA 정리

필요 항목:
- full route coverage 위에서 visual normalization
- placeholder IA 제거
- phased migration 과정에서 생긴 temporary inconsistency 정리

## P2 — 사용자 리뷰가 필요한 영역

이 영역은 자동 제외하면 안 되고, inventory를 만든 뒤 사용자와 함께 판별해야 합니다.

### 1. Legacy docs/wiki/public utility surface

예시:
- `wiki/[[...path]]`
- `docs/[[...path]]`
- `docs/[locale]/sitemap.xml`
- `public/[...pathname]`
- `aip/sitemap.xml`

검토 질문:
- 이것도 `querypie.com` replacement 범위에 포함되는가?
- `corp-web-v2` 내부로 이관할지, 다른 시스템으로 분리할지, redirect만 둘지?

### 2. Historical archive structure

예시:
- `/blog/author/*`
- `/archives/tag/*`
- AMP variant
- older category/list alias

이 영역은 first-class UX로 유지할 필요는 없을 수 있지만, SEO / 외부 링크 가치는 남아 있을 수 있습니다.

### 3. Older discoverability structure

예시:
- `resources/discover/*`
- `resources/learn/*`
- older tutorials/manual category structure

가능한 처리 방식:
- 직접 migration
- 새 IA로 redirect
- 사용자 리뷰 후 retire

## P3 — 제외 가능성이 높지만 리뷰 후 확정해야 하는 영역

예시:
- scanner / probe URL (`.php`, `xmlrpc`, dotfile 등)
- malformed JavaScript pseudo-URL
- 명백한 garbage encoded path
- public value가 없는 hostile/request-noise path

권장 처리:
- real page로 migration하지 않음
- 404/410 유지
- homepage/product page로 redirect하지 않음

## Gap 분석 요약

### 현재 foundation이 좋은 영역
- home
- plans
- company family
- legal family
- demo family skeleton
- documentation family skeleton
- blog route family
- whitepaper route family
- community-license
- 통합된 repo/app 구조

### 가장 큰 blocker
1. Solutions family 부재
2. Search 부재
3. Legacy permalink continuity 미완
4. Tracking / analytics parity 미완
5. 전체 content migration closure 미완

## 권장 프로그램 구조

## Phase 0 — scope assumption 고정

목표:
- `querypie.com` 전체 replacement가 migration target임을 확정
- 기본값을 “모두 이관”으로 두기

산출물:
- 이 문서

## Phase 1 — canonical inventory 작성

목표:
- 리뷰 가능한 page/function inventory 작성

산출물:
- route family inventory
- page family inventory
- user-facing function inventory
- legacy alias/permalink inventory
- source owner mapping (`corp-web-app` / `corp-web-contents` / external)

권장 column:
- family
- legacy route/pattern
- source repo
- current production evidence
- current `corp-web-v2` status
- priority bucket
- review status
- note

## Phase 2 — P0 route / content parity closure

우선순위:
1. Solutions
2. Search
3. Blog/Whitepaper historical permalink
4. Resources/learn alias family
5. News/Company/Product alias
6. Remaining demo/documentation migration gap

## Phase 3 — P0 functional parity closure

우선순위:
1. contact/download/community-license flow validation
2. analytics/event parity
3. file/public-asset continuity
4. runtime 404/500 observability

## Phase 4 — editorial / release maturity

우선순위:
1. CMS coverage for remaining active family
2. SEO persistence
3. stage -> production release workflow
4. operations docs

## Phase 5 — review-needed / excludable 영역 사용자 검토

목표:
- 전체 inventory 위에서 review-needed / likely-excludable family를 사용자와 함께 확정

이 단계에서 family별로 결정:
- 그대로 이관
- redirect만 유지
- retire

## 바로 이어서 만들면 좋은 문서

1. `querypie.com Page and Function Inventory`
2. `Solutions Migration Plan`
3. `Search Migration Plan`
4. `Legacy Permalink Mapping Plan`
5. `Tracking and Analytics Parity Checklist`

## 결론

이제 migration은 `querypie.com` 전체 replacement program으로 관리해야 합니다.

즉,
- page/function 전체 범위를 먼저 닫는다.
- 레포 통합과 디자인 개편이 두 축이다.
- 제외는 inventory 작성 후 리뷰로 판단한다.
- unmigrated legacy family를 암묵적으로 optional로 취급하지 않는다.

이 관점이 현재 production surface와 사용자 요구사항에 가장 잘 맞습니다.
