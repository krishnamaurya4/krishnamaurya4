# 60-Second AI Setter: Instant Lead Calls & WhatsApp Show-up Sequence

[← All projects](../../README.md)

**Calls every Meta Ads lead within 60 seconds of booking, qualifies them using their own form answers, then sends the call recording, a founder video and timed WhatsApp reminders so they turn up prepared.**

![Sarvam AI](https://img.shields.io/badge/Sarvam_AI-1a1a2e)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?logo=googlesheets&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?logo=whatsapp&logoColor=white)

> **About this project:** the prompts and workflows are in a private repository. Built as the technical developer for an AI agency, for its own lead-generation campaign. The client is not named.

## At a glance

| | |
| --- | --- |
| Speed to lead | Call placed within 60 seconds of booking |
| Follow-up | 5 timed WhatsApp messages up to the meeting |
| Workflows | 3 n8n workflows |
| Status | Live |

## The problem

The founder was paying for Meta Ads, but leads went cold between booking and the meeting. Calls came too late, prospects forgot why they had booked or didn't show up, and the founder walked into calls without knowing the prospect's numbers or real problem.

## How it works

```mermaid
flowchart LR
    A[Meta Ads lead books a slot<br/>+ answers 7 questions] -->|booking webhook| B[n8n: format answers,<br/>work out reminder times, log lead]
    B --> C[AI setter calls<br/>within 60 seconds]
    C --> D{Good time?}
    D -- Busy --> E[Callback window agreed]
    D -- Yes --> F[Discovery anchored on<br/>the lead's biggest challenge]
    F --> G[Plays back problem and impact,<br/>asks who else should join]
    G --> H[n8n post-call: recording to Drive,<br/>transcript to Docs, summary to Sheets]
    H --> I[WhatsApp sequence, checked every minute]
    I --> J[15 min: recording + summary<br/>5 h: founder video<br/>24 h, 1 h, 15 min: reminders]
    J --> K{Meeting completed?}
    K -- Yes --> L[Sequence stops]
```

## Agent design

| Choice | How it's set up | Why |
| --- | --- | --- |
| Speed | Triggered by the booking webhook | The lead still remembers why they booked |
| Form context | All seven answers passed in as known facts | Asking again makes the call feel like a survey |
| Booking treated as settled | Never re-confirms the time | Re-confirming invites cancellations |
| Discovery | Problem → current approach → impact → playback → urgency | The founder walks in knowing the real problem and its cost |
| Decision-makers | Asks who else is involved, invites a partner once | Fewer "I need to check with my partner" delays |
| Honesty | Says it's an AI assistant when asked; no pricing or guarantees | Trust before the founder's call |

## Edge cases handled

| Situation | Handling |
| --- | --- |
| No call recording available | The recording message is skipped; the rest of the sequence runs |
| Meeting booked less than 24 hours away | The 24-hour reminder is skipped |
| Meeting held early | Status set to Completed and no more messages go out |
| Lead is busy or driving | Callback window agreed and the call ends politely |
| Lead asks for the price or a human | No numbers quoted; the founder covers it on the call |
| Lead says "just get to the point" | Discovery stops and the call closes on the booked meeting |

## Screenshots

| | |
| --- | --- |
| ![Qualification form](assets/qualification-form.webp) | ![Instant call workflow](assets/n8n-instant-call.webp) |
| The 7 form answers passed to the agent | Workflow 1: booking → reminder times → call in 60 seconds |
| ![Post-call workflow](assets/n8n-post-call.webp) | ![WhatsApp sequence](assets/n8n-whatsapp-sequence.webp) |
| Workflow 2: recording, transcript, lead row | Workflow 3: five WhatsApp messages on time |

## My role

Agent design and prompt, the booking → n8n → voice calling workflow, the post-call workflow (recording, transcript document, sheet) and the WhatsApp reminder engine, including skip rules and the meeting-status stop.

## Tech stack

Sarvam AI · n8n · Cal.id · Google Drive, Docs and Sheets · AiSensy (WhatsApp)

---

**Case study with real call recordings:** [krishna-portfolio-v87k.vercel.app/projects/coaches-60-second-setter](https://krishna-portfolio-v87k.vercel.app/projects/coaches-60-second-setter/)
