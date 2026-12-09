# Integration Security Summary

Prepared 2026-07-14 for a supplier questionnaire. Text revised 2026-12-09 to state its content more generally (documentation revision; not a review). The earlier version, which included source-file references, a source revision identifier and a code excerpt, remains in the repository history. The detailed technical record is maintained internally; controlled review can be considered on request, subject to confidentiality.

The section headings below are retained so that references to them continue to work.

## D1 — Use case and data scope

PI Point's integration with the Smokeball legal-practice software supports authorized sign-in and launch from that software, access to Matter context, contacts and document information, PI Point assignments linked to a Matter, document exchange, messages, invoices and payments, and write-back. Data access is limited to the fields needed for those workflows.

This summary describes design intent. It is not an independent verification of the current implementation.

## D2 — Token and secret storage

Integration authorization tokens are encrypted before they are stored in the database. The keys needed to decrypt them are held in server-side configuration and are not provided to browsers. This is consistent with the published [Security policy](https://app.pipointsolutions.com/security).

## D3 — Backend-only request path

Browsers do not call the partner's API directly or receive partner credentials. Requests pass through PI Point's server-side functions, which check authorization, retrieve the stored token where needed and make the call to the partner. Partner client credentials, token-encryption keys and database service credentials are held in server-side configuration.

## D4 — Additional API safeguards

Safeguards include:

- encrypted connections to production endpoints;
- standard OAuth protections for the authorization flow;
- signed, short-lived launch context;
- authorization checks for the user, firm and Matter involved;
- handling of partner rate limits and errors;
- server-side handling of credentials;
- practices intended to keep raw tokens and unnecessary sensitive content out of logs;
- signed, short-lived access for document transfer;
- separation of optional AI features from partner data, as stated in the [AI Usage policy](https://app.pipointsolutions.com/ai-usage-policy).

Related policies: [Security](https://app.pipointsolutions.com/security), [Vulnerability Disclosure](https://app.pipointsolutions.com/vulnerability-disclosure).
