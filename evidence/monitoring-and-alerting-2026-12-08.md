# Monitoring, Alerting and Logging Evidence — Sanitized

Evidence refreshed: 2026-12-08

Framework: NIST Cybersecurity Framework 2.0 (DE.CM, DE.AE, RS.MA, RS.AN, PR.PS)

Source basis: private application repository at its production branch, reviewed 2026-12-08. Full source is private; this record contains no credentials, project identifiers, internal hostnames or customer data.

## Owner alert path for genuine platform errors

Errors reported by the application are recorded and triaged by a documented policy rather than forwarded raw:

- **Classification.** Each report is classified as a platform incident, application defect, dependency failure, recoverable transport error, expected security-challenge rejection, browser-capability limitation, or synthetic test activity, with a severity.
- **Aggregation.** Repeated occurrences of the same error are grouped under one fingerprint (identifiers are normalized so one incident aggregates) and counted over a time window.
- **Escalation thresholds.** Immediate notification is reserved for critical platform incidents; lower-severity categories notify only when an occurrence threshold is crossed within the window, and categories known to be non-actionable are not recorded.
- **Noise suppression.** Known browser-extension, third-party-script and stale-cache noise is dropped before it is stored or notified.
- **Safe rendering.** Alert content is HTML-escaped before it is placed in a notification.
- **Synthetic and test traffic.** Reports that originate from local development hosts, automated-test accounts or the test framework are classified as synthetic and are neither recorded nor notified.

The policy and its classifier have automated unit tests, executed on 2026-12-08 (6 tests, all passed).

## Test automation is kept separate from production alerting

PI Point's continuous-integration and end-to-end workflows report through the source-control provider's own channel. A search of all workflow definitions on 2026-12-08 found no call from any workflow to the platform-error or administrator-notification functions. Production alerting is therefore reserved for genuine platform events, which keeps the channel meaningful and reviewable.

## Security-event log

Authentication and account-security events — sign-in success and failure, sign-out, two-step verification enabled or disabled, backup codes generated or used, password change and password-reset requests, and administrator two-step resets — are recorded as security events.

## Access and error logging for connected-application access

The connected-application interface (see [connected-application access controls](connected-application-access-controls-2026-12-08.md)) writes one access-log entry per call and a separate error log. Log entries carry identifiers, codes and counts only; they do not carry message text, names, contact details, tokens or documents. The access log is enforced as append-only at the database level, and a failure to write a log line never changes the outcome of the request it describes.

## Browser security headers

Hosting configuration in source sets `X-Content-Type-Options: nosniff` and a `strict-origin-when-cross-origin` referrer policy on application responses, a content-security policy in report-only mode on the application, and anti-framing (`frame-ancestors 'none'`, `X-Frame-Options: DENY`) and no-store caching on the connected-application consent page. Non-production deployments send `X-Robots-Tag: noindex`.

These headers are described from source. A dated capture of live response headers can be supplied as a redacted attachment on request.

## Scheduled verification

Production-safe synthetic checks run after every production deployment, and a full regression suite runs nightly (see [release and environment controls](release-and-environment-controls-2026-12-08.md)).

## Limits of this record

This is management's internal record of source and configuration. Provider-side monitoring (database, hosting, email and payment providers) is evidenced by the redacted attachments in [provider-console attachments required](provider-console-attachments-required.md).
