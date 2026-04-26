# Public Content URL Naming Convention

이 문서는 `corp-web-v2`의 public content URL naming 규칙과 latest `main` 기준 구현 상태를 함께 정리한 기준 문서입니다.

핵심 목적은 다음 두 가지입니다.
- list page와 detail page의 canonical path 규칙을 고정한다.
- latest `main`에서 무엇이 실제 구현되어 있고 무엇이 아직 미구현인지, legacy 경로와 분리해서 기록한다.

## Source of truth

- Product repo: `querypie/corp-web-v2`
- Latest inspected main SHA: `9c65eafc5a4cdbfdb865e3cf4c1b7cfee46c692f`
- Inspected on latest main:
  - `next.config.ts`
  - `src/app/[locale]/blog/page.tsx`
  - `src/app/[locale]/blog/[id]/[[...rest]]/page.tsx`
  - `src/app/[locale]/white-papers/page.tsx`
  - `src/app/[locale]/white-papers/[id]/[[...rest]]/page.tsx`
  - `src/app/[locale]/webinars/[id]/[[...rest]]/page.tsx`
  - `src/app/[locale]/company/news/page.tsx`
  - `src/app/[locale]/company/news/[slug]/page.tsx`
  - `src/features/mdx/list.ts`
  - `src/features/content/data.ts`
  - `src/features/content/config.ts`

## Explicit legacy exclusion for this page

아래 경로들은 legacy 경로입니다.
이 문서에서는 마이그레이션 대상의 현재 구현 결과나 이후 canonical 결과로 간주하지 않습니다.
즉, 구현 현황 판단에서는 없는 셈으로 취급합니다.

- `src/app/[locale]/features/demo/page.tsx`
- `src/app/[locale]/features/documentation/page.tsx`

같은 이유로 다음 public path들도 이 문서에서는 canonical family route가 아닙니다.
- `/features/demo`
- `/features/documentation`

이들은 legacy entrypoint일 뿐이며, family별 public content migration 완료 근거로 사용하지 않습니다.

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
- `/features/demo`, `/features/documentation` 기반의 legacy hub/list 해석

## Core principles

### 1. List page와 detail page는 같은 prefix를 사용한다

가장 중요한 원칙입니다.

좋은 예:
- `/blog`
- `/blog/:id/:slug`

- `/white-papers`
- `/white-papers/:id/:slug`

- `/demo/use-cases`
- `/demo/use-cases/:id/:slug`

- `/webinars`
- `/webinars/:id/:slug`

나쁜 예:
- `/white-papers`
- `/white-paper/:id/:slug`

- `/demo/use-cases`
- `/demo/use-case/:id/:slug`

- `/webinars`
- `/demo/webinar/:id/:slug`

### 2. Singular / plural은 family semantics와 관용을 우선한다

기계적으로 모두 singular 또는 모두 plural로 맞추지 않습니다.

기준:
- 업계에서 section name으로 굳은 경우: 관용을 따른다.
- collection 의미가 강한 경우: plural을 기본값으로 둔다.

예:
- `blog`는 industry convention상 `/blog`가 가장 자연스럽다.
- `white-papers`, `use-cases`, `webinars`는 collection 의미가 강하므로 plural이 자연스럽다.

### 3. Legacy hub/filter route와 canonical family route를 엄격히 구분한다

다음과 같은 legacy hub/filter path는 canonical family route가 아닙니다.
- `/features/demo`
- `/features/documentation`
- `?category=blogs`
- `?category=white-papers`
- `?category=use-cases`
- `?category=webinars`

이 경로들이 남아 있더라도 family migration 완료 근거로 사용하지 않습니다.
canonical family는 별도의 stable public prefix를 가져야 합니다.

예:
- blog canonical family: `/blog`
- white paper canonical family: `/white-papers`
- webinar canonical family: `/webinars`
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

## Canonical route rule table

이 표는 naming convention 자체를 정의합니다.
실제 구현 여부는 다음 섹션의 implementation snapshot에서 따로 판단합니다.

| Family | Canonical list | Canonical detail | Naming rule | Notes |
| --- | --- | --- | --- | --- |
| Demo ACP | `/demo/acp` | `/demo/acp/:id/:slug` | fixed product abbreviation | ACP demo family |
| Demo AIP | `/demo/aip` | `/demo/aip/:id/:slug` | fixed product abbreviation | AIP demo family |
| Demo use cases | `/demo/use-cases` | `/demo/use-cases/:id/:slug` | plural | collection meaning이 강함 |
| Demo webinars | `/webinars` | `/webinars/:id/:slug` | plural | webinar family는 top-level plural segment 사용 |
| Blog | `/blog` | `/blog/:id/:slug` | singular | industry convention상 `/blog` 사용 |
| White Papers | `/white-papers` | `/white-papers/:id/:slug` | plural | collection meaning이 강함 |
| News | `/company/news` | `/company/news/:slug` | section naming 유지 | company IA 아래에 위치 |

## Latest main implementation snapshot

이 표는 latest `main`에서 실제로 dedicated public route가 존재하는지 여부를 기록합니다.
여기서 `/features/demo`와 `/features/documentation` legacy list route는 제외합니다.

| Family | Expected canonical list | Expected canonical detail | Latest main status | Evidence |
| --- | --- | --- | --- | --- |
| Demo ACP | `/demo/acp` | `/demo/acp/:id/:slug` | 미구현 | latest main에 dedicated app route 없음 |
| Demo AIP | `/demo/aip` | `/demo/aip/:id/:slug` | 미구현 | latest main에 dedicated app route 없음 |
| Demo use cases | `/demo/use-cases` | `/demo/use-cases/:id/:slug` | 미구현 | latest main에 dedicated app route 없음 |
| Demo webinars | `/webinars` | `/webinars/:id/:slug` | 부분 구현 | `src/app/[locale]/webinars/[id]/[[...rest]]/page.tsx` 존재, dedicated list route는 아직 없음 |
| Blog | `/blog` | `/blog/:id/:slug` | 구현됨 | `src/app/[locale]/blog/page.tsx`, `src/app/[locale]/blog/[id]/[[...rest]]/page.tsx` |
| White Papers | `/white-papers` | `/white-papers/:id/:slug` | 구현됨 | `src/app/[locale]/white-papers/page.tsx`, `src/app/[locale]/white-papers/[id]/[[...rest]]/page.tsx` |
| News | `/company/news` | `/company/news/:slug` | 구현됨 | `src/app/[locale]/company/news/page.tsx`, `src/app/[locale]/company/news/[slug]/page.tsx` |

## Important latest-main observations

### Blog

latest main은 dedicated list/detail pair를 이미 사용합니다.
- list: `/blog`
- detail: `/blog/:id/:slug`

근거:
- `src/app/[locale]/blog/page.tsx`
- `src/app/[locale]/blog/[id]/[[...rest]]/page.tsx`
- `src/features/mdx/list.ts`

### White Papers

latest main은 dedicated list/detail pair를 이미 사용합니다.
- list: `/white-papers`
- detail: `/white-papers/:id/:slug`

근거:
- `src/app/[locale]/white-papers/page.tsx`
- `src/app/[locale]/white-papers/[id]/[[...rest]]/page.tsx`
- `src/features/mdx/list.ts`

### Webinars

naming convention의 canonical target은 아래와 같습니다.
- list: `/webinars`
- detail: `/webinars/:id/:slug`

하지만 latest main 기준 실제 구현은 detail route만 있습니다.
- 구현됨: `src/app/[locale]/webinars/[id]/[[...rest]]/page.tsx`
- 아직 없음: `src/app/[locale]/webinars/page.tsx`

따라서 webinar family는 naming rule은 정해져 있지만, dedicated list 기준으로는 아직 migration 완료로 보면 안 됩니다.

### ACP / AIP / Use Cases demo families

canonical target은 아래와 같습니다.
- `/demo/acp`
- `/demo/acp/:id/:slug`
- `/demo/aip`
- `/demo/aip/:id/:slug`
- `/demo/use-cases`
- `/demo/use-cases/:id/:slug`

하지만 latest main에는 이 canonical family에 대응하는 dedicated public route가 없습니다.
이 판단에서 `/features/demo` legacy hub/list는 제외합니다.

따라서 ACP / AIP / Use Cases는 아직 canonical public route migration이 완료되지 않았습니다.

### News

news family는 company IA 하위 dedicated list/detail pair를 유지합니다.
- list: `/company/news`
- detail: `/company/news/:slug`

근거:
- `src/app/[locale]/company/news/page.tsx`
- `src/app/[locale]/company/news/[slug]/page.tsx`

## Relationship with current legacy-managed code

latest main에는 여전히 아래 helper/config가 legacy hub 경로를 참조합니다.
- `src/features/content/data.ts`
- `src/features/content/config.ts`

예:
- `getPublicListHref("demo") -> /features/demo`
- `getPublicListHref("documentation") -> /features/documentation`
- demo/documentation category config도 `?category=...`를 붙인 legacy hub path를 사용

하지만 이 문서에서는 이것을 canonical naming 근거로 사용하지 않습니다.
이들은 legacy CMS/public managed flow의 잔존 reference일 뿐이며, public family migration 완료 판단과 분리해서 봐야 합니다.

## Explicit decisions

### Blog

사용 규칙:
- list: `/blog`
- detail: `/blog/:id/:slug`

이유:
- major content sites에서 `/blog`가 가장 널리 쓰이는 canonical section name입니다.
- `/blogs`보다 `/blog`가 자연스럽습니다.

### White Papers

사용 규칙:
- list: `/white-papers`
- detail: `/white-papers/:id/:slug`

이유:
- public content collection으로는 plural이 자연스럽습니다.
- list/detail prefix를 동일하게 유지해야 합니다.

### Use Cases

사용 규칙:
- list: `/demo/use-cases`
- detail: `/demo/use-cases/:id/:slug`

이유:
- collection naming으로 plural이 자연스럽습니다.
- `/demo/use-case/:id/:slug`처럼 list와 detail의 noun form이 달라지는 구조는 피합니다.

### Webinars

사용 규칙:
- list: `/webinars`
- detail: `/webinars/:id/:slug`

이유:
- webinar archive / hub는 plural naming이 일반적입니다.
- detail만 먼저 열리더라도 canonical family naming은 동일하게 유지해야 합니다.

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

## Practical implication for migration tracking

이 문서를 migration status 해석에 사용할 때는 아래 규칙을 적용합니다.

1. dedicated canonical public route가 있어야 구현으로 인정한다.
2. legacy hub/filter route만 존재하면 미구현으로 본다.
3. `/features/demo`와 `/features/documentation` list route는 이 문서 기준에서 없는 셈으로 본다.
4. family별 list/detail prefix가 모두 canonical naming과 맞아야 완료로 본다.
5. detail만 있고 list가 없으면 부분 구현으로 본다.

## Summary

canonical naming 기준은 다음과 같습니다.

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

latest main (`9c65eafc5a4cdbfdb865e3cf4c1b7cfee46c692f`) 기준 핵심 요약:
- blog는 dedicated list/detail pair가 구현되어 있습니다.
- white-papers는 dedicated list/detail pair가 구현되어 있습니다.
- webinars는 dedicated detail만 구현되어 있고 list는 아직 없습니다.
- acp / aip / use-cases demo canonical route는 아직 dedicated public route가 없습니다.
- `/features/**` legacy hub/list는 canonical target도 아니고 migration 완료 근거도 아닙니다.