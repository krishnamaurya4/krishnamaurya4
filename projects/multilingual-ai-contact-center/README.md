# Multilingual AI Contact Center for a Beverage Manufacturer

[← All projects](../../README.md)

**An inbound AI contact center that answers every caller in English, Telugu, Hindi or Kannada, qualifies distributors and franchise partners, transfers them to sales and feeds a live management dashboard.**

![Bolna.ai](https://img.shields.io/badge/Bolna.ai-111)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?logo=whatsapp&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?logo=googlesheets&logoColor=white)

> **About this project:** the agent prompts and workflows are in a private repository and the client is not named.

## At a glance

|  |  |
| --- | --- |
| Languages | English, Telugu, Hindi, Kannada |
| Platform | Bolna.ai with n8n post-call workflows |
| Status | Live in production |
| Output | Transcript, summary, extracted data and recording for every call |

## The problem

The team answered repetitive calls, explained products, qualified franchise opportunities and captured requirements in several regional languages. As volume grew, keeping the experience consistent and tracking sales conversations became difficult.

## What the agent does

- Answers inbound calls and switches language whenever the caller does
- Answers product and custom-bottle questions
- Checks live which districts are served while on the call
- Qualifies distributors and franchise partners, then transfers them to the sales team
- Sends urgent orders straight to the team by email and Telegram
- Saves the transcript, AI summary, extracted business data and recording, then updates the dashboard

## Results

- Every caller is answered in the language they speak
- Each call is on the management dashboard minutes after it ends
- Routine product questions never reach the team; qualified prospects go straight to sales

## Architecture

```mermaid
flowchart LR
    C[Customer or distributor] --> L[Inbound line]
    L --> A["Bolna.ai agent<br/>EN, TE, HI, KN"]
    A -->|service area| Z[District lookup]
    A -->|qualified| S[Sales transfer]
    A -->|call ends| N["n8n post-call<br/>transcript, summary, extraction"]
    N --> O[OpenAI]
    N --> G[Sheets, Gmail, Telegram alerts]
    N --> D[(Analytics dashboard)]
```

## Screenshots

| | |
| --- | --- |
| ![Call outcome parsed and sent to the dashboard](assets/post-call.webp) | ![Urgent orders alert the team by email and Telegram](assets/urgent-order-alert.webp) |
| Call outcome parsed and sent to the dashboard | Urgent orders alert the team by email and Telegram |
| ![Service-area lookup used during the call](assets/service-area-lookup.webp) |   |
| Service-area lookup used during the call |  |
