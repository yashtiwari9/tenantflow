# TenantFlow – Stakeholder Analysis

> Fictional company and people, for a portfolio. Roles reflect a typical B2B SaaS organisation.

## Stakeholder register

| Stakeholder | Role in the change | Main need | Pain today | Influence | Interest | Engagement |
|---|---|---|---|---|---|---|
| Head of Customer Success (sponsor) | Owns onboarding outcomes | Faster time to value, fewer escalations | 3-week onboarding hurts renewals | High | High | Weekly sponsor review, sign-off on scope |
| Platform Engineering lead | Builds and runs the platform | Fewer manual setup tickets | ~40% of sprint time on customer setup | High | High | Refinement and design reviews |
| Security & Compliance officer | Approves identity and data handling | Isolation, audit logs, least privilege | Ad hoc SSO setups are hard to audit | High | Medium | Review NFRs, approve before UAT |
| Sales lead | Promises go-live dates to customers | Predictable onboarding timeline | Can't commit to dates | Medium | High | Monthly demo |
| Support team lead | Handles access problems | Clear errors users can act on | Many "can't sign in" tickets | Medium | High | Review error messages and help content |
| Customer Tenant Admin (pilot customers) | Sets up Nimbus AI in their company | Simple self-service setup | Waits on emails and calls | Medium | High | Interviews, usability test, UAT |
| Customer end users | Use the AI assistant | Sign in with work login, connect own tools | Separate passwords, no tool access | Low | Medium | Usability test with 6 users |
| UX designer | Designs flows and screens | Clear flows, states and error cases | – | Medium | High | Briefed at kick-off, design reviews |
| QA lead | Tests the release | Testable acceptance criteria | – | Medium | Medium | Reviews stories, co-owns UAT plan |

## Power / interest grid

| | **Low interest** | **High interest** |
|---|---|---|
| **High influence** | Keep satisfied: Security & Compliance | Manage closely: Customer Success (sponsor), Platform Engineering |
| **Low influence** | Monitor: – | Keep informed: Sales, Support, Tenant Admins, end users, UX, QA |

## Elicitation plan

| Technique | With whom | Output |
|---|---|---|
| Interviews (45 min) | Sponsor, Engineering lead, Security, Support lead | Goals, constraints, pain points |
| Process walkthrough | Customer Success onboarding team | AS-IS process map |
| Document analysis | Last 20 onboarding tickets, 3 months of access tickets | Where time goes, top error types |
| Workshop (half day) | Engineering, Security, UX, QA | TO-BE process, platform vs customer responsibilities |
| Usability test | 3 Tenant Admins, 6 end users (prototype) | Validated setup flow and wording |
