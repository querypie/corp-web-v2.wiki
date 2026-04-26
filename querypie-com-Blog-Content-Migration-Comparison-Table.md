# querypie.com Blog 콘텐츠 비교 테이블

최종 업데이트: 2026-04-27

원본 기준 문서: [[querypie-com-Content-Migration-Comparison-Table]]

## Source of truth

- `corp-web-v2` latest main SHA: `5525157373153dfde64c65cd382d1b3bdaab2644`
- `corp-web-contents` latest main SHA: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

## 집계 요약

- legacy blog ID 수: `27`
- v2 blog MDX ID 수: `27`
- 미매핑 legacy blog ID: `없음`

## 추천 이관 유형 요약

- `MDX`: `27`

## 문서 목적

- legacy `features/documentation/blog/**` 계열만 분리한 비교 문서입니다.
- `corp-web-v2`는 `/blog/:id/:slug` 공개 detail route와 `src/content/mdx/blog/<id>/*.mdx` 기준으로 확인했습니다.
- `/features/documentation/**`는 legacy 경로이므로 구현 완료 근거로 사용하지 않습니다.
- 이전 표의 `28`, `29` 행은 latest `corp-web-contents` main 기준 source ID 집합에 없어서 제거했습니다.

## 비교 테이블

| 기존 웹사이트 path link | 새 웹사이트 path link | 추천 이관 유형 | 메모 노트 |
| --- | --- | --- | --- |
| [/features/documentation/blog/1/agentless-philosophy](https://www.querypie.com/features/documentation/blog/1/agentless-philosophy) | [/blog/1/agentless-philosophy](https://stage-v2.querypie.com/blog/1/agentless-philosophy) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/2/querypie-cracking-global-markets](https://www.querypie.com/features/documentation/blog/2/querypie-cracking-global-markets) | [/blog/2/querypie-cracking-global-markets](https://stage-v2.querypie.com/blog/2/querypie-cracking-global-markets) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/3/querypie-team-success-secrets](https://www.querypie.com/features/documentation/blog/3/querypie-team-success-secrets) | [/blog/3/querypie-team-success-secrets](https://stage-v2.querypie.com/blog/3/querypie-team-success-secrets) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/4/multi-cloud-kubernetes-access-control](https://www.querypie.com/features/documentation/blog/4/multi-cloud-kubernetes-access-control) | [/blog/4/multi-cloud-kubernetes-access-control](https://stage-v2.querypie.com/blog/4/multi-cloud-kubernetes-access-control) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/5/technology-humanity-convergence](https://www.querypie.com/features/documentation/blog/5/technology-humanity-convergence) | [/blog/5/technology-humanity-convergence](https://stage-v2.querypie.com/blog/5/technology-humanity-convergence) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/6/integration-connection-paradigm](https://www.querypie.com/features/documentation/blog/6/integration-connection-paradigm) | [/blog/6/integration-connection-paradigm](https://stage-v2.querypie.com/blog/6/integration-connection-paradigm) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/7/command-bypass-prevention-control](https://www.querypie.com/features/documentation/blog/7/command-bypass-prevention-control) | [/blog/7/command-bypass-prevention-control](https://stage-v2.querypie.com/blog/7/command-bypass-prevention-control) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/8/querypie-product-managers](https://www.querypie.com/features/documentation/blog/8/querypie-product-managers) | [/blog/8/querypie-product-managers](https://stage-v2.querypie.com/blog/8/querypie-product-managers) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/9/data-discovery-privacy-management](https://www.querypie.com/features/documentation/blog/9/data-discovery-privacy-management) | [/blog/9/data-discovery-privacy-management](https://stage-v2.querypie.com/blog/9/data-discovery-privacy-management) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/10/customer-centric-tpm-life](https://www.querypie.com/features/documentation/blog/10/customer-centric-tpm-life) | [/blog/10/customer-centric-tpm-life](https://stage-v2.querypie.com/blog/10/customer-centric-tpm-life) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/11/seamless-figma-querypie-collaboration](https://www.querypie.com/features/documentation/blog/11/seamless-figma-querypie-collaboration) | [/blog/11/seamless-figma-querypie-collaboration](https://stage-v2.querypie.com/blog/11/seamless-figma-querypie-collaboration) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/12/internal-data-leaks](https://www.querypie.com/features/documentation/blog/12/internal-data-leaks) | [/blog/12/internal-data-leaks](https://stage-v2.querypie.com/blog/12/internal-data-leaks) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/13/what-businesses-can-learn-from-sentiment-analysis](https://www.querypie.com/features/documentation/blog/13/what-businesses-can-learn-from-sentiment-analysis) | [/blog/13/what-businesses-can-learn-from-sentiment-analysis](https://stage-v2.querypie.com/blog/13/what-businesses-can-learn-from-sentiment-analysis) | MDX | 매핑 완료 · locales: en |
| [/features/documentation/blog/14/data-observability](https://www.querypie.com/features/documentation/blog/14/data-observability) | [/blog/14/data-observability](https://stage-v2.querypie.com/blog/14/data-observability) | MDX | 매핑 완료 · locales: en |
| [/features/documentation/blog/15/zero-trust-security](https://www.querypie.com/features/documentation/blog/15/zero-trust-security) | [/blog/15/zero-trust-security](https://stage-v2.querypie.com/blog/15/zero-trust-security) | MDX | 매핑 완료 · locales: en |
| [/features/documentation/blog/16/healthcare-data-security](https://www.querypie.com/features/documentation/blog/16/healthcare-data-security) | [/blog/16/healthcare-data-security](https://stage-v2.querypie.com/blog/16/healthcare-data-security) | MDX | 매핑 완료 · locales: en |
| [/features/documentation/blog/17/privileged-access-management-pam](https://www.querypie.com/features/documentation/blog/17/privileged-access-management-pam) | [/blog/17/privileged-access-management-pam](https://stage-v2.querypie.com/blog/17/privileged-access-management-pam) | MDX | 매핑 완료 · locales: en |
| [/features/documentation/blog/18/why-is-sso-important](https://www.querypie.com/features/documentation/blog/18/why-is-sso-important) | [/blog/18/why-is-sso-important](https://stage-v2.querypie.com/blog/18/why-is-sso-important) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/19/optimize-ec2-costs](https://www.querypie.com/features/documentation/blog/19/optimize-ec2-costs) | [/blog/19/optimize-ec2-costs](https://stage-v2.querypie.com/blog/19/optimize-ec2-costs) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/20/nextjs-server-action-security](https://www.querypie.com/features/documentation/blog/20/nextjs-server-action-security) | [/blog/20/nextjs-server-action-security](https://stage-v2.querypie.com/blog/20/nextjs-server-action-security) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/21/why-we-need-ai-red-teaming](https://www.querypie.com/features/documentation/blog/21/why-we-need-ai-red-teaming) | [/blog/21/why-we-need-ai-red-teaming](https://stage-v2.querypie.com/blog/21/why-we-need-ai-red-teaming) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/22/ai-agent-security-replit-case](https://www.querypie.com/features/documentation/blog/22/ai-agent-security-replit-case) | [/blog/22/ai-agent-security-replit-case](https://stage-v2.querypie.com/blog/22/ai-agent-security-replit-case) | MDX | 매핑 완료 · locales: en/ja/ko |
| [/features/documentation/blog/23/querypie-payroll-partnership](https://www.querypie.com/features/documentation/blog/23/querypie-payroll-partnership) | [/ja/blog/23/querypie-payroll-partnership](https://stage-v2.querypie.com/ja/blog/23/querypie-payroll-partnership) | MDX | 매핑 완료 · locales: ja |
| [/features/documentation/blog/24/top-pam-solutions](https://www.querypie.com/features/documentation/blog/24/top-pam-solutions) | [/blog/24/top-pam-solutions](https://stage-v2.querypie.com/blog/24/top-pam-solutions) | MDX | 매핑 완료 · locales: en/ko |
| [/features/documentation/blog/25/terrasky-mitoco-buddy](https://www.querypie.com/features/documentation/blog/25/terrasky-mitoco-buddy) | [/ja/blog/25/terrasky-mitoco-buddy](https://stage-v2.querypie.com/ja/blog/25/terrasky-mitoco-buddy) | MDX | 매핑 완료 · locales: ja |
| [/features/documentation/blog/26/mitoco-buddy-release](https://www.querypie.com/features/documentation/blog/26/mitoco-buddy-release) | [/ja/blog/26/mitoco-buddy-release](https://stage-v2.querypie.com/ja/blog/26/mitoco-buddy-release) | MDX | 매핑 완료 · locales: ja |
| [/features/documentation/blog/27/shadow-ai-risk-cxo-countermeasures](https://www.querypie.com/features/documentation/blog/27/shadow-ai-risk-cxo-countermeasures) | [/ja/blog/27/shadow-ai-risk-cxo-countermeasures](https://stage-v2.querypie.com/ja/blog/27/shadow-ai-risk-cxo-countermeasures) | MDX | 매핑 완료 · locales: ja |
