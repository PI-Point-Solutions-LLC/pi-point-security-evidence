# Release, Environment and Change-Control Evidence — Sanitized

Evidence refreshed: 2026-12-08

Framework: NIST Cybersecurity Framework 2.0 (GV.OV, PR.PS, PR.MA, PR.IR, ID.IM)

Source basis: private application repository at its production branch, reviewed 2026-12-08, together with repository-ruleset metadata read from the source-control provider on the same date. Full source is private; this record contains no credentials, project identifiers, internal hostnames or customer data.

## Separate staging and production environments

PI Point develops and tests against a persistent staging environment that is separate from production.

- Staging has its own database, authentication, storage, functions and secrets, and holds synthetic data only. Production data is not copied into it.
- Payments in staging use the payment provider's test mode and bot-protection uses the provider's test keys. Functions that lack a required credential refuse the request rather than falling back to production values.
- The staging secrets tool refuses live payment keys and refuses to target the production project.
- Staging is excluded from search indexing and is visibly marked as a non-production environment.
- Database changes are applied to staging first and reach production only through the reviewed release from the staging branch to the production branch. Migrations are written to be safely replayable.

## Build and deployment guards

- The build refuses to produce a non-production build that points at the production backend, refuses a hosting-provider preview build that carries production configuration, and refuses a production build from any branch other than the production branch.
- Every build publishes an environment identity record, and automated checks confirm that a deployment is talking to the expected backend (staging after each staging push, production after each production push).

## Branch protection and required checks

Source-control rulesets are active on both long-lived branches, with no bypass actors:

| Branch | Controls |
| --- | --- |
| Production branch | Pull request required; no force-push; no deletion; required checks: pre-merge release gate, lint/build/critical-test run, deployed-preview route smoke |
| Staging branch | Pull request required; no force-push; no deletion; required checks: lint/build/critical-test run, deployed-preview route smoke |

## Automated checks

| Check | When it runs | What it covers |
| --- | --- | --- |
| Lint, build, critical tests | Every pull request | Static analysis, production build, test-coverage matrix consistency, release-gate configuration consistency, migration-safety scan, contract tests |
| Required pre-merge release gate | Every pull request to the production branch | Full gate: lint, build, coverage matrix, migration safety, critical end-to-end tests, visual regression, clean-tree check |
| Deployed-preview route smoke | Every pull request | Public-route checks against the deployed preview |
| Staging verification | Every push to the staging branch | Migration safety, proof the deployment uses the staging backend, public-route smoke |
| Production-safe synthetic checks | After every push to the production branch | Waits for the production deployment of that commit, confirms production identity, then runs checks that send no real email or SMS and make no charges or real-customer changes |
| Full regression | Nightly | Full automated end-to-end suite |

Automated tests do not send real email or SMS, create charges or payouts, or modify real customer records. The results of these automated checks are reported through the source-control provider's own channel and are kept separate from PI Point's production platform-error alerting (see [monitoring and alerting](monitoring-and-alerting-2026-12-08.md)).

## Migration-safety scan

A static scan runs on every pull request and on every staging push. It fails the build if a new migration hard-codes a production project reference, schedules a job against a literal project URL, or contains destructive whole-table statements against the authentication tables or the public schema.

## Function-exposure inventory

A scripted inventory compares every deployed function with its declared authentication setting and classifies it (for example public callback or webhook, session-authenticated, internal). The inventory reports any function lacking a declared setting so it can be reviewed. The classification is evidence for review; it is not a claim about any individual function.

## Operating evidence run on 2026-12-08

The following were executed against a snapshot of the production branch on 2026-12-08:

- migration-safety scan: passed (653 migrations scanned);
- release-gate configuration consistency check: passed;
- function-exposure inventory: generated successfully;
- unit tests for cryptographic helpers, permission scopes, redirect validation, rate rules, rate-limiter failure behavior and platform-error classification: all passed (35 tests).

Dated workflow-run history and redacted ruleset exports are retained in restricted storage and can be supplied as attachments; see [provider-console attachments required](provider-console-attachments-required.md).

## Limits of this record

This is management's internal record of source and repository configuration. It is not independent attestation or certification.
