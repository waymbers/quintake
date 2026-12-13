# QuIntake and the coordinated-intake mission

This document maps the coordinated-intake concerns in the December 4, 2026 email thread to QuIntake design commitments. The thread included the shared notes from the coordinated-intake group, including JustOC, Maryland, Texas, East Boston, and a national access-to-justice network.

The central conclusion is:

> Coordinated intake is not primarily a form or database problem. It is a shared-screening, partner-autonomy, referral-accountability, capacity, governance, and trust problem.

QuIntake should therefore be a protocol and service layer that lets organizations coordinate without forcing them into one shared case-management system, one vendor, one intake policy, or one central warehouse of every applicant’s information.

## What the group is trying to accomplish

The thread describes a coordinated-intake mission with these goals:

- create a shared front door;
- ask only the questions needed to route a person;
- avoid making someone repeat the same story to multiple organizations;
- let each partner keep its own intake and acceptance discretion;
- send useful records into each partner’s existing case-management system;
- track transfers, callbacks, assignments, and outcomes;
- see real demand without counting the same person five times;
- identify geographic and service gaps;
- treat capacity as useful system information rather than a hidden failure;
- make sure a person who cannot be placed still leaves with useful legal information or self-help resources;
- develop shared language and shared ownership;
- bring staff and community partners into design;
- make collaboration fundable and operationally sustainable.

That is exactly the problem space QuIntake should serve.

## Pain-point map

| Coordinated-intake concern | QuIntake answer |
| --- | --- |
| Which technology should the coalition choose? | Vendor-neutral protocol, self-hosted or QuIntake-hosted deployment, existing-portal integration, embeddable flow, portable packet, documented exit/export path. |
| Is a shared database required? | No. Use minimum necessary routing information in the shared layer; each organization receives only its authorized packet and keeps its own records. |
| Should the hub see the whole intake? | No. Start with a screening disclosure profile. Additional information and documents require a separate purpose and consent scope. |
| How do conflicts and privilege concerns work? | Keep the shared hub walled off from an organization’s ordinary intake. Versioned conflict/pre-screening policy, least disclosure, recipient/purpose binding, audit receipt, organization review, and written inter-organization agreements. |
| Can every partner keep its own acceptance rules? | Yes. Each organization owns its eligibility, jurisdiction, conflicts, capacity, service level, retention, and acceptance policy profile. |
| How do referrals and callbacks stay visible? | A shared referral state machine, named owner, due/next-action time, callback task, acknowledgment, retry, escalation, and applicant-visible status. |
| How does a person avoid repeating the story? | An applicant-controlled packet can be reused with a new recipient and purpose. The person reviews the exact disclosure each time. |
| How does the system connect to existing case-management systems? | Versioned adapters, idempotent delivery, field mapping, delivery receipts, retry/outbox behavior, and a manual fallback. |
| How do we know whether the system works? | Realtime queue plus privacy-safe aggregate metrics: volume, queue age, placement, transfer, callback, capacity, delivery failures, and unmet-need categories. |
| How do we avoid counting one person five times? | Use an applicant-controlled reusable packet and a consented, purpose-limited correlation method. Never require a universal identity or expose a cross-network identity graph. |
| How do we discover gaps? | Aggregate reporting by broad geography, legal need, urgency, language/access demand, and outcome, with suppression for small groups. |
| How do partners build trust? | Coalition glossary, policy profiles, decision register, visible status definitions, shared audit rules, co-design workflow, pilot, and independent review. |
| How do we include small organizations and complex organizations? | A small organization can use a hosted portal or staff-assisted intake. A complex organization can self-host, integrate its portal, apply detailed policies, and control its own case-management adapter. |
| How do community justice workers fit? | Staff-assisted intake is a first-class entry mode with a role-limited workflow, interpreter/accessibility support, and explicit applicant review before sharing. |
| How do people get help when no partner can accept them? | A required fallback outcome: legal information, self-help resources, emergency guidance where appropriate, alternate referral, callback plan, or human explanation. “Unable to place” cannot be a dead end. |
| How can the coalition tell the story to funders and officials? | Printable/exportable de-identified reports with reporting period, suppression rules, methodology, unmet-need counts, capacity signals, and limitations. |

## Questions QuIntake should answer before a coalition asks

### Who owns the applicant’s information?

The applicant controls the reusable packet and every disclosure decision. Each receiving organization becomes responsible for the copy it receives under its own policies and obligations. The coordination layer should not become an unbounded owner of every document and narrative.

### Can partners see each other’s applicants?

Only when a defined policy and consent scope allow it. The default is organization and matter isolation. Shared queue views should expose the minimum routing data needed to coordinate—not full narratives, documents, or private staff notes.

### Does a referral create representation?

No. The protocol distinguishes submitted, received, human review, more information requested, referred, acknowledged, accepted for screening, accepted for representation, unable to assist, revoked, expired, withdrawn, and closed. Every organization defines its own meanings and communicates them plainly.

### Who decides eligibility and conflicts?

The receiving organization. QuIntake can carry the questions, evidence, policy version, and review tasks, but it must never turn a routing signal into a legal conclusion or a conflict clearance.

### What happens when an organization is full?

Capacity is an explicit state, not a silent failure. The organization can return capacity-limited, waitlisted, alternate-referral, information-only, or self-help outcomes with a next action and human escalation path.

### What happens when a referral is ignored?

The queue requires acknowledgment, callback ownership, due times, reminders, retry rules, escalation, and an audit trail. The applicant can see whether a packet was sent, received, acknowledged, or still awaiting action without being told that acceptance occurred.

### Is QuIntake another vendor lock-in decision?

It should not be. The protocol must support self-hosting, QuIntake-hosted portals, existing-portal integrations, export, version negotiation, and replacement of the service without making the applicant’s information unusable.

### Is this just Firebase in another form?

No architectural assumption should be mandatory. A coalition may choose managed cloud services, self-hosting, or a hybrid. The protocol defines data minimization, consent, delivery, audit, and interoperability requirements; it does not require one database or vendor.

### How are staff brought along?

Staff must be design participants, not only end users. Start with a shared glossary, role-based workshops, synthetic-data pilots, queue simulations, and review of false positives/false blocks. The organization’s staff should be able to change policy profiles without changing application code for every routine policy change.

### How do we fund and govern it?

The technology should support a fiscal host or shared operator without making that operator the decision-maker for every partner. Contracts and governance should define data roles, costs, service levels, security duties, change approval, exit, dispute resolution, and who can pause a harmful workflow.

### How do we support applicants who cannot use a portal?

Phone, in-person, interpreter-supported, community-worker, paper-assisted, and staff-entered workflows are part of the same protocol. The applicant still reviews the proposed disclosure and can correct or withdraw it where possible.

## Design commitments to add to every implementation

A coalition implementation should not launch unless it has:

1. A shared glossary for screening, intake, received, referred, accepted, unable to assist, closed, and withdrawn.
2. A data-sharing agreement and a separate policy profile for each participating organization.
3. A minimal screening profile and separate scopes for deeper intake and documents.
4. A realtime receiver queue with acknowledgment and callback ownership.
5. A fallback path so an unplaced person receives useful next steps.
6. A portable applicant-controlled packet and a clear export/exit plan.
7. Case-management adapters with retries, receipts, and manual fallback.
8. De-identified metrics with suppression, methodology, and printable exports.
9. A conflict/privacy/privilege review that treats the shared hub as its own boundary.
10. Staff, community, accessibility, and language-access participation in design and testing.
11. A change and appeals process for policy, routing, eligibility, and data-use decisions.
12. A bounded pilot using synthetic or approved test matters before production data.

## What QuIntake solves and what it cannot solve alone

QuIntake can make coordination technically possible and operationally visible. It can reduce repeated intake, minimize disclosure, preserve partner autonomy, track handoffs, expose capacity and gaps, support integrations, and produce trustworthy aggregate evidence.

It cannot, by itself:

- make organizations agree to shared definitions;
- create funding;
- decide legal eligibility;
- resolve professional-responsibility questions for a jurisdiction;
- guarantee a partner has capacity;
- replace a human callback;
- determine whether a person is safe;
- create an attorney-client relationship;
- make a coalition’s governance fair.

Those are not reasons to hide the problem. They are reasons to encode the responsible human decision, owner, deadline, policy version, and appeal path into the workflow so the system does not pretend the problem disappeared.

## Alignment conclusion

The coordinated-intake community is already describing the QuIntake mission in operational terms:

- shared front door without shared ownership of everything;
- minimal screening without premature intake;
- interoperability without forced uniformity;
- referral coordination without forced representation;
- capacity visibility without exposing people;
- shared learning without centralizing narratives;
- collaboration that is designed with the people who must use it.

QuIntake is aligned when it is implemented as that coordination layer—not as a universal replacement for every legal-aid organization’s intake or case-management system.
