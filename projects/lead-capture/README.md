# Lead Capture (demo)

A demo pipeline that receives a lead, scores it, assigns it to a sales person and saves it to a CRM table. Sales names are sample data.

## Problem

Leads arriving from different places are handled slowly and without a clear priority.

## Flow

```mermaid
flowchart TD
    A["Webhook"] --> C["Normalize fields"]
    B["Labeled Gmail message"] --> C
    C --> D{"Valid email address?"}
    D -- no --> X["Stop"]
    D -- yes --> E["Score the lead"]
    E --> F{"Tier"}
    F -- Hot --> G["Senior sales"]
    F -- Warm --> H["Junior sales queue"]
    F -- Cold --> I["Nurture queue"]
    G --> J["Airtable, Telegram and Slack"]
    H --> J
    I --> J
```

## How it works

1. A lead arrives through a webhook or a labeled Gmail message.
2. Both sources are mapped to the same fields.
3. The lead is scored: company email +20, company name +20, phone +10, price or budget mentioned +30, webhook with company or phone +20.
4. Hot is 70 or more, Warm is 40 to 69, Cold is below 40.
5. The record is upserted to Airtable by email, and the team is notified.

## Nodes and technologies

- **n8n nodes:** Webhook, Gmail Trigger, Set, IF, Code, Switch, Merge, Airtable, Telegram, Slack
- **Technologies:** Webhooks, Airtable, Slack, Telegram Bot API, JavaScript

## Design decisions

- **Rule-based scoring:** every score comes with its reasons, so it is easy to check.
- **Upsert by email:** a returning lead updates its record instead of creating a duplicate.

## Limitations

- Keyword matching for buying intent is very simple.
- Hot leads are assigned based on the current second, not a true round robin.
- Leads with an invalid email are dropped without a notice.

[Back to all projects](../../README.md)
