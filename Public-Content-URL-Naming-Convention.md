# Public Content URL Naming Convention

`corp-web-v2`의 public content URL canonical naming 기준과 latest `main` 구현 현황 요약입니다.

## Source of truth

- Repo: `querypie/corp-web-v2`
- Latest inspected main SHA: `9c65eafc5a4cdbfdb865e3cf4c1b7cfee46c692f`

확인 기준 파일:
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

## Rules

1. List와 detail은 같은 prefix를 사용한다.
2. `blog`는 singular, `white-papers` / `use-cases` / `webinars`는 plural을 사용한다.
3. `acp`, `aip`는 짧은 고정 segment를 유지한다.
4. legacy `/features/**` list route는 canonical route나 migration 완료 근거로 보지 않는다.

## Canonical routes

| Family | Canonical list | Canonical detail |
| --- | --- | --- |
| Demo ACP | `/demo/acp` | `/demo/acp/:id/:slug` |
| Demo AIP | `/demo/aip` | `/demo/aip/:id/:slug` |
| Demo use cases | `/demo/use-cases` | `/demo/use-cases/:id/:slug` |
| Demo webinars | `/webinars` | `/webinars/:id/:slug` |
| Blog | `/blog` | `/blog/:id/:slug` |
| White Papers | `/white-papers` | `/white-papers/:id/:slug` |
| News | `/company/news` | `/company/news/:slug` |

## Latest main status

legacy `/features/**` list route는 여기서 제외한다.

| Family | Status on latest main | Evidence |
| --- | --- | --- |
| Demo ACP | 미구현 | dedicated public route 없음 |
| Demo AIP | 미구현 | dedicated public route 없음 |
| Demo use cases | 미구현 | dedicated public route 없음 |
| Demo webinars | 부분 구현 | `src/app/[locale]/webinars/[id]/[[...rest]]/page.tsx`만 존재, list route 없음 |
| Blog | 구현됨 | `src/app/[locale]/blog/page.tsx`, `src/app/[locale]/blog/[id]/[[...rest]]/page.tsx` |
| White Papers | 구현됨 | `src/app/[locale]/white-papers/page.tsx`, `src/app/[locale]/white-papers/[id]/[[...rest]]/page.tsx` |
| News | 구현됨 | `src/app/[locale]/company/news/page.tsx`, `src/app/[locale]/company/news/[slug]/page.tsx` |

## Notes

- latest `main`의 `src/features/content/data.ts`, `src/features/content/config.ts`는 여전히 일부 legacy `/features/**` 경로를 참조한다.
- 이 문서에서는 그런 reference를 canonical naming 근거로 사용하지 않는다.
- 구현 판정은 dedicated canonical public route 존재 여부로만 판단한다.

## Do / Don’t

Do
- `/blog` + `/blog/:id/:slug`
- `/white-papers` + `/white-papers/:id/:slug`
- `/demo/use-cases` + `/demo/use-cases/:id/:slug`
- `/webinars` + `/webinars/:id/:slug`

Don’t
- `/white-papers` + `/white-paper/:id/:slug`
- `/demo/use-cases` + `/demo/use-case/:id/:slug`
- `/webinars` + `/demo/webinar/:id/:slug`
- `/blog` + `/blogs/:id/:slug`

## Summary

- canonical naming은 `/blog`, `/white-papers`, `/demo/use-cases`, `/webinars`, `/demo/acp`, `/demo/aip`, `/company/news` 기준으로 본다.
- latest `main`에서 구현 완료는 blog, white-papers, news이다.
- webinars는 detail만 구현되어 있다.
- acp, aip, use-cases는 dedicated public route가 아직 없다.
- legacy `/features/**`는 이 문서에서 제외한다.
