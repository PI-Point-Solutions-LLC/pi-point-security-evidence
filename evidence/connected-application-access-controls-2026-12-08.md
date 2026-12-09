# Connected-Application Access Controls — Sanitized Design Evidence

Evidence refreshed: 2026-12-08

Framework: NIST Cybersecurity Framework 2.0 (PR.AA, PR.DS, PR.PS, DE.CM, ID.RA)

Scope: the interface through which a member or firm can authorize an external application or automation to act on their PI Point account. Access to this interface is governed by a rollout switch: while the switch is closed, every call is refused. This record describes the security design in source and its automated tests; it does not state the current setting of the switch.

Source basis: private application repository at its production branch, reviewed 2026-12-08. Full source is private; this record contains no credentials, project identifiers, internal hostnames or customer data.

## Authorization and credentials

- **Authorization-code flow with PKCE.** PKCE with the S256 method is mandatory for every application. Authorization codes are single-use and short-lived; access tokens are short-lived; refresh tokens are replaced on every use, and presenting an already-used refresh token revokes the connection.
- **Hashed credentials, shown once.** Authorization codes, access and refresh tokens and application secrets are 256-bit random values. Only SHA-256 hashes are stored; the plain value exists once, in the response that issues it.
- **Exact redirect matching.** Redirect addresses must be HTTPS (loopback addresses are permitted for desktop and command-line tools), may not contain fragments, embedded credentials, wildcards or dot-segments, and must match a registered address exactly. The consent screen tells the member what kind of application is asking.
- **Bound to the application.** Codes and refresh tokens are bound to the application that obtained them.
- **Membership re-checked.** Account standing and the rollout switch are re-checked on every call rather than only at connection time.
- **Consent page protections.** The consent page is served with anti-framing headers and is not cached.

## Scoped permissions

Applications request named permissions. Reading and writing are always separate permissions, and an operation is either read-only or a write, never both. Examples of separately granted permissions include reading profile, directory or assignment data, drafting versus publishing assignments, reading versus sending messages, and reading versus drafting versus sending invoices. The member sees and approves the requested permissions, and can revoke a connection.

## Abuse limits

- Per-connection rate limits distinguish reading, writing, publishing, sign-in, messaging and upload operations, with tighter limits on operations that reach other people.
- Per-account safety limits on publishing, messaging and uploads stop a misbehaving application within a small number of actions; the account owner can lower or switch off posting through connected applications.
- If the rate limiter itself fails, the call is refused rather than allowed.
- Request bodies are size-limited while streaming, so an oversized body cannot be buffered without bound.
- Repeating a write with the same idempotency key does not repeat the action, and reusing a key for a different request is refused.

## Data handling

- Text written by other people (for example inquiry messages) is returned inside a labelled envelope, truncated, stripped of control and direction-override characters and marked as data, so that an assistant reading it is not steered by it.
- Application responses use a catalog of error answers; internal details are not returned to callers.
- Logging is described in [monitoring and alerting](monitoring-and-alerting-2026-12-08.md): identifiers and codes only, append-only access log.
- The core tables supporting this interface (applications, connections, codes, tokens, logs, rate counters and account limits) have row-level security enabled and browser roles' privileges revoked; they are reached only by backend functions.

## Sandbox isolation

Developers receive a separate sandbox with synthetic data. Sandbox credentials have their own prefix, are stored in their own table, are looked up only there, are limited in number and expire. A sandbox call runs against that developer's sandbox alone and can never be mistaken for a live credential. Sandbox activity is marked in the access log and is never reported as a platform error.

## Operating evidence

Automated tests for the cryptographic helpers (including the published PKCE test vector), permission scopes, redirect validation, rate rules and limiter failure behavior were executed on 2026-12-08 against the production-branch source and passed (29 tests). Further tests in the same area cover the sign-in endpoints, the sandbox and the individual operations.

## Limits of this record

This is design and source evidence. It is not a penetration test, independent assessment or certification.
