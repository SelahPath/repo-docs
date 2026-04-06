# Selar Path — Security Specification

> Version 1.0 | April 2026
> Review required before any changes to authentication, privacy, or data handling.

---

## 1. Threat Model

### High-Value Targets
- User spiritual content: journal entries, prayer text, assessment answers
- Auth tokens: mobile + admin session tokens
- Admin accounts: route to content manipulation and user data
- Donation data: payment references, donor consent records

### Assumed Adversaries
- Unauthenticated external attacker (internet-facing API)
- Low-privilege authenticated attacker (regular user attempting privilege escalation)
- Insider threat (admin panel): malicious or compromised admin account
- Automated scraping / credential stuffing bots

---

## 2. Authentication

### Mobile API (Sanctum Tokens)
- Tokens hashed before storage — raw token never stored
- Token issued on login; revoked on logout
- Sliding expiry: token invalidated after 90 days of inactivity
- One active token per device at MVP (configurable)
- 401 response → single silent refresh attempt → sign out on failure

### Admin Panel (Sanctum SPA)
- Cookie-based session auth
- CSRF protection via Sanctum middleware
- `SANCTUM_STATEFUL_DOMAINS` restricted to `admin.selahpath.app`
- Sessions expire after 8 hours of inactivity

### Password Policy
- Minimum 8 characters
- Laravel `Password::defaults()` applied
- Admin accounts: minimum 12 characters + `mixedCase()->numbers()`
- Pwned password check via `HaveIBeenPwned` service (optional Phase 2)

### Rate Limiting
| Endpoint | Limit |
|----------|-------|
| `POST /auth/login` | 5 / minute / IP |
| `POST /auth/register` | 10 / minute / IP |
| `POST /auth/password/forgot` | 3 / minute / IP |
| `POST /ai/study-helper` | 10 / day / user |
| All other API endpoints | 60 / minute / user |

---

## 3. Authorisation

### API
- Every route: `auth:sanctum` middleware
- Every resource: ownership check in Action class (not just route middleware)
- Never trust user-supplied IDs to access other users' data
- Policy classes for complex permissions: `PrayerItemPolicy`, `JournalEntryPolicy`, etc.

### Admin
- Role middleware: `role:admin,super_admin` on all admin routes
- Granular `Permission` model for sensitive ops (delete, export)
- Never expose spiritual content in admin views
- Admin viewing a user record logs to `audit_logs`

---

## 4. Data Privacy

### Sensitive Data Classification

| Data | Classification | Admin Visible? | Encrypted at Rest |
|------|---------------|---------------|-------------------|
| Journal entries | Private | No | Phase 2 |
| Prayer item text | Private | No | — |
| Assessment answers | Private | No | — |
| AI interaction prompts | Private | No (hash only) | — |
| Mentor request raw notes | Restricted | Admin-notes field only | — |
| Email address | PII | Yes (need for ops) | — |
| Display name | PII | Yes | — |
| Auth tokens | Secret | No | Hashed |
| Payment tokens | Secret | No | Via provider |

### Rules
- Admin list views must never contain journal body, prayer text, or assessment answers
- Journal body: only returned in `GET /journal/{id}` for authenticated owner
- AI prompt text: stored as SHA-256 hash only; response stored as summary
- Prayer text: never returned in any admin endpoint

### Data Retention
| Data | Retention | Delete Trigger |
|------|-----------|---------------|
| User data | Indefinite while active | Account deletion request → 30-day hold → anonymise |
| Audit logs | 7 years | Never deleted (compliance) |
| Donation records | 7 years | Per legal requirement |
| Notification logs | 90 days | Automatic purge |
| AI interaction records | 90 days | Automatic purge |

---

## 5. Input Validation

- Every API endpoint with user input uses `FormRequest`
- No raw `$request->input()` in Action or Controller
- Admin rich text fields sanitised with `HTMLPurifier` before storage
- File uploads: MIME type validated server-side (not just extension); virus scan Phase 2
- Scripture import: validate UTF-8 encoding; reject oversized inputs

---

## 6. Injection Prevention

- SQL: Eloquent ORM or parameterised bindings only; no string concatenation
- XSS: Blade auto-escaping (`{{ }}`) everywhere; `{!! !!}` forbidden for user input
- CSRF: Laravel CSRF middleware on all web routes; Sanctum for API
- Command injection: no `shell_exec()`, `exec()`, or similar with user input

---

## 7. Transport Security

- HTTPS enforced: nginx `return 301 https://$host$request_uri;` redirect
- TLS 1.2+ only; TLS 1.0 and 1.1 disabled
- HSTS header: `Strict-Transport-Security: max-age=63072000; includeSubDomains`
- Certificate: Let's Encrypt with auto-renewal
- Mobile: `dio` client certificate pinning (Phase 2 hardening)

---

## 8. Security Headers

All HTTP responses from the admin panel and API include:

```
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
Content-Security-Policy: default-src 'self'; ...
Strict-Transport-Security: max-age=63072000; includeSubDomains
```

---

## 9. Audit Logging

All admin write actions must be logged to `audit_logs`. No exceptions.

Logged fields: `admin_user_id`, `action`, `subject_type`, `subject_id`, `changes` (before/after), `ip_address`, `user_agent`, `created_at`.

Audit logs are **immutable** — no `updated_at`, no soft delete, no admin delete action.

---

## 10. Account Deletion

When a user requests deletion:

1. `deletion_requested_at` set on `users` record
2. `ScheduleUserDeletionJob` dispatched with 30-day delay
3. User emailed confirmation with 30-day notice
4. At 30 days: `FinaliseUserDeletionJob`
   - Email field → `deleted_{id}@selahpath.invalid`
   - Name → `[deleted]`
   - `prayer_items` and `journal_entries` → soft-delete
   - `notifications` → hard-delete
   - `auth_tokens` → hard-delete
   - `notification_device_tokens` → hard-delete
5. Account export available for 30 days before deletion (`GET /me/export`)

`super_admin` can trigger immediate deletion (bypasses 30-day hold); action logged with reason required.

---

## 11. Donation Security

- Never log, store, or transmit raw card numbers
- Donation data flows: mobile → payment provider (Stripe/PayPal) → webhook to API
- Webhook: HMAC-SHA256 signature verified before processing
- `provider_reference` stored (provider's transaction ID) — not card data
- `receipt_email` only stored if `donor_consent = true`
- Donation records: retained 7 years for legal compliance; anonymised on user deletion request if legally permissible

---

## 12. AI Safety

- User prompt is NOT stored in plain text; SHA-256 hash only
- All prompts pass through `SafetyFilterService` before LLM call
- Safety rejection categories: self-harm, abuse, exploitation, spiritual manipulation, legal advice
- On flag: escalation response returned; `ai_interactions.safety_flagged = true`
- Admin can view `response_summary` (never raw prompt)
- AI feature can be globally disabled by admin via `config('features.ai_enabled')`

---

## 13. Mobile Security

### Token Storage
```dart
const storage = FlutterSecureStorage(
  aOptions: AndroidOptions(encryptedSharedPreferences: true),
  iOptions: IOSOptions(accessibility: KeychainAccessibility.first_unlock_this_device),
);
```

### Local Database Encryption
```dart
// Isar encryption key stored in Keychain/Keystore
final key = await secureStorage.read(key: 'isar_key')
    ?? await _generateAndStoreKey();
await Isar.open(schemas, encryptionKey: key);
```

### Certificate Pinning (Phase 2)
- Pin `api.selahpath.app` certificate hash in Dio's `BadCertificateCallback`
- Rotate pins with app update playbook documented in `repo-docs/runbook.md`

---

## 14. Dependency Security

| Tool | Command | Frequency |
|------|---------|-----------|
| PHP (Composer) | `composer audit` | Every PR (CI) |
| JS (npm) | `npm audit` | Every PR (CI) |
| Dart (pub) | `dart pub audit` | Every PR (CI) |
| Full review | Manual dependency review | Monthly |

Critical CVE threshold: any HIGH or CRITICAL vulnerability blocks merge until patched.

---

## 15. Incident Response

**Contact:** `security@selahpath.app`

**Triage severity:**
- P0 (Critical): auth bypass, mass data exposure, active exploitation
- P1 (High): privilege escalation, single-user data exposure, injection vulnerability
- P2 (Medium): information disclosure, rate limit bypass
- P3 (Low): hardening improvements, informational findings

**P0/P1 response:**
1. Detect / report → acknowledge within 2 hours
2. Isolate affected service if possible
3. Patch or mitigate within 24 hours
4. Post-incident review within 7 days
5. Notify affected users if personal data exposed (per GDPR 72-hour requirement)
