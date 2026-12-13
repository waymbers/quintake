# Baseline repository audit

Audit date: 2026-12-13  
Repository: `waymbers/quintake`  
Branch inspected: `main`

## Inventory

The repository currently contains:

- project and legal-intake documentation;
- a browser-only `demo/` with fictional, local data;
- PowerShell and POSIX setup bootstrap scripts;
- implementation guidance for organizations, realtime queues, coordinated-intake alignment, and production operations.

## Present

- Demo separation at `demo/`;
- documentation describing hosted, self-hosted, integrated, and staff-assisted delivery;
- setup scripts that prepare a deployment workspace without granting production approval;
- explicit warnings against entering real client data into the demo;
- pageview badge referenced only from README;
- coordinated-intake requirements and organization-owned policy boundaries.

## Not present

The repository does not yet contain a production application stack. Specifically, the audit found no implemented:

- server-side API;
- PostgreSQL schema or Row-Level Security policies;
- identity provider, MFA, session, or recovery implementation;
- encrypted object-storage adapter or KMS integration;
- background worker or realtime server;
- organization policy engine;
- consent, revocation, correction, or cryptographic receipt service;
- connector framework;
- audit ledger;
- analytics pipeline;
- CI security workflow;
- executable backup/restore drill;
- incident-response drill harness;
- assurance-status CLI or hash-pinned approval manifest;
- external penetration-test evidence;
- human organizational approvals.

## Honest baseline conclusion

The repository is an architecture and implementation plan with a quarantined teaching demo, not yet a deployable production system. The next implementation work must create the production stack and its verification evidence while preserving the demo as synthetic-data-only.

Until that work and the required external approvals are complete, the valid status is:

`PRE_PRODUCTION_PENDING_EXTERNAL_SIGN_OFF`

## Baseline risks

| Risk | Impact | Required response |
| --- | --- | --- |
| No production API or authorization layer | Client data cannot yet be safely processed | Build and test server-side enforcement |
| No tenant-isolated database | Cross-organization access cannot yet be prevented | Implement PostgreSQL RLS plus application context checks |
| No independent security review | Security claims are unverified | Commission an external penetration test |
| No operational evidence | Recovery and incident claims are unproven | Run restore and incident drills |
| No owner approvals | Organizational accountability is absent | Configure and record six designated owner approvals |
