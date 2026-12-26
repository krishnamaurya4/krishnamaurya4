# EC Desk: Ethics Committee Management Platform

[← All projects](../../README.md)

**Hospital ethics committees run clinical trial reviews on paper and email. EC Desk puts study files, the 30-day review clock, meetings, votes, signatures and safety reports in one audited app.**

![Next.js](https://img.shields.io/badge/Next.js-000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Edge Functions](https://img.shields.io/badge/Edge_Functions-3FCF8E?logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel&logoColor=white)

> **About this project:** my own product, built for Indian hospital ethics committees under the New Drugs and Clinical Trials Rules. The screenshots and the public demo use an invented committee.

## At a glance

|  |  |
| --- | --- |
| Users | Chairperson, member secretary, members, investigators |
| Security | Row-level security, append-only audit log, 60-second file links |
| Stack | Next.js 16, React 19, Supabase |
| Demo | [ec-deck.vercel.app](https://ec-deck.vercel.app) (invented committee) |

## The problem

Ethics committees run on paper files, email threads and spreadsheets. The 30-day review deadline is tracked by hand, quorum gaps are found on the day of the meeting, expired GCP certificates go unnoticed, and safety reports, monitoring visits, fees and minutes sit in different places when an inspection comes.

## Workflow

| Stage | Trigger | What happens |
| --- | --- | --- |
| Document check | New submission | Checks the file is complete; acceptance starts the 30-working-day clock |
| Review | File accepted | Reviewer assignment, conflict-of-interest forms, comments and queries to the investigator |
| Meeting | Study ready | Agenda, attendance, quorum by role, votes and minutes |
| Decision and signing | Vote recorded | Decision letter as PDF, signed with signer, time and file fingerprint |
| After approval | Ongoing | Progress reports, SAE reports, site monitoring, CAPA, renewals and archive |

## What makes it different

- Quorum is checked by role (medical scientist, clinician, legal expert, social scientist, lay person) before the meeting, not on the day
- The 30-day board shows working days used, the latest safe meeting date and days left for every study
- Postgres row-level security decides who can see and change each record, not the screens
- Every provider key (email, WhatsApp, SMS, video, eSign) lives in one server-side Edge Function, and each service stays hidden until its keys are added
- Timed alerts for 30-day reviews, SAE reports, monitoring reports, CAPA, expired GCP certificates and quorum risks

## Architecture

```mermaid
flowchart LR
    U[Committee members and investigators] --> A["EC Desk web app<br/>Next.js 16, React 19"]
    A --> D[("Supabase Postgres<br/>row-level security, timers, audit log")]
    A --> F["Private file bucket<br/>60-second signed links"]
    A --> E["Edge Function<br/>all provider keys server-side"]
    E --> P[Email, WhatsApp, SMS, video, eSign]
    D --> S[Member secretary alerts]
```

## Screenshots

| | |
| --- | --- |
| ![Home: studies under review, urgent alerts, next meeting with quorum by role](assets/home-dashboard.webp) | ![30-day review board: working days used and the latest safe meeting date](assets/30-day-review.webp) |
| Home: studies under review, urgent alerts, next meeting with quorum by role | 30-day review board: working days used and the latest safe meeting date |
| ![Sign-in for committee members, with an open demo for visitors](assets/sign-in.webp) |   |
| Sign-in for committee members, with an open demo for visitors |  |
