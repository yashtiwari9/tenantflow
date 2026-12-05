# TenantFlow – Business Requirements, Business Rules and NFRs

> Fictional product for a portfolio.

## Business objectives

| ID | Objective | Measure |
|---|---|---|
| BO-1 | Reduce onboarding time | Contract to first active user: 21 days → ≤ 5 days |
| BO-2 | Free engineering capacity | Onboarding tickets to engineering: −80% |
| BO-3 | Reduce access-related support | Access tickets per 100 users per month: 6 → ≤ 2 |
| BO-4 | Make integrations repeatable | ≥ 50% of tenants with a connector live in 30 days |

## Business requirements

| ID | Requirement | Objective | Priority | Source |
|---|---|---|---|---|
| BR-01 | Platform Admins must be able to create a tenant without engineering help | BO-1, BO-2 | Must | Sponsor, Engineering interviews |
| BR-02 | Customers must be able to complete setup themselves, with validation and progress tracking | BO-1 | Must | Ticket analysis |
| BR-03 | Customers must be able to connect and test their own single sign-on before go-live | BO-1, BO-3 | Must | Workshop, Security |
| BR-04 | Customers must be able to invite their own users, individually or in bulk | BO-1, BO-2 | Must | Customer Success |
| BR-05 | Customers must be able to give time-limited access to external guests | BO-3 | Must | Pilot customer interviews |
| BR-06 | Integrations must follow one standard model: platform enables, customer configures, user consents | BO-4 | Must | Workshop |
| BR-07 | Customer admins must see setup progress and key usage numbers | BO-1 | Should | Pilot customer interviews |
| BR-08 | All sign-in and admin actions must be auditable | Compliance | Must | Security |

## Business rules

| ID | Rule | Applies to |
|---|---|---|
| BRL-01 | A tenant must have at least one active Tenant Admin at all times | TF-1, TF-20 |
| BRL-02 | Every guest must have an access end date, no more than 180 days ahead | TF-17 |
| BRL-03 | SSO can only be switched on after a successful connection test | TF-7 |
| BRL-04 | A user can only connect a connector that is enabled by the platform AND turned on by their Tenant Admin | TF-21–TF-23 |
| BRL-05 | A connector may never be given more permissions than the Tenant Admin allowed | TF-22 |
| BRL-06 | Sign-in error messages must not reveal whether an email or tenant exists | TF-8, TF-9 |
| BRL-07 | Removing a user ends their sessions and disconnects their connectors immediately | TF-20 |
| BRL-08 | Data retention period must be between 30 and 365 days | TF-4 |

## Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Security | Tenant data is logically isolated; no query can return another tenant's data |
| NFR-02 | Security | Access tokens for connectors are stored encrypted and never displayed |
| NFR-03 | Privacy | Tenant data is stored in the region chosen at setup |
| NFR-04 | Availability | Sign-in service available 99.9% per month |
| NFR-05 | Performance | Sign-in completes in < 3 s, excluding the identity provider's time |
| NFR-06 | Audit | Admin and sign-in logs kept for at least 12 months |
| NFR-07 | Accessibility | Setup and sign-in screens meet WCAG 2.1 AA |
| NFR-08 | Usability | A first-time Tenant Admin completes the wizard without help in ≤ 60 minutes (usability test) |

## Assumptions and constraints

- Customers' identity providers support OIDC or SAML 2.0.
- External tools for connectors support OAuth 2.0.
- R1 supports English only; Arabic planned for R2.
- Release 1 must be ready for 5 pilot customers within 5 sprints.
