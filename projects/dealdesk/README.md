# DealDesk: AI Meeting-to-Proposal & Agreement Platform

[← All projects](../../README.md)

**When a sales call ends, DealDesk turns the transcript into a lead record and generates a branded proposal or service agreement in one click.**

![Next.js](https://img.shields.io/badge/Next.js-000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel&logoColor=white)

> **About this project:** the source code is in a private repository. This README explains what was built, how it works and what it does for the business. Screenshots use demo data, with contact details masked.

![DealDesk overview](assets/hero.webp)

## The problem

Agencies and B2B sales teams lose hours after every discovery call:

- Recordings, transcripts and notes are scattered across tools
- Proposals and service agreements are drafted from scratch each time
- Follow-ups slip when nobody tracks which leads are still waiting for a proposal
- Documents end up named `final_v2_FINAL` with no version history

## What I built

A full-stack, mobile-friendly CRM and document automation platform:

| Area | What it does |
| --- | --- |
| Call sync | Every Fathom AI call arrives automatically: recording, full transcript, participants and AI summary |
| Call intelligence | OpenAI extracts pain points, scope, pricing and action items into structured fields |
| Leads | Several calls grouped under one lead, with a table and Kanban pipeline from Discovery to Signed |
| Documents | One-click proposals and service agreements from Google Docs or built-in templates |
| Editor & versions | Edit in the browser, save v1, v2, v3 with change notes, restore any version |
| Export | Branded DOC or PDF with the company logo |
| Follow-up alerts | Notification bell flags leads with no proposal sent after 2 days |
| Access | Admin and team logins |

## Architecture

```mermaid
flowchart LR
    A[Fathom AI call ends] -->|webhook| B[n8n: sync workflow]
    B --> C[OpenAI: extract pain points,<br/>scope, pricing, actions]
    C --> D[(Supabase<br/>leads, meetings,<br/>documents, versions)]
    D --> E[DealDesk web app<br/>Next.js on Vercel]
    E -->|Generate proposal / agreement| F[n8n: document generator]
    F --> G[OpenAI drafts content]
    G --> H[Google Docs template]
    H --> E
    E --> I[Editor, versions,<br/>DOC / PDF export]
```

## How it works

1. A Fathom AI meeting ends and its webhook sends the recording, transcript, participants and summary to n8n.
2. n8n normalises the meeting, detects internal meetings and sales intent, and OpenAI extracts the structured details.
3. DealDesk files the call under the right lead.
4. The team opens the lead and clicks **Generate Proposal** or **Generate Agreement**.
5. n8n drafts the document from a Google Docs template, or a built-in template is used.
6. The draft is edited in the browser, saved as a new version and exported as a branded DOC or PDF.
7. Leads waiting more than 2 days for a proposal are flagged in the notification bell.

## Automation workflows (n8n)

| Workflow | Trigger | What it does |
| --- | --- | --- |
| Fathom → DealDesk sync | Fathom webhook | Normalises meeting data, detects internal meetings and sales intent, extracts the transcript with OpenAI, sends it to DealDesk |
| Proposal generator | Button in DealDesk | Prepares context, drafts with OpenAI, copies and fills the Google Docs template |
| Agreement generator | Button in DealDesk | Same pattern for service agreements, from the call's scope and pricing |

## Before and after

| Before | After |
| --- | --- |
| Call notes scattered across apps | Every call synced under its lead |
| Proposals copied together by hand | Branded drafts generated in one click |
| Forgotten follow-ups | Alerts after 2 days without a proposal |
| No version history | Versions with one-click restore |
| No pipeline view | Table and Kanban from Discovery to Signed |

## Video walkthrough

[![DealDesk: video walkthrough](https://img.youtube.com/vi/vPOnRwsMUNE/hqdefault.jpg)](https://www.youtube.com/watch?v=vPOnRwsMUNE)

Full walkthrough: from meeting notes to proposal and agreement (8:33)

## Screenshots

| | |
| --- | --- |
| ![Leads dashboard](assets/leads-dashboard.webp) | ![Workflow overview](assets/workflow-overview.webp) |
| Leads workspace with pipeline totals and follow-ups | From Fathom call to one-click documents |
| ![Before and after](assets/before-after.webp) | ![Feature suite](assets/feature-suite.webp) |
| Manual follow-up compared with DealDesk | Feature overview |
| ![n8n sync](assets/n8n-fathom-sync.webp) | ![n8n proposal generator](assets/n8n-proposal-generator.webp) |
| n8n: Fathom sync workflow | n8n: proposal generator |

## My role

Product design and full-stack build: Next.js app, Supabase data model and auth, n8n workflows for call sync and document generation, OpenAI extraction, and the editor, versioning, export and notification features.

## Tech stack

Next.js · TypeScript · Tailwind CSS · Supabase (PostgreSQL) · n8n · OpenAI · Fathom AI · Google Docs · Vercel

---

**Full case study with a product walkthrough video:** [krishna-portfolio-v87k.vercel.app/projects/dealdesk-meeting-to-proposal](https://krishna-portfolio-v87k.vercel.app/projects/dealdesk-meeting-to-proposal/)

Built by **Krishna Maurya**, AI Automation Engineer · [Portfolio](https://krishna-portfolio-v87k.vercel.app)
