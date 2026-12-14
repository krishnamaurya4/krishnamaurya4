# Welfare & Emergency Command Centre

[← All projects](../../README.md)

**A private, bilingual (English and Marathi) web app that replaced scattered WhatsApp groups and spreadsheets for a 550+ member police officers' association: emergency appeals, verified direct contributions, WhatsApp reminders and year-wise financial reports.**

![Next.js](https://img.shields.io/badge/Next.js_15-000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp_Cloud_API-25D366?logo=whatsapp&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?logo=pwa&logoColor=white)

> **About this project:** the source code is in a private repository and the client is not named. This README explains what was built and how it works. Screenshots use test data, with names and contact details blurred.

![Command centre overview](assets/hero.webp)

## At a glance

| | |
| --- | --- |
| Members | 550+ officers across 25 training squads |
| Region | Maharashtra & Goa, India |
| Languages | English and Marathi |
| Status | Deployed in production |

## The problem

The association supports members and families through medical, legal and other emergencies. Before this app:

- Emergency appeals were posted across dozens of uncoordinated WhatsApp groups, so urgent messages were missed
- Contributions were tracked in spreadsheets with duplicate entries and no verification
- Nobody could see who had read an appeal
- Bank, nominee and medical details were shared openly
- Multi-year reconciliation was done by hand

## What I built

A mobile-first Progressive Web App where every financial figure comes from verified records and every admin action is audited.

| Module | What it does |
| --- | --- |
| Officer directory | Searchable directory of 550+ officers, each locked to their original squad (1–25) |
| Onboarding | Self-registration with mobile and email validation, and bulk Excel/CSV import with a dry-run preview |
| Roles & privacy | Admin-created logins; separate welfare, finance, communication and squad roles; bank, nominee and medical records visible only to authorised admins |
| Emergency appeals | Medical, legal and family appeals with two-admin approval before going live |
| Direct contributions | Members pay the beneficiary directly by UPI or bank transfer; no funds are pooled |
| Payment verification | UTR reference and receipt upload, finance-admin verification, duplicate UTRs blocked |
| WhatsApp alerts | Broadcasts with separate delivery and acknowledgement tracking, auto-reminder after 2 days |
| Reports | Year-wise Excel workbooks and PDF reports from verified entries only |
| Repayments | Voluntary partial repayments, returned pro-rata to contributors or redirected to another appeal |

## How an appeal flows

```mermaid
flowchart TD
    A[Welfare admin creates appeal] --> B{Second admin approves?}
    B -- No --> A
    B -- Yes --> C[Appeal goes live]
    C --> D[WhatsApp broadcast + in-app alert]
    D --> E{Acknowledged within 2 days?}
    E -- No --> F[Automatic reminder, sent once]
    E -- Yes --> G[Member pays beneficiary directly<br/>by UPI or bank transfer]
    F --> G
    G --> H[Member uploads UTR + receipt]
    H --> I{Finance admin verifies<br/>duplicate UTR check}
    I -- Duplicate --> J[Blocked]
    I -- Valid --> K[(Verified ledger)]
    K --> L[Year-wise Excel / PDF reports]
```

## Engineering highlights

- **Integrity first:** reports and totals are built only from verified ledger rows, never from unverified submissions.
- **No double counting:** duplicate UTR references are rejected automatically.
- **Idempotent reminders:** each member gets at most one reminder per appeal.
- **Flexible WhatsApp:** works with the Meta WhatsApp Cloud API, Indian providers (Interakt, Gupshup, WATI, Twilio) or one-click links, plus a sandbox mode for testing.
- **Privacy by role:** sensitive records sit behind role-based access with an audit trail of every admin action.

## Screenshots

| | |
| --- | --- |
| ![Dashboard](assets/command-centre-dashboard.webp) | ![Problem and solution](assets/problem-solution.webp) |
| Live command centre (test data) | From scattered groups to one command centre |
| ![Directory and security](assets/directory-security.webp) | ![Appeals and UTR](assets/appeals-utr.webp) |
| Directory, registration and admin security | Appeals, direct UPI transfer and UTR verification |
| ![WhatsApp reminders](assets/whatsapp-reminders.webp) | ![Reports and repayments](assets/reports-repayments.webp) |
| WhatsApp broadcasts and 2-day reminders | Year-wise reports and repayments |

## My role

Lead full-stack developer and system architect: data model, authentication and role-based access, appeal and verification workflows, WhatsApp integration, Excel and PDF reporting, repayment engine and deployment.

## Tech stack

Next.js 15 · TypeScript · Tailwind CSS · Supabase (PostgreSQL, private storage) · ExcelJS · WhatsApp Cloud API · Vercel

---

**Full case study with a walkthrough video:** [krishna-portfolio-v87k.vercel.app/projects/police-welfare-command-centre](https://krishna-portfolio-v87k.vercel.app/projects/police-welfare-command-centre/)

Built by **Krishna Maurya**, AI Automation Engineer · [Portfolio](https://krishna-portfolio-v87k.vercel.app)
