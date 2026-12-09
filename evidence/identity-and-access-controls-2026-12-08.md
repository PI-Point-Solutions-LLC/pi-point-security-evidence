# Identity, Access and Data-Protection Evidence — Sanitized

Evidence refreshed: 2026-12-08

Framework: NIST Cybersecurity Framework 2.0 (PR.AA, PR.DS, PR.PS, GV.RR)

Source basis: private application repository at its production branch, reviewed 2026-12-08. Full source is private; this record contains no credentials, secrets, project identifiers, internal hostnames or customer data. Statements describe source and documented design; production tenant settings that cannot be shown publicly are listed in [provider-console attachments required](provider-console-attachments-required.md).

## Two-step verification

PI Point's two-step verification (authenticator app, with one-time backup codes) is required for member and administrator accounts that sign in with a password, and for PI Point Workspace sign-ins. The enforcement date recorded in source is 2026-11-01, preceded by an in-product reminder period beginning 2026-10-20.

- **Server-side enforcement.** Enforcement is applied by the backend functions as well as by the screens: administrative functions and a defined set of sensitive member functions refuse a session that has not passed the second step. Workspace sessions without a second step can reach only the sign-in and verification functions. Approving a third-party automation connection also requires the second step.
- **Sign-in and registration paths are deliberately not gated**, so that people can sign in, register and recover access; a contract test lists these paths so the boundary cannot change by accident.
- **Secret handling.** Workspace authenticator secrets are stored encrypted (AES-256-GCM with a key derived from a server-only secret). Workspace backup codes are stored only as hashes and each can be used once. Verification attempts are rate-limited.
- **Support recovery.** An administrator reset (which requires the administrator to re-enter their own password, ends the person's sessions and records a security event) is the documented recovery route for a lost authenticator.
- **Testing.** Automated tests cover the policy phases and date boundary, the standard one-time-password test vectors, encryption, replay protection and the Workspace rules. Enforcement by calendar date applies only in production; other environments enforce only when a test requests it, so test suites do not depend on the date.

## Caller checks on background and administrative functions

Background and administrative-helper functions run with elevated service access, so a public key alone proves nothing about the caller. A shared caller check accepts only an internal secret (compared in constant time, and closed if the secret is not configured) or an administrator's signed-in session that has passed the two-step rule. The shared check was introduced on 2026-12-06 and is applied across a group of administrative and internal functions; coverage is being extended in batches.

## Database access boundaries

- Row-level security is enabled on application tables. Tables that are only ever used by backend functions and scheduled workers carry row-level security with no client policy, which denies all browser access by design.
- Database column privileges are used in addition to row-level security to keep selected sensitive columns of the assignment table unreadable by browser roles; browser queries use explicit column lists.
- Security-advisor results are triaged in writing: each finding is remediated, or its treatment is recorded with a rationale (for example, a function's anonymous execute privilege was explicitly revoked, and policy-evaluation performance findings were remediated without changing access predicates).

## Credential and secret handling

- Provider secrets, signing secrets and the service-role credential are held in backend runtime configuration and are not exposed to browser code.
- Scheduled jobs authenticate to functions using secrets held in the database vault.
- A repository check refuses configuration that would place live payment keys in the non-production environment.

## Dependency risk treatment

Dependency advisories are assessed against actual reachability. Where an advisory applies to a feature the application does not use, the treatment, its rationale and the conditions for retiring it are recorded in writing and re-reviewed when the dependency changes. The audit step is part of the documented security-readiness check.

## Limits of this record

This is management's internal record. It does not assert independent attestation or certification, and it does not substitute for the redacted provider-console attachments listed in the attachment register.
