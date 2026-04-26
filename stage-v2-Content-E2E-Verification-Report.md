# stage-v2 콘텐츠 E2E 검증 보고서

최종 업데이트: 2026-04-26
검증 시각: 2026-04-26 20:47:39 KST

기준으로 사용한 소스:
- `querypie/corp-web-v2` `origin/main`: `e634bcfa51d10468bfd31b886d09ec16e264a372`
- stage 대상: `https://stage-v2.querypie.com/`

관련 문서:
- [[querypie-com-Migration-Inventory-and-Execution-Plan]]
- [[querypie-com-Content-Migration-Comparison-Table]]
- [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- [[querypie-com-Legal-Content-Migration-Comparison-Table]]

## 문서 목적

이 문서는 `stage-v2.querypie.com`에 배포된 `main` branch HEAD 기준 빌드에서,
실제로 마이그레이션된 public 콘텐츠가 브라우저에서 정상 조회되는지 직접 방문하여 확인한 E2E 검증 결과입니다.

이 문서는 코드/비교표 기반 inventory가 아니라, 실제 stage 사이트에서 다음을 확인한 실행 결과입니다.
- 페이지가 열리는지
- 404가 아닌지
- 제목/본문/대표 콘텐츠가 보이는지
- 브라우저 콘솔에 즉시 보이는 오류가 있는지
- 경로 변경이 있었던 family는 canonical path가 실제로 동작하는지

## 검증 방법

브라우저 기반 수동 E2E 점검으로 아래 항목을 확인했습니다.
- 홈 / 정적 corporate page
- Documentation list / detail
- Demo list / detail
- Blog detail
- White Paper detail
- Legal versioned document
- Community License form
- 일부 legacy path / canonical path 연결 여부

각 페이지에서 최소한 아래를 확인했습니다.
- 페이지 진입 성공 여부
- H1 또는 대표 heading 존재 여부
- 본문/카드/폼 등 핵심 콘텐츠 존재 여부
- 브라우저 콘솔 에러 여부

## Executive Summary

요약하면 현재 stage는 다음 상태입니다.

- `Documentation detail`, `Blog detail`, `White Paper detail`, `Legal`, `Community License`, `ACP demo canonical short route`는 실제 조회됩니다.
- `AIP demo`, `Use Case demo`, `Webinar demo`의 short canonical route는 현재 stage에서 모두 404입니다.
- Documentation list는 열리지만, 상단에 테스트 데이터처럼 보이는 카드와 placeholder처럼 보이는 썸네일이 섞여 있어 콘텐츠 품질 이슈가 보입니다.
- `ACP demo`의 legacy path -> short canonical redirect는 동작합니다.
- 반면 `Blog`/`White Paper`의 legacy path는 이번 샘플 기준 stage에서 404였습니다.

즉, stage는 `main`의 현재 상태를 대체로 반영하고 있으며,
`ACP demo short route만 live`이고 나머지 demo short route는 아직 live parity에 들어오지 않은 상태로 보입니다.

## 유형별 검증 결과

| 유형 | 샘플 URL | 결과 | 관찰 내용 |
| --- | --- | --- | --- |
| Home | `/` | 통과 | 홈 진입 성공. hero/guide/news 섹션 노출. 콘솔 에러 없음. |
| Company static | `/company/about-us` | 통과 | About Us 콘텐츠 정상 표시. 팀/투자자/위치 섹션 노출. 콘솔 에러 없음. |
| Documentation list | `/features/documentation` | 조건부 통과 | 페이지는 열리지만 상단에 `test 영어 ㅁㄴㅇㄹㅁㄴㅇㄹ` 카드가 보였고, 시각적으로 placeholder처럼 보이는 카드/썸네일이 섞여 있음. 콘솔 에러 없음. |
| Documentation detail | `/features/documentation/querypie-install-guide` | 통과 | H1/본문/표/이미지/링크 정상 노출. 콘솔 에러 없음. |
| Demo list | `/features/demo` | 통과 | 목록 페이지와 category tab 노출. 콘솔 에러 없음. |
| Demo detail - ACP | `/demo/acp/1/integrating-querypie-with-redash` | 통과 | canonical short route 실제 조회 성공. YouTube embed와 본문 노출. 콘솔 에러 없음. |
| Demo detail - AIP | `/demo/aip/1/google-oauth-demo` | 실패 | stage에서 custom 404 페이지 표시. |
| Demo detail - Use Case | `/demo/use-case/1/allganize-changsu-lee` | 실패 | stage에서 custom 404 페이지 표시. |
| Demo detail - Webinar | `/demo/webinar/1/cloud-certification-shortest-path` | 실패 | stage에서 custom 404 페이지 표시. |
| Blog detail | `/blog/1/agentless-philosophy` | 통과 | H1/작성자/본문/이미지 정상 노출. 콘솔 에러 없음. |
| White Paper detail | `/white-paper/1/personal-data-identification-analysis-ai` | 통과 | H1/작성자/본문/표/이미지 정상 노출. 콘솔 에러 없음. |
| Legal detail (EN) | `/privacy-policy/26-01-15` | 통과 | 버전 선택 UI와 본문 정상 노출. 콘솔 에러 없음. |
| Legal detail (KO) | `/ko/privacy-policy/26-01-15` | 조건부 통과 | 한국어 본문은 정상 표시. 다만 브라우저 수집 기준 빈 메시지의 exception 2건이 포착됨. 추가 확인 필요. |
| Community License | `/community-license` | 통과 | H1과 입력 폼 노출. 필수 입력 필드 4개 확인. 콘솔 에러 없음. |

## legacy path / canonical path 샘플 확인

| family | 샘플 legacy URL | 실제 결과 | 판단 |
| --- | --- | --- | --- |
| Demo ACP | `/features/demo/acp-features/1/integrating-querypie-with-redash` | `/demo/acp/1/integrating-querypie-with-redash`로 이동 후 정상 렌더링 | 통과 |
| Blog | `/features/documentation/blog/1/agentless-philosophy` | stage에서 404 | 미흡 |
| White Paper | `/features/documentation/white-paper/1/personal-data-identification-analysis-ai` | stage에서 404 | 미흡 |

## 주요 관찰 사항

### 1. stage는 `ACP demo short route only` 상태와 일치한다

실제 브라우저 결과 기준:
- `/demo/acp/:id/:slug` 는 동작
- `/demo/aip/:id/:slug` 는 404
- `/demo/use-case/:id/:slug` 는 404
- `/demo/webinar/:id/:slug` 는 404

즉, 현재 stage는 `main` 기준에서 이미 merge된 ACP short-route 상태와 일치하며,
비교표/계획 문서에 있는 전체 Demo short-route 목표 상태와는 아직 차이가 있습니다.

### 2. Documentation list에 품질 이슈가 보인다

`/features/documentation` 상단에서 아래 현상이 보였습니다.
- `test 영어 ㅁㄴㅇㄹㅁㄴㅇㄹ` 라는 테스트 데이터처럼 보이는 카드 노출
- 시각적으로 placeholder처럼 보이는 카드/썸네일 혼재

이 페이지는 route 자체는 살아 있지만, stage 공개 품질 관점에서는 정리 필요성이 높습니다.

### 3. canonical route는 일부 잘 동작하지만 legacy alias는 family별 편차가 있다

이번 샘플 기준:
- ACP demo legacy path -> canonical short route 는 정상
- Blog legacy path 는 404
- White Paper legacy path 는 404

즉, canonical content는 존재하더라도 permalink continuity는 아직 family별로 고르지 않습니다.

### 4. Legal은 실제 렌더링 기준으로 가장 안정적이다

- EN privacy policy version path 정상
- KO privacy policy version path도 본문 표시 정상
- 버전 selector도 렌더링됨

다만 KO privacy path에서 브라우저 수집상 빈 exception 이벤트 2건이 보여,
사용자-visible 문제는 아니더라도 콘솔/런타임 레벨 확인은 한 번 더 필요합니다.

## 이번 검증에서 직접 확인한 URL 목록

### 정상 조회 확인
- `https://stage-v2.querypie.com/`
- `https://stage-v2.querypie.com/company/about-us`
- `https://stage-v2.querypie.com/features/documentation`
- `https://stage-v2.querypie.com/features/documentation/querypie-install-guide`
- `https://stage-v2.querypie.com/features/demo`
- `https://stage-v2.querypie.com/demo/acp/1/integrating-querypie-with-redash`
- `https://stage-v2.querypie.com/blog/1/agentless-philosophy`
- `https://stage-v2.querypie.com/white-paper/1/personal-data-identification-analysis-ai`
- `https://stage-v2.querypie.com/privacy-policy/26-01-15`
- `https://stage-v2.querypie.com/ko/privacy-policy/26-01-15`
- `https://stage-v2.querypie.com/community-license`

### 404 확인
- `https://stage-v2.querypie.com/demo/aip/1/google-oauth-demo`
- `https://stage-v2.querypie.com/demo/use-case/1/allganize-changsu-lee`
- `https://stage-v2.querypie.com/demo/webinar/1/cloud-certification-shortest-path`
- `https://stage-v2.querypie.com/features/documentation/blog/1/agentless-philosophy`
- `https://stage-v2.querypie.com/features/documentation/white-paper/1/personal-data-identification-analysis-ai`

### redirect 확인
- `https://stage-v2.querypie.com/features/demo/acp-features/1/integrating-querypie-with-redash`
  - 실제 도착: `https://stage-v2.querypie.com/demo/acp/1/integrating-querypie-with-redash`

## 우선순위별 후속 조치 제안

### P0
1. `AIP / Use Case / Webinar` demo short route가 stage에서 404인 원인 확인
2. `Blog / White Paper` legacy path continuity 필요 여부와 redirect 정책 반영
3. Documentation list의 테스트 데이터/placeholder 카드 정리

### P1
1. KO privacy policy route의 브라우저 exception 2건 재확인
2. stage 기준 category tab/related links까지 포함한 추가 샘플 확대
3. News detail이 내부 route인지 외부 PR/news link인지 family 정책 명확화

## 결론

현재 stage 기준으로 보면, 마이그레이션된 콘텐츠의 실제 조회 상태는 `부분 통과`입니다.

좋은 점:
- Documentation detail, Blog detail, White Paper detail, Legal, Community License는 실제 stage에서 조회됩니다.
- ACP demo short route와 해당 legacy redirect도 동작합니다.

남은 핵심 gap:
- AIP / Use Case / Webinar demo canonical short route는 아직 stage에서 live가 아닙니다.
- Blog / White Paper legacy path continuity는 아직 보장되지 않습니다.
- Documentation list에는 테스트/placeholder 성격 콘텐츠가 보여 공개 품질 문제가 있습니다.

따라서 현재 stage는 `main`의 현재 merged 상태를 대체로 반영하고 있지만,
전체 콘텐츠 migration이 stage에서 완전히 polished/live-ready 하다고 보기는 어렵습니다.
