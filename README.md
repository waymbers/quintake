# QuIntake

**A runnable reference demo for interoperable legal intake and applicant-controlled information exchange.**

QuIntake lets a person describe a legal need once, decide what to share, and carry a reviewable intake packet to the next legal-aid or legal-services organization. This repository contains the protocol charter plus a zero-dependency browser demo that makes the intended exchange concrete.

> **Important:** This is a protocol demonstration, not a law firm, legal-aid provider, lawyer, legal advice service, eligibility determination, emergency service, or filing system. Do not enter real client information. The demo uses fictional data and local browser storage only.

## Run the demo

No build step, package manager, account, API key, or network connection is required.

### Option A: open the file

Open [demo/index.html](demo/index.html) in a modern browser.

### Option B: serve it locally

Serving the folder avoids browser restrictions around downloads and is the recommended path:

```bash
git clone https://github.com/waymbers/quintake.git
cd quintake
python -m http.server 4173 --directory demo
```

Then visit <http://localhost:4173>.

On Windows PowerShell, the same commands work. If `python` is unavailable, try `py -m http.server 4173 --directory demo`.

### Demo walkthrough

1. Select **Load fictional example** to populate a sample housing-intake matter.
2. Review the triage signals. The demo surfaces urgency, jurisdiction, language/accessibility, document burden, and capacity-routing considerations without deciding legal merit.
3. Adjust the applicant-controlled sharing checkboxes. The packet includes only the fields explicitly selected.
4. Review the plain-language consent record and recipient/purpose.
5. Select **Create referral packet**. The demo produces a downloadable JSON packet and an audit receipt. Nothing is sent to a real organization.

The reset control clears the demo’s local browser state. The demo never calls an external service.

## What the demo proves

- Applicant-controlled, granular disclosure instead of repeating the same story at every intake desk.
- A portable record with provenance, timestamps, consent purpose, recipient, expiration, and revocation language.
- Human-reviewable triage signals for legal-aid realities: urgent deadlines, housing or safety risk, language and disability access, missing documents, conflicts screening, jurisdiction, and referral capacity.
- A clear boundary between information exchange and a provider’s independent eligibility, conflicts, jurisdiction, legal, and professional-responsibility decisions.
- A deterministic, inspectable handoff artifact that can be retained, acknowledged, revoked, or rejected by a compatible receiving system.
- Explicit non-claims: the reference demo does not promise representation, create an attorney-client relationship, calculate a filing deadline, rank people by legal merit, or authenticate a document.

## Local development

The demo is intentionally small:

| Path | Purpose |
| --- | --- |
| `demo/index.html` | Accessible application shell and content |
| `demo/styles.css` | Responsive visual design |
| `demo/app.js` | Local state, triage presentation, consent, and packet export |
| `CHARTER.md` | Project scope and normative direction |
| `LICENSING.md` | Licensing plan and publication caveats |

Edit the files directly, then refresh the browser. There are no generated assets or hidden services. A useful smoke test is:

1. Load the fictional example.
2. Uncheck one disclosure category.
3. Confirm the packet preview removes that category.
4. Create the packet and open the downloaded JSON.
5. Reset, refresh, and confirm the sample state is cleared.

## Privacy and security

This demo stores only its fictional state in the browser’s `localStorage`. It is not suitable for production or real client data. A production implementation must establish threat models, encryption and key management, access controls, retention and deletion rules, consent receipts, revocation semantics, audit integrity, accessibility and localization testing, provider-specific policy profiles, and independent security review before handling sensitive information.

## Legal-aid pain points addressed

QuIntake is designed around the operational problems that make people repeat themselves or fall out of help pathways:

- **Repeated intake:** one structured, applicant-controlled record can be reused instead of retyping the same facts.
- **Limited capacity:** receiving organizations can use explicit urgency and routing signals while keeping their own eligibility and triage policies.
- **Deadline and safety risk:** the packet preserves reported dates and risk signals for human review; it does not silently turn an upload time into a legal deadline or make a legal decision.
- **Jurisdiction and conflicts:** these remain receiving-organization checks, with the demo showing them as unresolved review tasks rather than false assurances.
- **Language and disability access:** the protocol makes language, communication preference, and accommodation needs portable, without treating an automated translation or accessibility label as a substitute for service.
- **Document burden:** applicants can disclose document metadata and selected files by purpose; a missing document is visible rather than silently fabricated.
- **Privacy and trust:** every demo disclosure is tied to a named recipient, purpose, selected categories, expiration, and audit receipt.
- **Referral dead ends:** a referral packet has a clear status and acknowledgment boundary, so “submitted” is not presented as “accepted.”
- **Self-represented users:** plain-language prompts, review-before-share, and explicit next steps reduce hidden assumptions while keeping legal analysis with qualified humans.

## Status

The protocol and demo are pre-release. Compatibility claims must name the exact QuIntake version and implementation tested. The demo is intentionally not a production legal intake service.

- [Project charter](CHARTER.md)
- [Open-source licensing direction](LICENSING.md)

Founded by **Victor LaManna**, who built the initial QuIntake proof of concept.
