# Multilingual Patient Support Call Centre: 3 Connected AI Voice Agents

[← All projects](../../README.md)

**A toll-free AI call centre for a pharma patient support program in India. Three voice agents enrol patients in 11 Indian languages, run the diet consultation at the booked time and call back on day 60, with every call logged per patient.**

![Sarvam AI](https://img.shields.io/badge/Sarvam_AI-1a1a2e)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?logo=whatsapp&logoColor=white)

> **About this project:** the prompts and workflows are in a private repository and the client is not named. Built as the technical developer for an AI agency. Screenshots have patient details blurred.

## At a glance

| | |
| --- | --- |
| Languages | 11 Indian languages, including Hindi, Telugu, Marathi, Gujarati, Tamil, Kannada and English |
| Agents | Enrolment (inbound), diet assessment (outbound), day-60 review (outbound) |
| Platform | Sarvam AI + n8n + Cronhooks |
| Status | Live |

## The problem

The program ran on a human call centre. Patients from across India call one toll-free number to enrol, learn about the program, get diet advice and be followed up, in many languages. The team needed receptionists and dietitians for every language and kept hiring and retraining as staff left.

## How the three agents connect

```mermaid
flowchart LR
    subgraph A1[Agent 1: Enrolment, inbound]
      a[Patient calls toll-free number] --> b[Explains program in caller's language]
      b --> c{Enrol?}
      c -- Yes --> d[WhatsApp number, ID proof,<br/>prescription, address]
      d --> e[Books diet consultation slot]
    end
    subgraph A2[Agent 2: Diet assessment, outbound]
      f[Calls at booked slot] --> g{Good time?}
      g -- No --> h[Reschedules automatically]
      g -- Yes --> i[Diet and lifestyle assessment]
      i --> j[Diet plan in patient's language<br/>approved by dietitian, sent on WhatsApp]
    end
    subgraph A3[Agent 3: Day-60 review, outbound]
      k[Calls on day 60] --> l[Plan followed? Symptoms better?]
      l --> m[Feedback saved; dietitian callback if needed]
    end
    e -->|Cronhooks schedule| f
    j -->|day 60| k
    A1 & A2 & A3 --> db[(Patient record by patient ID<br/>transcripts, recordings, data)]
```

## What I built

- Voice platform selection (Sarvam AI, for natural speech and switching across Indian languages)
- Architecture and prompts for all three agents
- n8n workflows for post-call extraction, recordings, Google Sheets and date handling
- A date tool that turns "next Tuesday evening" into an exact date, reads it back and schedules the call with Cronhooks
- Patient-ID logic, so repeat callers update one record instead of creating duplicates
- Connection of every call to the program's existing care dashboard through its MongoDB database

## Safety and edge cases

| Situation | Handling |
| --- | --- |
| Caller switches language mid-call | Agent continues natively in that language |
| A family member calls for the patient | Handled as a caregiver; the relation is noted |
| "Call me next Tuesday evening" | Exact date resolved, read back and scheduled |
| Patient busy at the booked time | New time captured, call rescheduled automatically |
| The same patient calls again | Matched by patient ID, never duplicated |
| Serious symptoms mentioned | Advised to contact their doctor right away |
| Questions about medicines or doses | Redirected to the treating doctor; no medical advice |

## Screenshots

| | |
| --- | --- |
| ![Patient journey](assets/care-crm-patient-journey.webp) | ![Diet plan](assets/diet-plan-hindi-sample.webp) |
| One patient's journey across the three calls | Sample diet plan in Hindi |
| ![Enrolment post-call](assets/n8n-enrolment-post-call.webp) | ![Date handling](assets/n8n-enrolment-date-handling.webp) |
| n8n: enrolment post-call workflow | n8n: date tool |
| ![Outbound call](assets/n8n-diet-assessment-outbound-call.webp) | ![Review post-call](assets/n8n-reassessment-post-call.webp) |
| n8n: starting the diet assessment call | n8n: day-60 review post-call |

## Tech stack

Sarvam AI · n8n · OpenAI · Cronhooks · MongoDB · Google Sheets · WhatsApp · Webhooks

---

**Full case study with call recordings (Hindi enrolment, day-60 review):** [krishna-portfolio-v87k.vercel.app/projects/ibd-patient-support-agents](https://krishna-portfolio-v87k.vercel.app/projects/ibd-patient-support-agents/)

Built by **Krishna Maurya**, AI Automation Engineer · [Portfolio](https://krishna-portfolio-v87k.vercel.app)
