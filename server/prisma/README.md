# Prisma database foundation

## Fresh PostgreSQL database
From `server/`, configure `DATABASE_URL`, then run:
```sh
npx prisma migrate deploy
npx prisma generate
npx prisma validate
```

## Existing populated legacy database
The repository previously had a Prisma schema but no committed migration history. This initial migration is for a fresh database, NOT a safe in-place upgrade script for an existing database containing the old tables.

For an existing installation: take and verify a backup; compare the live schema with the legacy portion of this migration; then follow Prisma's baseline procedure and mark `20261213210000_m2_database_foundation` applied only after verifying equivalence. Do not run `migrate deploy` against existing populated legacy tables before baselining.

No business records are auto-created and no legacy member/payment records are assigned to a business in this PR. That requires a separate reviewed data migration with verified ownership mapping.

## Compatibility and limitations
- Legacy collectorId and Float money fields remain temporarily for existing controllers.
- Nullable businessId fields allow staged API migration.
- New domain money uses PostgreSQL DECIMAL / Prisma Decimal.
- Existing controllers still use legacy payments; the new ledger is not active yet.
- RESTRICT relations prevent cascading deletion of financial history. Replace legacy delete endpoints with deactivation/reversal before production.
- Cross-row allocation totals, business type checks for organization links, and cross-table business ownership equality require transactional service validation; Prisma relations alone do not enforce them.
