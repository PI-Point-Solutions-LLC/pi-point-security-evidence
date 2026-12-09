# NIST CSF 2.0 Alignment Overview

Documentation text revised: 2026-12-09 (documentation revision; not a review). Last management-led full review: 2026-07-14. Last out-of-cycle review: 2026-09-08.

PI Point uses NIST Cybersecurity Framework 2.0 as a voluntary reference. This table lists the six functions and 22 categories of the CSF 2.0 Core (NIST CSWP 29, <https://doi.org/10.6028/NIST.CSWP.29>) with a high-level description of PI Point's approach and the public documents that support it.

It is an internal, management-led self-assessment. It is not an independent audit, certification or attestation, and it does not assert full compliance. PI Point keeps a separate internal assessment of each category, including the strength of the supporting evidence; that assessment and its underlying evidence are not published.

Revision note: tables published between July and September 2026 listed 25 categories. Three of them (PR.MA, RS.IM and RC.IM) come from CSF 1.1 and are not categories of CSF 2.0. They were corrected on 2026-12-09; the related outcomes are addressed under PR.PS and ID.RA (maintenance and vulnerability handling) and ID.IM (improvement of response and recovery plans). This was a documentation correction and not a new review.

## Govern

| NIST CSF 2.0 category | PI Point's high-level approach | Supporting public documentation |
| --- | --- | --- |
| GV.OC Organizational Context | Security priorities take account of PI Point's services, the information it handles and its legal and contractual obligations. | [Security](https://app.pipointsolutions.com/security), [Privacy](https://app.pipointsolutions.com/privacy), [Terms](https://app.pipointsolutions.com/terms) |
| GV.RM Risk Management Strategy | A documented risk-management process identifies, assesses and treats cybersecurity risks and is reviewed periodically. | [Risk management](risk-management.md), [Risk summary](risk-register.md) |
| GV.RR Roles, Responsibilities, and Authorities | Cybersecurity responsibilities are assigned to named roles. PI Point is a single-owner company, so roles are consolidated; this is stated openly. | [Control ownership](control-ownership.md) |
| GV.PO Policy | Security, privacy, incident-response, continuity, vulnerability-disclosure and AI-usage policies are published. | [Security](https://app.pipointsolutions.com/security), [Privacy](https://app.pipointsolutions.com/privacy), [Incident Response](https://app.pipointsolutions.com/incident-response), [Business Continuity](https://app.pipointsolutions.com/business-continuity), [AI Usage](https://app.pipointsolutions.com/ai-usage-policy) |
| GV.OV Oversight | Management reviews the program periodically and records the reviews. Reviews are management-led and not independent. | [Review function](internal-audit-function.md), [2026-07-14 review](internal-audit-review-2026-07-14.md), [2026-09-08 data-flow review](public-listing-data-review-2026-09-08.md) |
| GV.SC Cybersecurity Supply Chain Risk Management | Third-party service providers are evaluated according to operational significance, access to information and associated cybersecurity risk. | [Supplier risk management](vendor-risk-management.md), [Provider summary](vendor-register.md), [2026-07-14 supplier review](vendor-review-record-2026-07-14.md) |

## Identify

| NIST CSF 2.0 category | PI Point's high-level approach | Supporting public documentation |
| --- | --- | --- |
| ID.AM Asset Management | PI Point keeps an internal record of the services and providers it depends on and reviews data flows when they change. | [Provider summary](vendor-risk-management.md#current-critical-provider-register-summary), [2026-09-08 data-flow review](public-listing-data-review-2026-09-08.md) |
| ID.RA Risk Assessment | Risks and vulnerabilities are identified from provider advisories, dependency alerts, testing and reports, and prioritized by severity and exposure. | [Risk management](risk-management.md), [Security](https://app.pipointsolutions.com/security), [Vulnerability Disclosure](https://app.pipointsolutions.com/vulnerability-disclosure) |
| ID.IM Improvement | Improvements are identified from reviews, testing and incidents, and changes to response and continuity plans follow material events. | [2026-07-14 review](internal-audit-review-2026-07-14.md), [2026-09-08 data-flow review](public-listing-data-review-2026-09-08.md), [Incident Response](https://app.pipointsolutions.com/incident-response) |

## Protect

| NIST CSF 2.0 category | PI Point's high-level approach | Supporting public documentation |
| --- | --- | --- |
| PR.AA Identity Management, Authentication, and Access Control | Access is restricted to authorized individuals and services under least-privilege principles, with multi-factor authentication used where supported. | [Security](https://app.pipointsolutions.com/security), [Privileged-access review](access-review-record-2026-07-14.md) |
| PR.AT Awareness and Training | Secure-handling practices are documented, and a channel for reporting vulnerabilities is published. | [Secure-handling checklist](internal-audit-review-2026-07-14.md#secure-handling-checklist), [Vulnerability Disclosure](https://app.pipointsolutions.com/vulnerability-disclosure) |
| PR.DS Data Security | Information is protected in transit and in storage using provider and application controls, and sensitive-data handling rules are documented. | [Security](https://app.pipointsolutions.com/security), [Privacy](https://app.pipointsolutions.com/privacy), [Integration security evidence](smokeball-api-security.md) |
| PR.PS Platform Security | Change-management and environment-separation practices are designed to reduce the risk of unauthorized changes and unintended exposure of sensitive information. Severity-based vulnerability remediation targets are published. | [Security](https://app.pipointsolutions.com/security) |
| PR.IR Technology Infrastructure Resilience | PI Point relies on managed infrastructure providers and documents its continuity priorities. | [Business Continuity](https://app.pipointsolutions.com/business-continuity) |

## Detect

| NIST CSF 2.0 category | PI Point's high-level approach | Supporting public documentation |
| --- | --- | --- |
| DE.CM Continuous Monitoring | Monitoring and logging practices are designed to identify potentially unauthorized activity, operational anomalies and cybersecurity events. | [Security](https://app.pipointsolutions.com/security) |
| DE.AE Adverse Event Analysis | Detected events are reviewed and triaged by severity and impact under the incident-response process. | [Incident Response](https://app.pipointsolutions.com/incident-response) |

## Respond

| NIST CSF 2.0 category | PI Point's high-level approach | Supporting public documentation |
| --- | --- | --- |
| RS.MA Incident Management | A documented incident-response process covers triage, containment, investigation, remediation, recovery and review. | [Incident Response](https://app.pipointsolutions.com/incident-response), [Control ownership](control-ownership.md) |
| RS.AN Incident Analysis | Incidents are investigated to establish cause, affected systems and data exposure, with relevant evidence preserved. | [Incident Response](https://app.pipointsolutions.com/incident-response) |
| RS.CO Incident Response Reporting and Communication | Incident communications to users, partners and regulators are made when required, and a vulnerability-reporting channel is published. | [Incident Response](https://app.pipointsolutions.com/incident-response), [Vulnerability Disclosure](https://app.pipointsolutions.com/vulnerability-disclosure) |
| RS.MI Incident Mitigation | Containment and remediation steps, including credential and access changes, are part of the incident-response process. | [Incident Response](https://app.pipointsolutions.com/incident-response) |

## Recover

| NIST CSF 2.0 category | PI Point's high-level approach | Supporting public documentation |
| --- | --- | --- |
| RC.RP Incident Recovery Plan Execution | Continuity and recovery priorities and targets are documented. Targets are operational goals and depend in part on third-party providers. | [Business Continuity](https://app.pipointsolutions.com/business-continuity) |
| RC.CO Incident Recovery Communication | Recovery communications are handled under the incident-response and continuity policies. | [Business Continuity](https://app.pipointsolutions.com/business-continuity), [Incident Response](https://app.pipointsolutions.com/incident-response) |

## Assurance boundary

Public documents describe PI Point's approach at a high level. They do not prove how any particular setting is configured, and they are not an independent assessment. Detailed evidence is maintained internally; see [Provider evidence requirements](provider-console-attachments-required.md).
