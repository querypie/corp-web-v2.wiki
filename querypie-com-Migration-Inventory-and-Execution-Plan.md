# querypie.com Migration Inventory and Execution Plan

Last updated: 2026-04-25

Source-of-truth product snapshots used for this page:
- `querypie/corp-web-v2` `origin/main`: `ce3007a72dab1e259cd8d6d62f1a7178506aac29`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

Operational evidence used:
- Google Search Console top pages for `https://www.querypie.com/` (90d)
- Vercel Runtime Log 404 samples from legacy production `www.querypie.com` (recent 24h)

## Progress status

### Workflow rule

This wiki page should be updated at major work stages so the migration analysis and planning process is reviewable incrementally.

### Current stage snapshot (2026-04-25)

Completed so far:
- migration goal re-framed as full `querypie.com` replacement
- legacy repo/content/function surface inspected
- current `corp-web-v2` public surface inspected
- top search/404 operational evidence incorporated
- initial migration buckets and phased execution plan written
- separate 404 prevention redirect-rules page published

Next expected major wiki update:
- row-by-row `querypie.com` page and function inventory
- with per-family status, owner, v2 parity, and review bucket

## Mission statement

`corp-web-v2` should be treated as the full replacement target for the current `querypie.com` website.

The migration has two strategic improvements:

1. consolidate the split legacy implementation (`corp-web-app` + `corp-web-contents`) into one codebase and one operating model
2. apply the design renewal

Outside those two improvements, the working rule is:
- migrate existing pages and functions by default
- preserve current public surface area unless explicitly reviewed
- review exclusions only after the feature list is fully inventoried

## Executive summary

Current status:
- `corp-web-v2` has already implemented a substantial subset of the site and is a strong foundation
- however, it is not yet a full `querypie.com` replacement
- the largest visible gaps are Solutions, Search, legacy permalink continuity, and tracking/observability parity
- the migration should now be managed as a whole-site parity program, not a smaller redesign project

Practical conclusion:
- the next milestone is not domain cutover
- the next milestone is full inventory closure + P0 parity on all public route families that still matter for traffic, search, and conversion

## Legacy implementation surface

### Legacy content families from `corp-web-contents`

Distinct legacy content-entry families observed from latest main:

- Blog: `29`
- Community License: `1`
- Company: `4`
- Cookie Preference: `1`
- EULA: `1`
- Features Demo: `84`
- Features Documentation: `5` root/category families plus many detailed article entries
- Plans: `1`
- Privacy: `35`
- Search: `1`
- Solutions: `11`
- Terms: `3`
- White Paper: `33`
- Other legacy content structures: `128`

Locale coverage in legacy content blobs:
- en: `315`
- ja: `258`
- ko: `206`

Representative legacy solution paths:
- `pages/solutions/acp`
- `pages/solutions/acp/database-access-controller`
- `pages/solutions/acp/integrations`
- `pages/solutions/acp/kubernetes-access-controller`
- `pages/solutions/acp/system-access-controller`
- `pages/solutions/acp/web-access-controller`
- `pages/solutions/aip`
- `pages/solutions/aip/fde-services`
- `pages/solutions/aip/integrations`
- `pages/solutions/aip/mcp-gateway`
- `pages/solutions/aip/usage-based-llm`

Representative legacy search path:
- `pages/search`

### Legacy app shell from `corp-web-app`

Observed route/app surface in `corp-web-app`:
- page routes count: `17`
- API/route-handler count: `18`

Representative page routes:
- `/`
- `plans`
- `pricing`
- `ja/plans`
- `ko/plans`
- `en/plans`
- `ja/key-values`
- `en/platform/ai/aip/integrations`
- `ko/platform/ai/aip/integrations`
- catch-all page route: `[...slug]`

Representative API/handler routes:
- `api/search`
- `api/cron/daily-report`
- `api/websub`
- `chat/publication/[[...path]]`
- `docs/[[...path]]`
- `wiki/[[...path]]`
- `public/[...pathname]`
- `sitemap.xml`
- `aip/sitemap.xml`

### Legacy non-page feature signals from `corp-web-app` package

Legacy dependencies indicating functional scope beyond simple page rendering:
- `@google-analytics/data`
- `@hotjar/browser`
- `@vercel/blob`
- `googleapis`
- `rrweb`

Interpretation:
- legacy replacement requires more than static page parity
- tracking, content/file handling, operational reporting, and some public utility endpoints are part of the overall functional scope

## Current `corp-web-v2` implementation surface

Observed locale-page routes on latest main:
- `/`
- `plans`
- `company/about-us`
- `company/certifications`
- `company/contact-us`
- `company/news`
- `company/news/[slug]`
- `features/demo`
- `features/demo/[slug]`
- `features/demo/[slug]/download`
- `features/documentation`
- `features/documentation/[slug]`
- `features/documentation/[slug]/download`
- `blog/[id]/[[...rest]]`
- `white-paper/[id]/[[...rest]]`
- `community-license`
- `privacy-policy`
- `privacy-policy/[version]`
- `terms-of-service`
- `eula`
- `cookie-preference`

Also present, but still placeholder-like:
- `aip-not-found`
- `acp-not-found`
- `fdes-not-found`

Current `corp-web-v2` route count in public locale space:
- `25`

## Traffic and visibility evidence that must influence scope

### Top Search Console landing pages still in play

Representative top pages from GSC for `www.querypie.com`:
- `/`
- `/ja`
- `/features/documentation`
- `/ja/company/about-us`
- `/solutions/aip`
- `/api-docs.html`
- multiple `/chat/publication/*` URLs

Key implication:
- current search demand is not limited to the pages already implemented in `corp-web-v2`
- Solutions and chat/publication continuity are not optional cleanup items

### Representative runtime 404 families from current production

Recent legacy production 404 samples include:
- `/ko/chat/publication/...`
- `/en/resources/learn/tutorials/kac-form-2`
- `/features/documentation/white-paper/form-7`
- `/features/documentation/white-paper/10-qp-devsecops-pipeline`
- `/features/documentation/white-paper`
- `/blog/querypie-the-data-governance-platform-becomes-okta-integration-network-partner-in-korea`
- `/en/company/bounty-program`
- `/blog/author/brant`
- `/resources/learn/tutorials`
- `/features/demo/webinars/form-1`
- `/ja/docs/ja/administrator-manual`
- `/blog/the-zero-trust-cybersecurity-model-explained`
- `/archives/tag/*`
- `/resources/learn/documentation/ai-hub-introduction-download`

Key implication:
- the migration must explicitly own legacy permalink continuity
- otherwise the site will keep losing users/search value on historical entry points even after design/IA renewal

## Inventory by migration bucket

The table below uses the user-requested policy:
- migrate by default
- only treat something as excludable after review

## P0 — Must migrate for a real `querypie.com` replacement

### 1. Core corporate and marketing surface

Status:
- largely present in `corp-web-v2`

Scope:
- home
- plans/pricing
- company/about-us
- company/certifications
- company/contact-us
- company/news + detail
- privacy / terms / eula / cookie preference

Need:
- final parity verification
- redirect continuity for any legacy aliases
- tracking parity on these pages

### 2. Demo and documentation core families

Status:
- structurally present in `corp-web-v2`
- migration volume still incomplete versus legacy

Scope:
- demo list/detail/download
- documentation list/detail/download
- gating and download flows
- introduction / glossary / manuals / webinar-related categories

Need:
- remaining content migration closure
- category/list parity verification
- gated lead-flow parity

### 3. Blog and whitepaper families

Status:
- route families exist in `corp-web-v2`
- exact legacy permalink continuity is not yet complete
- current production still shows misses on old blog/whitepaper URLs

Need:
- full article inventory mapping
- old slug -> new ID route redirect table
- whitepaper root/list fallback rules
- asset/media continuity plan for legacy blog assets

### 4. Solutions family

Status:
- major blocker
- `corp-web-v2` latest main still uses placeholder not-found pages in main navigation

Legacy scope in code/content:
- ACP overview + multiple access-controller pages
- AIP overview + integrations + MCP/fde/usage-based pages

Need:
- real `solutions/*` public pages in `corp-web-v2`
- page-by-page migration or explicitly approved consolidation
- product/platform/security alias redirects during transition

This is now a top-tier migration blocker, not a future enhancement.

### 5. Search

Status:
- legacy public search exists
- current `corp-web-v2` does not expose a real public search route

Need:
- decide exact search UX and backend replacement
- preserve `/search` public capability

This is part of whole-site parity, not optional polish.

### 6. Public permalink and alias continuity

Status:
- incomplete
- current production logs prove real demand on old URLs

Need:
- exact redirect map for high-value historical URLs
- family fallback rules for blog / whitepaper / resources/learn / news aliases / chat publication / product aliases
- locale-preserving redirects

### 7. Conversion and lead-capture functions

Status:
- partial
- Community License is implemented
- broader funnel parity still needs validation/completion

Scope:
- contact-us
- content lead/download
- demo-related conversion flows
- community-license
- file delivery

Need:
- end-to-end parity check against legacy behavior
- downstream system parity where still required
- tracking/event parity

### 8. Tracking / analytics / observability parity

Status:
- incomplete

Legacy signals indicate current production site includes:
- GA/analytics
- Hotjar
- reporting-related Google integrations
- runtime/public utility routes tied to search/docs/wiki/public assets

Need:
- pageview parity
- CTA / form / download event parity
- minimum operational observability parity
- post-cutover 404/500 triage visibility

## P1 — Strongly recommended after or alongside P0

### 1. CMS and editorial ownership completion

Need:
- content-type coverage for all actively used public families
- admin support where operationally necessary
- authoring workflow docs
- content QA workflow

### 2. SEO persistence and release workflow

Need:
- server-side SEO persistence
- stage -> production editorial release flow
- rollback-safe content promotion process

### 3. Design-system normalization across all migrated families

Need:
- unify styling and layout once full route coverage exists
- remove placeholder IA artifacts
- eliminate temporary visual inconsistencies introduced by phased migration

## P2 — Review-needed before final inclusion/exclusion decision

These items should be explicitly reviewed with the user, not auto-dropped.

### 1. Legacy docs/wiki/public utility surfaces

Examples from `corp-web-app` route surface:
- `wiki/[[...path]]`
- `docs/[[...path]]`
- `docs/[locale]/sitemap.xml`
- `public/[...pathname]`
- `aip/sitemap.xml`

Questions for review later:
- are these still part of `querypie.com` replacement scope?
- should they move into `corp-web-v2`, move elsewhere, or redirect externally?

### 2. Historical archive structures

Examples:
- `/blog/author/*`
- `/archives/tag/*`
- AMP variants
- older category/list aliases

These may still have SEO/external-link value even if they are not worth keeping as first-class experiences.

### 3. Older discoverability structures

Examples:
- `resources/discover/*`
- `resources/learn/*`
- older manual/tutorial category structures

These may need one of three outcomes:
- direct migration
- redirect into new IA
- retirement after explicit review

## P3 — Likely excludable, but only after review

These are not recommended as first-class migration targets, but they still require explicit signoff before exclusion.

Examples:
- scanner/probe URLs (`.php`, `xmlrpc`, dotfiles, etc.)
- malformed JavaScript pseudo-URLs
- clearly garbage encoded paths
- purely hostile/request-noise routes with no user value

Recommended handling:
- do not migrate as real pages
- keep as 404/410
- do not redirect them to homepage or product pages

## Gap analysis summary

### Already relatively strong in `corp-web-v2`

- home
- plans
- company family
- legal family
- demo family skeleton
- documentation family skeleton
- blog route family
- whitepaper route family
- community-license
- consolidated repo/app structure

### Largest blockers

1. Solutions family absent as real public content
2. Search absent as a real public feature
3. Legacy permalink continuity incomplete
4. Tracking / analytics parity incomplete
5. Full content migration not yet closed across all public families

## Recommended program structure

## Phase 0 — Freeze scope assumptions

Goal:
- establish that full `querypie.com` replacement is the migration target
- default to migrate-everything unless reviewed otherwise

Deliverable:
- this page

## Phase 1 — Build canonical inventory

Goal:
- produce a page/function inventory that can be reviewed row-by-row

Deliverables:
- route family inventory
- page family inventory
- user-facing function inventory
- legacy alias/permalink inventory
- owner/source mapping (`corp-web-app` vs `corp-web-contents` vs external)

Recommended output columns:
- family
- legacy route/pattern
- source repo
- current production evidence
- current `corp-web-v2` status
- priority bucket
- review status
- notes

## Phase 2 — Close P0 route and content parity

Priority order:
1. Solutions
2. Search
3. Blog/whitepaper historical permalinks
4. Resources/learn alias families
5. News/company/product aliases
6. Remaining demo/documentation migration gaps

## Phase 3 — Close P0 functional parity

Priority order:
1. contact/download/community-license flow validation
2. analytics/event parity
3. file/public-asset continuity
4. runtime 404/500 observability

## Phase 4 — Editorial and release maturity

Priority order:
1. CMS coverage for remaining active families
2. SEO persistence
3. stage -> production release workflow
4. operational docs

## Phase 5 — User review on review-needed/excludable families

Goal:
- review the candidate exclusions only after full inventory exists

This is where the user should decide, family by family:
- keep and migrate
- keep via redirect only
- retire

## Immediate next documents recommended

The following wiki pages should be created next to complete the planning set:

1. `querypie.com Page and Function Inventory`
2. `Solutions Migration Plan`
3. `Search Migration Plan`
4. `Legacy Permalink Mapping Plan`
5. `Tracking and Analytics Parity Checklist`

## Bottom line

The migration should now be managed as a complete `querypie.com` replacement program.

That means:
- full page/function coverage first
- repo consolidation and design renewal as the two strategic improvements
- exclusions only after inventory and user review
- no more implicit assumption that unmigrated legacy families are optional

This framing is stricter, but it matches the real production surface and the user’s intended migration goal.
