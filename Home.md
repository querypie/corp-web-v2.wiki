# corp-web-v2 위키

corp-web-v2 관련 현황 분석, 이관 계획, redirect 규칙, 문서 참고 순서를 정리하는 홈입니다.

## 문서 언어 원칙

- 이 위키의 신규 계획/분석 문서는 한국어를 기본으로 작성합니다.
- 이미 작성된 문서도 순차적으로 한국어 기준으로 정비합니다.
- 진행 중인 큰 작업은 주요 단계마다 관련 위키 문서를 업데이트하여, 현재 상태와 다음 단계가 보이도록 유지합니다.

## 어디서부터 읽어야 하나요?

### 1. 가장 먼저 읽을 문서

- [[querypie-com-Migration-Inventory-and-Execution-Plan]]
  - 현재 기준 문서입니다.
  - 기존의 readiness 진단, scope 정의, execution plan을 하나로 통합했습니다.
  - `querypie.com` 전체 이관을
    - 콘텐츠 관점
    - 기능 관점
    두 축으로 나누어 현재 상태와 상위 계획을 함께 볼 수 있습니다.

### 2. redirect / 404 대응을 볼 문서

- [[404-Prevention-Redirect-Rules]]
  - cutover 전후 404를 줄이기 위한 redirect 규칙 문서입니다.
  - legacy permalink, white-paper, blog, resources/learn, chat/publication, product alias 등을 어떻게 처리할지 정리했습니다.

### 3. 콘텐츠 세부 inventory를 볼 문서

- [[querypie-com-Content-Migration-Comparison-Table]]
  - 콘텐츠 inventory 허브 문서입니다.
- [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- [[querypie-com-Legal-Content-Migration-Comparison-Table]]
- [[querypie-com-Content-Migration-Type-Strategy]]

### 4. 통합 전 문서

아래 문서들은 현재는 참조용으로만 남아 있습니다.
- [[querypie-com-Full-Migration-Scope-and-Priorities]]
- [[corp-web-v2-Replacement-Readiness-Audit]]

## 권장 읽기 순서

1. [[querypie-com-Migration-Inventory-and-Execution-Plan]]
2. [[404-Prevention-Redirect-Rules]]
3. [[querypie-com-Content-Migration-Comparison-Table]]
4. 필요한 family별 comparison table
5. 필요하면 통합 전 참조 문서

## 문서별 용도 요약

### [[querypie-com-Migration-Inventory-and-Execution-Plan]]
용도:
- 현재 상태 파악
- 콘텐츠 관점 / 기능 관점 분리
- 핵심 blocker 확인
- 단계별 실행 순서 확인

### [[404-Prevention-Redirect-Rules]]
용도:
- 레거시 URL이 새 사이트에서 404 나는 문제를 줄이기 위한 구현 기준
- redirect 우선순위와 예외 규칙 정리

### [[querypie-com-Content-Migration-Comparison-Table]]
용도:
- 콘텐츠 inventory 허브
- family별 상세 comparison table로 이동

### [[querypie-com-Full-Migration-Scope-and-Priorities]]
용도:
- 통합 전 범위/우선순위 문서 보존본

### [[corp-web-v2-Replacement-Readiness-Audit]]
용도:
- 통합 전 readiness 진단 문서 보존본

## 현재 진행 상태

현재까지 완료:
- `querypie.com` 전체 이관을 기본 목표로 재정의
- 레거시(`corp-web-app` + `corp-web-contents`)와 `corp-web-v2` 현황 비교
- 주요 gap 정리
- 404 방지 redirect 규칙 초안 정리
- 콘텐츠 comparison table 정리
- 중복되던 계획/진단 문서를 1개의 기준 문서로 통합

다음 큰 단계:
- Solutions migration plan 구체화
- Search migration plan 구체화
- permalink / redirect exact mapping 정리
- P0 family별 implementation tracking 연결

## 기타 문서

- [[MDX]]
  - MDX 관련 참고 문서
