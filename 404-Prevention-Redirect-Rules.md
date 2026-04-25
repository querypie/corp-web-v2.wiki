# 404 방지를 위한 redirect 규칙

최종 업데이트: 2026-04-25

기준으로 사용한 커밋:
- `querypie/corp-web-v2` `origin/main`: `ce3007a72dab1e259cd8d6d62f1a7178506aac29`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

운영 근거:
- legacy production `www.querypie.com`의 최근 24시간 Vercel 404 샘플
- legacy route family 구조
- current `corp-web-v2` public route surface

## 목적

이 문서는 `corp-web-v2` cutover 전후에 예측 가능한 404를 줄이기 위해 필요한 redirect 규칙을 정리합니다.

이 문서는 다음 두 가지를 목표로 합니다.
- 실제 사용자가 접근하는 legacy URL을 가능한 한 새 사이트 또는 적절한 대체 경로로 연결
- scanner/probe 같은 garbage path는 redirect하지 않고 그대로 404/410으로 남김

## 핵심 원칙

1. exact article redirect가 가장 우선
2. exact mapping이 없으면 family-level canonical redirect 적용
3. locale 정보는 가능하면 보존
4. category/list fallback을 제공하여 불필요한 404를 줄임
5. probe/scanner path는 homepage나 product page로 redirect하지 않음

## 권장 status code

- `308`: canonical migration이 확정된 permanent redirect
- `307`: 임시 우회가 필요한 temporary redirect
- `410`: 자산/기능이 명확히 사라졌고 대체 가치가 없을 때
- `404`: scanner/probe/garbage path 유지

## 우선 적용해야 할 redirect family

## 1. Whitepaper family

관찰된 legacy 404 예시:
- `/features/documentation/white-paper`
- `/features/documentation/white-paper/form-3`
- `/features/documentation/white-paper/form-7`
- `/features/documentation/white-paper/10-qp-devsecops-pipeline`

규칙:
- `/:locale?/features/documentation/white-paper`
  -> `/:locale?/features/documentation?category=white-papers`
- `/:locale?/features/documentation/white-paper/:id/:slug?`
  -> `/:locale?/white-paper/:id/:slug?`
- `/:locale?/features/documentation/white-paper/form-:n`
  -> `/:locale?/features/documentation?category=white-papers`

비고:
- exact old slug를 tail로 유지할 수 있으면 유지
- ID가 `corp-web-v2`에 없으면 category fallback으로 보냄

## 2. resources/learn family

관찰된 legacy 404 예시:
- `/resources/learn/tutorials`
- `/resources/learn/documentation/ai-hub-introduction-download`
- `/en/resources/learn/tutorials/kac-form-2`

legacy 구조 힌트:
- `resources/learn/documentation`
- `resources/learn/demo`
- `resources/learn/tutorials/*`

규칙:
- `/:locale?/resources/learn/documentation`
  -> `/:locale?/features/documentation`
- `/:locale?/resources/learn/documentation/:slug`
  -> exact migrated destination 또는 `/:locale?/features/documentation`
- `/:locale?/resources/learn/demo`
  -> `/:locale?/features/demo`
- `/:locale?/resources/learn/tutorials`
  -> `/:locale?/features/documentation?category=manuals`
- `/:locale?/resources/learn/tutorials/:category/:slug`
  -> exact migrated destination 또는 `/:locale?/features/documentation?category=manuals`

## 3. Blog family

관찰된 legacy 404 예시:
- `/blog/querypie-the-data-governance-platform-becomes-okta-integration-network-partner-in-korea`
- `/blog/the-zero-trust-cybersecurity-model-explained`
- `/blog/drag-drop-resize-in-react-app/amp`
- `/blog/author/brant`
- `/archives/tag/electron`
- `/archives/tag/spring-validation`

규칙:
- `/:locale?/blog/:slug`
  -> exact migrated `/:locale?/blog/:id/:slug`
- `/:locale?/blog/:slug/amp`
  -> canonical article redirect 또는 `/:locale?/features/documentation?category=blogs`
- `/:locale?/blog/author/:author`
  -> `/:locale?/features/documentation?category=blogs`
- `/:locale?/archives/tag/:tag`
  -> `/:locale?/features/documentation?category=blogs`

추가 자산 규칙:
- `/blog/content/images/size/:variant/:year/:month/:rest*`
  -> 원본 자산이 있으면 원본으로 redirect, 없으면 `410`
- `/blog/content/images/:year/:month/:rest*`
  -> migrated asset이 있으면 redirect, 없으면 `410`

## 4. chat/publication family

관찰된 legacy 404 예시:
- `/ko/chat/publication/...`

legacy code 힌트:
- `/chat/publication/...`는 `app.querypie.com` 쪽으로 redirect 의도가 있었음

규칙:
- `/chat/publication/:path*`
  -> `https://app.querypie.com/chat/publication/:path*`
- `/:locale/chat/publication/:path*`
  -> `https://app.querypie.com/:locale/chat/publication/:path*`

비고:
- locale-prefixed variant까지 함께 처리해야 함
- 이 계열은 Search Console top page에도 나타나므로 우선순위가 높음

## 5. News / Company alias

관찰된 legacy 404 예시:
- `/en/news/okta`
- `/en/company/bounty-program`

규칙:
- `/:locale?/news/:slug`
  -> `/:locale?/company/news/:slug` 또는 `/:locale?/company/news`
- `/:locale?/company/bounty-program`
  -> `/:locale?/company/contact-us`

## 6. Product / Platform / Security alias

legacy public alias 예시:
- `/en/product/access-control`
- `/platform/security/database-access-controller`
- `/platform/security/system-access-controller`
- `/platform/security/kubernetes-access-controller`
- `/platform/security/web-access-controller`

현재 `corp-web-v2`는 real `solutions/*` page가 아직 부족하므로 임시 규칙이 필요합니다.

임시 규칙:
- `/:locale?/product/access-control`
  -> `/:locale?/plans?acp`
- `/:locale?/platform/security/database-access-controller`
  -> `/:locale?/plans?acp`
- `/:locale?/platform/security/system-access-controller`
  -> `/:locale?/plans?acp`
- `/:locale?/platform/security/kubernetes-access-controller`
  -> `/:locale?/plans?acp`
- `/:locale?/platform/security/web-access-controller`
  -> `/:locale?/plans?acp`

중요:
- 이는 temporary fallback이다.
- real `solutions/acp/*` route가 생기면 직접 solution page로 바꿔야 한다.

## 7. Webinar form pseudo-page

관찰된 404 예시:
- `/features/demo/webinars/form-1`

규칙:
- `/:locale?/features/demo/webinars/form-:n`
  -> `/:locale?/features/demo?category=webinars`

## 8. Locale / malformed-path cleanup

규칙:
- locale가 없는 old alias는 새 canonical locale behavior에 맞춰 정규화
- 잘못 encode된 leading quote 같은 경로는 sanitize 후 matcher 재시도
- 예: `/%E2%80%9C/features/demo/use-cases/24`
  -> sanitize 후 가능한 canonical route로 redirect
- `/javascript:...` 같은 pseudo path는 redirect하지 않고 `404`

## redirect하지 말아야 하는 경로

다음 family는 homepage나 product page로 redirect하지 않습니다.

예시:
- `/*.php`
- `/xmlrpc.php`
- `/.aws/*`
- `/_profiler/*`
- `/admin/phpinfo.php`
- `/phpinfo*`
- `/test.php`
- 기타 scanner/probe path

권장 처리:
- `404` 또는 `410`

이유:
- analytics 오염 방지
- soft-404 SEO 문제 방지
- real page에 불필요한 noise 유입 방지

## 구현 방식 권장

3계층으로 구현하는 것이 좋습니다.

### Layer 1. Exact mapping table

용도:
- high-value article permalink 보존
- old slug -> new route 직접 연결

예시 대상:
- blog
- whitepaper
- resources/learn article
- top GSC landing page 중 구조가 바뀐 경로

### Layer 2. Family pattern rule

용도:
- whitepaper root
- resources/learn alias
- chat/publication
- news/company alias
- product/platform/security alias

### Layer 3. Catch-all runtime 404 observability

용도:
- 남은 unmatched path를 runtime-visible 404로 남겨 cutover 이후 triage 가능하게 함

## cutover 전 체크리스트

- blog exact redirect map 생성
- whitepaper exact redirect map 생성
- resources/learn mapping 또는 fallback 확정
- locale-prefixed chat/publication redirect 구현
- product/platform/security temporary redirect 구현
- news alias redirect 구현
- scanner/probe no-redirect rule 구현
- top 404 family 수동 검증
- preview 환경에서 status code / destination 확인
- catch-all runtime 404 logging 준비

## 가장 먼저 구현할 redirect batch

우선순위 batch 1:
1. `/chat/publication/:path*` + `/:locale/chat/publication/:path*`
2. `/features/documentation/white-paper` -> white-papers category
3. `/features/documentation/white-paper/:id/:slug?` -> `/white-paper/:id/:slug?`
4. `/resources/learn/documentation*` -> `/features/documentation*`
5. `/resources/learn/tutorials*` -> manuals fallback
6. `/news/:slug` -> `/company/news/:slug`
7. scanner/probe no-redirect exclusion

이 batch만 적용해도 현재 관찰되는 avoidable 404의 상당 부분을 줄일 수 있습니다.

## 결론

`corp-web-v2`의 redirect 체계는 단순 homepage redirect가 되면 안 됩니다.

필요한 것은 다음입니다.
- migrated content에 대한 exact redirect
- 아직 직접 이관되지 않은 family에 대한 fallback redirect
- probe/scanner path에 대한 명시적 제외
- 남은 404를 추적할 수 있는 runtime observability

이것이 cutover 시점의 최소 viable redirect 정책입니다.
