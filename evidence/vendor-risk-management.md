# Supplier and Supply-Chain Risk Management

Reviewed: 2026-07-14. Documentation text revised: 2026-12-09 (documentation revision; not a review).

## Approach and cadence

PI Point records each material provider's role, the information and workflows it touches, criticality, authentication model, existing controls and incident and availability dependency. Providers are evaluated according to operational significance, access to information and associated cybersecurity risk.

- Critical suppliers: quarterly and after a major incident or architecture change.
- High-importance suppliers: at least semiannually.
- Medium-importance suppliers: annually or when exposure changes.

## Assessment criteria

- service or workflow dependency;
- information processed or stored;
- production criticality;
- credential and access model;
- encryption and webhook or API controls;
- public security and assurance information;
- contractual or security-portal evidence when available;
- incident, availability, fallback and communications posture;
- changes in scope or sub-providers.

## Current critical-provider register summary

| Provider | Role | Public provider information |
| --- | --- | --- |
| Supabase | Database, authentication, storage and server-side functions | [Supabase Security](https://supabase.com/security) |
| Vercel | Web hosting and deployment | [Vercel Security](https://vercel.com/security) |
| GitHub | Source control and automated checks | [GitHub Security](https://github.com/security) |
| Stripe | Payments | [Stripe Security](https://stripe.com/docs/security) |
| Postmark | Transactional email | [Postmark Security](https://postmarkapp.com/security) |
| Twilio | SMS | [Twilio Trust Center](https://www.twilio.com/en-us/trust-center) |
| Cloudflare | Bot mitigation | [Cloudflare Trust Hub](https://www.cloudflare.com/trust-hub/) |
| Legal-software integration partners | Authorized integrations | Partner-provided terms and security information |

Public provider pages describe the provider's own controls. They do not show how any setting is configured in PI Point's account. Detailed evidence is maintained internally; see [Provider evidence requirements](provider-console-attachments-required.md).
