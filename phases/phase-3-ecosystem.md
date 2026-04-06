# Phase 3 — Church & Mission Ecosystem

> Status: ⬜ Not Started | Depends on: Phase 2 complete + product-market fit confirmed

Phase 3 scales Selar Path from an individual habit app into a community and mission ecosystem.
It adds optional group rhythms, church dashboards, missionary partner transparency, and
self-hosted deployment options for churches and partner organisations.

---

## Goals

- Small groups and churches can use Selar Path together with shared rhythms
- Missionaries can post updates visible to donors within the app
- Church leaders can see aggregate (not individual) group engagement
- Partner organisations can deploy a self-hosted instance
- Platform is multi-tenant capable at the admin layer

---

## Module 1 — Group Rhythms

### Concept
A "Group" is a collection of users (small group, accountability pair, church congregation)
who share a common daily plan and can see each other's completion status (not content).

Privacy rule: Groups can see **who completed** a session, never **what they wrote**.

### Mobile
- [ ] Group discovery / join screen
- [ ] Group home screen (members list, completion heat map)
- [ ] Shared plan view (same content as solo, but group-context header)
- [ ] "Praying for you" gesture (tap to silently encourage another member)
- [ ] Group prayer list (shared, read-only for members; write for leader)
- [ ] Group invite via deep link or code

### API
- [ ] `GET /groups` — user's groups
- [ ] `POST /groups` — create group (becomes leader)
- [ ] `POST /groups/{id}/join` — join with invite code
- [ ] `GET /groups/{id}/members` — public completion status only
- [ ] `POST /groups/{id}/pray-for/{userId}` — silent encouragement action
- [ ] `GET /groups/{id}/prayer-list` — shared prayer items
- [ ] Privacy enforced server-side: no content exposed in group endpoints

### Admin
- [ ] Groups table (name, leader, member count, status)
- [ ] Group moderation: dissolve group, remove member, transfer leadership

### Tests
- [ ] Laravel: verify group endpoints never return journal/prayer body content
- [ ] Laravel: group completion endpoint returns binary status only

---

## Module 2 — Church Dashboard (Optional Add-On)

### Concept
A church admin view for leaders to see aggregate engagement across their congregation.
Access is opt-in by users; no individual spiritual content is ever visible.

### Admin / Church Dashboard
- [ ] Church profile setup (name, denomination, leader info)
- [ ] Member invitation (email or SMS link)
- [ ] Aggregate engagement view:
  - [ ] Active members this week
  - [ ] Session completion rate (group-level %)
  - [ ] Prayer items created (count only)
  - [ ] Most-used growth track
- [ ] Export church engagement report (PDF, aggregate data only)
- [ ] Church leader role: limited read-only analytics; no user-level access

### Privacy Enforcement
- [ ] User must explicitly opt into church dashboard visibility via profile settings
- [ ] Church dashboard data is aggregated; no individual rows visible to church leader
- [ ] Opt-out removes user from church group entirely

---

## Module 3 — Missionary Partner Transparency

### Mobile
- [ ] Missionaries listing screen (active supported missionaries)
- [ ] Missionary profile screen (bio, location, photo, reports)
- [ ] Missionary report detail screen (formatted long-form update)
- [ ] "Pray for this missionary" action → adds to prayer list
- [ ] Donation attribution: "X% of your gift supports this missionary"

### API
- [ ] `GET /missionaries` — public list
- [ ] `GET /missionaries/{id}` — profile + reports
- [ ] `POST /prayer-items` with missionary context tag (already exists)

### Admin
- [ ] Missionary report submission → admin approval queue
- [ ] Publish missionary report → visible to all users in app
- [ ] Photo upload for missionary profiles (S3)

---

## Module 4 — Self-Hosted Deployment

### Goal
Allow a church or organisation to deploy their own Selar Path instance against their own
database, with their own branding, while using the open-source codebase.

### Deliverables
- [ ] Docker Compose deployment file (`docker-compose.prod.yml`)
- [ ] Environment variable reference (`.env.example` fully documented)
- [ ] Database migration + seed guide for fresh install
- [ ] Custom branding guide:
  - [ ] App name override
  - [ ] Colour token override in `theme.dart` (Flutter)
  - [ ] Logo asset replacement guide
- [ ] `SELF_HOSTING.md` in `repo-docs/`
- [ ] Admin setup wizard (first-run: create super_admin account)
- [ ] Health check endpoint: `GET /health` (returns DB, Redis, queue status)
- [ ] Runbook for common ops tasks (`repo-docs/runbook.md`)

---

## Module 5 — Platform Maturity & Observability

### Monitoring
- [ ] Application error tracking (Sentry or Bugsnag) integrated
- [ ] Uptime monitoring with alerting (BetterUptime or similar)
- [ ] Queue depth alerts (alert if queue depth > 500)
- [ ] Database slow query logging enabled
- [ ] API p95 response time dashboard

### Performance
- [ ] API response time target: p95 < 200ms for GET endpoints
- [ ] Queue throughput: 10,000 jobs/hour on production hardware
- [ ] Flutter app cold start < 2 seconds (profiled on mid-range Android)
- [ ] Admin panel initial load < 1.5 seconds

### Compliance
- [ ] GDPR data export endpoint fully tested
- [ ] GDPR deletion (anonymisation + soft delete) fully tested
- [ ] Privacy policy updated to reflect all Phase 3 data uses
- [ ] Terms of service updated for group + church features

---

## Module 6 — Open Source & Community

- [ ] Public roadmap published (GitHub Projects or Linear)
- [ ] Contributor guide updated with Phase 3 architecture details
- [ ] Issue templates created: bug, feature, content, security
- [ ] First community release tagged: `v1.0.0`
- [ ] Changelog maintained in `CHANGELOG.md`
- [ ] Security disclosure email configured: `security@selahpath.app`
- [ ] Discussions enabled on GitHub for community Q&A

---

## Phase 3 Quality Gates

- [ ] Group privacy audit: third-party review of group data endpoints
- [ ] Church dashboard reviewed by church community representative
- [ ] Self-hosted deployment tested on clean VPS by team member not involved in build
- [ ] Load test: 5,000 concurrent users without degradation
- [ ] `flutter test --coverage` ≥ 80%
- [ ] `php artisan test --coverage` ≥ 80%

---

## Phase 3 Sign-Off

- [ ] Group / church privacy model reviewed and approved by product lead ✓
- [ ] Self-hosted deployment guide tested by external volunteer ✓
- [ ] Missionary transparency features reviewed by missions-familiar advisor ✓
- [ ] v1.0.0 release candidate deployed to production staging ✓
- [ ] Community launch announcement prepared ✓
