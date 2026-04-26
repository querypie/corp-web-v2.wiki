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
실제로 마이그레이션된 public 콘텐츠가 브라우저에서 정상 조회되는지 직접 방문하여 확인한 E2E 검증 결과입니다.

이 문서는 코드/비교표 기반 inventory가 아니라, 실제 stage 사이트에서 다음을 확인한 실행 결과입니다.
- 페이지가 열리는지
- 404가 아닌지
- 제목/본문/대표 콘텐츠가 보이는지
- 브라우저 콘솔에 즉시 보이는 오류가 있는지
- canonical route와 legacy route가 현재 어떤 상태인지
- list / sitemap / detail이 서로 일관되게 연결되는지

## 검증 방법

브라우저 기반 수동 E2E 점검과 HTTP 응답 확인으로 아래 항목을 검증했습니다.
- Home / static corporate page
- Documentation list / detail
- Demo list / short canonical detail / legacy numbered path
- Blog detail / White Paper detail
- Legal versioned document
- Community License form
- sitemap canonical path 반영 여부

각 페이지에서 최소한 아래를 확인했습니다.
- 페이지 진입 성공 여부
- H1 또는 대표 heading 존재 여부
- 본문/카드/폼 등 핵심 콘텐츠 존재 여부
- 브라우저 콘솔 에러 여부
- 404 또는 redirect 여부

## Executive Summary

요약하면 현재 stage는 이전 보고서보다 진전되었고, 최신 `main`의 short-route 구현도 실제로 반영되었습니다.

- `AIP`, `Use Cases`, `Webinars`의 canonical short route는 이제 stage에서 모두 실제 조회됩니다.
- `Blog detail`, `White Paper detail`, `Legal`, `Community License`, `ACP demo canonical short route`도 계속 정상입니다.
- `sitemap.xml`은 이미 canonical demo short route를 내보내고 있습니다.
- 다만 `Demo list(/features/demo)`는 아직 old `/features/demo/:slug` 상세 링크를 뿌리고 있어, detail canonical route와 리스트 진입 경로가 일관되지 않습니다.
- `Documentation list(/features/documentation)`는 여전히 테스트 데이터처럼 보이는 카드(`test 영어 ㅁㄴㅇㄹㅁㄴㅇㄹ`)가 노출되어 공개 품질 이슈가 남아 있습니다.
- legacy numbered route는 family별 편차가 있습니다. `ACP`는 redirect가 있지만, `AIP / Use Cases / Webinars` legacy numbered path는 이번 샘플 기준 404입니다.
- `Blog / White Paper`의 legacy documentation-family path도 여전히 404입니다.

즉, 최신 stage는 `short route detail 자체는 살아났지만`, list/legacy continuity/콘텐츠 정리 측면에서는 아직 follow-up이 필요한 상태입니다.

## 유형별 검증 결과

| 유형 | 샘플 URL | 결과 | 관찰 내용 |
| --- | --- | --- | --- |
| Home | `/` | 통과 | 홈 진입 성공. 주요 섹션 노출. |
| Company static | `/company/about-us` | 통과 | About Us 콘텐츠 정상 표시. |
| Documentation list | `/features/documentation` | 조건부 통과 | 페이지는 열리지만 `test 영어 ㅁㄴㅇㄹㅁㄴㅇㄹ` 테스트성 카드가 여전히 공개 노출됨. |
| Documentation detail | `/features/documentation/querypie-install-guide` | 통과 | 본문/표/이미지 정상 노출. |
| Demo list | `/features/demo` | 조건부 통과 | 목록 페이지와 카테고리 탭은 정상. 하지만 공개 카드 링크가 여전히 `/features/demo/:slug`를 가리켜 canonical short route와 불일치. |
| Demo detail - ACP | `/demo/acp/1/integrating-querypie-with-redash` | 통과 | canonical short route 실제 조회 성공. |
| Demo detail - AIP | `/demo/aip/1/google-oauth-demo` | 통과 | 이전 보고서와 달리 현재는 정상 200. H1/본문/YouTube embed 노출. |
| Demo detail - Use Case | `/demo/use-cases/1/allganize-changsu-lee` | 통과 | 이전 보고서와 달리 현재는 정상 200. |
| Demo detail - Webinar | `/webinars/17/findy-querypie-mcp-webinar` | 통과 | 이전 보고서와 달리 현재는 정상 200. |
| Blog detail | `/blog/1/agentless-philosophy` | 통과 | H1/작성자/본문 정상 노출. |
| White Paper detail | `/white-paper/1/personal-data-identification-analysis-ai` | 통과 | H1/본문/이미지 정상 노출. |
| Legal detail (KO) | `/ko/privacy-policy/26-01-15` | 통과 | 한국어 본문과 버전 selector 정상 표시. 이번 재검증에서는 콘솔 에러 재현되지 않음. |
| Community License | `/community-license` | 통과 | H1과 폼 입력 필드 정상 노출. 콘솔 에러 없음. |

## legacy path / canonical path 샘플 확인

| family | 샘플 legacy URL | 실제 결과 | 판단 |
| --- | --- | --- | --- |
| Demo ACP | `/features/demo/acp-features/1/integrating-querypie-with-redash` | `/demo/acp/1/integrating-querypie-with-redash`로 307 redirect 후 정상 렌더링 | 통과 |
| Demo AIP | `/features/demo/aip-features/1/google-oauth-demo` | 404 | 미흡 |
| Demo Use Cases | `/features/demo/use-cases/1/allganize-changsu-lee` | 404 | 미흡 |
| Demo Webinars | `/features/demo/webinars/17/findy-querypie-mcp-webinar` | 404 | 미흡 |
| Blog | `/features/documentation/blog/1/agentless-philosophy` | 404 | 미흡 |
| White Paper | `/features/documentation/white-paper/1/personal-data-identification-analysis-ai` | 404 | 미흡 |

## sitemap / list / detail 연결 상태

| 항목 | 현재 상태 | 관찰 내용 |
| --- | --- | --- |
| Demo sitemap | 통과 | `sitemap.xml`에는 `/demo/aip/...`, `/demo/use-cases/...`, `/webinars/...` canonical URL이 포함됨. |
| Demo detail canonical | 통과 | AIP / Use Cases / Webinars canonical short route 모두 실제 조회 성공. |
| Demo list -> detail 연결 | 조건부 통과 | `/features/demo` 카드 링크는 아직 old `/features/demo/:slug` 경로를 사용함. |

## 주요 관찰 사항

### 1. 이전 보고서의 핵심 실패 항목은 최신 stage에서 해소되었다

이전 보고서에서는 `AIP / Use Case / Webinar demo short route`가 모두 404로 기록되어 있었지만,
최신 `origin/main` `da4497e` 기준 stage에서는 아래 경로들이 모두 정상 200으로 확인되었습니다.

- `/demo/aip/1/google-oauth-demo`
- `/demo/use-cases/1/allganize-changsu-lee`
- `/webinars/17/findy-querypie-mcp-webinar`

즉, short-route detail 배포 자체는 현재 stage에 반영되었습니다.

### 2. Demo list는 아직 canonical 전환이 끝나지 않았다

실제 `/features/demo` 페이지의 공개 카드 링크를 확인해보면,
여전히 `/features/demo/:slug` 형태의 old 링크를 사용하고 있습니다.

이 상태는 최신 main 코드와도 일치합니다.
- `src/app/[locale]/features/demo/page.tsx`는 `readContentState("demo")`와 `getPublicDetailHref("demo", ...)`를 사용합니다.
- 이 흐름은 여전히 managed demo slug 경로를 기준으로 카드를 구성합니다.

반면 `sitemap.xml`은 이미 canonical short route를 내보내고 있으므로,
현재는 `detail/sitemap은 새 경로`, `list는 예전 경로`라는 불일치가 존재합니다.

### 3. Documentation list의 공개 품질 이슈는 여전히 남아 있다

`/features/documentation` 상단에서 아래 현상이 이번에도 그대로 확인되었습니다.
- `test 영어 ㅁㄴㅇㄹㅁㄴㅇㄹ` 라는 테스트성 카드 노출
- 테스트용처럼 보이는 설명 문자열 노출

route 자체는 정상이나, 공개 stage 품질 관점에서는 여전히 `조건부 통과`가 적절합니다.

### 4. legacy continuity는 family별로 아직 고르지 않다

현재 샘플 기준:
- `ACP demo` legacy numbered path -> canonical short route redirect는 정상
- `AIP / Use Cases / Webinars` legacy numbered path는 404
- `Blog / White Paper` old documentation-family path도 404

즉, canonical route 도입은 진행되었지만,
구 경로 연속성은 아직 family별 편차가 큰 상태입니다.

### 5. Legal / Community License는 현재 비교적 안정적이다

- `KO privacy policy`는 이번 재검증에서 콘솔 오류 없이 정상 표시
- `Community License`는 H1, 핵심 입력 필드, 버튼이 정상 노출

이 두 family는 이번 샘플 범위에서는 별도 blocker가 보이지 않았습니다.

## 이번 검증에서 직접 확인한 URL 목록

### 정상 조회 확인
- `https://stage-v2.querypie.com/`
- `https://stage-v2.querypie.com/company/about-us`
- `https://stage-v2.querypie.com/features/documentation`
- `https://stage-v2.querypie.com/features/documentation/querypie-install-guide`
- `https://stage-v2.querypie.com/features/demo`
- `https://stage-v2.querypie.com/demo/acp/1/integrating-querypie-with-redash`
- `https://stage-v2.querypie.com/demo/aip/1/google-oauth-demo`
- `https://stage-v2.querypie.com/demo/use-cases/1/allganize-changsu-lee`
- `https://stage-v2.querypie.com/webinars/17/findy-querypie-mcp-webinar`
- `https://stage-v2.querypie.com/blog/1/agentless-philosophy`
- `https://stage-v2.querypie.com/white-paper/1/personal-data-identification-analysis-ai`
- `https://stage-v2.querypie.com/ko/privacy-policy/26-01-15`
- `https://stage-v2.querypie.com/community-license`

### 404 확인
- `https://stage-v2.querypie.com/features/demo/aip-features/1/google-oauth-demo`
- `https://stage-v2.querypie.com/features/demo/use-cases/1/allganize-changsu-lee`
- `https://stage-v2.querypie.com/features/demo/webinars/17/findy-querypie-mcp-webinar`
- `https://stage-v2.querypie.com/features/documentation/blog/1/agentless-philosophy`
- `https://stage-v2.querypie.com/features/documentation/white-paper/1/personal-data-identification-analysis-ai`

### redirect 확인
- `https://stage-v2.querypie.com/features/demo/acp-features/1/integrating-querypie-with-redash`
  - 실제 도착: `https://stage-v2.querypie.com/demo/acp/1/integrating-querypie-with-redash`

## 우선순위별 후속 조치 제안

### P0
1. `/features/demo` list 카드 링크를 canonical short route 체계와 맞추기
2. `Documentation list`의 테스트 데이터/테스트성 카드 정리
3. `AIP / Use Cases / Webinars` legacy numbered path를 유지할지, 아니면 canonical only 정책으로 갈지 명시하기

### P1
1. `Blog / White Paper` legacy path continuity가 필요한지 정책 재확인
2. Demo list / homepage latest-use-case card / sitemap 간 URL 일관성 추가 점검
3. locale별 demo visibility와 실제 stage 공개 범위 샘플 확대

## 결론

현재 stage 기준으로 보면, 콘텐츠 E2E 상태는 이전 보고서보다 분명히 개선되었습니다.

좋은 점:
- `AIP / Use Cases / Webinars` demo canonical short route가 이제 실제 stage에서 조회됩니다.
- `Blog detail`, `White Paper detail`, `Legal`, `Community License`, `ACP canonical demo`도 정상입니다.
- `sitemap.xml`은 canonical demo short route를 이미 반영하고 있습니다.

남은 핵심 gap:
- `Demo list`는 아직 old detail 링크를 사용합니다.
- `Documentation list`에는 테스트성 공개 데이터가 남아 있습니다.
- `ACP`를 제외한 legacy numbered route continuity는 아직 제공되지 않습니다.

따라서 현재 stage는 `detail canonical route live` 관점에서는 진전되었지만,
`list/legacy/public quality` 관점에서는 아직 follow-up이 필요한 `부분 통과` 상태로 보는 것이 적절합니다.
