# Cybersecurity Risk Summary

Last full management review: 2026-07-14. Summary text revised: 2026-12-09 (documentation revision; not a review).

Owner: PI Point owner. Review cadence: annually from 2026-12-09 (previously quarterly) and after material incident, architecture, provider, data-flow or threat change.

This is a general summary of the risk areas PI Point considers. The detailed risk register, including ratings, open items and exceptions, is maintained internally and is not published. Earlier versions of this page showed ratings and status labels; they were removed on 2026-12-09 to limit disclosure, and the earlier versions remain in the repository history.

| ID | Risk area | CSF 2.0 categories considered | General treatment |
| --- | --- | --- | --- |
| R-001 | Security evidence becomes scattered or out of date | GV.OV, GV.RM, ID.IM | Periodic management review and dated records |
| R-002 | Privileged or service access exceeds need | GV.OV, PR.AA | Named accounts, least privilege, periodic review and prompt revocation |
| R-003 | Changes to data-access rules cause unintended access or disrupt workflows | PR.AA, PR.DS, PR.PS | Controlled, tested change with rollback and verification |
| R-004 | Application or dependency vulnerability | ID.RA, PR.PS | Dependency and provider review, release checks and severity-based remediation targets |
| R-005 | Exposure of integration credentials | PR.AA, PR.DS, RS.MI | Server-side secrets, encrypted token storage, restricted access, rotation or revocation on suspected exposure |
| R-006 | Critical provider outage or incident | GV.SC, PR.IR, DE.CM, RC.RP | Supplier review, monitoring, continuity and incident processes |
| R-007 | Integration data reaching optional AI features | GV.RM, PR.DS | Policy and design keep optional AI separate from connected legal-software data; review on provider or data-flow change |
| R-008 | Incident and recovery processes not exercised often enough | RS.MA, ID.IM, RC.RP | Documented policies, ownership, exercises and follow-up |
| R-009 | Published member information reaches a wider audience than intended | GV.RM, ID.AM, PR.DS | Member-controlled visibility settings and review when published fields change |

This summary omits technical detail, customer information, credentials, provider identifiers and remediation detail.
