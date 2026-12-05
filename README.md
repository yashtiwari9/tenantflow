# TenantFlow – onboarding, sign-in and connectors for a multi-tenant AI platform

**A Business Analyst and Product Owner portfolio project by [Your name]**

> Nimbus AI and TenantFlow are invented for this portfolio. All names, numbers and scenarios are fictional and based on public standards (SSO, OAuth 2.0, Model Context Protocol). No employer or client material is used.

## The problem

Nimbus AI sells an AI assistant platform to companies. Setting up each new customer takes about three weeks of manual work: creating their space, connecting their company login, and wiring the assistant to their tools. TenantFlow is the first release that makes this self-service, so customers go from contract to first active users in days.

## Start here (5 minutes)

| Look at | What it shows |
|---|---|
| [Clickable prototype](#) | The setup wizard, sign-in and connector screens *(link added once published)* |
| [AS-IS / TO-BE and gap analysis](docs/business-analysis/2-as-is-to-be-and-gaps.md) | **BA:** where today's process loses time, and the future design |
| [Product requirements (PRD)](docs/product/2-prd.md) | **PO:** problem, goals, metrics, scope, edge cases, risks |
| [User stories](docs/product/5-user-stories.md) and [backlog board](#) | **PO:** 30 prioritised stories with acceptance criteria |
| [Traceability matrix](docs/business-analysis/4-traceability-matrix.md) | **BA:** every requirement linked to its stories and tests |

## What I did as Business Analyst

- Identified stakeholders and their needs, and mapped the current onboarding process (AS-IS) to find where the three weeks go.
- Designed the future process (TO-BE) in BPMN and documented the gaps between the two.
- Wrote business requirements, business rules and non-functional requirements.
- Built a requirements traceability matrix linking each requirement to user stories and UAT test cases.

## What I did as Product Owner

- Defined the product vision, users and success metrics.
- Cut the scope to a release-1 MVP and documented what is out of scope and why.
- Designed a three-layer connector model: the platform enables, the customer admin configures, the user consents.
- Wrote 5 epics and 30 prioritised user stories with Given / When / Then acceptance criteria, including error scenarios.
- Briefed the prototype screens, planned the release and owned UAT sign-off.

## Repository contents

```
README.md                          this page
docs/
  business-analysis/
    1-stakeholders.md              who is affected, what they need, their influence
    2-as-is-to-be-and-gaps.md      current vs future process, and the gaps
    3-business-requirements.md     business requirements, business rules, NFRs
    4-traceability-matrix.md       requirement > user story > test case
  product/
    1-vision-and-personas.md       product vision and the four user types
    2-prd.md                       product requirements for release 1
    3-connector-model.md           how connectors are enabled, configured and consented
    4-decisions.md                 decision log
    5-user-stories.md              epics and user stories with acceptance criteria
  delivery/
    uat-plan.md                    UAT approach, test cases and sign-off
diagrams/                          BPMN process diagrams (PNG)
prototype/                         clickable prototype (HTML)
```

## Tools used

GitHub Issues and Projects (backlog), draw.io / bpmn.io (BPMN diagrams), HTML prototype hosted on GitHub Pages.
