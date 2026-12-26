# Medical Affairs Studio: AI Medical Writing Platform

[← All projects](../../README.md)

**Drafts protocols, Investigator's Brochures, consent forms and clinical study reports in the sponsor's own Word template, from approved sources only, with every number traced back to its page.**

![Next.js](https://img.shields.io/badge/Next.js-000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?logo=claude&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel&logoColor=white)

> **About this project:** my own product. The source code is in a private repository. Screenshots use a made-up study. A public demo runs at [medical-affairs-platform.vercel.app/try](https://medical-affairs-platform.vercel.app/try).

## At a glance

|  |  |
| --- | --- |
| Documents | Protocol, synopsis, IB, ICF, patient information sheet, CSR, SAP |
| Regulations | ICH, CDSCO, with FDA and EU overlays |
| Works in | Browser editor and a Word add-in |
| Stack | Next.js 16, Supabase, pg_cron job queue, Claude API |

## The problem

Protocols, IBs, consent forms and study reports take medical writers weeks of copying from source documents into sponsor templates. Numbers drift between sections, missing facts stay hidden, and general AI tools invent text that can't be traced to a source, which is unusable in a regulated document.

## How it works

1. Upload sources: protocol, SAP, tables, listings and figures (PDF, Word, Excel, CSV, SAS outputs). Scanned pages are read with OCR
2. Pick or import the sponsor's house template. Word files keep their exact layout
3. Plan each section: sources are suggested by meaning and the writer approves the plan
4. Draft: each section is written from its approved sources with passage-level citations. MISSING, CONFLICT and CHECK markers become tracked issues
5. Review in the browser or in Word: ask for a revision, accept or reject tracked changes, click a number to see its source page
6. QC: rule checks plus an AI review against regulatory checklists. Open critical issues block approval
7. Freeze a version, collect author and approver signatures, export Word or PDF with the audit bundle

## Design decisions

| Decision | Why |
| --- | --- |
| Every section is stored as append-only revisions with a SHA-256 hash | A full audit trail of who changed what, which inspectors expect |
| AI drafts only from approved source passages | No invented text: every sentence points to a source |
| Numbers, citations and abbreviations are checked in code, not by the AI | Deterministic checks catch drift that a model can miss |
| Sample size comes from a calculator in code | The AI never does the statistics |
| Background jobs run on pg_cron | Long drafting and QC runs never block the writer |


## Architecture

```mermaid
flowchart LR
    W[Medical writer] --> A["Web app + Word add-in<br/>Next.js 16, Tiptap, Office.js"]
    A --> D[("Supabase Postgres<br/>sections, revisions, citations, issues, signatures")]
    D --> J["Job queue<br/>pg_cron every minute"]
    J --> C["Claude API<br/>classify, draft, QC, review"]
    J --> E["Evidence sources<br/>PubMed, Europe PMC, ClinicalTrials.gov"]
    C --> D
    A --> X[Word, PDF and audit bundle]
```

## Screenshots

| | |
| --- | --- |
| ![Word add-in: four CSR sections drafted with live progress, numbers coloured by the file they came from](assets/word-drafting.webp) | ![Click a number to see the table and page it came from; a missing fact is flagged for the writer](assets/source-tracing.webp) |
| Word add-in: four CSR sections drafted with live progress, numbers coloured by the file they came from | Click a number to see the table and page it came from; a missing fact is flagged for the writer |
