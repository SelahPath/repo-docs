# Phase 0 — Foundation

> Status: � In Progress | Target completion: April 2026 | Last updated: April 6, 2026

Phase 0 establishes the complete engineering, design, and operational foundation before any feature
code is written. Nothing proceeds to Phase 1 until every item in this checklist is done.

---

## 1. Product & Architecture

- [x] Product scope document reviewed and signed off by all leads
- [x] Architecture diagrams created and reviewed (see `docs/architecture.md`)
- [x] Domain model finalised (`docs/data-model.md`)
- [x] API contracts drafted and reviewed (`docs/api-contracts.md`)
- [x] Admin console module list confirmed (`docs/admin-console-specs.md`)
- [x] Mobile screen inventory finalised (`docs/mobile-screens.md`)
- [x] Phase 1 MVP acceptance criteria confirmed by product lead
- [x] Open-source licensing decision: MIT chosen and documented

---

## 2. Repository Setup

- [x] GitHub organisation created: `selahpath`
- [x] Repositories created:
  - [x] `selahpath/repo-mobile-flutter`
  - [x] `selahpath/repo-platform-api`
  - [x] `selahpath/repo-content-tools`
  - [x] `selahpath/repo-docs`
- [ ] Branch protection enabled on `main` (require PR, require CI pass)
- [x] `develop` branch created as integration branch
- [x] `.gitignore` configured for each repo
- [x] `CONTRIBUTING.md` authored
- [x] `CODE_OF_CONDUCT.md` added
- [x] `SECURITY.md` (security disclosure process) added
- [x] `LICENSE` file added
- [x] Copilot instructions and instruction files committed (`.github/`)

---

## 3. Flutter Project Setup

- [x] Flutter project initialised: `flutter create --org app.selahpath repo-mobile-flutter`
- [x] Feature-based folder structure scaffolded (`lib/features/`, `lib/core/`)
- [x] `pubspec.yaml` dependencies added:
  - [x] `flutter_riverpod` + `riverpod_annotation`
  - [x] `go_router`
  - [x] `isar` + `isar_flutter_libs` + `isar_generator`
  - [x] `flutter_secure_storage`
  - [x] `dio`
  - [x] `connectivity_plus`
  - [x] `firebase_messaging`
  - [x] `phosphor_flutter`
  - [x] `shimmer`
  - [x] `build_runner`
- [x] Design system constants created:
  - [x] `lib/core/constants/colors.dart`
  - [x] `lib/core/constants/typography.dart`
  - [x] `lib/core/constants/spacing.dart`
- [ ] Fonts added to assets: Satoshi Variable, Inter Variable, EB Garamond
- [x] `ThemeData` configured from design tokens
- [x] `AuroraBackground` widget built
- [x] `GlassCard` widget built
- [x] GoRouter configured with all named routes (stubs)
- [ ] `flutter analyze` runs with zero errors (run after `flutter pub get`)
- [ ] `flutter test` runs with zero failures

---

## 4. Laravel Project Setup

- [x] Laravel project initialised: `laravel new repo-platform-api`
- [ ] PostgreSQL connection configured in `.env` (Docker service ready; needs running DB)
- [ ] Redis connection configured for queue and cache (Docker service ready; needs running Redis)
- [x] Laravel Sanctum installed and configured
- [x] Queue driver set to `redis`
- [ ] Scheduler configured in `routes/console.php`
- [x] `composer.json` dependencies added:
  - [x] `laravel/sanctum`
  - [x] `spatie/laravel-permission`
  - [ ] `laravel/horizon` (Linux/staging only — skip on Windows dev)
- [x] Folder structure scaffolded:
  - [x] `app/Actions/`
  - [x] `app/Data/`
  - [x] `app/Services/`
- [x] API route prefix `v1` configured
- [x] Auth `throttle` middleware applied to all auth routes
- [x] `SecurityHeaders` middleware created and registered
- [ ] `./vendor/bin/phpstan --level=6` runs with zero errors
- [ ] `php artisan test` runs with zero failures

---

## 5. Admin Panel Setup

- [ ] Laravel Livewire 3 installed and configured
- [ ] TailwindCSS v4 installed (`npm install`, `vite.config.js` configured)
- [ ] `resources/css/app.css` with glass, aurora, and table utilities
- [ ] Master admin layout (`layouts/admin.blade.php`) built
- [ ] Guest layout (login page) built
- [ ] Admin login screen built with glass design
- [ ] Admin user seeder: first `super_admin` account
- [ ] Role middleware registered: `admin`, `super_admin`
- [ ] `npm run build` succeeds without errors

---

## 6. Database Foundation

- [x] All Phase 1 migrations created (see `docs/data-model.md`):
  - [x] `users`
  - [x] `profiles`
  - [x] `spiritual_assessments`
  - [x] `growth_tracks`
  - [x] `daily_plans`
  - [x] `daily_plan_steps`
  - [x] `user_daily_sessions`
  - [x] `prayer_items`
  - [x] `prayer_logs`
  - [x] `journal_entries`
  - [x] `scripture_passages`
  - [x] `audio_resources`
  - [x] `study_prompts`
  - [x] `mentor_profiles`
  - [x] `mentor_requests`
  - [x] `ai_interactions`
  - [x] `donations`
  - [x] `donation_allocations`
  - [x] `missionaries`
  - [x] `missionary_reports`
  - [x] `notifications`
  - [x] `admin_users`
  - [x] `audit_logs`
- [ ] `php artisan migrate:fresh` runs without errors (needs running PostgreSQL)
- [x] Database seeders:
  - [x] `GrowthTrackSeeder` (3 tracks: Beginner, Growing, Disciplined)
  - [x] `AdminUserSeeder` (initial super_admin)
  - [ ] `SampleContentSeeder` (sample plan + steps for dev testing)

---

## 7. Infrastructure

- [ ] Staging server provisioned (VPS or cloud VM)
- [x] Docker/docker-compose setup for local dev:
  - [x] `postgres` service
  - [x] `redis` service
  - [x] `minio` service (local S3)
- [ ] Nginx configured for API + admin on staging
- [ ] SSL certificates configured (Let's Encrypt)
- [ ] Laravel Horizon installed for queue monitoring
- [ ] Object storage bucket created with folder structure (see `docs/architecture.md`)
- [x] Environment `.env.example` template committed (no secrets)
- [ ] GitHub Secrets configured for CI/CD

---

## 8. CI/CD

- [x] GitHub Actions workflow: `.github/workflows/flutter.yml`
  - [x] `flutter analyze`
  - [x] `flutter test --coverage`
  - [x] Fail if coverage < 60%
- [x] GitHub Actions workflow: `.github/workflows/laravel.yml`
  - [x] `composer install`
  - [x] `php artisan test --coverage`
  - [x] `./vendor/bin/pint --test` (code style)
  - [x] `composer audit` (dependency audit)
  - [x] Fail if coverage < 60%
- [x] Deploy-to-staging workflow on merge to `develop`
- [x] Deploy-to-production workflow on merge to `main` (requires manual approval)

---

## 9. Content Foundation

- [ ] Bible translation decision: at least one public-domain version selected
  - [x] Recommended: World English Bible (WEB) — no restrictions ✓
- [x] Scripture importer script created in `repo-content-tools/`
- [ ] First 5 Psalms imported and verified in staging DB
- [ ] `content_licenses` table or record created for each translation
- [ ] Sample growth track plans seeded (at least 3 days per track)

---

## 10. Design Foundation

- [ ] Wireframes for all Phase 1 screens created
- [ ] Design system tokens exported and verified against code constants
- [ ] Glass card, aurora, shimmer, and button components reviewed by designer
- [ ] All fonts licensed/verified for use in production app
- [ ] App icon created (all required resolutions for iOS + Android)
- [ ] Splash screen designed and implemented

---

## Phase 0 Sign-Off

- [ ] Backend lead: database migrations + API skeleton reviewed ✓
- [ ] Mobile lead: Flutter structure + design system reviewed ✓
- [ ] DevOps lead: staging environment reachable + CI passing ✓
- [ ] Product lead: scope approved, wireframes signed off ✓

**Phase 0 is complete when ALL items above are checked and sign-off is recorded.**
