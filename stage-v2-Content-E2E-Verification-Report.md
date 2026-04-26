# stage-v2 콘텐츠 E2E 검증 보고서

최종 업데이트: 2026-04-26
검증 시각: 2026-04-26 23:24:44 KST

기준으로 사용한 소스:
- `querypie/corp-web-v2` `origin/main`: `da4497e9d5fb27031985794d88458636dbe0eb0f`
- stage 대상: `https://stage-v2.querypie.com/`

관련 문서:
- [[querypie-com-Migration-Inventory-and-Execution-Plan]]
- [[querypie-com-Content-Migration-Comparison-Table]]
- [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- [[querypie-com-Legal-Content-Migration-Comparison-Table]]

## 문서 목적

이 문서는 `stage-v2.querypie.com`에 배포된 최신 `main` branch HEAD 기준 빌드에서,
실제로 public 콘텐츠가 legacy가 아닌 별도 공개 URI로 노출되는지 직접 방문하여 확인한 E2E 검증 결과입니다.

이 문서는 코드/비교표 기반 inventory가 아니라, 실제 stage 사이트에서 다음을 확인한 실행 결과입니다.
- 페이지가 열리는지
- 404가 아닌지
- 제목/본문/대표 콘텐츠가 보이는지
- 브라우저 콘솔에 즉시 보이는 오류가 있는지
- public canonical URI가 실제 stage에 존재하는지

## 판정 기준

이 보고서에서는 아래 규칙으로 구현 여부를 판정합니다.

1. `/features/**` 아래 경로는 legacy 경로로 간주합니다.
2. 따라서 `/features/**` 경로가 열리더라도, 그것만으로는 구현 완료로 보지 않습니다.
3. 어떤 콘텐츠가 `/features/**` 밖의 별도 공개 URI로 노출되지 않으면, 아직 미구현으로 간주합니다.
4. `/features/**` 경로 관찰 결과는 필요 시 참고용 legacy 부록으로만 기록하고, 구현 완료 판정에는 반영하지 않습니다.

## 검증 방법

브라우저 기반 수동 E2E 점검과 HTTP 응답 확인으로 아래 항목을 검증했습니다.
- Home / static corporate page
- Demo canonical short-route detail
- Blog / White Paper separate public detail URI
- Legal versioned document
- Community License form
- sitemap canonical path 반영 여부
- `/features/**` family의 separate public URI 존재 여부

각 페이지에서 최소한 아래를 확인했습니다.
- 페이지 진입 성공 여부
- H1 또는 대표 heading 존재 여부
- 본문/카드/폼 등 핵심 콘텐츠 존재 여부
- 브라우저 콘솔 에러 여부
- 404 또는 redirect 여부

## Executive Summary

최신 stage를 이 기준으로 다시 보면 결과는 다음과 같습니다.

통과한 항목:
- `AIP`, `Use Cases`, `Webinars`, `ACP` demo canonical short route detail
- `Blog detail` separate public URI
- `White Paper detail` separate public URI
- `Legal` versioned public URI
- `Community License` public URI

미구현으로 봐야 하는 항목:
- 일반 `Documentation` family
- `Demo list` family

이유:
- 일반 Documentation 페이지들은 stage에서 여전히 `/features/documentation/**`로만 노출됩니다.
- Demo list도 stage에서 여전히 `/features/demo`로만 노출됩니다.
- 즉, `/features/**` 밖의 별도 public URI가 없으므로, 이 보고서 기준에서는 아직 구현 완료가 아닙니다.

추가 관찰:
- `sitemap.xml`은 demo detail canonical short route를 이미 반영하고 있습니다.
- 반면 일반 Documentation family는 sitemap 기준으로도 `/features/documentation/**`에 머물러 있습니다.

## 구현 완료로 판정한 항목

| 유형 | 샘플 URL | 결과 | 관찰 내용 |
| --- | --- | --- | --- |
| Home | `/` | 통과 | 홈 진입 성공. 주요 섹션 노출. |
| Company static | `/company/about-us` | 통과 | About Us 콘텐츠 정상 표시. |
| Demo detail - ACP | `/demo/acp/1/integrating-querypie-with-redash` | 통과 | canonical short route 실제 조회 성공. |
| Demo detail - AIP | `/demo/aip/1/google-oauth-demo` | 통과 | 정상 200. H1/본문/YouTube embed 노출. |
| Demo detail - Use Case | `/demo/use-cases/1/allganize-changsu-lee` | 통과 | 정상 200. |
| Demo detail - Webinar | `/webinars/17/findy-querypie-mcp-webinar` | 통과 | 정상 200. |
| Blog detail | `/blog/1/agentless-philosophy` | 통과 | H1/작성자/본문 정상 노출. |
| White Paper detail | `/white-paper/1/personal-data-identification-analysis-ai` | 통과 | H1/본문/이미지 정상 노출. |
| Legal detail (KO) | `/ko/privacy-policy/26-01-15` | 통과 | 한국어 본문과 버전 selector 정상 표시. 콘솔 에러 재현되지 않음. |
| Community License | `/community-license` | 통과 | H1과 폼 입력 필드 정상 노출. 콘솔 에러 없음. |

## 아직 미구현으로 판정한 항목

| 유형 | 현재 stage에서 보이는 경로 | separate public URI 존재 여부 | 판정 | 근거 |
| --- | --- | --- | --- | --- |
| Documentation list | `/features/documentation` | 없음 확인 | 미구현 | `/features/**`는 legacy. 별도 `/documentation` 계열 공개 URI 미확인. |
| Documentation detail | `/features/documentation/querypie-install-guide` | 없음 확인 | 미구현 | `/documentation/querypie-install-guide` 등 non-legacy URI는 404. sitemap도 `/features/documentation/**`만 노출. |
| Demo list | `/features/demo` | 없음 확인 | 미구현 | `/features/demo`는 legacy. 별도 non-legacy demo list URI 미확인. |

## sitemap 기준 관찰

| 항목 | 현재 상태 | 관찰 내용 |
| --- | --- | --- |
| Demo detail canonical | 통과 | `sitemap.xml`에 `/demo/acp/...`, `/demo/aip/...`, `/demo/use-cases/...`, `/webinars/...` canonical URL 포함. |
| Documentation family | 미흡 | `querypie-install-guide` 등 일반 documentation 항목은 sitemap에서도 `/features/documentation/**`로만 노출됨. |
| Demo list | 미흡 | sitemap에 `/features/demo`는 있으나, 이것은 legacy 경로이므로 구현 완료 근거로 사용하지 않음. |

## 주요 관찰 사항

### 1. Demo detail canonical short route는 실제 stage에 반영되었다

최신 `origin/main` `da4497e` 기준 stage에서는 아래 canonical detail 경로들이 모두 정상 200입니다.

- `/demo/acp/1/integrating-querypie-with-redash`
- `/demo/aip/1/google-oauth-demo`
- `/demo/use-cases/1/allganize-changsu-lee`
- `/webinars/17/findy-querypie-mcp-webinar`

즉, demo detail public URI는 family별로 실제 live 상태입니다.

### 2. Demo list는 여전히 legacy 영역에 머물러 있다

현재 공개 list 진입 경로는 `/features/demo`입니다.
이 보고서 기준에서는 `/features/**`를 legacy로 보므로,
별도 non-legacy demo list URI가 제공되기 전까지는 Demo list는 아직 구현 완료가 아닙니다.

### 3. 일반 Documentation family는 아직 separate public URI가 없다

이번 재검증에서 확인한 바:
- `/features/documentation`는 열림
- `/features/documentation/querypie-install-guide`도 열림
- 하지만 `/documentation`, `/documentation/querypie-install-guide`, `/querypie-install-guide` 등 non-legacy 경로는 404
- sitemap도 일반 documentation family를 `/features/documentation/**`로만 노출

따라서 일반 Documentation family는 아직 legacy 의존 상태이며,
이 보고서 기준에서는 미구현으로 보는 것이 맞습니다.

### 4. Blog / White Paper는 separate public detail URI가 있으므로 구현 완료로 본다

`/blog/:id/:slug` 와 `/white-paper/:id/:slug`는 `/features/**` 밖의 별도 공개 URI로 실제 조회되므로,
이 기준에서는 구현 완료로 판정할 수 있습니다.

### 5. Legal / Community License는 현재 안정적이다

- `KO privacy policy`는 정상 표시
- `Community License`는 H1, 핵심 입력 필드, 버튼 정상 노출
- 이번 샘플 범위에서는 별도 blocker가 보이지 않음

## 이번 검증에서 직접 확인한 URL 목록

### 구현 완료 판정 근거로 사용한 URL
- `https://stage-v2.querypie.com/`
- `https://stage-v2.querypie.com/company/about-us`
- `https://stage-v2.querypie.com/demo/acp/1/integrating-querypie-with-redash`
- `https://stage-v2.querypie.com/demo/aip/1/google-oauth-demo`
- `https://stage-v2.querypie.com/demo/use-cases/1/allganize-changsu-lee`
- `https://stage-v2.querypie.com/webinars/17/findy-querypie-mcp-webinar`
- `https://stage-v2.querypie.com/blog/1/agentless-philosophy`
- `https://stage-v2.querypie.com/white-paper/1/personal-data-identification-analysis-ai`
- `https://stage-v2.querypie.com/ko/privacy-policy/26-01-15`
- `https://stage-v2.querypie.com/community-license`

### 미구현 판정 근거로 사용한 URL
- `https://stage-v2.querypie.com/features/documentation`
- `https://stage-v2.querypie.com/features/documentation/querypie-install-guide`
- `https://stage-v2.querypie.com/features/demo`
- `https://stage-v2.querypie.com/documentation`
- `https://stage-v2.querypie.com/documentation/querypie-install-guide`
- `https://stage-v2.querypie.com/querypie-install-guide`
- `https://stage-v2.querypie.com/demo`

## 참고용 legacy 관찰

아래는 구현 판정에는 반영하지 않고, 참고용으로만 남깁니다.

| legacy URL | 관찰 결과 |
| --- | --- |
| `/features/demo/acp-features/1/integrating-querypie-with-redash` | `/demo/acp/1/integrating-querypie-with-redash`로 redirect 후 정상 렌더링 |
| `/features/demo/aip-features/1/google-oauth-demo` | 404 |
| `/features/demo/use-cases/1/allganize-changsu-lee` | 404 |
| `/features/demo/webinars/17/findy-querypie-mcp-webinar` | 404 |
| `/features/documentation/blog/1/agentless-philosophy` | 404 |
| `/features/documentation/white-paper/1/personal-data-identification-analysis-ai` | 404 |

## 우선순위별 후속 조치 제안

### P0
1. 일반 Documentation family의 non-legacy 공개 URI 설계 및 노출
2. Demo list의 non-legacy 공개 URI 제공
3. stage 검증 보고서와 migration inventory에서 `/features/**`는 legacy로 일관되게 분리 표기

### P1
1. Demo list가 새 public URI를 갖게 되면 homepage / sitemap / internal links 일관성 재검증
2. Documentation family가 새 public URI를 갖게 되면 list/detail/SEO 메타데이터를 다시 E2E 검증
3. legacy `/features/**` 경로는 운영상 유지 여부만 별도 정책으로 정리

## 결론

현재 stage 기준으로 보면, public URI 관점의 콘텐츠 구현 상태는 두 층으로 나뉩니다.

구현 완료로 볼 수 있는 영역:
- Demo canonical detail short route
- Blog detail
- White Paper detail
- Legal
- Community License

아직 미구현으로 봐야 하는 영역:
- 일반 Documentation family
- Demo list family

핵심 이유는 단순합니다.
이 보고서 기준에서 `/features/**`는 legacy이며,
그 밖의 별도 공개 URI가 없으면 아직 구현 완료가 아닙니다.

따라서 최신 stage는 `detail canonical route` 일부는 live 상태이지만,
`Documentation list/detail`와 `Demo list`는 아직 non-legacy public exposure가 없으므로 미구현으로 보는 것이 적절합니다.
