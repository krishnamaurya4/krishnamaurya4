# 24/7 Overseas Jobs Enquiry Voice Agent (Hindi · English · Marathi)

[← All projects](../../README.md)

**An inbound voice agent for SAB International, an overseas recruitment consultancy. It answers vacancy enquiries around the clock from a live vacancy sheet, checks each caller's eligibility and passes only genuine, able-to-pay candidates to the office team.**

![Sarvam AI](https://img.shields.io/badge/Sarvam_AI-1a1a2e)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?logo=googlesheets&logoColor=white)

> **About this project:** the prompts and workflows are in a private repository. Built as the technical developer for an AI agency.

## At a glance

| | |
| --- | --- |
| Languages | Hindi, English and Marathi |
| Availability | 24/7 |
| Placements | Overseas jobs (for example Mauritius, Albania, Qatar) and a Learn & Earn student program |
| Status | Live |

## The problem

Ads brought a flood of calls about specific vacancies, salaries and eligibility, at all hours and in several languages. Staff couldn't remember every vacancy's details, and much of their time went on callers who didn't meet the criteria or couldn't pay for the service.

## How a call flows

```mermaid
flowchart TD
    A[Candidate calls the enquiry line] --> B[Chooses Hindi, English or Marathi]
    B --> C{Which vacancy?}
    C -- Code --> D[Code normalised<br/>AGN 0126 → AGN0126]
    C -- Country or role --> E[Searched as given]
    D --> F[n8n searches the live vacancy sheet]
    E --> F
    F --> G{Meets the criteria?}
    G -- No --> H[Other matching roles offered]
    G -- Yes --> I[Salary in local currency + approx. rupees,<br/>benefits, process time]
    I --> J{Interested and able to pay?}
    J -- Yes --> K[Urgent callback for the office team]
    J -- No --> L[Polite close, no pressure]
    K & L --> M[n8n: recording to Drive,<br/>lead row for the team]
```

## Agent design

| Choice | How it's set up | Why |
| --- | --- | --- |
| Live vacancy data | Every salary, fee and visa rule comes from the current sheet | The team updates one sheet; the agent is always current |
| Salary in two currencies | Sheet currency in full, then approx. Indian rupees | Callers think in rupees |
| Natural regional speech | Spoken Hinglish and Marathi, no Hindi words on Marathi calls | Bookish or mixed language sounds fake |
| Respectful forms | Plural aap / tumhi throughout | Men and women call the same line |
| Never re-ask | Anything already said counts, even on a new search | Repeated questions lose callers |
| Screening | Paid service explained up front, ability to pay asked once | The office team calls only genuine leads |

## Edge cases handled

| Situation | Handling |
| --- | --- |
| Vacancy code said with spaces or dashes | Normalised before searching |
| Caller switches to another role or country | New search; details already given are reused |
| Caller doesn't meet the criteria | Told politely; other suitable roles offered |
| Fee or instalment questions | The office team explains instalments; the agent never quotes the split |
| Caller interrupts | Stops at once, answers, then resumes from the same point |

## Screenshots

| | |
| --- | --- |
| ![Vacancy sheet](assets/vacancy-sheet-regular.webp) | ![Learn and Earn sheet](assets/vacancy-sheet-learn-earn.webp) |
| The live vacancy sheet the agent searches | Learn & Earn program tab |
| ![Vacancy search workflow](assets/n8n-vacancy-search.webp) | ![Post-call workflow](assets/n8n-post-call.webp) |
| n8n: webhook → sheet → code filter → result | n8n: recording to Drive, lead row |

## My role

Agent design and prompt, vacancy sheet structure, n8n vacancy-search webhooks, the post-call workflow with recording and lead sheet, and telephony setup.

## Tech stack

Sarvam AI · n8n · Vobiz (telephony) · Google Sheets · Google Drive

---

**Case study with real enquiry call recordings:** [krishna-portfolio-v87k.vercel.app/projects/sab-international-overseas-jobs-agent](https://krishna-portfolio-v87k.vercel.app/projects/sab-international-overseas-jobs-agent/)
