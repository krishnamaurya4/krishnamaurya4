# LuminaMed AI: Research-to-Slide-Deck Platform

[← All projects](../../README.md)

**AI agents search PubMed and other medical libraries, extract the evidence and build editable slide decks where every number links to its source, ready for medical and MLR review.**

![Next.js](https://img.shields.io/badge/Next.js-000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-111)
![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel&logoColor=white)

> **About this project:** my own product, in private beta for medical affairs teams, CME providers, CROs and hospitals.

## At a glance

|  |  |
| --- | --- |
| Users | Medical affairs, CME, CROs, hospitals |
| Engine | Python (FastAPI) for search, screening, checks and export |
| Web app | Next.js 16 slide editor with a chat deck builder |
| Status | Private beta |

## The problem

A medical slide deck means searching several libraries, screening papers, copying numbers by hand and formatting references, then waiting for medical and MLR review. General AI deck tools invent statistics and citations, which no medical reviewer can accept.

## How it works

1. Write a brief; the planner proposes a research plan and runs the searches
2. The engine searches PubMed, Europe PMC, OpenAlex, Semantic Scholar, preprints, ClinicalTrials.gov, openFDA, DailyMed, ChEMBL and UniProt, then removes duplicates and screens
3. Evidence is extracted with exact passages, graded, and checked for duplicates and conflicts
4. The deck is written with linked citations; every number must match its cited source
5. Edit slides by hand or through chat; each change is checked in Python
6. Submit for medical and MLR approval, then export PowerPoint or PDF with formatted references

## Design decisions

| Decision | Why |
| --- | --- |
| Models routed per task through OpenRouter | Strong models where quality matters, free models only for low-risk work |
| Statistics and number checks in Python | The AI never computes or rounds a figure |
| Row-level security for organisations, roles, projects, decks, versions and approvals | Each team sees only its own evidence and decks |
| Approval workflow before export | Matches how medical and MLR review works in pharma |


## Architecture

```mermaid
flowchart LR
    U[Medical writer or CME team] --> W["Web app<br/>Next.js 16 slide editor + chat"]
    W --> P["Python engine<br/>search, screening, checks, export"]
    P --> L["Medical libraries<br/>PubMed, Europe PMC, ClinicalTrials.gov"]
    P --> M["Model router<br/>OpenRouter"]
    W --> D[("Supabase<br/>orgs, evidence, decks, versions, approvals")]
    D --> R[Medical and MLR reviewers]
    P --> X[PowerPoint and PDF]
```

## Screenshots

![Citation-linked slides with medical review status](assets/overview.webp)

Citation-linked slides with medical review status
