# Selar Path — System Architecture

> Version 1.0 | April 2026

---

## 1. Overview

Selar Path is a distributed system with four distinct layers: mobile client, API backend, worker
layer, and a web-based admin panel. Each layer is independently deployable and communicates
over well-defined contracts.

```
┌──────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                             │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Flutter App (iOS + Android)                             │    │
│  │  • GoRouter navigation     • Riverpod state             │    │
│  │  • Isar local storage      • Offline-first sync         │    │
│  │  • FCM/APNs notifications  • Liquid Glass UI            │    │
│  └───────────────────┬─────────────────────────────────────┘    │
└──────────────────────┼───────────────────────────────────────────┘
                       │ HTTPS / REST JSON
┌──────────────────────▼───────────────────────────────────────────┐
│                         API LAYER                                │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Laravel 11 REST API                                     │    │
│  │  • Sanctum token auth      • FormRequest validation     │    │
│  │  • Action classes          • Resource transformers      │    │
│  │  • Policy-based authz      • Rate limiting              │    │
│  └───────────────────┬─────────────────────────────────────┘    │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  Laravel Admin (Livewire + TailwindCSS)                │     │
│  │  • Bento-grid dashboard    • Glass UI panels           │     │
│  │  • User/content/mentor management                      │     │
│  │  • Donation + audit tools                              │     │
│  └──────────────────────────────────────────────────────--┘     │
└──────────────────────┬───────────────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────────────┐
│                        WORKER LAYER                              │
│  Laravel Queue Workers (Redis queues)                            │
│  • Push notifications (FCM/APNs)    • Email jobs                │
│  • AI study helper calls            • Report generation         │
│  • Mentor ticket escalation         • Daily scheduler           │
│  • Sync flush jobs                  • Cleanup / deletion jobs   │
└──────────────────────┬───────────────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────────────┐
│                        DATA LAYER                                │
│  ┌─────────────────┐  ┌──────────────┐  ┌────────────────────┐  │
│  │  PostgreSQL 16  │  │   Redis 7    │  │  S3 Object Storage │  │
│  │  Primary data   │  │  Cache/Queue │  │  Audio, media,     │  │
│  │  Soft deletes   │  │  Rate limits │  │  attachments       │  │
│  │  Full history   │  │  Sessions    │  │  (MinIO dev/R2     │  │
│  └─────────────────┘  └──────────────┘  │   prod)            │  │
│                                          └────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 2. Repository Structure

### `repo-mobile-flutter/`
Flutter iOS/Android app. Feature-based module architecture.

```
lib/
├── app/                # Router, theme, root widget
├── core/               # Shared utilities, network, storage, widgets
└── features/
    ├── auth/           # Sign up, login, password reset
    ├── onboarding/     # Assessment flow, track selection
    ├── dashboard/      # Daily home screen
    ├── rhythm_session/ # Guided 6-step session flow
    ├── prayer/         # Prayer list, reminders, logs
    ├── journal/        # Private reflections
    ├── plans/          # Growth tracks, plan view
    ├── mentor/         # Mentor request workflow
    ├── donations/      # Donation and transparency view
    ├── notifications/  # In-app notification center
    └── settings/       # Profile, preferences, account
```

### `repo-platform-api/`
Laravel monolith hosting both the API and web admin.

```
app/
├── Actions/            # Business logic — one class per operation
├── Events/             # Domain events
├── Http/
│   ├── Controllers/Api/V1/   # Thin HTTP adapters
│   ├── Livewire/             # Admin Livewire components
│   ├── Requests/             # FormRequest validators
│   └── Resources/            # JSON resource transformers
├── Jobs/               # Queued background jobs
├── Listeners/          # Event subscribers
├── Models/             # Eloquent models
├── Notifications/      # Laravel notification classes
├── Observers/          # AuditLogObserver + model hooks
├── Policies/           # Authorization policies
└── Services/           # Stateless helper services (AI, encryption, etc.)
```

### `repo-content-tools/`
Standalone scripts for importing and managing content.

```
scripts/
├── import-bible/       # Scripture translation importers
├── seed-plans/         # Growth track and plan seeders
└── migrate-content/    # Content format migration tools
```

### `repo-docs/`
Canonical location for all documentation (this folder is within the primary monorepo at MVP).

---

## 3. Domain Decomposition

| Domain | Responsibility |
|--------|---------------|
| **Identity** | User registration, authentication, sessions, account deletion |
| **Rhythm Engine** | Daily plans, sessions, step progression, completion tracking |
| **Prayer** | Prayer items, logs, reminders, answered prayer |
| **Journaling** | Private reflections, tags, attachment metadata |
| **Content** | Growth tracks, study prompts, scripture passages, audio |
| **Mentorship** | Mentor profiles, requests, assignment, escalation |
| **AI Assistant** | Study helper, safety filtering, citation grounding |
| **Donations** | Gift records, allocation categories, transparency views |
| **Notifications** | Push, email, in-app delivery and scheduling |
| **Administration** | User management, audit logs, role management, analytics |

---

## 4. Authentication Architecture

```
Mobile App
│
├── POST /auth/login → { token: "sanctum_token" }
│
├── Store token → flutter_secure_storage
│
├── All subsequent requests:
│   Authorization: Bearer {token}
│
└── Token expiry:
    ├── 401 response → attempt silent refresh
    └── Refresh fails → sign out + redirect to login
```

- Tokens are Laravel Sanctum personal access tokens (hashed in DB)
- Admin panel uses cookie-based session auth (Sanctum SPA mode)
- Admin accounts require role: `admin` or `super_admin`
- Password reset uses time-limited signed URLs (60-minute window)

---

## 5. Offline-First Strategy (Mobile)

```
Network Available          Network Unavailable
─────────────────          ───────────────────
Fetch from API             Read from Isar cache
Sync to Isar cache         Write to PendingSync queue
                           ↓
                           On reconnect:
                           Flush PendingSync to API
                           Refresh Isar cache
```

**What works offline:**
- Reading cached daily plan content
- Starting/progressing through a rhythm session
- Creating prayer items (queued)
- Writing journal drafts (queued)
- Reading cached prayer list

**Requires network:**
- Authentication
- Loading new plan content not yet cached
- Donation operations
- Mentor request submission

---

## 6. Notification Architecture

```
Scheduled Events (Laravel Scheduler)
    ↓
Dispatch Queued Job (Redis)
    ↓
Job: SendPushNotificationJob
    ├── FCM (Android + background iOS)
    └── APNs (foreground iOS via provider)
    
Notification stored in `notifications` table
Mobile app fetches via GET /notifications
```

**Notification types:**
| Type | Trigger | Channel |
|------|---------|---------|
| Daily reminder | Scheduled job, user time preference | Push + In-app |
| Re-entry prompt | No session for 2+ days | Push |
| Answered prayer prompt | Weekly for unanswered prayers | Push + In-app |
| Mentor reply | Mentor responds to request | Push + In-app |
| Plan update | Admin publishes new plan | In-app |

---

## 7. Queue Architecture

All queues use Redis. Three named queues with priority:

| Queue | Jobs | Priority |
|-------|------|----------|
| `critical` | Auth emails, payment confirmations | Highest |
| `default` | Push notifications, AI calls, mentor notifications | Normal |
| `low` | Analytics aggregation, cleanup, export generation | Low |

Workers: minimum 2 workers on `critical`, 4 on `default`, 1 on `low`

```bash
php artisan queue:work redis --queue=critical,default,low --tries=3
```

---

## 8. Object Storage Layout

```
bucket/
├── audio/                  # Scripture audio files
│   └── {translation}/{book}/{chapter}.mp3
├── attachments/            # User journal attachments (Phase 2)
│   └── {user_id}/{year}/{filename}
├── exports/                # Generated donation reports / user exports
│   └── {type}/{date}/{filename}
└── content/                # Admin-uploaded images and media
    └── {type}/{filename}
```

Presigned URLs are used for all client-facing access. Raw bucket is never public.

---

## 9. Staging and Production Environments

| Environment | URL | Purpose |
|-------------|-----|---------|
| Local | `localhost` / `10.0.2.2` | Developer machines |
| Staging | `staging.selahpath.app` | QA and team review |
| Production | `api.selahpath.app` | Live traffic |
| Admin (prod) | `admin.selahpath.app` | Admin panel |

CI/CD: GitHub Actions → run tests → deploy to staging on merge to `develop` → deploy to production on merge to `main` (manual approval).
