# TenantFlow – Release 1 Backlog: Epics and User Stories

> Fictional product for a portfolio. Priority uses MoSCoW (Must / Should / Could). Estimates are story points.

| Epic | Stories | Must | Should | Could |
|---|---|---|---|---|
| E1 Tenant setup | 6 | 4 | 2 | 0 |
| E2 Sign-in | 7 | 6 | 1 | 0 |
| E3 Users and access | 7 | 5 | 1 | 1 |
| E4 Connectors | 7 | 5 | 2 | 0 |
| E5 Tenant Admin home | 3 | 1 | 1 | 1 |
| **Total** | **30** | **21** | **7** | **2** |

---

## E1 – Tenant setup

### TF-1 Create a tenant · Must · 5 pts
**As a** Platform Admin, **I want to** create a new tenant with its basic details **so that** a new customer can start setup without engineering help.

- **Given** I am signed in as Platform Admin, **when** I enter company name, region, plan and first Tenant Admin email and click Create, **then** the tenant is created and the Tenant Admin receives an invitation email.
- **Given** a tenant with the same company name already exists, **when** I click Create, **then** I see "A tenant with this name already exists" and nothing is created.
- **Given** the Tenant Admin email is not a valid address, **when** I click Create, **then** the field is highlighted with "Enter a valid email".

### TF-2 Accept Tenant Admin invitation · Must · 3 pts
**As a** Tenant Admin, **I want to** accept my invitation and set up my account **so that** I can start configuring my company's space.

- **Given** I received an invitation, **when** I click the link within 7 days, **then** I can set my password and land on the setup wizard.
- **Given** the link is older than 7 days, **when** I click it, **then** I see "This invitation has expired" and a button to request a new one.

### TF-3 Complete the setup wizard · Must · 8 pts
**As a** Tenant Admin, **I want** a step-by-step setup wizard **so that** I know exactly what to configure and in what order.

- **Given** I open the wizard, **when** I view it, **then** I see the steps: Company profile, Branding, Data retention, AI model, Sign-in, Invite users.
- **Given** I complete a step, **when** I click Next, **then** my input is saved and the step is marked done.
- **Given** I leave the wizard mid-way, **when** I return, **then** I resume at the first unfinished step.

### TF-4 Set data retention · Must · 3 pts
**As a** Tenant Admin, **I want to** choose how long conversation data is kept **so that** we meet our company's data policy.

- **Given** I am on the Data retention step, **when** I pick a value between 30 and 365 days, **then** it is saved and shown in tenant settings.
- **Given** I pick a shorter period than the current one, **when** I save, **then** I see a warning that older data will be deleted and must confirm.

### TF-5 Add company branding · Should · 3 pts
**As a** Tenant Admin, **I want to** add our logo and colours **so that** employees recognise the tool as ours.

- **Given** I upload a PNG or SVG under 1 MB, **when** I save, **then** the logo appears on the sign-in page and in invitation emails.
- **Given** the file is too large or the wrong format, **when** I upload, **then** I see the allowed formats and size.

### TF-6 Setup checklist · Should · 3 pts
**As a** Tenant Admin, **I want** a checklist of what is done and what is left **so that** I can track setup progress at a glance.

- **Given** some setup steps are incomplete, **when** I open the home page, **then** I see a checklist with done and pending items, each linking to its step.

---

## E2 – Sign-in

### TF-7 Connect company single sign-on · Must · 8 pts
**As a** Tenant Admin, **I want to** connect our identity provider via OIDC or SAML **so that** employees sign in with their usual work login.

- **Given** I enter valid identity provider details, **when** I click Test connection, **then** I see "Connection successful" before I can turn SSO on.
- **Given** the details are wrong, **when** I click Test connection, **then** I see the specific problem (for example "Certificate expired") and SSO stays off.

### TF-8 Sign in with SSO · Must · 5 pts
**As an** end user, **I want to** sign in with my work email **so that** I don't need another password.

- **Given** my email domain belongs to a tenant with SSO on, **when** I enter my email, **then** I am sent to my company sign-in page and returned signed in.
- **Given** my email domain matches no tenant, **when** I enter it, **then** I see "We couldn't find your organisation" without revealing whether other tenants exist.

### TF-9 Handle SSO failures clearly · Must · 3 pts
**As an** end user, **I want** a clear message when sign-in fails **so that** I know what to do next.

- **Given** the identity provider returns an error, **when** I come back to Nimbus AI, **then** I see "Sign-in didn't work. Contact your IT team and share code [ref]".
- **Given** that error happened, **when** the Tenant Admin opens the setup checklist, **then** they see the error details for that reference code.

### TF-10 Guest sign-in with email code · Must · 5 pts
**As a** guest user, **I want to** sign in with a code sent to my email **so that** I can access what I was invited to without a company account.

- **Given** I have a valid guest invitation, **when** I enter my email, **then** I receive a 6-digit code valid for 10 minutes.
- **Given** I enter the correct code in time, **when** I submit, **then** I am signed in.
- **Given** the code has expired, **when** I submit, **then** I see "This code has expired" and can request a new one.

### TF-11 Lock after repeated wrong codes · Must · 2 pts
**As a** Platform Admin, **I want** code sign-in locked after repeated failures **so that** accounts are protected from guessing.

- **Given** a wrong code is entered 5 times, **when** the 5th attempt fails, **then** code sign-in is locked for 15 minutes and the user is emailed.

### TF-12 Sign out everywhere · Should · 2 pts
**As an** end user, **I want to** sign out of all my sessions **so that** my account is safe if I used a shared device.

- **Given** I am signed in on several devices, **when** I click "Sign out everywhere", **then** all sessions end within 1 minute.

### TF-13 Log all sign-in events · Must · 3 pts
**As a** Tenant Admin, **I want** every sign-in attempt recorded **so that** we can investigate access issues.

- **Given** any sign-in succeeds or fails, **when** it happens, **then** the log records user, time, method and result, and the log is visible to Tenant Admins only.

---

## E3 – Users and access

### TF-14 Invite users one by one · Must · 3 pts
**As a** Tenant Admin, **I want to** invite a user by email and choose their role **so that** they can start using Nimbus AI.

- **Given** I enter a valid email and pick Admin or Member, **when** I click Invite, **then** the user gets an invitation and appears as "Invited".
- **Given** the user is already in the tenant, **when** I invite them, **then** I see "This person already has access".

### TF-15 Invite users by CSV · Must · 5 pts
**As a** Tenant Admin, **I want to** upload a CSV of users **so that** I can onboard a whole team at once.

- **Given** a CSV with email and role columns, **when** I upload it, **then** I see a preview with valid and invalid rows before sending.
- **Given** some rows are invalid, **when** I confirm, **then** only valid rows are invited and I can download the errors.

### TF-16 Separate notifications for invitation and access · Should · 2 pts
**As an** end user, **I want** different emails for "you're invited" and "you've been given access" **so that** I understand what changed.

- **Given** I am invited, **when** the email arrives, **then** it asks me to accept. **Given** I already have an account and am given new access, **then** the email tells me what I can now use.

### TF-17 Give guests an expiry date · Must · 3 pts
**As a** Tenant Admin, **I want** every guest to have an end date **so that** external access never stays open by mistake.

- **Given** I invite a guest, **when** I don't set an end date, **then** I cannot send the invitation.
- **Given** the end date passes, **when** the guest tries to sign in, **then** they see "Your access ended on [date]".

### TF-18 Reactivate a guest · Must · 2 pts
**As a** Tenant Admin, **I want to** extend an expired guest's access in one step **so that** ongoing projects aren't blocked.

- **Given** a guest's access has expired, **when** I set a new end date and click Reactivate, **then** they can sign in again and are emailed.

### TF-19 Switch between organisations · Must · 5 pts
**As an** end user who belongs to two tenants, **I want to** switch between them **so that** I can work for both without signing out.

- **Given** I belong to more than one tenant, **when** I sign in, **then** I choose a tenant, and my last choice is remembered.
- **Given** I switch tenant, **when** the switch completes, **then** I see only that tenant's data and connectors.

### TF-20 Remove a user · Could · 2 pts
**As a** Tenant Admin, **I want to** remove a user **so that** people who leave lose access immediately.

- **Given** I remove a user, **when** I confirm, **then** their sessions end and their connectors are disconnected.

---

## E4 – Connectors

### TF-21 Enable a connector for the platform · Must · 3 pts
**As a** Platform Admin, **I want to** enable or disable a connector platform-wide **so that** only approved integrations are offered.

- **Given** a connector is enabled, **when** a Tenant Admin opens the connector catalogue, **then** it is listed. **Given** it is disabled, **then** it is hidden from all tenants.

### TF-22 Configure a connector for my company · Must · 5 pts
**As a** Tenant Admin, **I want to** turn on a connector and limit its permissions **so that** employees can only connect what our policy allows.

- **Given** an enabled connector, **when** I turn it on and choose allowed permissions (for example read-only), **then** users see it with only those permissions.

### TF-23 Connect my own account (consent) · Must · 5 pts
**As an** end user, **I want to** connect my CRM account to Nimbus AI **so that** the assistant can use my CRM data.

- **Given** the connector is on for my tenant, **when** I click Connect, **then** I see what Nimbus AI will access and am taken to the CRM's own consent screen.
- **Given** I approve, **when** I return, **then** the connection shows "Active".
- **Given** I cancel, **when** I return, **then** nothing is connected and I see "Connection cancelled".

### TF-24 MCP file storage connector · Must · 8 pts
**As an** end user, **I want to** connect a file storage service through an MCP connector **so that** the assistant can find and read my documents.

- **Given** I have consented, **when** I ask the assistant about a document, **then** it can search and read only files I have access to.

### TF-25 See and revoke my connections · Must · 3 pts
**As an** end user, **I want to** see all my connections and remove any of them **so that** I stay in control of my data.

- **Given** I open My connections, **when** I click Disconnect, **then** access stops immediately and stored tokens are deleted.

### TF-26 Handle revoked or expired consent · Should · 3 pts
**As an** end user, **I want to** be told when a connection stops working **so that** I can reconnect.

- **Given** consent was revoked in the external tool or the token expired, **when** the assistant needs that tool, **then** it says it can't access it and shows a Reconnect button.

### TF-27 Notify users when admin disables a connector · Should · 2 pts
**As an** end user, **I want to** know when my company turns off a connector **so that** I understand why the assistant can't use it.

- **Given** the Tenant Admin turns a connector off, **when** it is saved, **then** affected users are notified and their connections are paused.

---

## E5 – Tenant Admin home

### TF-28 Home page summary · Must · 5 pts
**As a** Tenant Admin, **I want** a home page with key numbers **so that** I see the state of my tenant at a glance.

- **Given** I open the home page, **then** I see setup progress, active users (last 30 days), pending invitations and connectors in use, using data the platform already collects.

### TF-29 Admin activity log · Should · 3 pts
**As a** Tenant Admin, **I want** a log of admin actions **so that** I can answer "who changed this?".

- **Given** any admin action (invite, role change, connector change), **when** it happens, **then** it is listed with who, what and when, newest first.

### TF-30 Export user list · Could · 2 pts
**As a** Tenant Admin, **I want to** export the user list as CSV **so that** I can share it with HR or audit.

- **Given** I click Export, **then** I download a CSV with name, email, role, status and last sign-in.
