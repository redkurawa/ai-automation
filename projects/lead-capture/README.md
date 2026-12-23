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
    B["Labeled Gmail message"] --> C
    C --> D{"Valid email address?"}
    D -- no --> X["Stop, the web form gets an error"]
    D -- yes --> E["Score the lead"]
    E --> F{"Tier"}
    F -- Hot --> G["Senior sales"]
    F -- Warm --> H["Junior sales queue"]
    F -- Cold --> I["Nurture queue"]
    G --> J["Merge"]
    H --> J
    I --> J
    J --> K["Airtable, Telegram and Slack"]
    J --> L["Reply to the web form"]
```

## Screenshots

![Workflow in n8n](images/lead%20capture.jpg)
![crm airtable](images/crm.jpg)

<table>
  <tr>
    <td align="center" valign="top">
      <img src="images/telegram-result.jpeg" alt="Telegram notification" width="300"><br>
      Telegram
    </td>
    <td align="center" valign="top">
      <img src="images/slack-result.jpeg" alt="Slack notification" width="300"><br>
      Slack
    </td>
  </tr>
</table>

## How it works

1. A lead arrives from the web form (webhook) or from a Gmail message with a specific label.
2. Both sources are mapped to the same fields and the email address is checked.
3. The lead is scored: company email +20, company name +20, phone +10, price or budget mentioned +30, webhook with company or phone +20.
4. Hot is 70 or more, Warm is 40 to 69, Cold is below 40.
5. The record is upserted to Airtable by email and the team is notified. Web form users also receive the result.

## Nodes and technologies

- **n8n nodes:** Webhook, Respond to Webhook, Gmail Trigger, Set, IF, Code, Switch, Merge, Airtable, Telegram, Slack
- **Technologies:** Webhooks, GitHub Pages, Gmail API, Airtable, Slack, Telegram Bot API, JavaScript

## Design decisions

- **Rule-based scoring:** every score comes with its reasons, so it is easy to check.
- **Upsert by email:** a returning lead updates its record instead of creating a duplicate.
- **Instant feedback:** the form shows how the lead was scored.

## Limitations

- Keyword matching for buying intent is very simple.
- Hot leads are assigned based on the current second, not a true round robin.
- Score reasons are returned in Indonesian.
- For Gmail leads, only a short preview of the message is scored.

[Back to all projects](../../README.md)
