# Public Content URL Naming Convention

이 문서는 `corp-web-v2`의 public content URL naming 규칙을 정리한 기준 문서입니다.

이 문서의 목적은 다음 두 가지입니다.
- list page와 detail page의 canonical path 규칙을 고정한다.
- singular / plural 선택을 family별로 일관되게 정리한다.

## Source of truth

- Product repo: `querypie/corp-web-v2`
- Latest inspected main SHA: `e634bcfa51d10468bfd31b886d09ec16e264a372`
- Inspected on latest main:
  - `next.config.ts`
  - `src/app/[locale]/blog/[id]/[[...rest]]/page.tsx`
  - `src/app/[locale]/white-paper/[id]/[[...rest]]/page.tsx`
  - `src/app/[locale]/demo/acp/[id]/[[...rest]]/page.tsx`
  - `src/app/[locale]/features/demo/page.tsx`
  - `src/app/[locale]/features/documentation/page.tsx`
  - `src/app/[locale]/company/news/page.tsx`
  - `src/app/[locale]/company/news/[slug]/page.tsx`

## Scope

이 문서는 public marketing / content family의 canonical route naming rule을 다룹니다.

포함:
- blog
- white papers
- demo family (`acp`, `aip`, `use-cases`, `webinars`)
- news

비포함:
- admin route
- API route
- internal utility route
- product / solutions IA 전체 개편
- legacy compatibility redirect의 세부 매핑 표

## Core principles

### 1. List page와 detail page는 같은 prefix를 사용한다

이 문서의 가장 중요한 원칙입니다.

좋은 예:
- `/blog`
- `/blog/:id/:slug`

- `/white-papers`
- `/white-papers/:id/:slug`

- `/demo/use-cases`
- `/demo/use-cases/:id/:slug`

나쁜 예:
- `/white-papers`
- `/white-paper/:id/:slug`

- `/demo/use-cases`
- `/demo/use-case/:id/:slug`

### 2. Singular / plural은 영어 문법보다 업계 관용과 collection 의미를 우선한다

기계적으로 모두 singular 또는 모두 plural로 맞추지 않습니다.

기준:
- 업계에서 section name으로 굳은 경우: 관용을 따른다.
- collection 의미가 강한 경우: plural을 기본값으로 둔다.

예:
- `blog`는 singular-looking form이지만 industry convention상 `/blog`가 가장 자연스럽다.
- `white papers`, `use cases`, `webinars`는 collection meaning이 강하므로 plural이 더 자연스럽다.

### 3. Canonical family route와 legacy filter/list route를 구분한다

다음과 같은 기존 경로는 category filter 또는 transitional hub로 남을 수 있습니다.
- `/features/demo`
- `/features/documentation`

하지만 family별 canonical content route는 별도의 stable prefix를 가져야 합니다.

예:
- blog canonical family: `/blog`
- white paper canonical family: `/white-papers`
- demo use case canonical family: `/demo/use-cases`

### 4. Product abbreviation은 짧고 안정적인 segment를 유지한다

약어 family는 singular / plural 문제가 아니라 fixed segment의 안정성이 더 중요합니다.

예:
- `/demo/acp`
- `/demo/aip`

## Locale rule

Path examples in this document omit locale for readability.

실제 public path 규칙:
- default English는 bare path를 canonical로 사용한다.
- non-default locale은 locale prefix를 붙인다.

예:
- English blog list: `/blog`
- Korean blog list: `/ko/blog`
- Japanese white paper detail: `/ja/white-papers/16/next-step-mcp-pam`

## Canonical route table

| Family | Canonical list | Canonical detail | Naming rule | Notes |
| --- | --- | --- | --- | --- |
| Demo hub | `/demo` | — | recommended short section name | demo family의 target top-level hub |
| Demo ACP | `/demo/acp` | `/demo/acp/:id/:slug` | fixed product abbreviation | ACP demo family |
| Demo AIP | `/demo/aip` | `/demo/aip/:id/:slug` | fixed product abbreviation | AIP demo family |
| Demo use cases | `/demo/use-cases` | `/demo/use-cases/:id/:slug` | plural | collection meaning이 강함 |
| Demo webinars | `/demo/webinars` | `/demo/webinars/:id/:slug` | plural | event/content archive 성격 |
| Documentation transitional hub | `/features/documentation` | — | legacy/transitional hub | family별 canonical route와 구분 |
| Blog | `/blog` | `/blog/:id/:slug` | singular | industry convention상 `/blog` 권장 |
| White Papers | `/white-papers` | `/white-papers/:id/:slug` | plural | collection meaning이 강함 |
| News | `/company/news` | `/company/news/:slug` | plural-looking section name 유지 | company IA 아래에 위치 |

## Explicit decisions

### Blog

사용 규칙:
- list: `/blog`
- detail: `/blog/:id/:slug`

이유:
- major content sites에서 `/blog`가 가장 널리 쓰이는 canonical section name입니다.
- `/blogs`보다 `/blog`가 훨씬 자연스럽습니다.

### White Papers

사용 규칙:
- list: `/white-papers`
- detail: `/white-papers/:id/:slug`

이유:
- white paper는 개별 문서명일 때 singular이지만, public content collection으로는 plural이 자연스럽습니다.
- list/detail prefix를 동일하게 유지해야 합니다.

### Use Cases

사용 규칙:
- list: `/demo/use-cases`
- detail: `/demo/use-cases/:id/:slug`

이유:
- use case는 collection naming으로 plural이 자연스럽습니다.
- external examples에서도 `/use-cases`가 흔합니다.
- `/demo/use-case/:id/:slug`처럼 list와 detail의 noun form이 달라지는 구조는 피합니다.

### Webinars

사용 규칙:
- list: `/demo/webinars`
- detail: `/demo/webinars/:id/:slug`

이유:
- webinar archive / hub는 plural naming이 일반적입니다.
- Salesforce, Okta 등 주요 사이트도 plural webinar hub를 많이 사용합니다.

### ACP / AIP demos

사용 규칙:
- list: `/demo/acp`, `/demo/aip`
- detail: `/demo/acp/:id/:slug`, `/demo/aip/:id/:slug`

이유:
- acronym family는 singular/plural보다 short stable segment 유지가 더 중요합니다.
- product-family namespace가 명확합니다.

## Do / Don't

### Do
- `/blog` + `/blog/:id/:slug`
- `/white-papers` + `/white-papers/:id/:slug`
- `/demo/use-cases` + `/demo/use-cases/:id/:slug`
- `/demo/webinars` + `/demo/webinars/:id/:slug`
- `/demo/acp` + `/demo/acp/:id/:slug`
- `/demo/aip` + `/demo/aip/:id/:slug`

### Don't
- `/white-papers` + `/white-paper/:id/:slug`
- `/demo/use-cases` + `/demo/use-case/:id/:slug`
- `/demo/webinars` + `/demo/webinar/:id/:slug`
- `/blog` + `/blogs/:id/:slug`

## Relationship with legacy routes

이 naming convention은 canonical route naming 기준입니다.

따라서 아래 경로는 canonical target이 아니라 legacy / transitional entrypoint로 취급할 수 있습니다.
- `/features/demo`
- `/features/documentation`
- `?category=blogs`
- `?category=white-papers`
- `?category=use-cases`
- `?category=webinars`

권장 방향:
- family별 전용 list page가 생기면 그 페이지를 canonical list로 사용한다.
- legacy filter path는 필요 시 canonical route로 redirect하거나 보조 허브로 유지한다.

## ID and slug pattern

이 문서는 noun/prefix naming이 주제이므로 detail identifier 방식은 별도 layer로 봅니다.

현재 권장 detail shape:
- `/:family/:id/:slug`

이유:
- 기존 migration mapping과 1:1 대응이 쉽습니다.
- legacy exact redirect 설계가 단순해집니다.
- human-readable slug와 stable numeric identifier를 함께 유지할 수 있습니다.

단, 향후 완전 slug-only 구조로 전환하더라도 아래 원칙은 바뀌지 않습니다.
- list와 detail은 같은 family prefix를 사용해야 한다.
- family noun form은 이 문서의 canonical naming을 따른다.

## Practical implication for future work

새 public content family를 추가하거나 기존 family를 개편할 때는 아래 순서로 검토합니다.

1. 이 family가 section name으로 industry convention이 있는가?
2. collection meaning이 강한가?
3. list와 detail이 동일 prefix를 공유하는가?
4. legacy route와 canonical route가 명확히 구분되는가?
5. locale-prefixed path에서도 같은 규칙이 유지되는가?

## Summary

target canonical naming 기준은 다음과 같습니다.

- `/demo`
- `/demo/acp`
- `/demo/acp/:id/:slug`
- `/demo/aip`
- `/demo/aip/:id/:slug`
- `/demo/use-cases`
- `/demo/use-cases/:id/:slug`
- `/demo/webinars`
- `/demo/webinars/:id/:slug`
- `/blog`
- `/blog/:id/:slug`
- `/white-papers`
- `/white-papers/:id/:slug`
- `/company/news`
- `/company/news/:slug`

핵심 요약:
- list/detail prefix는 항상 동일
- `blog`는 singular
- `white-papers`, `use-cases`, `webinars`는 plural
- `acp`, `aip`는 acronym segment를 그대로 유지

## Current-code mismatch inventory on latest main

아래 표는 이 문서의 target canonical naming과 `e634bcfa51d10468bfd31b886d09ec16e264a372` 기준 최신 `origin/main` 구현 사이의 차이를 정리한 것입니다.

중요:
- 최신 main 기준 public route는 여전히 `demo`와 `documentation` 공용 허브 중심입니다.
- 따라서 `/white-paper`는 현재 코드의 대표 불일치 경로가 아니라, 오히려 최신 main에는 전용 `/white-paper` family route 자체가 없습니다.
- blog / white papers / use cases / webinars / ACP / AIP는 아직 family별 canonical list/detail route로 분리되지 않았습니다.

| Family | Target canonical | Current code on latest main | Status | Evidence |
| --- | --- | --- | --- | --- |
| Demo hub | `/demo` | `/features/demo` | mismatch | `src/app/[locale]/features/demo/page.tsx`, `src/app/sitemap.ts`, `src/constants/navigation.ts` |
| Demo ACP | `/demo/acp`, `/demo/acp/:id/:slug` | list/detail 전용 route 없음. 현재는 `/features/demo?category=acp-features`, `/features/demo/:slug` | mismatch | `src/features/content/config.ts`, `src/features/content/data.ts`, `src/app/[locale]/features/demo/[slug]/page.tsx` |
| Demo AIP | `/demo/aip`, `/demo/aip/:id/:slug` | list/detail 전용 route 없음. 현재는 `/features/demo?category=aip-features`, `/features/demo/:slug` | mismatch | `src/features/content/config.ts`, `src/features/content/data.ts`, `src/app/[locale]/features/demo/[slug]/page.tsx` |
| Demo use cases | `/demo/use-cases`, `/demo/use-cases/:id/:slug` | list/detail 전용 route 없음. 현재는 `/features/demo?category=use-cases`, `/features/demo/:slug` | mismatch | `src/features/content/config.ts`, `src/features/content/data.ts`, `src/app/[locale]/features/demo/page.tsx`, `src/app/[locale]/features/demo/[slug]/page.tsx` |
| Demo webinars | `/demo/webinars`, `/demo/webinars/:id/:slug` | list/detail 전용 route 없음. 현재는 `/features/demo?category=webinars`, `/features/demo/:slug` | mismatch | `src/features/content/config.ts`, `src/features/content/data.ts`, `src/app/[locale]/features/demo/page.tsx`, `src/app/[locale]/features/demo/[slug]/page.tsx` |
| Documentation transitional hub | `/features/documentation` | `/features/documentation` | aligned transitional hub | `src/app/[locale]/features/documentation/page.tsx`, `src/app/sitemap.ts` |
| Blog | `/blog`, `/blog/:id/:slug` | 전용 route 없음. 현재는 `/features/documentation?category=blogs`, `/features/documentation/:slug` | mismatch | `src/features/content/config.ts`, `src/features/content/data.ts`, `src/app/[locale]/features/documentation/page.tsx`, `src/app/[locale]/features/documentation/[slug]/page.tsx` |
| White Papers | `/white-papers`, `/white-papers/:id/:slug` | 전용 route 없음. 현재는 `/features/documentation?category=white-papers`, `/features/documentation/:slug` | mismatch | `src/features/content/config.ts`, `src/features/content/data.ts`, `src/app/[locale]/features/documentation/page.tsx`, `src/app/[locale]/features/documentation/[slug]/page.tsx` |
| News | `/company/news`, `/company/news/:slug` | `/company/news`, `/company/news/:slug` | aligned | `src/app/[locale]/company/news/page.tsx`, `src/app/[locale]/company/news/[slug]/page.tsx`, `src/features/content/data.ts` |

### Observations

1. 현재 구현의 가장 큰 차이는 list/detail family route가 `demo`와 `documentation` 허브로 압축되어 있다는 점입니다.
2. demo 하위 family는 query-string category(`use-cases`, `aip-features`, `acp-features`, `webinars`)로만 구분되고, detail은 모두 `/features/demo/:slug` 하나로 수렴합니다.
3. documentation 하위 family는 query-string category(`white-papers`, `blogs`)로만 구분되고, detail은 모두 `/features/documentation/:slug` 하나로 수렴합니다.
4. 최신 main 기준에는 canonical target과 경쟁하는 `/blog`, `/white-papers`, `/demo/acp`, `/demo/aip`, `/demo/use-cases`, `/demo/webinars` public route 파일이 아직 없습니다.
5. `news`만 현재 naming convention과 실제 public route가 이미 일치합니다.

### Migration implication

이 표 기준으로 실제 route migration을 진행할 때의 우선순위는 다음과 같습니다.

1. `/features/demo` 아래 category filter 구조를 family별 canonical route로 분리
2. `/features/documentation` 아래 blog / white paper filter 구조를 family별 canonical route로 분리
3. canonical route 도입 후 기존 query-based hub를 redirect 또는 transitional hub로 재정의
4. sitemap, navigation, `getPublicListHref`, `getPublicDetailHref`, metadata canonical 값을 함께 갱신
