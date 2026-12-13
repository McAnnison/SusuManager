# SusuManager — Solution Architecture

**Status:** Proposed for M1 architecture approval  
**Architecture style:** Modular monolith  
**Primary deployment shape:** Next.js web client + Express API + PostgreSQL

## 1. Architecture objectives

The architecture prioritizes financial correctness, strict separation between independent businesses, clear organization delegation, a practical mobile-first collector experience and a codebase that can be maintained by a small team.

The system will begin as a modular monolith. Domain modules are separated in code, but deployed as one API service and one relational database. Microservices are not justified at this stage.

## 2. Existing technology baseline

The repository currently contains:
- Next.js 16 and React 19 client, written in TypeScript.
- Express 5 API, written in TypeScript.
- Supabase Auth client integration.
- PostgreSQL accessed through Prisma 5.
- Existing starter models for users, members and payments.

M1 does not change runtime dependencies or existing application behavior. The database foundation PR will evolve the current Prisma schema after this architecture is approved. The current schema is a starter model, not the final domain model.

## 3. Logical architecture

```mermaid
flowchart TB
  U[Collector / Owner / Finance / Org Admin] --> WEB[Next.js Web Client]
  WEB --> AUTH[Supabase Auth]
  WEB --> API[Express API]
  API --> AUTH
  API --> SEC[Authentication + Business Authorization]
  SEC --> MOD[Domain Modules]
  MOD --> DB[(PostgreSQL via Prisma)]
  MOD --> AUD[Audit Log]
  EXT[External Mobile Money Apps] -. manual reference and verification .-> API
```

The API is the trusted boundary. The browser must never be treated as the authority for a user's role, business ownership or organization permissions.

## 4. Backend module boundaries

- **Identity and access:** maps Supabase Auth identities to internal users and business memberships; enforces scoped permissions.
- **Business management:** individual business and organization profiles, users and delegated relationships.
- **Members:** business-owned member records and lifecycle.
- **Schemes and enrolments:** scheme terms, calendars and member participation.
- **Obligations:** daily expected contributions and status transitions.
- **Ledger and collections:** financial transaction records, payment allocations, confirmations, reversals and adjustments.
- **Payouts:** end-of-period eligibility, approvals and disbursement records.
- **Reconciliation:** cash settlement and mobile-money verification.
- **Reporting:** read models and business-scoped financial summaries.
- **Audit:** append-oriented records of privileged and financially significant actions.

Controllers should remain thin. Request validation, domain rules and authorization belong in reusable middleware/services rather than being duplicated in route handlers.

## 5. Organization and independent-business model

An organization is a separate business/account entity. An independent collector business remains its own legal/operational owner in the platform. A relationship record connects them and records status, permissions and lifecycle.

The relationship must not:
- transfer member ownership;
- merge ledgers or bank/mobile-money balances;
- allow organization users to see all records automatically;
- allow one business to modify another business's records without explicit permission.

Every request that reads or writes business data must resolve the authenticated actor's effective permission for the target business. The target business identifier may come from a route or resource, but authorization must be checked against server-side membership and relationship records.

## 6. Conceptual data model

```mermaid
erDiagram
  USER ||--o{ BUSINESS_USER : belongs_to
  BUSINESS ||--o{ BUSINESS_USER : has_users
  BUSINESS ||--o{ ORGANIZATION_BUSINESS_LINK : organization_side
  BUSINESS ||--o{ ORGANIZATION_BUSINESS_LINK : independent_business_side
  BUSINESS ||--o{ MEMBER : owns
  BUSINESS ||--o{ SUSU_SCHEME : defines
  MEMBER ||--o{ SCHEME_ENROLLMENT : participates
  SUSU_SCHEME ||--o{ SCHEME_ENROLLMENT : includes
  SCHEME_ENROLLMENT ||--o{ CONTRIBUTION_OBLIGATION : generates
  BUSINESS ||--o{ FINANCIAL_TRANSACTION : records
  MEMBER ||--o{ FINANCIAL_TRANSACTION : relates_to
  FINANCIAL_TRANSACTION ||--o{ PAYMENT_ALLOCATION : allocates
  CONTRIBUTION_OBLIGATION ||--o{ PAYMENT_ALLOCATION : settled_by
  BUSINESS ||--o{ PAYOUT : issues
  MEMBER ||--o{ PAYOUT : receives
  FINANCIAL_TRANSACTION ||--o{ PAYOUT : records_disbursement
  BUSINESS ||--o{ CASH_SETTLEMENT : reconciles
  USER ||--o{ AUDIT_LOG : performs
```

The conceptual entities are expanded in [DATABASE_DESIGN.md](./DATABASE_DESIGN.md). This diagram is logical, not a physical schema contract until approval.

## 7. Financial consistency model

- Store money as PostgreSQL `NUMERIC/DECIMAL`, mapped to Prisma `Decimal`; do not use `Float` or JavaScript floating-point arithmetic for authoritative money values.
- A financial transaction has a business owner, type, amount, status, creator/recorder and timestamps.
- Confirmed transactions are append-only from the application's perspective.
- Corrections use explicit, linked reversal or adjustment transactions; never silently edit or delete a confirmed receipt.
- A payment allocation links a receipt to one or more daily obligations. Allocation totals must not exceed the confirmed receipt amount or the outstanding obligation balance.
- Receipt confirmation and allocations must execute in a database transaction.
- Use unique idempotency keys or business-scoped external references to protect against duplicate submissions.
- A payout is a separate disbursement event, not a negative contribution.
- Reports derive totals from ledger transactions and allocations, not from mutable dashboard counters.

## 8. Date and time policy

- Persist event timestamps in UTC.
- Interpret collection business dates in `Africa/Accra`.
- Use half-open intervals for date filtering: `[startOfDay, startOfNextDay)`.
- A daily obligation is unique for a given enrolment and business collection date.
- Scheme calendars and end dates determine whether an obligation is expected on a date.

## 9. API and request flow

1. Client obtains an authenticated session from Supabase.
2. Client sends the access token to the Express API over HTTPS.
3. API validates the token with a trusted Supabase verification mechanism.
4. API resolves the internal user and requested business scope.
5. Authorization middleware checks role/permission for that resource and action.
6. Request validation parses and constrains input.
7. Domain service performs business rules and database work in a Prisma transaction where needed.
8. Audit event is recorded for sensitive or financial actions.
9. API returns a response that does not expose unrelated business data.

Never accept a client-provided `collectorId` as proof that the caller is allowed to act for that collector.

## 10. Security and privacy controls

- Deny-by-default server-side authorization.
- Business ownership checks on every member, scheme, obligation, transaction, payout and report query.
- Explicit permission scopes for organization-to-business delegation.
- Validate Supabase JWTs server-side; never trust decoded-but-unverified claims.
- Request schemas and strict validation for all write endpoints.
- Rate limiting, secure headers, restrictive CORS and HTTPS in deployed environments.
- Secrets only in environment variables/secret management; never commit credentials.
- Audit privileged access, financial confirmations, reversals, payout approvals and delegation changes.
- Avoid hard deletion of financial records and members with financial history.
- Define data retention, export, backup and incident response policies before production.

## 11. Deployment and operations

Initial deployment units:
- Next.js client.
- Express API.
- Managed PostgreSQL.
- Supabase Auth.

CI should eventually run formatting/linting, TypeScript checks, Prisma schema validation, unit/integration tests and production builds. Database migrations must be versioned, reviewed and applied in controlled deployment steps. Production migrations must not depend on an interactive developer command.

## 12. Architecture decisions requiring approval

1. Confirm the organization-to-independent-business relationship is delegation only, not ownership or pooled funds.
2. Confirm the modular-monolith architecture and existing stack.
3. Confirm the ledger model: decimal amounts, immutable confirmed entries, allocations and linked reversals.
4. Confirm manual mobile-money verification for the first release.
5. Confirm Africa/Accra business-date interpretation.
6. Confirm no direct custody, wallet or payment-processing feature in the initial product.
