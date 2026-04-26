# querypie.com 기존 웹사이트 vs corp-web-v2 콘텐츠 비교 테이블

최종 업데이트: 2026-04-26

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `da4497e9d5fb27031985794d88458636dbe0eb0f`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

## 문서 목적

- 기능 구현 방식보다 먼저 legacy `querypie.com` public 콘텐츠가 latest `corp-web-v2` main 기준으로 어디까지 대응되는지 hub 관점에서 정리합니다.
- `새 웹사이트 path link`는 latest `origin/main` 코드에 실제로 존재하는 non-legacy public route family를 우선 기준으로 적었습니다. `/features/**`는 legacy 참고 경로로만 다룹니다.
- row-level 세부 비교는 split 문서에서 계속 관리하되, 이 허브 문서는 “latest main current state”를 우선 설명합니다.

## 이번 재작성의 핵심

이전 허브 문서는 다음 두 전제를 일부 포함하고 있었습니다.
- Solutions는 아직 placeholder 성격이다.
- Demo는 ACP만 canonical route가 main에 들어와 있고, 나머지 category는 current-main에서 직접 확인되지 않는다.

latest `origin/main` `da4497e` 기준으로는 둘 다 더 이상 맞지 않습니다.

현재 main에서 확인되는 핵심 변화:
- `src/app/[locale]/solutions/[[...slug]]/page.tsx` 존재
- `src/app/[locale]/demo/acp/[id]/[[...rest]]/page.tsx` 존재
- `src/app/[locale]/demo/aip/[id]/[[...rest]]/page.tsx` 존재
- `src/app/[locale]/demo/use-cases/[id]/[[...rest]]/page.tsx` 존재
- `src/app/[locale]/webinars/[id]/[[...rest]]/page.tsx` 존재

즉, latest main 기준 허브 해석은 다음처럼 바뀝니다.
- `Solutions`는 전용 `/solutions/**` route 위에서 MDX 기반 콘텐츠를 렌더링하는 이관 완료 family입니다.
- `Demo`도 네 category 모두 canonical detail route family가 main에 존재합니다.
- 남은 핵심 공백은 Search, redirect/permalink continuity, 일부 documentation row 정리 쪽입니다.

## 범위와 해석 기준

- 대상은 public website 콘텐츠입니다.
- `internal/**`, `sales-deck/**` 계열은 이번 public 콘텐츠 비교 범위에서 제외합니다.
- locale별 개별 경로를 모두 나열하지 않고 대표 canonical 경로를 적습니다.
- Demo / Blog / White Paper / Legal은 split 문서를 supporting detail로 유지합니다.
- `/features/**`는 legacy 경로로 간주하며, 별도 public URI가 없는 경우 구현 완료로 세지 않습니다.
- 이 허브 문서는 latest main 기준 family-level current state와 대표 row를 우선 정리합니다.

## latest main verified 요약

현재 직접 확인한 family-level 기준:
- core/static 대표 public page surface(legacy `/features/**` 제외): `6`
- demo canonical detail entry: `82`
  - ACP `26`
  - AIP `1`
  - Use Cases `29`
  - Webinars `26`
- blog MDX detail id: `27`
- white paper MDX detail id: `29`
- solutions canonical page: `11`
- privacy policy HTML versions: EN `17`, KO `17`
- current-main public Search route: 없음

supporting split pages:
- [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- [[querypie-com-Legal-Content-Migration-Comparison-Table]]
- 이관 형식 기준/장단점 정리: [[querypie-com-Content-Migration-Type-Strategy]]

## 이관 형식 분류 기준

- `정적 페이지`: index/listing, 검색, 폼, CTA 조합, 전용 레이아웃/상호작용이 핵심인 페이지
- `MDX`: 본문 중심의 detail/article/document 성격이 강하고 공통 renderer/컴포넌트로 안정적으로 소화 가능한 콘텐츠
- redirect, download alias, locale fallback은 별도 제3의 형식으로 세지 않고 원본 본문이 속한 형식에 포함합니다.
- latest main 기준 `Solutions`와 `Demo detail`은 모두 file-based MDX content를 canonical route에서 렌더링하므로 이 문서에서는 `MDX`로 분류합니다.

## 1. 핵심 / 정적 콘텐츠

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 추천 이관 유형 | 메모 노트 |
| --- | --- | --- | --- | --- |
| Home | [/](https://www.querypie.com/) | [/](https://stage-v2.querypie.com/) | 정적 페이지 | 홈페이지. ko/ja locale 변형은 locale prefix 기준으로 제공됩니다. |
| company > about us | [/company/about-us](https://www.querypie.com/company/about-us) | [/company/about-us](https://stage-v2.querypie.com/company/about-us) | 정적 페이지 | 회사 정보 정적 페이지. ko/ja locale 변형이 존재합니다. |
| company > certifications | [/company/certifications](https://www.querypie.com/company/certifications) | [/company/certifications](https://stage-v2.querypie.com/company/certifications) | 정적 페이지 | 회사 정보 정적 페이지. ko/ja locale 변형이 존재합니다. |
| company > contact us | [/company/contact-us](https://www.querypie.com/company/contact-us) | [/company/contact-us](https://stage-v2.querypie.com/company/contact-us) | 정적 페이지 | 회사 정보 정적 페이지. ko/ja locale 변형이 존재합니다. |
| company > news | [/company/news](https://www.querypie.com/company/news) | [/company/news](https://stage-v2.querypie.com/company/news) | 정적 페이지 | 회사 정보 정적 페이지. news detail route도 current-main에 존재합니다. |
| features > demo | [/features/demo](https://www.querypie.com/features/demo) | — | 정적 페이지 | stage/current-main에서 보이는 `/features/demo`는 legacy 목록 경로입니다. 별도 non-legacy demo list URI가 아직 없어 구현 완료로 세지 않습니다. |
| features > documentation | [/features/documentation](https://www.querypie.com/features/documentation) | — | 정적 페이지 | stage/current-main에서 보이는 `/features/documentation`는 legacy 목록 경로입니다. 별도 non-legacy documentation list URI가 아직 없어 구현 완료로 세지 않습니다. |
| plans | [/plans](https://www.querypie.com/plans) | [/plans](https://stage-v2.querypie.com/plans) | 정적 페이지 | Plans 정적 페이지. ko/ja locale 변형이 존재합니다. |

## 2. Demo 콘텐츠

latest main 기준 canonical detail route family:
- `/demo/acp/:id/:slug`
- `/demo/aip/:id/:slug`
- `/demo/use-cases/:id/:slug`
- `/webinars/:id/:slug`

확인된 current-main detail entry 수:
- ACP `26`
- AIP `1`
- Use Cases `29`
- Webinars `26`
- 합계 `82`

허브 해석:
- Demo는 더 이상 “ACP만 short route 구현” 상태가 아닙니다.
- 네 category 모두 current-main canonical detail route가 존재합니다.
- supporting row-level 문서: [[querypie-com-Demo-Content-Migration-Comparison-Table]]

## 3. Documentation 콘텐츠

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 추천 이관 유형 | 메모 노트 |
| --- | --- | --- | --- | --- |
| features > documentation > acp introduction download | [/features/documentation/acp-introduction-download](https://www.querypie.com/features/documentation/acp-introduction-download) | — | MDX | latest main 기준으로도 대응 public detail route를 찾지 못했습니다. |
| features > documentation > aip introduction download | [/features/documentation/aip-introduction-download](https://www.querypie.com/features/documentation/aip-introduction-download) | — | MDX | current-main에서 보이는 경로는 legacy `/features/**` 뿐입니다. 별도 non-legacy public URI가 없어 아직 구현 완료로 보지 않습니다. |
| features > documentation > glossary items | [/features/documentation/glossary-items](https://www.querypie.com/features/documentation/glossary-items) | — | MDX | current-main에서 보이는 경로는 legacy `/features/**` 뿐입니다. 별도 non-legacy public URI가 없어 아직 구현 완료로 보지 않습니다. |
| features > documentation > querypie install guide | [/features/documentation/querypie-install-guide](https://www.querypie.com/features/documentation/querypie-install-guide) | — | MDX | current-main에서 보이는 경로는 legacy `/features/**` 뿐입니다. 별도 non-legacy public URI가 없어 아직 구현 완료로 보지 않습니다. |

## 4. Blog 콘텐츠

- current-main route 근거: `src/app/[locale]/blog/[id]/[[...rest]]/page.tsx`
- current-main file-based content 근거: `src/content/mdx/blog/**`
- 확인된 current-main detail id 수: `27`
- split row-level 문서: [[querypie-com-Blog-Content-Migration-Comparison-Table]]

## 5. White Paper 콘텐츠

- current-main route 근거: `src/app/[locale]/white-paper/[id]/[[...rest]]/page.tsx`
- current-main file-based content 근거: `src/content/mdx/white-paper/**`
- 확인된 current-main detail id 수: `29`
- split row-level 문서: [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]

## 6. Solutions 콘텐츠

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 추천 이관 유형 | 메모 노트 |
| --- | --- | --- | --- | --- |
| solutions > acp | [/solutions/acp](https://www.querypie.com/solutions/acp) | [/solutions/acp](https://stage-v2.querypie.com/solutions/acp) | MDX | latest main에서 `src/content/solutions/acp/**` + `/solutions/acp` route로 이관되었습니다. |
| solutions > acp > database access controller | [/solutions/acp/database-access-controller](https://www.querypie.com/solutions/acp/database-access-controller) | [/solutions/acp/database-access-controller](https://stage-v2.querypie.com/solutions/acp/database-access-controller) | MDX | `src/content/solutions/acp/database-access-controller/**` 기반 MDX 렌더링입니다. |
| solutions > acp > integrations | [/solutions/acp/integrations](https://www.querypie.com/solutions/acp/integrations) | [/solutions/acp/integrations](https://stage-v2.querypie.com/solutions/acp/integrations) | MDX | `src/content/solutions/acp/integrations/**` 기반 MDX 렌더링입니다. |
| solutions > acp > kubernetes access controller | [/solutions/acp/kubernetes-access-controller](https://www.querypie.com/solutions/acp/kubernetes-access-controller) | [/solutions/acp/kubernetes-access-controller](https://stage-v2.querypie.com/solutions/acp/kubernetes-access-controller) | MDX | `src/content/solutions/acp/kubernetes-access-controller/**` 기반 MDX 렌더링입니다. |
| solutions > acp > system access controller | [/solutions/acp/system-access-controller](https://www.querypie.com/solutions/acp/system-access-controller) | [/solutions/acp/system-access-controller](https://stage-v2.querypie.com/solutions/acp/system-access-controller) | MDX | `src/content/solutions/acp/system-access-controller/**` 기반 MDX 렌더링입니다. |
| solutions > acp > web access controller | [/solutions/acp/web-access-controller](https://www.querypie.com/solutions/acp/web-access-controller) | [/solutions/acp/web-access-controller](https://stage-v2.querypie.com/solutions/acp/web-access-controller) | MDX | `src/content/solutions/acp/web-access-controller/**` 기반 MDX 렌더링입니다. |
| solutions > aip | [/solutions/aip](https://www.querypie.com/solutions/aip) | [/solutions/aip](https://stage-v2.querypie.com/solutions/aip) | MDX | latest main에서 `src/content/solutions/aip/**` + `/solutions/aip` route로 이관되었습니다. |
| solutions > aip > fde services | [/solutions/aip/fde-services](https://www.querypie.com/solutions/aip/fde-services) | [/solutions/aip/fde-services](https://stage-v2.querypie.com/solutions/aip/fde-services) | MDX | `src/content/solutions/aip/fde-services/**` 기반 MDX 렌더링입니다. |
| solutions > aip > integrations | [/solutions/aip/integrations](https://www.querypie.com/solutions/aip/integrations) | [/solutions/aip/integrations](https://stage-v2.querypie.com/solutions/aip/integrations) | MDX | `src/content/solutions/aip/integrations/**` 기반 MDX 렌더링입니다. |
| solutions > aip > mcp gateway | [/solutions/aip/mcp-gateway](https://www.querypie.com/solutions/aip/mcp-gateway) | [/solutions/aip/mcp-gateway](https://stage-v2.querypie.com/solutions/aip/mcp-gateway) | MDX | `src/content/solutions/aip/mcp-gateway/**` 기반 MDX 렌더링입니다. |
| solutions > aip > usage based llm | [/solutions/aip/usage-based-llm](https://www.querypie.com/solutions/aip/usage-based-llm) | [/solutions/aip/usage-based-llm](https://stage-v2.querypie.com/solutions/aip/usage-based-llm) | MDX | `src/content/solutions/aip/usage-based-llm/**` 기반 MDX 렌더링입니다. |

## 7. Search / Community License

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 추천 이관 유형 | 메모 노트 |
| --- | --- | --- | --- | --- |
| querypie > license > community > apply | [/querypie/license/community/apply](https://www.querypie.com/querypie/license/community/apply) | [/community-license](https://stage-v2.querypie.com/community-license) | 정적 페이지 | legacy apply 경로 대신 community-license landing 경로로 재구성되었습니다. |
| search | [/search](https://www.querypie.com/search) | — | 정적 페이지 | legacy search 페이지. latest main 기준 대응 public route가 아직 없습니다. |

## 8. Legal 콘텐츠

- current-main public route surface:
  - `/privacy-policy`
  - `/privacy-policy/[version]`
  - `/terms-of-service`
  - `/eula`
  - `/cookie-preference`
- 확인된 source 상태:
  - privacy policy EN versions `17`
  - privacy policy KO versions `17`
  - JA는 EN fallback 성격으로 해석
- split row-level 문서: [[querypie-com-Legal-Content-Migration-Comparison-Table]]

## 결론

latest `origin/main` 기준으로 가장 큰 변화는 다음 두 가지입니다.
- `Solutions`가 더 이상 공백 영역이 아니라는 점
- `Demo` 네 category의 canonical detail route가 모두 main에 존재한다는 점

현재 main의 public 콘텐츠 관점에서 남은 대표 미대응 항목은 주로 아래에 집중됩니다.
- legacy search route
- 일반 documentation family의 non-legacy public URI 부재
- demo list family의 non-legacy public URI 부재
- blog / white-paper / demo / solutions의 legacy permalink continuity

반대로 core/static(legacy `/features/**` 제외), demo canonical detail routes, solutions, legal route family는 latest main 기준으로 확실히 전진한 상태입니다.
