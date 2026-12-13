# SusuManager — Business and Software Requirements

**Status:** Proposed for M1 architecture approval  
**Version:** 1.0  
**Product context:** Ghanaian daily susu collection operations

## 1. Product purpose

SusuManager is an operational recordkeeping and management platform for daily susu collection businesses in Ghana. It supports independent collectors and organizations that coordinate multiple independent collector businesses. It records members, collection schemes, daily contribution obligations, receipts, payouts and reconciliations.

The initial product is a management and recordkeeping system. It is not, by default, a bank, wallet, payment processor, deposit-taking institution or custodian of customer funds. Actual custody, payment processing, stored value or regulated financial services require a separate legal and regulatory assessment before being offered.

## 2. Approved business decisions

| Decision | Approved direction |
|---|---|
| Contribution frequency | Daily |
| Operator models | Individual collectors and organizations coordinating multiple collectors |
| Ownership | Independent collector businesses remain independently owned |
| Payout timing | At the end of the agreed collection period |
| Accepted recording channels | Cash and mobile money |
| Initial mobile money handling | Record and manually verify externally completed payments; no direct provider integration in this release |
| Currency | Ghana cedi (GHS / GH₵) |
| Operational timezone | Africa/Accra |
| Initial architecture | Modular monolith; no microservices or Redis requirement for M1 |

An organization relationship does not, by itself, transfer ownership of a collector's business, members, records or funds. Access is granted through an explicit relationship and scoped permissions.

## 3. Users and roles

Roles are scoped to the relevant business or organization; a global role string alone is insufficient.

- **Platform administrator:** platform-level support and configuration, with controlled and audited access.
- **Business owner:** manages one business, its users, schemes, members and operational settings.
- **Business administrator:** performs delegated business administration.
- **Collector:** records and manages collections for the business to which they are assigned.
- **Accountant / finance user:** reviews transactions, settlements, payouts and financial reports according to granted permissions.
- **Auditor / read-only reviewer:** reads permitted records and audit history without changing financial data.
- **Organization administrator:** manages the organization's own account and explicitly linked independent businesses, limited to granted permissions.

A user may hold different roles in different business scopes. Organization access must be revocable and auditable.

## 4. Functional requirements

### FR-01 — Identity and business access
- Authenticate users through the configured identity provider.
- Link the authenticated identity to a SusuManager user record.
- Support membership in one or more business scopes.
- Enforce server-side authorization for every business-owned resource.
- Do not trust a client-supplied collector or business identifier as proof of access.

### FR-02 — Business and organization management
- Represent an independently operated collector business.
- Represent an organization that coordinates multiple independent collector businesses.
- Link an organization to an independent business through an explicit, status-bearing relationship.
- Store the permissions granted through that relationship.
- Preserve separate ownership and financial records for each linked business.

### FR-03 — Member management
- Create, view, update, deactivate and search members within a business.
- Keep member records isolated by business.
- Use a business-scoped member number or equivalent identifier.
- Retain historical financial records when a member is deactivated; do not hard-delete a member with financial history.

### FR-04 — Daily susu schemes
- Create schemes with a name, daily expected amount, start date, end date or defined collection period, and applicable business.
- Enrol members into schemes.
- Record scheme-specific terms and their effective dates.
- Support configurable rules for missed contributions and any disclosed fees or commissions. The default must not silently apply interest, penalties or deductions.
- Prevent overlapping or duplicate daily obligations for the same enrolment and collection date.

### FR-05 — Daily obligations
- Generate or derive one expected contribution obligation per active enrolment per scheduled collection day.
- Record due, partially paid, paid, missed and overdue states as appropriate.
- Support partial payments and payments that settle more than one obligation.
- Make the expected amount and due date traceable to the applicable scheme terms.

### FR-06 — Contribution collection
- Record cash and mobile-money contributions.
- Capture amount, business, member, collector/recorder, collection time, channel and reference or notes where applicable.
- Treat a mobile-money record as unverified until the external payment has been checked by an authorized user or a future provider integration.
- Allocate a confirmed receipt to one or more obligations.
- Prevent duplicate processing using idempotency keys or unique transaction references.
- Do not allow ordinary users to delete or overwrite confirmed financial transactions.

### FR-07 — Payouts
- Record payouts due at the end of the agreed collection period.
- Calculate payout eligibility from the scheme's approved terms and reconciled records.
- Require an authorized approval and a recorded payout event.
- Record payout amount, beneficiary, method, reference, date, status and responsible user.
- Preserve payout history and any corrections through linked reversal or adjustment entries.

### FR-08 — Reconciliation and cash control
- Support reconciliation of recorded cash and externally completed mobile-money receipts.
- Record cash handovers or settlements between collectors and authorized finance users where applicable.
- Identify expected, collected, allocated, outstanding, reversed and paid-out amounts.
- Keep the original transaction and its correction history.

### FR-09 — Reporting
- Provide business-scoped summaries for collections, outstanding obligations, member activity, payouts and reconciliations.
- Support date-range reporting using the Africa/Accra business timezone.
- Ensure totals exclude rejected or reversed transactions and avoid double counting allocations.

### FR-10 — Auditability
- Record security-sensitive and financial actions with actor, business scope, action, target, timestamp and relevant before/after metadata.
- Restrict audit-log modification to the system's controlled retention process.
- Make privileged access and organization-to-business access auditable.

## 5. Non-functional requirements

- **Security:** deny by default; server-side authentication, authorization and business-scope checks.
- **Financial integrity:** exact decimal arithmetic for money; immutable confirmed ledger entries; atomic allocation and reversal operations.
- **Privacy:** collect only necessary personal data; restrict access and define retention/deletion rules.
- **Availability and recovery:** define backup, restore and incident procedures before production.
- **Performance:** index common business, member, date and status query paths; avoid unbounded result sets.
- **Usability:** support mobile-first workflows for collectors and clear distinction between pending and confirmed money.
- **Maintainability:** modular monolith with clear route/controller/service/data boundaries and automated tests.
- **Time correctness:** persist timestamps consistently and apply Africa/Accra when interpreting business collection dates.

## 6. Business rules and safeguards

1. Each member belongs to one owning business in the initial domain model. Cross-business sharing is not implied.
2. Organization linkage grants only explicitly assigned access; it does not merge business data or funds.
3. Daily obligations are generated from active scheme enrolments and the applicable scheme calendar.
4. Partial receipts are allowed and must be allocated explicitly.
5. A confirmed financial transaction is not physically deleted. Correct it with a linked reversal or adjustment.
6. Payouts are due at the end of the configured collection period, subject to reconciliation and the scheme's approved terms.
7. Fees, commissions, penalties and missed-day treatment must be configurable, disclosed and recorded. No fee or deduction is assumed by default.
8. Mobile-money entries are not proof of settlement until independently verified in the initial release.
9. Monetary values use GHS and fixed-precision decimal storage, never floating-point storage.
10. A user identifier or business identifier received from the browser is not an authorization decision.

## 7. Explicitly deferred scope

- Direct Mobile Money provider APIs and automated callbacks.
- Wallets, stored value, lending, interest-bearing products or custody of funds.
- Automated bank integrations.
- Multi-country/multi-currency support.
- Microservices, event streaming and Redis unless demonstrated requirements justify them.
- Advanced analytics or AI-based credit/risk scoring.

## 8. Acceptance criteria for M1

M1 is ready for approval when:
- The approved business decisions and assumptions are documented.
- Individual and organization operating models are unambiguous.
- The system context, module boundaries and conceptual data model are documented.
- Authentication, business isolation and organization delegation are addressed.
- Financial transaction immutability, decimal precision, allocations and reversals are specified.
- Open operational policies are explicitly identified as configurable or pending decisions.
- The database implementation PR can be derived from the approved model without inventing business rules.
