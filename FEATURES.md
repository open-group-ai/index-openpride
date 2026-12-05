# OpenPride feature status

Updated 2026-12-06. Statuses: **verified** (deployed and independently checked), **implemented** (code merged, not yet verified in the named environment), **partial**, **planned**, **externally blocked**.
Evidence: dev https://dev.openpride.run rev `16f33c2` — API tests 18/18, signed-in E2E 28/28, browser checks at 1440px/390px with no console errors. Production https://openpride.run rev `5c52b73` (2026-12-05): deployed and independently verified — signed-in E2E 28/28 with temporary QA accounts, browser checks 1440/390 clean, no demo data. Evidence: [docs-dev-openpride/releases/2026-12-05-first-production-release.md](https://github.com/open-group-ai/docs-dev-openpride/blob/develop/releases/2026-12-05-first-production-release.md). Second release `2ea4dce` (connectors, analytics, QA): [evidence](https://github.com/open-group-ai/docs-dev-openpride/blob/develop/releases/2026-12-05-second-release-connectors-analytics.md). Rows marked verified are verified on dev and in production unless the note says otherwise.

| Area | Web | iOS | API | Status (dev) | Notes |
|---|---|---|---|---|---|
| Public discovery: events, organizations, resources, news | ✓ | ✓ | ✓ | verified | Demo content labelled “Demo”; never shown in production |
| Event detail, RSVP + waitlist (OpenPride-owned events) | ✓ | ✓ | ✓ | verified | Imported OpenParty events hand off to OpenParty; no local RSVP |
| Community: groups, posts, comments, reactions, polls | ✓ | ✓ | ✓ | implemented | |
| Organizer studio: orgs, events, publish, volunteers, social drafts | ✓ | — | ✓ | implemented | Social drafts are never auto-posted |
| Admin console: moderation, news sources, integrations, audit | ✓ | — | ✓ | implemented | |
| City Graph + City Hubs (Lisboa, Porto) | ✓ | ✓ | ✓ | verified | Development cities only (production shows the honest empty state); no production pilot city yet (needs verified partner inventory) |
| City Launch Studio: readiness gate, source registry (licence, terms review, kill switch), accountable stewards, claim revocation | ✓ (admin) | — | ✓ | verified | OP-EVO-2026-12-06-01 §2.1. Dev `8767f27` 16/16 HTTP checks + browser 1440/390; production `07d9913` deployed and verified (migration 0005; endpoints auth-gated; 0 hubs open). The signed-in admin UI was verified on dev only. Pilot/live is refused (409) until the gate is met; no production city meets it yet |
| Places with provenance, trust status, freshness, corrections | ✓ | ✓ | ✓ | verified | Verification requires a human admin |
| Pride Passport (private, export, delete, per-item share) | ✓ | ✓ | ✓ | verified | |
| Collaborative Group Plans (items, votes, revocable invite links, ICS) | ✓ | ✓ | ✓ | verified | |
| Pride Concierge chat (shared inference gateway, deterministic fallback) | ✓ | ✓ | ✓ | verified | |
| Concierge workflows (6) with confirmation, receipts, resume, cancel | ✓ | ✓ | ✓ | verified | plan_weekend, plan_with_friends, explore_city, organize_event, find_resource, creator_campaign |
| Integration capability registry | ✓ | — | ✓ | verified | OpenParty: discovery/detail available, RSVP/tickets unavailable. OpenMedia: health only |
| OpenParty event import (.run, source country/timezone) | — | — | ✓ | verified | Read-only public API |
| OpenMedia account linking / campaigns | — | — | — | externally blocked | No consented, scoped OpenMedia contract yet |
| Universal links (AASA) | — | ✓ | ✓ | implemented | AASA served in production; needs an App Store build to verify on device |
| Payments / subscriptions | — | — | — | planned | No approved provider; nothing on sale |
| Calendar subscription feed (private, revocable) + Google Calendar / map links (OP-EVO-015) | ✓ | partial | ✓ | verified | Prod 2ea4dce; iOS has EventKit export (permission flow not automatable) |
| Web Push (VAPID) (OP-EVO-015) | ✓ | — | ✓ | verified | Real delivery via Mozilla autopush verified on dev + prod (push-verify.mjs); browser display path not automated |
| Apple push / Sign in with Apple (OP-EVO-015) | — | — | — | externally blocked | Needs Apple credentials |
| Privacy-safe aggregate analytics + admin tab (OP-EVO-017) | ✓ | — | ✓ | verified | No per-user data; DNT/GPC + synthetic excluded; consent-based for members |
| Recurring QA every 4 h (OP-EVO-019) | — | — | — | verified | openpride-qa.timer: dev journey + read-only prod smoke |
| iOS App Store submission | — | — | — | externally blocked | App ID + App Store profile created and signed IPA 1.0.0 (202612050002) built on mac128; app record, upload and submission go through Boss (master host offline) |

Repositories: [openpride](https://github.com/open-group-ai/openpride) · [openpride-ios](https://github.com/open-group-ai/openpride-ios) · [docs-openpride](https://github.com/open-group-ai/docs-openpride) · [docs-dev-openpride](https://github.com/open-group-ai/docs-dev-openpride)
