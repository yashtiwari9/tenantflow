# TenantFlow – Requirements Traceability Matrix (RTM)

> Fictional product for a portfolio. Links business requirements to gaps, user stories and UAT test cases. Status shows UAT result at release sign-off.

| Business req. | Gap | User stories | UAT test cases | Status |
|---|---|---|---|---|
| BR-01 Create tenant without engineering | G1 | TF-1, TF-2 | UAT-01, UAT-02 | Passed |
| BR-02 Self-service setup | G2 | TF-3, TF-4, TF-5, TF-6 | UAT-03, UAT-04, UAT-05 | Passed |
| BR-03 Self-service SSO with test | G3 | TF-7, TF-8, TF-9, TF-12, TF-13 | UAT-06, UAT-07, UAT-08 | Passed |
| BR-04 Invite users | G4 | TF-14, TF-15, TF-16, TF-19, TF-20 | UAT-09, UAT-10, UAT-11 | Passed with minor defect (D-07, CSV error file encoding) |
| BR-05 Guest access | G5 | TF-10, TF-11, TF-17, TF-18 | UAT-12, UAT-13, UAT-14 | Passed |
| BR-06 Standard connector model | G6 | TF-21 – TF-27 | UAT-15, UAT-16, UAT-17, UAT-18 | Passed |
| BR-07 Setup progress and usage | G7 | TF-28, TF-30 | UAT-19 | Passed |
| BR-08 Auditability | G8 | TF-13, TF-29 | UAT-20 | Passed |

## Business rules coverage

| Rule | Tested in |
|---|---|
| BRL-01 At least one Tenant Admin | UAT-11 |
| BRL-02 Guest end date ≤ 180 days | UAT-12 |
| BRL-03 SSO on only after test | UAT-06 |
| BRL-04 Connector must be enabled and turned on | UAT-15 |
| BRL-05 No permissions beyond admin's limit | UAT-16 |
| BRL-06 No information leakage in errors | UAT-08 |
| BRL-07 Removal ends sessions and connectors | UAT-11 |
| BRL-08 Retention 30–365 days | UAT-04 |

**Coverage:** 8 of 8 business requirements and 8 of 8 business rules traced to at least one test case.
