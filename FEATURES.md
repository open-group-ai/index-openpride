# OpenPride feature status

Updated 2026-12-05. Statuses: **verified** (deployed and independently checked), **implemented** (code merged, not yet verified in the named environment), **partial**, **planned**, **externally blocked**.
Evidence: dev https://dev.openpride.run rev `16f33c2` — API tests 18/18, signed-in E2E 28/28, browser checks at 1440px/390px with no console errors. Production status is recorded in the release evidence in docs-dev-openpride once deployed.

| Area | Web | iOS | API | Status (dev) | Notes |
|---|---|---|---|---|---|
| Public discovery: events, organizations, resources, news | ✓ | ✓ | ✓ | verified | Demo content labelled “Demo”; never shown in production |
| Event detail, RSVP + waitlist (OpenPride-owned events) | ✓ | ✓ | ✓ | verified | Imported OpenParty events hand off to OpenParty; no local RSVP |
| Community: groups, posts, comments, reactions, polls | ✓ | ✓ | ✓ | implemented | |
| Organizer studio: orgs, events, publish, volunteers, social drafts | ✓ | — | ✓ | implemented | Social drafts are never auto-posted |
| Admin console: moderation, news sources, integrations, audit | ✓ | — | ✓ | implemented | |
| City Graph + City Hubs (Lisboa, Porto) | ✓ | ✓ | ✓ | verified | Development cities only; no production pilot city yet (needs verified partner inventory) |
| Places with provenance, trust status, freshness, corrections | ✓ | ✓ | ✓ | verified | Verification requires a human admin |
| Pride Passport (private, export, delete, per-item share) | ✓ | ✓ | ✓ | verified | |
| Collaborative Group Plans (items, votes, revocable invite links, ICS) | ✓ | ✓ | ✓ | verified | |
| Pride Concierge chat (shared inference gateway, deterministic fallback) | ✓ | ✓ | ✓ | verified | |
| Concierge workflows (6) with confirmation, receipts, resume, cancel | ✓ | ✓ | ✓ | verified | plan_weekend, plan_with_friends, explore_city, organize_event, find_resource, creator_campaign |
| Integration capability registry | ✓ | — | ✓ | verified | OpenParty: discovery/detail available, RSVP/tickets unavailable. OpenMedia: health only |
| OpenParty event import (.run, source country/timezone) | — | — | ✓ | verified | Read-only public API |
| OpenMedia account linking / campaigns | — | — | — | externally blocked | No consented, scoped OpenMedia contract yet |
| Universal links (AASA) | — | ✓ | ✓ | implemented | Needs production deploy + App Store build |
| Payments / subscriptions | — | — | — | planned | No approved provider; nothing on sale |
| Calendar/maps/push/identity connectors (OP-EVO-015) | — | partial | — | planned | iOS EventKit write-only export; no Google Calendar / push yet |
| iOS App Store submission | — | — | — | externally blocked | Needs App ID + App Store provisioning profile; submission through the authorized release owner |

Repositories: [openpride](https://github.com/open-group-ai/openpride) · [openpride-ios](https://github.com/open-group-ai/openpride-ios) · [docs-openpride](https://github.com/open-group-ai/docs-openpride) · [docs-dev-openpride](https://github.com/open-group-ai/docs-dev-openpride)
