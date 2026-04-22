# MDX

corp-web-v2 에서 MDX 기반으로 노출되는 문서형 컨텐츠의 테스트 URL 정리입니다.

기준
- Stage base URL: `https://stage-v2.querypie.com`
- Production docs base URL: `https://www.querypie.com`
- 확인 기준: `src/app/[locale]/blog/[id]/[[...rest]]/page.tsx`, `src/app/[locale]/white-paper/[id]/[[...rest]]/page.tsx`, `src/content/mdx/**`

## URL 패턴

### Blog
- Production: `https://www.querypie.com/features/documentation/blog/{id}/{slug}`
- Stage (en): `https://stage-v2.querypie.com/blog/{id}/{slug}`
- Stage (ko): `https://stage-v2.querypie.com/ko/blog/{id}/{slug}`
- Stage (ja): `https://stage-v2.querypie.com/ja/blog/{id}/{slug}`

### White Paper
- Production: `https://www.querypie.com/features/documentation/white-paper/{id}/{slug}`
- Stage (en): `https://stage-v2.querypie.com/white-paper/{id}/{slug}`
- Stage (ko): `https://stage-v2.querypie.com/ko/white-paper/{id}/{slug}`
- Stage (ja): `https://stage-v2.querypie.com/ja/white-paper/{id}/{slug}`

## 현재 MDX 기반으로 확인된 컨텐츠

로컬 소스 기준으로 현재 MDX 파일이 존재하는 대상은 아래와 같습니다.
- Blog: 1, 20
- White Paper: 1, 2

### Blog

- ID 1
  - Title: Why QueryPie Stands Firm on Its Agentless Philosophy
  - Production URL: https://www.querypie.com/features/documentation/blog/1/agentless-philosophy
  - Stage URL: https://stage-v2.querypie.com/blog/1/agentless-philosophy
- ID 20
  - Title: Next.js Server Action and Frontend Security
  - Production URL: https://www.querypie.com/features/documentation/blog/20/nextjs-server-action-security
  - Stage URL: https://stage-v2.querypie.com/blog/20/nextjs-server-action-security

### White Paper

- ID 1
  - Title: Improving Personal Data Identification and Analysis with AI
  - Production URL: https://www.querypie.com/features/documentation/white-paper/1/personal-data-identification-analysis-ai
  - Stage URL: https://stage-v2.querypie.com/white-paper/1/personal-data-identification-analysis-ai
- ID 2
  - Title: Shell Native Command Control through SSH Proxy Architecture
  - Production URL: https://www.querypie.com/features/documentation/white-paper/2/shell-native-command-control-ssh-proxy-architecture
  - Stage URL: https://stage-v2.querypie.com/white-paper/2/shell-native-command-control-ssh-proxy-architecture

## 다국어 테스트용 URL

### Blog 1
- en: https://stage-v2.querypie.com/blog/1/agentless-philosophy
- ko: https://stage-v2.querypie.com/ko/blog/1/agentless-philosophy
- ja: https://stage-v2.querypie.com/ja/blog/1/agentless-philosophy

### Blog 20
- en: https://stage-v2.querypie.com/blog/20/nextjs-server-action-security
- ko: https://stage-v2.querypie.com/ko/blog/20/nextjs-server-action-security
- ja: https://stage-v2.querypie.com/ja/blog/20/nextjs-server-action-security

### White Paper 1
- en: https://stage-v2.querypie.com/white-paper/1/personal-data-identification-analysis-ai
- ko: https://stage-v2.querypie.com/ko/white-paper/1/personal-data-identification-analysis-ai
- ja: https://stage-v2.querypie.com/ja/white-paper/1/personal-data-identification-analysis-ai

### White Paper 2
- en: https://stage-v2.querypie.com/white-paper/2/shell-native-command-control-ssh-proxy-architecture
- ko: https://stage-v2.querypie.com/ko/white-paper/2/shell-native-command-control-ssh-proxy-architecture
- ja: https://stage-v2.querypie.com/ja/white-paper/2/shell-native-command-control-ssh-proxy-architecture

## 참고
- English 기본 locale 은 `/en` prefix 없이 노출됩니다.
- Korean/Japanese 는 각각 `/ko`, `/ja` prefix 를 사용합니다.
- Stage URL 4개 대표 경로는 실제로 `200 OK` 응답을 확인했습니다.
- Production sitemap 상에는 blog/white-paper 문서가 더 많이 존재하지만, 현재 저장소의 `src/content/mdx/**` 기준으로 MDX 소스가 확인된 대상만 이 문서에 정리했습니다.
