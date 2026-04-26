# querypie.com 콘텐츠 이관 형식 전략: 정적 페이지 vs MDX

최종 업데이트: 2026-04-26

관련 문서:
- [[querypie-com-Content-Migration-Comparison-Table]]
- [[querypie-com-Demo-Content-Migration-Comparison-Table]]
- [[querypie-com-Blog-Content-Migration-Comparison-Table]]
- [[querypie-com-White-Paper-Content-Migration-Comparison-Table]]
- [[querypie-com-Legal-Content-Migration-Comparison-Table]]

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `12bab42d798dcc7e499254f755aac06142a4c6f7`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

## 결론

네, legacy public 콘텐츠 전체는 아래 두 가지 형식만으로 이관 가능합니다.

1. `정적 페이지`
   - `page.tsx`와 공용/전용 UX 컴포넌트를 조합해 구현하는 방식
2. `MDX`
   - 본문은 MDX로 기술하고, 필요한 경우 공통 컴포넌트(CTA, 이미지, 표, embed, callout 등)를 삽입하는 방식

핵심은 "콘텐츠 본문을 어떻게 저술하느냐"와 "페이지 자체가 기능/레이아웃 중심이냐"를 분리해서 보는 것입니다.
redirect, download alias, locale fallback, gating wrapper 같은 라우팅 보조 요소는 제3의 콘텐츠 형식이 아니라 위 두 형식을 감싸는 전달 방식으로 보면 됩니다.

## 왜 두 가지 형식이면 충분한가

### 1. 정적 페이지가 맡아야 하는 영역이 명확합니다

다음과 같은 경우는 MDX보다 정적 페이지가 적합합니다.

- 홈, 플랜, 회사 소개처럼 hero/section/CTA 조합이 페이지별로 크게 다른 경우
- 검색, 문의, community-license처럼 상호작용이나 상태 관리가 핵심인 경우
- solutions처럼 제품 포지셔닝과 전환 UX가 본문보다 중요한 경우
- 목록/탐색 페이지처럼 카드 리스트, 필터, 카테고리 UI가 중심인 경우

### 2. 나머지 detail/document 성격 콘텐츠는 대부분 MDX로 수렴합니다

다음과 같은 경우는 MDX가 적합합니다.

- blog / white paper / webinar / use case처럼 본문 중심인 콘텐츠
- documentation article처럼 제목, 요약, 이미지, 표, CTA 정도로 충분한 콘텐츠
- legal 문서처럼 버전 관리와 locale 분기가 중요하지만 구조 자체는 문서형인 콘텐츠
- feature walkthrough처럼 여러 페이지가 같은 레이아웃을 공유하는 콘텐츠

### 3. "MDX + 공통 UX 컴포넌트" 조합이 중간지대를 흡수합니다

완전한 article도 아니고 완전한 bespoke page도 아닌 콘텐츠가 있습니다.
예를 들어 webinar, demo feature, white paper landing 본문 안에는 아래 요소가 들어갈 수 있습니다.

- 영상 embed
- 다운로드 CTA
- 관련 콘텐츠 카드
- 비교 표
- callout / note / badge
- 제품 스크린샷 갤러리

이런 요소는 페이지마다 `page.tsx`를 새로 만드는 대신, MDX에서 공통 컴포넌트를 호출하는 방식으로 흡수할 수 있습니다.
따라서 "본문은 MDX, UX는 재사용 컴포넌트"라는 구조를 잡으면 콘텐츠 수가 많아져도 유지보수가 쉬워집니다.

## 형식 선택 기준

| 판단 질문 | 추천 형식 | 이유 |
| --- | --- | --- |
| 페이지 고유의 hero/section/CTA 조합이 핵심인가? | 정적 페이지 | 레이아웃 자체가 콘텐츠의 일부이기 때문 |
| 검색, 필터, 폼, 상태 관리가 필요한가? | 정적 페이지 | 기능성 UI가 중심이기 때문 |
| 여러 문서를 같은 레이아웃으로 반복 발행하는가? | MDX | 공통 템플릿 + 본문 분리 효과가 큼 |
| 본문이 텍스트/이미지/표/CTA 중심인가? | MDX | 저술과 번역, diff 관리에 유리 |
| download/redirect는 본문이 아니라 전달 방식인가? | 원본 본문 형식 따름 | 별도 형식으로 분리할 필요가 없음 |

## 형식별 장단점

### 1. 정적 페이지

장점:
- 페이지별 UX를 자유롭게 설계할 수 있습니다.
- 검색, 문의, 탭, 토글, 필터 등 기능성 요구사항을 넣기 쉽습니다.
- 마케팅 랜딩 페이지처럼 레이아웃 자체가 메시지인 경우에 강합니다.
- SEO 메타, 실험, 컴포넌트 배치 최적화를 세밀하게 제어하기 쉽습니다.

단점:
- 페이지 수가 많아질수록 구현/리뷰 비용이 빠르게 증가합니다.
- locale별 카피 diff가 코드 안으로 들어오면 유지보수가 어려워집니다.
- 유사한 detail 페이지를 많이 만들 때 중복이 생기기 쉽습니다.
- 비개발자가 본문을 수정하기 어렵습니다.

적합한 대표 범주:
- home
- company 정적 페이지
- plans
- demo/documentation listing
- solutions
- search
- community-license
- cookie preference

### 2. MDX

장점:
- 본문 작성, 리뷰, 번역, diff 관리가 쉽습니다.
- blog / white paper / webinar / documentation처럼 대량 발행에 유리합니다.
- 공통 레이아웃과 공통 컴포넌트를 재사용하기 좋습니다.
- 콘텐츠 중심 작업을 코드 변경과 어느 정도 분리할 수 있습니다.

단점:
- 페이지별 고유 UX가 많아질수록 MDX만으로는 구조가 어색해질 수 있습니다.
- 컴포넌트 카탈로그가 부족하면 authoring 규칙이 흔들릴 수 있습니다.
- 너무 많은 bespoke component를 MDX에 주입하면 오히려 추상화 비용이 커집니다.
- 검색/폼/복잡한 상태 기반 인터랙션에는 부적합합니다.

적합한 대표 범주:
- documentation detail
- demo detail
- blog
- white paper
- 대부분의 legal document

## 이번 inventory 기준 추천 집계

- 총 legacy public 비교 행 수: `210`
- `정적 페이지`: `22`
- `MDX`: `188`

범주별로 보면:

- 핵심/정적 콘텐츠: 대부분 `정적 페이지`
- demo detail: 전부 `MDX`
- documentation detail: 전부 `MDX`
- blog: 전부 `MDX`
- white paper: 전부 `MDX`
- solutions: 전부 `정적 페이지`
- legal: `cookie preference`만 `정적 페이지`, 나머지는 `MDX`

## 예외와 운영 메모

### 1. download 경로는 별도 형식으로 분리하지 않는 것이 좋습니다

white paper나 demo의 `download` 하위 경로는 별도 콘텐츠 유형이 아니라 원문 detail을 전달하는 보조 경로로 보는 편이 단순합니다.
따라서 본문이 MDX라면 download path도 MDX 콘텐츠의 파생 라우트로 취급하는 것이 맞습니다.

### 2. redirect endpoint도 별도 콘텐츠 형식이 아닙니다

legacy 경로를 새 경로로 보내는 redirect는 SEO/호환성 레이어입니다.
콘텐츠 저작 형식과는 분리해서 관리하는 편이 좋습니다.

### 3. legal은 장기적으로 MDX 또는 파일 기반 문서 포맷으로 수렴시키는 편이 유리합니다

현재처럼 HTML/상수/버전 파일이 혼재해도 public 문서 성격 자체는 MDX 쪽에 가깝습니다.
특히 버전 비교, locale별 diff, 향후 개정 이력 추적을 생각하면 문서형 포맷으로 모으는 편이 낫습니다.

## 최종 권고

실행 전략은 아래처럼 가져가는 것이 가장 단순합니다.

1. `정적 페이지`
   - home, solutions, plans, company, search, community-license, listing 계열에 한정합니다.
2. `MDX`
   - demo/detail, documentation/detail, blog, white paper, legal document에 우선 적용합니다.
3. `공통 컴포넌트 카탈로그`
   - MDX 본문 안에서 재사용할 CTA, embed, gallery, callout, table 스타일을 먼저 정리합니다.

이렇게 하면 콘텐츠 대부분은 MDX로 빠르게 이관하면서도, 전환 UX가 중요한 페이지는 정적 페이지로 품질을 유지할 수 있습니다.
