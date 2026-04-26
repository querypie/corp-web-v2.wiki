# Public Content URL Naming Convention

`corp-web-v2`의 public content URL naming 기준입니다.
이 문서는 각 canonical URI path를 예로 들면서, 왜 그 이름을 선택했는지와 왜 다른 이름을 쓰지 않는지를 간단히 정리합니다.

## Source of truth

- Repo: `querypie/corp-web-v2`
- Latest inspected main SHA: `9c65eafc5a4cdbfdb865e3cf4c1b7cfee46c692f`

## Legacy exclusion

- legacy `/features/**` list route는 이 문서의 canonical naming 대상에서 제외한다.
- 따라서 `/features/demo` 같은 경로는 naming choice 설명 대상이나 migration 완료 근거로 사용하지 않는다.

## Canonical paths

- `/blog`
  - blog family의 canonical list path이다.
  - `blog`는 업계에서 가장 일반적인 section 이름이라서 별도 설명 없이도 의미가 바로 전달된다.
  - `/blogs`를 쓰지 않는 이유는, collection이라고 해도 실제 웹사이트 관용은 `/blog` 쪽이 훨씬 자연스럽기 때문이다.
  - detail도 같은 prefix를 유지하므로 `/blog/:id/:slug`를 사용한다.

- `/white-papers`
  - white paper family의 canonical list path이다.
  - white paper는 개별 문서명으로는 singular가 가능하지만, public content section으로는 collection 의미가 강하므로 plural이 더 자연스럽다.
  - `/white-paper`를 쓰지 않는 이유는 list와 detail family prefix를 다르게 만들 위험이 크고, section 이름으로도 덜 자연스럽기 때문이다.
  - detail도 같은 prefix를 유지하므로 `/white-papers/:id/:slug`를 사용한다.

- `/demo/use-cases`
  - use case family의 canonical list path이다.
  - use cases는 여러 사례를 모아 보여주는 collection 성격이 분명해서 plural이 자연스럽다.
  - `/demo/use-case`를 쓰지 않는 이유는 section 이름으로는 부자연스럽고, list/detail에서 singular/plural이 섞이기 쉽기 때문이다.
  - detail도 같은 prefix를 유지하므로 `/demo/use-cases/:id/:slug`를 사용한다.

- `/webinars`
  - webinar family의 canonical list path이다.
  - webinars 역시 archive 또는 collection 성격이 강하므로 plural이 가장 자연스럽다.
  - `/demo/webinar`를 쓰지 않는 이유는 naming이 장황해지고, webinar family를 demo 내부 하위 타입처럼 보이게 만들기 때문이다.
  - `/webinar`를 쓰지 않는 이유는 collection section 이름으로는 plural이 더 명확하기 때문이다.
  - detail도 같은 prefix를 유지하므로 `/webinars/:id/:slug`를 사용한다.

- `/demo/acp`
  - ACP demo family의 canonical list path이다.
  - `acp`는 product abbreviation이므로, noun singular/plural보다 짧고 고정된 segment 유지가 더 중요하다.
  - 다른 풀네임 segment를 쓰지 않는 이유는 경로가 길어지고, 기존 product naming과도 멀어지기 때문이다.
  - detail도 같은 prefix를 유지하므로 `/demo/acp/:id/:slug`를 사용한다.

- `/demo/aip`
  - AIP demo family의 canonical list path이다.
  - `aip`도 product abbreviation이므로, `acp`와 같은 원칙으로 짧고 안정적인 segment를 유지한다.
  - 다른 풀네임 segment를 쓰지 않는 이유는 naming consistency가 깨지고 경로도 불필요하게 길어지기 때문이다.
  - detail도 같은 prefix를 유지하므로 `/demo/aip/:id/:slug`를 사용한다.

- `/company/news`
  - news family의 canonical list path이다.
  - 이 family는 독립 top-level content hub보다 company IA 하위 section으로 보는 것이 현재 site structure와 더 잘 맞는다.
  - `/news`를 쓰지 않는 이유는 현재 정보구조 기준으로 company 영역과의 관계를 잃게 되기 때문이다.
  - detail도 같은 prefix를 유지하므로 `/company/news/:slug`를 사용한다.

## Summary

- list와 detail은 항상 같은 prefix를 사용한다.
- `blog`는 singular 관용형을 유지한다.
- `white-papers`, `use-cases`, `webinars`는 collection 의미가 강하므로 plural을 사용한다.
- `acp`, `aip`는 abbreviation이므로 짧고 고정된 segment를 유지한다.
- legacy `/features/**` 경로는 canonical naming 논의에서 제외한다.
