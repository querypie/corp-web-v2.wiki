# querypie.com 기존 웹사이트 vs corp-web-v2 콘텐츠 비교 테이블

최종 업데이트: 2026-04-26

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `12bab42d798dcc7e499254f755aac06142a4c6f7`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

## 문서 목적

- 기능 측면이 아니라 먼저 **콘텐츠 측면**에서 legacy `querypie.com`과 `corp-web-v2`의 대응 관계를 비교합니다.
- 이 문서는 기존 웹사이트 기준 경로를 기준축으로 두고, 현재 `corp-web-v2`에서 대응되는 경로가 있는지 확인하기 위한 1차 inventory입니다.
- 표의 `새 웹사이트 path link`는 현재 확인 가능한 `corp-web-v2` public route 기준입니다. 아직 대응 경로가 없으면 `—`로 표시했습니다.

## 범위와 해석 기준

- 이 문서는 public website 콘텐츠를 우선 대상으로 합니다.
- `internal/**`, `sales-deck/**` 계열은 이번 1차 public 콘텐츠 비교에서는 제외했습니다.
- legacy의 다국어 경로가 모두 존재하더라도 표에는 우선 대표 경로(주로 기본/영문 경로)를 적고, locale 특이사항은 메모에 적었습니다.
- blog / white-paper는 `corp-web-v2`의 MDX 호환 경로(`/blog/:id/...`, `/white-paper/:id/...`)를 기준으로 표기했습니다.

## 이관 형식 분류 기준

- `정적 페이지`: index/listing, 검색, 폼, CTA 조합, 페이지별 전용 UX 컴포넌트가 중요한 경우에 사용합니다. 구현 단위는 `page.tsx`와 공용/전용 컴포넌트 조합입니다.
- `MDX`: 본문 중심의 detail/article/document 성격이 강하고, 재사용 가능한 공통 블록(이미지, 표, CTA, embed 등)으로 표현 가능한 경우에 사용합니다.
- download alias, redirect, locale fallback은 별도 제3의 콘텐츠 형식으로 보지 않고, 위 두 형식 중 원본 본문이 속한 형식을 따라갑니다.
- 이 기준으로 보면 legacy public 콘텐츠 전체는 두 형식만으로 이관 가능합니다. 다만 search, community-license 같은 기능성 페이지는 MDX가 아니라 정적 페이지 구현이 적합합니다.

## 1차 요약

- 총 비교 행 수: `210`
- 새 사이트 대응 경로 확인: `166`
- 아직 대응 경로 미확인: `44`
- 추천 이관 유형 집계: `정적 페이지 22`, `MDX 188`
- 이관 형식 판단 기준과 장단점은 별도 문서로 정리했습니다: [[querypie-com-Content-Migration-Type-Strategy]]
- 이번 개편으로 아래 3개 유형은 별도 상세 문서로 분리했습니다:
  - [[querypie-com-Demo-Content-Migration-Comparison-Table]]
  - [[querypie-com-Blog-Content-Migration-Comparison-Table]]
  - [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]

## 1. 핵심/정적 콘텐츠

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 추천 이관 유형 | 메모 노트 |
| --- | --- | --- | --- | --- |
| Home | [/](https://www.querypie.com/) | [/](https://www-v2.querypie.com/) | 정적 페이지 | 홈페이지. ko/ja locale 변형은 locale prefix 기준으로 제공됩니다. |
| company > about us | [/company/about-us](https://www.querypie.com/company/about-us) | [/company/about-us](https://www-v2.querypie.com/company/about-us) | 정적 페이지 | 회사 정보 정적 페이지. ko/ja locale 변형이 존재합니다. |
| company > certifications | [/company/certifications](https://www.querypie.com/company/certifications) | [/company/certifications](https://www-v2.querypie.com/company/certifications) | 정적 페이지 | 회사 정보 정적 페이지. ko/ja locale 변형이 존재합니다. |
| company > contact us | [/company/contact-us](https://www.querypie.com/company/contact-us) | [/company/contact-us](https://www-v2.querypie.com/company/contact-us) | 정적 페이지 | 회사 정보 정적 페이지. ko/ja locale 변형이 존재합니다. |
| company > news | [/company/news](https://www.querypie.com/company/news) | [/company/news](https://www-v2.querypie.com/company/news) | 정적 페이지 | 회사 정보 정적 페이지. ko/ja locale 변형이 존재합니다. |
| features > demo | [/features/demo](https://www.querypie.com/features/demo) | [/features/demo](https://www-v2.querypie.com/features/demo) | 정적 페이지 | Demo 목록 페이지. |
| features > documentation | [/features/documentation](https://www.querypie.com/features/documentation) | [/features/documentation](https://www-v2.querypie.com/features/documentation) | 정적 페이지 | Documentation 목록 페이지. |
| plans | [/plans](https://www.querypie.com/plans) | [/plans](https://www-v2.querypie.com/plans) | 정적 페이지 | Plans 정적 페이지. ko/ja locale 변형이 존재합니다. |

## 2. Demo 콘텐츠

- 이 섹션은 별도 문서로 분리했습니다: [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- 집계 요약: 총 `83`, 대응 확인 `56`, 미확인 `27`, 추천 이관 유형 `MDX 83`

## 3. Documentation 콘텐츠

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 추천 이관 유형 | 메모 노트 |
| --- | --- | --- | --- | --- |
| features > documentation > acp introduction download | [/features/documentation/acp-introduction-download](https://www.querypie.com/features/documentation/acp-introduction-download) | — | MDX | 현재 기준으로 v2 documentation detail 대응 항목을 찾지 못했습니다. |
| features > documentation > aip introduction download | [/features/documentation/aip-introduction-download](https://www.querypie.com/features/documentation/aip-introduction-download) | [/features/documentation/aip-introduction-download](https://www-v2.querypie.com/features/documentation/aip-introduction-download) | MDX | v2 documentation managed content(introduction)로 이관되었습니다. |
| features > documentation > glossary items | [/features/documentation/glossary-items](https://www.querypie.com/features/documentation/glossary-items) | [/features/documentation/glossary-items](https://www-v2.querypie.com/features/documentation/glossary-items) | MDX | v2 documentation managed content(glossary)로 이관되었습니다. |
| features > documentation > querypie install guide | [/features/documentation/querypie-install-guide](https://www.querypie.com/features/documentation/querypie-install-guide) | [/features/documentation/querypie-install-guide](https://www-v2.querypie.com/features/documentation/querypie-install-guide) | MDX | v2 documentation managed content(manuals)로 이관되었습니다. |

## 4. Blog 콘텐츠

- 이 섹션은 별도 문서로 분리했습니다: [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- 집계 요약: 총 `29`, 대응 확인 `27`, 미확인 `2`, 추천 이관 유형 `MDX 29`

## 5. White Paper 콘텐츠

- 이 섹션은 별도 문서로 분리했습니다: [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- 집계 요약: 총 `33`, 대응 확인 `31`, 미확인 `2`, 추천 이관 유형 `MDX 33`

## 6. Solutions 콘텐츠

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 추천 이관 유형 | 메모 노트 |
| --- | --- | --- | --- | --- |
| solutions > acp | [/solutions/acp](https://www.querypie.com/solutions/acp) | — | 정적 페이지 | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > acp > database access controller | [/solutions/acp/database-access-controller](https://www.querypie.com/solutions/acp/database-access-controller) | — | 정적 페이지 | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > acp > integrations | [/solutions/acp/integrations](https://www.querypie.com/solutions/acp/integrations) | — | 정적 페이지 | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > acp > kubernetes access controller | [/solutions/acp/kubernetes-access-controller](https://www.querypie.com/solutions/acp/kubernetes-access-controller) | — | 정적 페이지 | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > acp > system access controller | [/solutions/acp/system-access-controller](https://www.querypie.com/solutions/acp/system-access-controller) | — | 정적 페이지 | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > acp > web access controller | [/solutions/acp/web-access-controller](https://www.querypie.com/solutions/acp/web-access-controller) | — | 정적 페이지 | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > aip | [/solutions/aip](https://www.querypie.com/solutions/aip) | — | 정적 페이지 | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > aip > fde services | [/solutions/aip/fde-services](https://www.querypie.com/solutions/aip/fde-services) | — | 정적 페이지 | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > aip > integrations | [/solutions/aip/integrations](https://www.querypie.com/solutions/aip/integrations) | — | 정적 페이지 | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > aip > mcp gateway | [/solutions/aip/mcp-gateway](https://www.querypie.com/solutions/aip/mcp-gateway) | — | 정적 페이지 | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > aip > usage based llm | [/solutions/aip/usage-based-llm](https://www.querypie.com/solutions/aip/usage-based-llm) | — | 정적 페이지 | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |

## 7. Search / Community License

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 추천 이관 유형 | 메모 노트 |
| --- | --- | --- | --- | --- |
| querypie > license > community > apply | [/querypie/license/community/apply](https://www.querypie.com/querypie/license/community/apply) | [/community-license](https://www-v2.querypie.com/community-license) | 정적 페이지 | legacy apply 경로 대신 community-license landing 경로로 재구성되었습니다. |
| search | [/search](https://www.querypie.com/search) | — | 정적 페이지 | legacy search 페이지. corp-web-v2에 대응 public route가 아직 없습니다. |

## 8. Legal 콘텐츠

별도 상세 문서로 분리했습니다.

- [[querypie-com-Legal-Content-Migration-Comparison-Table]]

요약:

- 총 비교 행 수: `40`
- 새 사이트 대응 경로 확인: `40`
- 아직 대응 경로 미확인: `0`
- 추천 이관 유형 집계: `정적 페이지 1`, `MDX 39`
- `privacy policy en` 버전 문서: `17`
- `privacy policy ko` 버전 문서: `18`
- `terms of service` 언어별 문서: `3`
- 기타 legal 정적 페이지: `2`
