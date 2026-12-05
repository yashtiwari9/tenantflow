# TenantFlow – AS-IS, TO-BE and Gap Analysis

> Fictional data for a portfolio. Durations are illustrative averages from the (simulated) review of 20 onboarding tickets.

## Summary

Onboarding a new customer takes about **21 days**, but only about **2 days of that is actual work**. The rest is waiting: for emails, for engineering tickets and for customers to send settings. The TO-BE process removes the hand-offs by making setup self-service, targeting **5 days or less**.

## AS-IS process (today)

Diagram: `diagrams/as-is-onboarding.png`

| # | Step | Who | Avg. elapsed time | Problem |
|---|---|---|---|---|
| 1 | Contract signed; Sales emails Customer Success | Sales | 1 day | Manual hand-off, details often missing |
| 2 | Customer Success sends setup questionnaire (spreadsheet) | Customer Success | 1 day | Same questions every time |
| 3 | Customer fills and returns questionnaire | Customer IT | 5 days | Waits on several people; errors in values |
| 4 | Customer Success raises engineering ticket to create tenant | Customer Success | 1 day | Ticket queue |
| 5 | Engineer creates tenant and config by script | Platform Engineering | 4 days | Waits in sprint; repetitive work |
| 6 | SSO setup over email and calls, trial and error | Engineering + Customer IT | 6 days | Certificates and settings exchanged by email; security risk |
| 7 | Customer Success sends user list to engineering to load | Customer Success | 2 days | Another ticket |
| 8 | Integrations discussed; built one-off if agreed | Engineering | not in scope of go-live | Each customer different |
| 9 | Go-live email | Customer Success | 1 day | |
| | **Total** | | **~21 days** | |

**Root causes**
1. No self-service: every step needs Nimbus AI staff.
2. Settings travel by email and spreadsheet, so errors are found late.
3. SSO cannot be tested by the customer before go-live.
4. No standard integration model, so connectors are custom projects.

## TO-BE process (with TenantFlow)

Diagram: `diagrams/to-be-onboarding.png`

| # | Step | Who | Target time |
|---|---|---|---|
| 1 | Platform Admin creates tenant in the admin console | Platform Admin | same day |
| 2 | Tenant Admin accepts invitation and completes setup wizard | Customer Tenant Admin | 1 day |
| 3 | Tenant Admin connects and tests SSO in the wizard | Customer Tenant Admin | 1–2 days |
| 4 | Tenant Admin invites users (single or CSV) | Customer Tenant Admin | same day |
| 5 | Tenant Admin turns on approved connectors; users consent | Tenant Admin, end users | 1 day |
| | **Total** | | **≤ 5 days** |

## Gap analysis

| # | Gap (AS-IS → TO-BE) | Change needed | Covered by |
|---|---|---|---|
| G1 | Tenants created by engineers via script → by Platform Admin in a console | Admin console, tenant creation | BR-01, TF-1 |
| G2 | Settings by spreadsheet → guided wizard with validation | Setup wizard, checklist | BR-02, TF-3, TF-6 |
| G3 | SSO by email exchange → self-service with test button | SSO configuration and test | BR-03, TF-7 |
| G4 | Users loaded by engineers → invited by Tenant Admin | Invitations, CSV upload | BR-04, TF-14, TF-15 |
| G5 | No guest model → guests with mandatory expiry | Guest access, OTP sign-in | BR-05, TF-10, TF-17 |
| G6 | Custom integrations → standard three-layer connector model | Connector enable / configure / consent | BR-06, TF-21 to TF-25 |
| G7 | No visibility of setup status → home page and checklist | Tenant Admin home | BR-07, TF-28 |
| G8 | Admin changes not logged → full audit log | Sign-in and admin logs | BR-08, TF-13, TF-29 |
