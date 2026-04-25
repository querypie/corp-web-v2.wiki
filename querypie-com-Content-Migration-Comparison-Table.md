# querypie.com 기존 웹사이트 vs corp-web-v2 콘텐츠 비교 테이블

최종 업데이트: 2026-04-25

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `ce3007a72dab1e259cd8d6d62f1a7178506aac29`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

## 문서 목적

- 기능 측면이 아니라 먼저 **콘텐츠 측면**에서 legacy `querypie.com`과 `corp-web-v2`의 대응 관계를 비교합니다.
- 이 문서는 기존 웹사이트 기준 경로를 기준축으로 두고, 현재 `corp-web-v2`에서 대응되는 경로가 있는지 확인하기 위한 1차 inventory입니다.
- 표의 `새 웹사이트 path link`는 현재 확인 가능한 `corp-web-v2` public route 기준입니다. 아직 대응 경로가 없으면 `—`로 표시했습니다.

## 범위와 해석 기준

- 이 문서는 public website 콘텐츠를 우선 대상으로 합니다.
- `internal/**`, `sales-deck/**` 계열은 이번 1차 public 콘텐츠 비교에서는 제외했습니다.
- legacy의 다국어 경로가 모두 존재하더라도 표에는 우선 대표 경로(주로 기본/영문 경로)를 적고, locale 특이사항은 메모에 적었습니다.
- blog / white-paper는 `corp-web-v2`의 MDX 호환 경로(`/blog/:id/...`, `/white-paper/:id/...`)를 기준으로 표기했습니다.

## 1차 요약

- 총 비교 행 수: `210`
- 새 사이트 대응 경로 확인: `166`
- 아직 대응 경로 미확인: `44`
- 이번 개편으로 아래 3개 유형은 별도 상세 문서로 분리했습니다:
  - [[querypie-com-Demo-Content-Migration-Comparison-Table]]
  - [[querypie-com-Blog-Content-Migration-Comparison-Table]]
  - [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]

## 1. 핵심/정적 콘텐츠

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 메모 노트 |
| --- | --- | --- | --- |
| Home | [/](https://www.querypie.com/) | [/](https://www-v2.querypie.com/) | 홈페이지. ko/ja locale 변형은 locale prefix 기준으로 제공됩니다. |
| company > about us | [/company/about-us](https://www.querypie.com/company/about-us) | [/company/about-us](https://www-v2.querypie.com/company/about-us) | 회사 정보 정적 페이지. ko/ja locale 변형이 존재합니다. |
| company > certifications | [/company/certifications](https://www.querypie.com/company/certifications) | [/company/certifications](https://www-v2.querypie.com/company/certifications) | 회사 정보 정적 페이지. ko/ja locale 변형이 존재합니다. |
| company > contact us | [/company/contact-us](https://www.querypie.com/company/contact-us) | [/company/contact-us](https://www-v2.querypie.com/company/contact-us) | 회사 정보 정적 페이지. ko/ja locale 변형이 존재합니다. |
| company > news | [/company/news](https://www.querypie.com/company/news) | [/company/news](https://www-v2.querypie.com/company/news) | 회사 정보 정적 페이지. ko/ja locale 변형이 존재합니다. |
| features > demo | [/features/demo](https://www.querypie.com/features/demo) | [/features/demo](https://www-v2.querypie.com/features/demo) | Demo 목록 페이지. |
| features > documentation | [/features/documentation](https://www.querypie.com/features/documentation) | [/features/documentation](https://www-v2.querypie.com/features/documentation) | Documentation 목록 페이지. |
| plans | [/plans](https://www.querypie.com/plans) | [/plans](https://www-v2.querypie.com/plans) | Plans 정적 페이지. ko/ja locale 변형이 존재합니다. |

## 2. Demo 콘텐츠

- 이 섹션은 별도 문서로 분리했습니다: [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- 집계 요약: 총 `83`, 대응 확인 `56`, 미확인 `27`

## 3. Documentation 콘텐츠

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 메모 노트 |
| --- | --- | --- | --- |
| features > documentation > acp introduction download | [/features/documentation/acp-introduction-download](https://www.querypie.com/features/documentation/acp-introduction-download) | — | 현재 기준으로 v2 documentation detail 대응 항목을 찾지 못했습니다. |
| features > documentation > aip introduction download | [/features/documentation/aip-introduction-download](https://www.querypie.com/features/documentation/aip-introduction-download) | [/features/documentation/aip-introduction-download](https://www-v2.querypie.com/features/documentation/aip-introduction-download) | v2 documentation managed content(introduction)로 이관되었습니다. |
| features > documentation > glossary items | [/features/documentation/glossary-items](https://www.querypie.com/features/documentation/glossary-items) | [/features/documentation/glossary-items](https://www-v2.querypie.com/features/documentation/glossary-items) | v2 documentation managed content(glossary)로 이관되었습니다. |
| features > documentation > querypie install guide | [/features/documentation/querypie-install-guide](https://www.querypie.com/features/documentation/querypie-install-guide) | [/features/documentation/querypie-install-guide](https://www-v2.querypie.com/features/documentation/querypie-install-guide) | v2 documentation managed content(manuals)로 이관되었습니다. |

## 4. Blog 콘텐츠

- 이 섹션은 별도 문서로 분리했습니다: [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- 집계 요약: 총 `29`, 대응 확인 `27`, 미확인 `2`

## 5. White Paper 콘텐츠

- 이 섹션은 별도 문서로 분리했습니다: [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- 집계 요약: 총 `33`, 대응 확인 `31`, 미확인 `2`

## 6. Solutions 콘텐츠

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 메모 노트 |
| --- | --- | --- | --- |
| solutions > acp | [/solutions/acp](https://www.querypie.com/solutions/acp) | — | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > acp > database access controller | [/solutions/acp/database-access-controller](https://www.querypie.com/solutions/acp/database-access-controller) | — | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > acp > integrations | [/solutions/acp/integrations](https://www.querypie.com/solutions/acp/integrations) | — | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > acp > kubernetes access controller | [/solutions/acp/kubernetes-access-controller](https://www.querypie.com/solutions/acp/kubernetes-access-controller) | — | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > acp > system access controller | [/solutions/acp/system-access-controller](https://www.querypie.com/solutions/acp/system-access-controller) | — | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > acp > web access controller | [/solutions/acp/web-access-controller](https://www.querypie.com/solutions/acp/web-access-controller) | — | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > aip | [/solutions/aip](https://www.querypie.com/solutions/aip) | — | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > aip > fde services | [/solutions/aip/fde-services](https://www.querypie.com/solutions/aip/fde-services) | — | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > aip > integrations | [/solutions/aip/integrations](https://www.querypie.com/solutions/aip/integrations) | — | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > aip > mcp gateway | [/solutions/aip/mcp-gateway](https://www.querypie.com/solutions/aip/mcp-gateway) | — | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |
| solutions > aip > usage based llm | [/solutions/aip/usage-based-llm](https://www.querypie.com/solutions/aip/usage-based-llm) | — | legacy solutions 콘텐츠. corp-web-v2에는 현재 동등한 public content parity가 없고 placeholder/not-found 성격만 존재합니다. |

## 7. Search / Community License

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 메모 노트 |
| --- | --- | --- | --- |
| querypie > license > community > apply | [/querypie/license/community/apply](https://www.querypie.com/querypie/license/community/apply) | [/community-license](https://www-v2.querypie.com/community-license) | legacy apply 경로 대신 community-license landing 경로로 재구성되었습니다. |
| search | [/search](https://www.querypie.com/search) | — | legacy search 페이지. corp-web-v2에 대응 public route가 아직 없습니다. |

## 8. Legal 콘텐츠

| 기존 웹사이트 기준 breadcrumbs / 경로명 | 기존 웹사이트 path link | 새 웹사이트 path link | 메모 노트 |
| --- | --- | --- | --- |
| cookie preference | [/cookie-preference](https://www.querypie.com/cookie-preference) | [/cookie-preference](https://www-v2.querypie.com/cookie-preference) | Cookie preference 페이지. |
| eula | [/eula](https://www.querypie.com/eula) | [/eula](https://www-v2.querypie.com/eula) | EULA 페이지. |
| privacy policy en > 19 11 29 | [/privacy-policy-en/19-11-29](https://www.querypie.com/privacy-policy-en/19-11-29) | [/privacy-policy/19-11-29](https://www-v2.querypie.com/privacy-policy/19-11-29) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 21 03 30 | [/privacy-policy-en/21-03-30](https://www.querypie.com/privacy-policy-en/21-03-30) | [/privacy-policy/21-03-30](https://www-v2.querypie.com/privacy-policy/21-03-30) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 22 01 12 | [/privacy-policy-en/22-01-12](https://www.querypie.com/privacy-policy-en/22-01-12) | [/privacy-policy/22-01-12](https://www-v2.querypie.com/privacy-policy/22-01-12) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 22 06 06 | [/privacy-policy-en/22-06-06](https://www.querypie.com/privacy-policy-en/22-06-06) | [/privacy-policy/22-06-06](https://www-v2.querypie.com/privacy-policy/22-06-06) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 22 10 11 | [/privacy-policy-en/22-10-11](https://www.querypie.com/privacy-policy-en/22-10-11) | [/privacy-policy/22-10-11](https://www-v2.querypie.com/privacy-policy/22-10-11) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 23 08 25 | [/privacy-policy-en/23-08-25](https://www.querypie.com/privacy-policy-en/23-08-25) | [/privacy-policy/23-08-25](https://www-v2.querypie.com/privacy-policy/23-08-25) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 23 09 22 | [/privacy-policy-en/23-09-22](https://www.querypie.com/privacy-policy-en/23-09-22) | [/privacy-policy/23-09-22](https://www-v2.querypie.com/privacy-policy/23-09-22) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 24 06 07 | [/privacy-policy-en/24-06-07](https://www.querypie.com/privacy-policy-en/24-06-07) | [/privacy-policy/24-06-07](https://www-v2.querypie.com/privacy-policy/24-06-07) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 24 11 29 | [/privacy-policy-en/24-11-29](https://www.querypie.com/privacy-policy-en/24-11-29) | [/privacy-policy/24-11-29](https://www-v2.querypie.com/privacy-policy/24-11-29) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 25 06 05 | [/privacy-policy-en/25-06-05](https://www.querypie.com/privacy-policy-en/25-06-05) | [/privacy-policy/25-06-05](https://www-v2.querypie.com/privacy-policy/25-06-05) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 25 06 10 | [/privacy-policy-en/25-06-10](https://www.querypie.com/privacy-policy-en/25-06-10) | [/privacy-policy/25-06-10](https://www-v2.querypie.com/privacy-policy/25-06-10) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 25 07 15 | [/privacy-policy-en/25-07-15](https://www.querypie.com/privacy-policy-en/25-07-15) | [/privacy-policy/25-07-15](https://www-v2.querypie.com/privacy-policy/25-07-15) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 25 07 28 | [/privacy-policy-en/25-07-28](https://www.querypie.com/privacy-policy-en/25-07-28) | [/privacy-policy/25-07-28](https://www-v2.querypie.com/privacy-policy/25-07-28) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 25 09 08 | [/privacy-policy-en/25-09-08](https://www.querypie.com/privacy-policy-en/25-09-08) | [/privacy-policy/25-09-08](https://www-v2.querypie.com/privacy-policy/25-09-08) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 25 10 21 | [/privacy-policy-en/25-10-21](https://www.querypie.com/privacy-policy-en/25-10-21) | [/privacy-policy/25-10-21](https://www-v2.querypie.com/privacy-policy/25-10-21) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 25 12 03 | [/privacy-policy-en/25-12-03](https://www.querypie.com/privacy-policy-en/25-12-03) | [/privacy-policy/25-12-03](https://www-v2.querypie.com/privacy-policy/25-12-03) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy en > 26 01 15 | [/privacy-policy-en/26-01-15](https://www.querypie.com/privacy-policy-en/26-01-15) | [/privacy-policy/26-01-15](https://www-v2.querypie.com/privacy-policy/26-01-15) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 19 11 29 | [/privacy-policy-ko/19-11-29](https://www.querypie.com/privacy-policy-ko/19-11-29) | [/ko/privacy-policy/19-11-29](https://www-v2.querypie.com/ko/privacy-policy/19-11-29) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 21 03 30 | [/privacy-policy-ko/21-03-30](https://www.querypie.com/privacy-policy-ko/21-03-30) | [/ko/privacy-policy/21-03-30](https://www-v2.querypie.com/ko/privacy-policy/21-03-30) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 22 01 12 | [/privacy-policy-ko/22-01-12](https://www.querypie.com/privacy-policy-ko/22-01-12) | [/ko/privacy-policy/22-01-12](https://www-v2.querypie.com/ko/privacy-policy/22-01-12) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 22 06 06 | [/privacy-policy-ko/22-06-06](https://www.querypie.com/privacy-policy-ko/22-06-06) | [/ko/privacy-policy/22-06-06](https://www-v2.querypie.com/ko/privacy-policy/22-06-06) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 22 10 11 | [/privacy-policy-ko/22-10-11](https://www.querypie.com/privacy-policy-ko/22-10-11) | [/ko/privacy-policy/22-10-11](https://www-v2.querypie.com/ko/privacy-policy/22-10-11) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 23 08 25 | [/privacy-policy-ko/23-08-25](https://www.querypie.com/privacy-policy-ko/23-08-25) | [/ko/privacy-policy/23-08-25](https://www-v2.querypie.com/ko/privacy-policy/23-08-25) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 23 09 22 | [/privacy-policy-ko/23-09-22](https://www.querypie.com/privacy-policy-ko/23-09-22) | [/ko/privacy-policy/23-09-22](https://www-v2.querypie.com/ko/privacy-policy/23-09-22) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 24 06 07 | [/privacy-policy-ko/24-06-07](https://www.querypie.com/privacy-policy-ko/24-06-07) | [/ko/privacy-policy/24-06-07](https://www-v2.querypie.com/ko/privacy-policy/24-06-07) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 24 09 30 | [/privacy-policy-ko/24-09-30](https://www.querypie.com/privacy-policy-ko/24-09-30) | [/ko/privacy-policy/24-09-30](https://www-v2.querypie.com/ko/privacy-policy/24-09-30) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 24 11 29 | [/privacy-policy-ko/24-11-29](https://www.querypie.com/privacy-policy-ko/24-11-29) | [/ko/privacy-policy/24-11-29](https://www-v2.querypie.com/ko/privacy-policy/24-11-29) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 25 06 05 | [/privacy-policy-ko/25-06-05](https://www.querypie.com/privacy-policy-ko/25-06-05) | [/ko/privacy-policy/25-06-05](https://www-v2.querypie.com/ko/privacy-policy/25-06-05) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 25 06 10 | [/privacy-policy-ko/25-06-10](https://www.querypie.com/privacy-policy-ko/25-06-10) | [/ko/privacy-policy/25-06-10](https://www-v2.querypie.com/ko/privacy-policy/25-06-10) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 25 07 15 | [/privacy-policy-ko/25-07-15](https://www.querypie.com/privacy-policy-ko/25-07-15) | [/ko/privacy-policy/25-07-15](https://www-v2.querypie.com/ko/privacy-policy/25-07-15) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 25 07 28 | [/privacy-policy-ko/25-07-28](https://www.querypie.com/privacy-policy-ko/25-07-28) | [/ko/privacy-policy/25-07-28](https://www-v2.querypie.com/ko/privacy-policy/25-07-28) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 25 09 08 | [/privacy-policy-ko/25-09-08](https://www.querypie.com/privacy-policy-ko/25-09-08) | [/ko/privacy-policy/25-09-08](https://www-v2.querypie.com/ko/privacy-policy/25-09-08) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 25 10 21 | [/privacy-policy-ko/25-10-21](https://www.querypie.com/privacy-policy-ko/25-10-21) | [/ko/privacy-policy/25-10-21](https://www-v2.querypie.com/ko/privacy-policy/25-10-21) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 25 12 03 | [/privacy-policy-ko/25-12-03](https://www.querypie.com/privacy-policy-ko/25-12-03) | [/ko/privacy-policy/25-12-03](https://www-v2.querypie.com/ko/privacy-policy/25-12-03) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| privacy policy ko > 26 01 15 | [/privacy-policy-ko/26-01-15](https://www.querypie.com/privacy-policy-ko/26-01-15) | [/ko/privacy-policy/26-01-15](https://www-v2.querypie.com/ko/privacy-policy/26-01-15) | 버전별 문서는 유지되지만 경로 체계가 locale prefix 기반으로 변경되었습니다. |
| terms of service en | [/terms-of-service-en](https://www.querypie.com/terms-of-service-en) | [/terms-of-service](https://www-v2.querypie.com/terms-of-service) | legacy 언어별 경로에서 locale prefix 기반 경로로 정리되었습니다. |
| terms of service ja | [/terms-of-service-ja](https://www.querypie.com/terms-of-service-ja) | [/ja/terms-of-service](https://www-v2.querypie.com/ja/terms-of-service) | legacy 언어별 경로에서 locale prefix 기반 경로로 정리되었습니다. |
| terms of service ko | [/terms-of-service-ko](https://www.querypie.com/terms-of-service-ko) | [/ko/terms-of-service](https://www-v2.querypie.com/ko/terms-of-service) | legacy 언어별 경로에서 locale prefix 기반 경로로 정리되었습니다. |
