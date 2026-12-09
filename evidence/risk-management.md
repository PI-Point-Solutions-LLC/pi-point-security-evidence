# Cybersecurity Risk Management

Reviewed: 2026-07-14. Documentation text revised: 2026-12-09 (documentation revision; not a review).

## Approach

PI Point identifies cybersecurity risks through architecture and change review, provider advisories, dependency alerts, vulnerability reports, testing, incident and exercise analysis and supplier reviews. Risks are assessed for likelihood, impact, the information and workflows affected, and the effectiveness of existing controls.

Treatment options are to remediate, mitigate, accept with a recorded rationale, manage with a provider, or mark as not applicable. Owners, evidence and follow-up are reviewed periodically and after material change or incident.

## Risk areas considered

| Risk area | General treatment approach |
| --- | --- |
| Security evidence becoming stale or scattered | Periodic management review and dated records |
| Privileged and provider access | Named accounts, least privilege, multi-factor authentication where supported, periodic access review |
| Application and dependency vulnerabilities | Risk-based remediation targets and release checks |
| Integration credentials and secrets | Server-side secret handling and encryption of stored integration tokens |
| Changes to data-access rules | Controlled, tested change with rollback and verification |
| Critical supplier dependency | Risk-ranked supplier review, status monitoring and incident coordination |
| Incident and recovery readiness | Documented response and continuity policies, ownership, exercises and follow-up |

## Detail

Individual risk ratings, open items, exceptions and remediation plans are maintained internally and are not published. See the [public risk summary](risk-register.md).
