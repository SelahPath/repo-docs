# Selar Path — Documentation Index

> Version 1.0 | April 2026

Welcome to the Selar Path documentation hub. This folder contains all technical references,
architecture records, API contracts, design system specs, and development phase checklists.

---

## Quick Links

| Document | Purpose |
|----------|---------|
| [Architecture](./architecture.md) | System design, repo structure, component responsibilities |
| [Data Model](./data-model.md) | Full PostgreSQL schema with column details |
| [API Contracts](./api-contracts.md) | All REST endpoints, request/response shapes |
| [Design System](./design-system.md) | 2026 Liquid Glass tokens, components, guidelines |
| [Security](./security.md) | OWASP compliance, privacy spec, audit requirements |
| [Admin Console Specs](./admin-console-specs.md) | All admin modules, screens, and permissions |
| [Mobile Screens](./mobile-screens.md) | Complete mobile screen inventory with states |

---

## Development Phases

| Phase | Checklist | Status |
|-------|-----------|--------|
| Phase 0 — Foundation | [phase-0-foundation.md](./phases/phase-0-foundation.md) | 🔵 In Progress |
| Phase 1 — MVP | [phase-1-mvp.md](./phases/phase-1-mvp.md) | ⬜ Not Started |
| Phase 2 — AI & Mentorship | [phase-2-ai-mentorship.md](./phases/phase-2-ai-mentorship.md) | ⬜ Not Started |
| Phase 3 — Ecosystem | [phase-3-ecosystem.md](./phases/phase-3-ecosystem.md) | ⬜ Not Started |

---

## Repository Map

```
selahpath/
├── .github/
│   ├── copilot-instructions.md        # Main AI coding instructions
│   ├── instructions/                  # Feature-specific instruction files
│   │   ├── mobile-flutter.instructions.md
│   │   ├── backend-laravel.instructions.md
│   │   ├── admin-livewire.instructions.md
│   │   ├── design-system.instructions.md
│   │   ├── database.instructions.md
│   │   └── security.instructions.md
│   └── prompts/                       # Reusable AI prompt templates
│       ├── create-flutter-screen.prompt.md
│       ├── create-laravel-migration.prompt.md
│       ├── create-api-endpoint.prompt.md
│       ├── create-admin-module.prompt.md
│       └── create-riverpod-provider.prompt.md
├── docs/                              # THIS FOLDER
│   ├── README.md
│   ├── architecture.md
│   ├── data-model.md
│   ├── api-contracts.md
│   ├── design-system.md
│   ├── security.md
│   ├── admin-console-specs.md
│   ├── mobile-screens.md
│   └── phases/
│       ├── phase-0-foundation.md
│       ├── phase-1-mvp.md
│       ├── phase-2-ai-mentorship.md
│       └── phase-3-ecosystem.md
├── repo-mobile-flutter/               # Flutter iOS + Android app
├── repo-platform-api/                 # Laravel API + admin panel
├── repo-content-tools/                # Content importers and seeders
└── concept.md                         # Original product concept document
```

---

## How to Use This Documentation

1. **Before starting a new feature**: read the relevant architecture section and API contracts
2. **Before writing a migration**: consult the data model doc for existing tables
3. **Before building UI**: review the design system for tokens and component patterns
4. **For each development sprint**: update the current phase checklist

---

## Document Maintenance

- All docs are Markdown and version-controlled in the main repo
- Phase checklists are updated by the engineering lead at the end of each sprint
- API contracts must be updated before a breaking change is merged
- Security doc requires review by the tech lead before any auth/privacy changes
