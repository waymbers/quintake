# QuIntake security and assurance

QuIntake is designed for coordinated legal-aid intake, where privacy, routing, consent, organizational governance, and operational resilience all matter together.

QuIntake does not claim to be “the most secure software in existence,” “unhackable,” certified, or production-ready by declaration. The defensible claim is narrower:

> QuIntake is engineered, tested, operationally governed, and continuously monitored against a defined security and coordinated-intake assurance standard. For coordinated legal-aid intake, QuIntake is intended to provide stronger privacy, governance, routing, consent, referral, accountability, and operational safeguards than an ordinary form-and-database workflow—provided the deployment passes its defined independent security tests and organizational approvals.

The public repository is currently pre-production. The `demo/` directory is synthetic-data-only and must never receive real client information.

## Reporting a vulnerability

Do not include client information, secrets, credentials, or exploit payloads in a public issue. Report suspected vulnerabilities privately to the deploying organization’s designated security contact or to the maintainers through the repository’s private security-reporting channel.

A report should include:

- affected version or commit;
- component and environment;
- reproducible steps using synthetic data;
- security impact;
- suggested mitigation, if known.

We will acknowledge reports, preserve confidentiality, reproduce the issue safely, assess severity, coordinate remediation, and document the fix. Emergency containment takes priority over normal release timing.

## Assurance status

A deployment is not `PRODUCTION_APPROVED` until its assurance manifest proves the required automated evidence, an independent external penetration test has been completed and remediated, and the deploying organization’s designated human owners have signed the exact evidence package.

Until then, the valid status is:

`PRE_PRODUCTION_PENDING_EXTERNAL_SIGN_OFF`

The assurance program and current evidence are maintained under [`docs/assurance/`](docs/assurance/).
