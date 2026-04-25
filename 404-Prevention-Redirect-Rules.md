# 404 Prevention Redirect Rules for corp-web-v2 Cutover

Last updated: 2026-04-25

Source-of-truth product snapshots used for this audit:
- `querypie/corp-web-v2` `origin/main`: `ce3007a72dab1e259cd8d6d62f1a7178506aac29`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

Operational evidence used:
- Vercel Runtime Logs for legacy production `www.querypie.com` over a recent 24h window
- Route and content structure from legacy `corp-web-app` + `corp-web-contents`
- Current public route surface of `corp-web-v2`

## Purpose

This page defines the redirect rules that should be in place before `corp-web-v2` replaces the legacy public site, specifically to reduce avoidable 404s on high-probability legacy paths.

This is not a full migration inventory.
This is a 404-prevention ruleset derived from:
- real 404 samples seen on the current production site
- legacy route families that still exist in code/content
- current route gaps in `corp-web-v2`

## Executive summary

The most important redirect families are:

1. Legacy whitepaper paths
2. Legacy resources/learn paths
3. Legacy blog paths
4. Legacy chat publication paths
5. Legacy news/company aliases
6. Legacy product/platform/security aliases

The most important non-redirect rule is also explicit:
- scanner/probe garbage paths should not be redirected to the homepage or product pages; they should remain `404` or `410`

## Why this is needed

Recent legacy production logs show recurring 404s on patterns such as:
- `/features/documentation/white-paper`
- `/features/documentation/white-paper/form-7`
- `/features/documentation/white-paper/10-qp-devsecops-pipeline`
- `/resources/learn/tutorials`
- `/resources/learn/documentation/ai-hub-introduction-download`
- `/blog/querypie-the-data-governance-platform-becomes-okta-integration-network-partner-in-korea`
- `/ko/chat/publication/...`
- `/en/company/bounty-program`
- `/en/news/okta`
- `/en/product/access-control`

At the same time, current `corp-web-v2` latest main does not yet expose all legacy route families.
Most notably:
- no public `solutions/*` routes
- no public `search` route
- Solutions navigation still points to placeholder `*-not-found` pages

## Rule precedence

Apply redirect logic in this order.

1. Exact known-article redirect map
2. Family-level canonical redirect
3. Locale-preserving alias redirect
4. Category/list fallback redirect
5. Explicit deny/no-redirect rules for probes and attack traffic

Why this order matters:
- article-level exact matches preserve SEO value best
- family-level rules prevent broad 404s when exact mapping is not yet complete
- bad/bot traffic should not be redirected into real marketing pages

## Recommended status codes

- `308` permanent redirect for canonical page migrations where the destination is stable
- `307` temporary redirect only where the destination is intentionally interim
- `410` gone for obsolete machine-generated asset variants or clearly retired legacy endpoints when no user value remains
- keep `404` for scanners/probes instead of redirecting them

## Rule set

## 1. Whitepaper family

### Why

Legacy logs repeatedly show misses on:
- `/features/documentation/white-paper`
- `/features/documentation/white-paper/form-3`
- `/features/documentation/white-paper/form-7`
- `/features/documentation/white-paper/10-qp-devsecops-pipeline`

Legacy code also contains article-path canonicalization logic proving that old whitepaper IDs were expected to redirect to slugged article URLs.

### Rules

#### 1-A. Whitepaper list root

Rule:
- `/:locale?/features/documentation/white-paper`
  -> `/:locale?/features/documentation?category=white-papers`

Use when:
- the request is for the category landing page without a specific article

#### 1-B. Whitepaper detail by numeric id or id+slug

Rule:
- `/:locale?/features/documentation/white-paper/:id/:slug?`
  -> `/:locale?/white-paper/:id/:slug?`

Use when:
- the requested whitepaper ID exists in migrated MDX content in `corp-web-v2`

Notes:
- latest `corp-web-v2` has dedicated `white-paper/[id]/[[...rest]]` routes
- exact old slug can be preserved in the tail for cleaner SEO continuity
- if the ID is missing in `corp-web-v2`, fall back to rule 1-C

#### 1-C. Whitepaper form/download pseudo-pages

Rule:
- `/:locale?/features/documentation/white-paper/form-:n`
  -> `/:locale?/features/documentation?category=white-papers`

Use when:
- legacy form-only subpaths no longer exist as first-class pages

Reason:
- category fallback is better than a hard 404 until exact per-form mapping is available

## 2. Resources / learn family

### Why

Legacy code uses these legacy content bases:
- `pages/resources/learn/documentation`
- `pages/resources/learn/demo`
- `pages/resources/learn/tutorials/*`

Recent logs also show misses on:
- `/resources/learn/tutorials`
- `/resources/learn/documentation/ai-hub-introduction-download`
- `/en/resources/learn/tutorials/kac-form-2`

### Rules

#### 2-A. Documentation list alias

Rule:
- `/:locale?/resources/learn/documentation`
  -> `/:locale?/features/documentation`

#### 2-B. Documentation article alias

Rule:
- `/:locale?/resources/learn/documentation/:slug`
  -> exact migrated destination if mapping exists
  -> otherwise `/:locale?/features/documentation`

Implementation note:
- this should use an explicit slug map generated from legacy content metadata, not guesswork

#### 2-C. Demo list alias

Rule:
- `/:locale?/resources/learn/demo`
  -> `/:locale?/features/demo`

#### 2-D. Tutorials list alias

Rule:
- `/:locale?/resources/learn/tutorials`
  -> `/:locale?/features/documentation?category=manuals`

Reason:
- `corp-web-v2` has no tutorials family
- `manuals` is the closest existing informational destination in the new IA

#### 2-E. Tutorials detail alias

Rule:
- `/:locale?/resources/learn/tutorials/:category/:slug`
  -> exact migrated article if a mapping exists
  -> otherwise `/:locale?/features/documentation?category=manuals`

Examples:
- `/en/resources/learn/tutorials/kac/kac-form-2`
- `/en/resources/learn/tutorials/kac-form-2`

If exact lookup is unavailable at launch, do not leave these as 404; route them to manuals/category fallback.

## 3. Blog family

### Why

Legacy logs show misses on:
- `/blog/querypie-the-data-governance-platform-becomes-okta-integration-network-partner-in-korea`
- `/blog/the-zero-trust-cybersecurity-model-explained`
- `/blog/drag-drop-resize-in-react-app/amp`
- `/blog/author/brant`
- `/archives/tag/electron`
- `/archives/tag/spring-validation`

Latest `corp-web-v2` has blog article routes at:
- `/:locale?/blog/:id/:slug?`

### Rules

#### 3-A. Legacy article slug -> new ID route

Rule:
- `/:locale?/blog/:slug`
  -> exact migrated destination `/:locale?/blog/:id/:slug`

Requirement:
- generate a legacy-blog-slug -> v2-blog-id map before cutover

This is the highest-value blog redirect because it preserves old indexed article URLs.

#### 3-B. AMP suffix normalization

Rule:
- `/:locale?/blog/:slug/amp`
  -> canonical article redirect from rule 3-A
  -> otherwise `/:locale?/features/documentation?category=blogs`

#### 3-C. Author and tag archive fallbacks

Rule:
- `/:locale?/blog/author/:author`
  -> `/:locale?/features/documentation?category=blogs`
- `/:locale?/archives/tag/:tag`
  -> `/:locale?/features/documentation?category=blogs`

Reason:
- these archive views do not exist in `corp-web-v2`
- category fallback is better than a dead end

#### 3-D. Legacy blog asset resize paths

Rule:
- `/blog/content/images/size/:variant/:year/:month/:rest*`
  -> if original asset exists, redirect to the original asset path
  -> otherwise return `410`

Rule:
- `/blog/content/images/:year/:month/:rest*`
  -> if migrated asset exists, redirect to migrated asset path
  -> otherwise return `410`

Important:
- do not redirect missing old image-resize endpoints to the homepage
- if no asset can be served, `410` is better than a misleading page redirect

## 4. Chat publication family

### Why

Legacy code contains a dedicated redirect route for:
- `/chat/publication/...` -> `https://app.querypie.com/chat/publication/...`

But recent logs still show 404s on locale-prefixed publication paths such as:
- `/ko/chat/publication/...`

This strongly suggests the redirect coverage is incomplete.

### Rules

#### 4-A. Base publication redirect

Rule:
- `/chat/publication/:path*`
  -> `https://app.querypie.com/chat/publication/:path*`

#### 4-B. Locale-prefixed publication redirect

Rule:
- `/:locale/chat/publication/:path*`
  -> `https://app.querypie.com/:locale/chat/publication/:path*`

Why this rule is mandatory:
- live 404 samples show locale-prefixed publication paths are being requested
- the non-locale redirect alone is not enough

## 5. News / company aliases

### Why

Recent logs include:
- `/en/news/okta`
- `/en/company/bounty-program`

Latest `corp-web-v2` public company/news routes are under:
- `/:locale/company/news`
- `/:locale/company/news/:slug`

### Rules

#### 5-A. Old news path family

Rule:
- `/:locale?/news/:slug`
  -> `/:locale?/company/news/:slug` if the slug exists
  -> otherwise `/:locale?/company/news`

#### 5-B. Missing company singleton pages

Rule:
- `/:locale?/company/bounty-program`
  -> `/:locale?/company/contact-us`

Reason:
- no direct parity page exists in `corp-web-v2`
- contact page is the least-bad live destination for an organizational inquiry page

## 6. Product / platform / security aliases

### Why

Logs and legacy fixtures show public references such as:
- `/en/product/access-control`
- `/platform/security/database-access-controller`
- `/platform/security/system-access-controller`
- `/platform/security/kubernetes-access-controller`
- `/platform/security/web-access-controller`

But latest `corp-web-v2` does not yet have real solutions pages; the navigation still points to placeholders.

### Rules

#### 6-A. ACP umbrella product alias

Rule:
- `/:locale?/product/access-control`
  -> `/:locale?/plans?acp`

#### 6-B. ACP platform/security detailed aliases

Rule:
- `/:locale?/platform/security/database-access-controller`
  -> temporary `/:locale?/plans?acp`
- `/:locale?/platform/security/system-access-controller`
  -> temporary `/:locale?/plans?acp`
- `/:locale?/platform/security/kubernetes-access-controller`
  -> temporary `/:locale?/plans?acp`
- `/:locale?/platform/security/web-access-controller`
  -> temporary `/:locale?/plans?acp`

Important:
- these should be temporary only
- once real `solutions/acp/*` routes ship in `corp-web-v2`, replace the temporary `plans?acp` fallback with direct solution-page redirects

## 7. Webinar form pseudo-pages

### Why

Logs show:
- `/features/demo/webinars/form-1`

### Rule

- `/:locale?/features/demo/webinars/form-:n`
  -> `/:locale?/features/demo?category=webinars`

Reason:
- preserves user arrival in the closest still-supported section

## 8. Locale and malformed-path cleanup

### Rules

#### 8-A. Missing locale normalization

If a legacy route exists in both locale and non-locale forms, normalize to the new canonical locale behavior used by `corp-web-v2`.

Examples:
- `/news/:slug` -> `/company/news/:slug`
- `/blog/:slug` -> `/blog/:id/:slug` preserving locale if present

#### 8-B. Quote/encoding cleanup

Rule:
- malformed encoded leading quote patterns such as `/%E2%80%9C/features/demo/use-cases/24`
  -> sanitize leading punctuation and retry the redirect matcher
  -> if matched, redirect to canonical destination
  -> otherwise fall back to `/:locale?/features/demo`

#### 8-C. JavaScript pseudo-URLs

Rule:
- paths like `/javascript:throw new Error(...)`
  -> do not redirect
  -> return `404`

## 9. Explicit no-redirect rules

Do not redirect the following families to the homepage or product pages:
- `/*.php`
- `/xmlrpc.php`
- `/.aws/*`
- `/_profiler/*`
- `/admin/phpinfo.php`
- `/phpinfo*`
- `/test.php`
- scanner-like dotfiles or probe URLs

Recommended behavior:
- keep `404`
- optionally use `410` for retired deterministic machine endpoints

Reason:
- redirecting attack/probe traffic pollutes analytics
- it can create soft-404 SEO problems
- it can increase operational noise on real pages

## Implementation model

Use three layers.

### Layer 1. Exact mapping table

Use a data file for high-value exact redirects:
- blog slug -> new blog ID route
- whitepaper ID/slug -> new whitepaper route
- resources article slug -> migrated destination
- top GSC landing pages with changed structure

Suggested file shape:

```ts
export const exactRedirects = {
  "/blog/querypie-the-data-governance-platform-becomes-okta-integration-network-partner-in-korea": "/blog/25/querypie-ai-terrasky-mitoco-buddy-announcement",
  "/features/documentation/white-paper/10-qp-devsecops-pipeline": "/white-paper/10/qp-devsecops-pipeline",
};
```

### Layer 2. Family pattern rules

Use route handlers or middleware for stable family rules:
- whitepaper root
- resources/learn aliases
- chat/publication
- news/company aliases
- product/platform/security aliases

### Layer 3. Catch-all runtime 404 observability

For everything still unmatched, force runtime-visible 404 logging in `corp-web-v2` so the remaining misses can be measured and triaged after launch.

## Pre-cutover checklist

Before enabling the new site on the main production domain:

- exact blog redirect map generated
- exact whitepaper redirect map generated
- resources/learn mapping generated or category fallback approved
- locale-prefixed chat publication redirect implemented
- product/platform/security temporary redirects implemented
- news alias redirects implemented
- scanner/probe no-redirect rules implemented
- top current 404 families tested manually
- Vercel preview verified for redirect response codes and destinations
- runtime-visible catch-all 404 logging enabled for post-launch triage

## Recommended first implementation batch

If only a narrow first batch can be shipped, do these first:

1. `/chat/publication/:path*` and `/:locale/chat/publication/:path*`
2. `/features/documentation/white-paper` -> category page
3. `/features/documentation/white-paper/:id/:slug?` -> `/white-paper/:id/:slug?`
4. `/resources/learn/documentation*` -> `/features/documentation*`
5. `/resources/learn/tutorials*` -> manuals fallback
6. `/news/:slug` -> `/company/news/:slug`
7. no-redirect scanner/probe exclusions

That batch alone should remove a large portion of the currently observed avoidable 404s.

## Bottom line

The redirect system for `corp-web-v2` should not be a single blunt homepage redirect.
It needs:
- exact content-preserving redirects for migrated content
- family-level fallbacks for unmigrated legacy sections
- explicit exclusions for probe traffic
- runtime observability for what remains

That is the minimum viable redirect policy for preventing predictable 404 regressions during cutover.
