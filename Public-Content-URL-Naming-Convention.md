# Public Content URL Naming Convention

이 문서는 `corp-web-v2`의 public content URL naming 규칙을 정리한 기준 문서입니다.

이 문서의 목적은 다음 두 가지입니다.
- list page와 detail page의 canonical path 규칙을 고정한다.
- singular / plural 선택을 family별로 일관되게 정리한다.

## Source of truth

- Product repo: `querypie/corp-web-v2`
- Latest inspected main SHA: `da4497e9d5fb27031985794d88458636dbe0eb0f`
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

다음과 같은 기존 경로는 category filter 또는 transitional hub가 아니라 이 문서 기준에서 명시적으로 legacy로 간주합니다.
- `/features/demo`
- `/features/documentation`

이 경로들이 열리더라도 family 구현 완료 근거로 사용하지 않습니다. family별 canonical content route는 별도의 stable prefix를 가져야 합니다.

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
| Demo hub | `/demo` | — | recommended short section name | target top-level hub. current-main/stage에는 아직 dedicated list route가 없습니다. |
| Demo ACP | `/demo/acp` | `/demo/acp/:id/:slug` | fixed product abbreviation | ACP demo family |
| Demo AIP | `/demo/aip` | `/demo/aip/:id/:slug` | fixed product abbreviation | AIP demo family |
| Demo use cases | `/demo/use-cases` | `/demo/use-cases/:id/:slug` | plural | collection meaning이 강함 |
| Demo webinars | `/webinars` | `/webinars/:id/:slug` | plural | webinar family는 top-level plural segment 사용 |
| Documentation legacy hub | `/features/documentation` | — | legacy only / not a canonical family path | family별 canonical route와 구분하며, 구현 완료 근거로 사용하지 않음 |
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
- list: `/webinars`
- detail: `/webinars/:id/:slug`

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
- `/webinars` + `/webinars/:id/:slug`
- `/demo/acp` + `/demo/acp/:id/:slug`
- `/demo/aip` + `/demo/aip/:id/:slug`

### Don't
- `/white-papers` + `/white-paper/:id/:slug`
- `/demo/use-cases` + `/demo/use-case/:id/:slug`
- `/webinars` + `/demo/webinar/:id/:slug`
- `/blog` + `/blogs/:id/:slug`

## Relationship with legacy routes

이 naming convention은 canonical route naming 기준입니다.

따라서 아래 경로는 canonical target이 아니라 legacy entrypoint로 취급합니다.
- `/features/demo`
- `/features/documentation`
- `?category=blogs`
- `?category=white-papers`
- `?category=use-cases`
- `?category=webinars`

권장 방향:
- family별 전용 list page가 생기기 전까지는 해당 family list는 미구현으로 본다.
- legacy filter path는 필요 시 canonical route로 redirect하거나 보조 허브로만 유지한다.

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
- `/webinars`
- `/webinars/:id/:slug`
- `/blog`
- `/blog/:id/:slug`
- `/white-papers`
- `/white-papers/:id/:slug`
- `/company/news`
- `/company/news/:slug`

핵심 요약:
- list/detail prefix는 항상 동일해야 합니다.
- `blog`는 singular family를 유지합니다.
- `use-cases`, `webinars`는 plural collection naming을 사용합니다.
- `acp`, `aip`는 acronym segment를 그대로 유지합니다.
- `/features/**`는 canonical target이 아니라 legacy 진입 경로입니다.

## Current-state inventory on latest main

아래 표는 latest `origin/main` `da4497e9d5fb27031985794d88458636dbe0eb0f` 기준 current state를 정리한 것입니다.

중요:
- 이 표에서는 `/features/**`를 구현 완료 근거로 쓰지 않습니다.
- family-level 구현 여부는 separate public URI 존재 여부로 판단합니다.
- detail route가 구현되어도 dedicated list route가 없으면 list는 미구현으로 남을 수 있습니다.

| Family | Canonical target | Current state on latest main | Status | Evidence |
| --- | --- | --- | --- | --- |
| Demo hub | `/demo` | dedicated list route 없음. stage/current-main에서는 legacy `/features/demo`만 확인됨 | not implemented | `src/app/[locale]/features/demo/page.tsx`, `src/app/sitemap.ts` |
| Demo ACP detail | `/demo/acp/:id/:slug` | 구현됨 | aligned | `src/app/[locale]/demo/acp/[id]/[[...rest]]/page.tsx` |
| Demo AIP detail | `/demo/aip/:id/:slug` | 구현됨 | aligned | `src/app/[locale]/demo/aip/[id]/[[...rest]]/page.tsx` |
| Demo use cases detail | `/demo/use-cases/:id/:slug` | 구현됨 | aligned | `src/app/[locale]/demo/use-cases/[id]/[[...rest]]/page.tsx` |
| Demo webinars list | `/webinars` | current-main에서는 dedicated list route가 없었고 canonical target만 정의되어 있었다. 이번 구현 배치의 목표는 이 top-level list route를 추가하는 것이다. | target implemented in branch | `src/app/[locale]/webinars/page.tsx`, `src/features/content/config.ts` |
| Demo webinars detail | `/webinars/:id/:slug` | 구현됨 | aligned | `src/app/[locale]/webinars/[id]/[[...rest]]/page.tsx` |
| Documentation family | separate non-legacy list/detail route 필요 | current-main/stage에서 보이는 `/features/documentation/**`는 legacy surface일 뿐이며 canonical public family로 간주하지 않음 | not implemented | `src/app/[locale]/features/documentation/page.tsx`, `src/app/[locale]/features/documentation/[slug]/page.tsx` |
| Blog detail | `/blog/:id/:slug` | 구현됨 | aligned | `src/app/[locale]/blog/[id]/[[...rest]]/page.tsx` |
| White paper detail | `/white-papers/:id/:slug` | 구현됨 | aligned | `src/app/[locale]/white-papers/[id]/[[...rest]]/page.tsx` |
| News | `/company/news`, `/company/news/:slug` | 구현됨 | aligned | `src/app/[locale]/company/news/page.tsx`, `src/app/[locale]/company/news/[slug]/page.tsx` |

### Observations

1. latest main 기준으로 demo / blog / white-papers detail canonical route는 이미 별도 public URI를 가집니다.
2. Demo webinars family는 detail route(`/webinars/:id/:slug`)는 있었지만 dedicated list route(`/webinars`)는 없었습니다.
3. 반면 Demo list hub와 Documentation family는 아직 legacy `/features/**` surface에 머물러 있으며, 이 legacy 경로들은 canonical 공개 경로로 세지지 않습니다.
4. 따라서 canonical naming 문서 관점에서도 `/features/demo`, `/features/documentation`는 현행 구현 설명용 legacy reference일 뿐이며, 정규 canonical path나 구현 완료 family route로 취급하지 않습니다.
5. 앞으로 route work를 할 때는 detail canonical route와 list canonical route를 분리해서 추적해야 합니다.

### Migration implication

이 표 기준 후속 우선순위는 다음과 같습니다.

1. Demo hub(`/demo`) dedicated list route 정의 및 구현
2. Documentation dedicated public route family 정의 및 구현
3. legacy `/features/**` 진입 경로의 redirect / transitional policy 명확화
4. sitemap, navigation, metadata canonical 값이 위 canonical naming과 일치하도록 지속 정리
