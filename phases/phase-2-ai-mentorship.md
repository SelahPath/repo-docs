# Phase 2 — Guided AI & Safe Mentorship

> Status: ⬜ Not Started | Depends on: Phase 1 complete + live ≥ 4 weeks

Phase 2 deepens the spiritual guidance experience by adding a bounded AI study helper, a full
mentor matching workflow, improved moderation tooling, enhanced analytics, and optional Meilisearch
for content discovery.

---

## Goals

- Users can ask scripture questions and receive grounded, citation-based AI answers
- Users can be matched with a verified mentor for discipleship support
- Admins can monitor AI safety flags and manage moderation workflows
- Analytics provide actionable retention and engagement insights
- Platform is operationally ready for growth (scaling, monitoring, alerting)

---

## Module 1 — AI Study Helper

### Mobile
- [ ] AI Study Helper screen (chat-style input + response cards)
- [ ] Scripture citation chips (tap to open passage)
- [ ] AI disclaimer: "This is a study aid, not pastoral advice"
- [ ] Escalation state: sensitive topic → suggest mentor
- [ ] Loading state (typing indicator)
- [ ] History of recent AI questions (last 10 only)
- [ ] `POST /ai/study-helper` integration
- [ ] Clearly labelled "Powered by AI" badge on all responses

### API
- [ ] `POST /ai/study-helper` endpoint
- [ ] LLM integration (OpenAI / Anthropic / local model) via service class
- [ ] Prompt grounding: append scripture context to every prompt
- [ ] Safety filter: detect sensitive categories (self-harm, abuse, crisis)
  - [ ] `SafetyFilterService` — keyword + LLM-based detection
  - [ ] On flag: return escalation response, do not pass raw response through
- [ ] `ai_interactions` record stored (prompt hash, not plain text)
- [ ] Rate limit: max 10 AI questions per user per day
- [ ] Admin can disable AI feature globally via config flag

### Admin
- [ ] AI safety flags table (flagged sessions, flag reason, escalated status)
- [ ] Flag review workflow (mark reviewed, escalate to mentor, dismiss)
- [ ] AI quality sample viewer (anonymised, only for consent-given sessions)
- [ ] Prompt template manager (admin can update system prompts)
- [ ] AI usage analytics: questions/day, flag rate, escalation rate

### Tests
- [ ] Flutter: AI response rendered correctly; escalation state shown
- [ ] Laravel: safety filter unit tested with fixture prompts
- [ ] Laravel: rate limiting enforced (11th request rejected)
- [ ] Laravel: `ai_interactions` stored correctly; no plain prompt text in DB

---

## Module 2 — Mentor Matching & Workflow

### Mobile
- [ ] Mentor request detail screen (user can see their request status)
- [ ] Assigned mentor profile screen (bio, tradition, verified badge)
- [ ] Mentor message thread screen (async, text-only, no real-time at Phase 2)
- [ ] Session notes from mentor (admin-submitted)
- [ ] Request closure screen ("Your mentor session is complete")

### API
- [ ] `GET /mentor-requests/my` — user's own requests + status
- [ ] `GET /mentor-requests/{id}/messages` — thread messages
- [ ] `POST /mentor-requests/{id}/messages` — send message (queued delivery)
- [ ] `GET /mentors` — browse approved mentors (public profiles)
- [ ] `POST /mentors/{id}/request` — request specific mentor (optional)
- [ ] `MentorReplyNotificationJob` — push notification when mentor sends a message

### Admin
- [ ] Mentor application review queue
- [ ] Mentor approve / suspend / permanently remove flow
- [ ] Request assignment → select mentor from approved list
- [ ] Thread viewer (admin can monitor with audit log)
- [ ] Escalation workflow (flag to senior admin, restrict user, contact emergency)
- [ ] Incident log per mentor request
- [ ] Mentor capacity tracking (current assignments vs. max capacity)

### Tests
- [ ] Laravel: mentor approval state machine
- [ ] Laravel: thread message delivery + notification dispatch

---

## Module 3 — Moderation Tooling

### Admin
- [ ] Reports queue (future: in-app report button for Phase 3)
- [ ] User warning system (admin can issue warning with reason)
- [ ] Temporary account suspension flow
- [ ] Permanent ban workflow (requires `super_admin` + reason)
- [ ] Moderation action templates (pre-written reasons)
- [ ] All moderation actions emit `AuditLog` events with evidence

### API
- [ ] `POST /admin/users/{id}/warn` (admin only)
- [ ] `POST /admin/users/{id}/suspend` (admin only)
- [ ] `POST /admin/users/{id}/unsuspend` (admin only)

---

## Module 4 — Analytics Dashboard

### Admin
- [ ] Daily Active Users (DAU) graph (7d, 30d)
- [ ] Session Completion Rate (% completed vs started per day)
- [ ] Day-7 and Day-30 retention cohort view
- [ ] Prayer Engagement: prayer items created / prayers logged per day
- [ ] Journal Engagement: entries created per week
- [ ] AI Study Helper: questions/day, flag rate, escalation rate
- [ ] Mentor: pending requests, avg time to assignment, completion rate
- [ ] Donation: MTD total, unique donors, allocation progress
- [ ] Data export: CSV export for any metric table

### Implementation
- [ ] Analytics aggregated nightly by scheduled job (never calculated on-demand from raw data)
- [ ] Aggregated stats stored in `analytics_snapshots` table
- [ ] No PII (personally identifiable information) in analytics tables
- [ ] Admin analytics use `super_admin` role only for user-level drill-down

### Tests
- [ ] Laravel: aggregation job produces correct counts against fixture data

---

## Module 5 — Enhanced Notifications

### Mobile
- [ ] Notification preferences screen (per-type toggles)
- [ ] Quiet hours configuration (no notifications in time window)
- [ ] Weekly encouragement card (non-push, in-app)
- [ ] Prayer answered anniversary reminder ("1 year ago you recorded an answered prayer...")

### API
- [ ] `PUT /me/notification-preferences`
- [ ] `WeeklyEncouragementJob` — personalised in-app card
- [ ] `AnsweredPrayerAnniversaryJob` — 1-year follow-up reminder
- [ ] Quiet hours respected in all notification dispatch logic

---

## Module 6 — Content Discovery (Optional / Meilisearch)

- [ ] Meilisearch service set up and indexed
- [ ] Scripture passage search: `GET /search/scripture?q=`
- [ ] Study prompt search: `GET /search/prompts?q=`
- [ ] Search results screen (mobile)
- [ ] Admin: re-index command (`php artisan search:reindex`)

---

## Phase 2 Quality Gates

- [ ] AI safety filter tested with red-team prompt set (50+ scenarios)
- [ ] Mentor workflow end-to-end QA on staging
- [ ] Analytics aggregation job validated against known fixture data
- [ ] `flutter test --coverage` ≥ 75%
- [ ] `php artisan test --coverage` ≥ 75%
- [ ] Load test: API handles 1,000 concurrent users without degradation

---

## Phase 2 Sign-Off

- [ ] AI guardrails reviewed by product lead and safety-aware advisor ✓
- [ ] Mentor matching workflow QA passed ✓
- [ ] Analytics dashboard reviewed by product team ✓
- [ ] Security review: AI prompt injection, mentor data privacy ✓
