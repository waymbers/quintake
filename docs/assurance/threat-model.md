# QuIntake threat model

The threat model covers the client-to-organization exchange, coordinated referral network, staff workspace, administrative analytics, integrations, and operations.

## Security objectives

- confidentiality: only authorized people and systems see the minimum necessary information;
- integrity: intake, consent, routing, referral, policy, and audit records cannot be silently changed;
- availability: applicants and staff have a safe degraded path when services fail;
- accountability: every sensitive action has an attributable, reviewable record;
- privacy: collection, sharing, analytics, retention, and deletion follow organization-approved rules;
- safety: notifications and referrals do not create avoidable danger for applicants.

## Risk treatment

Each threat in [`threat-register.yaml`](threat-register.yaml) must have preventive controls, detective controls, executable verification tests, an owner, and an explicit residual-risk decision.

The default residual-risk decision is `UNAPPROVED_DEFAULT`. It becomes approved only through the authenticated organizational risk-acceptance workflow.

## Required test families

- endpoint authentication and authorization;
- cross-tenant isolation, including jobs, caches, search, realtime channels, and documents;
- malicious uploads and content handling;
- credential, session, MFA, and recovery abuse;
- referral signature, replay, consent, and destination checks;
- export controls and analytics re-identification;
- rate limits and denial-of-service resistance;
- backup restoration and audit-chain integrity;
- connector failure, retry, circuit-breaker, and dead-letter behavior.

A threat model is not a penetration test. External testing remains a separate required approval artifact.
