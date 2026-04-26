# corp-web-v2 위키

corp-web-v2의 최신 이관 계획, 콘텐츠 현황, redirect 규칙을 보는 위키입니다.

## 먼저 읽을 문서

### 1. 기준 문서
- [[querypie-com-Migration-Inventory-and-Execution-Plan]]
  - 현재 위키의 중심 문서입니다.
  - `querypie.com` 전체 이관을
    - 콘텐츠 관점
    - 기능 관점
    두 축으로 정리합니다.
  - 현재 상태, 핵심 gap, 우선순위, 다음 단계까지 이 문서에서 함께 봅니다.

### 2. implementation plan 문서
- [[Solutions-Migration-Plan]]
  - Solutions family 복원 계획
- [[Search-Migration-Plan]]
  - `/search` public capability 복원 계획
- [[Permalink-and-Redirect-Exact-Mapping-Plan]]
  - row-level exact redirect 실행 계획

### 3. redirect / permalink 문서
- [[404-Prevention-Redirect-Rules]]
  - cutover 전후 404 방지 규칙
  - legacy permalink, alias, resources/learn, chat/publication 처리 기준

### 4. 콘텐츠 inventory 허브
- [[querypie-com-Content-Migration-Comparison-Table]]
  - 콘텐츠 migration 전체 요약 허브
- [[querypie-com-Content-Migration-Type-Strategy]]
  - `정적 페이지` vs `MDX` 기준 문서

## family별 상세 콘텐츠 문서
- [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- [[querypie-com-Legal-Content-Migration-Comparison-Table]]

## 권장 읽기 순서
1. [[querypie-com-Migration-Inventory-and-Execution-Plan]]
2. [[stage-v2-Content-E2E-Verification-Report]]
3. [[Solutions-Migration-Plan]]
4. [[Search-Migration-Plan]]
5. [[Permalink-and-Redirect-Exact-Mapping-Plan]]
6. [[404-Prevention-Redirect-Rules]]
7. [[querypie-com-Content-Migration-Comparison-Table]]
8. 필요한 family별 상세 comparison table
9. [[querypie-com-Content-Migration-Type-Strategy]]

## 문서 구조

### 계획 / 현황
- [[querypie-com-Migration-Inventory-and-Execution-Plan]]
- [[Solutions-Migration-Plan]]
- [[Search-Migration-Plan]]
- [[Permalink-and-Redirect-Exact-Mapping-Plan]]

### 검증 / E2E
- [[stage-v2-Content-E2E-Verification-Report]]

### redirect / cutover
- [[404-Prevention-Redirect-Rules]]

### 콘텐츠 inventory
- [[querypie-com-Content-Migration-Comparison-Table]]
- [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- [[querypie-com-Legal-Content-Migration-Comparison-Table]]
- [[querypie-com-Content-Migration-Type-Strategy]]

### 기타
- [[MDX]]
- [[Public-Content-URL-Naming-Convention]]

## 현재 기준 정리
- 중복되던 readiness / scope 문서는 삭제하고, 통합 기준 문서로 정리했습니다.
- 최신 판단은 항상 [[querypie-com-Migration-Inventory-and-Execution-Plan]] 기준으로 봅니다.
- 콘텐츠 상세 수치는 comparison table 문서 기준으로 봅니다.
- 세부 실행 계획은 Solutions / Search / exact redirect 문서로 분리했습니다.

## 다음 큰 단계
- Solutions 구현 tracking 연결
- Search 구현 tracking 연결
- exact redirect mapping table 실제 row 작성
- P0 family별 implementation status를 기준 문서에 주기적으로 반영
