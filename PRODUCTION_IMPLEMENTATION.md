# QuIntake production implementation guide

This guide is for an organization that wants to implement QuIntake for real client or applicant information. It is an implementation and governance checklist, not legal advice. The organization remains responsible for its professional duties, privacy obligations, security program, records policy, accessibility duties, contracting, and jurisdiction-specific requirements.

Do not put real client data into the repository demo. The demo is a reference for interaction and packet shape only.

## 1. Establish the accountable owner

Before writing an adapter, name:

- a product owner with authority to stop a release;
- a security/privacy owner;
- a legal-services or professional-responsibility owner;
- an accessibility and language-access owner;
- an operations owner for intake, referrals, and incident response;
- a records owner for retention, deletion, legal holds, and export.

Record the organization’s service area, client populations, intake channels, systems of record, subprocessors, data residency requirements, and the exact QuIntake version/profile being implemented.

Create a written decision register. Every policy choice should identify its owner, effective date, scope, review date, and compatibility impact.

## 2. Define the deployment boundary

Use a server-side deployment for real data. The browser may collect and display information, but it must not be the system of record or the location of long-lived secrets.

A production topology should separate:

1. a QuIntake-hosted organization portal, self-hosted portal, existing-portal integration, or staff-assisted intake surface with no client data in URLs, analytics payloads, or browser logs;
2. an authenticated intake service;
3. encrypted object storage for documents;
4. a structured database for the minimum metadata needed to operate;
5. a key-management service or hardware-backed key store;
6. an asynchronous delivery/receipt service;
7. an immutable or tamper-evident audit store;
8. an administrative plane with separate privileged access;
9. monitoring, alerting, backups, and tested recovery.

Use separate development, staging, and production accounts, keys, databases, buckets, queues, and domains. Production data must never be copied into lower environments.

## 3. Model data and minimize it

Define a versioned schema for:

- applicant and contact data;
- matter summary and requested help;
- jurisdiction and reported dates;
- language, communication, and accommodation needs;
- document metadata and content;
- consent scope, recipient, purpose, expiration, and revocation;
- referral status and acknowledgment;
- provenance and source timestamps;
- issue, review, and audit records.

Classify every field by sensitivity and purpose. Collect the minimum needed for the stated purpose. Keep applicant-reported facts distinct from organization-generated assessments, legal analysis, eligibility results, and staff notes.

Never infer or silently overwrite:

- a legal deadline from an upload timestamp;
- a legal conclusion from a category or score;
- a conflict clearance from a name match;
- eligibility from an intake signal;
- representation from a referral or acknowledgment;
- consent from continued browser use.

Preserve the original submitted value, the normalized display value, who changed it, why it changed, and when it changed.

## 4. Implement identity, access, and tenant isolation

Require an identity design appropriate to the workflow. At minimum:

- use a reputable identity provider or carefully reviewed passwordless flow;
- require phishing-resistant MFA for staff and administrators;
- use short-lived sessions, secure cookies, CSRF protection, and safe session revocation;
- separate applicant, intake staff, reviewer, supervisor, administrator, auditor, and integration roles;
- enforce authorization on every server request, object, document, and export;
- use tenant and matter-level isolation in the data layer, not only in the UI;
- default to deny and log authorization failures without exposing sensitive details;
- require step-up authentication for downloads, sharing, deletion, exports, and administrative changes;
- review access regularly and immediately remove departed users.

Do not put access tokens, API keys, private document URLs, or sensitive matter data in client-side source, local storage, query strings, referrers, crash reports, or ordinary analytics.

## 5. Protect data in transit and at rest

Use current TLS with certificate management and secure headers. Encrypt structured data, document content, backups, logs containing sensitive material, and message payloads at rest.

Use envelope encryption with keys managed outside the application database. Define rotation, revocation, backup, recovery, and separation-of-duty procedures. Prefer per-tenant or per-matter data-encryption keys when operationally feasible.

For every exchange, bind the encrypted payload to:

- protocol version and profile;
- sender and intended recipient;
- purpose and disclosure scope;
- matter or referral identifier;
- creation time, expiration, and nonce;
- integrity-protected content hash;
- replay protection and unique message identifier.

Do not treat a hash as confidentiality. Do not treat encryption as authorization.

## 6. Implement consent and controlled sharing

Present consent in plain language before disclosure. The user must be able to see:

- who will receive the information;
- why it is needed;
- which fields and documents are included;
- how long the authorization lasts;
- what is not included;
- how to revoke or correct information;
- that a referral is not acceptance or representation;
- how to get human help or report an access problem.

Record a signed or otherwise defensible consent receipt containing the authorized scope, recipient, purpose, version, timestamp, identity or session assurance, presentation language, and the exact artifact hash.

Make revocation stateful. A production recipient must check revocation before opening or acting on a packet where the profile requires it. Define what revocation can stop, what has already been copied or legally retained, and how the applicant is notified.

Keep consent, staff authorization, system provenance, document authentication, and legal execution separate. One signature must not be reused to imply all of them.

## 7. Build the receiving-organization policy layer

QuIntake carries information; the receiving organization makes decisions. Implement explicit, versioned policy profiles for:

- service area and jurisdiction;
- conflicts screening;
- eligibility and priority;
- emergency and safety escalation;
- language and disability access;
- document requirements;
- referral capacity and waitlist behavior;
- retention and deletion;
- staff review and supervisory approval.

Return machine-readable outcomes with human-readable explanations, such as:

- received;
- needs human review;
- more information requested;
- referred;
- accepted for further screening;
- unable to assist;
- expired;
- revoked;
- rejected as incompatible.

Never expose an automated outcome as a legal judgment. Provide a correction path and a way to contact a person.

## 8. Secure documents and integrations

Treat every uploaded file as hostile input.

- Validate size, type, and content independently of the filename and MIME header.
- Malware-scan and quarantine before staff access.
- Store original bytes immutably when required, plus a safe preview.
- Prevent active content, macro execution, path traversal, and server-side request forgery.
- Use short-lived, scoped download URLs and watermark or log sensitive exports where policy requires.
- Keep document metadata separate from content permissions.
- Require explicit inclusion for every document in a handoff.
- Verify signatures, hashes, and protocol versions on receipt.
- Make retries idempotent and reject replays.
- Use allowlisted outbound integrations with timeouts, rate limits, and circuit breakers.
- Contractually review every vendor that can access client information.

## 9. Make the service accessible and humane

Test the complete workflow with keyboard-only navigation, screen readers, zoom, reduced motion, high contrast, mobile layouts, and slow connections. Follow WCAG 2.2 AA as a baseline where applicable.

Provide plain-language explanations, translated interfaces where promised, interpreter workflows, accessible document alternatives, and non-digital intake paths. Do not make a person prove a disability or understand legal jargon to request an accommodation.

Design for incomplete information and distress. Save drafts safely, explain what is required, show what will happen next, and provide immediate safety/emergency guidance appropriate to the organization’s service area without presenting the application as emergency response.

## 10. Logging, privacy, and retention

Log security and workflow events, not raw client narratives. A useful audit event identifies actor, role, action, object, purpose, policy version, result, timestamp, request correlation ID, and artifact hash.

Protect logs from alteration and restrict their audience. Redact tokens, credentials, document contents, and unnecessary personal data. Define retention separately for:

- drafts;
- submitted records;
- documents;
- consent receipts;
- referral receipts;
- security logs;
- backups;
- legal holds;
- denied or abandoned applications.

Implement deletion and export workflows that respect legal holds and explain exceptions. Test backup restore and deletion propagation. Do not promise deletion from systems that cannot reliably perform it.

## 11. Incident response and continuity

Before launch, maintain playbooks for:

- credential or key compromise;
- unauthorized matter access;
- lost or misdirected referral;
- malicious document upload;
- unavailable intake or delivery;
- corrupted or stale policy profile;
- consent or revocation failure;
- accessibility outage;
- vendor breach.

Define notification, containment, evidence preservation, client communication, regulator/insurer/law-firm escalation, and recovery responsibilities. Run tabletop exercises. Maintain an offline or human fallback so a technology failure does not silently terminate an urgent help pathway.

## 12. Testing and release gates

Require automated tests plus independent review. At minimum test:

- schema validation and version negotiation;
- authorization and cross-tenant access;
- consent scope and revocation;
- encryption and key rotation;
- replay, duplicate, and out-of-order delivery;
- malformed and malicious files;
- audit integrity;
- retention, deletion, export, and legal holds;
- accessibility and localization;
- outage, retry, backup, and restore behavior;
- human-readable and machine-readable status consistency.

A release is not production-ready until a qualified reviewer can trace every consequential field from source to packet, verify the recipient and consent scope, reproduce the audit receipt, inspect the exact artifact, and see unresolved issues without relying on prose.

## 13. Operational launch checklist

Before accepting real client data, obtain written sign-off for:

- [ ] threat model and data-flow diagram;
- [ ] privacy/security review and vendor contracts;
- [ ] jurisdiction, professional-responsibility, and records review;
- [ ] accessibility and language-access acceptance;
- [ ] identity, role, and tenant-isolation tests;
- [ ] encryption, secrets, backup, restore, and key-rotation tests;
- [ ] consent, revocation, correction, and export tests;
- [ ] malware scanning and document handling;
- [ ] incident response and continuity exercise;
- [ ] monitoring, alerting, and on-call coverage;
- [ ] retention/deletion schedule and legal-hold behavior;
- [ ] staff training and human escalation paths;
- [ ] pilot with synthetic data or approved test matters;
- [ ] rollback plan and release owner.

Only after these gates pass should the organization enable production intake. Start with a bounded pilot, monitor false accepts and false blocks, collect feedback from applicants and staff, and publish the exact QuIntake version/profile supported.


## 14. Realtime queue and privacy-safe administrator analytics

The receiver queue is an operational requirement, not a convenience. Use an authenticated SSE or WebSocket stream so authorized staff see new submissions and status changes without refreshing. Define connection state, reconnect behavior, cursor recovery, deduplication, authorization, and transactional event delivery. See [REALTIME_QUEUE.md](REALTIME_QUEUE.md).

Provide a separate administrator metrics service. It should query a reporting model or privacy-safe aggregate tables rather than the applicant table. Recommended measures include submission volume, queue age buckets, status counts, delivery failures, time-to-acknowledge buckets, language/access demand, and broad service-area counts.

The reporting layer must:

- exclude names, contact details, narratives, documents, matter IDs, exact addresses, exact timestamps, and free-text fields;
- apply a minimum-group threshold before data reaches the dashboard or export;
- suppress or combine rare categories and short time windows;
- show the reporting period, filters, suppression rule, and “contains no applicant-level records” on screen and in every export;
- support print and JSON/CSV export without granting access to underlying matters;
- log report generation and administrator access without copying the report’s sensitive source data into logs;
- be tested against small populations and combinations that could re-identify a person.

A printable or exported report is not safe merely because it has no name column. Test combinations of date, location, language, service area, urgency, and status before releasing it.
