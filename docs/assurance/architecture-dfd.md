# QuIntake architecture and data-flow specification

This is the target production architecture. Components marked **planned** do not exist in the current repository yet.

## Trust boundaries

```mermaid
flowchart LR
  A[Applicant or assisted-intake staff] -->|TLS: minimum necessary fields| P[Applicant portal / embed / staff-assisted flow]
  P --> C[Consent and intake API]
  C --> Q{Conflict quarantine}
  Q -->|limited conflict fields| CO[Conflict officer queue]
  Q -->|approved exposure| T[Tenant-scoped application service]
  T --> DB[(PostgreSQL with forced RLS)]
  T --> V[Private encrypted document vault]
  V --> K[KMS / key-management service]
  T --> R[Realtime staff queue]
  R --> S[Authenticated staff workspace]
  T --> X[Policy-controlled referral and CMS connectors]
  X --> E[Receiving organization or CMS]
  T --> AN[De-identified analytics pipeline]
  AN --> M[Admin metrics view]
  T --> AL[Append-only audit ledger]
  AL --> SI[Security monitoring and alerting]
```

## Required boundaries

- Applicant-facing clients never receive database credentials.
- Every request and background job has an authenticated organization context.
- PostgreSQL Row-Level Security is forced on tenant tables; application checks are a second layer.
- Document access is authorized server-side and uses short-lived, session-bound delivery.
- Analytics cannot join directly to applicant identifiers.
- Connectors serialize only fields allowed by the receiving organization’s current policy.
- Audit events are append-only and independently integrity-verifiable.
- KMS and storage credentials are not exposed to browser clients.

## Data-flow obligations

Every production implementation must document:

1. collection purpose and consent version;
2. fields collected and refused;
3. tenant and role authorization decision;
4. conflict-quarantine decision;
5. routing policy version;
6. fields transmitted and recipient;
7. referral receipt identifier;
8. retention disposition;
9. audit event identifier;
10. deletion or crypto-shredding evidence.

The diagram is a target specification, not evidence that the components have already been implemented.
