# Phase 1 — MVP

> Status: ⬜ Not Started | Depends on: Phase 0 complete
> Target: Shippable iOS + Android app with core rhythm experience

Phase 1 delivers a complete, testable MVP that satisfies all acceptance criteria from the product
concept. When Phase 1 is done, a user can install the app, complete onboarding, build a daily
prayer and Scripture habit, and an operator can manage content from the admin panel.

---

## Acceptance Criteria (must all pass before Phase 1 release)

- [ ] A new user can install the app, complete onboarding, receive a track recommendation, and finish their first daily rhythm session without outside help
- [ ] A returning user can reopen the app and immediately see what to do today
- [ ] A user can create prayer items, receive reminders, and record answered prayers
- [ ] A user can save a private reflection and access it later
- [ ] An operator can publish a plan change from the admin panel without redeploying the mobile app
- [ ] A donor can see a clear use-of-funds explanation before giving
- [ ] The system logs all critical admin actions and handles scheduled jobs reliably
- [ ] App passes basic accessibility review (contrast, tap targets, semantic labels)

---

## Module 1 — Authentication & Profile

### Mobile
- [ ] Sign Up screen (email + password)
- [ ] Email verification prompt screen
- [ ] Login screen with error states
- [ ] Forgot Password screen
- [ ] Reset Password deep-link handling
- [ ] Account creation API integration (`POST /auth/register`)
- [ ] Login API integration (`POST /auth/login`)
- [ ] Token storage in `flutter_secure_storage`
- [ ] Silent token refresh on 401
- [ ] Logout with token revocation

### API
- [ ] `POST /auth/register` — validated, rate-limited
- [ ] `POST /auth/login` — validated, rate-limited
- [ ] `POST /auth/logout`
- [ ] `POST /auth/password/forgot`
- [ ] `POST /auth/password/reset`
- [ ] `GET /me`
- [ ] `PUT /me`
- [ ] Email verification job wired to queue

### Tests
- [ ] Flutter: widget tests for Sign Up, Login, Forgot Password screens
- [ ] Laravel: feature tests for all auth endpoints
- [ ] Laravel: rate limiting verified (429 on 6th attempt)

---

## Module 2 — Onboarding & Assessment

### Mobile
- [ ] Welcome screen (first-run only)
- [ ] Assessment question screens (5 steps with progress indicator)
- [ ] Track recommendation screen (Beginner / Growing / Disciplined)
- [ ] Track accept / override flow
- [ ] Assessment API integration (`POST /assessments`)
- [ ] Onboarding skipped on subsequent app launches

### API
- [ ] `POST /assessments` — compute and store track recommendation
- [ ] Track recommendation algorithm (rule-based from confidence scores)

### Admin
- [ ] Assessment responses viewable per user (aggregate view only — no spiritual content)

### Tests
- [ ] Flutter: all assessment screens rendered + navigation flow
- [ ] Laravel: assessment score logic unit tested

---

## Module 3 — Daily Dashboard

### Mobile
- [ ] Dashboard home screen with bento card layout
- [ ] Today's rhythm summary card (step progress, plan title)
- [ ] Prayer list preview (top 3 items)
- [ ] Journal prompt card
- [ ] Action step card
- [ ] Grace-based re-entry message for missed days
- [ ] Offline cached dashboard (last-known state)
- [ ] Dashboard API integration (`GET /dashboard/today`)

### API
- [ ] `GET /dashboard/today` — assembles all dashboard data in single response
- [ ] Cached in Redis for 5 minutes per user

### Tests
- [ ] Flutter: renders loading skeleton → data → empty states
- [ ] Laravel: dashboard response validated for all user states (new, returning, missed day)

---

## Module 4 — Guided Rhythm Engine

### Mobile
- [ ] Rhythm session host screen (step container + progress bar)
- [ ] Listening step screen (text + optional audio play)
- [ ] Reading step screen (scripture passage in EB Garamond)
- [ ] Study step screen (guided reflection questions)
- [ ] Meditation step screen (silence timer + prompt)
- [ ] Prayer step screen (prayer guidance + pray-along)
- [ ] Action step screen (today's action with share/copy)
- [ ] Step completion animation (spring physics)
- [ ] Session complete celebration screen (confetti / glow effect)
- [ ] Resume unfinished session on app reopen
- [ ] Offline session continuation (cached content)
- [ ] Session start API (`POST /sessions/start`)
- [ ] Step advance API (`POST /sessions/{id}/step`)
- [ ] Session complete API (`POST /sessions/{id}/complete`)

### API
- [ ] `POST /sessions/start` — create or resume session
- [ ] `POST /sessions/{id}/step` — advance step and save optional reflection
- [ ] `POST /sessions/{id}/complete` — mark complete, calculate duration

### Tests
- [ ] Flutter: all 6 step screens tested individually
- [ ] Flutter: full session flow integration test (start → complete)
- [ ] Laravel: session state machine tested (in_progress → completed, re-open, abandon)

---

## Module 5 — Prayer List & Reminders

### Mobile
- [ ] Prayer list screen (grouped by category, active/answered tabs)
- [ ] Create prayer item bottom sheet
- [ ] Edit prayer item flow
- [ ] Swipe to mark answered
- [ ] Log prayer interaction (prayed, snoozed)
- [ ] Answered prayer celebration state
- [ ] Daily reminder notification (user-set time)
- [ ] Offline prayer creation queued to sync
- [ ] Prayer API integration (full CRUD + log)

### API
- [ ] `GET /prayer-items`
- [ ] `POST /prayer-items`
- [ ] `PUT /prayer-items/{id}`
- [ ] `DELETE /prayer-items/{id}`
- [ ] `POST /prayer-items/{id}/log`
- [ ] `DailyPrayerReminderJob` dispatched by scheduler at user's preferred time

### Tests
- [ ] Flutter: list, create, edit, delete flow
- [ ] Laravel: all prayer endpoints + reminder job dispatch

---

## Module 6 — Journal & Reflection

### Mobile
- [ ] Journal list screen (previews only, no body in list)
- [ ] Journal entry detail screen (full body)
- [ ] Create/edit journal entry screen
- [ ] Mood selector (emoji-based)
- [ ] Tag entry (free text)
- [ ] Private indicator badge (lock icon)
- [ ] Offline journal drafts saved to Isar
- [ ] Journal API integration

### API
- [ ] `GET /journal`
- [ ] `GET /journal/{id}`
- [ ] `POST /journal`
- [ ] `PUT /journal/{id}`
- [ ] `DELETE /journal/{id}`
- [ ] Journal body never returned in list endpoints

### Tests
- [ ] Flutter: list screen shows previews only (assert body is not rendered in list)
- [ ] Laravel: verify body not included in collection responses

---

## Module 7 — Content Admin

### Admin Panel
- [ ] Growth Tracks CRUD (table + form)
- [ ] Daily Plans CRUD with date assignment
- [ ] Daily Plan Steps editor (6 steps per plan, ordered)
- [ ] Scripture Passages import / manual entry
- [ ] Audio Resources upload (to S3, duraiton auto-detected)
- [ ] Study Prompts CRUD
- [ ] Content preview (see plan as a user would)
- [ ] Publish / draft workflow (status toggle)
- [ ] Content change does NOT require mobile app update

### Tests
- [ ] End-to-end: admin publishes plan → mobile fetches updated plan

---

## Module 8 — Donation Transparency

### Mobile
- [ ] Donation page (use-of-funds overview)
- [ ] Allocation breakdown (chart or card list)
- [ ] Missionary highlight section
- [ ] "Give" button → opens donation intent flow
- [ ] Donation config API integration (`GET /donations/config`)
- [ ] Donation intent API integration (`POST /donations/intent`)

### API
- [ ] `GET /donations/config`
- [ ] `POST /donations/intent`
- [ ] Donation webhook handler (verified with HMAC)

### Admin
- [ ] Donation records table (amount, status, date)
- [ ] Donation allocations CRUD
- [ ] Missionary profiles CRUD
- [ ] Missionary reports CRUD + publish

### Tests
- [ ] Flutter: donation page renders correctly
- [ ] Laravel: webhook signature verification tested

---

## Module 9 — Mentor Request Intake

### Mobile
- [ ] Mentor request form screen (category + urgency)
- [ ] Confirmation screen after submission
- [ ] Mentor request API integration

### API
- [ ] `POST /mentor-requests`

### Admin
- [ ] Mentor requests table (pending queue)
- [ ] Assign mentor flow
- [ ] Close / escalate request flow

### Tests
- [ ] Laravel: mentor request created + queue position correct

---

## Module 10 — Notifications

### Mobile
- [ ] Notification center screen
- [ ] Mark as read interaction
- [ ] FCM notification handler (foreground + background)
- [ ] Deep-link routing from notification payload
- [ ] `GET /notifications` integration

### API
- [ ] `GET /notifications`
- [ ] `POST /notifications/{id}/read`
- [ ] FCM/APNs delivery integration
- [ ] Notification job types: `daily_reminder`, `re_entry_prompt`, `answered_prayer_prompt`
- [ ] Scheduler: daily reminder job runs at user's preferred time (per timezone)

### Tests
- [ ] Laravel: notification dispatch + read flow

---

## Phase 1 Quality Gates

- [ ] `flutter analyze` — zero errors
- [ ] `flutter test --coverage` — coverage ≥ 70%
- [ ] `php artisan test --coverage` — coverage ≥ 70%
- [ ] `./vendor/bin/phpstan --level=6` — zero errors
- [ ] Lighthouse accessibility score ≥ 85 (admin panel)
- [ ] Manual QA on physical iOS device
- [ ] Manual QA on physical Android device
- [ ] Security review: auth flow, rate limiting, input validation, private data endpoints

---

## Phase 1 Sign-Off

- [ ] All acceptance criteria demonstrated in staging environment ✓
- [ ] QA sign-off: mobile ✓
- [ ] QA sign-off: web admin ✓
- [ ] Security review passed ✓
- [ ] Production deployment approved ✓
