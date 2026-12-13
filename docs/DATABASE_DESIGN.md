# SusuManager — Conceptual Database Design

**Status:** Proposed for M1 architecture approval  
**Scope:** Logical model and integrity rules. Physical Prisma implementation and migrations belong in the follow-up database PR.

## 1. Design principles

1. Every operational record is owned by a specific business.
2. Independent businesses remain distinct even when linked to an organization.
3. User access is represented by scoped memberships and permissions.
4. Money uses fixed-precision decimal types.
5. Financial history is preserved; corrections are compensating events.
6. Daily obligations are separate from receipts so missed, partial and prepaid contributions can be represented.
7. Receipts and allocations are separate so one receipt can settle multiple obligations and an obligation can receive multiple partial receipts.
8. Foreign keys, uniqueness constraints and indexes enforce integrity at the database boundary.

## 2. Core entities

| Entity | Responsibility | Important relationships |
|---|---|---|
| User | Internal identity mapped to Supabase Auth | BusinessUser, AuditLog |
| Business | Independent collector business or organization account | BusinessUser, Member, Scheme, transactions |
| BusinessUser | User membership and role within a business | User, Business |
| OrganizationBusinessLink | Explicit relationship from an organization to an independent business | Organization and linked business; permissions and status |
| Member | Customer/member record owned by one business | Enrolments, transactions, payouts |
| SusuScheme | Daily contribution terms, period and collection rules | Business, enrolments |
| SchemeEnrollment | Member's participation in a scheme for a defined period | Member, scheme, obligations |
| ContributionObligation | Expected amount due for one enrolment on one collection date | Enrollment, payment allocations |
| FinancialTransaction | Authoritative financial event: contribution, payout, reversal or adjustment | Business, optional member, allocations, actor |
| PaymentAllocation | Amount of a confirmed contribution receipt applied to an obligation | FinancialTransaction, ContributionObligation |
| Payout | End-of-period payout instruction and status | Business, member, disbursement transaction |
| CashSettlement | Cash handover/reconciliation record | Business, responsible users |
| AuditLog | Security and financial action history | Actor, business scope |

## 3. Ownership and tenant isolation

- `Business` is the tenant boundary for business-owned operational data.
- Each member, scheme, enrolment, obligation, transaction, payout and settlement must resolve to one owning business.
- Composite foreign keys or equivalent service-level/database constraints should ensure related records belong to the same business.
- `BusinessUser` grants access to a business with a scoped role.
- `OrganizationBusinessLink` connects an organization business to an independently owned business. It stores status, granted permissions, effective dates and who authorized the link.
- Organization users do not gain implicit access to a linked business. The API evaluates the active link and the specific permission for each action.

## 4. Financial transaction model

Suggested transaction types:
- `CONTRIBUTION`
- `PAYOUT`
- `REVERSAL`
- `ADJUSTMENT`

Suggested statuses:
- `PENDING`
- `CONFIRMED`
- `REJECTED`
- `REVERSED`

Suggested payment methods:
- `CASH`
- `MOBILE_MONEY`

A pending mobile-money record is not included in confirmed collection totals. Confirmation requires a recorded verifier and timestamp or a future trusted provider callback. A cash contribution can be confirmed by an authorized collector according to business policy.

Every transaction should capture:
- immutable transaction identifier and business scope;
- type, amount, currency and status;
- payment method where applicable;
- member where applicable;
- recorded-by user and confirmed-by user where applicable;
- occurred/received time and created time;
- unique idempotency key or external reference within the correct scope;
- optional notes and metadata;
- a self-reference to the original transaction for reversal/adjustment lineage.

## 5. Obligations and allocations

An obligation represents an amount expected for a specific member enrolment and collection date. It should record expected amount, due date/business date, status and any paid/remaining balance derived from allocations.

A payment allocation records the exact amount of a confirmed contribution receipt applied to an obligation.

Integrity rules:
- Unique obligation per `(enrollmentId, collectionDate)`.
- Allocation amount must be greater than zero.
- Total allocations against a receipt cannot exceed the receipt amount.
- Total allocations against an obligation cannot exceed the amount due unless an explicit overpayment policy is approved.
- Only confirmed contribution receipts can be allocated.
- Allocation and confirmation changes occur atomically.
- Do not delete allocation history; reverse it through controlled compensating records.

## 6. Payout model

A payout represents an end-of-period disbursement to a member. It is separate from contribution receipts. Store the expected/approved amount, actual amount, status, beneficiary, payment method, reference, responsible user, approval and timestamps. Link the payout to a financial transaction representing the actual disbursement when paid.

The formula for payout is scheme-specific and must be documented and disclosed. The system must not infer interest, commission or penalties by default.

## 7. Monetary and date types

- PostgreSQL: `NUMERIC(12,2)` (or a larger reviewed precision if required).
- Prisma: `Decimal @db.Decimal(12, 2)`.
- Currency: `GHS` in the initial release.
- Avoid Prisma `Float` and JavaScript `number` for authoritative money calculations; use Decimal-safe operations.
- Persist timestamps in UTC.
- Use Africa/Accra to calculate collection business dates and date-range boundaries.

## 8. Deletion and retention

- A member with financial history should be deactivated, not deleted.
- Confirmed financial transactions, allocations, payouts and audit records must not be physically deleted through ordinary application workflows.
- Use restrictive foreign-key behavior for ledger records; do not cascade-delete financial history when a member or user is removed.
- Account closure and personal-data retention/deletion need a documented policy before production.

## 9. Index and uniqueness strategy

Initial index candidates:
- BusinessUser: unique `(businessId, userId)`; index `(userId, status)`.
- Member: unique `(businessId, memberNumber)`; index `(businessId, status, createdAt)`; phone search as justified.
- Scheme: index `(businessId, status)`.
- Enrollment: unique or exclusion rules preventing duplicate active enrolment for the same member/scheme/period.
- Obligation: unique `(enrollmentId, collectionDate)`; index `(businessId, status, dueDate)`.
- FinancialTransaction: unique scoped idempotency key; index `(businessId, status, occurredAt)`; index `(memberId, occurredAt)`.
- PaymentAllocation: index by transaction and obligation.
- Payout: index `(businessId, status, dueDate)`.
- AuditLog: index `(businessId, createdAt)` and `(actorUserId, createdAt)`.

## 10. Physical schema and migration scope for PR 2

The database foundation PR should:
- replace the starter user/member/payment shape with the approved domain model;
- introduce explicit enums and business-scoped memberships;
- implement organization delegation records;
- introduce schemes, enrolments and daily obligations;
- introduce financial transactions, allocations, payouts, settlements and audit records;
- use decimal money columns, restrictive ledger relations, uniqueness and indexes;
- add Prisma migration files and generated-client compatibility;
- include schema validation and tests for critical constraints where practical.

The migration must be reviewed for existing data compatibility. If the starter schema contains data, migration/backfill strategy must be explicit; do not drop or rewrite production data as a shortcut.
