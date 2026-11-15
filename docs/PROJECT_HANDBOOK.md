# Tixhub — Event Ticketing Platform — Project Handbook

**GitHub repository:** [vaishnavsawant1994-stack/Tixhub](https://github.com/vaishnavsawant1994-stack/Tixhub)  
**Documentation baseline:** 15 November 2026 · **Assessment type:** code structure, readme, manifests and available evidence—not a fresh production/CI/visual audit.

## 1. Product identity and objective
Event and ticket-booking full-stack foundation for browsing events, booking and handling QR-ticket workflows.

**Who benefits:** Event organizers, venue operators and ticket buyers.

## 2. Feature areas and user journeys
1. Frontend booking and event navigation.
2. Account/login and attendee ticket workflows.
3. QR generation/scanning and real-time updates.
4. Analytics and event-management interfaces.

A feature name may denote a documented requirement or source area; actual implemented, wired, and accepted status must be proven separately.

## 3. System architecture and repository map
React 19/Vite frontend in `frontend/`; Express 5 backend in `backend/`, MySQL, JWT/bcrypt, Socket.IO, Axios; supporting `project-management/`. Root has no unified package.json, so install and run frontend/backend separately using their own package manifests.

## 4. Current development and release status
Frontend/backend foundations exist. Booking inventory, seats, payments, cancellations, reliable QR redemption, migration/test coverage and release readiness remain unqualified.

**Evidence hierarchy:** observed source and exact-head tests > dated reports > roadmap statements. Live deployment and third-party operations must be independently verified.

## 5. Developer setup and validation
Inspect `frontend/package.json`, `backend/package.json` and environment examples. Install each workspace, provision disposable MySQL, run isolated test workflows and verify the backend is connected before accepting ticket issuance.

Read configuration carefully; use isolated data, staging credentials and approved migration plans. Presence of a command is not evidence it succeeded today.

## 6. Security, privacy, quality and risk
- Prevent duplicate ticket redemption and seat overselling.
- Treat payment/chargeback flows as incomplete until provider receipts verified.
- Protect attendee contact information and event access keys.
Every future release should assess access control, input validation, failure modes, monitoring, retention, backup/restore, accessibility and rollback as applicable.

## 7. Next recommended milestones
1. Publish booking state machine and data model.
2. Implement transaction-safe inventory, refunds and QR validation.
3. Add integration/E2E tests across checkout/re-entry.
4. Verify live deployment and disaster recovery.

## 8. Authoritative files and records
- [`README.md`](../README.md)
- [`frontend/`](../frontend/)
- [`backend/`](../backend/)
- [`project-management/`](../project-management/)

**Update policy:** revise this handbook when verified source and deployment evidence changes, and retain historical test/qualification records with original dates.
