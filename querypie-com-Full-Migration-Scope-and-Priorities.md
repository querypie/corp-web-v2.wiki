# querypie.com 전체 이관 범위와 우선순위

최종 업데이트: 2026-04-25

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `ce3007a72dab1e259cd8d6d62f1a7178506aac29`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

## 목표 정의

이 문서는 `corp-web-v2` 이관 작업의 기본 목표를 다시 정의합니다.

### 최우선 목표

현재 `querypie.com`에서 제공 중인 모든 페이지, 콘텐츠, 사용자 기능을 기본적으로 `corp-web-v2`로 옮깁니다.

즉, 기본 원칙은 다음과 같습니다.
- 일단 모두 이관 대상으로 본다.
- 선제적으로 기능을 빼거나 페이지를 없애지 않는다.
- 제외/폐기는 inventory를 만든 뒤 사용자 리뷰를 통해 판단한다.

## corp-web-v2의 핵심 개선 축

`corp-web-v2`는 기존 사이트를 두 가지 측면에서 개선하는 프로젝트입니다.

1. 레포지토리 통합 및 운영 효율 개선
- `corp-web-app` + `corp-web-contents`로 분리된 구조를 하나의 애플리케이션/레포지토리로 통합
- 기능 개발, 유지보수, 운영 효율 향상
- 콘텐츠 관리와 배포 관리 단순화

2. 디자인 개편 적용
- 새로운 디자인 시스템과 시각 개편 반영
- 정보구조와 UI를 개선하되, 기존 공개 범위를 잃지 않음

중요한 점은, 이 두 가지를 제외한 나머지 영역에서는 “축소”가 아니라 “전체 이관”이 기본 방향이라는 점입니다.

## 이 문서의 핵심 판단

이관 작업은 “작은 새 마케팅 사이트를 만드는 일”이 아닙니다.

이관 작업은 다음으로 이해해야 합니다.
- 현재 `querypie.com`의 전체 public surface를 `corp-web-v2` 안으로 재구축한다.
- 그 위에 레포 통합 효과와 디자인 개편 효과를 얹는다.

이렇게 해석해야 현재 production 트래픽, 검색 유입, 오래된 permalink, conversion flow를 모두 책임질 수 있습니다.

## 현재 이관 범위로 봐야 하는 public surface

## A. 핵심 기업/마케팅 페이지

- 홈
- 요금제 / 가격
- 회사 소개
- 인증
- 문의하기
- 뉴스 목록 / 상세
- 법무 페이지
  - 개인정보처리방침
  - 이용약관
  - EULA
  - 쿠키 설정

## B. Demo / Documentation 계열

- `/features/demo` 목록/상세
- `/features/documentation` 목록/상세
- 다운로드 / gated lead form
- white paper
- blog
- manuals / glossary / introduction 계열
- webinar 계열

## C. Solutions / 제품 설명 계열

현재 `corp-web-v2`에서 가장 큰 gap으로 보이는 영역입니다.

- `/solutions/aip`
- `/solutions/acp`
- solution detail pages
  - ACP access controller 계열
  - AIP integration / MCP / usage-based 계열
  - FDE / FDES 관련 public pages
- legacy product / platform / security alias 경로들

## D. Search / 발견성 관련 surface

- `/search`
- public search UX
- legacy list/category landing pages 중 탐색 UX의 일부인 것들

## E. 역사적 permalink / legacy article entry point

이 영역은 단순 redirect 정리 정도가 아니라 실제 migration scope로 봐야 합니다.

- legacy blog article URL
- legacy whitepaper URL
- legacy resources/learn URL
- legacy demo/documentation article URL
- 외부 링크, 검색 결과, 북마크에 남아 있는 historical alias

## F. Production에서 이미 사용 중인 public redirect surface

- `chat/publication` 계열
- 예전 article permalink 패턴
- locale prefix가 붙은 legacy route
- category/list alias 경로

## G. Conversion / lead capture 기능

- contact-us form
- content lead/download form
- demo request flow
- community license apply flow
- 파일 다운로드 / gated delivery flow

## H. Tracking / analytics / 운영 관측 기능

페이지는 아니지만 기능 대체 범주에 포함해야 합니다.

- GA / gtag 동작
- CTA / form / download event tracking
- 필요한 마케팅/퍼널 추적
- production 이슈 관측을 위한 운영 로그/관측 체계

## 현재 corp-web-v2가 상대적으로 잘 갖춘 영역

latest main 기준으로 이미 기반이 좋은 영역은 다음과 같습니다.

- home
- plans
- company family
  - about us
  - certifications
  - contact us
  - news
- demo list/detail/download
- documentation list/detail/download
- blog route family
- white-paper route family
- legal pages
- community-license route / API
- demo/documentation/news용 authored content + admin CMS
- 통합된 단일 애플리케이션 구조

즉, foundation은 상당히 잘 만들어져 있습니다.

## 현재 목표 기준에서 큰 gap

## 1. Solutions parity 부족

현재 `corp-web-v2` 네비게이션은 Solutions를 실제 페이지 대신 placeholder로 연결합니다.
- `/aip-not-found`
- `/acp-not-found`
- `/fdes-not-found`

새 목표 기준에서는 이 영역은 “나중에 해도 되는 기능”이 아니라 top-tier blocker입니다.

## 2. Search parity 부족

legacy에는 public search가 존재합니다.
현재 `corp-web-v2`에는 real public `/search` route가 없습니다.

## 3. Historical permalink continuity 부족

production 404 샘플과 검색 유입을 보면, 예전 blog/whitepaper/resources/learn/chat-publication URL이 아직 의미 있는 surface입니다.

즉, “새 디자인 페이지 몇 개 구현”만으로는 replacement가 되지 않습니다.

## 4. Tracking / analytics parity 부족

legacy `corp-web-app`에는 GA/gtag, Hotjar, search integration, reporting 관련 구조가 존재합니다.
현재 `corp-web-v2`는 여기가 충분히 복원되지 않았습니다.

## 5. 전체 콘텐츠 타입 / 운영 workflow 완결성 부족

full replacement라면 결국 `corp-web-v2`는 현재 public surface를 운영 가능한 상태까지 가져가야 합니다.
즉,
- 모든 still-relevant content family
- 그 콘텐츠를 관리/릴리즈하는 workflow
를 함께 가져가야 합니다.

## 우선순위 bucket

이 bucket은 삭제 결정을 위한 것이 아니라 migration planning을 위한 것입니다.
낮은 bucket에 있다고 해서 자동 제외를 뜻하지 않습니다.

## P0 — full replacement를 위해 반드시 이관해야 하는 영역

### Public page / route family
- home
- plans / pricing
- company/about-us
- company/certifications
- company/contact-us
- company/news / detail
- legal pages
- features/demo list / detail / download
- features/documentation list / detail / download
- blog article / landing behavior
- whitepaper article / landing behavior
- solutions/aip family
- solutions/acp family
- 핵심 FDE/FDES public pages 또는 명확한 대체 경로
- search page / public search UX

### User-facing 기능
- contact-us submit
- content lead/download submit
- community-license apply
- demo CTA / request flow
- file / gated download delivery

### Migration support work
- legacy permalink mapping
- old URL redirect matrix
- locale-preserving redirect
- production-grade analytics parity
- top landing page 중심 SEO continuity

## P1 — 강하게 권장되지만, P0 직후 단계적으로 진행 가능

- CMS 타입 커버리지 확대
- SEO server persistence
- stage -> production release workflow
- 콘텐츠 운영 가이드
- 디자인 시스템 정리
- placeholder IA 제거
- route/redirect 자동 테스트 강화
- post-cutover 모니터링 체계 정비

## P2 — 사용자 리뷰가 필요한 영역

이 항목들은 자동 제외하면 안 되고, inventory를 만든 뒤 사용자와 함께 판정해야 합니다.

- legacy wiki / docs public surface
- `resources/discover/*`, `resources/learn/*` 세부 family
- archive / author / tag / AMP 같은 historical artifact
- old product/platform/security alias
- 외부 링크가 아직 사용 중일 수 있는 public asset path

## P3 — 제외 가능성이 높지만 리뷰 후 확정해야 하는 영역

- scanner / probe path
  - `.php`, `xmlrpc`, dotfile, phpinfo 계열
- malformed JavaScript pseudo-URL
- 분명한 garbage path / hostile traffic path
- 명백히 internal/debug residue인 경로

권장 처리:
- real page로 이관하지 않음
- 404/410 유지
- homepage나 product page로 redirect하지 않음

## 초기 분류 요약

| 영역 | 현재 권장 분류 | 이유 |
|---|---|---|
| Home / Plans / Company / Legal | 반드시 이관 | 핵심 public surface |
| Demo / Documentation | 반드시 이관 | 핵심 콘텐츠 / 전환 surface |
| Blog / Whitepaper | 반드시 이관 | 검색 / 장기 유입 가치 |
| Solutions AIP / ACP / FDES | 반드시 이관 | 현재 v2의 가장 큰 parity gap |
| Search | 반드시 이관 | legacy public capability |
| Contact / Download / Community License | 반드시 이관 | 핵심 전환 기능 |
| Legacy permalink / redirect | 반드시 이관 | 트래픽/SEO 손실 방지 |
| Analytics / event tracking | 반드시 이관 | 기능 대체 범주 |
| CMS release workflow | 강하게 권장 | 운영 완결성 |
| Legacy wiki/docs surface | 리뷰 필요 | 이관/redirect/폐기 판단 필요 |
| archive/author/tag/AMP | 리뷰 필요 | SEO/외부 링크 가치 가능성 |
| scanner/probe path | 제외 가능성 높음 | 실제 public content 아님 |
| malformed path | 제외 가능성 높음 | 유저 가치 없음 |

## 권장 실행 순서

1. 현재 `querypie.com` 전체 page/function inventory 작성
2. legacy route family를 owner/source repo 기준으로 정리
3. P0 parity 작업 수행
   - 특히 Solutions
   - Search
   - historical permalink continuity
4. tracking / analytics / conversion parity 정리
5. CMS / release workflow 정리
6. review-needed / likely-excludable 영역을 사용자와 검토

## 바로 이어서 필요한 문서

다음 위키 문서를 이어서 만드는 것이 좋습니다.

1. `querypie.com Page and Function Inventory`
2. `Solutions Migration Plan`
3. `Search Migration Plan`
4. `Legacy Permalink Mapping Plan`
5. `Tracking and Analytics Parity Checklist`

## 결론

지금부터의 migration 기본 정책은 다음과 같습니다.

- `corp-web-v2`는 `querypie.com` 전체 replacement target이다.
- 핵심 개선 축은 레포 통합과 디자인 개편이다.
- 그 외 영역은 기본적으로 “모두 옮긴다”가 원칙이다.
- 제외는 inventory 작성 후 사용자 리뷰로 결정한다.
- Solutions / Search / permalink / analytics parity는 모두 P0 관점으로 다뤄야 한다.
