# Travel Galaxy

> **Status:** Planning & Blueprint Phase (Pre-coding)

Bilingual (ID/EN) booking platform for Tirtayatra and hotel packages, built around an approval-first web-to-WhatsApp booking flow.

## Goal
- Low-friction guest checkout without mandatory account creation.
- Centralized booking records and price snapshots before handing off confirmation to WhatsApp.
- Clear operational workflow for admins before opening payment.

## Planned Stack
- **Frontend:** Next.js (TypeScript)
- **Backend:** Laravel (REST API)
- **Database:** PostgreSQL

## Documentation Progress
- [x] [`docs/01-brief-and-rules.md`](docs/01-brief-and-rules.md) — MVP scope, business rules & edge cases (v1.0)
- [ ] `docs/02-flows.md` — Swimlane & booking state lifecycle diagrams
- [ ] `docs/03-schema.dbml` — Relational ERD, snapshots & constraints
- [ ] `docs/04-openapi.yaml` — REST API contract
- [ ] `docs/adr/` — Architecture Decision Records

## Structure
```text
travel-galaxy/
├── README.md
└── docs/
    └── 01-brief-and-rules.md
```

## Author
**I Gede Tiar Eka Saputra**
