# corp-web-v2 대체 준비도 진단

최종 업데이트: 2026-04-25

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `ce3007a72dab1e259cd8d6d62f1a7178506aac29`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

운영 근거:
- Vercel Runtime Logs (legacy production / v2 production)
- Google Search Console (`https://www.querypie.com/`, 최근 90일)
- Google Analytics GA4 (`QueryPie Homepage`, property `451239708`, 최근 90일)

## 이 문서의 질문

`corp-web-v2`가 지금 당장 `corp-web-app` + `corp-web-contents`를 대체할 준비가 되어 있는가?

## 짧은 결론

아직 아닙니다.

`corp-web-v2`는 기반이 좋고 상당 부분 구현되었지만, full replacement 관점에서는 다음이 부족합니다.
- Solutions parity
- Search parity
- historical permalink continuity
- tracking / analytics parity
- 전체 content migration closure

## 왜 아직 이르다고 판단했는가

## 1. Public route parity가 아직 완전하지 않음

legacy public surface에는 다음 family가 존재합니다.
- company
- features/demo
- features/documentation
- solutions
- search
- community license
- legal pages

하지만 latest `corp-web-v2`에는 아직
- real `solutions/*` route 없음
- real `search` route 없음
- Solutions navigation이 placeholder page를 사용

즉, 새 사이트가 아직 현재 public IA 전체를 받아내지 못합니다.

## 2. Content migration이 아직 완전히 닫히지 않음

관찰 기준:
- legacy demo / blog / whitepaper / 기타 article family 수량이 아직 더 많음
- `corp-web-v2`는 route skeleton과 상당수 콘텐츠는 있으나, 전체 parity는 아님

즉, “기반 구현 완료”와 “전체 사이트 대체 가능”은 아직 다른 상태입니다.

## 3. Tracking / observability parity가 부족함

legacy `corp-web-app`에는 code/패키지 기준으로 다음 신호가 있습니다.
- GA/analytics
- Hotjar
- search-related integration
- reporting 관련 integration

현재 `corp-web-v2`는 이 영역이 완전히 복원되지 않았습니다.

## 4. Legacy production이 여전히 실제 workload를 담당하고 있음

운영 로그 기준으로 현재 `www.querypie.com` 쪽은:
- 실제 traffic이 계속 흐르고 있음
- 다양한 404 path family가 관찰됨
- 일부 500 sample도 관찰됨

반면 `www-v2.querypie.com` 쪽은:
- 최근 production sample이 매우 제한적
- small static 200 sample 중심

즉, operational center of gravity는 아직 legacy입니다.

## 트래픽 / 검색 근거 요약

## Search Console

최근 90일 기준:
- clicks: `4,310`
- impressions: `317,772`
- CTR: `1.36%`

대표 상위 landing page 예시:
- `/`
- `/ja`
- `/features/documentation`
- `/ja/company/about-us`
- `/solutions/aip`
- `/api-docs.html`
- 여러 `/chat/publication/*`

의미:
- current visibility는 이미 구현된 일부 새 페이지만으로 설명되지 않음
- old path family continuity가 중요함

## Google Analytics

대표 top source/medium 기준으로 보면:
- direct 유입 비중 큼
- google organic 유입 비중 큼
- naver, bing, social/referral, LLM referral도 존재

의미:
- cutover는 단순 페이지 교체가 아니라 유입/전환 continuity를 같이 보장해야 함

## Vercel Runtime Logs

legacy production에서 반복적으로 보인 404 family 예시:
- `/features/documentation/white-paper*`
- `/resources/learn/*`
- `/blog/*`
- `/ko/chat/publication/*`
- `/en/company/bounty-program`
- `/ja/docs/ja/administrator-manual`

의미:
- redirect / historical permalink continuity 없이는 cutover 직후 404 문제가 더 커질 수 있음

## 당시 기준 핵심 blocker

- Solutions family 미구현
- Search 미구현
- Redirect / permalink continuity 미완
- tracking parity 미완
- 전체 콘텐츠 migration 미완

## 이 문서의 역할

이 문서는 “왜 아직 full cutover가 이른가”를 보여주는 초기 진단 문서입니다.

이후 상세 계획은 아래 문서를 따라갑니다.
- [[querypie-com-Full-Migration-Scope-and-Priorities]]
- [[querypie-com-Migration-Inventory-and-Execution-Plan]]
- [[404-Prevention-Redirect-Rules]]

## 결론

`corp-web-v2`는 replacement 후보로는 매우 유망하지만,
현재 시점의 판단은 다음과 같습니다.

- foundation은 좋다
- whole-site parity는 아직 아니다
- 따라서 지금의 우선순위는 domain switch가 아니라,
  full inventory 작성과 P0 parity closure다
