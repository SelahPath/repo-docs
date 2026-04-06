# Selar Path — Data Model

> Version 1.0 | April 2026

All tables use PostgreSQL 16+. Every table has `id` (bigint PK), `created_at`, `updated_at`.
User-facing content tables additionally have `deleted_at` (soft delete).

---

## Entity Relationship Summary

```
users ──────< profiles
users ──────< spiritual_assessments
users ──────< user_daily_sessions
users ──────< prayer_items ──────< prayer_logs
users ──────< journal_entries
users ──────< notifications
users ──────< mentor_requests
users ──────< donations
users ──────< ai_interactions

growth_tracks ──────< daily_plans ──────< daily_plan_steps
daily_plans ────── users (assigned_plan)
user_daily_sessions ──── daily_plans

scripture_passages ──< study_prompts
audio_resources ──── scripture_passages

mentor_profiles ──── users
mentor_requests ──── mentor_profiles

donations ──────< donation_allocations
missionaries ──────< missionary_reports ──── donation_allocations

admin_users ──────< audit_logs
```

---

## Table Definitions

### `users`
Core identity table.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `email` | varchar(255) | Unique, indexed |
| `email_verified_at` | timestamp | Nullable |
| `password` | varchar(255) | Bcrypt hashed |
| `status` | enum | `active`, `suspended`, `pending_deletion` |
| `deletion_requested_at` | timestamp | Nullable; 30-day grace period |
| `last_active_at` | timestamp | Updated on API request |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |
| `deleted_at` | timestamp | Soft delete |

---

### `profiles`
User preferences and display info (1:1 with users).

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `user_id` | FK → users | Unique |
| `display_name` | varchar(100) | Nullable |
| `timezone` | varchar(50) | Defaults to UTC |
| `preferred_schedule` | json | `{morning: "07:00", evening: "21:00"}` |
| `tradition` | varchar(50) | Nullable (e.g., `evangelical`, `catholic`) |
| `preferred_bible_version` | varchar(20) | Default `KJV` |
| `notification_preferences` | json | `{daily_reminder: true, re_entry: true}` |
| `onboarding_completed_at` | timestamp | Nullable |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `spiritual_assessments`
Onboarding assessment answers and derived track recommendation.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `user_id` | FK → users | |
| `available_minutes` | smallint | 5, 10, 15, 20, 30 |
| `prayer_confidence` | tinyint | 1–5 scale |
| `bible_confidence` | tinyint | 1–5 scale |
| `consistency_goal` | varchar(20) | `daily`, `weekdays`, `flexible` |
| `answers` | json | Full raw answers from assessment UI |
| `recommended_track` | varchar(50) | `beginner`, `growing`, `disciplined` |
| `chosen_track` | varchar(50) | User's final choice (may differ) |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `growth_tracks`
Admin-managed track definitions.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `slug` | varchar(50) | Unique; `beginner`, `growing`, `disciplined` |
| `name` | varchar(100) | Display name |
| `description` | text | |
| `session_duration_minutes` | smallint | Target session length |
| `is_active` | boolean | Default true |
| `created_by` | FK → admin_users | |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `daily_plans`
A plan instance for a user on a specific date.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `user_id` | FK → users | |
| `growth_track_id` | FK → growth_tracks | |
| `plan_date` | date | |
| `title` | varchar(200) | Nullable override |
| `theme` | varchar(100) | Nullable |
| `status` | enum | `scheduled`, `active`, `completed`, `skipped` |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

Unique: `(user_id, plan_date)`

---

### `daily_plan_steps`
Individual steps within a daily plan (Listening, Reading, Study, Meditate, Pray, Act).

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `daily_plan_id` | FK → daily_plans | |
| `step_type` | enum | `listening`, `reading`, `study`, `meditation`, `prayer`, `action` |
| `order` | tinyint | Display order |
| `title` | varchar(200) | |
| `content` | text | Nullable — main text/instructions |
| `scripture_passage_id` | FK → scripture_passages | Nullable |
| `audio_resource_id` | FK → audio_resources | Nullable |
| `duration_minutes` | tinyint | Nullable |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `user_daily_sessions`
Tracks a user's progress through a daily plan.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `user_id` | FK → users | |
| `daily_plan_id` | FK → daily_plans | |
| `status` | enum | `in_progress`, `completed`, `abandoned` |
| `current_step` | tinyint | Index of active step |
| `steps_completed` | json | `[0, 1, 2]` — array of completed step indices |
| `started_at` | timestamp | |
| `completed_at` | timestamp | Nullable |
| `duration_seconds` | int | Calculated on completion |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `prayer_items`
Individual prayer requests or points.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `user_id` | FK → users | |
| `text` | varchar(500) | The prayer text |
| `category` | varchar(50) | `personal`, `family`, `church`, `nation`, `other` |
| `privacy` | enum | `private`, `shared` (for future mentor sharing) |
| `remind_at` | time | Nullable daily reminder time |
| `answered_at` | timestamp | Nullable |
| `snoozed_until` | timestamp | Nullable |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |
| `deleted_at` | timestamp | Soft delete |

---

### `prayer_logs`
Log of each prayer interaction (prayed, answered, snoozed).

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `prayer_item_id` | FK → prayer_items | |
| `user_id` | FK → users | |
| `action` | enum | `prayed`, `answered`, `snoozed`, `skipped` |
| `note` | text | Nullable short note |
| `logged_at` | timestamp | Defaults to now |
| `created_at` | timestamp | |

---

### `journal_entries`
Private user reflections. Content is highly sensitive.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `user_id` | FK → users | |
| `daily_plan_id` | FK → daily_plans | Nullable (linked to session) |
| `body` | text | **Never expose in admin** |
| `mood` | varchar(20) | Nullable; `grateful`, `struggling`, `hopeful`, etc. |
| `tags` | json | Array of strings |
| `is_encrypted` | boolean | Flag for Phase 2 field-level encryption |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |
| `deleted_at` | timestamp | Soft delete |

---

### `scripture_passages`
Canonical Bible references with rendered text metadata.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `version` | varchar(20) | `KJV`, `WEB`, `ASV` etc. |
| `book` | varchar(50) | e.g., `John` |
| `chapter` | smallint | |
| `verse_start` | smallint | |
| `verse_end` | smallint | Nullable |
| `reference` | varchar(100) | e.g., `John 3:16` |
| `text` | text | Rendered passage text |
| `license_id` | FK → content_licenses | Nullable |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `audio_resources`
Audio asset metadata for listening steps.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `title` | varchar(200) | |
| `type` | varchar(50) | `reading`, `teaching`, `ambient` |
| `storage_path` | varchar(500) | S3 object key |
| `duration_seconds` | int | |
| `scripture_passage_id` | FK → scripture_passages | Nullable |
| `license_id` | FK → content_licenses | Nullable |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `study_prompts`
Guided questions linked to passages or plan steps.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `scripture_passage_id` | FK → scripture_passages | Nullable |
| `type` | enum | `study`, `meditation`, `action` |
| `text` | text | The prompt question |
| `created_by` | FK → admin_users | |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `mentor_profiles`
Approved mentors linked to user accounts.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `user_id` | FK → users | Unique |
| `bio` | text | |
| `tradition` | varchar(50) | Nullable |
| `verification_status` | enum | `pending`, `approved`, `suspended` |
| `verified_by` | FK → admin_users | Nullable |
| `verified_at` | timestamp | Nullable |
| `capacity` | tinyint | Max concurrent mentees (default 5) |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `mentor_requests`
User requests for discipleship support.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `user_id` | FK → users | |
| `mentor_profile_id` | FK → mentor_profiles | Nullable (assigned after review) |
| `category` | varchar(50) | `general`, `prayer`, `study`, `crisis` |
| `urgency` | enum | `low`, `medium`, `high` |
| `status` | enum | `pending`, `assigned`, `closed`, `escalated` |
| `admin_notes` | text | Nullable — internal notes only |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |
| `deleted_at` | timestamp | |

---

### `ai_interactions`
Log of AI study helper interactions.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `user_id` | FK → users | |
| `session_id` | FK → user_daily_sessions | Nullable |
| `prompt_hash` | varchar(64) | SHA-256 of prompt (not stored plain) |
| `response_summary` | text | Safe summary for quality review |
| `citations` | json | Scripture refs cited in response |
| `safety_flagged` | boolean | Default false |
| `flag_reason` | varchar(200) | Nullable |
| `escalated` | boolean | Default false |
| `created_at` | timestamp | |

---

### `donations`
Donation gift records.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `user_id` | FK → users | Nullable (anonymous donors) |
| `amount_cents` | int | In smallest currency unit |
| `currency` | varchar(3) | ISO 4217 |
| `method` | varchar(50) | `card`, `paypal`, `transfer` |
| `provider_reference` | varchar(255) | Payment provider's transaction ID |
| `receipt_email` | varchar(255) | Nullable |
| `donor_consent` | boolean | Explicit consent to store |
| `status` | enum | `pending`, `completed`, `refunded` |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `donation_allocations`
How donation funds are categorised for transparency.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `label` | varchar(100) | e.g., `Server costs`, `Missionary support` |
| `description` | text | |
| `amount_cents` | int | Allocated amount |
| `period_start` | date | |
| `period_end` | date | |
| `is_public` | boolean | Show on transparency page |
| `created_by` | FK → admin_users | |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `missionaries`
Supported mission entities linked to donation transparency.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `name` | varchar(200) | |
| `location` | varchar(100) | Nullable |
| `bio` | text | |
| `is_active` | boolean | |
| `created_by` | FK → admin_users | |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `missionary_reports`
Approved updates from missionaries for donor transparency.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `missionary_id` | FK → missionaries | |
| `title` | varchar(200) | |
| `body` | text | |
| `published_at` | timestamp | Nullable |
| `approved_by` | FK → admin_users | Nullable |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `notifications`
Queued and delivered notification records.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `user_id` | FK → users | |
| `type` | varchar(100) | e.g., `daily_reminder`, `mentor_reply` |
| `title` | varchar(200) | |
| `body` | varchar(500) | |
| `data` | json | Nullable deep-link or action data |
| `read_at` | timestamp | Nullable |
| `sent_at` | timestamp | Nullable |
| `channel` | enum | `push`, `email`, `in_app` |
| `created_at` | timestamp | |

---

### `admin_users`
Back-office accounts separate from regular users.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `name` | varchar(100) | |
| `email` | varchar(255) | Unique |
| `password` | varchar(255) | Bcrypt |
| `role` | enum | `admin`, `super_admin` |
| `is_active` | boolean | Default true |
| `last_login_at` | timestamp | Nullable |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |
| `deleted_at` | timestamp | |

---

### `audit_logs`
Immutable event trail for all admin actions.

| Column | Type | Notes |
|--------|------|-------|
| `id` | bigint PK | |
| `admin_user_id` | FK → admin_users | Nullable (system actions) |
| `action` | varchar(100) | e.g., `user.suspended`, `plan.published` |
| `subject_type` | varchar(100) | Model class |
| `subject_id` | bigint | Nullable |
| `changes` | json | Before/after snapshot for updates |
| `ip_address` | varchar(45) | |
| `user_agent` | varchar(500) | Nullable |
| `created_at` | timestamp | |

No `updated_at` or `deleted_at` — audit logs are **immutable**.
