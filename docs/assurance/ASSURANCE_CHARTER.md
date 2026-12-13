# QuIntake assurance charter

## Governing objective

Turn QuIntake from a demonstration into a production-grade coordinated legal-aid intake platform backed by evidence, testing, accountable owners, and continuous operational verification.

## Governing thesis

QuIntake does not claim to be the most secure software in existence. It is designed to be engineered, tested, operationally governed, and continuously monitored against a defined security and coordinated-intake assurance standard.

For coordinated legal-aid intake, the intended advantage is not merely storing information. QuIntake coordinates:

- applicant-controlled consent and scoped sharing;
- conflict, eligibility, jurisdiction, capacity, and routing decisions;
- organization-specific refusal boundaries;
- referral receipts and downstream accountability;
- realtime staff work;
- de-identified operational measurement;
- auditability, retention, fallback, and incident response.

The claim becomes defensible only when implementation evidence and independent human approvals satisfy the release gate.

## Non-negotiable boundaries

1. Demo and development environments reject real client PII and use synthetic data only.
2. No coding agent, maintainer, or automated script may fabricate penetration-test findings, external identities, or organizational approvals.
3. Each organization owns its legal, professional-responsibility, privacy, records, accessibility, and operating decisions.
4. Production readiness is a status backed by a hash-pinned evidence package, not a marketing label.
5. Unverified controls remain `PENDING`; they do not silently become `PASS`.

## Required approval owners

The deploying organization designates:

- Technical Owner;
- Security/Privacy Owner;
- Records-Retention Owner;
- Accessibility Owner;
- Legal/Professional-Responsibility Owner;
- Operational Program Owner.

Hosted deployments additionally require QuIntake’s Platform Security and Operations Owner. An organization may require counsel, auditors, funders, or regulators as additional approvers.

## Current status

The repository is pre-production. The current status is:

`PRE_PRODUCTION_PENDING_EXTERNAL_SIGN_OFF`

The status may change only when the assurance gate verifies the required artifacts and authenticated human sign-offs. Passing automated tests alone is not approval.
