# Marketing Events Scheduler (Azure Functions, Python)

A sanitized portfolio project showing how I built a cloud microservice to automate marketing promotion scheduling in Outlook calendars as part of a larger low-code + AI content workflow.

> **Confidentiality note:** This public version is intentionally high-level. Sensitive business logic, internal identifiers, and proprietary details are removed.

---

## What this project does

This service receives a prepared promotion payload (keywords, channels, title variants, text variants, schedule settings) and automatically creates calendar events in a shared Outlook calendar using Microsoft Graph.

It is designed to make campaign scheduling more consistent, scalable, and less manual.

---

## High-level flow

```mermaid
flowchart LR
    A["Article uploaded"] --> B["Low-code orchestration via Make"]
    B --> C["AI-generated titles, keywords, promo variants"]
    C --> D["Payload aggregation and validation"]
    D --> E["Azure EasyAuth"]
    E --> F["Azure Function Scheduler"]
    F --> G["Microsoft Graph batch event creation"]
    G --> H["Outlook shared calendar populated"]
```

---

## My role / engineering scope

- Built the **Azure Functions Python microservice** (HTTP-triggered)
- Implemented **calendar scheduling logic** (repetitions, delays, date rules)
- Added **conflict checks** to reduce duplicate/overlapping promotions
- Integrated **Microsoft Graph API** for event creation
- Implemented **batching + retry/backoff** for resilient API execution
- Secured endpoint access via **Azure EasyAuth + OAuth2 flow**

---

## Key capabilities

- Workday-aware scheduling (weekend/holiday adjustments)
- Keyword/channel-based repetition planning
- Conflict-aware event placement
- Async and batched Graph calls for better performance
- Structured success/error API responses

---

## Tech stack

- **Python 3.12**
- **Azure Functions**
- **Microsoft Graph API**
- **Make.com** (upstream orchestration)
- **httpx / asyncio**
- OAuth2 / EasyAuth

---

## Deployment model

- Containerized Azure Function (`mcr.microsoft.com/azure-functions/python:4-python3.12`)
- Environment-based configuration in Azure App Settings
- Secrets externalized (not stored in repo)

---

## Example API payload (simplified)

```json
{
  "Keywords": {
    "keyword1": { "Channel": "Platform A", "Repetition": 3, "Min Delay": 7 }
  },
  "Article Title": "Example Article",
  "promotions texts": {
    "keyword1": ["Variant 1", "Variant 2"]
  },
  "startDate": "2024-01-15T12:00:00"
}
```

---

## Why this matters

This project demonstrates practical **Applied GenAI + Automation Engineering**: connecting AI-generated campaign assets from a low-code pipeline to a secure, production-style cloud scheduling service that executes reliably at scale.
