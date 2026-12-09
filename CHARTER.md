# QuIntake Charter

QuIntake aspires to become the universal interoperability standard for legal intake. A person should be able to describe a legal need once, carry their existing information forward, and choose the smallest disclosure needed for the next step. A legal organization should be able to use information from a compatible system while preserving its own professional duties and operational autonomy.

Access to justice is the founding motivation. The standard is for solo practitioners, small and midsize firms, Am Law 100 firms, civil legal aid, law school clinics, public defenders, pro bono programs, bar referral services, government legal services, corporate legal departments, multijurisdictional networks, and existing software providers. Paid, nonprofit, and pro bono workflows share the same interoperability goals.

## What belongs in the standard

| Area | Common capability |
| --- | --- |
| Information and documents | Portable applicant-controlled records, original document preservation, and encrypted exchange. |
| Consent and audit | A request names its recipient and purpose. The applicant reviews and authorizes a precise disclosure. Receipts record delivery and acknowledgment. |
| Referrals and lifecycle | Compatible handoffs with explicit status, expiration, and safe retries. |
| Eligibility, jurisdiction, and conflicts | Optional policy profiles for deterministic, organization-configurable screening and limited preliminary disclosure. |
| Retention | Explicit preservation and deletion rules for each custodian and each part of the exchange. |
| Accessibility | Accessible exchanges and profiles that can support multiple languages. |
| Security | Published invariants, reproducible conformance, independent review, and documented trust assumptions. |
| Integration | Predictable versioning and compatibility with existing legal software and independent implementations. |

The v0.1 draft focuses on recipient-bound requests, granular disclosure, encrypted transfer, receipts, and a small portable format. Screening, conflicts, jurisdiction, and retention policies remain under the receiving organization's authority. Future profiles can make policy inputs and outcomes interoperable across organizations with different rules.

## Stewardship

Victor LaManna is the founding steward. Early technical decisions, issues, and compatibility discussions belong in the project's public record once published. Proposals changing normative behavior should include their compatibility impact and a conformance example. As independent implementers emerge, invite maintainers from legal services, software vendors, accessibility, and people with lived experience into defined stewardship roles. Publish decision and appeals procedures as governance matures.

Compatibility claims should describe the implementation and exact protocol version tested. A formal certification program, such as a QuIntake compatibility mark, depends on independent governance and a published conformance policy. The project's most meaningful adoption metric is successful exchanges between independently maintained systems.
