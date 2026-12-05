# TenantFlow – UAT Plan and Sign-off (Release 1)

> Fictional product for a portfolio. Results shown are illustrative.

## 1. Purpose

Confirm with real users that Release 1 meets the business requirements (BR-01 to BR-08) and business rules (BRL-01 to BRL-08) before go-live. The Product Owner gives the final go / no-go.

## 2. Scope

- **In scope:** all Must and Should stories in Epics E1–E5 (see `docs/product/5-user-stories.md`).
- **Out of scope:** performance and penetration testing (done separately by Engineering and Security).

## 3. Participants

| Role | Who | Responsibility |
|---|---|---|
| Product Owner / BA | [Your name] | Plan UAT, write test cases, triage defects, give sign-off |
| UAT testers | 2 pilot customers: 1 Tenant Admin and 3 end users each | Run test cases, record results |
| QA lead | Nimbus AI QA | Prepare environment and data, reproduce defects |
| Engineering lead | Nimbus AI Engineering | Fix defects, confirm releases to UAT |
| Security officer | Nimbus AI Security | Witness UAT-08, UAT-16, UAT-20 |

## 4. Entry and exit criteria

**Entry:** all Must stories done and passed QA · no open Critical or High defects · UAT environment with test identity provider ready · test users created.

**Exit:** 100% of test cases run · 100% of Must test cases passed · no open Critical or High defects · Medium defects have an agreed fix date · sign-off recorded below.

## 5. Defect severity

| Severity | Meaning | Example | Blocks go-live? |
|---|---|---|---|
| Critical | Security or data issue, or no workaround for a core flow | Another tenant's data visible | Yes |
| High | Core flow broken, workaround is hard | SSO test always fails | Yes |
| Medium | Feature wrong, easy workaround | CSV error file has wrong encoding | No, if fix date agreed |
| Low | Cosmetic | Typo in an email | No |

## 6. Test cases

| ID | Story | Scenario | Expected result | Result |
|---|---|---|---|---|
| UAT-01 | TF-1 | Platform Admin creates a tenant with valid details | Tenant created; Tenant Admin gets invitation | Pass |
| UAT-02 | TF-2 | Tenant Admin opens an invitation older than 7 days | "Invitation has expired" with option to request a new one | Pass |
| UAT-03 | TF-3 | Tenant Admin leaves wizard at step 3 and returns | Resumes at step 3, earlier inputs kept | Pass |
| UAT-04 | TF-4 | Set retention to 20 days, then to 400 days | Both rejected; only 30–365 accepted | Pass |
| UAT-05 | TF-5, TF-6 | Upload logo; check checklist updates | Logo on sign-in page; Branding marked done | Pass |
| UAT-06 | TF-7 | Try to turn on SSO before testing the connection | Not allowed until test succeeds | Pass |
| UAT-07 | TF-8 | Employee signs in with work email via SSO | Redirected to company sign-in, returned signed in < 3 s | Pass |
| UAT-08 | TF-8, TF-9 | Sign in with an email from an unknown domain | Generic message; no hint whether tenant exists | Pass |
| UAT-09 | TF-14 | Invite a user who already has access | "This person already has access" | Pass |
| UAT-10 | TF-15 | Upload CSV with 50 valid and 3 invalid rows | Preview shows 3 errors; 50 invited; error file downloadable | Pass with defect D-07 (Medium) |
| UAT-11 | TF-20 | Remove the only Tenant Admin; remove a Member with connectors | First blocked; second loses sessions and connectors | Pass |
| UAT-12 | TF-17 | Invite a guest with no end date, then with 200 days | Both blocked (end date required, max 180 days) | Pass |
| UAT-13 | TF-10, TF-11 | Guest enters wrong code 5 times | Code sign-in locked 15 min; email sent | Pass |
| UAT-14 | TF-18 | Reactivate an expired guest | Guest can sign in again; email sent | Pass |
| UAT-15 | TF-21, TF-22 | Platform has CRM enabled but tenant has it off; user opens catalogue | CRM not available to the user | Pass |
| UAT-16 | TF-22, TF-23 | Tenant allows read-only; user connects CRM | Consent screen and connection show read-only only | Pass |
| UAT-17 | TF-24 | User asks the assistant about a file they cannot access | Assistant cannot see or use that file | Pass |
| UAT-18 | TF-25, TF-26 | User revokes consent in the external CRM | Connection shows "Needs reconnecting" | Pass |
| UAT-19 | TF-28 | Tenant Admin opens home page | Setup progress, active users, pending invites, connectors shown | Pass |
| UAT-20 | TF-13, TF-29 | Change a user's role, then check logs | Action logged with who, what, when | Pass |

## 7. Defect log (summary)

| ID | Severity | Test | Description | Decision |
|---|---|---|---|---|
| D-03 | High | UAT-07 | SSO redirect failed for one identity provider setting | Fixed and retested before sign-off |
| D-05 | Low | UAT-02 | Typo in expiry email | Fixed |
| D-07 | Medium | UAT-10 | CSV error file opens with wrong characters in Excel | Accepted for go-live; fix in sprint 6 |

## 8. Sign-off

| Criterion | Status |
|---|---|
| All 20 test cases run | Yes |
| All Must test cases passed | Yes |
| Open Critical / High defects | 0 |
| Medium defects with fix date | 1 (D-07, sprint 6) |

**Decision:** Go-live approved.
**Product Owner:** [Your name] · **Date:** [date]
