# Build a working QuIntake service for an organization

This is the plain-language implementation path. It explains what to build, who owns each decision, and how to know it is safe to go live. It is written for legal-aid organizations, clinics, referral networks, public-interest programs, and service providers that may not have a large engineering team.

The repository’s `demo/` folder is only a teaching demo. Do not connect it to real data. A working service is a separate server-side application built from the protocol and the production controls in [PRODUCTION_IMPLEMENTATION.md](PRODUCTION_IMPLEMENTATION.md).

## What you are building

Think of QuIntake as a secure front desk and handoff system:

1. A person tells an organization what help they need.
2. The person sees what information will be shared and approves it.
3. Staff review the request using the organization’s own rules.
4. The organization can ask for more information, refer the person, accept the matter for further screening, or explain that it cannot help.
5. Every important action leaves a record that can be reviewed later.

QuIntake does not replace a lawyer, intake worker, conflicts check, eligibility decision, emergency service, docket system, or case-management system.

## The simplest production shape

You need these parts:

- **Applicant website:** the accessible form a person uses.
- **Staff workspace:** the secure screen where authorized staff review and route requests.
- **Application server:** the only place that applies business rules and talks to the database.
- **Database:** stores the smallest useful set of structured information.
- **Private document storage:** stores uploaded files separately from ordinary records.
- **Identity system:** signs staff in and controls their permissions.
- **Key manager:** protects encryption keys and secrets.
- **Audit log:** records who did what, when, and why.
- **Notification service:** sends safe, non-sensitive notices.
- **Monitoring and backups:** tells the team when something fails and helps restore service.

Use a managed provider where your organization has a contract and a security review. The exact cloud vendor matters less than the controls. Keep development, testing, and production completely separate.

## Step 1 — Decide how your organization works

Hold a short working session with intake staff, supervisors, a privacy/security owner, an accessibility or language-access owner, and records staff.

Write down:

- What kinds of matters you accept.
- Where you can serve people.
- What makes a request urgent.
- What requires an immediate human call.
- What information you need before a conflict check.
- What information you need before an eligibility decision.
- Which languages and accommodations you support.
- How long you keep drafts, referrals, documents, and audit records.
- What happens when you are full or cannot help.
- Who can see applicant information.
- Who can approve a policy change.
- How a person can correct information or withdraw a referral.

If the organization cannot answer these questions, the software is not ready to make those decisions for it.

## Step 2 — Choose a real deployment

Select:

- a hosting account with an agreement appropriate for sensitive legal-services data;
- a managed relational database;
- private encrypted file storage;
- an identity provider with MFA and administrative controls;
- a secrets/key-management service;
- an email or SMS provider that will not receive sensitive content;
- an error-monitoring service configured to remove sensitive values;
- a backup and recovery service.

Use a written data-flow diagram. Draw every place information travels, including vendors, backups, logs, exports, support tools, and staff laptops. Remove any flow that is not necessary.

Never use the demo’s browser storage, sample download, public URLs, or client-side JavaScript as the production storage design.

## Step 3 — Choose how applicants enter\n\nThe organization does not need to build a separate public website. Choose one of these delivery models:\n\n- QuIntake hosts a branded portal configured for the organization.\n- The organization self-hosts the QuIntake server and portal.\n- The organization keeps its existing portal and connects it through an API or embedded intake component.\n- Staff use the same intake workflow with an applicant by phone, in person, or with an interpreter.\n\nAll four models use the same consent, queue, audit, and privacy controls. A hosted portal should be tenant-isolated and configurable by organization administrators; it must not expose one organization’s branding, policies, staff, or applicants to another.\n\n## Step 4 — Configure the applicant intake experience

Create an accessible, mobile-friendly website with:

- a clear explanation of what the service can and cannot do;
- a language selector and a way to request an interpreter or accommodation;
- plain-language questions about the person’s need;
- location, important reported dates, and preferred contact method;
- a way to describe safety or urgency without forcing a legal conclusion;
- optional document upload with clear file instructions;
- a review screen showing exactly what will be shared;
- consent that names the recipient and purpose;
- a receipt and next-step explanation;
- a human contact path and a non-digital alternative.

Do not ask people to diagnose their legal problem. Let them describe what happened. Keep required questions short and explain why each one is needed.

The page must not put names, case details, tokens, or documents in URLs, analytics events, browser history, or third-party tracking tools.

## Step 5 — Build the staff workspace

Give staff a queue with:

- new requests;
- urgent review;
- needs more information;
- conflict review;
- eligibility review;
- referred;
- accepted for further screening;
- unable to assist;
- closed, expired, revoked, or withdrawn.

Each request should show the source information, consent scope, received time, reported dates, access needs, documents, and unresolved questions. Keep staff notes and legal analysis in a separate restricted area from the applicant’s original words.

The system must make staff confirm, rather than assume:

- jurisdiction;
- conflicts;
- eligibility;
- capacity;
- exact deadlines;
- whether a person has representation;
- whether the organization is accepting the matter.

A status called “received” must never look like “accepted.”

## Step 6 — Build the server and database

Use a server-side API. Validate every request on the server even when the browser has already validated it.

At minimum, create records for:

- organization and policy profile;
- applicant identity or pseudonymous contact record;
- matter/intake request;
- source statements and reported dates;
- consent receipt and sharing scope;
- document metadata and private-storage reference;
- staff review tasks;
- referral and acknowledgment;
- status history;
- revocation/correction request;
- audit event.

For every record, store its schema/profile version. Keep original source values. Record who changed a value, the reason, and the time. Use database constraints and transactions so a referral cannot claim success when the audit receipt was not written.

## Step 7 — Protect access

Create separate roles for applicants, intake workers, reviewers, supervisors, administrators, auditors, and integrations.

Require:

- MFA for staff and administrators;
- short-lived sessions and secure cookies;
- server-side authorization on every record and document;
- tenant/matter isolation in database queries;
- re-authentication for exports, sharing, deletion, and policy changes;
- regular access reviews;
- immediate removal of departed users;
- no secrets in source code or browser code.

Test with two fake organizations and two fake matters. Prove that each account can see only what it should. Treat a failed authorization test as a release blocker.

## Step 8 — Encrypt and handle documents safely

Encrypt data in transit and at rest. Keep keys in a key-management service, not in the database or repository. Define rotation, recovery, and revocation.

For uploads:

1. Accept only the file types and sizes you need.
2. Store the original in private quarantine storage.
3. Scan it for malware.
4. Create a safe preview if needed.
5. Let only authorized staff open it.
6. Give downloads short-lived, scoped links.
7. Log access without putting document contents in logs.
8. Include a file only when the applicant selected it for that purpose.
9. Bind the packet to a content hash and protocol version.
10. Make retries safe and reject replayed packets.

Do not execute uploaded files, macros, active content, or embedded links.

## Step 9 — Implement consent and referral

Before submission, show:

- recipient;
- purpose;
- selected information and files;
- expiration;
- what will not be shared;
- how to revoke or correct;
- the fact that referral is not acceptance or representation;
- what happens next.

Save a consent receipt with the exact scope and artifact hash. When the person revokes, update the referral state and prevent future access where technically possible. Explain what the organization must retain because of law, policy, or a legal hold.

A referral should move through explicit states such as:

`draft → submitted → received → human_review → more_information → referred → acknowledged → accepted_for_screening → closed`

The organization can add states, but it must define them in plain language and machine-readable form.

## Step 10 — Connect existing systems carefully

Start with one controlled integration. Use an allowlist, scoped credentials, timeouts, retries, idempotency keys, and a manual fallback.

Do not copy all QuIntake information into every connected system. Send only what that system needs. Record what was sent, to whom, under which consent, and whether delivery was acknowledged.

If the receiving system is unavailable, keep the request visible to staff. Never mark a referral complete just because a network call returned.

## Step 11 — Operate it like a service

Assign an on-call owner. Create alerts for:

- failed logins and suspicious access;
- cross-tenant authorization failures;
- malware detections;
- failed deliveries and repeated retries;
- consent/revocation errors;
- unavailable dependencies;
- backup failures;
- unusual exports or downloads;
- accessibility or language-service failures.

Create human playbooks for urgent safety concerns, outages, misdirected referrals, compromised accounts, lost keys, vendor incidents, and incorrect eligibility or conflict outcomes.

Run a tabletop incident exercise before launch. Keep a human or paper/phone fallback for people who cannot use the website.

## Step 12 — Test with fake people first

Use synthetic data only until the release gates pass. Test:

- normal intake and referral;
- incomplete answers;
- urgent and safety-related descriptions;
- different languages and accommodations;
- large, malformed, and malicious files;
- revoked consent;
- correction requests;
- duplicate submissions and retries;
- staff role boundaries;
- two organizations that must not see each other’s matters;
- database outage, storage outage, email outage, and restore;
- deletion, retention, and legal holds;
- keyboard, screen reader, zoom, mobile, and slow connection;
- plain-language content with real staff and community testers.

Have an independent reviewer try to obtain a matter they should not see and try to export a revoked packet. Both attempts must fail.

## Step 13 — Launch in stages

Use this order:

1. Build with fake data.
2. Run security, privacy, accessibility, and professional-responsibility review.
3. Pilot with a small staff group.
4. Accept only low-risk test matters with explicit supervision.
5. Compare system outcomes with the organization’s existing process.
6. Fix false blocks, false passes, confusing notices, and missing human escalation.
7. Expand only after written approval from the accountable owners.
8. Review the service at a fixed interval and after every policy or protocol change.

A service is ready for real use only when the organization can explain the system to an applicant, recover it after an outage, prove who accessed a matter, honor consent and revocation, complete a deletion or legal hold, and continue serving people when the software is unavailable.

## Final launch sign-off

Do not enable real client data until every item is signed:

- [ ] accountable owners and escalation contacts named;
- [ ] data-flow and threat-model review completed;
- [ ] vendor agreements and privacy notices approved;
- [ ] identity, MFA, roles, and tenant isolation tested;
- [ ] encryption, key rotation, backups, and restore tested;
- [ ] consent, revocation, correction, and export tested;
- [ ] document scanning and private downloads tested;
- [ ] retention, deletion, and legal-hold behavior approved;
- [ ] accessibility and language-access testing completed;
- [ ] incident response and human fallback rehearsed;
- [ ] staff training completed;
- [ ] synthetic-data pilot accepted;
- [ ] rollback plan and on-call coverage confirmed;
- [ ] exact QuIntake version/profile recorded.

This is the point where a legal-aid organization can decide whether to activate production—not when the demo happens to work in a browser.


## Realtime receiver queue and administrator metrics

A working organization service must have a receiver queue that updates without a manual page refresh. Use the rules in [REALTIME_QUEUE.md](REALTIME_QUEUE.md). In simple terms, staff should see a new submission arrive, see its status, claim it, and see another staff member’s status change immediately. The server must authenticate the connection and send only the minimum routing information that staff are allowed to see.

Administrators also need to understand whether the service is working without reading client records. Build a separate administrator report that uses aggregate counts only: total submissions, status counts, response times in broad buckets, delivery failures, language/access requests, and broad service-area counts. Do not export names, matter IDs, narratives, documents, exact timestamps, exact locations, or staff-level activity unless a separately approved report requires it.

Use a minimum-group threshold. Suppress or combine any group smaller than the organization’s re-identification threshold, such as fewer than three records, and show that suppression occurred. Apply the threshold before export, printing, dashboards, and API responses. Treat small rural areas, rare languages, urgent categories, and short reporting periods as possible identifiers.

Make reports printable and exportable as CSV or JSON, but put a visible header on every report: reporting period, organization, filter scope, generated time, “contains no applicant-level records,” and suppression rule. Log that a report was generated without logging its client data. Give administrators access to metrics, not automatic access to intake narratives.
