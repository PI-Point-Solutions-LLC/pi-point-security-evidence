# Management-Led Internal Review Function

Effective/reviewed: 2026-07-14. Documentation text revised: 2026-12-09 (documentation revision; not a review).

PI Point operates a management-led internal review of its security program, appropriate to its size and risk profile. It compares the program with documented criteria, records findings, checks that agreed changes were made and supports prompt updates.

This is not an independent third-party audit, SOC examination, ISO certification or legal compliance opinion.

## Scope

- NIST CSF 2.0 outcomes and the supporting evidence;
- risk register, owners, treatment and accepted risk;
- privileged and service access;
- critical suppliers and their security evidence;
- policies, ownership and review dates;
- release, dependency and regression checks;
- provider security notices and documented exceptions;
- incident, recovery and exercise records;
- backup and recovery readiness.

## Audit method

1. Review evidence against the current design of the service.
2. Inspect repeatable security and release checks.
3. Review provider evidence without exposing secrets.
4. Verify owners and cadence.
5. Record findings and risk decisions.
6. Apply approved changes through version control and testing.
7. Verify closure and refresh evidence.

## Cadence

Effective 2026-12-09 (prospective change), the full NIST CSF evidence review is held **annually**. Earlier versions of this page stated at least quarterly. The reason is practical: PI Point is a single-owner company, and a quarterly full review was not sustainable alongside operating the service. The change applies from 2026-12-09 forward and does not alter the dates of earlier reviews; the last full review remains 2026-07-14.

- full NIST CSF evidence review: annually;
- critical-supplier and privileged-access review: quarterly (unchanged at this date);
- release and production verification: automatically or per release;
- incident and recovery review: after an incident or exercise;
- out-of-cycle review: after material architecture, integration, supplier, data-flow, threat or regulatory change.

## Objectivity and limits

PI Point is a single-owner company, so the accountable roles for the program, the reviews and the systems reviewed are held by the same person. Reviews are therefore management-led and are not independent. The safeguards that can be stated are limited to these:

- reviews are recorded in dated written records;
- repeatable automated release and verification checks apply regardless of who made a change;
- third-party providers' own published security information is considered alongside PI Point's records;
- findings and risk decisions are recorded.

Sensitive screenshots, contracts, credentials, tokens and unredacted provider exports are retained internally and are not published.
