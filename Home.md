# corp-web-v2 위키

corp-web-v2 관련 현황 분석, 이관 계획, redirect 규칙, 문서 참고 순서를 정리하는 홈입니다.

## 문서 언어 원칙

- 이 위키의 신규 계획/분석 문서는 한국어를 기본으로 작성합니다.
- 이미 작성된 문서도 순차적으로 한국어 기준으로 정비합니다.
- 진행 중인 큰 작업은 주요 단계마다 관련 위키 문서를 업데이트하여, 현재 상태와 다음 단계가 보이도록 유지합니다.

## 어디서부터 읽어야 하나요?

### 1. 가장 먼저 읽을 문서

- [[querypie-com-Migration-Inventory-and-Execution-Plan]]
  - 현재 기준으로 가장 중요한 기준 문서입니다.
  - `querypie.com` 전체를 `corp-web-v2`로 이관한다는 목표 아래,
    - 현재 구현 상태
    - 레거시 범위
    - 핵심 gap
    - 단계별 실행 계획
    을 한 번에 볼 수 있습니다.

### 2. 그 다음 읽을 문서

- [[querypie-com-Full-Migration-Scope-and-Priorities]]
  - 이번 작업의 범위를 어떻게 정의할지 정리한 문서입니다.
  - 핵심 원칙은 다음과 같습니다.
    - 기본은 “모든 페이지/기능 이관”
    - `corp-web-v2`의 핵심 개선 축은
      1) 레포 통합/운영 효율 개선
      2) 디자인 개편
    - 제외할 기능은 나중에 별도 리뷰 후 판단

### 3. redirect / 404 대응을 볼 문서

- [[404-Prevention-Redirect-Rules]]
  - cutover 전후 404를 줄이기 위한 redirect 규칙 문서입니다.
  - legacy permalink, white-paper, blog, resources/learn, chat/publication, product alias 등을 어떻게 처리할지 정리했습니다.

### 4. 초기 진단 문서

- [[corp-web-v2-Replacement-Readiness-Audit]]
  - 초기 replacement readiness 진단 문서입니다.
  - 왜 아직 full cutover가 이른지, 어떤 근거로 판단했는지 요약돼 있습니다.
  - 이후 문서들의 출발점으로 보면 됩니다.

## 권장 읽기 순서

1. [[querypie-com-Migration-Inventory-and-Execution-Plan]]
2. [[querypie-com-Full-Migration-Scope-and-Priorities]]
3. [[404-Prevention-Redirect-Rules]]
4. [[corp-web-v2-Replacement-Readiness-Audit]]

## 문서별 용도 요약

### [[querypie-com-Migration-Inventory-and-Execution-Plan]]
용도:
- 현재 상태 파악
- 무엇이 빠져 있는지 확인
- 다음 실행 단계 확인

### [[querypie-com-Full-Migration-Scope-and-Priorities]]
용도:
- “무엇을 이관 대상으로 볼 것인가?”를 정함
- 우선순위 기준을 맞춤
- 제외 후보를 review-needed / likely-excludable로 분류

### [[404-Prevention-Redirect-Rules]]
용도:
- 레거시 URL이 새 사이트에서 404 나는 문제를 줄이기 위한 구현 기준
- redirect 우선순위와 예외 규칙 정리

### [[corp-web-v2-Replacement-Readiness-Audit]]
용도:
- 초기 진단 배경 확인
- 운영 로그 / 검색 / 트래픽 근거 확인

## 현재 진행 상태

현재까지 완료:
- `querypie.com` 전체 이관을 기본 목표로 재정의
- 레거시(`corp-web-app` + `corp-web-contents`)와 `corp-web-v2` 현황 비교
- 주요 gap 정리
- 404 방지 redirect 규칙 초안 정리
- 위키 문서 체계와 읽기 순서 정리

다음 큰 단계:
- `querypie.com`의 페이지/기능 inventory를 row-by-row로 정리하는 문서 작성
- 이후 family 단위로 review-needed 항목을 사용자와 함께 판별

## 기타 문서

- [[MDX]]
  - MDX 관련 참고 문서
