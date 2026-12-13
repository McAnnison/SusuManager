# SusuManager — Implementation Roadmap

**Status:** Proposed for M1 architecture approval

## Delivery principles

- Use small, reviewable pull requests.
- Keep documentation/architecture approval separate from schema and application implementation.
- Build the financial and tenant-isolation foundations before dashboard features.
- Add tests with each domain capability.
- Do not merge unreviewed migrations into the default branch.

## M1 — Requirements and architecture approval

**Pull request:** documentation and architecture only.

Deliverables:
- Approved business requirements and operating assumptions.
- Solution architecture and module boundaries.
- Conceptual data model and integrity rules.
- Security and authorization model.
- Implementation roadmap.

Exit criteria: product owner confirms the operating model and architecture decisions; unresolved policies are recorded and assigned.

## M2 — Database foundation

**Separate pull request after M1 approval.**

Deliverables:
- Revised Prisma schema for users, businesses, scoped memberships and organization delegation.
- Member, scheme, enrolment and daily obligation entities.
- Financial transaction ledger, payment allocations, payouts, settlements and audit entities.
- Enums, decimal monetary types, foreign keys, unique constraints and indexes.
- Versioned Prisma migration and schema validation.
- Tests or documented verification for key integrity invariants.

Exit criteria: `prisma validate` and client generation succeed; migration is reviewed; no unapproved destructive data operation exists.

## M3 — Authentication and business isolation

- Server-side Supabase token verification.
- Internal user mapping.
- Business-scoped membership and authorization middleware.
- Organization delegation permission evaluation.
- Tests proving cross-business reads and writes are denied.

## M4 — Members, schemes and enrolments

- Member CRUD/deactivation.
- Scheme creation and lifecycle.
- Member enrolment and scheme terms.
- Daily obligation generation and duplicate prevention.

## M5 — Contribution and ledger services

- Cash and mobile-money receipt capture.
- Pending/confirmed/rejected lifecycle.
- Receipt allocation to obligations.
- Idempotency, reversal and adjustment workflows.
- Atomic financial operations and audit events.

## M6 — Payout and reconciliation

- End-of-period payout calculation from approved scheme terms.
- Payout preparation, approval and recording.
- Cash settlement and mobile-money verification workflows.
- Reconciliation reports and exception handling.

## M7 — User experience and reporting

- Mobile-first collector workflows.
- Business owner and finance dashboards backed by API data.
- Organization view restricted to delegated businesses and permissions.
- Member statements and operational reports.
- Notifications where required.

## M8 — Production hardening

- Automated unit, integration and authorization tests.
- CI pipeline for lint, type-check, Prisma validation, tests and builds.
- Security review, rate limits, secure headers and restrictive CORS.
- Backup/restore and operational runbooks.
- Monitoring, privacy and retention policy.
- Ghana-specific legal/regulatory review for any payment custody or processing capability.

## Workflow

Branch from `main` using descriptive names. Keep each PR focused, explain the design choices and migration impact, include verification evidence, and do not merge until required review and checks pass. Schema changes must be versioned through Prisma migrations rather than applied manually to production.
