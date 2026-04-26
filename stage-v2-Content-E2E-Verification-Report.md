# stage-v2 콘텐츠 E2E 검증 보고서

최종 업데이트: 2026-04-27
검증 시각: 2026-04-27 01:59:11 KST

기준으로 사용한 소스:
- `querypie/corp-web-v2` `origin/main`: `5525157373153dfde64c65cd382d1b3bdaab2644` (`5525157 feat: Solutions MDX 문서를 개별 정적 page.tsx로 완전 대체 (#45)`)
- stage 대상: `https://stage-v2.querypie.com/`

관련 문서:
- [[querypie-com-Migration-Inventory-and-Execution-Plan]]
- [[querypie-com-Content-Migration-Comparison-Table]]
- [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- [[querypie-com-Legal-Content-Migration-Comparison-Table]]
- [[Public-Content-URL-Naming-Convention]]

## 문서 목적

이 문서는 `stage-v2.querypie.com`에 실제 배포된 최신 `main` 기준 빌드를 직접 방문하여,
public 콘텐츠가 현재 어떤 URI로 노출되고 있고,
그 노출 상태가 migration 완료로 볼 수 있는 수준인지 점검한 live E2E 검증 보고서입니다.

이 문서는 단순 코드 inventory가 아니라 실제 stage에서 아래를 확인한 결과입니다.
- 페이지가 실제로 열리는지
- branded 404가 아닌지
- H1 또는 명확한 페이지 identity가 있는지
- 핵심 본문/카드/폼이 보이는지
- 브라우저 콘솔에 즉시 드러나는 오류가 있는지
- canonical public URI가 실제 stage에 노출되는지

## 이번 재작성에서 반영한 핵심 변경점

이전 버전 대비 이번 재작성에서 반영한 핵심 변경점은 다음과 같습니다.

1. 기준 commit을 최신 `origin/main` `5525157`으로 갱신했습니다.
2. `Solutions` family를 이번 검증 범위에 포함했습니다.
3. white paper canonical 기준을 기존 `white-paper`가 아니라 현재 코드와 live stage가 사용하는 `white-papers`로 바로잡았습니다.
4. live stage 기준 `Home` / `Company About Us`의 품질 이슈도 pass/fail과 별도로 기록했습니다.
5. 최신 `main` 기준 demo catalog가 총 `83`개 detail 항목(`ACP 26`, `AIP 1`, `Use Cases 29`, `Webinars 27`)을 가진다는 점을 참고 정보로 반영했습니다.

## 판정 기준

이 보고서에서는 아래 규칙으로 구현 여부를 판정합니다.

1. `/features/**` 아래 경로는 legacy 경로로 간주합니다.
2. 따라서 `/features/**` 경로가 열리더라도, 그것만으로는 migration 완료로 보지 않습니다.
3. 어떤 콘텐츠 family가 `/features/**` 밖의 별도 public URI로 노출되지 않으면, 아직 미구현으로 간주합니다.
4. `/features/**` 경로 관찰 결과는 참고용으로 기록하되, separate public URI 구현 여부와 분리해서 해석합니다.
5. 단, demo detail / blog detail / white paper detail / legal versioned page / solutions처럼 non-legacy public URI가 실제로 존재하고 stage에서 열리면 구현 완료로 봅니다.

판정 용어:
- `통과`: route, 본문, 기본 페이지 identity가 정상이며 즉시 보이는 blocker가 없음
- `조건부 통과`: route는 열리지만 품질 또는 follow-up 이슈가 남아 있음
- `실패`: 404, 미노출, 명확한 broken 상태

## 검증 방법

브라우저 기반 live 점검으로 아래 범위를 검증했습니다.
- Home
- Company static page
- Solutions public page
- Demo canonical detail route
- Blog / White Paper detail route
- Legal versioned document
- Community License form
- Documentation family의 legacy vs non-legacy public exposure
- Demo list family의 legacy vs non-legacy public exposure
- `sitemap.xml` 기준 canonical path 노출 방향

각 URL에서 최소한 아래를 확인했습니다.
- 최종 URL
- document title
- H1 또는 주요 heading 존재 여부
- main 영역 텍스트 존재 여부
- 404 여부
- 브라우저 콘솔의 즉시 오류 여부

참고:
- 이번 검증은 representative sample 기반 E2E입니다.
- 전체 inventory row를 전수 브라우징한 것은 아니며, family별 현재 live 상태를 대표 URL로 확인한 보고서입니다.

## Executive Summary

현재 stage를 최신 `origin/main` `5525157` 기준으로 다시 보면 결과는 다음과 같습니다.

### 구현 완료로 볼 수 있는 영역
- `Solutions` public route family
- `ACP`, `AIP`, `Use Cases`, `Webinars` demo canonical detail route family
- `Blog` detail public route family
- `White Papers` detail public route family
- `Legal` versioned public route family
- `Community License` public route

### 아직 미구현으로 봐야 하는 영역
- 일반 `Documentation` family
- `Demo list` family

### 핵심 이유
- 일반 Documentation은 stage에서 여전히 `/features/documentation/**`로만 노출됩니다.
- Demo list 역시 stage에서 여전히 `/features/demo`로만 노출됩니다.
- 즉, 이 두 family는 `/features/**` 밖의 separate public URI가 아직 확인되지 않습니다.

### 추가 관찰
- `Home`과 `/company/about-us`는 route는 정상 동작하지만 H1 부재로 `조건부 통과`로 기록했습니다.
- `Home`은 hero 하단 마케팅 카피 일부가 반복적으로 보이는 정황이 있어 content/layout follow-up 후보입니다.
- `white-papers` canonical route는 정상 동작하지만, legacy singular `white-paper`는 redirect 없이 404입니다.
- `sitemap.xml`은 demo detail canonical public route를 반영하고 있지만, documentation family와 demo list는 여전히 legacy `/features/**` 중심으로 노출됩니다.

## 유형별 검증 결과

| 유형 | 샘플 URL | 결과 | 관찰 내용 |
| --- | --- | --- | --- |
| Home | `/` | 조건부 통과 | 메인 콘텐츠는 정상 노출되고 404 아님. 다만 H1이 없고, 일부 마케팅 카피가 반복 노출되는 정황이 있음. |
| Company static | `/company/about-us` | 조건부 통과 | About Us 본문과 섹션은 정상 노출. 다만 H1이 없고 주요 heading이 H2부터 시작함. |
| Solutions | `/solutions/aip` | 통과 | title/H1/본문 정상. non-legacy public route로 live 확인. |
| Solutions nested | `/solutions/acp/database-access-controller` | 통과 | title/H1/본문/영상 embed 정상. nested static route live 확인. |
| Demo detail - ACP | `/demo/acp/1/integrating-querypie-with-redash` | 통과 | canonical short route 정상 노출. title/H1/본문 정상. |
| Demo detail - AIP | `/demo/aip/1/google-oauth-demo` | 통과 | canonical short route 정상 노출. title/H1/본문 정상. |
| Demo detail - Use Cases | `/demo/use-cases/1/allganize-changsu-lee` | 통과 | canonical short route 정상 노출. title/H1/본문 정상. |
| Demo detail - Webinars | `/webinars/17/findy-querypie-mcp-webinar` | 통과 | canonical public route 정상 노출. title/H1/본문 정상. |
| Blog detail | `/blog/1/agentless-philosophy` | 통과 | title/H1/작성자/본문 정상 노출. |
| White Papers detail | `/white-papers/1/personal-data-identification-analysis-ai` | 통과 | plural canonical route 정상 노출. title/H1/작성자/본문 정상. |
| Legal detail (KO) | `/ko/privacy-policy/26-01-15` | 통과 | 한국어 본문과 버전 selector 정상 노출. |
| Community License | `/community-license` | 통과 | H1, 입력 필드, CTA 정상 노출. |
| Documentation list | `/features/documentation` | 실패 | legacy route로는 열리지만 separate non-legacy public URI가 없음. |
| Documentation detail | `/features/documentation/querypie-install-guide` | 실패 | legacy detail은 열리지만 `/documentation/...` 계열 public URI가 없음. |
| Demo list | `/features/demo` | 실패 | legacy list는 열리지만 `/demo` list public URI는 404. |

## separate public URI 관점에서 아직 미구현인 항목

| 유형 | 현재 stage에서 보이는 경로 | non-legacy public URI 존재 여부 | 판정 | 근거 |
| --- | --- | --- | --- | --- |
| Documentation list | `/features/documentation` | 없음 확인 | 미구현 | `/documentation`는 404. sitemap도 documentation list를 `/features/documentation`로만 노출. |
| Documentation detail | `/features/documentation/querypie-install-guide` | 없음 확인 | 미구현 | `/documentation/querypie-install-guide`, `/querypie-install-guide` 모두 404. |
| Demo list | `/features/demo` | 없음 확인 | 미구현 | `/demo`는 404. list family는 아직 legacy `/features/demo`에 머물러 있음. |

## legacy / canonical 경로 확인

| 경로 | 관찰 결과 | 해석 |
| --- | --- | --- |
| `/white-papers/1/personal-data-identification-analysis-ai` | 정상 렌더링 | 현재 white paper canonical detail route는 plural `white-papers` 기준으로 live 상태 |
| `/white-paper/1/personal-data-identification-analysis-ai` | 404 | singular legacy alias 또는 redirect continuity가 없음 |
| `/demo/acp/1/integrating-querypie-with-redash` | 정상 렌더링 | ACP demo canonical detail route live |
| `/demo/aip/1/google-oauth-demo` | 정상 렌더링 | AIP demo canonical detail route live |
| `/demo/use-cases/1/allganize-changsu-lee` | 정상 렌더링 | Use Cases demo canonical detail route live |
| `/webinars/17/findy-querypie-mcp-webinar` | 정상 렌더링 | Webinars canonical detail route live |
| `/features/documentation/querypie-install-guide` | 정상 렌더링 | 여전히 legacy 문서 detail route가 실제 public surface 역할 수행 중 |
| `/documentation/querypie-install-guide` | 404 | non-legacy documentation detail route는 아직 미구현 |
| `/features/demo` | 정상 렌더링 | legacy demo list route는 존재 |
| `/demo` | 404 | non-legacy demo list route는 아직 미구현 |

## sitemap 기준 관찰

| 항목 | 현재 상태 | 관찰 내용 |
| --- | --- | --- |
| Demo detail canonical | 통과 | `sitemap.xml`에 `/demo/acp/...`, `/demo/aip/...`, `/demo/use-cases/...`, `/webinars/...` canonical URL이 노출됨. |
| Documentation family | 미흡 | documentation list/detail은 `sitemap.xml`에서도 `/features/documentation/**` 중심으로 노출됨. |
| Demo list | 미흡 | demo list는 `sitemap.xml`에서도 `/features/demo` 기준으로 노출되며, 별도 `/demo` list public URI는 확인되지 않음. |

## 주요 관찰 사항

### 1. Solutions family는 이제 live stage에서 구현 완료로 볼 수 있다

최신 `origin/main` `5525157`은 Solutions를 MDX 기반 catch-all에서 개별 static `page.tsx` 구조로 완전 대체한 상태입니다.
이번 live stage 검증에서도 아래와 같은 non-legacy public route가 정상 노출됨을 확인했습니다.

- `/solutions/aip`
- `/solutions/acp/database-access-controller`

즉, Solutions family는 이번 최신 main 반영 이후 실제 stage에서도 구현 완료로 볼 수 있습니다.

### 2. Demo canonical detail family는 stage에서 안정적으로 live 상태다

최신 `main`의 demo catalog는 총 `83`개 detail 항목을 가집니다.
- `ACP 26`
- `AIP 1`
- `Use Cases 29`
- `Webinars 27`

이번 E2E에서는 각 family 대표 URL을 직접 열어 모두 정상임을 확인했습니다.
즉, demo detail family는 canonical public URI 기준으로 stage 반영이 완료된 상태입니다.

### 3. Demo list는 여전히 legacy surface에 머물러 있다

detail family와 달리 list family는 아직 별도 public `/demo`로 노출되지 않습니다.
현재 확인된 list 진입점은 `/features/demo`이며, `/demo`는 404입니다.
따라서 demo list는 이 보고서 기준에서는 아직 migration 완료가 아닙니다.

### 4. Documentation family는 여전히 legacy `/features/documentation/**` 의존 상태다

이번 재검증에서 확인한 바:
- `/features/documentation`는 열림
- `/features/documentation/querypie-install-guide`도 열림
- `/documentation`, `/documentation/querypie-install-guide`, `/querypie-install-guide`는 404
- `sitemap.xml`도 일반 documentation family를 `/features/documentation/**`로만 노출

따라서 documentation family는 여전히 legacy surface에 머물러 있으며,
separate public URI 관점에서는 아직 미구현입니다.

### 5. White Paper canonical 기준은 이제 plural `white-papers`다

이전 문서 기준의 singular `white-paper`는 최신 stage 기준 canonical route가 아닙니다.
실제 live 경로는 plural `white-papers`이며,
legacy singular `white-paper`는 redirect되지 않고 404를 반환했습니다.

즉, white paper family를 문서화하거나 smoke test checklist를 만들 때는
이제 반드시 plural `/white-papers/:id/:slug`를 canonical 기준으로 사용해야 합니다.

### 6. Home / About Us는 route는 정상이나 품질 follow-up이 남아 있다

이번 검증에서 둘 다 404는 아니고 핵심 본문도 노출됐지만,
아래 이유로 `조건부 통과`로 분리 기록했습니다.

- `/` : H1 부재, hero 하단 마케팅 카피 반복 정황
- `/company/about-us` : H1 부재

즉, cutover blocker 수준은 아니더라도,
SEO/semantic structure 및 공개 품질 측면에서 별도 확인 가치가 있습니다.

## 이번 검증에서 직접 확인한 URL 목록

### 통과 / 조건부 통과 판정 근거 URL
- `https://stage-v2.querypie.com/`
- `https://stage-v2.querypie.com/company/about-us`
- `https://stage-v2.querypie.com/solutions/aip`
- `https://stage-v2.querypie.com/solutions/acp/database-access-controller`
- `https://stage-v2.querypie.com/demo/acp/1/integrating-querypie-with-redash`
- `https://stage-v2.querypie.com/demo/aip/1/google-oauth-demo`
- `https://stage-v2.querypie.com/demo/use-cases/1/allganize-changsu-lee`
- `https://stage-v2.querypie.com/webinars/17/findy-querypie-mcp-webinar`
- `https://stage-v2.querypie.com/blog/1/agentless-philosophy`
- `https://stage-v2.querypie.com/white-papers/1/personal-data-identification-analysis-ai`
- `https://stage-v2.querypie.com/ko/privacy-policy/26-01-15`
- `https://stage-v2.querypie.com/community-license`

### 실패 / 미구현 판정 근거 URL
- `https://stage-v2.querypie.com/features/documentation`
- `https://stage-v2.querypie.com/features/documentation/querypie-install-guide`
- `https://stage-v2.querypie.com/documentation`
- `https://stage-v2.querypie.com/documentation/querypie-install-guide`
- `https://stage-v2.querypie.com/querypie-install-guide`
- `https://stage-v2.querypie.com/features/demo`
- `https://stage-v2.querypie.com/demo`
- `https://stage-v2.querypie.com/white-paper/1/personal-data-identification-analysis-ai`
- `https://stage-v2.querypie.com/sitemap.xml`

## 우선순위별 후속 조치 제안

### P0
1. Documentation family의 non-legacy public list/detail URI를 설계하고 실제 노출할 것
2. Demo list family의 non-legacy public list URI를 제공할 것
3. smoke test / wiki / route inventory 전반에서 white paper canonical 표기를 singular가 아니라 plural `white-papers`로 정리할 것

### P1
1. `white-paper` legacy singular path continuity가 필요하다면 `white-papers`로 redirect 또는 alias 정책을 추가 검토할 것
2. Home / About Us의 H1 부재를 semantic/SEO 관점에서 정리할 것
3. Home의 반복 카피가 실제 의도인지 콘텐츠/레이아웃 관점에서 재검토할 것

### P2
1. Demo list가 새 public URI를 갖게 되면 homepage / sitemap / internal link 일관성을 재검증할 것
2. Documentation family가 새 public URI를 갖게 되면 list/detail/metadata를 다시 E2E 검증할 것
3. legacy `/features/**` 경로 유지 정책은 별도 redirect/cutover 문서에서 정리할 것

## 결론

현재 stage 기준 public 콘텐츠 구현 상태는 이전 보고서보다 한 단계 더 전진했습니다.

이번 최신 `main` 기준으로 구현 완료로 볼 수 있는 영역:
- Solutions
- Demo canonical detail family
- Blog detail
- White Papers detail
- Legal
- Community License

여전히 미구현으로 봐야 하는 영역:
- 일반 Documentation family
- Demo list family

핵심 기준은 동일합니다.
`/features/**`는 legacy이며,
그 밖의 separate public URI가 실제 stage에 노출되어야 migration 완료로 봅니다.

이번 재검증에서 특히 중요한 변화는 두 가지입니다.
- `Solutions`는 이제 실제 stage에서 구현 완료로 볼 수 있습니다.
- `White Paper` canonical 기준은 singular가 아니라 plural `white-papers`입니다.

반면 Documentation family와 Demo list는 아직도 legacy surface에 머물러 있으므로,
latest main 기준 stage readiness를 말할 때는 이 둘을 완료로 계산하면 안 됩니다.
