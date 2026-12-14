# ClinTrial Studio: Medical Affairs & ClinOps Suite

[← All projects](../../README.md)

**One workspace for a clinical study team: protocol authoring, AI-assisted study documents, document QC, site monitoring, medical affairs, literature search and an AI assistant that answers from the study's own records. White-labelled for each CRO.**

![Next.js](https://img.shields.io/badge/Next.js_16-000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)

> **About this project:** the source code is in a private repository. This README explains what the platform does and how it's built.

## Why I built it

In clinical research, a study team works across a protocol, dozens of documents, site trackers and medical affairs tasks, usually in separate Word files and spreadsheets. Keeping them consistent takes a lot of manual checking. ClinTrial Studio connects them around one study record, with AI where it saves time and human approval where it matters.

## Modules

| Module | What it does |
| --- | --- |
| Protocol | Author the protocol section by section with AI help, or extract it from an existing PDF; approval before use |
| Documents | Generate study documents from the approved protocol: informed consent in lay language, monitoring plan, safety reporting, a Clinical Study Report shell (ICH E3) and more; edit, version and export |
| Word templates | Upload your own Word templates with placeholders and fill them from study data |
| Document QC | Checks documents against the protocol and flags inconsistencies |
| Sites & Monitoring | Site start-up funnel, enrolment by site, visits, protocol deviations (root cause, CAPA, EC/IRB reporting) and action items |
| Slide Studio | Builds visit slide decks from the study, exported to PowerPoint |
| Medical Affairs | Publications (manuscripts, congress abstracts), medical information responses and literature alerts |
| Literature search | Live search of PubMed, Europe PMC, OpenAlex and ClinicalTrials.gov; pin papers for AI summaries and cite them into documents |
| Ask this study | An AI assistant that answers questions from the study's own records |
| Audit trail review | Review of activity by period and user, with recorded decisions |
| Files | Study file vault |
| Admin | Team and access, white-label branding, AI provider settings, workspace data |

## How it fits together

```mermaid
flowchart TD
    P[Approved protocol] --> D[Study documents<br/>ICF, monitoring plan, CSR shell]
    P --> T[Word templates filled<br/>from study data]
    D --> Q[Document QC<br/>consistency with protocol]
    P --> S[Sites & Monitoring<br/>visits, deviations, actions]
    S --> SL[Slide Studio<br/>PowerPoint decks]
    L[Literature search<br/>PubMed, Europe PMC, OpenAlex,<br/>ClinicalTrials.gov] --> D
    L --> M[Medical Affairs<br/>publications, med info, alerts]
    P & D & S & M --> A[Ask this study<br/>AI answers from study records]
    P & D & S & M --> AU[Audit trail]
```

## Engineering highlights

- **Bring your own AI.** Server-side AI calls with a choice of provider: Anthropic, OpenAI-compatible, Azure OpenAI, Gemini, Groq or a local Ollama model. Keys never reach the browser.
- **Role-based access.** Admin, Medical Writer and ClinOps roles, each seeing only the modules it needs; only Admins and Medical Writers can edit or approve the protocol.
- **Document pipeline.** Reads PDF and Word files, and exports to Word, PDF and PowerPoint.
- **Audit trail.** Changes are recorded with who, what and when, and can be reviewed by period.
- **Reliable saving.** Warns when someone else has edited the same study and retries failed saves.
- **White-label.** Product name, logo, colours, confidentiality label and company name on exports are set per CRO.

## My role

Product design and full-stack build, drawing on my clinical research background: data model, AI integration, document generation and export, monitoring trackers, literature search and access control.

## Tech stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Supabase · docx · jsPDF · PptxGenJS · Mammoth · unpdf · LLM APIs (Anthropic, OpenAI, Azure OpenAI, Gemini, Groq, Ollama)
