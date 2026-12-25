# Personal Development Log — WOLF Resource Planning

Dec 25, 2026 · Tiradet

## At a glance

|  |  |
| --- | --- |
| Project | WOLF Resource Planning & Timesheet (internal system) |
| Role | Full-stack developer, sole developer from prototype to production |
| Period | 29 Oct 2026 – Dec 2026 |
| Live | 27 Nov 2026 |

Private career record. It carries no salaries, client names, server addresses or passwords. The screenshots below are redacted for the same reason, so this file can be used for a CV, a portfolio or an interview.

## The project in one paragraph

The company planned staff, timesheets and project profit in a single HTML prototype that saved data in each user’s browser. I rebuilt it as a secure multi-user web system: a central PostgreSQL database, company SSO login, seven roles enforced on the server, a full audit log, and automated delivery to staging and production. Staff across the company use it for weekly planning, daily timesheets, approvals, leave, and project P/L reporting, in Thai and English.

## What I delivered

Live in 4 weeks against a 20-week plan.

| Measure | Result |
| --- | --- |
| Time to production | 4 weeks (live 27 Nov 2026) against a 20-week plan |
| Commits | 129 over 36 working days, each one user-visible change |
| Code | \~55,000 lines (TypeScript, SQL) across API, web and 3 shared packages |
| Database | 53 versioned migrations, audit triggers on every business table |
| Tests | 72 unit/API test files plus a Playwright end-to-end suite, run on every push |
| Modules | Planning, timesheet, approval, leave and external API, resources, holidays, P/L, dashboards, utilization, project risk, notifications |
| Delivery | CI/CD: push → tests → container images → staging automatically → production with one button |

## The system in screenshots

All 21 screens of the running application, captured 25 Dec 2026, in menu order: Planning, My work, Reports, Admin. Names, email addresses, the client name and internal addresses are blurred, so these are safe to show outside the company.

### Weekly resource plan

The planner allocates many people to a project in one pass: header counters for allocation, people planned, planned hours and people over eight hours a day; a people picker grouped by role with per-group counts; a day selector; and copy-from-previous-week. The counters update as the selection changes.

![Weekly resource plan: counters, project picker, people grouped by role, day selector](img/01-planning.jpg)

### Daily timesheet

Staff log hours against the projects they are planned on, plus other projects where allowed, with OT and a reason. The week strip shows logged against expected hours per day and marks holidays. The approver for the chosen work date is resolved and shown before the entry is saved.

![Daily timesheet: week strip with logged against expected hours, entry form with approver shown](img/02-timesheet.jpg)

### Approvals

Managers approve only the projects they own or back up. Self-approval is blocked on the server, not just hidden in the interface, so the rule cannot be bypassed from the browser.

![Approve timesheets screen, empty queue, with the rule stated in the page](img/03-approvals.jpg)

### Confidentiality gate on financial reports

Cost, margin, utilization and P/L screens sit behind an explicit acknowledgement. The role check runs on the server; the gate is the human layer on top of it.

![Confidential acknowledgement dialog blocking a financial report](img/04-confidential-gate.jpg)

Behind the gate, project profit and loss lists every project with revenue, actual cost, profit, margin percent and planned cost, from cost snapshots frozen at approval. Period tabs run from this week to all time, columns are selectable (13 of 13 shown), and Finance can export cost by entry. Figures and project names are blurred here.

![Project profit and loss report: period tabs, summary tiles and a per-project table, with all figures and project names blurred](img/07-pnl.jpg)

### Resource management

The employee register holds role, planning group, level, type, cost and reporting line, with effective-dated per-person cost. Import and export cover bulk changes, and a filter flags people missing an email address for SSO.

![Resource management: employee register with role, group, level and reporting columns, names and emails blurred](img/05-resources.jpg)

### Integrations (API)

An external REST API lets the HR system read and log leave with scoped API keys: read-only or read-and-log, optional expiry, and an IP allowlist. Every call is written to the audit log, and the page documents its own endpoints.

![Integrations page: API key creation with scopes, expiry and IP allowlist, and endpoint documentation](img/06-integrations.jpg)

### Management dashboard

Projects against their budget, from approved timesheets only. A project-health panel flags the ones needing attention against six checks and scores them; below it, approved hours, mean rate, OT hours and labor cost for the period, a per-project bar of regular against OT hours, a by-job-role table, and a sortable data table.

![Management dashboard: project health panel, period tiles, hours by project and by job role, data table](img/08-mgmt-dashboard.jpg)

### Executive dashboard

A summary for management: revenue, actual cost, profit and margin for the period, every project ranked by budget used with over-budget marked in a second colour, and profit or loss by project beside it.

![Executive dashboard: period tiles, budget-used bars ranked highest first, profit and loss by project](img/09-exec-dashboard.jpg)

### Projects history

Planned man-days, cost and margin against what actually happened, per project, used to price new work. Filters by customer, status and type; each row carries status, planned man-days and actual man-days.

![Projects history: filters, period tiles and a per-project table of planned against actual](img/10-projects-history.jpg)

### Import other costs

Non-labor costs for many projects from one Excel file, checked per project before anything is saved. The page carries its own three-step instructions, a template download, and a worked example of the row format, including costs spread over several periods.

![Import other costs: three-step instructions, template download and a worked example table](img/11-import-other-costs.jpg)

### Import labor cost

Past work from another system, loaded as approved and costed time, up to 3 MB per file. One row per person, date and hours; a radio chooses whether a month’s hours spread over that month’s working days or land on the row’s date. Every import is listed with its file, rows, hours and total, and can be undone.

![Import labor cost: file chooser, month or day spreading option, and the import history with undo](img/12-import-labor-cost.jpg)

### Resource utilization

Hours worked against each person’s capacity, where capacity excludes holidays and approved leave. Quick filters for people at risk, over 100 percent planned, under 80 percent planned, and planned but nothing approved; the table groups by planning group and shows capacity, planned, free, planned percent, approved, actual, OT and logged against approved.

![Resource utilization: capacity tiles, quick filters and a per-person table grouped by planning group](img/13-utilization.jpg)

### Monthly OT

OT per person by pay-type multiplier, for the OT month rather than the calendar month, so the cut-off is respected. Staff see only their own rows.

![Monthly OT: month navigation, OT hours and man-days tiles, approval status and a per-person table](img/14-monthly-ot.jpg)

### Unplanned work

Hours logged on projects that were not in the weekly plan, which is how a project that was never planned, is missing people, or drew people from elsewhere shows up. Each row names the project, the unplanned hours, who logged them and the reasons given.

![Unplanned work: period tabs, unplanned hours, projects and people tiles, and a per-project table with reasons](img/15-unplanned-work.jpg)

### Who is on leave

Everyone’s leave and WFH from the timesheet, pending and approved, with unpaid entries called out. List, calendar and unpaid-leave views, filtered by group and type, with a CSV export.

![Who is on leave: list, calendar and unpaid tabs, period filters and the day's leave tiles](img/16-who-on-leave.jpg)

### Sync employees

Employee data read from Microsoft Entra, read-only and only when an admin presses the button, so nobody is deleted by a background job. The page checks its own configuration first and names exactly which Entra app settings are missing, rather than failing silently. Changes are previewed before Sync is pressed.

![Sync employees: read-from-Entra and export buttons, with a warning naming the missing app settings](img/17-sync-employees.jpg)

### Timesheet settings

Month-by-month period locks: a locked month takes no new, edited or approved entries unless it is unlocked again, with a reason. OT policy and the OT cut-off day sit below.

![Timesheet settings: a year of monthly periods with open status and a lock button on each](img/18-timesheet-settings.jpg)

### Other cost categories

Categories for a project’s non-labor costs in the P/L. Each has a Thai and an English name, a code used by the Excel import, and a field type. Categories in use can be hidden but not deleted, so historic costs keep their category.

![Other cost categories: add-category form and a reorderable table with code, field, usage count and status](img/19-cost-categories.jpg)

### Users and roles

The permission matrix itself: a row per user, a column per role, set by ticking. People sign in with SSO using their email, so accounts are managed here rather than created with passwords. Users can be deactivated, never deleted, which keeps the audit trail intact. The last-login column shows who actually uses the system.

![Users and roles: active, deactivated and all tabs, with a tick matrix of users against roles and last login](img/20-users-roles.jpg)

### Approval emails

A daily summary to each approver on working days, sent only to people with something waiting, with a configurable send time and an overdue threshold. Test-send and send-now buttons, and a log of the last 100 emails with recipient, items and delivery status.

![Approval emails: daily summary settings, test and send buttons, and the sent-email log with status](img/21-approval-emails.jpg)

### Seasonal themes

The WOLF logo gains an accessory and the background changes in each season, by date in the company’s time zone, and is left plain for anyone who turns reduced motion on. Christmas, New Year, Chinese New Year and Songkran each have a preview and a try-it-across-WOLF link.

![Seasonal themes: four season cards with logo previews, dates and status](img/22-seasonal-themes.jpg)

## Responsibilities

- Gathered requirements from the prototype, the Thai user manual and users: PMO, Finance, PMs, HR and executives.
- Designed the architecture, the data model and the role and permission matrix.
- Wrote the backend, frontend, database migrations, tests, Docker setup and CI/CD pipeline.
- Migrated 9 months of historic spreadsheet records and reconciled them cell by cell.
- Deployed and ran production: releases, backups, database copies between environments, incidents.
- Wrote the developer guide, design, deployment, CI/CD, API spec, user manual and handover log.
- Met users weekly and turned feedback into releases, often within a day.

## Skills I used and grew

| Area | What I did with it | Level now |
| --- | --- | --- |
| TypeScript monorepo (pnpm) | Shared types, validation schemas and business rules used by both API and web | Confident |
| NestJS + Fastify | REST API, global permission guard, sessions, CSRF, API keys for other systems | Confident |
| React, TanStack Router/Query, Tailwind v4 | Large data grids, slide-in panels, Thai/English i18n, light and dark design system | Confident |
| PostgreSQL | Hand-written migrations, audit triggers, restricted app role, effective-dated data | Confident |
| Auth and security | OIDC SSO with PKCE (Microsoft Entra), server sessions, least-privilege DB roles | Solid |
| Microsoft Graph | Daily approval email, employee sync from Entra | Working knowledge |
| Testing | Vitest on PGlite (Postgres in WASM, no Docker), Playwright e2e with page objects | Solid |
| Docker, Nginx, Linux | Compose stacks for production and staging on one server, backups, restore | Solid |
| GitHub Actions | Self-hosted runner, GHCR images, gated production promotion, Teams notifications | Solid |
| AI-assisted development | Claude Code daily for design reviews, code, tests and docs; learned to give precise specs and verify output | Strong |

**Non-technical**

- Turning vague requests into clear rules, for example who approves time when a project has no PM.
- Explaining cost, margin and utilization rules to Finance and executives and getting sign-off.
- Owning production alone: backing up before every change and writing things down.
- Writing bilingual documentation and user-facing text.

## Hardest problems I solved

Five STAR answers, ready for interviews.

### 1. Old costs changed whenever a rate changed

- **Situation:** in the prototype, editing a day rate silently rewrote the cost of every past month.
- **Task:** make approved cost final and auditable, while still letting Finance correct mistakes.
- **Action:** froze a cost snapshot at the moment of approval; reports read only snapshots; Finance got an explicit, audited recalculate action instead of a hidden side effect.
- **Result:** past P/L figures stay stable, and every correction is traceable to a person and a reason.

### 2. Production releases on a GitHub plan without approval gates

- **Situation:** GitHub’s required reviewers for deployments needs Enterprise on private repositories.
- **Action:** built a separate promote-to-production workflow, allowed only for a named list of users, that deploys exactly the version staging runs, backs up the database first, migrates and health-checks, and posts a Teams card with a promote button.
- **Result:** safe one-click releases, no extra licence cost, and a rollback path.

### 3. Migrating 9 months of spreadsheet history

- **Situation:** monthly sheets held man-days per person per project, with inconsistent names, layouts and errors.
- **Action:** agreed spreading and rounding rules with the business, mapped names and sub-projects, imported the records as approved with snapshots, and reconciled every month against the sheet before reporting.
- **Result:** P/L had real history from day one of go-live, and every exception was written down.

### 4. Approval routing that matches real life

- **Situation:** PMs change mid-project, some projects have no PM, and people go on leave.
- **Action:** routed approval by the PM on the work date, added backup approvers and report-to fallbacks, and blocked self-approval on the server rather than in the UI.
- **Result:** every entry has exactly one correct approver, and the rule cannot be bypassed from the browser.

### 5. Fast, reliable tests without Docker

- **Action:** ran the real SQL migrations, triggers and constraints in PGlite inside the test process.
- **Result:** the full suite runs on any laptop and in CI, and catches database-level bugs that mocks would miss.

## Mistakes and lessons learned

- **Tooling surprises cost real time.** Git Bash rewrote container paths and a database restore failed silently. Check the result of every data operation by row count, not just the exit code.
- **Config copies drift.** Server compose files were copies, so one release missed new settings. Keep one source of truth, or check for drift in the deploy script.
- **Moving fast creates follow-up work.** Shipping in 4 weeks meant later rework on routing and leave. Agree the open business decisions earlier, in writing.
- **Convenience against security.** I left staging open with a test login to speed up user testing. Protect it from the start with an IP allowlist or SSO, and mask sensitive data in copies.
- **Small commits pay off.** One user-visible change per commit made release notes, rollbacks and handover easy.

## CV bullets

- Rebuilt a browser-only resource-planning prototype into a production multi-user system (NestJS, React, PostgreSQL) used company-wide; live in 4 weeks against a 20-week plan.
- Designed role-based security with Microsoft Entra SSO, server-enforced permissions for 7 roles, and a tamper-resistant database audit log.
- Built a CI/CD pipeline on GitHub Actions with a self-hosted runner, container registry, automatic staging and gated one-click production releases with backup and health check.
- Implemented timesheet approval, cost snapshots and project P/L that keep historic figures accurate when rates change.
- Migrated and reconciled 9 months of historic spreadsheet data into the new system.
- Delivered an external REST API with scoped API keys for HR-system leave integration.
- Wrote 70+ automated test files (Vitest on in-process Postgres, Playwright e2e) and bilingual Thai/English documentation.

## What I want to do next

Draft targets, based on where this project left gaps. Edit them to match what you actually want.

| Goal | Why it follows from this project |
| --- | --- |
| A role with a team, not sole ownership | I carried design, build and production alone; the next step is code review, shared standards and mentoring |
| Managed cloud rather than one Linux server | Compose on a single host worked, but scaling, failover and backup were all manual |
| Observability and on-call practice | I ran production with backups and health checks, but no metrics, tracing or alerting worth the name |
| System design at larger scale | The data model and permission matrix were my design decisions; I want to make them against real load and a review audience |
