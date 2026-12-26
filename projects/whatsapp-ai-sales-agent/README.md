# WhatsApp AI Sales Agent for Meta Ads Leads

[← All projects](../../README.md)

**Every Meta Ads lead gets a WhatsApp message the moment the form is submitted, then an AI sales agent with memory keeps the conversation going and hands over to a person in Chatwoot when needed.**

![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?logo=whatsapp&logoColor=white)
![Meta Lead Ads](https://img.shields.io/badge/Meta_Lead_Ads-0467DF?logo=meta&logoColor=white)
![Chatwoot](https://img.shields.io/badge/Chatwoot-1F93FF)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)

> **About this project:** the workflows and prompts are in a private repository and the client is not named.

## At a glance

|  |  |
| --- | --- |
| Channel | WhatsApp Cloud API |
| Inbox | Chatwoot, shared with the sales team |
| Speed | First message seconds after the lead form |
| Hand-off | AI-triggered or customer-triggered |

## The problem

Ads brought in leads but follow-up was slow. WhatsApp replies were manual, inconsistent and in one language, with no dashboard and no clean way to hand a chat to a person.

## How it works

**Workflow 1, new lead:** Facebook Lead Ads, then the Chatwoot contact is checked or created, then a personalised WhatsApp template goes out.

**Workflow 2, live chat:** the AI sales agent answers with the conversation history, every action passes a validate-and-guard step, and the chat is handed to a person in Chatwoot when the AI or the customer asks.

## Edge cases handled

| Situation | Handling |
| --- | --- |
| AI proposes a wrong action | The validate-and-guard step blocks it before it is sent |
| Customer asks for a person | Chat labelled needs-human, hand-off message sent, assigned in Chatwoot |


## Architecture

```mermaid
flowchart LR
    M[Meta Lead Ads] --> N[n8n]
    N --> C[(Chatwoot contact)]
    N --> W[WhatsApp Cloud API]
    W <--> A["AI sales agent<br/>with memory"]
    A --> G{Validate and guard}
    G -->|safe| W
    G -->|needs a person| H[Human agent in Chatwoot]
```

## Video walkthrough

[![WhatsApp AI sales agent: video walkthrough](https://img.youtube.com/vi/bu0GF26Cbig/hqdefault.jpg)](https://www.youtube.com/watch?v=bu0GF26Cbig)

Full walkthrough of the WhatsApp AI sales agent with Chatwoot (14:40)

## Screenshots

![WhatsApp AI sales agent: lead form to conversation to hand-off](assets/overview.jpg)

WhatsApp AI sales agent: lead form to conversation to hand-off
