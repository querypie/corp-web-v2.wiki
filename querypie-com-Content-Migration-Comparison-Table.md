# querypie.com 기존 웹사이트 vs corp-web-v2 콘텐츠 비교 테이블

최종 업데이트: 2026-04-26

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `51ad0a6656b675202ea09e20e5cb58bbb4f2f792`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

## 문서 목적

- 기능 구현 방식보다 먼저 **legacy `querypie.com` public 콘텐츠가 latest `corp-web-v2` main 기준으로 어디까지 대응되는지**를 inventory 관점에서 정리합니다.
- 표의 `새 웹사이트 path link`는 **latest `origin/main` 코드에 실제로 존재하는 public route**를 기준으로 적었습니다.
- 이 문서는 기존 public wiki 초안의 전제를 그대로 유지하지 않고, **latest main에서 더 이상 사실이 아닌 가정은 제거하고 다시 작성**했습니다.

## 이번 main 기준으로 달라진 핵심 사항

- 이전 문서에서 `Solutions` 영역은 “placeholder / not-found 성격만 존재”로 정리되어 있었지만, latest `origin/main`에서는 이 전제가 더 이상 맞지 않습니다.
- 현재 `corp-web-v2` main에는 다음 구현이 이미 들어와 있습니다.
  - route: `src/app/[locale]/solutions/[[...slug]]/page.tsx`
  - route mapping: `src/features/solutions/routes.ts`
  - content loader: `src/features/solutions/loader.ts`
  - content source: `src/content/solutions/**/content.mdx`, `meta.json`
- 즉, `Solutions`는 이제 미이관 영역이 아니라 **전용 `/solutions/**` route 위에서 MDX 본문을 렌더링하는 이관 완료 영역**으로 보는 것이 맞습니다.

## 범위와 해석 기준

- 대상은 public website 콘텐츠입니다.
- `internal/**`, `sales-deck/**` 계열은 이번 public 콘텐츠 비교 범위에서 제외했습니다.
- locale별 개별 경로를 모두 나열하지 않고 대표 경로를 적되, locale 특이사항은 메모에 남겼습니다.
- blog / white-paper는 `corp-web-v2`의 전용 MDX route인 `/blog/:id/...`, `/white-paper/:id/...` 기준으로 적었습니다.
- demo / documentation / legal의 세부 inventory는 별도 상세 문서에 분리되어 있으므로, 여기서는 메인 비교표와 요약 집계를 우선 유지합니다.

## 이관 형식 분류 기준

- `정적 페이지`: index/listing, 검색, 폼, CTA 조합, 전용 레이아웃/상호작용이 핵심인 페이지. 보통 `page.tsx`와 전용 컴포넌트 조합이 중심입니다.
- `MDX`: 본문 중심의 detail/article/document 성격이 강하고 공통 renderer/컴포넌트로 안정적으로 소화 가능한 콘텐츠.
- redirect, download alias, locale fallback은 별도 제3의 형식으로 세지 않고 원본 본문이 속한 형식에 포함합니다.
- latest main 기준으로는 `Solutions`도 `src/content/solutions/**` MDX를 전용 route에서 렌더링하므로, 이 문서에서는 `MDX`로 분류합니다.

## 최신 main 요약

- 총 비교 행 수: `210`
- 새 사이트 대응 경로 확인: `177`
- 아직 대응 경로 미확인: `33`
- 추천/현행 이관 유형 집계: `정적 페이지 11`, `MDX 199`
- 별도 상세 문서:
  - [[querypie-com-Demo-Content-Migration-Comparison-Table]]
  - [[querypie-com-Blog-Content-Migration-Comparison-Table]]
  - [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
  - [[querypie-com-Legal-Content-Migration-Comparison-Table]]
- 이관 형식 기준/장단점 정리: [[querypie-com-Content-Migration-Type-Strategy]]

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
- latest main 기준 메인 요약은 유지합니다: 총 `83`, 대응 확인 `56`, 미확인 `27`, 추천 이관 유형 `MDX 83`
- 현재 main에서 short canonical route가 실제로 구현된 것은 ACP 계열(`/demo/acp/:id/:slug`) 중심이며, 나머지 demo 계열은 여전히 분리 문서에서 route 상태를 따로 보는 편이 정확합니다.

## 3. Documentation 콘텐츠

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 추천 이관 유형 | 메모 노트 |
| --- | --- | --- | --- | --- |
| features > documentation > acp introduction download | [/features/documentation/acp-introduction-download](https://www.querypie.com/features/documentation/acp-introduction-download) | — | MDX | latest main 기준으로도 대응 public detail route를 찾지 못했습니다. |
| features > documentation > aip introduction download | [/features/documentation/aip-introduction-download](https://www.querypie.com/features/documentation/aip-introduction-download) | [/features/documentation/aip-introduction-download](https://www-v2.querypie.com/features/documentation/aip-introduction-download) | MDX | managed content(`introduction`)로 제공됩니다. |
| features > documentation > glossary items | [/features/documentation/glossary-items](https://www.querypie.com/features/documentation/glossary-items) | [/features/documentation/glossary-items](https://www-v2.querypie.com/features/documentation/glossary-items) | MDX | managed content(`glossary`)로 제공됩니다. |
| features > documentation > querypie install guide | [/features/documentation/querypie-install-guide](https://www.querypie.com/features/documentation/querypie-install-guide) | [/features/documentation/querypie-install-guide](https://www-v2.querypie.com/features/documentation/querypie-install-guide) | MDX | managed content(`manuals`)로 제공됩니다. |

## 4. Blog 콘텐츠

- 이 섹션은 별도 문서로 분리했습니다: [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- latest main 기준 메인 요약은 유지합니다: 총 `29`, 대응 확인 `27`, 미확인 `2`, 추천 이관 유형 `MDX 29`
- route 근거: `src/app/[locale]/blog/[id]/[[...rest]]/page.tsx`, `src/content/mdx/blog/**`

## 5. White Paper 콘텐츠

- 이 섹션은 별도 문서로 분리했습니다: [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- latest main 기준 메인 요약은 유지합니다: 총 `33`, 대응 확인 `31`, 미확인 `2`, 추천 이관 유형 `MDX 33`
- route 근거: `src/app/[locale]/white-paper/[id]/[[...rest]]/page.tsx`, `src/content/mdx/white-paper/**`

## 6. Solutions 콘텐츠

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 추천 이관 유형 | 메모 노트 |
| --- | --- | --- | --- | --- |
| solutions > acp | [/solutions/acp](https://www.querypie.com/solutions/acp) | [/solutions/acp](https://www-v2.querypie.com/solutions/acp) | MDX | latest main에서 `src/content/solutions/acp/**` + `/solutions/acp` route로 이관되었습니다. |
| solutions > acp > database access controller | [/solutions/acp/database-access-controller](https://www.querypie.com/solutions/acp/database-access-controller) | [/solutions/acp/database-access-controller](https://www-v2.querypie.com/solutions/acp/database-access-controller) | MDX | `src/content/solutions/acp/database-access-controller/**` 기반 MDX 렌더링입니다. |
| solutions > acp > integrations | [/solutions/acp/integrations](https://www.querypie.com/solutions/acp/integrations) | [/solutions/acp/integrations](https://www-v2.querypie.com/solutions/acp/integrations) | MDX | `src/content/solutions/acp/integrations/**` 기반 MDX 렌더링입니다. |
| solutions > acp > kubernetes access controller | [/solutions/acp/kubernetes-access-controller](https://www.querypie.com/solutions/acp/kubernetes-access-controller) | [/solutions/acp/kubernetes-access-controller](https://www-v2.querypie.com/solutions/acp/kubernetes-access-controller) | MDX | `src/content/solutions/acp/kubernetes-access-controller/**` 기반 MDX 렌더링입니다. |
| solutions > acp > system access controller | [/solutions/acp/system-access-controller](https://www.querypie.com/solutions/acp/system-access-controller) | [/solutions/acp/system-access-controller](https://www-v2.querypie.com/solutions/acp/system-access-controller) | MDX | `src/content/solutions/acp/system-access-controller/**` 기반 MDX 렌더링입니다. |
| solutions > acp > web access controller | [/solutions/acp/web-access-controller](https://www.querypie.com/solutions/acp/web-access-controller) | [/solutions/acp/web-access-controller](https://www-v2.querypie.com/solutions/acp/web-access-controller) | MDX | `src/content/solutions/acp/web-access-controller/**` 기반 MDX 렌더링입니다. |
| solutions > aip | [/solutions/aip](https://www.querypie.com/solutions/aip) | [/solutions/aip](https://www-v2.querypie.com/solutions/aip) | MDX | latest main에서 `src/content/solutions/aip/**` + `/solutions/aip` route로 이관되었습니다. |
| solutions > aip > fde services | [/solutions/aip/fde-services](https://www.querypie.com/solutions/aip/fde-services) | [/solutions/aip/fde-services](https://www-v2.querypie.com/solutions/aip/fde-services) | MDX | `src/content/solutions/aip/fde-services/**` 기반 MDX 렌더링입니다. |
| solutions > aip > integrations | [/solutions/aip/integrations](https://www.querypie.com/solutions/aip/integrations) | [/solutions/aip/integrations](https://www-v2.querypie.com/solutions/aip/integrations) | MDX | `src/content/solutions/aip/integrations/**` 기반 MDX 렌더링입니다. |
| solutions > aip > mcp gateway | [/solutions/aip/mcp-gateway](https://www.querypie.com/solutions/aip/mcp-gateway) | [/solutions/aip/mcp-gateway](https://www-v2.querypie.com/solutions/aip/mcp-gateway) | MDX | `src/content/solutions/aip/mcp-gateway/**` 기반 MDX 렌더링입니다. |
| solutions > aip > usage based llm | [/solutions/aip/usage-based-llm](https://www.querypie.com/solutions/aip/usage-based-llm) | [/solutions/aip/usage-based-llm](https://www-v2.querypie.com/solutions/aip/usage-based-llm) | MDX | `src/content/solutions/aip/usage-based-llm/**` 기반 MDX 렌더링입니다. |

## 7. Search / Community License

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 추천 이관 유형 | 메모 노트 |
| --- | --- | --- | --- | --- |
| querypie > license > community > apply | [/querypie/license/community/apply](https://www.querypie.com/querypie/license/community/apply) | [/community-license](https://www-v2.querypie.com/community-license) | 정적 페이지 | legacy apply 경로 대신 community-license landing 경로로 재구성되었습니다. |
| search | [/search](https://www.querypie.com/search) | — | 정적 페이지 | legacy search 페이지. latest main 기준 대응 public route가 아직 없습니다. |

## 8. Legal 콘텐츠

- 별도 상세 문서: [[querypie-com-Legal-Content-Migration-Comparison-Table]]
- latest main 기준 메인 요약:
  - 총 비교 행 수: `40`
  - 새 사이트 대응 경로 확인: `40`
  - 아직 대응 경로 미확인: `0`
  - 추천 이관 유형 집계: `정적 페이지 1`, `MDX 39`
  - `privacy policy en` 버전 문서: `17`
  - `privacy policy ko` 버전 문서: `18`
  - `terms of service` 언어별 문서: `3`
  - 기타 legal 정적 페이지: `2`

## 결론

- latest `origin/main` 기준으로 가장 큰 변화는 **Solutions가 더 이상 공백 영역이 아니라는 점**입니다.
- 현재 main의 public 콘텐츠 관점에서 남은 대표 미대응 항목은 주로 아래에 집중됩니다.
  - 일부 demo 계열 short canonical route 미완료분
  - 일부 documentation detail 미대응분
  - legacy search route
- 반대로 core/static, solutions, legal은 public inventory 기준으로 상당히 정리된 상태이며, blog / white-paper는 전용 MDX route 체계가 이미 잡혀 있습니다.
