# Selar Path — Mobile Screen Inventory

> Version 1.0 | April 2026

Complete inventory of all mobile screens, their routes, states, and design notes.
Use this as the source of truth for Sprint planning and QA test coverage.

---

## Navigation Structure

```
App
├── Auth Stack (unauthenticated)
│   ├── /welcome              WelcomeScreen
│   ├── /sign-up              SignUpScreen
│   ├── /login                LoginScreen
│   └── /forgot-password      ForgotPasswordScreen
│       └── /reset-password   ResetPasswordScreen
│
├── Onboarding Stack (post-auth, pre-onboarding-complete)
│   ├── /onboarding/start     OnboardingStartScreen
│   ├── /onboarding/step/:n   AssessmentStepScreen (steps 1–5)
│   └── /onboarding/result    TrackResultScreen
│
└── Main App (bottom navigation)
    ├── Home Tab
    │   ├── /dashboard                  DashboardScreen
    │   └── /rhythm/:sessionId          RhythmSessionScreen
    │       └── /rhythm/:sessionId/step/:n  RhythmStepScreen
    │           └── /rhythm/:sessionId/complete   SessionCompleteScreen
    │
    ├── Prayer Tab
    │   ├── /prayer                     PrayerListScreen
    │   ├── /prayer/new                 CreatePrayerScreen (bottom sheet)
    │   └── /prayer/:id                 PrayerDetailScreen
    │
    ├── Journal Tab
    │   ├── /journal                    JournalListScreen
    │   ├── /journal/new                CreateJournalScreen
    │   └── /journal/:id                JournalDetailScreen
    │
    └── Settings Tab
        ├── /settings                   SettingsScreen
        ├── /settings/profile           ProfileScreen
        ├── /settings/notifications     NotificationPrefsScreen
        ├── /settings/biblies           BibleVersionScreen
        ├── /settings/donate            DonationScreen
        │   └── /settings/donate/give   DonationGiveScreen
        ├── /settings/mentor            MentorRequestScreen
        └── /settings/account          AccountScreen
            └── /settings/account/delete  DeleteAccountScreen

    Overlay / Modals (no route — shown via bottom sheet or dialog)
        ├── NotificationCenter          (slide-in from top or bottom sheet)
        ├── PrayerItemForm              (bottom sheet)
        └── JournalEntryForm            (bottom sheet)
```

---

## Screen Definitions

---

### `WelcomeScreen`
**Route:** `/welcome`
**Purpose:** App intro for first-time users.

**States:**
- Default: aurora background, app logo, tagline, Sign Up CTA, Login link

**Design notes:**
- Full-screen aurora animation
- App name in `kTextDisplayLarge` (Satoshi)
- Tagline in `kTextBodyLarge` (Inter), `kColorTextSecond`
- Sign Up button: Indigo gradient CTA (full-width)
- Login: text link, `kColorPrimaryLight`

---

### `SignUpScreen`
**Route:** `/sign-up`
**Purpose:** Create a new account.

**States:**
- Default: form (name, email, password, confirm)
- Loading: button shows spinner
- Error: field-level error messages below inputs
- Success: navigate to onboarding

**Design notes:**
- Glass card containing form
- Password strength indicator (progress bar, colour-coded)
- `kTextBodySmall` error messages in `kColorError`

---

### `LoginScreen`
**Route:** `/login`
**Purpose:** Authenticate returning user.

**States:**
- Default: email + password form
- Loading
- Error: "Invalid credentials" below form
- Locked out: "Too many attempts. Wait 60 seconds."

---

### `ForgotPasswordScreen`
**Route:** `/forgot-password`
**Purpose:** Request password reset email.

**States:**
- Default: email input
- Sent: confirmation message (always -- no email enumeration)

---

### `OnboardingStartScreen`
**Route:** `/onboarding/start`
**Purpose:** Welcome to onboarding; explain the assessment.

**States:**
- Default: greeting, description of 5-question assessment, "Let's Begin" CTA

---

### `AssessmentStepScreen`
**Route:** `/onboarding/step/:n` (n = 1–5)
**Purpose:** One question per screen in spiritual rhythm assessment.

**States:**
- Default: question text, answer options (selectable cards), Next CTA
- Selected: option card highlights with indigo border

**Questions:**
1. How much time do you have daily? (5 / 10 / 15 / 20 / 30 min)
2. How confident are you in prayer? (scale 1–5)
3. How confident are you in Bible reading? (scale 1–5)
4. What is your consistency goal? (Daily / Weekdays / Flexible)
5. Do you have a tradition preference? (optional)

**Design notes:**
- Step progress bar at top (e.g., "2 of 5")
- Answer options as glass cards with selection state
- Spring animation between steps

---

### `TrackResultScreen`
**Route:** `/onboarding/result`
**Purpose:** Show recommended growth track and let user confirm or change.

**States:**
- Default: recommended track card (name, description, duration), Confirm CTA, "Choose different" link
- Changed: alternative track cards displayed

**Design notes:**
- Track recommendation card with gold accent border
- Descriptive comparison cards for alternative tracks
- "Why this track?" expandable section

---

### `DashboardScreen`
**Route:** `/dashboard`
**Purpose:** Main home screen — daily rhythm, prayer preview, journal prompt.

**States:**
- Loading: shimmer skeleton matching bento layout
- First-time (no session started): large "Start Today's Rhythm" CTA card
- Active (session in-progress): progress bar + resume CTA
- Completed: completion badge + reflection prompt
- Missed day: grace-based re-entry message ("Welcome back, let's continue")
- Offline: cached state with offline indicator badge

**Bento Layout:**
```
┌──────────────────────────────────────────┐
│  Today's Rhythm Card                     │  ← Full width, gold accent if steps remain
│  Plan title + progress bar + CTA         │
├───────────────────┬──────────────────────┤
│  Prayer Snapshot  │  Journal Prompt      │
│  Top 3 items      │  Today's question    │
├───────────────────┴──────────────────────┤
│  Action Step Card                        │
│  Today's call-to-action text             │
└──────────────────────────────────────────┘
```

**Design notes:**
- "Today's Rhythm" card: if session complete, show green check + completion time
- Prayer snapshot: tapping navigates to Prayer tab
- Journal prompt: tapping opens `CreateJournalScreen`
- Grace re-entry: "It's been 3 days. No worries — today is a fresh start." + indigo-glow card

---

### `RhythmSessionScreen`
**Route:** `/rhythm/:sessionId`
**Purpose:** Host container for the 6-step rhythm session.

**States:**
- Loading
- Active: current step content + global step navigation dots
- Complete: redirects to `SessionCompleteScreen`

**Design notes:**
- Step navigation: horizontal dots at bottom (tap to jump back to previous step only)
- Current step label in `kTextLabelLarge`
- Slide transition between steps (horizontal, spring)

---

### `RhythmStepScreen` (per step type)
**Route:** `/rhythm/:sessionId/step/:n`
**Purpose:** Individual step content.

**Step Variants:**

| Step | Key UI Elements |
|------|----------------|
| **Listening** | Ambient audio card, play/pause, timer, prompt text |
| **Reading** | Scripture in EB Garamond, verse reference in gold, scroll view |
| **Study** | Guided questions as interactive cards, reflection input (optional) |
| **Meditation** | Silence timer (configurable), optional breathing animation, prompt |
| **Prayer** | Prayer guidance text, pray-along prompt, space for personal prayers |
| **Action** | Action step text, complete CTA, share/copy action |

**All steps have:**
- Step title + type label (e.g., "02 — Reading")
- Duration indicator
- "Mark Complete" primary button (indigo gradient)
- "Skip" ghost button (subtle)
- Scroll-to-bottom unlock for "Mark Complete" on long content

---

### `SessionCompleteScreen`
**Route:** `/rhythm/:sessionId/complete`
**Purpose:** Celebrate session completion.

**States:**
- Default: confetti/glow animation, completion time, streak indicator, journal CTA

**Design notes:**
- Full-screen aurora with intensified indigo + gold glow
- Satoshi display type: "Well done, Miriam!"
- Streak counter (e.g., "5 day streak") with gold badge
- "Write a Reflection" CTA → `CreateJournalScreen`
- "Return Home" secondary CTA

---

### `PrayerListScreen`
**Route:** `/prayer`
**Purpose:** View and manage prayer items.

**States:**
- Loading: shimmer cards
- Empty: "No prayer items yet" with gold icon and "Add your first prayer" CTA
- Default: tabbed list (Active | Answered)
- Offline: local cache shown with offline badge

**Layout:**
- Active tab: prayer items grouped by category, in glass cards
- Answered tab: answered prayers with date, celebration styling (gold)
- FAB: "+" opens `CreatePrayerScreen` bottom sheet
- Swipe right: "Prayed" log action
- Swipe left: "Mark Answered" action (with confirmation)

---

### `CreatePrayerScreen`
**Route:** bottom sheet (no route)
**Purpose:** Add a new prayer item.

**Fields:** Prayer text (textarea), Category (chip selector), Reminder time (optional)

---

### `PrayerDetailScreen`
**Route:** `/prayer/:id`
**Purpose:** View a prayer item + log history.

**States:**
- Default: prayer text, category, reminder, log list
- Answered: gold highlight, answer date, answered note

---

### `JournalListScreen`
**Route:** `/journal`
**Purpose:** Browse private journal entries.

**States:**
- Loading: shimmer
- Empty: "Your reflections will appear here" + "Start Writing" CTA
- Default: list of entry previews (date, mood icon, first 80 chars only)

**Privacy:** Never show full entry text in list. Body is truncated preview.

---

### `JournalDetailScreen`
**Route:** `/journal/:id`
**Purpose:** Read a full journal entry.

**Design notes:**
- Full body in `kTextBodyLarge` (Inter)
- Scripture references rendered in `kColorTextAccent`
- Mood indicator at top
- Tags as glass chips
- Edit + Delete actions in top-right menu

---

### `CreateJournalScreen`
**Route:** `/journal/new` or bottom sheet
**Purpose:** Write a new journal entry.

**Fields:** Body (rich text), Mood selector (emoji row), Tags (chip input)

---

### `SettingsScreen`
**Route:** `/settings`
**Purpose:** Navigation hub for profile and preferences.

**Layout:** List of glass setting rows with icons and chevrons.

---

### `DonationScreen`
**Route:** `/settings/donate`
**Purpose:** Donation transparency and giving.

**States:**
- Loading: shimmer
- Default: allocation breakdown, missionary highlight, "Give" CTA

**Design notes:**
- Allocation cards: donut visual + label + percentage
- Missionary highlight card: photo, name, latest report excerpt
- "Give" button: gold accent (`kColorAccent` gradient)

---

### `AccountScreen`
**Route:** `/settings/account`
**Purpose:** Account-level controls.

**Features:** Change email, Change password, Export data, Request account deletion

---

### `DeleteAccountScreen`
**Route:** `/settings/account/delete`
**Purpose:** Confirm and initiate account deletion request.

**UI:** Warning text explaining 30-day grace, type-to-confirm input ("DELETE"), red CTA

---

## Screen Count Summary

| Category | Count |
|----------|-------|
| Auth | 4 |
| Onboarding | 4 |
| Dashboard | 1 |
| Rhythm Session | 8 (1 host + 6 steps + complete) |
| Prayer | 3 |
| Journal | 3 |
| Settings & Account | 7 |
| **Total** | **30** |
