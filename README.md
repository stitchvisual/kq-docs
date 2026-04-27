# KQ Admin — Documentation

Billing system verification, testing, and deployment documentation for the KQ Admin platform.

## Documents

| Document | Description |
|----------|-------------|
| [Billing Verification Summary](docs/billing-verification-summary.md) | High-level overview of all testing — go/no-go decision, test results, and sign-off |
| [Billing Test Report](docs/billing-test-report.md) | Detailed test results with pricing snapshot structures and step-by-step evidence |
| [Deployment Checklist](docs/deployment-checklist.md) | Production deployment steps, environment setup, manual UAT checklist, and rollback plan |

## Quick Status

- **Billing System:** ✅ Verified & production-ready
- **Test Coverage:** 7 test scripts, 100+ assertions, all passing
- **Last Verified:** 2025-04-25

## Key Features Verified

- Session → invoice flow (single & bundled)
- GST calculations (10%)
- Pricing snapshot persistence & audit trail
- Group booking cost splits (PAPL equal-cent)
- Travel time capping
- Sequential invoice numbering
- Database transaction atomicity