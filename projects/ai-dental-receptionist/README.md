# AI Dental Receptionist with Live EMR Booking (Open Dental & Eaglesoft)

[← All projects](../../README.md)

**A voice receptionist that answers dental clinic calls 24/7 and books, reschedules and cancels appointments directly in the live EMR during the call. Delivered for two clinics on two different EMRs.**

![Retell AI](https://img.shields.io/badge/Retell_AI-111?logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000?logo=elevenlabs&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![Airtable](https://img.shields.io/badge/Airtable-18BFFF?logo=airtable&logoColor=white)

> **About this project:** the workflows and prompts are in a private repository. This README explains what was built and how it works. The Open Dental screenshots come from a demo database.

## At a glance

| | |
| --- | --- |
| Deployments | 2 clinics (USA and Canada) |
| EMRs | Open Dental (direct API) and Eaglesoft (through the Kolla connector) |
| Coverage | 24/7 |
| Missed calls | Near zero at both clinics |

## The problem

Calls went unanswered at peak hours and after close, and front desks spent the day re-keying bookings, reschedules and routine questions. The second clinic had the same problem on Eaglesoft, which has a completely different API and data model from Open Dental.

## What the agent does

- Handles new and existing patients differently: existing patients are looked up, new patients have their details captured
- Reads live availability from the EMR and offers alternatives if a slot is taken
- Books, reschedules and cancels in the EMR before the call ends
- Says "booked" only after the EMR confirms the record exists
- Transfers to the front desk when a caller needs a person
- Saves the transcript, sentiment and an AI summary after every call

## Architecture

```mermaid
flowchart LR
    P[Patient calls] --> V[Voice receptionist<br/>Retell AI / ElevenLabs]
    V -->|function calls| N[n8n: one workflow per action]
    N --> O[Open Dental API]
    N --> K[Kolla connector] --> E[Eaglesoft]
    O --> N
    E --> N
    N -->|success or error| V
    V -->|needs a person| F[Front desk transfer]
    V -->|after the call| A[(Airtable:<br/>transcript + AI analysis)]
```

## Design decisions

| Decision | Why |
| --- | --- |
| One n8n workflow per action (create patient, check slots, book, reschedule, cancel, get patient, get appointments) | Each tool is small, testable and returns a clear success or error |
| Confirm only after EMR success | Prevents "phantom bookings" the clinic never sees |
| Clinic's local time zone for all slot logic | A one-hour time-zone slip books the wrong slot |
| Separate integration per EMR, same conversation | The EMRs genuinely differ; forcing one mapping would break both |

## Edge cases handled

| Situation | Handling |
| --- | --- |
| Requested slot taken during the call | Live availability re-checked, alternatives offered |
| Different EMR data model | Separate workflow architecture per EMR |
| Caller needs a human | Live transfer to the front desk |
| Caller interrupts or changes their mind | Conversation designed for interruptions |

## Screenshots

| | |
| --- | --- |
| ![Open Dental schedule](assets/opendental-schedule.webp) | ![Retell flow](assets/opendental-retell-flow.webp) |
| Bookings appearing on the Open Dental schedule (demo database) | Conversation flow: new or existing patient → book, reschedule, cancel |
| ![n8n workflows](assets/opendental-workflows.webp) | ![Create booking](assets/opendental-create-booking.webp) |
| One n8n workflow per action | Create booking with an error path |
| ![Eaglesoft availability](assets/eaglesoft-check-availability.webp) | ![Post-call](assets/eaglesoft-post-call.webp) |
| Eaglesoft availability in the clinic's local time | Post-call transcript and AI analysis to Airtable |

## My role

Voice agent development, EMR integration, n8n workflow automation, testing and deployment for both clinics.

## Tech stack

Retell AI · ElevenLabs · n8n · OpenAI · Open Dental API · Eaglesoft (Kolla) · Airtable

---

**Full case study with a live booking video and patient call recordings:** [krishna-portfolio-v87k.vercel.app/projects/dental-receptionist-opendental-eaglesoft](https://krishna-portfolio-v87k.vercel.app/projects/dental-receptionist-opendental-eaglesoft/)

Built by **Krishna Maurya**, AI Automation Engineer · [Portfolio](https://krishna-portfolio-v87k.vercel.app)
