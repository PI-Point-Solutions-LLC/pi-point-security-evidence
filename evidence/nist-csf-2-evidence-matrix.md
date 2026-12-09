# PI Point NIST CSF 2.0 Evidence Matrix

Evidence refreshed: 2026-12-08 (source-verified refresh against current practices; last owner-conducted full review 2026-07-14; last out-of-cycle review 2026-09-08)

Refresh note: the 2026-12-08 refresh added source-verified records for release and environment controls, identity and access, monitoring and alerting, and connected-application access. Category statuses are unchanged; the new records add evidence and do not replace the owner's periodic review.

Status rule: **Implemented** means the category outcome exists in PI Point's current profile and has mapped evidence. Continuing improvement does not make an implemented control partial. Specific staged risks are tracked separately.

## Govern

| Category | Status | Public evidence |
| --- | --- | --- |
| GV.OC Organizational Context | Implemented | [Security Policy](https://app.pipointsolutions.com/security), [Business Continuity](https://app.pipointsolutions.com/business-continuity), [Terms](https://app.pipointsolutions.com/terms) |
| GV.RM Risk Management Strategy | Implemented | [Risk management](risk-management.md), [Risk Register](risk-register.md), [Internal audit](internal-audit-function.md) |
| GV.RR Roles and Responsibilities | Implemented | [Control ownership](control-ownership.md) |
| GV.PO Policy | Implemented | [Security](https://app.pipointsolutions.com/security), [Privacy](https://app.pipointsolutions.com/privacy), [Incident Response](https://app.pipointsolutions.com/incident-response), [Business Continuity](https://app.pipointsolutions.com/business-continuity) |
| GV.OV Oversight | Implemented | [Internal audit function](internal-audit-function.md), [2026-07-14 audit record](internal-audit-review-2026-07-14.md), [2026-09-08 data-flow review](public-listing-data-review-2026-09-08.md), [Release and environment controls](release-and-environment-controls-2026-12-08.md) |
| GV.SC Supply Chain Risk Management | Implemented | [Vendor-risk management](vendor-risk-management.md), [Vendor Register](vendor-register.md), [Vendor Review Record](vendor-review-record-2026-07-14.md) |

## Identify

| Category | Status | Public evidence |
| --- | --- | --- |
| ID.AM Asset Management | Implemented | [Vendor/technology inventory](vendor-risk-management.md#current-critical-provider-register-summary), [API architecture](smokeball-api-security.md), [Published listing data flow](public-listing-data-review-2026-09-08.md), [Release and environment controls](release-and-environment-controls-2026-12-08.md) |
| ID.RA Risk Assessment | Implemented | [Risk management](risk-management.md), [Vulnerability Disclosure](https://app.pipointsolutions.com/vulnerability-disclosure), [Identity and access controls](identity-and-access-controls-2026-12-08.md), [Connected-application access controls](connected-application-access-controls-2026-12-08.md) |
| ID.IM Improvement | Implemented | [Internal audit review](internal-audit-review-2026-07-14.md), [2026-09-08 data-flow review](public-listing-data-review-2026-09-08.md), [Incident Response](https://app.pipointsolutions.com/incident-response), [Release and environment controls](release-and-environment-controls-2026-12-08.md) |

## Protect

| Category | Status | Public evidence |
| --- | --- | --- |
| PR.AA Identity and Access Control | Implemented | [Security Policy](https://app.pipointsolutions.com/security), [API security](smokeball-api-security.md), [Identity and access controls](identity-and-access-controls-2026-12-08.md), [Connected-application access controls](connected-application-access-controls-2026-12-08.md) |
| PR.AT Awareness and Training | Implemented | [Secure-handling checklist](internal-audit-review-2026-07-14.md#secure-handling-checklist), [Vulnerability Disclosure](https://app.pipointsolutions.com/vulnerability-disclosure) |
| PR.DS Data Security | Implemented | [Security Policy](https://app.pipointsolutions.com/security), [Privacy Policy](https://app.pipointsolutions.com/privacy), [API security](smokeball-api-security.md), [Published listing data flow](public-listing-data-review-2026-09-08.md), [Identity and access controls](identity-and-access-controls-2026-12-08.md), [Connected-application access controls](connected-application-access-controls-2026-12-08.md) |
| PR.PS Platform Security | Implemented | [Security Policy](https://app.pipointsolutions.com/security), [Provider evidence requirements](provider-console-attachments-required.md), [Release and environment controls](release-and-environment-controls-2026-12-08.md) |
| PR.IR Infrastructure Resilience | Implemented | [Business Continuity](https://app.pipointsolutions.com/business-continuity), [Provider evidence requirements](provider-console-attachments-required.md), [Release and environment controls](release-and-environment-controls-2026-12-08.md) |
| PR.MA Maintenance | Implemented | [Security Policy vulnerability-remediation targets](https://app.pipointsolutions.com/security), [Internal audit](internal-audit-function.md), [Release and environment controls](release-and-environment-controls-2026-12-08.md) |

## Detect

| Category | Status | Public evidence |
| --- | --- | --- |
| DE.CM Continuous Monitoring | Implemented | [Security Policy monitoring](https://app.pipointsolutions.com/security), [Provider evidence requirements](provider-console-attachments-required.md), [Monitoring and alerting](monitoring-and-alerting-2026-12-08.md) |
| DE.AE Adverse Event Analysis | Implemented | [Incident Response](https://app.pipointsolutions.com/incident-response), [Internal audit review](internal-audit-review-2026-07-14.md), [Monitoring and alerting](monitoring-and-alerting-2026-12-08.md) |

## Respond

| Category | Status | Public evidence |
| --- | --- | --- |
| RS.MA Incident Management | Implemented | [Incident Response](https://app.pipointsolutions.com/incident-response), [Control ownership](control-ownership.md), [Monitoring and alerting](monitoring-and-alerting-2026-12-08.md) |
| RS.AN Incident Analysis | Implemented | [Incident Response evidence handling](https://app.pipointsolutions.com/incident-response), [Monitoring and alerting](monitoring-and-alerting-2026-12-08.md) |
| RS.CO Incident Communication | Implemented | [Incident Response](https://app.pipointsolutions.com/incident-response), [Vulnerability Disclosure](https://app.pipointsolutions.com/vulnerability-disclosure) |
| RS.MI Incident Mitigation | Implemented | [Incident Response](https://app.pipointsolutions.com/incident-response), [API security](smokeball-api-security.md), [Identity and access controls](identity-and-access-controls-2026-12-08.md), [Connected-application access controls](connected-application-access-controls-2026-12-08.md) |
| RS.IM Response Improvement | Implemented | [Internal audit review](internal-audit-review-2026-07-14.md), [Incident Response](https://app.pipointsolutions.com/incident-response) |

## Recover

| Category | Status | Public evidence |
| --- | --- | --- |
| RC.RP Recovery Plan Execution | Implemented | [Business Continuity](https://app.pipointsolutions.com/business-continuity), [Provider evidence requirements](provider-console-attachments-required.md) |
| RC.CO Recovery Communication | Implemented | [Business Continuity](https://app.pipointsolutions.com/business-continuity), [Control ownership](control-ownership.md) |
| RC.IM Recovery Improvement | Implemented | [Internal audit review](internal-audit-review-2026-07-14.md), [Business Continuity](https://app.pipointsolutions.com/business-continuity) |

## Assurance boundary

Public links corroborate documented controls and design. Authenticated provider settings and operating evidence require the redacted attachments identified in [Provider-console attachments required](provider-console-attachments-required.md).
