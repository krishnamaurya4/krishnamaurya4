# Clinical Budget & Forecasting Platform for CROs

[← All projects](../../README.md)

**A finance platform for Contract Research Organisations: from sponsor enquiry and study budget through approval, site budgets and payments to monthly reforecasts, revenue, cash and what-if scenarios. Each CRO gets its own white-labelled installation.**

![Next.js](https://img.shields.io/badge/Next.js_16-000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel&logoColor=white)

> **About this project:** the source code is in a private repository. This README explains what the platform does and how it's built.

## Why I built it

Before moving into AI, I spent 10 years in clinical research, including as a founding member and project manager of a CRO. Study budgets, site payments and forecasts there lived in spreadsheets passed between business development, project managers and finance. This platform puts the whole money side of a study in one place, with the right view for each role.

## At a glance

| | |
| --- | --- |
| Roles | Admin, Project Manager, CRA, with configurable role permissions |
| Database | 66 tables across 21 migrations, with row-level access rules |
| Tests | 206 automated tests across 22 test files |
| Deployment | One installation per CRO: its own database, domain, logo and colours |

## The study money journey

```mermaid
flowchart LR
    A[Sponsor enquiry] --> B[Sponsor budget<br/>versions & comparison]
    B --> C[Approval & margin]
    C --> D[PM budget & lump sum]
    D --> E[Site budgets<br/>from the visit schedule]
    E --> F[Payments to sites]
    F --> G[Actuals & accruals]
    G --> H[Monthly reforecast<br/>EAC = actuals + accruals + ETC]
    H --> I[Revenue, invoices & cash]
    H --> J[What-if scenarios<br/>& change orders]
    I & J --> K[Month close & reports]
```

## What it covers

| Area | What it does |
| --- | --- |
| Enquiries | Sponsor enquiries tracked through stages to an approved study |
| Sponsor budgets | Budget sheets with versions, side-by-side comparison and a printable proposal |
| Approval & margin | Admin approval and company margin, hidden from PMs and CRAs |
| PM budget | Internal delivery budget from the staff plan and cost rates, with baselines |
| Site budgets | Generated from the schedule of assessments (one line per visit with a cost) |
| Payments | Site payments, payees, settlements and finance attachments |
| Actuals | Posted costs and open accruals, with reversals tracked |
| Forecasting | Monthly reforecast versions with approval; the approved one is the forecast in force |
| Revenue & cash | Billing milestones, sponsor invoices, receipts, ageing and a cash forecast, kept separate from revenue |
| Scenarios | What-if changes to future months (delay, extension, change orders) without touching approved data |
| Change orders | Cost and revenue impact, and a check for change orders missing from the forecast |
| Overhead | Shared company costs pooled and allocated to studies each month |
| Capacity | Department staff time available against time booked, with over- and under-booked people flagged |
| Governance | Month close, data checks across studies and a full audit log |
| Multi-currency | Exchange rates, tax rates and a rate card |
| Integrations | Optional Google and Zoho connections, Excel import and export |

## Engineering highlights

- **The database is the source of truth.** Forecast, delivery-plan and overhead figures are calculated in the database, and the app uses the same rules to explain them on screen.
- **Role-scoped data.** A PM sees only their projects and never the sponsor price or company margin; a CRA sees only their sites. A switched-off user loses access immediately.
- **Safe editing.** Budget locks and baselines, and a warning when two people edit the same budget.
- **Built for real deployment.** Step-by-step install, backup and restore, and upgrade and rollback guides for each CRO installation.
- **Tested.** 206 automated tests on the money logic: forecasts, revenue, scenarios, overhead, capacity, version comparison and more.

## My role

Product design and full-stack build, drawing on my CRO project management background: data model, access rules, finance logic, UI, tests and deployment documentation.

## Tech stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Supabase (PostgreSQL, Auth, Storage) · Vercel
