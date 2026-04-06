# Selar Path — Admin Console Specifications

> Version 1.0 | April 2026

---

## Overview

The admin console is a Laravel Livewire web application accessible at `admin.selahpath.app`.
It is used by operators to manage users, content, mentors, donations, notifications, and audit trails.

**Access levels:**

| Role | Access |
|------|--------|
| `admin` | All modules except role management and hard deletions |
| `super_admin` | Full access including role changes, hard deletes, and system configuration |

**Design:** Follows the Selar Path Liquid Glass design system with bento-grid layout, glass panels, aurora background, and gold accents.

---

## Navigation Structure

```
Sidebar
├── 📊  Dashboard          (overview, bento stats)
├── 👥  Users              (search, inspect, moderate)
├── 📖  Content            (tracks, plans, passages, audio)
├── 🤝  Mentorship         (applications, requests, incidents)
├── 💛  Donations          (gifts, allocations, missionaries)
├── 🔔  Notifications      (schedules, campaigns, delivery log)
├── 🛡   Moderation        (AI flags, reports, moderation log)
├── 📈  Analytics          (retention, session, engagement)
└── ⚙️  Settings           (admin users, roles, system config)
```

---

## Module 1 — Dashboard

```
┌───────────────────────────────────────────────────────────┐
│  glass-panel  stat-card × 4  (Active Users, Sessions,     │
│               Prayers Logged, Donations MTD)               │
├───────────────────────────┬───────────────────────────────┤
│  Session Completion Chart │  Quick Actions                │
│  (last 7 days, bar chart) │  + New Plan                   │
│  glass-panel              │  + Send Notification          │
│                           │  + View AI Flags              │
│                           │  glass-panel                  │
├────────────────────────────┬──────────────────────────────┤
│  Mentor Pending Queue      │  Recent Audit Log            │
│  (top 5 unassigned)        │  (last 10 admin actions)     │
│  glass-panel               │  glass-panel                 │
└────────────────────────────┴──────────────────────────────┘
```

**Features:**
- Stat cards auto-refresh every 60 seconds (`wire:poll.60s`)
- Session chart uses Chart.js via Livewire + glass-themed configuration
- Quick actions dispatch Livewire events to open modals
- All numbers are aggregated — no individual user data on dashboard

---

## Module 2 — User Management

### User Table
- Search: name, email (debounced 300ms)
- Filter: status (`active`, `suspended`, `pending_deletion`)
- Sort: email, created_at, last_active_at
- Columns: Name, Email, Track, Status, Last Active, Created, Actions
- Pagination: 20 per page

### User Detail View
- Read-only view: email, status, current track, onboarding state, last active
- Aggregates (safe to show): total sessions, total prayers created, account age
- **Never shown:** journal content, prayer text, assessment answers
- Actions: Suspend, Unsuspend, Request manual deletion, Assign track, View audit trail

### Account Deletion Workflow
1. Admin clicks "Request Deletion" → modal with reason text required
2. Job queued: `ScheduleUserDeletionJob` (30-day hold)
3. User emailed: "Account to be deleted in 30 days"
4. `super_admin` can trigger immediate deletion (logged to audit)

---

## Module 3 — Content Management

### Growth Tracks
- Table: Name, Slug, Duration (mins), Status, Plans Count, Actions
- Form: Name, Description, SessionDurationMinutes, IsActive
- Cannot delete a track with active user assignments (soft-archive only)

### Daily Plans
- Table: Title, Track, Date, Status (draft/published/archived), Steps Count
- Form:
  - Title, Theme, Track assignment, Plan date
  - Status toggle: Draft → Published (irreversible once users have sessions)
- Child: Daily Plan Steps editor

### Daily Plan Steps Editor
- Inline list of 6 steps in fixed order: Listening, Reading, Study, Meditation, Prayer, Action
- Each step: Title, Content (rich text), Scripture Passage picker, Audio picker, Duration
- Drag-to-reorder within same step type is NOT supported (fixed sequence)
- Publish plan: all steps must be filled before publish is available

### Scripture Passages
- Table: Reference, Version, Book, Created
- Form: Version (dropdown), Book, Chapter, Verse Start, Verse End, Text (textarea)
- Import: upload CSV or run artisan importer from `repo-content-tools`

### Audio Resources
- Table: Title, Type, Duration, Linked Passage, Storage Path
- Form: Title, Type (reading/teaching/ambient), File upload → auto-stored to S3

### Study Prompts
- Table: Type, Linked Passage, Prompt Text preview
- Form: Type (study/meditation/action), Passage picker, Prompt text

---

## Module 4 — Mentorship Operations

### Mentor Applications
- Table: Name, Tradition, Applied, Verification Status
- Actions: Review (view bio, verification docs), Approve, Decline
- Approval: sends email to user; creates `mentor_profiles` record
- Capacity field: admin sets max concurrent mentee assignments

### Mentor Requests Queue
- Table: User (email, no name), Category, Urgency, Status, Created
- Filter: Status (pending/assigned/closed/escalated)
- Assign: select approved mentor from dropdown (filtered by capacity and tradition match)
- Close / Escalate: requires reason note → logged to audit

### Incident Log
- Table: Mentor, Request, Severity, Reported By, Status
- Form: describe incident, set severity, flag mentor for review
- Incidents link to `audit_logs` and can trigger mentor suspension

---

## Module 5 — Donations & Transparency

### Gift Records
- Table: Date, Amount, Currency, Method, Status, Anonymous?
- Filter: date range, status, method
- Export: CSV for accounting
- **Never shown:** full card numbers, CVV, or raw payment tokens

### Donation Allocations
- Table: Label, Description, Amount, Period, Public?
- Form: Label, Description, Amount (cents), Period Start/End, IsPublic toggle
- Public allocations appear on mobile donation page

### Missionaries
- Table: Name, Location, Active?
- CRUD form with bio, location, photo upload

### Missionary Reports
- Table: Missionary, Title, Published?
- Form: Title, Body (rich text), Missionary picker
- Publish toggle → visible in mobile app on publish

---

## Module 6 — Notification Operations

### Reminder Schedules
- Table: Type, Default Time, Enabled
- Types: daily_reminder, re_entry_prompt, answered_prayer_prompt, weekly_encouragement
- Per-type: default time, enabled/disabled toggle, max frequency

### Campaign Notifications
- Form: Title, Body, Segment (all users / track / no session this week), Send At
- Preview: rendered notification card
- Send: dispatches `CampaignNotificationJob` per eligible user in chunks

### Delivery Log
- Table: User (anonymised), Type, Channel, Sent At, Status
- Filter: date, type, channel, status (delivered/failed/pending)

---

## Module 7 — Moderation & AI Safety

### AI Safety Flags
- Table: Created, Flag Reason, Escalated, Reviewed
- Detail: shows `response_summary` (never raw prompt), flag reason, session context
- Actions: Mark Reviewed, Escalate to mentor queue, Disable AI for user

### Moderation Actions Log
- Table: Admin, Action, Subject, Reason, Timestamp
- Immutable — never editable or deletable

---

## Module 8 — Analytics

All analytics data is pre-aggregated nightly. No real-time per-user queries.

### Retention
- Day-7 cohort retention: new users per week × % still active at day 7
- Day-30 cohort retention chart

### Sessions
- Sessions started per day (bar chart, 30d)
- Session completion rate per day (line chart, 30d)
- Average session duration (by track)

### Prayer
- Prayer items created per week
- Prayers logged (prayed, answered, snoozed) per week
- Answered prayer rate

### Donations
- MTD total, annual total
- Donors per month (count only)
- Allocation progress meter

### Export
All metric tables have "Export CSV" button. Exports are generated as background jobs delivered to admin's email.

---

## Permissions Matrix

| Action | admin | super_admin |
|--------|-------|-------------|
| View users | ✓ | ✓ |
| Suspend user | ✓ | ✓ |
| Delete user (30-day) | ✗ | ✓ |
| Manage content | ✓ | ✓ |
| Publish plans | ✓ | ✓ |
| Approve mentors | ✓ | ✓ |
| Manage donations | ✓ | ✓ |
| Manage admin users | ✗ | ✓ |
| Change roles | ✗ | ✓ |
| View audit log | ✓ | ✓ |
| Export user data | ✗ | ✓ |
