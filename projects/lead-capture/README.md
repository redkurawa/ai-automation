# Lead Capture (demo)

A demo pipeline that receives a lead, scores it, assigns it to a sales person and saves it to a CRM table. Sales names are sample data.

## Live demo

Try the lead form https://redkurawa.github.io/lead-test/ 

n8n replies with the lead's score, tier and assigned person.

Please use made-up data only. Submissions are saved to a CRM table and sent to team chats.

## Problem

Leads arriving from different places are handled slowly and without a clear priority.

## Flow

```mermaid
flowchart TD
    A["Web form via webhook"] --> C["Normalize fields"]
    C --> D{"Valid email address?"}
    D -- no --> X["Return an error to the form"]
    D -- yes --> E["Score the lead"]
    E --> F{"Tier"}
    F -- Hot --> G["Senior sales"]
    F -- Warm --> H["Junior sales queue"]
    F -- Cold --> I["Nurture queue"]
    G --> J["Merge"]
    H --> J
    I --> J
    J --> K["Airtable, Telegram and Slack"]
    J --> L["Return the result to the form"]
```

## How it works

1. A lead arrives through a webhook. The workflow also has a Gmail intake, which is currently switched off.
2. The input is mapped to standard fields and the email address is checked.
3. The lead is scored: company email +20, company name +20, phone +10, price or budget mentioned +30, webhook with company or phone +20.
4. Hot is 70 or more, Warm is 40 to 69, Cold is below 40.
5. The record is upserted to Airtable by email, the team is notified and the form receives the result.

## Nodes and technologies

- **n8n nodes:** Webhook, Respond to Webhook, Gmail Trigger, Set, IF, Code, Switch, Merge, Airtable, Telegram, Slack
- **Technologies:** Webhooks, GitHub Pages, Airtable, Slack, Telegram Bot API, JavaScript

## Design decisions

- **Rule-based scoring:** every score comes with its reasons, so it is easy to check.
- **Upsert by email:** a returning lead updates its record instead of creating a duplicate.
- **Instant feedback:** the form shows how the lead was scored.

## Limitations

- Keyword matching for buying intent is very simple.
- Hot leads are assigned based on the current second, not a true round robin.
- Score reasons are returned in Indonesian.

[Back to all projects](../../README.md)
