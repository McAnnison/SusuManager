# SusuManager — Security and Authorization Model

**Status:** Proposed for M1 architecture approval

## 1. Security objectives

Protect member personal data, prevent cross-business data exposure, prevent unauthorized financial actions, preserve transaction history and constrain organization access to independent collector businesses.

## 2. Trust boundaries

- The browser is untrusted.
- Supabase Auth is the identity provider; the API must verify tokens using a trusted server-side mechanism.
- The Express API is the authorization enforcement point.
- PostgreSQL is the durable system of record.
- External mobile-money applications/providers are outside the platform trust boundary until a verified integration exists.

## 3. Authentication

1. User authenticates with Supabase Auth.
2. Client sends the access token to the API over HTTPS.
3. API validates signature, issuer, audience and expiry using trusted Supabase verification.
4. API maps the verified auth subject to an internal `User`.
5. Missing, invalid or unmapped identity is rejected.

Do not authorize based only on client-side session state, user-supplied IDs or unverified token payloads.

## 4. Authorization model

Authorization is business-scoped and deny-by-default.

- Resolve the target business for each resource.
- Confirm direct membership in that business or a valid delegated organization relationship.
- Check the actor's role and explicit permission for the requested action.
- Apply the business scope inside the database query, not only after fetching a record.
- Reject cross-tenant identifiers even if the resource ID is valid.

Suggested permissions include member read/write, scheme read/manage, collection record/confirm, transaction read, transaction reverse, payout prepare/approve/record, reconciliation manage, reports read, audit read and user administration.

Roles are permission bundles, not a replacement for resource-level checks. Sensitive financial permissions should be separated where practical (for example, a person who records a payout should not necessarily approve it).

## 5. Organization delegation

An organization-to-independent-business link must contain:
- organization business ID;
- independent business ID;
- relationship status and effective dates;
- explicit permission set;
- authorizing actor and audit history.

Revoking or suspending the link must immediately remove delegated access. Organization administrators must not be able to grant themselves broader permissions than those approved by the independent business owner.

## 6. Financial controls

- Decimal monetary storage and arithmetic.
- Pending vs confirmed transaction states.
- Unique idempotency protection.
- Atomic confirmation and allocation.
- Immutable confirmed transactions; linked reversal/adjustment for corrections.
- Approval workflow for payouts and high-risk adjustments.
- Audit records for confirmations, reversals, payout approvals and reconciliation.
- No ordinary delete endpoint for confirmed financial records.
- Mobile-money records require manual verification in the initial release.

## 7. Application and infrastructure controls

- Strict request validation and allow-listed fields.
- Restrictive CORS origins.
- Security headers.
- Rate limiting for authentication-sensitive and write endpoints.
- HTTPS in deployed environments.
- Secrets stored outside source control.
- Least-privilege database and service credentials.
- Dependency updates and vulnerability review.
- Backups and tested restore procedure.
- Structured logs with sensitive fields redacted.
- Avoid exposing member phone numbers or financial data in unnecessary logs.

## 8. Audit events

At minimum, audit:
- business and user membership changes;
- organization link creation, permission changes and revocation;
- member deactivation;
- scheme term changes;
- transaction confirmation, rejection, reversal and adjustment;
- payout creation, approval and completion;
- cash settlement and reconciliation;
- privileged access and administrative changes.

Audit entries should include actor, business scope, action, target type/ID, timestamp, request/correlation ID and a safe summary of changes. Do not store passwords, access tokens or full payment credentials.

## 9. Threats and mitigations

| Threat | Required mitigation |
|---|---|
| IDOR/BOLA via guessed member/payment ID | Query by resource ID and authorized business scope |
| Forged collector/business ID | Resolve access from verified identity and server-side membership |
| Organization overreach | Explicit, revocable permission-bearing link |
| Duplicate payment submission | Idempotency key and unique scoped reference |
| Tampering with confirmed receipts | Append-only application behavior and linked reversals |
| Floating-point rounding | Decimal database and domain arithmetic |
| Unauthorized payout | Separated permissions, approval and audit trail |
| Mobile-money spoofing | Pending state and independent verification |
| Data loss on member deletion | Restrictive relations and deactivation |
| Credential leakage | Secret management and log redaction |

## 10. Production readiness gates

Before production, complete authorization tests for every business-owned route, security review of Supabase token verification, rate limiting and CORS configuration, database backup/restore testing, audit-log review, data retention policy and legal/regulatory review of any activity involving custody or payment services.
