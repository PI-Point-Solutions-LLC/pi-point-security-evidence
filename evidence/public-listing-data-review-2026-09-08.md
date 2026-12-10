# Public Listing Data-Flow Review Record — Sanitized

> Documentation note, 2026-12-09: a few sentences describing how publication and exclusion are implemented were stated more generally to limit technical disclosure. The review date, scope, criteria and conclusions are unchanged and no review took place on 2026-12-09. The earlier wording remains in the repository history.

Review date: 2026-09-08

Reviewer/accountable owner: PI Point owner

Framework: NIST Cybersecurity Framework 2.0

Type: out-of-cycle review, triggered under the documented cadence for a material data-flow change.

## Trigger

PI Point began publishing individual member listing pages on its public website, discoverable by search engines. The change alters the reach of member listing information and therefore requires review before the next scheduled quarterly cycle.

## Scope

Member listing information published without authentication; the per-field visibility model that governs it; separation of personal contact details from business contact details; exclusion of non-production accounts from publication; member ability to change or withdraw publication.

## Criteria

- publication is governed by member-controlled, per-field visibility settings rather than a single blanket flag;
- personal residential contact details are not published as part of a listing;
- business contact details are published only where the member has supplied them for that purpose;
- non-production and internal test accounts are never published or indexed;
- a member can change visibility or withdraw a listing, and the change takes effect without waiting for a scheduled rebuild;
- listing pages expose only fields already permitted by the same visibility gate used elsewhere in the product.

## Sanitized result

The review confirmed that public listing pages and the pre-existing public directory are served through the same visibility gate, so publication did not widen which fields may be disclosed. Disclosure remains governed field by field.

Personal residential street address is not a published field. Location is published only at city and state level, which is the basis on which the directory is searched. Business contact details, including a business address where one applies, are published only under the member's business-listing setting and only where the member has entered them; members who have not supplied business details publish none.

Contact channels beyond the business listing are off unless the member turns them on.

Non-production and internal test accounts are excluded by design from publication. Members were notified of listing settings, and members joining are directed to review those settings.

Members can change visibility or withdraw at any time; changes are reflected without waiting for a scheduled update.

## Conclusion

Public listing publication operates within the documented per-field consent model, with personal residential address excluded and non-production accounts excluded from publication. No change to the visibility model was required. This is management's internal assessment, not independent attestation or certification.

This public record contains no credential, secret, customer or member data.
