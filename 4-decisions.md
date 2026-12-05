# TenantFlow – Decision Log

> Fictional product for a portfolio. Each entry: context, options, decision, trade-off.

### D1 – Self-service wizard instead of a better onboarding spreadsheet
- **Context:** most of the 21 days was waiting, not work (see gap analysis).
- **Options:** (a) improve the spreadsheet and ticket process; (b) build a self-service wizard.
- **Decision:** (b). Only self-service removes the hand-offs.
- **Trade-off:** more build effort in R1; mitigated by limiting the wizard to six steps.

### D2 – Customers test SSO themselves before switching it on
- **Context:** SSO set-up by email was the longest step (6 days) and a security risk.
- **Decision:** add a "Test connection" step; SSO can't be switched on until the test passes (BRL-03).
- **Trade-off:** one more step for the Tenant Admin, but far fewer failed go-lives.

### D3 – Only two roles in R1 (Admin and Member)
- **Context:** pilot customers asked for custom roles, but none could name more than two they'd use at launch.
- **Decision:** ship Admin and Member; design the data model so custom roles can be added in R2.
- **Trade-off:** some customers wait for finer control.

### D4 – Guests must have an end date (max 180 days)
- **Context:** Security found guest accounts left open after projects ended.
- **Decision:** end date mandatory; one-click reactivation keeps it easy for admins.
- **Trade-off:** small admin overhead for long-term guests.

### D5 – Three-layer connector model
- **Context:** need to balance platform security, customer policy and user privacy.
- **Decision:** Platform enables, Tenant Admin configures, user consents (see connector model).
- **Trade-off:** more states to design and test; worth it for clear accountability.

### D6 – Two read-only connectors in R1, one REST and one MCP
- **Context:** customers asked for 8+ connectors.
- **Decision:** prove the model with one of each type, read-only.
- **Trade-off:** fewer connectors at launch; the model is proven before scaling.

### D7 – Tenant Admin home uses existing data only
- **Context:** stakeholders wanted rich analytics on day one.
- **Decision:** R1 shows only numbers the platform already records; analytics later.
- **Trade-off:** simpler home page, but no new data pipeline delaying release.

### D8 – Billing stays manual in R1
- **Context:** only 5 pilot customers in the first quarter.
- **Decision:** Sales handles billing manually; automated billing in a later release.
- **Trade-off:** manual work for Sales, saving roughly two sprints of build.
