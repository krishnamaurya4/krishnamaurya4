# Outbound Doctor Outreach in Three Languages

[← All projects](../../README.md)

**An outbound voice campaign that called 2,000+ doctors across India in English, Hindi and Marathi, collected WhatsApp consent on the call and transferred interested doctors live to the sales team.**

![Bolna.ai](https://img.shields.io/badge/Bolna.ai-111)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?logo=whatsapp&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?logo=googlesheets&logoColor=white)

> **About this project:** the agent prompts and workflows are in a private repository and the client, a skincare brand, is not named.

## At a glance

|  |  |
| --- | --- |
| Doctors called | 2,000+ across India |
| Connectivity | 54% |
| Hot leads | 200+ |
| Live transfers to sales | 95 |

## The problem

The brand had to reach 2,000+ doctors about new product launches in three languages, collect explicit WhatsApp consent, check that numbers were active, capture alternate numbers and transfer interested doctors to live sales. A failed transfer or a missed consent meant a lost lead and a compliance risk.

## Edge cases handled

| Situation | Handling |
| --- | --- |
| Live transfer fails | Detected straight away; an internal alert makes sure the lead is followed up |
| WhatsApp number is inactive | Agent asks for an alternate number on the call |
| Doctor switches language | Agent carries on in English, Hindi or Marathi |
| No consent given | No WhatsApp message is sent; the outcome is logged |


## Results

- 2,000+ doctors called with 54% connectivity and no call-centre staff
- 200+ hot leads and 95 live transfers to the sales team
- WhatsApp consent captured on the call and logged for every doctor
- Every failed transfer or invalid number raised an alert, so no interested doctor was lost

## Architecture

```mermaid
flowchart LR
    L[Doctor list] --> S[Scheduled n8n run]
    S --> A["Bolna.ai outbound agent<br/>EN, HI, MR"]
    A --> X{"State logic<br/>consent, number check, interest"}
    X -->|interested| T[Live sales transfer]
    X -->|consent| W[WhatsApp follow-up]
    T -->|transfer failed| E[Email alert to sales]
    A --> G[(Sheets log)]
```

## Screenshots

| | |
| --- | --- |
| ![Scheduled outbound calling](assets/scheduled-calling.webp) | ![Post-call logic: every outcome has its own branch](assets/post-call-logic.webp) |
| Scheduled outbound calling | Post-call logic: every outcome has its own branch |
| ![WhatsApp message sent only after consent on the call](assets/whatsapp-after-consent.webp) |   |
| WhatsApp message sent only after consent on the call |  |
