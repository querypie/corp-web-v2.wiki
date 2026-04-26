# Public Content URL Naming Convention

`corp-web-v2`의 public content URL naming 기준과 latest `main` 기준 최종 현황입니다.

## Source of truth

- Repo: `querypie/corp-web-v2`
- Latest inspected main SHA: `5525157373153dfde64c65cd382d1b3bdaab2644`

## Rule

- legacy `/features/**` list route는 canonical naming 및 구현 현황 판단에서 제외한다.
- 특히 아래 두 파일은 legacy-only 경로로 간주하며, 마이그레이션 대상이나 구현 완료 결과로 세지 않는다.
  - `src/app/[locale]/features/demo/page.tsx`
  - `src/app/[locale]/features/documentation/page.tsx`
- list와 detail은 같은 prefix를 사용한다.
- 구현 여부는 latest `main`에 dedicated canonical public route가 실제로 존재하는지로만 판단한다.

## Final status on latest main

| Family | Canonical list | Canonical detail | Current latest-main route files | Status on latest main | Notes |
| --- | --- | --- | --- | --- | --- |
| Blog | `/blog` | `/blog/:id/:slug` | `src/app/[locale]/blog/page.tsx`<br>`src/app/[locale]/blog/[id]/[[...rest]]/page.tsx` | Yes | list/detail pair가 canonical prefix로 구현되어 있다. |
| White Papers | `/white-papers` | `/white-papers/:id/:slug` | `src/app/[locale]/white-papers/page.tsx`<br>`src/app/[locale]/white-papers/[id]/[[...rest]]/page.tsx` | Yes | list/detail pair가 canonical prefix로 구현되어 있다. |
| Demo use cases | `/demo/use-cases` | `/demo/use-cases/:id/:slug` | `src/app/[locale]/demo/use-cases/[id]/[[...rest]]/page.tsx` | Partial | canonical detail route는 있으나 `src/app/[locale]/demo/use-cases/page.tsx`는 아직 없다. |
| Demo webinars | `/webinars` | `/webinars/:id/:slug` | `src/app/[locale]/webinars/page.tsx`<br>`src/app/[locale]/webinars/[id]/[[...rest]]/page.tsx` | Yes | list/detail pair가 canonical prefix로 구현되어 있다. |
| Demo ACP | `/demo/acp` | `/demo/acp/:id/:slug` | `src/app/[locale]/demo/acp/[id]/[[...rest]]/page.tsx` | Partial | canonical detail route는 있으나 `src/app/[locale]/demo/acp/page.tsx`는 아직 없다. |
| Demo AIP | `/demo/aip` | `/demo/aip/:id/:slug` | `src/app/[locale]/demo/aip/[id]/[[...rest]]/page.tsx` | Partial | canonical detail route는 있으나 `src/app/[locale]/demo/aip/page.tsx`는 아직 없다. |
| News | `/company/news` | `/company/news/:slug` | `src/app/[locale]/company/news/page.tsx`<br>`src/app/[locale]/company/news/[slug]/page.tsx` | Yes | current IA 기준 canonical list/detail pair가 구현되어 있다. |

## Latest-main route facts used for this page

- Demo MDX detail path builder: `src/features/demo/catalog.ts`
  - webinars → `/webinars/${entry.id}/${entry.slug}`
  - use-cases → `/demo/use-cases/${entry.id}/${entry.slug}`
  - acp/aip → `/demo/${entry.segment}/${entry.id}/${entry.slug}`
- Managed content public route builder는 여전히 legacy CMS 경로를 반환한다.
  - `src/features/content/data.ts`
  - `getPublicListHref("demo")` → `/features/demo`
  - `getPublicListHref("documentation")` → `/features/documentation`
- 그러나 이 문서에서는 위 legacy list route들을 canonical naming 또는 migration completion 근거로 사용하지 않는다.

## Notes

- `/blogs`, `/white-paper`, `/demo/use-case`, `/demo/webinar`, `/news`는 canonical path로 사용하지 않는다.
- `/features/demo`와 `/features/documentation`은 여전히 latest `main`에 존재하지만, 이 문서에서는 legacy-only 경로로 취급하여 구현 현황 판단에서 제외한다.
