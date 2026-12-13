# Firebase and QuIntake: the actual comparison

> This document compares QuIntake’s coordination model with Firebase-based coordinated intake. It is not a recommendation to replace Firebase with PostgreSQL or any other database.

## The short answer

Firebase is a technology platform. QuIntake is a coordination protocol and operating model.

They are not direct substitutes.

A legal-aid coalition can keep Firebase and implement QuIntake on top of it. That is likely the strongest adoption strategy because it preserves existing work while adding the interoperability, consent, referral, governance, and portability controls that Firebase does not define by itself.

QuIntake wins only if it makes current Firebase-based intake systems more useful to one another without requiring every organization to abandon its existing platform.

## What Firebase already does well

Firebase is a reasonable choice for a coordinated-intake application when the team values:

- fast development;
- managed hosting and infrastructure;
- realtime listeners;
- offline-capable client behavior;
- authentication and MFA options;
- managed storage;
- serverless functions;
- a familiar Google Cloud operating environment;
- lower initial infrastructure burden.

Those are meaningful advantages. If a coalition already has a functioning Firebase intake system, replacing it merely because QuIntake exists would be a poor adoption strategy.

Firebase can hold applicant intake information, power a queue, authenticate staff, and send data to case-management systems. It can also be configured with access rules, App Check, tenant identifiers, exports, and Google Cloud controls.

But Firebase does not decide the coordinated-intake questions. The application team still has to define:

- what screening means;
- what information each partner may see;
- how consent is scoped;
- what a referral status means;
- how callbacks are owned;
- what happens when a partner is full;
- how conflicts and privilege concerns are handled;
- how a person can reuse information elsewhere;
- how duplicate demand is measured;
- how a coalition exits or replaces the platform.

Those are the areas where QuIntake adds value.

## Firebase alone versus Firebase plus QuIntake

| Concern | Firebase alone | Firebase plus QuIntake |
| --- | --- | --- |
| Realtime queue | Technically available through listeners | Uses a portable event and status contract that another implementation can understand |
| Applicant reuse | Must be designed by the application | Applicant-controlled packet reuse is a core protocol behavior |
| Screening versus intake | Defined by each project | Explicit profiles define minimal screening, deeper intake, documents, and consent scopes |
| Partner autonomy | Possible but custom | Each recipient keeps its own eligibility, conflict, jurisdiction, capacity, and acceptance policies |
| Consent | Can be stored | Bound to recipient, purpose, fields, documents, expiration, revocation, and artifact hash |
| Referrals | Custom records and notifications | Standard states, acknowledgment, callback ownership, retries, escalation, and receipts |
| Existing systems | Custom integration work | Versioned adapters and a portable handoff contract |
| Cross-organization visibility | Application-specific rules | Minimum necessary routing data with tenant and matter isolation |
| Analytics | Possible, but duplicate counting and PII risk must be solved separately | De-identified aggregate model, suppression rules, and explicit reporting semantics |
| Portability | Firebase exports are available, but the application schema remains vendor-specific | Protocol packets and status events remain understandable outside Firebase |
| Governance | Mostly outside the software | Policy profiles, shared glossary, decision register, appeals, and change history become first-class |
| Cost and speed | Strongest at the beginning | More design and implementation work, but less repeated custom coordination work across partners |

## Why QuIntake can win

QuIntake wins if the problem is larger than “where do we store the form?”

It wins by providing the missing coordination layer:

### 1. It lets Firebase remain useful

A Firebase-based organization can keep its current database and interface. It can add:

- a QuIntake packet exporter;
- a QuIntake recipient connector;
- consent receipts;
- status-event publishing;
- callback and acknowledgment states;
- a QuIntake-compatible queue;
- privacy-safe reporting;
- an applicant-controlled reuse flow.

This makes QuIntake an adoption bridge instead of a migration demand.

### 2. It gives different organizations a common language

One organization may call a matter “screened,” another may call it “referred,” and a third may call it “accepted.” QuIntake requires each status to have a defined meaning, owner, next action, and timestamp.

That shared vocabulary is more important than choosing Firebase or PostgreSQL.

### 3. It separates coordination from legal judgment

Firebase can store a field called “eligible.” QuIntake requires the implementation to say:

- who made that determination;
- under which policy version;
- for which organization;
- based on which information;
- whether it is preliminary or final;
- what remains unresolved;
- how the applicant can correct or challenge it.

That is a substantive safety improvement, not merely a database preference.

### 4. It reduces the incentive to create one giant shared database

The applicant can carry a reusable packet. Each organization can receive only the information it needs. The shared coordination layer can contain routing and receipt information without becoming a permanent warehouse of every narrative and document.

### 5. It makes referrals accountable

A realtime Firebase queue can show that a record exists. QuIntake adds the operational contract:

- received;
- acknowledged;
- assigned;
- callback due;
- more information requested;
- referred;
- accepted for screening;
- unable to assist;
- alternate resource provided;
- closed;
- revoked or withdrawn.

The important improvement is not the queue technology. It is the shared meaning and accountability around the queue.

### 6. It makes aggregate learning portable

A Firebase project can produce dashboards, but a coalition still needs agreement about what counts as a submission, transfer, placement, unmet need, capacity event, or duplicate.

QuIntake defines those reporting concepts and requires privacy protections such as suppression of small groups and exclusion of applicant-level details.

### 7. It creates an exit strategy

A coalition should be able to replace Firebase, move to PostgreSQL, self-host, or use another provider without losing the meaning of its packets, statuses, receipts, or referral history.

That is one of QuIntake’s strongest arguments.

## The mitigating factors against QuIntake

QuIntake is not automatically superior.

It introduces:

- another protocol to implement;
- governance work;
- versioning and compatibility obligations;
- adapter development;
- more careful consent and audit modeling;
- additional testing;
- coalition coordination;
- a need to define policy profiles.

If the project is a single organization, a simple intake form, and no cross-organization handoff, Firebase may be the better answer.

If the project is a coalition of independent organizations coordinating referrals, QuIntake’s additional structure is the point—not unnecessary overhead.

## The recommended path

Do not ask the legal-aid community to choose between Firebase and QuIntake.

Use this sequence:

1. Keep the current Firebase implementation where it works.
2. Define the QuIntake packet, consent, status, receipt, and event contracts.
3. Build a Firebase adapter that exports and receives those contracts.
4. Add the realtime queue contract without changing the existing staff workflow immediately.
5. Add recipient-bound sharing and applicant-controlled reuse.
6. Add adapters for each organization’s case-management system.
7. Add a separate de-identified reporting projection.
8. Pilot with synthetic data and one or two partner organizations.
9. Measure delivery failures, callback completion, duplicate demand, time to acknowledgment, and unmet need.
10. Let each organization decide whether to keep its current Firebase implementation, use another existing system, self-host, or use a hosted QuIntake service.

## Verdict

Firebase is probably the fastest way for a current legal-aid group to operate its intake application.

QuIntake is the stronger answer to the network problem because it defines what an implementation platform—including Firebase—does not:

- how independent organizations coordinate;
- how applicants control reuse;
- how minimal disclosure works;
- how referrals remain accountable;
- how partner autonomy is preserved;
- how existing systems interoperate;
- how aggregate demand is measured without exposing people;
- how the coalition can change vendors later.

The best answer is therefore not “replace Firebase with QuIntake.”

It is:

> Keep Firebase where it is useful. Make it QuIntake-compatible. Let QuIntake become the portable coordination contract above the database.

That is the version of QuIntake most likely to win adoption in the legal-aid world.
