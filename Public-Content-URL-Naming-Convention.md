# Public Content URL Naming Convention

`corp-web-v2`의 public content URL naming 기준과 latest `main` 기준 최종 현황입니다.

## Source of truth

- Repo: `querypie/corp-web-v2`
- Latest inspected main SHA: `9c65eafc5a4cdbfdb865e3cf4c1b7cfee46c692f`

## Rule

- legacy `/features/**` list route는 canonical naming 및 구현 현황 판단에서 제외한다.
- list와 detail은 같은 prefix를 사용한다.

## Final status on latest main

| Family | Canonical list | Canonical detail | Implemented on latest main? | Reason |
| --- | --- | --- | --- | --- |
| Blog | `/blog` | `/blog/:id/:slug` | Yes | industry convention상 `/blog`가 가장 자연스럽고, list/detail pair도 이미 구현되어 있다. |
| White Papers | `/white-papers` | `/white-papers/:id/:slug` | Yes | collection 의미가 강해 plural이 자연스럽고, list/detail pair도 이미 구현되어 있다. |
| Demo use cases | `/demo/use-cases` | `/demo/use-cases/:id/:slug` | No | collection section이라 plural을 쓰며, `/demo/use-case`는 쓰지 않는다. 하지만 latest main에는 dedicated public route가 아직 없다. |
| Demo webinars | `/webinars` | `/webinars/:id/:slug` | Partial | archive/collection 성격이라 plural이 자연스럽다. detail route는 있으나 dedicated list route는 아직 없다. |
| Demo ACP | `/demo/acp` | `/demo/acp/:id/:slug` | No | product abbreviation이므로 짧은 fixed segment를 유지한다. 하지만 latest main에는 dedicated public route가 아직 없다. |
| Demo AIP | `/demo/aip` | `/demo/aip/:id/:slug` | No | product abbreviation이므로 짧은 fixed segment를 유지한다. 하지만 latest main에는 dedicated public route가 아직 없다. |
| News | `/company/news` | `/company/news/:slug` | Yes | current site structure상 company IA 하위 section으로 두는 것이 맞고, list/detail pair도 이미 구현되어 있다. |

## Notes

- `/blogs`, `/white-paper`, `/demo/use-case`, `/demo/webinar`, `/news`는 canonical path로 사용하지 않는다.
- 구현 여부는 latest `main`에 dedicated canonical public route가 실제로 존재하는지로만 판단한다.
- legacy `/features/**` 경로는 이 표의 구현 여부 판단에서 제외한다.
