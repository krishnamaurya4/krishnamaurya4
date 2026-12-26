# AI Voice Agent Analytics Dashboard

[← All projects](../../README.md)

**Calls, bookings, missed calls and AI-written insights from Retell AI, Vapi and Bolna.ai in one dashboard, used live by a real estate agency to run its voice agents.**

![Lovable](https://img.shields.io/badge/Lovable-111)
![React](https://img.shields.io/badge/React-149ECA?logo=react&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Retell AI](https://img.shields.io/badge/Retell_AI-111)
![Vapi](https://img.shields.io/badge/Vapi-111)
![Bolna.ai](https://img.shields.io/badge/Bolna.ai-111)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?logo=claude&logoColor=white)

> **About this project:** the dashboard and workflows are in a private repository and the client is not named. Screenshots use sample data.

## At a glance

|  |  |
| --- | --- |
| Modules | 12 dashboard modules |
| Voice platforms | Retell AI, Vapi, Bolna.ai |
| Used by | A real estate agency, live |
| Stack | Lovable (React) front end, n8n back end, Claude insights |

## The problem

Businesses running voice agents on more than one platform had no single view of total calls, conversion, missed calls, follow-ups or appointments, so decisions stayed reactive.

## What it shows

- Today at a glance: inbound and outbound calls, appointments, missed calls and pending follow-ups
- Weekly performance: connection rate, booking rate, average call length and calls by week
- Outbound campaigns with progress, outcome breakdown and success rate
- Leads with their call history and next step
- AI insights: peak call times, conversion probability and drop-off, written automatically

## Architecture

```mermaid
flowchart LR
    V["Retell AI, Vapi, Bolna.ai"] -->|call events| N[n8n back end]
    N --> D[(Structured call storage)]
    D --> C["Claude insights engine"]
    D --> UI["React dashboard<br/>12 modules"]
    C --> UI
```

## Video walkthrough

[![Voice agent analytics dashboard: video walkthrough](https://img.youtube.com/vi/fY_DENFXErk/hqdefault.jpg)](https://www.youtube.com/watch?v=fY_DENFXErk)

Full walkthrough of the voice agent analytics dashboard

## Screenshots

| | |
| --- | --- |
| ![Today at a glance: calls, appointments, missed calls and AI insights](assets/overview.webp) | ![Weekly performance: connection rate, booking rate and call length](assets/analytics.webp) |
| Today at a glance: calls, appointments, missed calls and AI insights | Weekly performance: connection rate, booking rate and call length |
| ![Outbound campaigns with outcome breakdown and success rate](assets/outbound-campaigns.webp) |   |
| Outbound campaigns with outcome breakdown and success rate |  |
