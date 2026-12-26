# LinkedIn Outreach and AI Replies With a Human in the Loop

[← All projects](../../README.md)

**Sends personalised LinkedIn invites and openers to CRM leads, replies with AI using the full chat history, follows up when there is no answer and hands the conversation to a person when it needs one.**

![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Zoho CRM](https://img.shields.io/badge/Zoho_CRM-E42527?logo=zoho&logoColor=white)
![Unipile](https://img.shields.io/badge/Unipile-111)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?logo=googlesheets&logoColor=white)

> **About this project:** the workflows and prompts are in a private repository and the client is not named.

## At a glance

|  |  |
| --- | --- |
| Tools | n8n, Unipile (LinkedIn API), Zoho CRM |
| Replies | AI with the full conversation history |
| Follow-ups | Two, only when there is no reply |
| Hand-off | Escalates to a person past a reply limit |

## The problem

Hundreds of CRM leads were never contacted on LinkedIn, and the ones who were got inconsistent messages and no follow-up.

## Workflow

| Stage | Trigger | What happens |
| --- | --- | --- |
| Invite | New lead with a LinkedIn URL | Reads the profile, writes and sends a personalised invite |
| Opener | Invite accepted | Sends the opening message |
| Reply engine | New message | Reads the full history; AI replies or routes to a person |
| Follow-up | Schedule | Sends the first and second follow-up when there is no reply |

## Results

- CRM leads that were never contacted now get a personalised invite and opener automatically
- Replies are answered in context, using the whole conversation
- Conversations that need a person are handed over, never left hanging

## Architecture

```mermaid
flowchart LR
    Z[(Zoho CRM leads)] --> N[n8n]
    N --> U["Unipile<br/>LinkedIn API"]
    N --> O["OpenAI<br/>invites and replies"]
    U -->|new message| N
    N -->|over reply limit| H[Person takes over]
    N --> G[(Sheets tracking)]
```

## Video walkthrough

[![LinkedIn outreach automation: video walkthrough](https://img.youtube.com/vi/xMv5s29sua0/hqdefault.jpg)](https://www.youtube.com/watch?v=xMv5s29sua0)

Full walkthrough of the LinkedIn outreach automation (15:15)

## Screenshots

![LinkedIn outreach: invite, opener, AI reply and hand-off](assets/overview.jpg)

LinkedIn outreach: invite, opener, AI reply and hand-off
