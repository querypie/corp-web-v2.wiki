# querypie.com Full Migration Scope and Priorities

Last updated: 2026-04-25

Source-of-truth product snapshots used for this page:
- `querypie/corp-web-v2` `origin/main`: `ce3007a72dab1e259cd8d6d62f1a7178506aac29`
- `querypie/corp-web-app` `main`: `c1355a5df5c4c68431a1d5a7507382f33fa6ba08`
- `querypie/corp-web-contents` `main`: `0ecd28031bd13c0ad5f334ad512a51b758e4808b`

## Goal definition

This page redefines the migration goal with the following priority order.

### Primary goal

Move all current `querypie.com` pages, content, and user-facing functionality into `corp-web-v2`.

This means the default assumption is:
- migrate everything first
- do not proactively drop pages or functions
- any exclusion or retirement should be explicitly reviewed by the user afterward

### Two core improvement axes of `corp-web-v2`

`corp-web-v2` is intended to improve the legacy website in two main ways:

1. Repository and operation improvement
   - integrate the split legacy structure (`corp-web-app` + `corp-web-contents`) into one repository/application
   - improve feature development speed
   - improve operational efficiency and editorial management efficiency

2. Design renewal
   - apply the new design system / visual refresh
   - modernize the information architecture and UI without losing current site coverage

### Important constraint

Outside those two improvement axes, the migration target should be treated as:
- preserve existing public pages and user-facing functions by default
- preserve legacy entry points through direct migration or redirects
- only remove a feature after explicit review/approval

## Strategic interpretation

The migration should not be framed as “build a smaller new marketing site.”
It should be framed as:
- rebuild the whole current `querypie.com` public surface inside `corp-web-v2`
- then improve the operating model and design on top of that

That changes the implementation priority substantially.

## Current legacy public surface to treat as in scope

Based on legacy repository structure and current production behavior, the migration scope should include at least the following families.

### A. Core marketing and corporate pages

- home
- plans / pricing
- company/about-us
- company/certifications
- company/contact-us
- company/news and news detail pages
- legal pages
  - privacy policy
  - terms of service / terms of use
  - eula
  - cookie preference

### B. Demo and documentation families

- features/demo list and detail pages
- features/documentation list and detail pages
- download flows / gated content flows
- white papers
- blogs
- manuals / glossary / introduction documents
- webinars / webinar-related content

### C. Solution and product-information families

These are currently very important because `corp-web-v2` latest main still does not have full parity here.

- `/solutions/aip`
- `/solutions/acp`
- solution detail / child pages
  - ACP access-controller pages
  - AIP integration / MCP / usage-based pages
  - FDE/FDES-related pages
- legacy product / platform / security aliases that currently resolve into the old site

### D. Search and discoverability surfaces

- `/search`
- any public search/discover entry points that legacy users can still reach
- legacy list/category landing pages that are effectively part of discovery UX

### E. Public article / historical-content entry points

These must be treated as real migration scope, not noise, because they still appear in logs and search visibility.

- legacy blog article URLs
- legacy whitepaper URLs
- legacy resources/learn URLs
- legacy demo/documentation article URLs
- historical aliases and slug patterns still used by external links or search indexes

### F. Public redirect surfaces already used in production

These are part of the user-visible system and need to be preserved or intentionally replaced.

- `chat/publication` family
- old article permalink patterns
- locale-prefixed legacy routes
- legacy category and list endpoints

### G. Conversion and lead-capture functions

- contact-us form
- content lead/download form
- demo request flows
- community license apply flow
- associated download and file delivery flows

### H. Analytics / tracking / operational observability functions

These are not “pages,” but they are still part of the functional replacement scope.

- Google Analytics / gtag behavior
- key CTA / conversion event tracking
- any required marketing or funnel tracking
- runtime observability for production issues

## What latest `corp-web-v2` already covers reasonably well

The following are relatively strong or already present in `corp-web-v2` latest main:

- home
- plans
- company pages
  - about us
  - certifications
  - contact us
  - news
- demo list/detail/download
- documentation list/detail/download
- blog route family
- white-paper route family
- legal pages
- community-license route and API
- admin CMS for demo/documentation/news
- authored file-based content model
- consolidated repo/app architecture

These are the strongest foundation for the migration.

## What is still a major gap relative to the new goal

### 1. Solutions and product-information parity

Latest `corp-web-v2` navigation still points Solutions items to placeholder pages:
- `/aip-not-found`
- `/acp-not-found`
- `/fdes-not-found`

Under the new migration goal, this is not a “nice-to-have later” area.
This becomes a top-tier migration blocker.

### 2. Search parity

Legacy public search exists.
Current `corp-web-v2` does not yet present a real public `search` route.

### 3. Historical URL/permalink preservation

Legacy production logs show real 404 demand on:
- whitepaper URLs
- blog URLs
- resources/learn URLs
- chat publication URLs
- old company/news/product aliases

Under the new goal, these should be treated as migration workload, not just redirect cleanup.

### 4. Tracking and analytics parity

Legacy `corp-web-app` contains GA/gtag, Hotjar, search integration, and reporting-related logic.
Current `corp-web-v2` latest main does not yet show full parity.

### 5. Content-type and release-workflow completeness

If `corp-web-v2` is replacing the whole site, it must eventually own:
- all still-relevant content families
- the editorial workflow to manage them safely

## Priority buckets

The buckets below are designed for migration planning, not final deletion decisions.
If something appears in a lower bucket, that does NOT mean “remove it.”
It means “review after core migration is safe.”

## P0 — Must migrate for full `querypie.com` replacement

These should be treated as default in-scope and required.

### Public pages and route families

- home
- plans/pricing
- company/about-us
- company/certifications
- company/contact-us
- company/news and news detail
- legal pages
- features/demo list/detail/download
- features/documentation list/detail/download
- blog articles and blog landing behavior
- whitepaper articles and whitepaper landing behavior
- solutions/aip family
- solutions/acp family
- key FDE/FDES public pages or equivalent destinations
- search page / public search UX

### User-facing functional flows

- contact-us submission
- content lead/download submission
- community-license apply
- demo CTA / request flows
- file and gated-download delivery

### Migration support work

- legacy permalink mapping
- redirect matrix for old URLs
- locale-preserving redirects
- production-grade analytics parity
- SEO continuity for top landing pages

## P1 — Strongly recommended, but can be staged after P0 if necessary

These are important to a high-quality replacement, but some can follow immediately after core parity.

### Operations and management improvements

- complete CMS type coverage for all actively used content families
- server-side SEO persistence
- editorial release workflow from stage to production
- authoring/operations guide for editors

### Design/system improvements that support scale

- unify visual patterns across all migrated families
- eliminate placeholder/temporary IA artifacts
- consolidate repeated CTA and link logic
- strengthen route-level and redirect-level automated tests

### Observability improvements

- runtime-visible 404 tracking for unmatched routes
- post-cutover monitoring dashboard/checklist
- 404/500 regression sampling after rollout

## P2 — Review-needed features/functions

These should be inventoried and reviewed by the user before deciding whether they must remain, be redesigned, or be retired.
These are not safe to drop silently.

### Candidate review-needed items

- legacy `wiki/*` surface from `corp-web-app`
- docs-related public surfaces not clearly migrated into `corp-web-v2`
- older discoverability/listing aliases (`resources/discover/*`, `resources/learn/*` variants)
- historical article archive constructs
  - author pages
  - tag archives
  - AMP variants
- internal or semi-public entry points accidentally reachable from production
- old product/platform/security aliases whose canonical IA is changing
- public assets or media path conventions relied on by external links

Recommended review method:
- keep them in scope until classified
- then review one family at a time with the user

## P3 — Likely excludable or de-prioritizable, pending user review

These are the items that currently look less important to keep as first-class migrated experiences, but they still require explicit confirmation before exclusion.

### Likely excludable or not first-class migration targets

- probe/scanner-only paths
  - phpinfo/php/xmlrpc/dotfile probes
- malformed JavaScript pseudo-URLs or broken encoded paths
- obsolete machine-generated image resize URLs when original assets are no longer needed
- clearly internal-only experiment/debug pages with no public value
- stale duplicate legacy aliases where a canonical replacement is already in place and validated

Important:
- this bucket is only a recommendation bucket
- do not remove these without review if they might still carry user or SEO value

## Initial feature classification table

| Family / Function | Current recommendation | Why |
|---|---|---|
| Home / Plans / Company / Legal | Must migrate | Core public site surface |
| Demo / Documentation | Must migrate | Core public content and conversion surface |
| Blog / Whitepaper | Must migrate | Search and long-tail traffic value |
| Solutions AIP / ACP / FDES | Must migrate | Major IA gap in latest v2, still public-facing |
| Search | Must migrate | Legacy public capability still part of site surface |
| Contact / Download / Community License | Must migrate | Core conversion flows |
| Legacy permalinks / redirects | Must migrate | Required to avoid traffic and SEO loss |
| Analytics / event tracking parity | Must migrate | Functional replacement, not optional polish |
| CMS release workflow | Strongly recommended | Important for safe long-term ownership |
| Wiki/docs legacy surfaces | Review needed | May need migration, redirect, or retirement decision |
| Archive/author/tag/AMP legacy pages | Review needed | Some may still have SEO or external-link value |
| Scanner/probe paths | Likely excludable | Should not be treated as real content |
| Malformed URLs / JS pseudo-URLs | Likely excludable | No real user value |

## Recommended working order

Given the revised goal, the migration sequence should be:

1. Full public route inventory of current `querypie.com`
2. Full page/function inventory mapped to legacy source repos
3. P0 parity work for missing public families
   - especially Solutions and Search
4. Exact permalink and redirect mapping for legacy URLs
5. Tracking / SEO / conversion parity
6. CMS/editorial improvements
7. Design cleanup and non-critical IA optimization
8. User review of review-needed / likely-excludable families

## Immediate next tasks implied by this policy

### Task 1. Build a complete page/function inventory wiki page

Include:
- legacy route family
- current traffic evidence if available
- source repo ownership
- v2 status
- migration priority
- user review status

### Task 2. Build a Solutions migration plan

Because this is the largest obvious public gap.

### Task 3. Build a Search migration plan

Because search is part of replacement parity, not optional polish.

### Task 4. Build an exact legacy permalink mapping set

Start with:
- blog
- whitepaper
- resources/learn
- news aliases
- product/platform/security aliases

### Task 5. Build tracking parity checklist

Include:
- pageview parity
- CTA click events
- form submit events
- download events
- production validation plan

## Bottom line

The default migration policy should now be:

- `corp-web-v2` is replacing the whole `querypie.com` website
- the primary target is whole-site page/function parity
- repo consolidation and design renewal are the two strategic improvements
- everything else should default toward migration, not exclusion
- exclusions should be explicitly reviewed by the user after the feature list is fully inventoried
