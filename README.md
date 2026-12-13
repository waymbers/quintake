# QuIntake

**An implementable protocol and production architecture for interoperable legal intake and applicant-controlled information exchange.**

<p align="left">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=waymbers.quintake.readme&left_text=README%20pageviews&left_color=0d6b64&right_color=172326" alt="README pageviews" loading="lazy">
</p>

QuIntake is intended to help legal-aid organizations, clinics, referral networks, public-interest programs, and service providers collect information once, let people control what is shared, and move a reviewable intake packet through a safe human workflow.

This repository is the implementable protocol and production architecture. It is not only a demo:

- [BUILDING_FOR_ORGANIZATIONS.md](BUILDING_FOR_ORGANIZATIONS.md) explains, in plain language, how an organization builds the complete service.
- [PRODUCTION_IMPLEMENTATION.md](PRODUCTION_IMPLEMENTATION.md) contains the security, privacy, accessibility, operations, and launch controls required for real client data.
- [REALTIME_QUEUE.md](REALTIME_QUEUE.md) defines the no-refresh receiver queue and delivery contract.
- [COORDINATED_INTAKE_ALIGNMENT.md](COORDINATED_INTAKE_ALIGNMENT.md) maps coordinated-intake pain points to QuIntake commitments.
- [demo/](demo/) is the only demo. It is a teaching artifact and must never receive real client data.

> **Important:** The demo is not a law firm, legal-aid provider, lawyer, legal advice service, eligibility determination, emergency service, or filing system. Do not enter real client information into `demo/`. A production deployment requires the organization’s own approved policies, contracts, security controls, testing, staff, and human escalation paths.

The pageview badge above is a remote image referenced only by this README. No counter code, image, script, or tracking package is stored in the repository; cloning or downloading the repo does not download a counter asset.

## What belongs in a real QuIntake implementation

A complete implementation has:

- an applicant intake experience delivered through a QuIntake-hosted organization portal, an embeddable flow, an existing organization portal, or staff-assisted intake;
- a secure staff review workspace with a realtime incoming queue;
- an administrator metrics view with de-identified, printable/exportable aggregates;
- a server-side API and database;
- private encrypted document storage;
- identity, MFA, role-based access, and tenant isolation;
- consent, revocation, correction, and referral receipts;
- organization-owned eligibility, conflict, jurisdiction, capacity, and retention policies;
- audit logging, monitoring, backups, incident response, and a human fallback;
- tested integrations with existing case-management and referral systems.

The repository defines the required behaviors and operating controls. An organization chooses its hosting provider, identity provider, database, vendors, policies, and jurisdiction-specific requirements after review.

## How organizations receive applicants

An organization does not need to build a separate public website. QuIntake can be delivered in the form that fits the organization:

- **Hosted organization portal:** QuIntake operates the service; each organization gets a branded, policy-configured portal and secure staff workspace.
- **Self-hosted server:** an organization runs the QuIntake server in its own approved environment.
- **Existing portal integration:** the organization keeps its current web portal and connects to QuIntake through an API, embedded intake component, or secure handoff.
- **Assisted intake:** trained staff enter information with an applicant by phone, in person, or through an accessibility-supported workflow.

The queue, consent record, analytics, and audit controls are the same regardless of how the applicant enters. Organization configuration changes branding, service area, language/access options, routing rules, staff roles, retention, and integrations—not the safety boundaries.

## Build the working service

Start with [BUILDING_FOR_ORGANIZATIONS.md](BUILDING_FOR_ORGANIZATIONS.md). It walks a non-specialist team through:

1. choosing hosted, self-hosted, integrated, or assisted intake;
2. deciding how the organization works;
2. choosing a secure deployment;
3. building the applicant experience;
4. building the staff workspace;
5. implementing the server and database;
6. protecting access and documents;
7. implementing consent and referral;
8. connecting existing systems;
9. operating, testing, and launching the service.

Then use [PRODUCTION_IMPLEMENTATION.md](PRODUCTION_IMPLEMENTATION.md) as the formal production checklist. Do not treat the demo as a shortcut to production.

## Run the setup bootstrap

Use [SETUP.md](SETUP.md) and the scripts under [scripts/](scripts/) to prepare a deployment workspace. The scripts explain each action, generate private configuration, create the infrastructure layout, and record the human launch gates. They do not enable real client intake automatically.

```powershell
.\\scripts\\setup-quintake.ps1
```

On macOS/Linux:

```bash
chmod +x scripts/setup-quintake.sh
./scripts/setup-quintake.sh
```

## Run the demo only

The demo is useful for seeing the applicant-controlled flow and packet shape. It requires no build step, account, API key, or network connection.

```bash
git clone https://github.com/waymbers/quintake.git
cd quintake
python -m http.server 4173 --directory demo
```

Then visit <http://localhost:4173>. On Windows PowerShell, use `py -m http.server 4173 --directory demo` if `python` is unavailable.

The demo uses fictional data, browser-local state, and a downloadable sample JSON packet. It never calls an external service.

## Protocol boundaries

QuIntake carries information and consent. It does not make legal decisions. The receiving organization remains responsible for:

- conflicts;
- jurisdiction;
- eligibility;
- capacity;
- deadlines;
- legal analysis;
- professional responsibility;
- representation decisions;
- records and privacy obligations;
- emergency and safety escalation.

A referral is not acceptance. “Received” is not “represented.” An automated signal is not a legal conclusion.

## Repository map

| Path | Purpose |
| --- | --- |
| `BUILDING_FOR_ORGANIZATIONS.md` | Plain-language build path from empty environment to launch |
| `PRODUCTION_IMPLEMENTATION.md` | Production controls and release checklist |
| `REALTIME_QUEUE.md` | Authenticated live queue and event contract |
| `COORDINATED_INTAKE_ALIGNMENT.md` | Coordinated-intake pain-point and governance alignment |
| `SETUP.md` | Operator instructions for the explained setup scripts |
| `scripts/` | PowerShell and POSIX production bootstrap scripts |
| `demo/` | The only demo; fictional data only |
| `CHARTER.md` | Project scope and normative direction |
| `LICENSING.md` | Licensing plan and publication caveats |

## Status

The protocol and implementation guidance are pre-release. The current assurance status is `PRE_PRODUCTION_PENDING_EXTERNAL_SIGN_OFF`: the repository does not yet contain the production API, identity layer, encrypted vault, connectors, or independent penetration-test evidence. Compatibility claims must name the exact QuIntake version and implementation profile tested. Production activation requires the defined automated evidence, an independent external penetration test, and organization-specific written sign-off.

Founded by **Victor LaManna**, who built the initial QuIntake proof of concept.
