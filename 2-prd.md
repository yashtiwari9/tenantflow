# TenantFlow – Product Requirements Document (Release 1)

> **Portfolio note:** Nimbus AI and TenantFlow are invented for this portfolio. All names, figures and scenarios are fictional. The design is based on public standards (OIDC/SAML single sign-on, OAuth 2.0, Model Context Protocol), not on any employer's product.

| | |
|---|---|
| **Product** | TenantFlow – tenant onboarding, sign-in and connectors for the Nimbus AI platform |
| **Author** | [Your name], Product Owner |
| **Status** | Draft for review |
| **Release** | R1 (MVP) |
| **Last updated** | [date] |

---

## 1. Problem

Nimbus AI sells an enterprise AI assistant platform to mid-size and large companies. Each customer company is a **tenant**: its own users, settings and data, kept separate from every other customer.

Today, setting up a new customer is manual and slow:

- Onboarding a tenant takes **about 3 weeks** of emails, spreadsheets and engineering tickets.
- Every customer wants staff to sign in with their existing company login (single sign-on), but each setup is done by hand.
- Customers want the assistant to work with their own tools (CRM, calendar, files), but each integration is built one-off for one customer.

**Result:** slow time to value, high support load, and engineers doing repetitive setup work instead of building product.

## 2. Goal

Let a new customer go from signed contract to their first active users **in days, not weeks**, through a self-service setup that is secure by default.

## 3. Success metrics

| Metric | Today (assumed baseline) | R1 target |
|---|---|---|
| Time from contract to first active user | ~21 days | ≤ 5 days |
| Tenants onboarded without an engineering ticket | 0% | ≥ 80% |
| Sign-in success rate (first attempt) | not measured | ≥ 97% |
| Support tickets about access per 100 users / month | ~6 | ≤ 2 |
| Tenants with at least one connector live within 30 days | n/a | ≥ 50% |

## 4. Users (personas)

| Persona | Who they are | What they need |
|---|---|---|
| **Platform Admin** (Nimbus AI staff) | Runs the platform for all customers | Create tenants quickly, control which features and connectors are available, see setup status |
| **Tenant Admin** (customer's IT lead) | Owns Nimbus AI inside their company | Connect company sign-in, invite users, set access rules, configure connectors |
| **End user** (customer employee) | Uses the AI assistant at work | Sign in with their usual company login, connect their own tools safely |
| **Guest user** (contractor, partner) | External person given limited access | Simple sign-in without a company account, access that expires automatically |

## 5. Scope

### In scope for R1

**Epic 1 – Tenant setup**
- Platform Admin creates a tenant: company name, region, plan, first Tenant Admin.
- Guided setup wizard for the Tenant Admin: company profile, branding (logo, colours), data retention period, default AI model choice.
- Setup checklist showing what is done and what is left.

**Epic 2 – Sign-in**
- Single sign-on (SSO) with the customer's identity provider via OIDC or SAML.
- Email one-time passcode (OTP) for guest users.
- Clear error messages for every failure case (see section 7).

**Epic 3 – User and access management**
- Invite users individually or by CSV upload.
- Two roles in R1: Tenant Admin and Member.
- Guest access with a mandatory expiry date; reactivation by Tenant Admin.
- One person can belong to more than one tenant and switch between them.

**Epic 4 – Connectors**
- Three-layer model:
  1. **Platform Admin enables** a connector for the platform.
  2. **Tenant Admin configures** it for their company (turn on, set allowed permissions).
  3. **End user consents** to connect their own account (OAuth 2.0).
- Two connectors in R1: one REST API connector (a generic CRM) and one MCP-based connector (a generic file storage service).
- Users can see and revoke their connections at any time.

**Epic 5 – Tenant Admin home**
- A simple home page showing: setup progress, number of active users, pending invitations, connectors in use.
- R1 uses only data the platform already collects; no new analytics pipeline.

### Out of scope for R1 (and why)

| Item | Reason |
|---|---|
| Billing and invoicing | Handled manually by Sales in R1; low volume of new tenants |
| Custom roles beyond Admin/Member | Not requested by first 5 pilot customers |
| Customer-managed encryption keys | Needed only by regulated customers; planned for R2 |
| Tenant offboarding and data deletion flow | Manual process in R1, automated in R2 |
| More than 2 connectors | Prove the connector model first, then scale |

## 6. Key user flows

1. **Tenant setup:** Platform Admin creates tenant → Tenant Admin receives invitation → completes setup wizard → connects SSO → tests sign-in → invites users.
2. **First sign-in (employee):** user opens Nimbus AI → enters work email → redirected to company sign-in → returns signed in → sees welcome screen.
3. **Guest sign-in:** guest receives invitation → enters email → receives 6-digit code → signs in → sees only what they were given access to.
4. **Connect a tool:** user opens connector catalogue → picks CRM → sees what Nimbus AI will be able to read → approves on the CRM's own consent screen → connection shows as active.

(Process diagrams: see `/diagrams`.)

## 7. Edge cases and error scenarios

| Scenario | Expected behaviour |
|---|---|
| User's email domain doesn't match any tenant | Show "We couldn't find your organisation. Check your email or contact your admin." No hint whether other tenants exist. |
| SSO is misconfigured by Tenant Admin | Sign-in fails safely; Tenant Admin sees a specific error in the setup checklist; users see a generic message with a reference code |
| Guest access has expired | Show "Your access ended on [date]. Ask your contact to renew it." Tenant Admin can reactivate in one click |
| OTP entered wrongly 5 times | Lock OTP sign-in for 15 minutes; notify user by email |
| User belongs to two tenants | After sign-in, show tenant picker; remember last choice |
| Connector consent revoked in the external tool | Connection shows "Needs reconnecting"; assistant explains it can't access that tool |
| Tenant Admin disables a connector users already use | Users' connections pause; users are notified; no data from that tool is used |

## 8. Non-functional requirements

- **Security:** tenant data fully isolated; all sign-in events logged; tokens stored encrypted and never shown in the interface.
- **Privacy:** data stored in the tenant's chosen region; retention period configurable (30–365 days).
- **Availability:** sign-in available 99.9% monthly.
- **Performance:** sign-in completes in under 3 seconds (excluding the identity provider's own time).
- **Accessibility:** all setup and sign-in screens meet WCAG 2.1 AA.
- **Audit:** every admin action (invite, role change, connector change) recorded with who, what and when.

## 9. Dependencies and assumptions

- Customers use an identity provider that supports OIDC or SAML.
- The external CRM and file storage services support OAuth 2.0.
- Email delivery service is available for invitations and OTP codes.
- Pilot: 5 customers, ~2,000 users in total.

## 10. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Customers struggle to configure SSO themselves | Onboarding target missed | Step-by-step wizard with test button; setup guide; support fallback |
| Connector model too complex for Tenant Admins | Low connector adoption | Sensible defaults; usability test with 3 pilot admins before build |
| External services change their APIs | Connectors break | Health check per connector; alert Platform Admin |

## 11. Release plan

| Milestone | Content |
|---|---|
| Sprint 1–2 | Tenant setup, SSO sign-in |
| Sprint 3 | Users, roles, guest access |
| Sprint 4 | Connectors (REST + MCP), Tenant Admin home |
| Sprint 5 | UAT with 2 pilot customers, fixes, release notes |
| Go-live | After UAT sign-off by Product Owner |

## 12. Open questions

- Should guest users be allowed to use connectors in R1?
- What is the maximum number of tenants one person can belong to?
- Do pilot customers need SCIM (automatic user sync) in R1, or is CSV upload enough?
