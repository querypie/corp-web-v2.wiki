# corp-web-v2 Replacement Readiness Audit

Last updated: 2026-04-25

Source-of-truth product snapshots used for this audit:
- `querypie/corp-web-v2` `origin/main`: `ce3007a72dab1e259cd8d6d62f1a7178506aac29`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

Operational evidence windows used in this audit:
- Vercel Runtime Logs: recent 24h snapshots for `corp-web-app` and `corp-web-v2`
- Google Search Console: `https://www.querypie.com/` last 90 days
- Google Analytics GA4: `QueryPie Homepage` property `451239708`, last 90 days

## Scope

This page answers one question:

Can `corp-web-v2` replace the public website currently served by the legacy pair `corp-web-app` + `corp-web-contents`?

This audit focuses on the public marketing/content surface currently observed on `www.querypie.com`, because that is where current production traffic, Search Console visibility, and Vercel runtime activity are concentrated.

## Executive summary

Short answer: not yet.

`corp-web-v2` is much closer than before, but it is still missing several cutover-critical pieces that the current production site depends on:

1. Information architecture parity is incomplete.
   - `corp-web-v2` still routes Solutions navigation to placeholder `*-not-found` pages.
   - legacy public routes such as `/solutions/*` and `/search` still exist in the old stack and are part of the live public surface.

2. Content migration parity is incomplete.
   - `corp-web-v2` latest main has meaningful migrated content, but it still trails legacy volume in several content families.
   - Admin/CMS support for some content types and release workflow is not complete.

3. Conversion and tracking parity is incomplete.
   - Community License is implemented in `corp-web-v2`, but broader lead-capture and analytics parity with the legacy site is not complete.
   - legacy `corp-web-app` includes GA/gtag, Hotjar, and other tracking/search integrations that are not present in `corp-web-v2` latest main.

4. Redirect and SEO continuity are not launch-ready.
   - current legacy production logs show active 404 and 500 patterns on public paths.
   - cutover without an explicit legacy URL mapping plan would likely lose traffic and create new SEO regressions.

Conclusion:
- `corp-web-v2` is suitable for continued staging and scoped production hardening.
- It is not yet ready for full replacement of `corp-web-app` + `corp-web-contents` on `www.querypie.com`.

## What the three systems look like today

### Legacy architecture: `corp-web-app` + `corp-web-contents`

The legacy stack is intentionally split:
- `corp-web-app`: application shell, routing, middleware, integrations, runtime logic
- `corp-web-contents`: MDX/content repository that provides most public content and route payloads

The `corp-web-app` README explicitly describes the app as a runtime consumer of `corp-web-contents`, not a self-contained content source.

Notable legacy capabilities observed from code:
- dynamic catch-all routing (`src/app/[...slug]/page.tsx`)
- Google Analytics / gtag integration
- Hotjar integration
- Google Custom Search API route
- daily reporting / Google Workspace analytics utilities
- Prisma-backed operational pieces
- content and route definitions spread across `corp-web-contents`

### New architecture: `corp-web-v2`

`corp-web-v2` has already unified a large part of the site into one Next.js 15 app with:
- file-based authored content under `src/content/**`
- admin CMS for demo / documentation / news
- public locale routing for `en` / `ko` / `ja`
- Community License flow
- Vercel CI/CD for preview / staging / production

This is the right long-term direction, but latest main still does not fully cover the public legacy footprint.

## Evidence from codebase comparison

## 1. Public route parity is not complete

### Legacy public content families observed in `corp-web-contents`

Legacy `corp-web-contents` currently contains at least these public route families:
- `pages/company/*`
- `pages/features/demo/*`
- `pages/features/documentation/*`
- `pages/solutions/*`
- `pages/search/*`
- `pages/querypie/license/community/apply/*`
- legal pages (`cookie-preference`, `eula`, `terms-of-service-*`, `privacy-policy-*`)

Distinct content-entry counts derived from latest `corp-web-contents` main:
- Demo entries: `84`
- Documentation-family entries: `67`
- Blog entries: `29`
- Whitepaper entries: `33`
- Solution entries: `11`
- Search entries: `1`
- Community-license apply entries: `1`

Representative legacy solution routes still defined in `corp-web-contents`:
- `/solutions/aip`
- `/solutions/aip/fde-services`
- `/solutions/aip/mcp-gateway`
- `/solutions/aip/usage-based-llm`
- `/solutions/acp`
- `/solutions/acp/database-access-controller`
- `/solutions/acp/system-access-controller`
- `/solutions/acp/web-access-controller`
- `/solutions/acp/kubernetes-access-controller`
- `/solutions/acp/integrations`

### `corp-web-v2` public routes on latest main

Latest `corp-web-v2` public locale routes include:
- home
- demo list/detail/download
- documentation list/detail/download
- company pages
- plans
- legal pages
- community-license
- blog article route
- white-paper article route

But latest `corp-web-v2` main does not have public `solutions/*` routes or `search` routes.

More importantly, `src/constants/navigation.ts` on latest main still points Solutions menu items to placeholders:
- `/aip-not-found`
- `/acp-not-found`
- `/fdes-not-found`

That means the top-level navigation itself still advertises sections that are not actually migrated.

## 2. Content migration is materially incomplete

Latest `corp-web-v2` main content counts:
- Demo entries: `74`
- Authored documentation entries: `63`
- News entries: `23`
- Blog entries: `27`
- Whitepaper entries: `29`

Compared with legacy repository counts, the migration appears incomplete in several important areas:
- Demo: `74` in v2 vs `84` in legacy
- Blog: `27` in v2 vs `29` in legacy
- Whitepaper: `29` in v2 vs `33` in legacy
- Solutions content: present in legacy, absent as real public pages in v2
- Search content: present in legacy, absent in v2

This is enough evidence to treat migration as ongoing, not complete.

## 3. Tracking / search / instrumentation parity is incomplete

Observed in legacy `corp-web-app` code:
- Google Analytics / gtag integration via `@next/third-parties/google`
- explicit `gtag` event sending
- Hotjar integration
- Google Custom Search API route
- internal Google Analytics reporting utilities

Observed in `corp-web-v2` latest main:
- no GA/gtag integration found in `src/**`
- no Hotjar integration found in `src/**`
- no search route equivalent found in public locale routes
- no Google Custom Search equivalent found

This means a full cutover today would almost certainly reduce marketing observability unless tracking is explicitly reintroduced.

## 4. Lead and conversion parity is only partial

`corp-web-v2` latest main has:
- `POST /api/contact-us`
- `POST /api/community-license`
- content download lead capture via `POST /api/downloads/content`
- Community License license-issue + Salesforce + Slack flow

However, project documents and code comparison still show parity gaps:
- Community License path is implemented
- Contact and content-download flows are not yet a complete replacement for all legacy lead routing expectations
- broader Salesforce / Slack / Google Sheets / attribution workflow parity is not yet complete
- UTM/marketing instrumentation parity is not fully restored at the site level

## Evidence from live traffic and operational systems

## 5. Current real traffic is still on legacy `www.querypie.com`

### Google Search Console (`https://www.querypie.com/`, last 90 days)

Headline numbers:
- Clicks: `4,310`
- Impressions: `317,772`
- Overall CTR: `1.36%`

Top countries by clicks:
- Korea: `3,248` clicks / `181,567` impressions
- Japan: `729` clicks / `12,524` impressions
- United States: `84` clicks / `66,477` impressions
- India: `50` clicks / `4,674` impressions
- Indonesia: `31` clicks / `2,260` impressions

By device:
- Desktop: `3,080` clicks / `184,900` impressions
- Mobile: `1,198` clicks / `127,288` impressions
- Tablet: `32` clicks / `5,584` impressions

Representative top pages from GSC:
- `/`
- `/ja`
- `/ja/company/about-us`
- `/features/documentation`
- `/plans`
- `/solutions/aip`
- `/solutions/acp/database-access-controller`
- `/api-docs.html`
- multiple `/chat/publication/*` URLs

Implication:
- current search visibility depends on more than the route set already implemented in `corp-web-v2`
- a cutover must preserve or intentionally redirect the high-visibility paths above

### Google Analytics GA4 (`QueryPie Homepage`, property `451239708`, last 90 days)

Top traffic-source totals captured from the top 15 source/medium rows:
- Sessions: `11,580`
- Users: `9,037`
- Pageviews: `16,824`

Top traffic sources:
- `(direct) / (none)`: `5,855` sessions
- `google / organic`: `4,462` sessions
- `bing / organic`: `257` sessions
- `instagram.com / referral`: `220` sessions
- `naver / organic`: `197` sessions
- `m.search.naver.com / referral`: `124` sessions
- `chatgpt.com / referral`: `63` sessions
- `gemini.google.com / referral`: `44` sessions
- `github.com / referral`: `44` sessions
- `perplexity.ai / referral`: `21` sessions
- `claude.ai / referral`: `20` sessions

Implication:
- organic search is a major traffic source
- direct traffic is also substantial
- LLM/referral traffic already exists and should not be broken by route churn or weak redirects

## 6. Vercel runtime logs show the traffic center of gravity is still legacy

### `corp-web-v2` production (`www-v2.querypie.com`, last 24h)

Observed runtime snapshot:
- only a small sample of production requests was returned
- sampled requests were mostly static `200` hits such as `/`, `/robots.txt`, `/icon.png`
- no runtime-visible `404` entries returned in the 24h query
- no runtime-visible error entries returned in the 24h query

Interpretation:
- current production `corp-web-v2` traffic is still light
- this environment is not yet the operational center of gravity of the public site

### Legacy `corp-web-app` production (`www.querypie.com`, last 24h)

Observed runtime snapshot:
- normal live traffic on `/`, `/ja/plans`, `/features/documentation`, `/ko/company/contact-us`, etc.
- sampled `404` query returned many runtime-visible misses
- sampled error query returned runtime-visible `500` entries

Representative 404 patterns from the 24h sample:
- `/features/documentation/white-paper`
- `/features/documentation/white-paper/form-7`
- `/features/documentation/white-paper/10-qp-devsecops-pipeline`
- `/resources/learn/tutorials`
- `/blog/querypie-the-data-governance-platform-becomes-okta-integration-network-partner-in-korea`
- `/en/company/bounty-program`
- multiple legacy `/chat/publication/*` slugs
- scanner noise like `/xmlrpc.php`, `/phpinfo.php`, etc.

Representative 500 pattern from the 24h sample:
- `POST /ko/features/demo/acp-features/1/integrating-querypie-with-redash`
- error message: `x-forwarded-host header with value www.querypie.com does not match origin header with value querypie.com from a forwarded Server Actions request`

Interpretation:
- the legacy site is still the real production workload surface
- there is still value in replacing it, because the old stack is carrying real runtime incidents and legacy URL noise
- but replacement must come with a redirect matrix and parity plan, not just a domain switch

## Replacement blockers and derived tasks

## P0 — must be complete before full cutover

### P0-1. Replace Solutions placeholders with real migrated public pages

Problem:
- `corp-web-v2` still advertises Solutions in nav/footer but points to placeholder not-found pages.

Tasks:
- implement real `solutions/aip` and `solutions/acp` route families in `corp-web-v2`
- decide whether each legacy solution page becomes:
  - a first-class `corp-web-v2` page, or
  - a permanent redirect to another maintained destination
- remove `aip-not-found`, `acp-not-found`, `fdes-not-found` from primary information architecture before cutover

### P0-2. Complete legacy URL inventory and redirect matrix

Problem:
- GSC and Vercel logs show live visibility and live misses on many legacy URLs.

Tasks:
- produce a route inventory of legacy public URLs from:
  - `corp-web-contents`
  - top GSC pages
  - Vercel 404 samples
- classify each legacy URL as:
  - keep same route in v2
  - migrate to new v2 route
  - 301 redirect to equivalent route
  - intentionally retire with documented reason
- prioritize high-value legacy families:
  - `/solutions/*`
  - `/features/documentation/white-paper*`
  - `/resources/learn/*`
  - `/blog/*`
  - `/chat/publication/*`
  - `/api-docs.html`

### P0-3. Finish content migration to parity threshold

Problem:
- latest main still trails legacy content coverage.

Tasks:
- close remaining demo migration gap
- close remaining blog migration gap
- close remaining whitepaper migration gap
- verify multilingual parity (`en/ko/ja`) for migrated entries
- verify asset migration and media references
- produce a migration completeness report with exact old→new mapping

### P0-4. Restore analytics and marketing tracking parity

Problem:
- legacy tracking/search integrations are present in `corp-web-app`, but not in `corp-web-v2` latest main.

Tasks:
- add GA4 / gtag integration to `corp-web-v2`
- define event taxonomy for:
  - contact-us submit
  - community-license submit
  - content lead form submit
  - download completed
  - key CTA clicks
- decide whether Hotjar is required for replacement parity
- decide whether G2 / other conversion tags are required
- verify consent behavior and environment-variable provisioning

### P0-5. Complete conversion-path integration parity

Problem:
- Community License is implemented, but full marketing funnel parity is not yet established.

Tasks:
- verify `contact-us` production behavior against legacy expectations
- connect `ContentLeadForm` / download leads to the required downstream systems
- verify Salesforce field mapping parity
- verify Slack alert parity
- decide whether Google Sheets or other waitlist sinks are still required
- verify UTM propagation end to end

### P0-6. Prove SEO continuity before domain cutover

Problem:
- current SEO visibility is meaningful and route-sensitive.

Tasks:
- generate old→new canonical mapping for top GSC landing pages
- verify sitemap coverage for all cutover-target public pages
- verify robots / canonical / alternate locale tags
- inspect indexing readiness for representative pages after deployment
- create cutover-day checks for GSC and crawl validation

## P1 — should be complete before broad public launch

### P1-1. Finish CMS/editorial operating model

Tasks:
- complete server-side SEO persistence
- complete content-type coverage in admin where operationally required
- verify blog / whitepaper / webinar admin/editor flows
- document content-author workflow

### P1-2. Implement Stage → Production release workflow

Tasks:
- define draft/stage/prod content states
- add editorial release/promote flow
- record release history and rollback method
- ensure preview/stage signoff is operationally usable

### P1-3. Build launch-readiness validation suite

Tasks:
- route-level parity checks against legacy inventory
- redirect tests for prioritized legacy URLs
- sitemap coverage tests
- analytics beacon / event smoke tests
- lead-flow smoke tests
- rendered-page spot checks for top GSC pages

## P2 — cutover execution work

### P2-1. Domain and deployment cutover plan

Tasks:
- define final production domain target for `corp-web-v2`
- prepare Vercel project/domain switch steps
- decide branch policy for production deployment
- define cache invalidation and rollback procedure

### P2-2. Post-cutover monitoring plan

Tasks:
- 24h / 72h / 14d Vercel log review cadence
- GSC click / impression / indexing comparison vs baseline
- GA4 source / landing-page comparison vs baseline
- 404 and 5xx budget with owner and response playbook

## Recommended cutover criteria

Do not replace `www.querypie.com` until all of the following are true:

- Solutions navigation points to real supported destinations, not placeholders
- high-value legacy URLs have explicit keep/redirect/retire decisions
- migrated content coverage is signed off against a route inventory
- GA4 and required marketing tags are active on `corp-web-v2`
- contact/download/community-license funnels are validated end to end
- top GSC landing pages have parity or redirects
- production preview/staging review shows no critical rendering gaps
- cutover rollback plan is written and tested

## Bottom line

`corp-web-v2` is already a strong replacement candidate for a large portion of the legacy stack, especially because it consolidates content and CMS into one app and already has a functioning deployment pipeline.

However, latest main still lacks enough public-route parity, content parity, and observability parity to replace the legacy production website safely.

The next milestone should not be “switch the domain.”
The next milestone should be “close the P0 parity list and prove SEO + funnel continuity on a route inventory derived from live traffic.”
