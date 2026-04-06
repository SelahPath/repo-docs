# Selar Path — API Contracts

> Version 1.0 | April 2026
> Base URL: `https://api.selahpath.app/v1`
> All requests: `Content-Type: application/json`, `Accept: application/json`
> All authenticated requests: `Authorization: Bearer {token}`

---

## Authentication

### `POST /auth/register`
Create a new user account.

**Request:**
```json
{
  "name": "Miriam Osei",
  "email": "miriam@example.com",
  "password": "securepassword123",
  "password_confirmation": "securepassword123"
}
```

**Response `201`:**
```json
{
  "data": {
    "token": "1|abc123...",
    "user": {
      "id": 42,
      "email": "miriam@example.com",
      "onboardingCompleted": false
    }
  }
}
```

---

### `POST /auth/login`
Authenticate and receive a token.

**Request:**
```json
{ "email": "miriam@example.com", "password": "securepassword123" }
```

**Response `200`:**
```json
{
  "data": {
    "token": "1|abc123...",
    "user": {
      "id": 42,
      "email": "miriam@example.com",
      "onboardingCompleted": true
    }
  }
}
```

**Error `401`:**
```json
{ "message": "These credentials do not match our records.", "code": "INVALID_CREDENTIALS" }
```

---

### `POST /auth/logout`
Revoke the current token. Requires auth.

**Response `204`:** No content.

---

### `POST /auth/password/forgot`
Request a password reset email.

**Request:** `{ "email": "miriam@example.com" }`
**Response `200`:** `{ "message": "Reset link sent if account exists." }`

---

### `POST /auth/password/reset`
Reset password using token from email.

**Request:**
```json
{
  "token": "reset_token_from_email",
  "email": "miriam@example.com",
  "password": "newpassword123",
  "password_confirmation": "newpassword123"
}
```
**Response `200`:** `{ "message": "Password reset successfully." }`

---

## Profile

### `GET /me`
Fetch the authenticated user's profile and settings.

**Response `200`:**
```json
{
  "data": {
    "id": 42,
    "email": "miriam@example.com",
    "displayName": "Miriam Osei",
    "timezone": "Africa/Accra",
    "preferredSchedule": { "morning": "07:00" },
    "tradition": "evangelical",
    "preferredBibleVersion": "KJV",
    "notificationPreferences": {
      "dailyReminder": true,
      "reEntry": true,
      "answeredPrayerPrompt": true
    },
    "onboardingCompleted": true,
    "currentTrack": "growing"
  }
}
```

---

### `PUT /me`
Update profile and schedule.

**Request (all fields optional):**
```json
{
  "displayName": "Miriam",
  "timezone": "Africa/Accra",
  "preferredSchedule": { "morning": "06:30" },
  "notificationPreferences": { "dailyReminder": true }
}
```
**Response `200`:** Updated `data` object (same shape as `GET /me`).

---

## Spiritual Assessment

### `POST /assessments`
Submit the onboarding assessment. Returns track recommendation.

**Request:**
```json
{
  "availableMinutes": 15,
  "prayerConfidence": 2,
  "bibleConfidence": 3,
  "consistencyGoal": "daily",
  "answers": { "q1": "morning", "q2": "alone" }
}
```

**Response `201`:**
```json
{
  "data": {
    "recommendedTrack": "growing",
    "chosenTrack": "growing",
    "message": "We recommend the Growing track for you."
  }
}
```

---

## Dashboard

### `GET /dashboard/today`
Fetch everything needed to render the home screen.

**Response `200`:**
```json
{
  "data": {
    "greeting": "Good morning, Miriam",
    "date": "2026-04-06",
    "session": {
      "id": 101,
      "status": "in_progress",
      "currentStep": 2,
      "totalSteps": 6,
      "planTitle": "Trusting God's Promises"
    },
    "prayerItems": [
      { "id": 1, "text": "Healing for my mother", "category": "family" }
    ],
    "journalPrompt": "What is one thing you are trusting God for today?",
    "actionStep": "Reach out to one person you have been praying for.",
    "donationHighlight": null
  }
}
```

---

## Rhythm Sessions

### `POST /sessions/start`
Create or resume today's rhythm session.

**Request:** `{ "planDate": "2026-04-06" }`

**Response `201`:**
```json
{
  "data": {
    "sessionId": 101,
    "status": "in_progress",
    "currentStep": 0,
    "steps": [
      {
        "index": 0,
        "type": "listening",
        "title": "Open with Stillness",
        "content": "Take a moment to be still...",
        "audioResourceId": null,
        "durationMinutes": 2
      },
      {
        "index": 1,
        "type": "reading",
        "title": "Read: Psalm 46",
        "passage": {
          "reference": "Psalm 46:1-3",
          "text": "God is our refuge and strength, a very present help in trouble..."
        }
      }
    ]
  }
}
```

---

### `POST /sessions/{id}/step`
Advance or save progress within a step.

**Request:**
```json
{
  "stepIndex": 1,
  "action": "complete",
  "reflection": "I felt peace while reading this."
}
```

**Response `200`:** `{ "data": { "sessionId": 101, "currentStep": 2, "status": "in_progress" } }`

---

### `POST /sessions/{id}/complete`
Mark the session as completed.

**Response `200`:**
```json
{
  "data": {
    "sessionId": 101,
    "status": "completed",
    "completedAt": "2026-04-06T07:34:00Z",
    "durationSeconds": 840,
    "streakDays": 5
  }
}
```

---

## Prayer Items

### `GET /prayer-items`
List the authenticated user's prayer items.

**Query params:** `?category=family&answered=false&page=1`

**Response `200`:**
```json
{
  "data": [
    {
      "id": 1,
      "text": "Healing for my mother",
      "category": "family",
      "isAnswered": false,
      "remindAt": "07:00",
      "createdAt": "2026-03-01T10:00:00Z"
    }
  ],
  "meta": { "currentPage": 1, "total": 1 }
}
```

---

### `POST /prayer-items`
Create a new prayer item.

**Request:**
```json
{
  "text": "For wisdom in my new role",
  "category": "personal",
  "remindAt": "07:30"
}
```
**Response `201`:** Single prayer item resource.

---

### `PUT /prayer-items/{id}`
Update a prayer item.

**Request (all optional):** `{ "text": "...", "category": "...", "remindAt": "..." }`
**Response `200`:** Updated prayer item.

---

### `POST /prayer-items/{id}/log`
Log a prayer interaction.

**Request:**
```json
{
  "action": "answered",
  "note": "God answered this prayer on April 6!"
}
```
`action`: `prayed` | `answered` | `snoozed` | `skipped`

**Response `201`:** `{ "data": { "logId": 55, "action": "answered", "loggedAt": "..." } }`

---

### `DELETE /prayer-items/{id}`
Soft-delete a prayer item.

**Response `204`:** No content.

---

## Journal

### `GET /journal`
List the user's journal entries (paginated).

**Query params:** `?page=1&tag=gratitude`

**Response `200`:**
```json
{
  "data": [
    {
      "id": 10,
      "bodyPreview": "Today I felt God's presence...",
      "mood": "grateful",
      "tags": ["gratitude", "Psalm 46"],
      "createdAt": "2026-04-06T07:40:00Z"
    }
  ]
}
```

Note: `body` is NOT returned in list responses — only in detail view for privacy.

---

### `GET /journal/{id}`
Fetch a single journal entry (full body).

**Response `200`:** `{ "data": { "id": 10, "body": "Full text...", "mood": "grateful", ... } }`

---

### `POST /journal`
Create a journal entry.

**Request:**
```json
{
  "body": "Today I felt God's presence strongly during the reading...",
  "mood": "grateful",
  "tags": ["gratitude"],
  "dailyPlanId": 55
}
```
**Response `201`:** Journal entry resource (no `body` in response for privacy — return `{id, createdAt}`).

---

### `PUT /journal/{id}`
Update a journal entry.

**Response `200`:** `{ "data": { "id": 10, "updatedAt": "..." } }`

---

### `DELETE /journal/{id}`
Soft-delete a journal entry.

**Response `204`:** No content.

---

## Mentor Requests

### `POST /mentor-requests`
Submit a mentor/support request.

**Request:**
```json
{
  "category": "prayer",
  "urgency": "medium"
}
```

**Response `201`:** `{ "data": { "id": 3, "status": "pending", "createdAt": "..." } }`

---

## Donations

### `GET /donations/config`
Fetch donation settings and public allocation summary.

**Response `200`:**
```json
{
  "data": {
    "suggestedAmounts": [5, 10, 25, 50],
    "currency": "USD",
    "allocations": [
      { "label": "Server costs", "percentage": 40 },
      { "label": "Missionary support", "percentage": 35 },
      { "label": "Maintenance", "percentage": 25 }
    ],
    "missionaryHighlight": {
      "name": "Paul Mensah",
      "location": "Northern Ghana",
      "latestReport": "We distributed 200 Bibles this month..."
    }
  }
}
```

---

### `POST /donations/intent`
Create a donation payment intent with the provider.

**Request:** `{ "amountCents": 1000, "currency": "USD", "donorConsent": true }`

**Response `201`:**
```json
{
  "data": {
    "intentId": "pi_abc123",
    "clientSecret": "pi_abc123_secret_xyz",
    "provider": "stripe"
  }
}
```

---

## AI Study Helper

### `POST /ai/study-helper`
Submit a bounded AI study question.

**Request:**
```json
{
  "question": "What does Psalm 46:10 mean when it says 'be still'?",
  "passageContext": "Psalm 46:1-11",
  "sessionId": 101
}
```

**Response `200`:**
```json
{
  "data": {
    "answer": "The Hebrew word translated 'be still' (raphah) means to let go or cease striving...",
    "citations": ["Psalm 46:10", "Isaiah 30:15"],
    "disclaimer": "This is a study aid. For pastoral guidance, speak with a trusted church leader.",
    "safetyFlagged": false
  }
}
```

**Escalation response (sensitive topic detected) `200`:**
```json
{
  "data": {
    "answer": null,
    "escalated": true,
    "message": "This question may benefit from personal support. We recommend speaking with a mentor.",
    "mentorRequestSuggested": true
  }
}
```

---

## Notifications

### `GET /notifications`
Fetch in-app notifications.

**Query:** `?unread=true&page=1`

**Response `200`:**
```json
{
  "data": [
    {
      "id": 200,
      "type": "daily_reminder",
      "title": "Good morning, Miriam!",
      "body": "Your rhythm is ready for today.",
      "readAt": null,
      "createdAt": "2026-04-06T07:00:00Z"
    }
  ]
}
```

---

### `POST /notifications/{id}/read`
Mark a notification as read.

**Response `200`:** `{ "data": { "id": 200, "readAt": "2026-04-06T07:15:00Z" } }`

---

## Standard Error Responses

| Status | Code | Meaning |
|--------|------|---------|
| `400` | `BAD_REQUEST` | Malformed request |
| `401` | `UNAUTHENTICATED` | Missing or invalid token |
| `403` | `FORBIDDEN` | Authenticated but not authorised |
| `404` | `NOT_FOUND` | Resource does not exist |
| `422` | `VALIDATION_ERROR` | Input validation failed |
| `429` | `RATE_LIMITED` | Too many requests |
| `500` | `SERVER_ERROR` | Unexpected server error |

```json
{
  "message": "The given data was invalid.",
  "code": "VALIDATION_ERROR",
  "errors": {
    "email": ["The email field is required."],
    "password": ["The password must be at least 8 characters."]
  }
}
```
